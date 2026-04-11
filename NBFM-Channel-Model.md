# NBFM Channel Model

This page explains what a "typical voice NBFM radio" actually does to an
audio signal, why it matters for a 42-carrier OFDM modem, and how the
lowest carriers are specifically positioned to survive the dominant
phase non-linearity.

## The real channel

A VHF / UHF NBFM transceiver's audio path — from the microphone input
jack to the discriminator output of the receiving radio — is not a clean
wire. At least four stages of linear and non-linear shaping happen:

1. **Microphone-input HPF** — a one-pole RC filter with a corner around
   300 Hz, placed there to block CTCSS and rumble. `|H(f)| = f / √(f² +
   f_c²)` with a phase rotation of 0° at DC, 45° at `f_c`, and 90° at
   high frequencies. The **phase** is what matters: between 0 and 2 · f_c
   it rotates fast and non-linearly.

2. **Pre-emphasis** — a bilinear first-order high-shelf with τ = 75 µs
   (standard NBFM / amateur / marine). Gives approximately +6 dB/octave
   above 1/(2πτ) ≈ 2122 Hz, flattening out below fs/2. In-band boost on
   the RustPIC 562–2484 Hz band: 0 dB at the low end, **+3.7 dB** at the
   top. See `src/bin/sim48.rs::apply_fm_channel` for the bilinear
   implementation that matches GNU Radio's `analog.fm_emph.fm_preemph`.

3. **Deviation limiter / FM modulator** — the VCO cannot exceed ±Δf_max
   (typically 5 kHz). Any audio peak that would drive it past that gets
   clipped, creating harmonics that fold back into the audio band after
   the discriminator.

4. **Audio LPF at the RX** — a brick-wall-ish filter around 3–4 kHz,
   followed by de-emphasis (inverse of step 2). De-emphasis cancels
   pre-emphasis exactly if no clipping happened; otherwise it shapes the
   clipping harmonics back into the data band as ICI.

## Root cause of early RustPIC OTA decoding failures

The v0.7.0 modem had `FIRST_BIN = 7`, starting the active band at 328 Hz.
Pilot 0 sat at exactly 328 Hz — right on top of the audio HPF's corner.

Channel estimate from a real OTA recording
(`test_audacity_rx.wav`, BPSK R1/2, pilot SNR 20.7 dB, raw BER **5.58 %**):

| k | FFT bin | Frequency | `arg H[k]` (deg) | Δ from previous |
|---|---|---|---|---|
| 0 |  7 |  328 Hz | +12 | — |
| 1 |  8 |  375 Hz | −115 | **−127** |
| 2 |  9 |  422 Hz | −168 | −53 |
| 3 | 10 |  469 Hz | +146 | −46 |
| 4 | 11 |  516 Hz | +124 | −22 |
| 5 | 12 |  562 Hz |  +97 | −27 |
| 6 | 13 |  609 Hz |  +82 | −15 |
| 7 | 14 |  656 Hz |  +67 | −15 |
| 8 | 15 |  703 Hz |  +53 | −14 |
| … | … | … | … | −8 … −10 (linear delay) |

The pilot interpolator in `src/ofdm/rx/equalizer.rs` is a **linear**
interpolation in the complex plane between consecutive pilots at
`k = 0` and `k = 8`. Linear interpolation between +12° (pilot 0) and +53°
(pilot 1) predicts +17°/carrier — but the true slope varies from −127°
to −14° over those 8 carriers. The predicted phase at carrier k = 4 is
+29°, the true phase is +124°. **Error: 95°.** A BPSK symbol phase-
rotated by 95° has `cos(95°) ≈ −0.09` on the real axis — a near-random
hard decision.

On BPSK, that gives a ~50 % error probability for the five lowest data
carriers (k = 1…5). Five out of 36 data subcarriers at 50 % error →
raw BER contribution ≈ 7 % on its own. That is almost exactly what we
measured.

**Pre-emphasis, clipping and ICI were *not* the dominant effect.** The
peak-after-preemph boost on our band is only ~3.7 dB and the clipping
fraction at typical levels is 1–4 %. Both are dwarfed by the HPF phase
non-linearity.

## The fix: `FIRST_BIN = 12`

Raise `FIRST_BIN` so that pilot 0 sits **above** the HPF corner, in the
channel's linear-delay region where pilot interpolation actually works.

| Parameter | v0.7.0 | v0.8.0 |
|---|---|---|
| `FIRST_BIN`     |   7 | **12** |
| `NUM_CARRIERS`  |  47 |   42  |
| `NUM_DATA`      |  41 |   36  |
| First active f  | 328 Hz | **562.5 Hz** |
| Last active f   | 2484 Hz | 2484 Hz |

Cost: 5 carriers (≈15 % gross throughput). Benefit: the raw BER ceiling
at 20 dB SNR drops from ~6 % to below 1 % in the simulated NBFM channel
(see the validation table in the v0.8.0 release notes).

If a future radio is known to have a lower-corner HPF (say 150 Hz),
`FIRST_BIN` can be lowered again via `src/ofdm/params.rs`.

## Validation with `sim48`

The root cause was reproduced and the fix validated using:

```
sim48 --audio-hp 300 --audio-lp 3000 --fm-channel --fm-clip 10 \
      --snr <dB> --input tx.wav --output ch.wav
```

On the v0.8.0 modem this decodes 100 % CRC-OK on all modulations down to
SNR = 8 dB through the full pre-emph + clipping + audio-filter chain.

## Debugging your own channel

Run the RX with `CH_DEBUG=1` to dump the per-carrier channel estimate
magnitude (in dB) and phase (in degrees) at every ZC detection:

```
CH_DEBUG=1 rx --input recording.wav
```

Plot `arg H[k]` against the carrier index. If the phase is smooth and
near-linear everywhere, the pilot interpolator will work. If there is a
sharp slope change in the first few carriers, the radio's mic-input HPF
corner is sitting inside your band and you need to raise `FIRST_BIN`.
