# [EN] SunGo Remote Build over SSH – Setup & Usage Guide

SunGo can build your project on another computer over SSH and copy the finished binary back into your project — without leaving VS Code. The direction follows the computer VS Code runs on:

| VS Code runs on | Build host | Binary lands in |
|-----------------|------------|-----------------|
| **Windows** | **Linux** | `bin/linux/<project>` |
| **Linux** (or macOS) | **Windows** | `bin/windows/<project>.exe` |

> 💡 This is the way to go for CGO / GUI projects (Ebitengine, Fyne, raylib, webview…) that cannot be cross-compiled. Pure-Go projects can usually be cross-compiled locally with SunGo's normal build (`sungo.build.targetOS`).

---

## ☑️ Step 1 – Turn it on

Open the settings (Ctrl+,), section **SunGo – Remote Build (SSH)**, and tick **Enabled**. Only then does the tool appear in SunGo Tools as **Remote Build (SSH → Linux)** or **Remote Build (SSH → Windows)**, and its commands in the command palette. **Target OS** (`auto` / `linux` / `windows`) can force the direction — `auto` follows the table above.

The tool opens a small menu: **Build on Linux/Windows**, **Build on another host…** (with more than one host), **Test connection** and **Settings…**.

---

## 📋 Step 2 – Prepare the build host (once)

**Common:** SunGo uses the system `ssh` with `-o BatchMode=yes`, so it never asks for or stores passwords — the key login must work **without a password prompt**:

```bash
ssh user@192.168.0.10 echo ok
```

Accept the host key once in that terminal.

### 🐧 Linux host

* Public key in `~/.ssh/authorized_keys` on the host.
* Go (e.g. in `/usr/local/go`), `gcc`, `pkg-config` and the `-dev` packages your project needs (X11/GL for Ebitengine, GTK/WebKit for webview…).

### 🪟 Windows host

* **OpenSSH Server**: *Settings → System → Optional features → Add a feature → OpenSSH Server*, then start the **OpenSSH SSH Server** (`sshd`) service and set it to *Automatic*. Allow port 22 in the firewall if needed.
* **Where the key goes:** for a normal account `C:\Users\<user>\.ssh\authorized_keys`; for an account in the **Administrators** group `C:\ProgramData\ssh\administrators_authorized_keys` (this file must be accessible only to Administrators and SYSTEM). This is the most common cause of `Permission denied`.
* Go for Windows (default `C:\Program Files\Go\bin`). `tar.exe` and PowerShell are part of Windows 10/11. For CGO projects also a C compiler (e.g. MSYS2 / MinGW-w64 `gcc`) on the host's `PATH`.
* SunGo runs PowerShell scripts as `-EncodedCommand`, so it does not matter whether the sshd default shell is `cmd.exe` or PowerShell.

---

## ⚙️ Step 3 – Settings (Ctrl+,)

When no host is set yet, the first build opens the settings already filtered to `@ext:SunRiver-LotharTeaM.sungo-project-manager remoteBuild`. **Settings…** in the menu does the same.

> 🔒 **Privacy:** the connection settings have scope `machine` — they are stored **only in your VS Code user settings on this machine**. They are never written to the project's `.vscode/` folder (so they do not end up in your repository) and the extension itself ships with an empty host.

| Setting | Meaning |
|---------|---------|
| **Enabled** | Turns the whole tool on/off. |
| **Target OS** | `auto` (Windows → Linux host, Linux → Windows host), `linux` or `windows`. |
| **Host** | IP address or name of the build host (e.g. `192.168.0.10`). |
| **User** | SSH user name (key-based login). |
| **Port** | SSH port, default 22. |
| **Remote Dir** | Build folder on the host, default `~/build/${project}` (`${project}` = project folder name, `~` = home folder on the host — also on Windows). |
| **Go Bin** | Folder with the `go` binary. Empty = `/usr/local/go/bin` (Linux) or `C:\Program Files\Go\bin` (Windows). Needed because non-interactive ssh does not read the login profile. |
| **Go Toolchain** | `GOTOOLCHAIN` on the host. `auto` lets Go fetch the version required by `go.mod`. |
| **Webkit Shim** | *Linux host only, on by default.* For `webview_go`, which asks pkg-config for `webkit2gtk-4.0` — no longer shipped by Debian 13 / Ubuntu 24.04+. When the host has `4.1` but not `4.0`, SunGo creates small `.pc` files in `~/.cache/sungo/pkgconfig` pointing to `4.1`; on distros that still have `4.0` it changes nothing. |
| **Run Vet** | Run `go vet ./...` first (report only, never stops the build). |
| **Pack Tar Gz** | *Linux host only.* Also download `<project>_linux_<arch>.tar.gz`, which keeps the executable bit. |
| **Linux Output** | *Linux host only.* `binary` (just the binary), `appimage` (AppImage with icon and `.desktop`; needs `appimagetool` on the host) or `bundle` (tar.gz with program, icon, `.desktop` and `install.sh` that adds it to the menu). A Linux binary cannot carry an icon like an `.exe`; the icon comes from **Package › Icon Path** or `media/icon.png`. |
| **Package** | What to build (`auto` = `./src` if the project has a `src` folder, otherwise `.`). |
| **Exclude** | Top-level entries not sent to the host (default `bin`, `media`, `.git`, `.vscode`, `.sungo`, `node_modules`, `*.md`). |

