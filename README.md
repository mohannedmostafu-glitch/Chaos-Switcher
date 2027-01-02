# Chaos Switcher ⚡ | مبدّل حسابات ستيم السريع

> 🌐 **[English Version (Concise) ⬇️](#chaos-switcher--english)**

أداة خفيفة ومشفّرة لويندوز لتبديل حسابات **Steam** بضغطة واحدة وتشغيل ألعابك من الديسكتوب على حسابها الصحيح تلقائياً — جاهزة للتشغيل فوراً بدون تثبيت بايثون، وتدعم العربية والإنجليزية.

---

## ماذا يفعل البرنامج؟ (الميزات باختصار)
- **تبديل فوري واستيراد بدون باسورد**: استورد كل حساباتك المتسجلة في ستيم بضغطة (`⚡ استيراد الكل بدون باسورد`)، أو احفظ حسابات جديدة باليوزر والباسورد — ودبل كليك على أي بطاقة لتبديل الحساب وتسجيل الدخول تلقائياً (حتى مع كيبورد عربي وفي شاشة *"Who's playing?"*).
- **أيقونات الألعاب على الديسكتوب (`🎮 ألعاب الديسكتوب`)**: اربط أي لعبة من ستيم أو خارج ستيم (`.url` / `GameID`) بحسابها المالك واعمل لها أيقونة على سطح المكتب؛ لما تفتح اللعبة، البرنامج يبدّل للحساب تلقائياً ويشغلها فوراً (وإذا كان الحساب مفتوحاً بالفعل يشغلها مباشرة بدون إعادة تشغيل ستيم)، مع دعم أوامر التشغيل مثل `-novid` وتحديث مسارات الاختصارات بضغطة لو نقلت المجلد.
- **اكتشاف ألعاب الحسابات والبحث باللعبة**: يكتشف ألعاب كل حساب تلقائياً ويعرضها على البطاقات (`🎮`)، وتقدر تبحث باسم اللعبة مباشرة للوصول لحسابها في ثانية.
- **قائمة التراي جنب الساعة (`System Tray`)**: كليك يمين على الأيقونة جنب الساعة للتبديل السريع بين الحسابات أو تشغيل **ألعابك السريعة** مباشرة، مع إخفاء النافذة تلقائياً في الخلفية بمجرد تشغيل ستيم وتحديث حالة ستيم والحساب النشط في التلميح (Tooltip).
- **وضع الدخول + كود الحماية 2FA**: حدّد لكل حساب وضع الدخول (**Online / Invisible / Offline**)، وأضف مفتاح **Steam Guard** (`shared_secret` أو `.maFile`) اختيارياً لنسخ كود التحقق تلقائياً عند الطلب.
- **تشفير كامل وخصوصية**: بياناتك محمية محلياً بتشفير ويندوز **DPAPI** أو بكلمة مرور رئيسية داخل `Common\data\` (مع نسخ احتياطي مشفّر `.ssvault` ومسح تلقائي للباسورد من الحافظة).
- **ثيمين ومظهر مريح + نسخ إعدادات الألعاب + تحديث تلقائي من داخل البرنامج**: بدّل بين ثيم **Chaos Fire** و**Steam Classic**، وبين عرض **البطاقات** أو **الصفوف المضغوطة**، وانسخ إعدادات أي لعبة (`userdata`) بين حساباتك، وعند نزول إصدار جديد على GitHub تظهر لك نافذة إشعار تلقائياً لتحميله وتثبيته بشريط تحميل داخل البرنامج مع إعادة التشغيل وحفظ بياناتك (`Common\data\`) بالكامل.

## التشغيل في 3 خطوات (ويندوز 10 / 11 — 64 بت)
1. حمّل ملف الأرشيف (**`Chaos Switcher V1.7.2.zip`**) وفك الضغط في أي مجلد ثابت (مثل `D:\ChaosSwitcher`).
2. اضغط دبل كليك على **`Start Chaos Switcher.bat`** — يعمل البرنامج فوراً ببيئة بايثون الرسمية الموقّعة داخل `Common\runtime\` بدون أي تثبيت وبدون تحذيرات حماية. *(اختياري: من **الإعدادات** تقدر تعمل أيقونة باللوجو على الديسكتوب).*
3. اضغط **`استيراد من ستيم`** -> **`⚡ استيراد الكل بدون باسورد`** أو **`+ إضافة حساب`** وابدأ الاستخدام فوراً.

> **ملاحظة سريعة**: شغّل ستيم والبرنامج بصلاحيات عادية (بدون `Run as Administrator` لستيم وحدَه) حتى يعمل الإدخال التلقائي بسلاسة.

---

## Chaos Switcher — English

> 🇸🇦 **[النسخة العربية بالأعلى ⬆️](#top)**

A lightweight, encrypted Windows **Steam Account Switcher & Game Launcher** with instant bilingual UI (**Arabic / English**), zero-install portable runtime, and automated game-to-account launching.

### Key Features
- **One-Click & Double-Click Switching**: Switch cached `Saved in Steam` accounts instantly (`⚡ Quick Import All Saved`) or auto-sign into Classic Sign-In / `"Who's playing?"` screens cleanly (keyboard-layout safe, even on Arabic Windows layouts).
- **Desktop Game Shortcuts (`🎮 Game Shortcuts`)**: Link Steam, non-Steam (`shortcuts.vdf`), or Desktop `.url` games to their owning account with optional launch options (e.g. `-novid`) and repairable `.lnk` shortcuts. Launches immediately via **Fast-Path** when already on the right account, or switches accounts cleanly first.
- **Per-Account Game Discovery & Game Search**: Auto-discovers installed/owned/linked games per account (`localconfig.vdf`, `shortcuts.vdf`, `appmanifest_*.acf`), shows clean `🎮` tags on cards, and filters accounts live when typing a game name.
- **System Tray Quick Switcher & Quick Games**: Right-click the Tray icon near the clock to switch accounts or launch linked games directly, with **Auto-Hide on Steam Launch**, single-instance protection, and live Steam/user tooltip updates.
- **Steam Status Modes & Encrypted 2FA (`TOTP`)**: Choose per-account **Online / Invisible / Offline / Default** login mode and optionally store Steam Guard `shared_secret` / `.maFile` encrypted in your vault with live countdown codes and auto-clipboard copy.
- **Two Themes, Compact View & In-App Auto-Updater**: Toggle **Chaos Fire** / **Steam Classic** (live Taskbar & Tray icons) and **Cards** / **Compact List** (`▤ Compact`). On startup, a compact popup notifies you of new GitHub updates and downloads/installs them **in-app** with a progress bar and automatic restart while keeping `Common\data\` untouched.
- **Encrypted Vault & `userdata` Config Sync**: Protected by Windows **DPAPI** or a **Master Password** (PBKDF2 + Fernet), encrypted `.ssvault` backups, auto clipboard wipe, and safe per-game `userdata` config sync (`_chaos_bak_*` backups).

### Quick Start (Windows 10 / 11 64-bit)
1. Extract **`Chaos Switcher V1.7.2.zip`** into any permanent folder (e.g. `D:\ChaosSwitcher`).
2. Double-click **`Start Chaos Switcher.bat`** — runs zero-install via the bundled signed **Python 3.11.9** runtime inside `Common\runtime\`. *(Optional: open **Settings** -> **Create Logo Shortcuts** to pin a Desktop icon).*
3. Click **`Import`** -> **`⚡ Quick Import All Saved`** or **`+ Add Account`**.

> **Privacy & Tests**: Personal vault data lives locally in `Common\data\` (git-ignored). Automated suite (`38 tests`): `python -m unittest discover -s Common/tests -v`.
