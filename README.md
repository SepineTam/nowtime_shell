# nowtime

[![English](https://img.shields.io/badge/README-English-blue.svg)](README.md)
[![中文](https://img.shields.io/badge/README-中文-red.svg)](README.zh_CN.md)

A simple command-line tool to display the current time.

## Installation

### Building from source

```bash
git clone https://github.com/sepinetam/nowtime_shell.git
cd nowtime_shell
cargo build --release
```

The executable will be located at `./target/release/nowtime`.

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