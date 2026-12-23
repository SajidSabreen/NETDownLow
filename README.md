<p align="center">
  <img src="docs/netdownlow-download-manager.png" width="860" alt="NETDownLow, a free download manager for Brave, Chrome and Edge on Windows. Its popup shows a download running on 64 connections.">
</p>

# NETDownLow: free download manager for Chrome, Brave and Edge

NETDownLow is a free download manager and download accelerator for Windows 10 and 11. It works inside Brave, Google Chrome and Microsoft Edge.

A browser downloads each file over one connection. When the server is slow, you wait. NETDownLow downloads the same file over up to 64 connections at once, so the download can use the full speed of your internet line. It also saves the video on a web page as one MP4 file.

- **Free.** No ads, no account, no tracking.
- **Nothing to learn.** You click a download in your browser, as you always do.
- **Never loses a download.** If NETDownLow cannot speed a file up, your browser downloads it as before.

<p align="center">
  <b><a href="../../releases/latest">Download NETDownLow for Windows</a></b><br>
  Windows 10 and 11 &middot; Brave, Chrome and Edge
</p>

## Contents

- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Save videos from web pages](#save-videos-from-web-pages)
- [How fast is it?](#how-fast-is-it)
- [How to install](#how-to-install)
- [Screenshots](#screenshots)
- [Is it safe?](#is-it-safe)
- [For companies](#for-companies)
- [Questions and answers](#questions-and-answers)
- [Known limits](#known-limits)
- [Uninstall](#uninstall)
- [Feedback](#feedback)
- [License](#license)

## What it does

- **Faster downloads.** Every file is split into parts that download at the same time, over up to 64 connections. NETDownLow adds connections only while each one adds speed, and stops when your line is full.
- **Saves videos from web pages.** Open the page, press play, click the NETDownLow icon and pick the quality. Works with video streams (HLS `.m3u8` and DASH `.mpd`) and plain video files. [More about videos](#save-videos-from-web-pages)
- **Pause and resume.** Pause a download and continue later. Downloads also continue after a crash or a browser restart.
- **Several downloads at once.** They share one pool of connections. The file closest to done goes first, and no connection sits idle.
- **Clear answers.** You see the time left. When a download is done, NETDownLow tells you in plain words what limited the speed: the website's server, your internet line, your network card or your disk.
- **Fits into your browser.** The toolbar icon counts running downloads and shows a tick when one is done. You get a notification too. Light and dark mode.
- **Polite to websites.** It opens connections only as fast as a server accepts them. When a server says no, it stops asking.
- **Your browser stays in charge when needed.** Downloads that need your login, small files, scripts, private windows and anything your browser has a warning about stay with the browser.

## How it works

<p align="center">
  <img src="docs/how-netdownlow-works.png" width="860" alt="How NETDownLow works: you click a download in your browser, NETDownLow fetches the file in many parts over up to 64 connections, and the finished file lands in your Downloads folder.">
</p>

1. **You click a download** in your browser, on any website.
2. **NETDownLow takes it over.** First it checks that it gets exactly the same file your browser was getting. Your browser keeps its own copy on hold until that is confirmed.
3. **The file comes in many parts**, at the same time. When a part is done, its connection helps with the biggest part that is left.
4. **The file lands in your Downloads folder**, like any other download.

NETDownLow has two pieces: a browser extension, and a small helper program on your PC that does the downloading. The setup file installs both.

## Save videos from web pages

<p align="center">
  <img src="docs/netdownlow-video-downloader.png" width="400" alt="The NETDownLow popup on a page with a video: choose the quality, such as 1080p, and whether to save it with sound, then click Download.">
</p>

1. **Open the page** with the video and press play.
2. **Click the NETDownLow icon.** It shows the video, its length and the qualities the website offers.
3. **Pick the quality** and click **Download**. The video arrives as one MP4 file in your Downloads folder.

What it can do:

- **Video streams:** HLS (`.m3u8`) and DASH (`.mpd`), also encrypted ones (AES-128). Plain video files too.
- **One file, full quality.** Many websites, such as Instagram and Facebook, keep picture and sound apart. NETDownLow puts them together without re-encoding.
- **With sound, without sound, or only the sound** (M4A).
- **Live streams:** record an HLS broadcast until it ends or you stop it.
- **Have the link already?** Click **+** and paste the `.m3u8` or `.mpd` address. The link button next to a video copies its address.

What it does not do: YouTube, videos with copy protection (DRM), and videos you can only watch after signing in. Please save only videos you are allowed to save.

## How fast is it?

<p align="center">
  <img src="docs/download-speed-test.png" width="860" alt="Download speed test with a 96 MB file from a server that limits each connection to 256 KB/s: one connection 0.25 MB/s (6 min 24 s), 8 connections 2.0 MB/s, 32 connections 7.4 MB/s, NETDownLow 10.6 MB/s (9 s).">
</p>

NETDownLow helps most when a website limits the speed of each connection. Many file hosts do that. It cannot make your internet line faster: if one connection already fills your line, the download takes the same time as in your browser.

| Test | One connection, like a browser | NETDownLow |
|---|---|---|
| Server limits each connection to 256 KB/s (96 MB file) | 6 min 24 s | **9 s** |
| Server limits each connection to 2 MB/s (48 MB file) | 24.0 s | **4.3 s** |
| Connections drop at random (48 MB file) | 16.0 s | **2.4 s** |
| Server answers slowly, 300 ms per request (32 MB file) | 11.2 s | **3.5 s** |
| Four files from four slow servers, all done | 16.1 s | **6.5 s** |

These are results from our own test server on one PC, with every file checked byte for byte. They are not a promise for every website. We have not compared NETDownLow with other download managers yet.

## How to install

You need Windows 10 or 11 (64-bit) and Brave, Google Chrome or Microsoft Edge, version 116 or later.

1. **Download** `NETDownLow-Setup-v<version>.exe` from the [Releases page](../../releases/latest).
2. **Open it and click OK.** It sets NETDownLow up for your Windows user. There is nothing to unzip and no admin rights are needed. A page opens that shows the last step.
3. **Add the extension to your browser.** Open the extensions page (`brave://extensions`, `chrome://extensions` or `edge://extensions`), switch on **Developer mode**, click **Load unpacked** and choose `%LOCALAPPDATA%\NETDownLow\extension`.
4. **Done.** A welcome page opens. Download files as you always do.

<p align="center">
  <img src="docs/netdownlow-setup-guide.png" width="520" alt="The NETDownLow setup guide: open your browser's extensions page, switch on Developer mode, click Load unpacked and choose the NETDownLow folder.">
</p>

Good to know:

- **Windows may say the publisher is unknown.** The programs are not code-signed yet. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256 checksum; compare it in PowerShell with `Get-FileHash .\NETDownLow-*.exe`.
- **Why Developer mode?** NETDownLow is not in the browser stores yet. Developer mode is how browsers let you add an extension from your own PC.
- **You can delete the setup file** after installing.

**Updating:** open the new setup file, then click the NETDownLow icon once. It switches to the new version by itself.

## Screenshots

<p align="center">
  <img src="docs/netdownlow-popup-downloading.png" width="270" alt="NETDownLow popup while downloading: 71 percent done, 15.8 MB/s on 64 connections, with a map of the file and the speed of every connection.">
  <img src="docs/netdownlow-popup-finished.png" width="270" alt="NETDownLow popup with finished downloads. It explains that the website's server limited the speed and that 64 connections were used.">
  <img src="docs/netdownlow-popup-dark-mode.png" width="270" alt="NETDownLow popup in dark mode.">
</p>

<p align="center">
  <img src="docs/netdownlow-settings.png" width="270" alt="NETDownLow settings: switch it on or off, choose the smallest file size, notifications, what to do about videos on pages, and a privacy summary.">
</p>

## Is it safe?

- **It does not use your passwords or cookies.** The extension sees your downloads. When you open its window, it looks once at the page in front of you, for videos; you can switch that off. It cannot be switched on in private windows.
- **Nothing leaves your PC.** What NETDownLow learns about your line and about download servers is stored on your PC only. Nothing is uploaded.
- **Your browser's warnings stay.** A download your browser has doubts about, or an insecure download offered by a secure page, is never taken over. Scripts, documents with macros and shortcuts always stay with your browser.
- **It makes sure it gets the right file.** NETDownLow only takes a download over when the server sends the same file your browser was getting. Otherwise the browser carries on.
- **Your antivirus looks first.** A file only appears under its name after your antivirus has checked it.
- **You get the kind of file you clicked.** A website cannot send a program in place of a document.
- **Secure connections are checked.** A secure (HTTPS) download is never switched to an insecure one.
- **Files are marked as downloaded.** They get the same Windows "this file came from the internet" mark as browser downloads, and file names are cleaned of tricks such as hidden extensions.
- **Little is told, little is kept.** A download server gets the name of the site a link was on, never the full page address. When a download is done, its address is forgotten.
- **The helper opens no network ports** and only works with the NETDownLow extension.

More in [SECURITY.md](SECURITY.md).

## For companies

There is an MSI package that installs for the whole PC, with rules for Group Policy and Intune. See [ENTERPRISE.md](ENTERPRISE.md), also for what does not work before the extension is in the browser stores.

## Questions and answers

### Is NETDownLow free?

Yes. It is free to use, with no ads and no account. It is not open source.

### Which browsers does it work with?

Brave, Google Chrome and Microsoft Edge, version 116 or later. Firefox is not supported.

### Does it work on Mac or Linux?

Not yet. NETDownLow is for Windows 10 and 11 (64-bit). A Mac version for Brave, Chrome and Edge is being worked on.

### Will it make every download faster?

No. It helps when the website's server is the slow part, which is common. If your internet line is already full, or a site allows only one connection, the download takes as long as in your browser.

### Why did my browser download the file instead?

NETDownLow leaves a download with your browser when the site needs you to be signed in, when the site allows only one connection, when the file is small or a script, when you chose another folder for it, or when your browser has a warning about it. If NETDownLow had already started on the file, the popup shows the reason. Nothing is lost: your browser carries on where it was.

### Can it download videos?

Yes, from many websites: open the page, press play and click the NETDownLow icon. It works with HLS (M3U8) and DASH streams and with plain video files. We tried it on Instagram, on Facebook and on our own test pages. Websites change, so it can stop working on one of them; tell us if that happens.

### Can it download YouTube videos?

No. YouTube does not allow it, so NETDownLow leaves YouTube alone.

### How do I open an M3U8 link?

An `.m3u8` address is not a video but a list of its parts. Click the NETDownLow icon, then **+**, and paste the address. NETDownLow fetches all parts and saves one MP4 file.

### Where are my files saved?

In your Windows Downloads folder. The popup has an **Open Downloads folder** button and a **Show in folder** button for each finished file.

### Can I pause and resume downloads?

Yes. You can also close the browser: the download continues from where it stopped the next time you open it.

### Is it an alternative to IDM or Free Download Manager?

It does the same job: it downloads files faster and can resume them. NETDownLow is free and has no ads. We have not measured it against Internet Download Manager (IDM) or Free Download Manager (FDM) yet, so we make no speed claim about them.

### How do I switch it off for a while?

Open the popup, click the settings icon and switch off **Speed up my downloads**. Your browser then downloads everything itself.

## Known limits

- Windows only.
- The extension is not in the browser stores yet, so it needs Developer mode.
- The programs are not code-signed yet.
- Downloads that need your login on a website stay with your browser. Videos that need it cannot be saved.
- Videos: no YouTube and no copy-protected videos. Subtitles are not saved.

## Uninstall

Remove NETDownLow on your browser's extensions page, then remove NETDownLow under **Installed apps** in the Windows settings. Your downloaded files are not touched.

## Feedback

Found a bug or have an idea? Open an issue in this repository. Please mention your Windows version, your browser and what the popup showed.

## License

NETDownLow is free to use, but it is not open source. You may not redistribute, sell, modify or reverse engineer it. Please share a link to this page instead of the file. See [LICENSE](LICENSE) for the full terms. The open-source libraries built into NETDownLow are listed, with their licenses, in `THIRD-PARTY-LICENSES.txt` inside each release.
