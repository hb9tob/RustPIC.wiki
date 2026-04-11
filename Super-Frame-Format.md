# Super-Frame Format

A RustPIC transmission is a sequence of one or more super-frames. Each
super-frame carries its own preamble, mode header, data payload and EOT
marker, so a long file is simply split across several super-frames and
reassembled by the receiver using the `packet_offset` field of the mode
header.

## Layout

```
┌──────┬──────┬────────┬─ data ──┬── re-sync ──┬─ data ──┬─────┐
│ ZC#1 │ ZC#2 │ header │ D × 12  │ ZC (resync) │ D × …   │ EOT │
└──────┴──────┴────────┴─────────┴─────────────┴─────────┴─────┘
   │      │       │                    │                    │
   │      │       │                    │                    └─ CRC-32 over payload
   │      │       │                    └─ inserted every 12 data symbols
   │      │       └─ mode + rate + RS level + packet_offset
   │      └─ identical copy (CFO / channel estimate)
   └─ Zadoff–Chu preamble
```

All fields are aligned on `SYMBOL_LEN = 1280` sample boundaries. There is no
variable-length header — the whole super-frame geometry is determined by
the mode header plus the modulation/rate/RS-level it carries.

## Preamble — two Zadoff–Chu symbols

Two back-to-back **identical** ZC symbols fill all 42 active carriers
(`ZC_LEN = 42`, `ZC_ROOT = 25`).

- **Sync detection**: time-domain cross-correlation of the received signal
  against the reference ZC template (`src/ofdm/rx/sync.rs`). The correlator
  returns the two best peaks and requires both to pass the primary and
  confirm thresholds. Since the two ZC symbols are identical, a swap
  fallback always tries `best_pos − SYMBOL_LEN` as the alternative ZC#1
  hypothesis and keeps whichever interpretation gives the larger
  `min(m1, m2)`.
- **CFO estimation**: the phase difference between ZC#1 and ZC#2 integrated
  over all active bins gives a fractional carrier-frequency offset (range:
  |f_cfo| < f_s / (2 · SYMBOL_LEN) ≈ 18.75 Hz).
- **Channel estimation**: the FFT of ZC#1 divided by the known ZC spectrum
  gives a per-carrier channel estimate `H_hat[k]`, used directly by the
  mode-header decoder and seeded into the data-symbol equalizer.

## Mode header — one BPSK OFDM symbol

A single OFDM symbol whose 42 active subcarriers carry 42 BPSK bits:

| Bits  | Width | Field |
|-------|-------|-------|
|  0…2  |  3    | modulation (BPSK/QPSK/16/32/64-QAM) |
|  3…4  |  2    | LDPC rate (1/2, 2/3, 3/4, 5/6) |
|  5…6  |  2    | RS protection level (L0, L1, L2) |
|  7    |  1    | has_resync flag |
|  8…19 | 12    | total packet count |
| 20…31 | 12    | packet offset (position of this super-frame in the stream) |
| 32…41 | 10    | CRC-10 (low 10 bits of CRC-16/CCITT over the 32 info bits) |

The header is always BPSK regardless of the data modulation — it has to be
decodable at the worst link SNR that the receiver is willing to try.

## Data symbols

Each data OFDM symbol carries 36 data subcarriers (pilots sit at active
indices 0, 8, 16, 24, 32, 40). Bits-to-symbol mapping follows the
modulation selected in the header:

| Modulation | bits/data-subcarrier | bits/OFDM-symbol |
|---|---|---|
| BPSK   | 1 |  36 |
| QPSK   | 2 |  72 |
| 16-QAM | 4 | 144 |
| 32-QAM | 5 | 180 |
| 64-QAM | 6 | 216 |

Coded bits are the output of the LDPC encoder after G3RUH scrambling — see
[[FEC-Stack]].

## Re-sync ZC (every 12 data symbols by default)

Long transmissions — especially at low modulations — accumulate sample
drift between independent TX/RX soundcards (typical ±50 ppm → ~100 samples
over a 40 s frame, more than a whole CP). To prevent the cumulative offset
from pushing the FFT window outside the CP, a single extra ZC symbol is
inserted every `RESYNC_PERIOD = 12` data symbols. The receiver recovers a
fresh timing / CFO / channel estimate from each resync ZC and re-arms the
equalizer EMA. See [[Re-Sync-and-Clock-Drift]].

## EOT — end-of-transmission symbol

The last symbol of every super-frame carries the CRC-32/IEEE-802.3 of the
*assembled* RS payload (`groups × M × rs_k` zero-padded bytes) in its first
32 data subcarriers. The remaining data subcarriers are set to +1. The RX
hashes the decoded payload and compares — any mismatch means the whole
super-frame was corrupted past the FEC budget.
