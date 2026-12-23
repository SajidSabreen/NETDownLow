# Changelog

## v1.2.1 - 2026-12-23

Safer. We tried again to break NETDownLow, and fixed what we found.

**Updating:** open the new setup file, then click the NETDownLow icon once.

### Fixed

- The browser's extensions page no longer lists an error about "host
  permissions". It did no harm.
- Two files that come from the same address are both saved, and a file that
  arrives very fast is no longer saved twice.
- You get the video quality you picked, also when a website gives the same
  data rate for all of them, and the sound that plays on every device.
- Streams made with Apple's tools no longer have small errors in the picture,
  and slide shows without sound keep their right length.
- Recordings of live broadcasts: when pieces cannot be fetched, picture and
  sound stay together, the gap keeps its real length, and NETDownLow tells you
  how much is missing. Broadcasts whose newest piece comes a moment late are
  recorded, too.
- Streams whose clock jumps in the middle no longer get a long pause there.
- The progress of a video no longer jumps ahead and back again.
- Files get the name your browser shows for them.
- If your browser asks you where to save a file and you choose another folder,
  the browser keeps that download.
- A paused download keeps what it has when another file with the same name
  comes in.

### Safer

- **Scripts, documents with macros and shortcuts always stay with your
  browser**, which knows them and warns about them. Programs from secure sites
  are downloaded as before; a setting leaves them to your browser, too.
- **Insecure downloads** are only taken over from an insecure page, or if you
  paste the link. Your browser warns about the others.
- A website cannot get NETDownLow into your network by sending your browser
  there first, or with a frame inside another page.
- A video that was refused for your safety is not offered to your browser
  either.
- Very long file names are shortened, because Windows does not check files
  with very long names for viruses. If a file cannot be checked, your browser
  downloads it.
- A website can no longer stop your running downloads with an endless
  address, or fill the memory with a video made for that.
- Web pages cannot get at the list of your downloads, even if one breaks out
  of its place in the browser.

## v1.2.0 - 2026-12-23

Videos.

**Updating:** open the new setup file, then click the NETDownLow icon once.

### Save the video on a page

- **Open the page, press play, click the NETDownLow icon** and pick the
  quality. The video arrives as one MP4 file in your Downloads folder.
  Picture and sound that a website keeps apart are put together. Nothing is
  re-encoded, so no quality is lost.
- **With sound, without sound, or only the sound** (an M4A file).
- **Streams:** HLS (.m3u8) and DASH (.mpd), also encrypted ones (AES-128),
  and plain video files. Tried on Instagram, Facebook and our own test pages.
- **Live broadcasts** (HLS) can be recorded until they end or you stop. A
  recording that was cut short is kept.
- **Copy the video's address** with the link button, or paste an .m3u8 or .mpd
  link under "+".
- **A mark on the icon when a page has a video.** Off by default: for this,
  NETDownLow has to see what the pages you open load. Your browser asks you
  first.
- Command line: `ndl get <link>` with `--list`, `--quality`, `--only` and
  `--record-for`.
- **Not possible:** YouTube, videos with copy protection (DRM), and videos that
  need your login.

### Safer

- A website can no longer lead a download into your own network behind a
  proxy, or by changing its address after your browser looked it up.
- Your company's proxy is found the way your browser finds it, and never gone
  around.
- If one download runs into an internal error, the others go on.
- For companies: rules to switch videos off and to name internal sites.

## v1.1.0 - 2026-12-23

Safer, and easier to install.

**Updating:** open the new setup file, then click the NETDownLow icon once.
Downloads that were half finished start over once, because their progress is
now kept in a safer place.

### Easier to install

- **One setup file.** Nothing to unzip and no admin rights. NETDownLow is
  listed under "Installed apps", where you can remove it.
- **For companies:** an MSI package for the whole PC, rules for Group Policy
  and Intune, and a guide for administrators.
- Starts on PCs without the Microsoft Visual C++ runtime.

### Safer

- **Checked by your antivirus** before a file appears under its name.
- **You get the kind of file you clicked.** A website can no longer send a
  program in place of a document.
- **Harmless names.** Files that Windows acts on without a click, such as
  shortcuts and desktop.ini, get ".download" at the end. Names can no longer
  hide the real file type behind blanks.
- **No detours into your network.** A download from the internet cannot be
  sent on to your own PC or to devices in your network.
- **Programs over insecure connections, and DLL files, stay with your
  browser.** A new setting leaves all programs to your browser.
- If your browser warns about a file after the download began, it goes back to
  the browser.
- An existing file is never replaced, also not one that appears during the
  download.
- A half-finished file placed in the Downloads folder by somebody else is no
  longer continued.
- Keys given for one website are not passed on when it redirects.
- The programs no longer load DLL files lying next to them.
- Command line: a file with the wrong checksum is not kept.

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
