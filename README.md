# Chaos Switcher

A lightweight, encrypted Windows desktop **Steam Account Switcher & Game Launcher** built with Python, Tkinter, and Win32 automation — featuring smooth **Chaos Fire** & **Steam Classic** themes, live theme-reactive Taskbar/Tray icons, one-click **Desktop Game Shortcuts** (auto-switch account + launch game), bilingual UI (**Arabic / English**), and per-account Steam `userdata` game config sync.

## Features
- **Desktop Game Shortcuts (`🎮 Game Shortcuts` / `🎮 ألعاب الديسكتوب`)**:
  - Link any Steam game, non-Steam Steam shortcut (`shortcuts.vdf`), or Desktop `.url` shortcut directly to its owning Steam account and create a Desktop `.lnk` icon (`--account` + `--launch-game`), with optional per-game **Launch Options** (e.g. `-novid -fullscreen`).
  - Auto-discovers installed Steam library games (`appmanifest_*.acf` / `libraryfolders.vdf`), Steam non-Steam shortcuts (`userdata/<id3>/config/shortcuts.vdf`), and Desktop `.url` files (plus **`📂 Pick .url / Manual`** entry and **`🖼️ Browse Icon...`** for custom `.ico` / `.exe` / `.png` / `.jpg` icons, leaving original `.url` files untouched).
  - Double-clicking a Desktop game shortcut automatically wakes a running tray/background instance (`pending_launch.json` handoff) or starts Chaos Switcher fresh, verifies Steam's real active session (`ActiveProcess\ActiveUser` + open Sign-In/Credential dialog detection), switches accounts if needed, waits until the target account is genuinely signed in, and launches the game (`steam://rungameid/<id>` or `-applaunch <id> <opts>`).
  - **Instant Fast-Path**: When Steam is already running and actively signed into the linked account with no open credential/login prompt, launches the game immediately without restarting Steam.
  - Manage linked games inside **🎮 Game Shortcuts**: click any saved row in the **Linked Game Shortcuts** list to edit or rebind it to another account or change its launch options cleanly without duplicates, **`▶ Launch`** immediately, **`Delete`**, or click **`🔧 Repair Shortcut Paths`** to update all Desktop shortcuts in one click after moving the folder.
- **Per-Account Steam Status Mode (`Online` / `Invisible` / `Offline` / `Default`)**:
  - Configure whether each account logs in **Online**, **Invisible** (`ePersonaState = 7`), **Offline** (`-offline` + `WantsOfflineMode`), or using Steam's default setting.
- **Optional Encrypted Steam Guard 2FA (`TOTP` / `.maFile`)**:
  - Optionally store a Steam Guard `shared_secret` (Base64/Base32/`otpauth://`, or import directly from `.maFile`) encrypted inside `accounts.vault` — shows live 5-character codes with countdown timer, adds a **`🛡️ 2FA`** quick-copy button on cards/rows, and automatically copies the live code to the clipboard when Steam prompts for 2FA during login.
- **Compact List View (`▤ Compact` / `⊞ Cards`) & GitHub Update Check**:
  - Toggle between full interactive Cards/Grid and high-density **Compact List rows** (with the same hover glow, sheen, and double-click login) to view 10+ accounts cleanly at once.
  - Check **`🔄 Check for Updates`** inside **Settings** against GitHub Releases / `version.json`.
- **One-Click & Double-Click Account Switching**:
  - Double-click any account card or press **Login** to switch Steam accounts automatically.
  - Supports cached **`Saved in Steam`** instant switching (`loginusers.vdf` `AutoLogin`), Steam's classic **Sign-In** form, and Steam's **`"Who's playing?"`** account chooser (automatic `+` tile click + layout-independent Unicode `SendInput` typing, even when the Windows keyboard is set to Arabic).
  - Supports per-account auto-type modes (**User + Password**, **Password Only**, or **Manual** fallback buttons).
- **Encrypted Local Vault & Clipboard Protection**:
  - Automatic Windows **DPAPI** encryption bound to your Windows account, or optional **Master Password** (PBKDF2-HMAC-SHA256 + Fernet).
  - Export and import password-protected `.ssvault` backup files.
  - Quick **`User`** and **`Pass`** copy buttons on each card with **automatic clipboard wipe** after a configurable timeout, plus Arabic-layout-safe `Ctrl+C / V / X / A` shortcuts inside all input fields.
- **Two Switchable Themes (`Chaos Fire` & `Steam Classic`)**:
  - Smooth cubic-bezier Steam-style card hover/focus transitions, rounded glass buttons, non-blocking sheen sweep, keyboard `focus-visible` outlines, and Windows `prefers-reduced-motion` support.
  - 120-frame animated header emblems (fire ring in Chaos Fire, blue-to-white Steam gradient in Steam Classic), customizable header background (double-click or right-click header), and a 3D glowing Steam status LED (`Running` / `Sign-In Open` / `Closed`).
  - Live theme-reactive window, Taskbar, and System Tray icons.
