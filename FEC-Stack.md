# FEC Stack

RustPIC uses a concatenated FEC stack: an inner LDPC code that hands
soft-decision bits straight off the demapper, an outer Reed–Solomon code
that absorbs whole LDPC block failures as erasures, and an M-way byte
interleave that guarantees any single failed LDPC block can be corrected
by the RS layer.

```
   payload bytes
        │
        ▼   RS(255, k)            outer code
        │   ↳ L0 → RS(255, 239)  (16 parity bytes)
        │   ↳ L1 → RS(255, 191)  (64 parity bytes, default)
        │   ↳ L2 → RS(255, 127)  (128 parity bytes)
        │
        ▼   M-way byte interleave
        │   (one failed LDPC block spreads its affected bytes across M RS codewords)
        │
        ▼   LDPC(1944, k) IEEE 802.11n z=81     inner code
        │   ↳ R1/2 · R2/3 · R3/4 · R5/6
        │
        ▼   G3RUH scrambler (17-bit LFSR, seed 0x1FFFF)
        │
        ▼   constellation mapping (BPSK … 64-QAM)
        │
        ▼   OFDM modulation (42 subcarriers)
```

## Inner — LDPC, IEEE 802.11n QC, z = 81, n = 1944

Quasi-cyclic low-density parity-check code with base matrix from IEEE
802.11n-2009 Annex R. Lifting factor z = 81, codeword length n = 1944 bits
(= 24 × 81).

| Rate | info bits (k) | parity bits |
|---|---|---|
| 1/2 | 972  | 972 |
| 2/3 | 1296 | 648 |
| 3/4 | 1458 | 486 |
| 5/6 | 1620 | 324 |

- **Encoder**: standard quasi-cyclic generation using the inverted parity
  circulant block (`src/fec/ldpc.rs::encode`).
- **Decoder**: scaled min-sum belief propagation, 50 iterations, scaling
  factor α = 0.75. Input LLRs are clipped to ±20 before the first message
  pass so the check-node minimum remains in the decoder's linear operating
  region even when the pilot-based noise-variance estimate is optimistic.
- **Failure reporting**: a block that does not converge after 50 iterations
  is declared *failed*. Its decoded bits are still returned, but it is also
  registered as an erasure for the outer RS layer.

## Outer — Reed–Solomon over GF(256)

Classic RS(255, k) code over GF(2⁸) with the generator polynomial of
IEEE 802.11. Three protection levels are selectable:

| Level | n   | k   | parity bytes (2t) | max correctable errors (t) | default? |
|------:|----:|----:|------------------:|---------------------------:|:---------|
| L0    | 255 | 239 |                16 |                          8 |          |
| L1    | 255 | 191 |                64 |                         32 | ✓        |
| L2    | 255 | 127 |               128 |                         64 |          |

- **Encoder**: Horner-style division by the generator (`src/fec/rs.rs::encode`).
- **Decoder**: Berlekamp–Massey + Chien search + Forney. Supports both
  pure-error and error+erasure modes. LDPC failures are forwarded as whole-
  codeword erasures, which doubles the correction capacity per erased
  byte vs a blind error.

## M-way byte interleave

RS operates on 255-byte codewords. A failed LDPC block (1944 bits = 243
bytes) would otherwise destroy a full RS codeword on its own. The
M-interleaver splits every RS group of `M × 255` bytes across **M** rows
so that a single failed LDPC block only contributes roughly `⌈243 / 8⌉` =
31 bad bytes **per RS codeword** — well within even L0's 8-error budget
once you multiply by M.

The interleave depth `M` is chosen automatically for each
(modulation, LDPC rate, RS level) triple so that one failed LDPC block per
RS group is always recoverable. See `src/fec/rs.rs::select_m`.

- With `bpg = 5` this means 20 % of LDPC blocks per group can be declared
  failed and still recovered.
- With `bpg = 6` (R5/6 L1): 16.7 % tolerated.

## Why LDPC on top of RS rather than RS alone

LDPC at R1/2 gets us close to the Shannon limit on an AWGN channel
(typically ~2 dB to capacity). RS alone would need a much higher overhead
for the same raw-BER budget. The concatenation gives the best of both:
LDPC soaks up the thermal noise while RS cleans up the structured block
failures that LDPC cannot recover (deep fades, equalizer slips,
resync-interval corruption).

## Scrambling

All LDPC-coded bits pass through a G3RUH scrambler (17-bit LFSR,
seed `0x1FFFF`, polynomial X¹⁷ + X¹² + 1) before constellation mapping.
This breaks up the long runs of zeros or ones that a direct header-plus-
data layout would otherwise produce and that would push the OFDM
waveform's PAPR even higher. The receiver descrambles the demapped hard
bits symmetrically in `src/ofdm/scrambler.rs`.
