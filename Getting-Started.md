## Contents

1. [Requirements](https://github.com/Ebedthan/xgt/wiki/getting-started#requirements)
2. [Installing from cargo](https://github.com/Ebedthan/xgt/wiki/getting-started#cargo)
3. [Installing from binaries](https://github.com/Ebedthan/xgt/wiki/getting-started#binaries)
4. [Installing from source](https://github.com/Ebedthan/xgt/wiki/getting-started#source)


***

## Requirements

To run `xgt`, your system needs:

* 🦀 Rust (1.74 or newer) if building from source or installing via cargo: 👉 Install via [rustup.rs](https://rustup.rs/)

* 💻 Operating System:
  * Linux (x86_64)
  * macOS (Apple Silicon or Intel)
  * Windows (x86_64, Windows 10+)

* 🛜 Internet access – Required for querying GTDB API endpoints

## Installing from binaries

Precompiled binaries for common platforms are available on the [Releases page](https://github.com/Ebedthan/xgt/releases).

1. Download the appropriate archive:
* `xgt-vX.Y.Z-x86_64-unknown-linux-gnu.tar.xz`
* `xgt-vX.Y.Z-aarch64-apple-darwin.tar.xz`
* `xgt-vX.Y.Z-x86_64-apple-darwin.tar.xz`
* `xgt-vX.Y.Z-x86_64-pc-windows-msvc.zip`

2. Extract the archive:

Linux/macOS:

```bash
tar -xf xgt-*.tar.xz
```

Windows:
Use [7-Zip](https://www.7-zip.org/) or Windows Explorer to extract the .zip.


## Installing from source

To install from source we recommend cloning the `xgt` repository using [Git](https://www.git-scm.com/).

```
git clone https://github.com/Ebedthan/xgt.git
cd xgt

# If default rust install directory is ~/.cargo
cargo install --path . --root ~/.cargo
xgt -h
```