- **Per-Account Game Discovery, Badges & Search by Game**:
  - Automatically discovers owned, installed, and linked Steam/non-Steam games per account from `userdata\<id3>\config\localconfig.vdf`, `shortcuts.vdf`, `appmanifest_*.acf`, and linked Desktop shortcuts.
  - Displays clean `🎮` game tags on account cards/rows and lets you filter accounts immediately by typing any owned or linked game name in the search bar.
- **Custom Avatars, Notes & Instant Search**:
  - Uses each account's local Steam profile avatar by default, or lets you pick any custom image per card, add notes, and filter accounts live by nickname, username, note, or game.
- **System Tray Quick Switcher, Tray Game Launcher, Auto-Hide & Single-Instance Protection**:
  - **Tray Game Launcher & Live Tooltip**: Right-click the System Tray icon near the clock to switch accounts or launch games from a compact **`🎮 Quick Games`** section with Steam-style hover rows and automatic screen-height clamping, while the Tray icon tooltip updates live with Steam's active state and signed-in user.
  - **Auto-Hide to Background**: Automatically closes/hides the Chaos Switcher window into the System Tray (`withdraw`) as soon as Steam starts and finishes signing in (or after a Desktop game shortcut launches Steam), keeping Chaos Switcher running silently in the background near the clock (toggleable in **Settings**).
  - Re-launching brings the running window forward instead of opening duplicates and forwards any Desktop game launch request cleanly.
- **Game Config Sync (`Sync Config`)**:
  - Copy per-account `Steam\userdata\<id3>\<appid>` configs (graphics, keybinds, sensitivity) between accounts that have logged in on the PC, with automatic `_chaos_bak_*` backups and safe preservation of each account's `remotecache.vdf`.
- **Bilingual Interface**: Instant toggle between **English** and **العربية**.

## Requirements
- **Windows 10 / Windows 11 (64-bit)**
- **Zero-Install Portable Ready**: This release bundles the officially signed **Python 3.11.9 Embeddable Runtime** (`CN=Python Software Foundation`), **Tkinter**, and **`cryptography`** inside `runtime\` — no Python installation or internet setup is required.
- *(Source-only fallback)*: If running a source clone without `runtime\`, install **Python 3.11+** with **"Add python.exe to PATH"** and `cryptography>=41.0.0`.

## Quick Start
1. Download and extract the archive into any permanent folder (for example `D:\ChaosSwitcher`).
2. Double-click **`Start Chaos Switcher.bat`** — all internal files live neatly inside `Common\`, and the app launches immediately using the bundled signed `Common\runtime\pythonw.exe` (no installation needed!).
   - *(Optional)*: To put a **Chaos Switcher** icon with the logo on your Desktop, open **Settings** inside the app and click **`Create Logo Shortcuts`**.
3. Click **`⚡ Quick Import All Saved`** inside **`Import`** to pull all accounts already saved in Steam **without typing any username or password**, or click **`+ Add Account`** to add accounts with encrypted credentials (custom `.png` / `.jpg` / `.ico` avatars supported!).

> **Why signed `Common\runtime\pythonw.exe` instead of a custom `.exe` wrapper or batch installer?**  
> Unsigned `.exe` wrappers and `.bat` scripts that drop Desktop `.lnk` files often trigger false-positive behavior shields (`FileRepMalware` / `IDP.Generic`). Launching directly via **`Start Chaos Switcher.bat`** into the **`Python Software Foundation`**-signed `runtime\pythonw.exe` (with pure in-process Win32 `GDI+` image handling and zero background PowerShell processes) runs cleanly with zero antivirus warnings.

## Important Notes & Troubleshooting
- **Steam Guard / 2FA**: Non-2FA accounts and already-authorized `Saved in Steam` accounts sign in automatically. If Steam prompts for a Steam Guard Mobile Authenticator / Email code, Chaos Switcher still launches Steam and fills your username and password — you just approve the 2FA code once.
- **Admin Elevation (UIPI)**: Run Steam normally (not as Administrator), or run both at the same elevation level — Windows blocks `SendInput` auto-typing into an elevated Steam window from a standard app.
- **`Sync Config` requires 2+ cached Steam accounts**: Both source and destination accounts must have logged into Steam on that PC at least once so their `Steam\userdata\<id3>` folders exist.

## Project Structure
```text
Start Chaos Switcher.bat         # Single clean one-click launcher at folder root
Common/                          # All internal app files, assets, and portable Python runtime
  runtime/                       # Self-contained signed Python 3.11.9 + Tkinter + cryptography
  ChaosSwitcher.pyw              # Python windowless GUI entrypoint
  app.py                         # Main application UI & theme/account orchestration
  card_effects.py                # Animated cards, glows, sheen, LED shader, rounded buttons & glass inputs
  vault.py                       # DPAPI / Master Password encrypted storage & .ssvault backups
  steam_service.py               # Registry, loginusers.vdf management, Steam lifecycle & userdata sync
  win_automation.py              # Win32 window capture, chooser detection & Unicode SendInput typing
  tray.py                        # Native Win32 System Tray notification icon
  avatar_utils.py                # In-process GDI+ image loader/resizer (.ico/PNG/JPG) & header backdrop
  i18n.py                        # English & Arabic localization strings
  setup_shortcuts.py             # Win32 IShellLinkW helper for logo & per-game Desktop shortcuts
  launcher.cs                    # Optional C# native host launcher source
  assets/                        # Icons, header fire backdrop, 120-frame fire & blue emblem loops
  tests/test_switcher.py         # Automated unit & UI interaction test suite (36 tests)
  requirements.txt               # Python dependencies
  LICENSE                        # Free personal use & copyright notice (mohannedmostafu)
