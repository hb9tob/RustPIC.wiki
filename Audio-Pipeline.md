# Audio Pipeline

The whole codec chain runs natively at 48 kHz — the TX writes a 16-bit
stereo 48 kHz WAV and the RX reads 48 kHz WAV files directly. No 8 kHz
intermediate rate, no polyphase resamplers.

## TX pipeline

```
file → payload header → RS encode → M-interleave → LDPC encode → scramble
                                                                     │
                                                                     ▼
                                                    constellation mapping
                                                                     │
                                                                     ▼
                                                 ZC + mode header + data
                                                                     │
                                                                     ▼
                                                   OFDM modulate (IFFT + CP)
                                                                     │
                                                                     ▼
                                             beacon prepend (1 kHz + ANN)
                                                                     │
                                                                     ▼
                                            symbol-boundary raised-cosine
                                                  taper (`--smooth-tw 32`)
                                                                     │
                                                                     ▼
                                            peak normalise → 16-bit stereo WAV
```

`tx` output is always 48 kHz, 16-bit PCM, stereo (both channels carry the
same mono signal so the file plays unchanged through any soundcard).

## RX pipeline

```
48 kHz WAV ─► mono reduce ─► ZC correlator ─► CFO correction
                                                     │
                                                     ▼
                                            mode header decode (BPSK, CRC-10)
                                                     │
                                                     ▼
                                     frame receiver (equalizer + demapper)
                                                     │
                                                     ▼
                                      LLR stream → descramble → LDPC decode
                                                     │
                                                     ▼
                                  M-deinterleave → RS decode → CRC-32 check
                                                     │
                                                     ▼
                                               original file bytes
```

Stereo inputs are averaged to mono. The RX scans the entire WAV for
preambles, so one file can contain multiple transmissions separated by
silence, speech or noise — every valid super-frame is decoded in one
pass.

## Symbol-boundary smoothing

Back-to-back OFDM symbols are not phase-continuous: the last sample of
symbol N is generally ≠ the first sample of symbol N+1. The resulting
time-domain discontinuity produces broadband spectral energy that can
leak into the FM audio LPF / pre-emphasis stage and raise ICI.

`src/bin/tx.rs` applies a raised-cosine envelope to the first and last
`smooth_tw` samples of every `SYMBOL_LEN`-aligned block (default 32
samples). The first 32 samples live inside the CP — no data is lost on
the RX side — and the last 32 samples are attenuated on the tail of the
FFT window, where the equalizer tolerates the small bin leakage.

Measured on a synthetic 48 kHz OFDM stream:

| `--smooth-tw` | leakage above 3.5 kHz | loopback pilot SNR | max modulation |
|--------------:|----------------------:|-------------------:|:---------------|
| 0             |  0 dB (reference)     |   ∞                | all OK         |
| 32 (default)  | **−18 dB**            | 23.5 dB            | all OK         |
| 64            | −34 dB                | 17.9 dB            | up to 16-QAM   |
| 128           | −46 dB                | 13.9 dB            | BPSK/QPSK only |

`--no-smooth` or `--smooth-tw 0` disables the taper entirely.

## Beacon

Every TX transmission starts with a beacon of ~640 ms (10 symbols of
1 kHz tone + 2 ZC symbols + 9 announcement symbols = 21 symbols × 26.67
ms). The tone opens VOX-switched transmitters and repeater squelches;
the BPSK announcement carries `"DE <CALLSIGN> <MODE> <FILENAME>"`
followed by a CRC-16 so the receiver can log it before the main data
arrives. See [[Beacon-and-VOX]].

## Channel simulator — `sim48`

For testing without a radio, `sim48` takes a 48 kHz TX WAV and applies
one or more impairments:

| Flag | Effect |
|------|--------|
| `--snr <dB>`       | AWGN at the specified total-band SNR |
| `--fm`             | f²-shaped (FM discriminator) noise at the same total SNR |
| `--audio-hp <Hz>`  | one-pole HPF on the mic-input path |
| `--audio-lp <Hz>`  | one-pole LPF on the audio LPF stage |
| `--fm-channel`     | GNU Radio-style bilinear pre-emphasis → clip → de-emphasis |
| `--fm-tau <µs>`    | pre-emphasis time constant (default 75) |
| `--fm-clip <dB>`   | hard-clip threshold (dB above pre-emphasised RMS) |
| `--ppm <n>`        | clock-offset resampling |

The full realistic NBFM chain is `--audio-hp 300 --audio-lp 3000 --fm-channel`
at a given SNR. See [[NBFM-Channel-Model]] for the model details.
