<div align="center">
    <h1>Conky For Linux Mint</h1>
    <p>There's no place like <b><code>~</code></b> !</p>
    <p>
    <img src=".pictures/dotfiles.png" width="400">
    </p>
</div>

## Table of Contents

- [Screenshots](#screenshots)
- [Introduction](#introduction)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Customization](#customization)
- [Credits](#credits)
- [License](#license)

## Screenshots

![Conky Screenshot](.pictures/conky.png)

## Introduction

This repository contains a modular Conky setup for Linux Mint, providing widgets for system stats, network speed, crypto prices, news, TCP/TOR connections, and calendar/todo integration.

## Features

- System monitor (CPU, RAM, disk, temps, network, processes, fans, resources, IP info)
- Internet speed widget (Fast.com-based)
- Crypto coin prices (CoinMarketCap API)
- Hacker News headlines
- TCP/TOR connection monitor
- TODO/calendar widget (Khal integration)
- One script to launch all modules

## Installation

1. Clone this repository:
   ```sh
   git clone https://github.com/inversemaha/Conky-For-Linux-Mint.git
   cd Conky-For-Linux-Mint
   ```
2. Place the files in a directory of your choice (e.g., `$HOME/.bin/conky/`).
   - If you use a different directory, update the paths in `start.sh` accordingly.
3. Make scripts executable:
   ```sh
   chmod +x *.sh
   ```
4. Install dependencies:
   - Conky 1.10+
   - Python 3, `requests` (for `coin_price.py`)
   - `curl`, `awk`, `jq`, `sensors`, `khal`

## Usage

1. Edit `start.sh` if your install path differs.
2. Run:
   ```sh
   ./start.sh
   ```
3. (Optional) Add `start.sh` to your session autostart for automatic startup.

## Customization

- Edit any config file to change appearance, update intervals, or data sources.
- Adjust window positions via `gap_x`, `gap_y` in each config.
- Update API keys in `coin_price.py` if needed.

## Credits

- Crypto price script adapted from CoinMarketCap API examples.
- Speedtest script by Héctor Molinero Fernández ([hectorm/fast-cli](https://github.com/hectorm/fast-cli)).
- Inspired by and adapted from [hrshadhin's dotfiles and conky configs](https://github.com/hrshadhin).

## License

GPL-3.0 for configs and scripts unless otherwise noted in file headers.