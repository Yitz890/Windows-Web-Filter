# Local Web Filter

**A locally controlled internet filter for Windows: no account, no subscription, no outside filtering service.**

Local Web Filter is a single `filter.exe` that installs a parental web filter for one Windows account. You choose the websites, blocked sites show your own block page, and a parent can approve a site for a few minutes, a custom time or forever with a PIN. While it's locked, the filter can't be stopped or removed without your removal PIN, even from an administrator account.

Made by **yitz**.

## Download

**To download the filter, [click here](https://github.com/Yitz890/Windows-Web-Filter/releases/download/Bugs_Fixes/filter.exe).**

> ⚠️ **Windows Defender will flag the app.** This is expected. See [Windows Defender warning](#windows-defender-warning) for how to allow it and why it happens.

---

## Contents

- [Features](#features)
- [Download](#download)
- [Getting started](#getting-started)
- [Windows Defender warning](#windows-defender-warning)
- [Everyday use](#everyday-use)
- [The block page](#the-block-page)
- [How it works](#how-it-works)
- [Security and limits](#security-and-limits)
- [Uninstalling and recovery](#uninstalling-and-recovery)
- [Building from source](#building-from-source)
- [Project structure](#project-structure)
- [FAQ](#faq)

---

## Features

**Filtering**
- **Two modes:** *Block everything except allowed websites* (allowlist) or *Allow everything except blocked websites* (blocklist).
- **Main-site matching:** `open.spotify.com` counts as `spotify.com`, and `google.com/search` counts as `google.com`.
- **Allowed sites work fully:** a page you allow can load its own images, scripts and fonts from other domains (for example a CDN), while pages and frames from those domains stay blocked.
- **YouTube embeds:** you can block youtube.com while still letting YouTube videos play inside other websites.
- **Home network untouched:** printers, casting and other devices on your network keep working.

**Access with a PIN**
- **Your own block page:** blocked sites show your block page at the site's own address, including HTTPS sites.
- **Timed approvals:** approve a site from the block page or the app for **5, 10, 15, 20 or 30 minutes**, a **custom** time, or **forever**.
- **Approvals really end:** when the time is up, open connections to the site are closed within seconds, so the next click shows the block page.

**Protection**
- **Starts with Windows:** two services (filter and guard) restart each other within seconds.
- **Self-repairing:** the guard puts back the proxy settings, firewall rules, certificate, permissions and Start-menu shortcut if they're changed.
- **Locked by default:** administrators can't stop, reconfigure or delete the services, or change the program folder, without the **removal PIN** or the **recovery key**.
- **Forced through the filter:** Windows Firewall rules make the filtered account's internet go through the filter, so other browsers, portable apps and proxy changes don't get around it.
- **Runs in Safe Mode too.**

**App**
- **One file:** a single `filter.exe` with a built-in setup wizard and management app (light and dark mode).
- **Search "filter"** in the Start menu to open it.
- **Manage everything in the app:** websites, approvals with live countdowns, mode, YouTube, PINs, a new recovery key, the block page, updates and uninstall.
- **No PowerShell, no extra downloads, works offline.**

---

## Getting started

### Requirements
- Windows 10 or 11 (64-bit)
- An administrator account, used by the parent
- A separate Windows account for the child, ideally a **standard** (non-administrator) account
- Microsoft Edge (included with Windows) to show the app window; Chrome or your default browser is used if Edge is missing

### Install
1. Download `filter.exe` from here: [https://github.com/Yitz890/Windows-Web-Filter/releases/download/Filter/filter.exe](https://github.com/Yitz890/Windows-Web-Filter/releases/download/Filter/filter.exe)
2. Optional: list the websites you want to allow in `allowed_sites.txt`, one per line. Setup prefills them.
3. Double-click `filter.exe` and approve the administrator prompt.
4. Follow the wizard:
   1. **Account:** choose the account to filter. If it's an administrator, setup offers to make it a standard user.
   2. **Websites:** choose the mode and type or paste websites.
   3. **PINs:**
      - **Website access PIN** (4 digits): typed on the block page to approve sites.
      - **Removal PIN** (4–12 digits): unlocks the app and uninstalls. Use 10–12 digits.
   4. **Review**, then **Install**.
5. **Write down the recovery key** shown at the end. It is shown only once.
6. Sign the filtered account out of Windows and back in.

> Windows SmartScreen may say "Windows protected your PC". Click **More info → Run anyway**. If Windows Defender blocks or removes the file, see the next section.

---

## Windows Defender warning

Windows Defender (Microsoft Defender Antivirus) will most likely flag `filter.exe` when you download or run it.

### How to allow it
1. When the Windows Security notification appears, **tap the notification**.
2. Under the detected item, open **Actions**, choose **Allow on device**, then click **Start actions**.
3. If you missed the notification, open **Windows Security → Virus & threat protection → Protection history**, select the `filter.exe` entry, and choose **Actions → Allow on device**.
4. Run `filter.exe` again (download it again if Defender deleted it).

Only do this for `filter.exe` downloaded from this repository's releases.

### Why this happens
Defender doesn't know who made this app, and several things it does look like what malware does, even though here they're done on purpose, by a parent, on their own PC:

- **It isn't code-signed.** The EXE has no digital signature from a verified publisher, so Windows shows "Publisher: Unknown" and treats it as untrusted.
- **It's new and rare.** Defender and SmartScreen trust files that many people have downloaded safely. A newly built EXE has no such reputation, and every new version starts again from zero.
- **It changes another account's internet settings.** It sets the filtered account's proxy and locks the proxy settings page. Some malware does the same to spy on browsing.
- **It installs a trusted certificate.** To show the block page on HTTPS sites, it adds a certificate made only for that PC to Windows' trusted list. That's also how traffic-snooping software works.
- **It adds firewall rules and system services,** and starts them with Windows.
- **It's built to be hard to remove.** Locked permissions, services that restart each other, and self-repair are exactly what antivirus programs look for in malware that resists removal.
- **It's written in Go.** Many malware samples are also Go programs, so Defender's heuristics are stricter with unsigned Go EXEs.

None of this sends any data anywhere: the filter works entirely on the PC, and the full source code is in this repository.

**What would fix the warning for good:** signing the EXE with a code-signing certificate (for example from Microsoft's Artifact Signing service) and submitting the file to Microsoft as a false positive at <https://www.microsoft.com/wdsi/filesubmission>.

---

## Everyday use

Open **Local Web Filter** from the Start menu (search "filter") and enter your removal PIN or recovery key. The app stays unlocked while the window is open and locks again when you close it.

| Tab | What you can do |
|---|---|
| **Websites** | Allow a site for 5/10/15/20/30 minutes, a custom time or forever. See every approval with a live countdown, add 15 minutes, or end it now. Edit the **Always allowed** and **Always blocked** lists. |
| **Settings** | Change the filtering mode, the YouTube option, the website access PIN, the removal PIN, the recovery key and the block page. Update and uninstall. |
| **About** | Status, version, the filtered account, and whether the Start-menu shortcut exists. |

To update, run a newer `filter.exe`, unlock it, and click **Update** in Settings. Your settings, PINs, websites and approvals are kept.

---

## The block page

Blocked pages show the built-in block page. To use your own, open **Settings → Block page → Edit in Notepad**, or place a `block_page.html` next to `filter.exe` before installing.

The filter fills in a few placeholders and adds information about the blocked site:

| Value | Meaning |
|---|---|
| `{{SITE}}` | The blocked main domain, e.g. `spotify.com` |
| `{{URL}}` | The full address that was blocked |
| `{{MODE}}` | `allowlist` or `blocklist` |
| `window.LWF.site` / `.url` / `.api` | The same information for scripts, plus the address to send approvals to |

To approve a site from your page, `POST` JSON to `window.LWF.api`:

```js
fetch(window.LWF.api, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ site: LWF.site, pin: '1234', minutes: 30 })   // or { ..., permanent: true }
});
```

The PIN is checked by the filter itself and is never stored in the page. After 5 wrong PINs, approvals pause for 5 minutes, then longer each time.

---

## How it works

```
 Filtered account's browser
          │  (system proxy, locked by policy)
          ▼
 ┌──────────────────────────┐     allowed ──► direct, private tunnel (never decrypted)
 │  Filter service          │
 │  127.0.0.1:18765         │     blocked ──► block page at the site's own address
 │  runs as LocalService    │                 (certificate made only for this PC)
 └──────────────────────────┘
          ▲
 Windows Firewall: the filtered account may only reach the internet through the filter
          ▲
 ┌──────────────────────────┐
 │  Guard service (SYSTEM)  │  restarts the filter, repairs settings, holds the lock,
 │  127.0.0.1:18766         │  unlocks only with the removal PIN or recovery key
 └──────────────────────────┘
```

- **Proxy:**
  - The filtered account's Windows proxy points to the filter, and policy locks the proxy settings page.
  - Original settings are backed up and restored on uninstall.
- **Firewall:** per-account outbound block rules cover all internet addresses, except the home network and the filter on the PC itself.
- **HTTPS:**
  - Setup creates a certificate authority unique to that PC and trusts it.
  - Only **blocked** sites are answered with it, to show the block page.
  - Allowed sites pass through a normal encrypted tunnel that the filter can't read.
- **YouTube embed mode:** only `youtube.com/embed/...` frames, and requests made from inside them, are allowed. The YouTube site, `youtu.be` links and YouTube's saved app copy (service worker) are blocked, and the saved copy is removed from the browser.
- **Approvals:** stored with an expiry time. Every 3 seconds, the filter closes connections to sites that are no longer allowed.
- **Lock:** while locked, the services, their registry settings and the program folder are owned by SYSTEM and read-only for administrators. Unlocking asks the guard, which checks the PIN or recovery key and restores rights for up to 30 minutes.
- **App window:**
  - The app is a local web interface served by `filter.exe` on a random loopback port, protected by a one-time token.
  - It's shown in an Edge "app" window with password saving turned off.

### Files and locations

| Path | What's there |
|---|---|
| `C:\Program Files\Local Web Filter\filter.exe` | The program (also runs both services) |
| `…\allowed_sites.txt`, `…\blocked_sites.txt` | Website lists, one domain per line |
| `…\block_page.html` | Your custom block page (optional) |
| `…\config.json` | Mode, YouTube option and the website access PIN hash |
| `…\install.json` | Filtered account, backups, removal PIN and recovery key hashes (administrators/SYSTEM only) |
| `…\state\` | Approvals, logs (`service.log`, `guard.log`), list backups |
| `…\ca\` | This PC's block-page certificate |
| `%ProgramData%\Microsoft\Windows\Start Menu\Programs\Local Web Filter.lnk` | Start-menu shortcut |

PINs and the recovery key are stored only as salted PBKDF2-SHA256 hashes.

---

## Security and limits

- **Use a standard account for the child.** Against a standard user, the PIN really is the only way to remove the filter. An administrator with enough skill can still take ownership of files and registry keys in Safe Mode, reset Windows, or use System Restore. Preventing that would need a Microsoft-signed kernel driver.
- **Unlocking has no lockout.** Wrong removal PINs and recovery keys can be retried right away, so use a long removal PIN (10–12 digits). The website access PIN on the block page *does* pause after 5 wrong tries.
- **Unsigned EXE:** the administrator prompt shows "Publisher: Unknown", and SmartScreen and Microsoft Defender will warn (see [Windows Defender warning](#windows-defender-warning)). Signing the EXE with a code-signing certificate issued to "yitz" fixes this.
- **Some sites need extra domains:** in allowlist mode, if an allowed site doesn't load fully, add the domains it depends on to **Always allowed**.
- **Other devices aren't filtered:** the filter protects one Windows account on one PC. Phones, tablets and other computers need their own protection.

---

## Uninstalling and recovery

1. Open Local Web Filter and unlock it with the **removal PIN** or the **recovery key**.
2. Go to **Settings → Uninstall** and confirm.

Everything is removed and the original network settings are restored. Your website lists are saved to a **Local Web Filter backup** folder on your Desktop.

If you've lost the removal PIN, enter the **recovery key** in the unlock box instead. There's no way to remove the filter through the app without one of the two.

---

## Building from source

You need **Go 1.24+**. There are no third-party Go modules: everything uses the standard library and Windows system DLLs.

**On Windows:**

```cmd
build.cmd
```

**From Linux or macOS (cross-compile):**

```bash
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags "-H windowsgui" -o filter.exe .
```

`rsrc_windows_amd64.syso` holds the icon, version information and the administrator manifest, and is linked in automatically. To rebuild it after editing `app.rc`, `app.manifest` or `app.ico`:

```bash
llvm-windres --target=pe-x86-64 -O coff -i app.rc -o rsrc_windows_amd64.syso
```

**Preview the app window on Linux or macOS** (runs with a pretend backend; nothing is installed):

```bash
go run . -ui setup     # setup wizard
go run . -ui manage    # management app (test removal PIN: 0090)
# then open the address written to /tmp/lwf-ui-url.txt
```

**Run the filter core on Linux or macOS** for testing:

```bash
go run . -dir /tmp/lwf -mode allowlist -pin 1234
curl -x http://127.0.0.1:18765 --cacert /tmp/lwf/ca.crt https://example.com
```

---

## Project structure

| File | Purpose |
|---|---|
| `core.go` | Filtering proxy: decisions, approvals, PIN checks, block page, per-PC certificate authority, YouTube embed rules |
| `ui_server.go` | Local web server for the app window (token-protected) |
| `ui.html` | The app interface: setup wizard and management screens |
| `ui_windows.go` | Windows backend for the app: state, lists, approvals, PINs, install/update/uninstall tasks |
| `main_windows.go` | Entry point, services, install, update, removal, website-list and Start-menu helpers |
| `lock_windows.go` | Removal protection, recovery key, guard unlock endpoint |
| `service_windows.go` | Windows service runner |
| `com_windows.go` | Windows Firewall rules through the built-in COM interface |
| `win_windows.go` | Registry, services, accounts, security descriptors and other Windows APIs |
| `block_page.html` | Built-in block page |
| `dev_other.go`, `devui_other.go` | Test harnesses for non-Windows machines |
| `app.rc`, `app.manifest`, `app.ico`, `rsrc_windows_amd64.syso` | Icon, version information and manifest |
| `build.cmd` | Windows build script |

---

## FAQ

**Does it slow down browsing?**
No. Allowed sites go through a direct tunnel; the filter only checks the address.

**Can I use it on several computers on the same network?**
Yes. Each PC runs its own copy with its own certificate, and nothing is shared over the network.

**The app doesn't appear when I search "filter".**
Open `filter.exe` directly, unlock, and click **Settings → Add to Start menu**.

**A website shows the block page right after I approved it.**
Reload the page. If it still happens, check whether it was approved for the main domain (for example `spotify.com`).

**Where are the logs?**
`C:\Program Files\Local Web Filter\state\service.log` and `guard.log`.

---

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 yitz.
