<p align="center">
  <img src="docs/logo.png" width="88" alt="NETDownLow logo">
</p>

<h1 align="center">NETDownLow</h1>

<p align="center">
  A download manager that learns how fast your line is, then plans every download around it.<br>
  For Brave, Chrome and Edge on Windows 10/11
</p>

<p align="center">
  <img alt="Platform: Windows 10/11" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6">
  <img alt="Status: preview" src="https://img.shields.io/badge/status-preview-orange">
  <img alt="License: free to use, no redistribution" src="https://img.shields.io/badge/license-free%20to%20use-lightgrey">
</p>

---

Browsers download a file over a single connection, so one slow server or one
throttled connection holds the whole download back. NETDownLow measures your
line, opens as many connections as it takes to fill it, keeps every one of
them busy until the last byte, and tells you what held a download back when it
could not go faster.

<p align="center">
  <img src="docs/popup.png" width="400" alt="NETDownLow popup: a download on 16 connections, with the file map and each connection's speed">
</p>

## Download

Get the latest `NETDownLow-v<version>-windows-x64.zip` from the
[**Releases page**](../../releases/latest). Each release lists the file's
SHA-256 checksum; you can compare it in PowerShell with
`Get-FileHash .\NETDownLow-*.zip`.

## Install

1. Unzip the download and double-click **`install.cmd`**. It sets NETDownLow
   up for your Windows user; no admin rights are needed.
2. Open your browser's extensions page (`brave://extensions`,
   `chrome://extensions` or `edge://extensions`), switch on **Developer mode**,
   click **Load unpacked** and choose the folder the installer shows
   (`%LOCALAPPDATA%\NETDownLow\extension`).
3. Pin the NETDownLow icon. A green dot in its popup means it is connected.

That's it: downloads over 1 MB that you start in the browser are now handled
by NETDownLow and saved to your Downloads folder. You can delete the unzipped
folder afterwards.

> The programs are not code-signed yet, so Windows may say the publisher is
> unknown. Choose **More info** and **Run anyway** if the checksum matches.

## Features

- **Learns your line.** Works out how fast your internet connection really is
  and opens as many connections as it takes to fill it, up to 32 when a server
  limits each one. It backs off when a server asks it to.
- **No idle connections.** When a connection finishes its part, it at once
  helps with the biggest part still left. A stuck last part is raced by
  another connection, so downloads don't hang at 99%.
- **See every connection.** Click **N connections** under a download to watch
  each connection live, with a map of the file.
- **Tells you what limits your speed:** your network card, your internet line,
  the server or your disk, and what to do about it.
- **Resumes** after crashes, pauses and browser restarts. Clicking the same
  link again continues the download instead of starting a copy.
- **Hands back what it can't do.** Downloads that need your login on a
  website, private windows and small files stay with the browser.
- **Command line too:** `ndl.exe get <URL>` downloads, several URLs at once run
  as a smart queue, and `ndl.exe doctor` checks your PC (for example, a network
  card locked to 100 Mbps).

## Performance

Measured with a test server on the same PC that imitates real-world server
behaviour, with every file checked byte for byte. These are test results, not
promises for every site.

| Test | One connection (like a browser) | NETDownLow |
|---|---|---|
| Server limits each connection to 2 MB/s (48 MB) | 24.0 s | **4.1 s** |
| Connections cut at random (48 MB) | 15.9 s | **2.3 s** |
| 300 ms server delay (32 MB) | 11.1 s | **3.3 s** |
| Four files from four slow servers, all done | 16.2 s | **6.0 s** |

The four-file result is with your line already learned, as after a few
downloads; on the very first run it was 7.3 s. First real-world use: a 290 MB file from a server that limits each connection
to about 266 KB/s finished in 90 s on 16 connections. At that rate, one
connection would need about 18 minutes.

## Security and privacy

- **No access to your pages or cookies.** The extension only sees downloads.
  It talks to the NETDownLow helper on your PC, which opens no network ports
  and only works with the NETDownLow extension.
- **Safe downloads.** Secure (HTTPS) connections are always checked, and a
  secure download is never switched to an insecure one. File names are cleaned
  of tricks such as hidden extensions, and downloaded files get the same
  Windows "downloaded from the internet" warning as browser downloads.
- **The right file.** Before taking over a download, NETDownLow makes sure the
  server sends the same file the browser was about to save; otherwise the
  browser downloads it.
- **Your data stays on your PC.** What NETDownLow learns about your network and
  the sites you download from is stored only on your PC. Nothing is uploaded.

## Requirements

- Windows 10 or 11, 64-bit.
- Brave, Google Chrome or Microsoft Edge (version 116 or later).

## Known limitations

- Windows only, for now.
- The extension has to be loaded in Developer mode until it is published in
  the browser stores.
- Downloads that need your login on a website stay in the browser.

## Uninstall

Remove NETDownLow on your browser's extensions page, then double-click
**`uninstall.cmd`** in the unzipped release folder.

## Feedback

Found a bug or have an idea? Open an issue on this repository. Please mention
your Windows version, your browser and what the popup showed.

## License

NETDownLow is free to use, but it is not open source. You may not
redistribute, sell, modify or reverse engineer it; please share a link to this
page instead of the file. See [LICENSE](LICENSE) for the full terms. The
open-source libraries built into NETDownLow are listed, with their licenses, in
`THIRD-PARTY-LICENSES.txt` inside each release.
