# Security

## Report a problem

Please do not open a public issue for a security problem. Use **Report a
vulnerability** on the Security tab of this repository. Say which version you
use and how to reproduce the problem.

## What NETDownLow protects against

| Attack | Protection |
|---|---|
| A website sends a program instead of the document you clicked | The file must have the size your browser saw, and is saved under the name your browser gave it. A program in place of a document is handed back to the browser. |
| Scripts, documents with macros, shortcuts and other small files that act when opened | They always stay with the browser, which knows them and warns about them. |
| File names that hide what a file is | Hidden characters, long gaps and folder parts are removed. |
| Files the system acts on without a click (shortcuts, `desktop.ini` and others) | They are saved with `.download` at the end, so nothing reacts to them. |
| A DLL placed in the Downloads folder, to be loaded by a program there | DLLs are left to the browser. NETDownLow's own programs load only from the Windows system folder. |
| A website reaching into your home or company network | A download from the internet is never sent on to this computer or a private address, also not by changing DNS answers or by leading your browser there first. The same goes for every part of a video that a page, or a frame inside it, offers. |
| Someone on the network changing a download | Certificates are always checked, TLS 1.2 or later, and https never falls back to http, also not for the parts of a video. Programs over plain http, and insecure downloads that a secure page may have started, stay with the browser. |
| Going around your company's proxy and its checks | NETDownLow uses the same proxy as your browser. If it cannot, it leaves the download to the browser instead of connecting directly. |
| A program that poses as a video | What you save from a page always gets the ending of a video or sound file, whatever the page or the server calls it. Such a file does not start as a program. |
| A video made to freeze your computer (endless lists, huge or damaged parts) | Lists and parts are limited in number, size, memory and time, for one video and for all together. |
| One bad download taking the others down | Every download runs on its own. If one fails, the others go on. |
| Infected files | On Windows, the installed antivirus is asked before the file gets its name. If Windows cannot check a file, the browser downloads it. Files carry the "from the internet" mark, so SmartScreen and Gatekeeper check programs before they run. |
| A prepared partial file | Progress is kept in the user's private folder and tied to that exact file, not next to it in Downloads. |
| Overwriting your files | An existing file is never replaced. |
| Leaking keys and addresses | Logins and keys are not passed on to another site. Full addresses are not logged or stored in the file's mark. |
| Another website or extension using the helper | It answers only to the NETDownLow extension, and opens no network port. Web pages cannot read the list of your downloads. |
| Flooding | The number of downloads at once is limited. |

## What NETDownLow sees

- **Your downloads:** address, name, size and type, and which site the link was
  on.
- **The page in front, when you open the NETDownLow window there:** one look
  for videos and the page's title. It does not read passwords, cookies or what
  you typed. You can switch this off in the settings.
- **Only if you switch it on and your browser has asked you:** which videos the
  pages you open load, so that the icon can show a mark. This is kept in memory
  and forgotten when you leave the page.

Nothing of this is sent to us or anybody else. It does not work in private
windows. NETDownLow does not remove copy protection (DRM) and does not use your
logins.

## What it cannot protect against

- Malware that already runs under your user account.
- A harmful file that you open although your computer warns you, or that your
  antivirus does not know.
- Changes to downloads over plain http. Browsers have the same limit.

By default NETDownLow also downloads programs (such as `.exe` and `.msi` files)
and disc images from secure sites. The browser's own reputation check, which
comes when a download is complete, does not see those; your antivirus and
SmartScreen or Gatekeeper do. To keep the browser's check as well, switch on
**Let my browser download programs** in the settings.

## Check what you downloaded

Every release lists SHA-256 checksums. In PowerShell:
`(Get-FileHash .\<file>).Hash`