The normal build settings also apply: `sungo.build.optimizeBinary` adds `-ldflags "-s -w"`, and on a Windows host `sungo.build.hideConsoleWindow` adds `-H=windowsgui`.

**Test connection** checks the key login and `go version` on the host.

**More than one build host?** Add the extra ones to `sungo.remoteBuild.hosts` in your user `settings.json` (fields `host`, `user`, `port`, `remoteDir`, `goBin`, `goToolchain`, `webkitShim`, optional `name`). SunGo then asks which host to use and remembers the choice per workspace; **Build on another host…** always asks.

---

## 🚀 Step 4 – Build

Run **Build on Linux/Windows**. In the **SunGo: Remote Build** Output panel you will see:

1. **Sending sources** – local `tar czf -` streamed into `tar xzf -` on the host. Files you deleted locally are also removed on the host (SunGo remembers what it sent in `.sungo_entries`). The host's Go build cache stays, so the next builds are fast.
2. **`go vet ./...` and `go build -v`** – live output. Remote paths (`src/main.go:12:3`, `C:\…\src\main.go:12:3`) are rewritten to your local files, so every error is clickable and also shows up in the **Problems** panel. `-v` lists the package being compiled.
3. **Downloading the binary** – into `bin/linux/<project>_v<version>` or `bin/windows/<project>_v<version>.exe` (version from `src/main.go`, as in the regular build; without it just `<project>`) (the folder is created when needed). The size is checked against the file on the host.

> ⏳ **Progress:** the notification shows the current step and has a **Cancel** button; a spinner in the status bar (`Remote: <project> — …`) keeps showing the step after you close the notification — click it to open the output. At the end it shows ✓ or ✗ for a few seconds.

> ℹ️ **Executable bit (Linux binary on Windows):** NTFS does not store the Unix `+x` flag. After copying the bare file to Linux run `chmod +x <project>` — or enable **Pack Tar Gz** and use the `.tar.gz`, which keeps it.

---

## 📱 Step 5 – Android APK (Linux host)

Projects with an Android Gradle project in `android/` get a separate **Remote Build (SSH → Android)** button in SunGo Tools, next to **Remote Build (SSH → Linux)** — one click starts the APK build (also the command **SunGo: Remote Build — Android APK (SSH → Linux)**).

1. SunGo sends the sources like the normal remote build (including `android/`).
2. On the host it runs the project's build script with `bash` — by default the first of `build_android.sh`, `android/build.sh`, `build.sh`. No `chmod +x` needed; Windows line endings in the host copy are fixed first. `ANDROID_HOME` defaults to **Android: Sdk** (`~/Android/Sdk`), Go and `platform-tools` are added to `PATH`.
3. The newest `.apk` built in this run (a copy the script put in `bin/`, otherwise Gradle's `outputs/apk`) is downloaded to **`bin/android/`** — e.g. `bin/android/SunGopher_AI-android_v01.11.00.apk`.
4. **Install (adb)** installs it on a phone connected to this computer and starts the app.

The Gradle cache and wrapper (`android/.gradle`, `android/build`, `android/app/build`, `gradlew`, `gradle/`) stay on the host between builds. The progress shows the script's `>> …` steps and the Gradle tasks; Go / Kotlin / Java errors are clickable.

| Setting | Meaning |
|---------|---------|
| **Android: Command** | `auto` (script detection) or your own script / command, e.g. `cd android && ./gradlew assembleRelease`. |
| **Android: Sdk** | Android SDK folder on the host, used when the host does not set `ANDROID_HOME`. |
| **Android: Adb** | Path to `adb` on this computer (empty = `adb` from `PATH`). |
| **Android: Install After Build** | Install and start the app automatically after a successful build. |

The phone needs **USB debugging** turned on. Requirements on the host: JDK 17+, Android SDK (`platforms`, `build-tools`, `platform-tools`), Go.

---

## 🩺 Troubleshooting

| Message | Cause / fix |
|---------|-------------|
| `Remote Build is turned off` | Tick **Remote Build › Enabled** in the settings. |
| `Permission denied (publickey…)` | Key login does not work — see Step 2. Windows host + admin account: key in `C:\ProgramData\ssh\administrators_authorized_keys`. |
| `Connection refused` / timeout | Windows host: is the `sshd` service running and port 22 allowed in the firewall? |
| `Host key verification failed` | Run `ssh user@host` once in a terminal and accept the host key. |
| `'go' not found on the host` | Set **Go Bin** to the folder containing `go`. |
| `Package webkit2gtk-4.0 was not found` | Linux host: **Webkit Shim** must be on (it is by default). If it is on and the error stays, the host has no WebKitGTK dev package at all: `sudo apt install libwebkit2gtk-4.1-dev`. |
