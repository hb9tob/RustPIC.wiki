# Beacon and VOX

Every RustPIC transmission begins with a beacon — a short audio header
whose purpose is both operational (open VOX, settle squelch, announce
the station) and technical (give the receiver a second chance to lock
onto the stream before the data super-frame starts).

## The two constraints

Amateur radio NBFM over repeaters imposes two requirements that make a
cold data-first start unreliable:

1. **VOX-switched transmitters need ~200 ms of audio before they flip
   to transmit.** Any data symbol that lands during the VOX attack
   window is either truncated or not transmitted at all.

2. **Repeater squelch takes time to open fully.** The first 50–150 ms
   of an over-the-air transmission typically arrives attenuated and/or
   distorted as the squelch and AGC settle.

Starting with a real data symbol under those conditions guarantees that
at least the preamble ZC and mode header are lost.

## Beacon structure

```
┌──────────── BEACON ─────────────┐┌──── DATA SUPER-FRAME ────┐
│  tone × 10  │ ZC#1 │ ZC#2 │ ANN ││ ZC#1 │ ZC#2 │ header │ …│
└─────────────┴──────┴──────┴─────┘└──────┴──────┴─────────┴──┘
     267 ms      27 ms  27 ms 240 ms
```

| Section | Symbols | Duration | Content |
|---------|---------|----------|---------|
| 1 kHz tone | `BEACON_TONE_SYMS = 10` | ~267 ms | 1000 Hz sine wave at full level |
| ZC pair    | 2                       | ~53 ms  | Same ZC sequence as the data super-frame |
| Announcement | `BEACON_ANN_SYMS = 9` | ~240 ms | BPSK-coded metadata + CRC-16 |

Total: **21 symbols × 26.67 ms ≈ 560 ms** before the first data ZC.

## Announcement payload

The 9 BPSK OFDM symbols × 42 active carriers = **378 bits** carry a
fixed-layout announcement:

```
┌─ magic(16) ─┬─ len(8) ─┬─ text[40 bytes = 320 bits] ─┬─ crc16(16) ─┐
└─────────────┴──────────┴──────────────────────────────┴─────────────┘
```

- **magic** = `0xDA1D` — lets the RX distinguish a beacon from a
  corrupted mode-header frame.
- **len** = number of text bytes actually used (≤ 40).
- **text** = `"DE <CALLSIGN> <MODE> <FILENAME>"`, truncated to 40 UTF-8
  bytes (`BEACON_TEXT_BYTES`).
- **crc16** = standard CRC-16/CCITT over the magic + len + text bytes.

The remaining 378 − 360 = 18 bits sit at the tail and are set to zero.

## Receiver logic

When the ZC correlator fires at a position, the RX tries to decode a
mode header first. If the header CRC fails, the RX **falls back** to
the beacon ANN decoder (`try_decode_beacon` in `src/ofdm/rx/frame.rs`):

1. Read 9 OFDM symbols starting at the same offset as the mode header.
2. BPSK-demap with the ZC-derived channel estimate.
3. Check the magic word. If it matches, decode the text and CRC-16.
4. If the beacon CRC is OK, print the announcement to stderr, advance
   the scan pointer to `BEACON_SKIP_TO_DATA = 2 + 9 = 11` symbols past
   the beacon preamble, and re-enter the ZC search loop looking for the
   *data* preamble.

This way the beacon both activates the repeater **and** gives the RX a
known mode / filename / callsign before data arrives, which is useful
for logging long unattended decodes.

## Ordering rationale — why tone before ZC

The VOX and squelch transients happen on the 1 kHz tone section, which
is narrowband and has no time-domain correlation features for the ZC
detector to trip on. By the time the ZC preamble plays (after ~267 ms
of tone) the radio chain is fully open and the correlator sees a clean
preamble.

Putting ZC first would result in lost ZC energy during the VOX window
and a high false-negative rate on the initial acquisition.
