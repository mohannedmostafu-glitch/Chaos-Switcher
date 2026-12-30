# Chaos-Switcher
Encrypted Windows Steam account switcher with Chaos Fire &amp; Steam Classic themes, tray quick-switch, and game config sync.
# Chaos Switcher

A lightweight, encrypted Windows desktop **Steam Account Switcher & Manager** built with Python, Tkinter, and Win32 automation — featuring smooth **Chaos Fire** & **Steam Classic** themes, live theme-reactive Taskbar/Tray icons, bilingual UI (**Arabic / English**), and per-account Steam `userdata` game config sync.

## Features
- **One-Click & Double-Click Account Switching**:
  - Double-click any account card or press **Login** to switch Steam accounts automatically.
  - Supports cached **`Saved in Steam`** instant switching (`loginusers.vdf` `AutoLogin`), Steam's classic **Sign-In** form, and Steam's **`"Who's playing?"`** account chooser (automatic `+` tile click + layout-independent Unicode `SendInput` typing, even when the Windows keyboard is set to Arabic).
  - Supports per-account auto-type modes (**User + Password**, **Password Only**, or **Manual** fallback buttons).
- **Encrypted Local Vault & Clipboard Protection**:
  - Automatic Windows **DPAPI** encryption bound to your Windows account, or optional **Master Password** (PBKDF2-HMAC-SHA256 + Fernet).
  - Export and import password-protected `.ssvault` backup files.
  - Quick **`User`** and **`Pass`** copy buttons on each card with **automatic clipboard wipe** after a configurable timeout, plus Arabic-layout-safe `Ctrl+C / V / X / A` shortcuts inside all input fields.
- **Two Switchable Themes (`Chaos Fire` & `Steam Classic`)**:
  - Smooth `180ms` cubic-bezier card hover/focus transitions, subtle rounded buttons, non-blocking sheen sweep, keyboard `focus-visible` outlines, and Windows `prefers-reduced-motion` support.
  - 120-frame animated header emblems (fire ring in Chaos Fire, blue-to-white Steam gradient in Steam Classic), customizable header background (double-click or right-click header), and a 3D glowing Steam status LED (`Running` / `Sign-In Open` / `Closed`).
  - Live theme-reactive window, Taskbar, System Tray, and `ChaosSwitcher.exe` launcher icons (runs in-process as **Chaos Switcher** in Task Manager & Windows 11 Taskbar instead of `Python`).
- **Custom Avatars, Notes & Instant Search**:
  - Uses each account's local Steam profile avatar by default, or lets you pick any custom image per card, add notes, and filter accounts live with the search bar.
- **System Tray Quick Switcher**:
  - Minimize to the tray near the clock (including optional minimize-on-close) and right-click the tray icon to switch accounts with rounded avatars.
- **Game Config Sync (`Sync Config`)**:
  - Copy per-account `Steam\userdata\<id3>\<appid>` configs (graphics, keybinds, sensitivity) between accounts that have logged in on the PC, with automatic `_chaos_bak_*` backups and safe preservation of each account's `remotecache.vdf`.
- **Bilingual Interface**: Instant toggle between **English** and **العربية**.

