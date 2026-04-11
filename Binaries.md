# Binaries

Every tagged RustPIC release ships pre-built standalone binaries on the
GitHub Releases page:

**https://github.com/hb9tob/RustPIC/releases**

## Platforms

| File | Platform | Notes |
|------|----------|-------|
| `tx.exe`             | Windows 10/11, 64-bit | MinGW cross-compiled, no dependencies |
| `rx.exe`             | Windows 10/11, 64-bit | MinGW cross-compiled, no dependencies |
| `tx-linux-x86_64`    | Linux, 64-bit         | static musl build, runs on any distro |
| `rx-linux-x86_64`    | Linux, 64-bit         | static musl build, runs on any distro |

No Rust toolchain, no system libraries, no installer: drop the binary
anywhere on `PATH` and run it.

## Windows quick start

1. Download `tx.exe` and `rx.exe` from the latest release.
2. Open a Command Prompt or PowerShell in the folder where you saved
   them.
3. Encode a file:
   ```
   tx.exe --input photo.jpg --output photo.wav --callsign HB9TOB --mod 16qam --rate 3/4
   ```
4. Play `photo.wav` into your radio's mic input (use a ground-loop
   isolator!). The receiving side records the audio to a WAV and runs:
   ```
   rx.exe --input recording.wav --outdir .
   ```

## Linux quick start

```sh
curl -L -O https://github.com/hb9tob/RustPIC/releases/latest/download/tx-linux-x86_64
curl -L -O https://github.com/hb9tob/RustPIC/releases/latest/download/rx-linux-x86_64
chmod +x tx-linux-x86_64 rx-linux-x86_64

./tx-linux-x86_64 --input photo.jpg --output photo.wav --callsign HB9TOB --mod 16qam --rate 3/4
./rx-linux-x86_64 --input recording.wav --outdir .
```

## Building from source

```sh
git clone https://github.com/hb9tob/RustPIC.git
cd RustPIC
cargo build --release
cargo test
```

Dependencies: `rustfft`, `num-complex`, `thiserror`, `tracing`, `rand`
(all pulled automatically by `cargo`). Rust 1.75 or newer is
recommended.

## Release workflow

Tagged releases (`git push origin vX.Y.Z`) trigger
`.github/workflows/release.yml`, which:

1. Cross-compiles for `x86_64-pc-windows-gnu` using MinGW.
2. Cross-compiles for `x86_64-unknown-linux-musl` using musl-tools.
3. Uploads the four binaries to a new GitHub Release named `vX.Y.Z`
   with the canonical release notes.

To cut a new release: bump the version in `Cargo.toml`, commit, tag,
push the tag. The Actions run takes about 90 seconds.
