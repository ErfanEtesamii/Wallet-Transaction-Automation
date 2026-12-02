# Wallet-Transaction-Automation

A UI-based automation script for repetitive wallet transaction workflows, written in Python. It drives the browser with pyautogui, tracks per-wallet progress in an Excel file and keeps transaction counts across several chains.

> **Archived snapshot.** I built this as a personal challenge to see how far desktop automation can go on a real workflow. It relies on screen coordinates and pixel colors that were valid at the time, and the target sites' UIs have most likely changed since. It is not a current production integration and not intended for practical use.

## What it does

- Switches between wallets in Keplr and Rabby.
- Fills in transaction URLs and amounts.
- Detects UI states with pixel checks and retries fragile actions.
- Saves wallet progress to Excel after every cycle and resumes from the recorded counts.
- Sends optional, rate-limited Telegram log messages for important events.

## How it works

The script reads wallet records from an Excel file and picks an incomplete wallet at random. It switches to that wallet in the browser, opens the transfer flow and automates the approval and confirmation steps using the recorded coordinates and color checks. After each wallet it writes the updated counters back to the spreadsheet, so progress survives an unexpected stop.

## Project structure

```
Wallet-Transaction-Automation/
  main.py               thin entry point
  src/
    app.py              the automation loop (TxAutomationApp)
    config_loader.py    config.json and .env loading and validation
    wallet_selector.py  Excel-backed wallet queue
    telegram_logger.py  rate-limited Telegram notifier
    ui_automation.py    pyautogui / pyperclip wrapper
    utils.py            retry decorator, interruptible wait helper
  config.json
  requirements.txt
  .env.example
  data/                 wallets spreadsheet goes here
  logs/                 app.log and screenshots/
```

## Excel format

| Column | Meaning |
|---|---|
| `name` | Wallet name |
| `HoleskyTransaction` | Current Holesky count |
| `BabylonTransaction` | Current Babylon count |
| `XionTransaction` | Current Xion count |
| `SeiTransaction` | Current Sei count |
| `Done` | `1` when the wallet is finished |

On startup the app checks that the sheet exists and has all of these columns instead of failing halfway through a run.

## Configuration

- `config.json` holds the non-secret settings: Excel path, log and screenshot paths, UI coordinates, expected pixel colors, amounts, target transaction limits and `auto_shutdown`.
- `.env` holds secrets (`TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID`). It is git-ignored; `.env.example` shows the format.

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env     # then fill in TELEGRAM_TOKEN and TELEGRAM_CHAT_ID
python main.py
```

Put the wallets spreadsheet at the path set in `config.json` (default `data/UnionTransactionChains2.xlsx`) before running.

## Controls

- `F8`: pause or resume.
- `ESC`: stop safely.

If hotkey polling is not available (for example no input-hook permission), the app logs a warning once and keeps running; the hotkeys just do not work for that session.

## Safety notes

- No secrets in the source code. Telegram credentials live in `.env`.
- Coordinate-based UI automation is sensitive to resolution, zoom and layout. Do not use the mouse and keyboard for anything else while it runs.
- The end-of-run shutdown and Chrome-kill prompt is **off by default**. Set `"auto_shutdown": true` in `config.json` only on a machine where closing every Chrome window and shutting down is really what you want (Windows only).