```

## Privacy & Security
- Your saved Steam credentials, settings, and linked game shortcut mappings live exclusively on your own machine inside `Common\data\` (`accounts.vault`, `settings.json`, `game_shortcuts.json`, `game_icons/`), which is excluded via `.gitignore` so personal accounts are never committed to GitHub.

## Running Tests
```bash
python -m unittest discover -s Common/tests -v
```

---

## دليل الاستخدام السريع (بالعربي)
1. فك ضغط البرنامج في أي مجلد ثابت على جهازك — هتلاقي جواه ببساطة مجلد **`Common`** (فيه كل ملفات النظام وبيئة التشغيل الموقّعة) وجنبه ملف تشغيل واحد فقط: **`Start Chaos Switcher.bat`**.
2. اضغط دبل كليك على **`Start Chaos Switcher.bat`** لتشغيل البرنامج مباشرة فوراً بدون تثبيت Python أو أي برامج إضافية.
   - *(اختياري: لو حابب تعمل أيقونة باللوجو على سطح المكتب، افتح **الإعدادات** من جوه البرنامج واضغط **`إنشاء أيقونات اللوجو`**).*
3. اضغط **`⚡ استيراد الكل بدون باسورد`** من زر **`استيراد من ستيم`** لجلب الحسابات المتسجلة في ستيم فوراً بدون كتابة يوزر ولا باسورد (أو اضغط **`+ إضافة حساب`** لحفظ اليوزر والباسورد مشفّرين مع اختيار صورة للحساب بصيغ `.png` / `.jpg` / `.ico`).
4. لتشغيل أي لعبة من الديسكتوب على حسابها تلقائياً: افتح **`🎮 ألعاب الديسكتوب`** من الشاشة الرئيسية، اختر اللعبة (أو أضف ملف `.url` / `GameID` يدوياً)، حدّد الحساب المالك لها وأوامر التشغيل الاختيارية (مثل `-novid`)، واضغط **`📌 إنشاء أيقونة على الديسكتوب`** — ولو نقلت مجلد البرنامج في أي وقت اضغط **`🔧 تحديث مسار الاختصارات`** لتصليح كل الاختصارات بضغطة واحدة.
5. **العمل في الخلفية تلقائياً**: بمجرد ما ستيم يشتغل ويسجل دخول (أو بعد تشغيل أي لعبة من الديسكتوب)، نافذة البرنامج بتتقفل تلقائياً وتفضل شغالة في الخلفية جنب الساعة (**System Tray**) — وتقدر تتحكم في الميزة دي وفي فحص التحديثات من **الإعدادات**.
6. **وضع ستيم و2FA والعرض المضغوط**: من نافذة إضافة/تعديل الحساب تقدر تختار وضع الدخول (**Online / Invisible / Offline**) وتضيف مفتاح **Steam Guard (`shared_secret` أو `.maFile`)** اختيارياً، ومن الشاشة الرئيسية تبدّل بضغطة بين **البطاقات** و**العرض المضغوط** (`▤ مضغوط`).
7. **اكتشاف ألعاب الحسابات والبحث باللعبة وتشغيل الألعاب من التراي**: البرنامج بيكتشف ألعاب كل حساب تلقائياً ويعرضها على البطاقات (`🎮`) مع إمكانية البحث باسم اللعبة في شريط البحث، وكمان تقدر تشغل ألعابك مباشرة من قائمة **التراي جنب الساعة** (`🎮 ألعاب سريعة`) مع عرض حالة ستيم والحساب النشط تلقائياً في تلميح الأيقونة (**Tooltip**).
