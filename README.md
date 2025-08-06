# nowtime

[![English](https://img.shields.io/badge/README-English-blue.svg)](README.md)
[![中文](https://img.shields.io/badge/README-中文-red.svg)](README.zh_CN.md)

A simple command-line tool to display the current time.

## Installation

### Quick Install (Recommended)

```bash
cargo install --git https://github.com/sepinetam/nowtime_shell.git
```

### Manual Download & Build

1. **Download from GitHub**
   ```bash
   git clone https://github.com/sepinetam/nowtime_shell.git
   cd nowtime_shell
   ```

2. **Compile**
   ```bash
   cargo build --release
   ```

3. **Install to shell**
   
   **Option A: Use cargo install (recommended)**
   ```bash
   cargo install --path .
   ```
   
   **Option B: Copy binary manually**
   ```bash
   # For macOS/Linux
   sudo cp target/release/nowtime /usr/local/bin/
   
   # Or install to user directory
   mkdir -p ~/bin
   cp target/release/nowtime ~/bin/
   echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
   source ~/.zshrc
   ```

The executable will be available as `nowtime` command globally.

## Usage

Simply run the command:

```bash
./nowtime
```

Output example:
```
2025-08-06 14:54
```

The tool displays the current local time in `YYYY-MM-DD HH:MM` format.

## Development

This project is built with Rust. To run in development mode:

```bash
cargo run
```

## License

MIT License