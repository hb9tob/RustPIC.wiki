# RustPIC Wiki

Digital file transmission over narrow-band FM voice repeaters — one-way,
simplex, no ARQ.

## Pages

- **[[OFDM-Parameters]]** — FFT / CP / subcarriers / pilot layout
- **[[Super-Frame-Format]]** — preamble, mode header, data, EOT
- **[[FEC-Stack]]** — LDPC 802.11n + RS(255,k) + M-way byte interleave
- **[[Audio-Pipeline]]** — native 48 kHz, symbol-boundary smoothing, beacon
- **[[Re-Sync-and-Clock-Drift]]** — how RustPIC tolerates independent TX/RX
  soundcards over long frames
- **[[Beacon-and-VOX]]** — 1 kHz VOX tone + callsign announcement
- **[[NBFM-Channel-Model]]** — audio HPF phase non-linearity and why
  `FIRST_BIN = 12`
- **[[Binaries]]** — pre-built Windows / Linux downloads

## Design goals

- Fit within a standard 2.5 kHz NBFM voice channel (mic-to-speaker audio)
- Survive VHF / UHF repeater audio stages (HPF around 300 Hz, LPF around 3 kHz,
  pre-emphasis τ = 75 µs, deviation-limited FM modulator)
- Point-to-multipoint: one transmitter, any number of receivers, no return
  channel, no retransmission
- Degrade gracefully: raw channel errors are absorbed first by LDPC, then by
  M-interleaved RS, then checked by a CRC-32 over the whole payload
- Work identically in loopback (`sim48`), over a Discord / VoIP path, or over
  the air into any NBFM transceiver

## Quick reference

- Sample rate: **48 000 Hz** (native, no resampling)
- Subcarrier spacing: **46.875 Hz** (= 48 000 / 1024)
- Active subcarriers: **42** (bins 12…53 → 562.5…2484.4 Hz)
- Symbol period: **26.67 ms** (1024 FFT + 256 CP)
- FEC inner: LDPC IEEE 802.11n QC, z = 81, n = 1944, rates 1/2…5/6
- FEC outer: RS(255, k) with 3 protection levels (L0/L1/L2), M-way byte interleaved
- Modulations: BPSK · QPSK · 16-QAM · 32-QAM · 64-QAM
- License: MIT
