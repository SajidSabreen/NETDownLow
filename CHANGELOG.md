# Changelog

## v0.1.0 - 2026-12-22

First preview release, for Windows 10/11.

### New

- **Learns your line.** NETDownLow works out how fast your internet
  connection really is and plans every download around it: it opens as many
  connections as it takes to fill your line (up to 32 when a server limits
  each connection) and backs off when a server asks it to.
- **No idle connections.** When one connection finishes its part, it
  immediately helps with the biggest part still left, and a stuck last part
  is raced by another connection.
- **Browser extension** for Brave, Chrome and Edge. Downloads over 1 MB are
  handled by NETDownLow, and the popup shows every connection live, with a map
  of the file.
- **Tells you what limits your speed:** your network card, your internet
  line, the server, or your disk, with what to do about it. `ndl doctor`
  checks your PC (for example, a network card locked to 100 Mbps).
- **Resumes** after crashes, pauses and browser restarts.
- **Smart queue** on the command line: the files closest to done finish
  first, and files from different servers run side by side.
- **One-click installer** for your Windows user, no admin rights needed.

### Security and privacy

- Secure connections are always checked; a secure download is never
  redirected to an insecure one, and your browser cookies are never sent to
  another site.
- File names are cleaned of tricks (hidden extensions, reserved names), and
  downloaded files get the same Windows "downloaded from the internet"
  warning as browser downloads.
- The browser helper opens no network ports and only works with the
  NETDownLow extension. What NETDownLow learns about your network stays on
  your PC.

### Known limitations

- Windows only. The extension must be loaded in Developer mode for now, and
  the programs are not code-signed yet, so Windows may say the publisher is
  unknown.
- Downloads that need your login on a website stay in the browser.
