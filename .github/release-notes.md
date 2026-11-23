## Downloads

| Platform | File |
|---|---|
| Linux x86_64 | `git-tree-{{VERSION}}-x86_64.AppImage` (recommended) or `git-tree-linux-x86_64` |
| Windows x86_64 | `git-tree-{{VERSION}}-x86_64.msi` (installer) or `git-tree-windows-x86_64.exe` |
| macOS (Apple Silicon) | `git-tree-{{VERSION}}-macos-arm64.tar.gz` |
| Android arm64 (experimental) | `git-tree-{{VERSION}}-android-arm64.apk` |

Checksums for every file are in `SHA256SUMS.txt` (`sha256sum -c SHA256SUMS.txt`).

### Linux

```bash
chmod +x git-tree-*-x86_64.AppImage
./git-tree-*-x86_64.AppImage
```

The raw binary needs `webkit2gtk-4.1`, `gtk3` and `libxdo` installed.

### Windows

Run the `.msi`, or just run the `.exe` from any folder. The binary is
unsigned, so SmartScreen may warn on first run: **More info → Run anyway**.
Requires Windows 10 or 11 (WebView2 is pre-installed on both).

### macOS

```bash
tar xzf git-tree-*-macos-arm64.tar.gz
./git-tree-macos-arm64
```

The app is unsigned, so Gatekeeper blocks the first run: right-click the
binary → **Open**, then **Open** on the warning. Apple Silicon only.

### Android

Download the APK on the phone, open it from Downloads and allow installing
from this source. On the phone you **clone** repositories into app storage;
the local-folder picker is desktop only. Needs Android 7.0+ on 64-bit ARM.
