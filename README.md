# Roach Modbus Tool

**Poll devices. Simulate slaves. Script the whole test.**

A desktop toolkit for engineers working with **Modbus TCP** and **Modbus RTU**. Poll a device as the master, simulate slaves before the hardware arrives, and turn repeated read/write checks into automated PASS/FAIL runs — in one app.

[![Latest release](https://img.shields.io/github/v/release/EricRoach9402/Public_Roach_Modbus_tool)](https://github.com/EricRoach9402/Public_Roach_Modbus_tool/releases/latest)
[![Download for Windows or Linux](https://img.shields.io/badge/download-Windows%20%7C%20Linux-0f766e)](https://mrroach.com/modbus/download)
[![Docs](https://img.shields.io/badge/docs-mrroach.com-334155)](https://mrroach.com/modbus/docs/)

[Official site](https://mrroach.com/modbus/) · [Download the 30-day trial](https://mrroach.com/modbus/download) · [Documentation](https://mrroach.com/modbus/docs/) · [Buy a license — US$79, one-time](https://buy.polar.sh/polar_cl_qHWQnKGI7f9rHowIymwAyNfayRNJO08c4vZ0r36hOAa) · [繁體中文說明](#繁體中文)

![Roach Modbus Tool in Poll mode](https://mrroach.com/modbus/assets/screenshots/poll.png)

<p align="center">
  <img src="https://mrroach.com/modbus/assets/screenshots/slave.png" alt="Slave mode — simulated Modbus device" width="48%">
  &nbsp;
  <img src="https://mrroach.com/modbus/assets/screenshots/script.png" alt="Script mode — automated test run" width="48%">
</p>

This repository hosts the **official Windows and Linux builds** (see [Releases](https://github.com/EricRoach9402/Public_Roach_Modbus_tool/releases)). It is not the application source tree.

## Features

**Poll, Slave, and Script live in the same app.** Switch mode as the job changes. One window cannot run Poll and Slave at the same time; open a second window if you need both (for example, Slave simulating a device while Poll or Script talks to it).

### Poll — read registers as values you understand

Connect as a **Modbus master** over TCP or RTU. Name each point, choose a format and a scale or value map, and the Engineering column can show `24.6 °C` instead of `246`, with the raw value beside it.

- Coils, discrete inputs, holding registers, and input registers (function codes 01, 02, 03, 04, 05, 06, 15, 16)
- Signed / unsigned, hex, binary, 32-bit long and float, 64-bit double, with selectable byte order
- Auto poll on an interval, plus manual read (F5) and write (F6)
- Several devices and several Slave IDs in one project (for example a TCP gateway with devices behind it)
- Live communication log with raw TX/RX frames in hex
- Projects saved as `.mbproj`. A save writes a new file and swaps it in, so a hard link to the project keeps the old content, the owner becomes the user who saved (permissions are kept), and a symbolic link is kept. In a folder you cannot write, a file you can write is saved in place instead

### Slave — test the master before the hardware arrives

Run a **local Modbus slave** with your own register map. Point a PLC, HMI, gateway, or another copy of this tool at it.

- TCP listen address under your control (`127.0.0.1` on this PC only, a specific adapter, or all interfaces) or RTU on a serial port
- Several simulated devices and Slave IDs at once, including a gateway-style layout (one listener, different unit IDs)
- Watch which addresses the master reads and writes (last access and count)
- Save the setup as a `.mbslave` project and reopen it for the next test
- Answers function codes 01–06, 15 and 16, plus 08 (diagnostics echo), 17 (report slave ID), 22 (mask write register), 23 (read/write multiple registers) and 43/14 (read device identification). Other codes get exception 01. One TCP listener takes up to 16 masters at a time; a 17th connection is closed and noted in the log.

### Script — turn a checklist into a test run

Build steps that read, write, wait, compare, and branch. Rerun the same cases after a firmware change and export the result.

- PASS / FAIL (and related) verdicts against expected values or ranges. With a `tolerance`, `"!="` means "outside expected ± tolerance", not "not equal": actual 99, `"!=" 100`, tolerance 5 is FAIL
- Variables: in the step editor type `0x0100+i` and OK saves `0x0100+${i}`; a script file written by hand must say `${i}` (a bare `i` is refused when the file opens)
- Flow control: If / Else, While, Repeat, subroutines, End Case / End Round
- Two channels, A and B, for gateway tests (write on one side, read back on the other)
- Scripts saved as JSON you can share
- Excel or CSV reports
- Unattended / CI runs: `--run-script`, optional `--report`, `--loops`, `--case`, and `--log`; the exit code is the result (0 Release PASS, 1 FAIL or BLOCKED, 2 could not run, a wrong option, or a report, `--log` or log-step file that could not be written in full (a full disk), 3 not licensed, 4 stopped by Ctrl+C, SIGTERM or SIGHUP: the report then holds the rounds that finished and says Release BLOCKED, and a JUnit report has a `Run interrupted` error). `--report`, `--log` and the script must be three different files, also through links. A script file holds one JSON object of plain text; a channel field with the wrong type or range (`"slave_id": "x"`, `"ip": " 127.0.0.1 "`, `"loop": 100000`) is refused with the field and its value

### Command line — one read or write from a shell

No window, the exit code is the result (0 done, 1 no answer or an exception, 2 a wrong option or a serial port that would not open, 3 not licensed: RTU after the trial). TCP works without a license, also after the trial.

```
RoachModbusTool --read  192.168.1.50 --fc 3 --address 0x0010 --count 3
RoachModbusTool --write 192.168.1.50:502 --fc 16 --address 16 --value 7,-1,0x10
RoachModbusTool --read  /dev/ttyUSB0 --baud 19200 --parity E --unit 5 --fc 1 --address 0 --count 8
```

Options: `--unit`, `--timeout` (ms), `--retries`, `--hex`, `--rtu-over-tcp`, and for a serial port `--baud --parity N|E|O --data --stop`. `RoachModbusTool --help` lists them all. `--write --unit 0` on a serial port (or with `--rtu-over-tcp`) is an RTU broadcast: every device takes it and none answers, so it is done once sent; `--read --unit 0` there is refused, since no device answers a broadcast. A report in a folder you cannot write is written into the existing file in place; a new report there fails and names the folder.

Sample scripts ship in the `scripts` folder of the Windows zip. Guides, a full command reference, worked examples, and a one-day training course are in the [documentation](https://mrroach.com/modbus/docs/).

## Download

The latest official build is on the [latest GitHub release](https://github.com/EricRoach9402/Public_Roach_Modbus_tool/releases/latest) and on the [download page](https://mrroach.com/modbus/download).

The version number is on the [latest release](https://github.com/EricRoach9402/Public_Roach_Modbus_tool/releases/latest) page and in the app's title bar. The links below always download the latest version.

| Platform | File | Link |
|---|---|---|
| Windows 10 / 11 (x64) | Portable zip (includes sample scripts) | [RoachModbusTool-windows-x64.zip](https://github.com/EricRoach9402/Public_Roach_Modbus_tool/releases/latest/download/RoachModbusTool-windows-x64.zip) |
| Windows 10 / 11 (x64) | Single `.exe` (same build) | [RoachModbusTool.exe](https://github.com/EricRoach9402/Public_Roach_Modbus_tool/releases/latest/download/RoachModbusTool.exe) |
| Linux (x86_64) | AppImage | [RoachModbusTool-x86_64.AppImage](https://github.com/EricRoach9402/Public_Roach_Modbus_tool/releases/latest/download/RoachModbusTool-x86_64.AppImage) |

SHA-256 checksums for each file are listed on the [release page](https://github.com/EricRoach9402/Public_Roach_Modbus_tool/releases/latest). Compare them before you run a new build:

```powershell
Get-FileHash .\RoachModbusTool.exe
Get-FileHash .\RoachModbusTool-windows-x64.zip
```

```bash
sha256sum RoachModbusTool-x86_64.AppImage
```

**Windows SmartScreen:** current builds are not code-signed yet. Your browser may ask you to keep the file anyway, and Windows may say “Windows protected your PC”. Choose *More info*, then *Run anyway*. Download only from [mrroach.com/modbus](https://mrroach.com/modbus/) or from this repository’s releases.

## Quick start

### Windows

1. Download `RoachModbusTool-windows-x64.zip` and unzip it to any folder (for example `D:\Tools\RoachModbusTool`).
2. Run `RoachModbusTool.exe`. There is nothing else to install.
3. The 30-day full trial starts on first launch. No account and no credit card.

### Linux (x86_64)

```bash
chmod +x RoachModbusTool-x86_64.AppImage
./RoachModbusTool-x86_64.AppImage
```

To use an RTU serial port, add your account to the `dialout` group, then log out and back in:

```bash
sudo usermod -aG dialout $USER
```

If the AppImage reports that FUSE is missing (common on Ubuntu 22.04+), install `libfuse2` (Ubuntu 22.04) or `libfuse2t64` (Ubuntu 24.04), or run `./RoachModbusTool-x86_64.AppImage --appimage-extract-and-run`. See [Troubleshooting](https://mrroach.com/modbus/docs/troubleshooting).

### First exchange (no hardware)

You can practise with two windows of the same app:

1. In the first window, click **Slave**, then **Listen**. It waits on `127.0.0.1:502` and serves a small holding-register table.
2. In the second window (it opens in **Poll**), click **Connect**. Auto poll starts, quality should show Good, and the log shows the raw frames.

On Linux, a normal user cannot listen on ports below 1024, so a new Slave project listens on `127.0.0.1:1502` instead (it keeps 502 when run as root, or when the system allows 502). Poll still connects to 502: in the Poll window, click ⚙ next to the device and set **TCP Port** to `1502` before you click **Connect**. Otherwise Connect reports that the connection was refused.

Then follow [Getting started](https://mrroach.com/modbus/docs/getting-started) and the [Poll](https://mrroach.com/modbus/docs/poll/), [Slave](https://mrroach.com/modbus/docs/slave/), and [Script](https://mrroach.com/modbus/docs/script/tutorial) guides. Sample projects used on the website can also be opened from the [download page](https://mrroach.com/modbus/download).

## Trial and license

- **30-day full trial** — Poll, Slave, and Script are all unlocked. No account and no credit card.
- When the trial ends, Poll, Slave and Script in the window lock until you enter a license key, and so do `--run-script` and RTU on the command line. A single TCP read or write from the command line (`--read` / `--write`) keeps working without a license.
- **US$79 once**, no subscription and no feature tiers. Pay through [Polar](https://buy.polar.sh/polar_cl_qHWQnKGI7f9rHowIymwAyNfayRNJO08c4vZ0r36hOAa), or choose **Help → License → Buy License…** in the app, then **Enter License…** to activate.
- **Single-user license.** The licensed person may activate it on up to **3 of their own computers**. It is not to be shared with other people. To move to a new computer, deactivate an old one (**Help → License → Remove License…**), or contact [mr.roach.company@gmail.com](mailto:mr.roach.company@gmail.com) to reset activations.
- The license does not expire by calendar date. Once activated, it works offline with no time limit; a computer without internet access can be activated with an offline license file. License scope, updates, and commercial use are set out in the [Terms of Use](https://mrroach.com/modbus/terms).

## System requirements

| | |
|---|---|
| Windows | Windows 10 or 11, 64-bit (x64). Portable `.exe`, no installer. |
| Linux | x86_64 AppImage, tested on Ubuntu and Debian. A graphical desktop is needed for the windowed app; `--run-script`, `--read` and `--write` do not need one. |
| Protocols | Modbus TCP and Modbus RTU (serial). |

macOS and ARM builds are not offered. Minimum RAM, CPU, and disk size are not specified in the public docs.

Each window supports up to 32 connections (32 Poll devices or 32 Slave listeners).

The main window needs about 1190 pixels of width after display scaling. On a 1920×1080 screen this fits at 150% scaling or less; at 175% or 200%, or on a screen narrower than 1280 pixels, the right end of the toolbar (Record, Trend) can fall off the screen. Memory: the program takes about 120 MB, plus about 5 KB per register row (a 20,000-row Poll project takes about 210 MB).

## Documentation

- [Documentation home](https://mrroach.com/modbus/docs/)
- [Getting started](https://mrroach.com/modbus/docs/getting-started) — install, license, first connection
- [Poll guide](https://mrroach.com/modbus/docs/poll/)
- [Slave guide](https://mrroach.com/modbus/docs/slave/)
- [Script tutorial](https://mrroach.com/modbus/docs/script/tutorial) · [Concepts](https://mrroach.com/modbus/docs/script/concepts) · [Command reference](https://mrroach.com/modbus/docs/script/reference/) · [Examples](https://mrroach.com/modbus/docs/script/examples/)
- [Command-line runs](https://mrroach.com/modbus/docs/script/command-line)
- [Troubleshooting](https://mrroach.com/modbus/docs/troubleshooting)
- [Training course](https://mrroach.com/modbus/docs/training/)
- [繁體中文文件](https://mrroach.com/modbus/docs/zh/)

## Support

- [Feedback](https://mrroach.com/modbus/feedback) — bug reports, feature requests, and licensing questions. Please include the app version (in the window title), your OS, and steps to reproduce.
- Email: [mr.roach.company@gmail.com](mailto:mr.roach.company@gmail.com)

## License

Roach Modbus Tool is commercial software by Mr.Roach, not an open-source project. Downloading or using the software means you agree to the [Terms of Use](https://mrroach.com/modbus/terms), [Privacy Policy](https://mrroach.com/modbus/privacy), and [Disclaimers](https://mrroach.com/modbus/disclaimer).

The trial is for evaluation. A paid license is a personal, single-user license for internal business or personal use, with the limits described in the Terms.

---

## 繁體中文

**Roach Modbus Tool** 是給 Modbus TCP／RTU 工程師的桌面工具：用 **Poll** 當主站讀寫設備，並把暫存器顯示成 °C、Hz 這類工程值；用 **Slave** 在本機模擬從站，硬體還沒到也能先測 PLC／HMI／閘道；用 **Script** 把手動檢查編成可重跑的自動測試，結果可匯出 Excel，也可在治具或 CI 用命令列執行。

- 官網：https://mrroach.com/modbus/
- 繁體中文文件：https://mrroach.com/modbus/docs/zh/
- 下載（30 天完整功能試用，不需帳號或信用卡；試用期滿後視窗的 Poll、Slave、Script 與命令列的 `--run-script`、RTU 需要授權，命令列單次 TCP `--read`／`--write` 不需授權）：https://mrroach.com/modbus/download
- 購買授權（US$79 一次買斷，無訂閱；單人授權最多 3 台自己的電腦；啟用後可永久離線使用，沒有網路的電腦可用離線授權檔啟用）：https://buy.polar.sh/polar_cl_qHWQnKGI7f9rHowIymwAyNfayRNJO08c4vZ0r36hOAa
- 命令列結束碼：`--run-script` 為 0 Release PASS、1 FAIL 或 BLOCKED、2 無法執行、參數錯誤，或報告、`--log`、Log 步驟記錄檔寫不完整（例如磁碟滿了）、3 未授權、4 被 Ctrl+C／SIGTERM／SIGHUP 中斷（報告只含已跑完的回合，Release 為 BLOCKED，JUnit 多一個 `Run interrupted` 錯誤）。`--report`、`--log` 和腳本必須是三個不同的檔案（經由連結也算）。腳本檔是只含一個 JSON 物件的純文字；通道欄位型別或範圍錯（`"slave_id": "x"`、`"ip": " 127.0.0.1 "`、`"loop": 100000`）會被拒絕並寫出欄位和值；`--read`／`--write` 為 0 完成、1 設備沒回應或回例外、2 參數錯誤或串口打不開、3 未授權（試用期後使用 RTU）。序列埠上 `--write --unit 0` 是 RTU 廣播，送出即完成；`--read --unit 0` 會被拒絕。存專案是寫出新檔再換上：專案的硬連結會留著舊內容，擁有者變成存檔的使用者（權限保留），符號連結保留；資料夾不能寫入但檔案可以寫時，改成直接寫進原檔。報表也一樣，資料夾不能寫入又沒有舊報表時，訊息會寫出是哪個資料夾。
- 不接硬體練習：開兩個視窗，一個 **Slave** 按 **Listen**，一個 **Poll** 按 **Connect**。Linux 一般使用者不能監聽 1024 以下的埠，Slave 預設改聽 `127.0.0.1:1502`，Poll 的裝置要按 ⚙ 把 **TCP Port** 改成 `1502`。
- Script 比對：`"!="` 加上 `tolerance` 是「不在 預期值 ± tolerance 之內」，不是「不等於」；例如實際 99、`"!=" 100`、tolerance 5 是 FAIL。
- Script 變數：步驟編輯器裡可直接打 `0x0100+i`，按 OK 會存成 `0x0100+${i}`；手寫的腳本檔必須寫 `${i}`，只寫 `i` 開檔時會被拒絕。
- 支援信箱：mr.roach.company@gmail.com

本倉庫只提供官方 Windows／Linux 建置檔與發行頁，**不含原始碼**。目前建置尚未程式碼簽章，Windows 可能出現「不明的發行者」或 SmartScreen 提示，請只從官網或本倉庫的 Releases 下載。系統需求與授權範圍以[英文說明](#system-requirements)與[使用條款](https://mrroach.com/modbus/terms)為準。
