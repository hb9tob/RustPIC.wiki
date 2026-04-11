# OFDM Parameters

RustPIC is a DRM Mode B-derived OFDM modem that runs natively at 48 kHz. No
resampling takes place anywhere in the codec chain — the soundcard sample
rate is also the OFDM sample rate.

## Constants

All constants live in `src/ofdm/params.rs` and are consumed everywhere by
reference, so editing that file propagates to TX, RX, ZC, demapper and
equalizer.

| Constant | Value | Meaning |
|---|---|---|
| `SAMPLE_RATE`       | 48 000 Hz | OFDM and soundcard sample rate |
| `FFT_SIZE`          | 1024      | FFT window length (useful part of symbol) |
| `CP_LEN`            | 256       | Cyclic prefix length |
| `SYMBOL_LEN`        | 1280      | Total OFDM symbol length (FFT + CP) |
| `SUBCARRIER_SPACING`| 46.875 Hz | = `SAMPLE_RATE` / `FFT_SIZE` |
| `FIRST_BIN`         | **12**    | First active FFT bin (= **562.5 Hz**) |
| `LAST_BIN`          | 53        | Last active FFT bin (= **2484.4 Hz**) |
| `NUM_CARRIERS`      | **42**    | Active subcarriers (bins 12…53) |
| `PILOT_SPACING`     | 8         | One pilot every 8 active carriers |
| `NUM_PILOTS`        | 6         | Active indices 0, 8, 16, 24, 32, 40 |
| `NUM_DATA`          | 36        | `NUM_CARRIERS − NUM_PILOTS` |
| `ZC_ROOT`           | 25        | Zadoff–Chu root (coprime with 42) |
| `ZC_LEN`            | 42        | Zadoff–Chu sequence length |
| `RESYNC_PERIOD`     | 12        | Re-sync ZC inserted every 12 data symbols |

## Timing

```
Tu  = FFT_SIZE / SAMPLE_RATE = 1024 / 48000 = 21.33 ms   (useful symbol)
Tg  = CP_LEN   / SAMPLE_RATE =  256 / 48000 =  5.33 ms   (cyclic prefix)
Ts  = Tu + Tg                                = 26.67 ms  (total symbol period)
```

One OFDM symbol every 26.67 ms → gross symbol rate **37.5 symbols/s**.

## Active band

```
┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
│ 0│ 1│ 2│ 3│ 4│ 5│ 6│ 7│ 8│ 9│10│11│12│13│…│                             │ 53│
└──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
 0 Hz ────────────────────────▲ ────────────────────────────────────── ▲
                              │                                        │
                       FIRST_BIN = 12                          LAST_BIN = 53
                         ≈ 562 Hz                                ≈ 2484 Hz
```

All bins from 0 to 11 and 54 to 1023 are **zero** at the transmitter — the
OFDM modulator IFFT only writes indices 12…53 of the 1024-point frequency
vector before the inverse FFT.

## Pilots vs data

Within the active-carrier index `k ∈ [0, 42)`:

- `k % 8 == 0` → pilot (BPSK sign from a fixed PN9 sequence — `pilot_sign(k)` in
  `params.rs`)
- all other `k` → data carrier

Pilot layout:

| Active k | FFT bin | Frequency |
|---|---|---|
| 0  | 12 |  562.5 Hz |
| 8  | 20 |  937.5 Hz |
| 16 | 28 | 1312.5 Hz |
| 24 | 36 | 1687.5 Hz |
| 32 | 44 | 2062.5 Hz |
| 40 | 52 | 2437.5 Hz |

The equalizer in `src/ofdm/rx/equalizer.rs` linearly interpolates the
channel between adjacent pilots in the frequency domain and tracks slow
drift with an EMA across consecutive data symbols.

## Why `FIRST_BIN = 12` (and not 7 like earlier versions)

See [[NBFM-Channel-Model]] for the full story. Short version: the mic-input
HPF of a typical NBFM radio rotates phase by > 100° across its ~300 Hz
corner, and the 8-carrier pilot interpolation cannot track that. Placing
pilot 0 at 562.5 Hz keeps every pilot in the channel's linear-delay region.
Cost: 5 carriers (≈15 % throughput). Benefit: raw channel BER drops from
~6 % to < 1 % on real voice repeaters.
