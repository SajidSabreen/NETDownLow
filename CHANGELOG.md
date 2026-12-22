# Changelog

## v1.0.0 - 2026-12-22

The first full release.

**Updating from v0.1.0:** double-click `install.cmd` from this version, then
click the NETDownLow icon once. It switches to the new version by itself, and
running downloads carry on.

### Faster

- **Up to 64 connections** (was 32) on servers that limit the speed of each
  connection. On our test server (256 KB/s per connection) a 96 MB file takes
  9 s. With 32 connections it takes 13 s, with one connection 6 min 24 s.
- **Downloads share one pool of connections.** The file closest to done goes
  first, and no connection sits idle.
- **Works on more sites.** NETDownLow asks for a file the way your browser
  does, and handles links that work only once.
- **Careful with strict servers.** Connections are opened only as fast as a
  server accepts them. After a refusal, NETDownLow asks once more later, then
  stops asking.

### Easier

- **New popup**, light and dark: the time left, a counter on the toolbar icon
  and a notification when a download is done.
- **A download is never lost.** Your browser keeps its copy on hold until
  NETDownLow has confirmed it gets the same file. If a site needs your login
  or allows only one connection, the browser carries on.
- **Plain words.** Each message says what happened and what you can do.
  Details, such as the speed of every connection, are one click away.
- **Settings:** switch NETDownLow off for a while, choose the smallest file
  size it handles, turn notifications on or off.
- **Paste a link** to download it.
- **Welcome page and setup guide** for the first minute.
- **Updates itself.** After installing a new version, opening NETDownLow is
  enough.
- Cancel asks before it deletes a download.

### Safer

- **Your browser's warnings stay.** A download your browser has doubts about,
  or an insecure download offered by a secure page, is never taken over.
- **Download servers learn less.** They get the name of the site a link was
  on, not the page's full address.
- **Less is kept.** When a download is done, its address is forgotten.
- NETDownLow cannot be switched on in private windows.
- Its own pages cannot load anything from the internet.

### Fixed

- The numbers in the popup froze while two or more downloads were running.
- Buttons in the popup could miss a click while a download was running.
- "Show in folder" did nothing after a browser restart.
- Partial files could stay behind in the Downloads folder.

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
