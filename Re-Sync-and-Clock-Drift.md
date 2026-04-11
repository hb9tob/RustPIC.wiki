# Re-Sync and Clock Drift

Two independent soundcards never share a clock. Even modest consumer
hardware drifts by ±30 to ±100 ppm. Over a long OFDM frame that drift
accumulates into whole-sample timing offsets that would push the FFT
window outside the cyclic prefix and destroy every subsequent symbol.

RustPIC inserts a single Zadoff–Chu **re-sync symbol** every
`RESYNC_PERIOD = 12` data symbols to refresh timing, CFO and channel
estimates on the fly.

## The problem

```
Drift per symbol: ppm × SYMBOL_LEN / 1e6 samples
               = 50 × 1280 / 1e6 = 0.064 samples   (50 ppm typical)

Over 40 s (1500 symbols):  50 ppm → 96 samples    = 38 % of one CP
Over 40 s (1500 symbols): 100 ppm → 192 samples   = 75 % of one CP
```

At 100 ppm the cumulative offset nearly fills the entire CP by the end
of a long BPSK transmission — past that point, symbols start colliding
with their neighbours and the FFT window no longer sits inside the
useful part of one symbol.

## How the re-sync symbol works

Every 12 data symbols the transmitter inserts a single extra ZC symbol
(using the same ZC sequence as the main preamble, truncated to
`SYMBOL_LEN` samples). The receiver:

1. Runs the **same ZC correlator** used for initial acquisition over a
   ±256-sample window around the *expected* re-sync position.
2. Takes the peak position as the new timing anchor for the next 12 data
   symbols.
3. Re-measures CFO between this re-sync ZC and the previous one (they
   are identical, so phase difference over one super-symbol gives the
   residual carrier offset).
4. **Re-estimates `H[k]`** from the ZC spectrum and replaces the
   equalizer's running EMA with the fresh estimate.

Step 4 is important: it also absorbs any slow channel drift (e.g. the
TX antenna being moved, or a repeater's RX AGC shifting gain).

## Channel estimation — the `floor()` rule

When the timing peak lands at a fractional sample position `t = t_int +
t_frac` with `t_frac ∈ [−0.5, +0.5)`, the ZC FFT must be taken starting
at **`floor(t)`**, not at `round(t)`. This matters because the
downstream equalizer assumes the FFT window starts exactly at the CP
boundary of the symbol; rounding up by one sample destroys that
assumption and shifts every bin's phase by `2π · k / FFT_SIZE`.

In practice: when `t_frac < 0`, use `found_int − 1` rather than
`found_int` for the channel-estimate FFT start position. This is
enforced in `src/ofdm/rx/sync.rs` and the memory note
`feedback_resync_floor.md` reminds future edits to keep that invariant.

## Enabling / disabling

Re-sync is **on by default** in both `tx` and `rx`. You can disable it
on the transmit side with `--no-resync`:

```
tx --input big.jpg --output big.wav --callsign HB9TOB --no-resync
```

Use cases for `--no-resync`:

- Very short payloads (one super-frame < 1 s) where the drift budget is
  trivial.
- Running through `sim48` with `--ppm 0` for bit-exact loopback.
- Measuring the theoretical symbol rate without the re-sync overhead
  (~8 % of capacity).

## Overhead

One re-sync symbol every 12 data symbols = **8.33 % capacity overhead**.
At BPSK R1/2 this is ≈ 6 B/s lost — negligible next to the alternative
of a blown sync on 100 % of long transmissions.
