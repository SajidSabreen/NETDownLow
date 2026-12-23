# NETDownLow for IT administrators

What you deploy: a helper program, and a browser extension that talks to it.

## 1. The helper

| | Windows | macOS |
|---|---|---|
| File | `NETDownLow-v<version>-x64.msi` | `NETDownLow-v<version>-macos.pkg` |
| Silent install | `msiexec /i NETDownLow-v<version>-x64.msi /qn` | `sudo installer -pkg NETDownLow-v<version>-macos.pkg -target /` |
| Goes to | `C:\Program Files\NETDownLow` | `/Library/Application Support/NETDownLow` |
| Remove | `msiexec /x NETDownLow-v<version>-x64.msi /qn` | `sudo "/Library/Application Support/NETDownLow/uninstall.sh"` |

Users cannot change the installed files. A newer MSI replaces an older one.
There is no service, no driver, no scheduled task, no open network port and
no automatic update: you decide when a new version is rolled out.

The macOS package is only offered once it has been signed and notarized.

## 2. The extension

**NETDownLow is not in the Chrome Web Store or Edge Add-ons yet.** Until it
is, the extension must be added by hand in Developer mode ("Load unpacked",
from the `extension` folder of the installation). Many companies block that,
rightly. In that case, wait for the store listing.

With a store listing, install it for everyone with the browser's own
`ExtensionInstallForcelist` policy, and use the store's extension ID.

If you restrict native messaging:

- `NativeMessagingBlocklist` = `*`: add `com.netdownlow.host` to
  `NativeMessagingAllowlist`.
- `NativeMessagingUserLevelHosts` = off: supported. The MSI and the .pkg
  register the helper for the whole computer.

What the extension may do, and when:

| Permission | Used for |
|---|---|
| `downloads`, `nativeMessaging`, `storage`, `notifications` | Taking downloads over and showing them. |
| `activeTab`, `scripting` | One look at the page in front, for videos, when the user opens the NETDownLow window there. |
| `webRequest`, with access to all sites | Only if a user switches on "Mark the icon when a page has a video" and agrees when the browser asks: noticing the videos that pages load. Kept in memory, never written down or sent anywhere. |

It reads no passwords, cookies or form fields. The rule `NoVideo` below
switches off every look at a page, for all users.

## 3. Rules

Windows: Group Policy or Intune, with `policy\NETDownLow.admx` and
`policy\en-US\NETDownLow.adml` from the release zip. They write to
`HKLM\SOFTWARE\Policies\NETDownLow`.
macOS: an MDM profile for `com.netdownlow`. A user's own settings under that
name are ignored.

| Name | Type | Effect |
|---|---|---|
| `Disabled` | on/off | The browser downloads everything itself. |
| `HttpsOnly` | on/off | No downloads over plain http, also not after a redirect. |
| `ProgramsInBrowser` | on/off | Programs, installers and disc images stay with the browser and its checks, too. (Scripts, documents with macros and shortcuts always do.) |
| `BlockedFileTypes` | text, `;` between | File endings, such as `iso;msi`. |
| `AllowedSites` | text, `;` between | Only these sites, with their subdomains. Every address on the way counts, so include the vendors' download servers. |
| `BlockedSites` | text, `;` between | Never these sites. |
| `NoVideo` | on/off | Videos on web pages are not looked for, offered or saved. |
| `InternalSites` | text, `;` between | Your own sites that are inside your network although their names do not show it, such as `files.example.com`. See below. |
| `MaxConnections` | 1 to 64 | Most connections for one download. |

What a rule refuses is handed back to the browser, so **a rule here does not
block a download; it only keeps NETDownLow out of it.** To block a site or a
file type, set it in the browser or on your gateway as well. (A video from a
web page is the exception: the browser has no download for it, so it is
simply not saved.)

**Internal sites.** A website on the internet must not reach into your network
through NETDownLow. Names such as `wiki`, `nas.local` or `files.corp` cannot
exist on the internet and count as internal by themselves. A name such as
`files.example.com` can, so if it leads to an address inside, NETDownLow
leaves plain http downloads from it to the browser, and does not fetch videos
that one of your pages keeps on another internal server. List those sites in
`InternalSites`. Downloads over https from your own sites work without it.

A rule that cannot be read counts as switched on (`InternalSites`: as empty).
Rules are read when the browser starts the helper: restart the browser after a
change.

**Recommended start:** `ProgramsInBrowser` and `HttpsOnly` on,
`MaxConnections` 16, and `NoVideo` on unless your users need it.

## 4. Network, data and logs

- Traffic goes from `ndl-host` to the sites users download from and, when a
  user opens the window on a page with a video, to that video's server to ask
  for its length and qualities. Nowhere else: no telemetry, no account. (The
  command line's `--edges` option, off by default, also asks the DNS services
  of Cloudflare and Google for the site's servers.)
- The computer's proxy settings are followed as the browser follows them: a
  proxy set by hand, by a configuration script, or found on the network
  (WPAD). NETDownLow never goes around a proxy. What it cannot use stays with
  the browser: a proxy that asks for a login, a SOCKS proxy, and on a Mac
  configuration scripts. Videos cannot be saved there.
- The computer's own certificate store is used, so a company certificate for
  TLS inspection works if it is installed there.
- **Data loss prevention and download inspection inside the browser do not
  see what NETDownLow downloads.** Inspection on the network or the endpoint
  does. If you depend on the browser's, use the rules above.
- Per user, in `%LOCALAPPDATA%\NETDownLow`: the progress of unfinished
  downloads (with their addresses, until they are done or removed), and a
  small log with site names but no full addresses. In
  `%APPDATA%\NETDownLow`: what was learned about line speed and servers. On a
  Mac, all of it is in `~/Library/Application Support/NETDownLow`.

See [SECURITY.md](SECURITY.md) for how downloads are protected.