## Requirements
- **Windows 10 / Windows 11**
- **Python 3.11+** from [python.org/downloads](https://www.python.org/downloads/) (**Important**: check **"Add python.exe to PATH"** during setup; standard Windows Python includes Tkinter)
- `cryptography>=41.0.0` (installed automatically by `Install & Create Shortcut.bat` or `Launch Chaos Switcher.bat`)

## Quick Start
1. Download the repository (`Code` → **`Download ZIP`** on GitHub, or extract the release archive) into any folder (for example `D:\ChaosSwitcher`).
2. Double-click **`Install & Create Shortcut.bat`** — this installs `cryptography`, builds **`ChaosSwitcher.exe`** cleanly if needed, and creates a **Chaos Switcher** shortcut on your Desktop.
   - Or double-click **`ChaosSwitcher.exe`** / **`Launch Chaos Switcher.bat`** directly to run without creating a Desktop shortcut.
3. Click **`+ Add Account`** (or **`Import`** to pull usernames previously saved in Steam's `loginusers.vdf`).

## Important Notes & Troubleshooting
- **Steam Guard / 2FA**: Non-2FA accounts and already-authorized `Saved in Steam` accounts sign in automatically. If Steam prompts for a Steam Guard Mobile Authenticator / Email code, Chaos Switcher still launches Steam and fills your username and password — you just approve the 2FA code once.
- **Windows SmartScreen (`Windows protected your PC`)**: Because `ChaosSwitcher.exe` is not paid code-signed, Windows may show a SmartScreen prompt on first launch from the internet. Click **More info → Run anyway**, or delete `ChaosSwitcher.exe` and run **`Install & Create Shortcut.bat`** / **`Launch Chaos Switcher.bat`** to compile `ChaosSwitcher.exe` fresh from `launcher.cs` directly on your own PC.
- **Admin Elevation (UIPI)**: Run Steam normally (not as Administrator), or run both at the same elevation level — Windows blocks `SendInput` auto-typing into an elevated Steam window from a standard app.
- **`Python 3.11+ was not found in PATH`**: Re-run the Python installer and make sure **"Add python.exe to PATH"** is checked.
- **`Sync Config` requires 2+ cached Steam accounts**: Both source and destination accounts must have logged into Steam on that PC at least once so their `Steam\userdata\<id3>` folders exist.

## Project Structure
```text
ChaosSwitcher.exe                # Native Windows GUI launcher (hosts python3xx.dll in-process as Chaos Switcher)
launcher.cs                      # C# launcher source (auto-locates Python, ensures deps, embeds Python DLL)
ChaosSwitcher.pyw                # Python windowless GUI entrypoint
Launch Chaos Switcher.bat        # Batch launcher (auto-checks Python & dependencies, builds/runs EXE)
Install & Create Shortcut.bat    # One-click dependency installer, EXE builder & Desktop shortcut setup
app.py                           # Main application UI & theme/account orchestration
card_effects.py                  # Animated cards, glows, sheen, LED shader, rounded buttons & vector icons
vault.py                         # DPAPI / Master Password encrypted storage & .ssvault backups
steam_service.py                 # Registry, loginusers.vdf management, Steam lifecycle & userdata sync
win_automation.py                # Win32 window capture, chooser detection & Unicode SendInput typing
tray.py                          # Native Win32 System Tray notification icon
avatar_utils.py                  # Steam avatar cache, rounded resizing & header background rendering
i18n.py                          # English & Arabic localization strings
assets/                          # Icons, header fire backdrop, 120-frame fire & blue emblem loops
tests/test_switcher.py           # Automated unit & UI interaction test suite
requirements.txt                 # Python dependencies
LICENSE                          # Free personal use & copyright notice (mohannedmostafu)
```

## Privacy & Security
- Your saved Steam credentials live exclusively on your own machine inside the `data/` folder (`data/accounts.vault`, `data/settings.json`), which is excluded via `.gitignore` so personal accounts are never committed to GitHub.

## Running Tests
```bash
python -m unittest discover -s tests -v
```

## License
Copyright © 2026 **mohannedmostafu** — Free for personal use; all rights reserved. See [LICENSE](LICENSE).

---

## دليل الاستخدام السريع (بالعربي)
1. ثبّت **Python 3.11+** من الموقع الرسمي وتأكد من تفعيل خيار **`Add python.exe to PATH`** أثناء التثبيت.
2. فك ضغط البرنامج في أي مجلد، واضغط دبل كليك على **`Install & Create Shortcut.bat`** لتثبيت المكتبات وإنشاء أيقونة على سطح المكتب (أو شغّل **`ChaosSwitcher.exe`** مباشرة).
3. اضغط **`+ إضافة حساب`** أو **`استيراد من ستيم`** لجلب الحسابات المحفوظة مسبقاً على جهازك، واضغط دبل كليك على أي بطاقة حساب للتبديل التلقائي.
4. لو ظهر تحذير **Windows SmartScreen** عند فتح `ChaosSwitcher.exe` لأول مرة: اضغط **`More info`** ثم **`Run anyway`** (أو احذف ملف الـ `.exe` وشغّل `Install & Create Shortcut.bat` ليبنيه على جهازك مباشرة من `launcher.cs`).
