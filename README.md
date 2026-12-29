<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="ENAR إنار" width="300">
  </picture>
</p>

<h3 align="center">A light in every app &nbsp;·&nbsp; نورٌ في كل تطبيق</h3>

<p align="center">
  A bilingual Arabic–English assistant for Windows that works inside Outlook, Word, PowerPoint, Excel, Teams and your browser.<br>
  Hold <kbd>Caps Lock</kbd> and the right tool is under your pointer.
</p>

<p align="center">
  <a href="https://github.com/Mushty-stack/enar-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/Mushty-stack/enar-releases?label=latest&color=3F5C93"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-3F5C93">
  <img alt="x64 and ARM64" src="https://img.shields.io/badge/x64%20%7C%20ARM64-supported-3F5C93">
  <img alt="Beta" src="https://img.shields.io/badge/status-beta-8FA6D2">
</p>

<p align="center">
  <a href="https://github.com/Mushty-stack/enar-releases/releases/latest"><b>Download ENAR</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Mushty-stack/enar-releases/releases/latest/download/ENAR-Install-Guide-EN.pdf">Installation guide (PDF)</a>
  &nbsp;·&nbsp;
  <a href="#العربية">العربية</a>
</p>

<p align="center">
  <img src="assets/wheel-over-email.jpg" alt="The ENAR wheel open over an email in Outlook" width="900">
</p>

---

## Why ENAR

A working day in the Gulf loses minutes, many times over, to the same small things: a line typed on the wrong keyboard, the same email written for the tenth time, text carried back and forth between Arabic and English, a table rebuilt by hand, the latest version of a file that is never where you expect it.

ENAR lives where that work already happens. It doesn't ask you to open another app: it appears under your pointer in the app you're using, does the job, and gets out of the way.

## What it does

| Feature | What it does |
|---|---|
| **The wheel** | Hold <kbd>Caps Lock</kbd> anywhere: up to eight actions appear around your pointer. Point and let go. A quick tap still types capitals. Different wheels for email, decks and numbers switch with the app you're in. |
| **Fix the keyboard layout** | Typed a line in the wrong language (`lvpfh` instead of `مرحبا`)? Tap <kbd>Shift</kbd> twice and it's rewritten correctly. |
| **Translate, on your computer** | English ↔ Arabic, in place, with **Jais** (Inception and MBZUAI): professional Arabic and English, written on your PC so the text never leaves it. You watch it write, word by word. |
| **Bilingual email** | Write once, get both languages side by side, in the order your client prefers. |
| **Library** | Ready-made emails, openers, sign-offs and minutes in English and Arabic, with blanks that fill themselves (your name, the client, today's date). Type a short code like `;kr` to drop one in anywhere. |
| **Ask AI** | Sends the selected text to the AI you already use (Claude, ChatGPT, Copilot or Gemini) with a carefully written prompt: reply, summarise a thread, check tone, structure a problem, design a slide. No API keys. |
| **Table from screen** | Draw a box around any table (a PDF, a scan, a web page, even an Arabic one) and it arrives as a real, styled table in PowerPoint or Word. |
| **Files** | Find the newest version of a file, attach it to your email, rename with your naming convention, turn documents into PDF, merge PDFs, or shrink attachments. |
| **And the small things** | Clipboard history, a scratch pad, reminders, Teams meetings in one step, currency and VAT, Hijri dates, Arabic digits ↔ Western digits, a deck check before you send. |

### Coming in the next update (0.11)

| Feature | What it does |
|---|---|
| **This deck, in Arabic** *(early version)* | A whole PowerPoint deck, or the slides you pick, translated by Jais and laid out right to left in a copy saved next to it: logos, maps and pictures move as one piece, arrows turn, numbers and names stay as written. A short list says what to check. Your deck isn't changed. |
| **Term book** | Your own translations for names and phrases (*Steering Committee* → *اللجنة التوجيهية*). Jais uses them in every translation, and checks it did. Add a term from any app, paste a glossary from Excel, or let ENAR learn the terms you fixed in an Arabic copy. |
| **Monthly recap** | At the start of each month, Home shows what ENAR did for you last month and roughly how much time it saved. Counted on your computer only. |
| **A new look** | A matte burgundy wheel, and finer control over how see-through the wheel is. |

<table>
  <tr>
    <td width="50%"><img src="assets/translate-jais.jpg" alt="Translating an email into Arabic with Jais"><br><sub><b>Translate with Jais.</b> Professional Arabic, translated on this computer.</sub></td>
    <td width="50%"><img src="assets/wheel-editor.jpg" alt="Choosing actions for the wheel"><br><sub><b>Your wheel, your way.</b> Four to eight actions, several wheels, a look you choose.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/library.jpg" alt="The Library of bilingual templates"><br><sub><b>The Library.</b> Bilingual templates, organised in folders.</sub></td>
    <td width="50%"><img src="assets/settings-arabic.jpg" alt="ENAR settings in Arabic"><br><sub><b>Fully bilingual.</b> Every screen in Arabic or English, right to left done properly.</sub></td>
  </tr>
</table>

## Install

Installing takes about two minutes and doesn't need administrator rights.

**1. Pick your version.** Open **Settings › System › About** and look at **System type**.

| System type | Download |
|---|---|
| x64-based processor (most laptops) | `ENAR_…_x64-setup.exe` |
| ARM-based processor (Surface Pro, Snapdragon laptops) | `ENAR_…_arm64-setup.exe` |

<p><img src="assets/install-system-type.svg" alt="Where to find System type in Windows Settings" width="460"></p>

**2. Download** it from the [latest release](https://github.com/Mushty-stack/enar-releases/releases/latest), under **Assets**. If your browser says the file *isn't commonly downloaded*, choose **…**, then **Keep**, then **Keep anyway**.

<p><img src="assets/install-download-warning.svg" alt="Keeping the download in the browser" width="460"></p>

**3. Install.** Open the file. If Windows shows **Windows protected your PC**, click **More info**, then **Run anyway**.

<p><img src="assets/install-windows-protected.svg" alt="Choosing More info, then Run anyway" width="460"></p>

> **Why the warnings?** ENAR is new and isn't signed with a paid publisher certificate yet, so Windows doesn't recognise it. Every release lists the SHA-256 fingerprint of each installer, so you or your IT team can check the file is exactly the one published here: in PowerShell, run `Get-FileHash` on the file and compare.

**4. First start.** ENAR asks for your language, light or dark, and your name, then shows you the three moves: hold <kbd>Caps Lock</kbd>, tap <kbd>Shift</kbd> twice, and <kbd>Ctrl</kbd>+<kbd>Space</kbd>.

<p><img src="assets/install-first-start.svg" alt="The first start" width="460"></p>

The full illustrated guide is attached to every release: [English (PDF)](https://github.com/Mushty-stack/enar-releases/releases/latest/download/ENAR-Install-Guide-EN.pdf) · [العربية (PDF)](https://github.com/Mushty-stack/enar-releases/releases/latest/download/ENAR-Install-Guide-AR.pdf)

## Privacy

- **ENAR runs on your computer.** What you type, select and copy isn't sent anywhere, unless you send it to your AI yourself with Ask AI.
- **Translation runs on your computer too.** Jais downloads once; after that, nothing you translate is sent anywhere. Your term book stays on your PC.
- **Ask AI** opens the AI service *you* choose, in your browser, with the prompt ready. ENAR never sees the answer.
- What ENAR keeps (your Library, scratch pad and settings) is listed on its **Data and Privacy** page, and one click erases all of it.

Read the full [privacy policy](PRIVACY.md).

## Updates

ENAR updates itself from this page. Every update is signed, and installed copies refuse anything that isn't. You'll see a small note when a new version is ready, or it installs the next time you quit. See [all releases](https://github.com/Mushty-stack/enar-releases/releases) for what changed.

## Requirements

| | Needs |
|---|---|
| Windows | 10 or 11, x64 or ARM64 |
| Space | Under 30 MB. Translation (Jais) adds 5.6 GB, downloaded once when you first need it. |
| Jais translation | A computer with 16 GB of memory |

## Questions

<details>
<summary><b>Holding Caps Lock does nothing.</b></summary>
Check ENAR is running: its icon is in the tray, next to the clock. If not, open ENAR from the Start menu. To always see the icon: <b>Settings › Personalisation › Taskbar › Other system tray icons</b>, turn ENAR on.
</details>

<details>
<summary><b>The wheel opens but an action does nothing in one app.</b></summary>
Apps opened "as administrator" don't accept input from other apps. Open the app normally, or ask IT.
</details>

<details>
<summary><b>My antivirus or IT blocks the installer.</b></summary>
Send IT this page and the SHA-256 fingerprint listed on the release. The fingerprint proves the file is the one published here.
</details>

<details>
<summary><b>How do I remove ENAR?</b></summary>
<b>Settings › Apps › Installed apps</b>, find ENAR, <b>… › Uninstall</b>. To also delete what ENAR kept, first open ENAR and choose <b>Data and Privacy › Erase everything ENAR keeps</b>.
</details>

<details>
<summary><b>Something else, or an idea?</b></summary>
Open ENAR and choose <b>General › Send feedback</b>. It opens an email with your version details.
</details>

---

<div dir="rtl" align="right">

<h2 id="العربية">العربية</h2>

<p><b>إنار</b> مساعد ثنائي اللغة لويندوز، يعمل داخل Outlook وWord وPowerPoint وExcel وTeams والمتصفح. اضغط مطولًا على <kbd>Caps Lock</kbd> فتجد الأداة المناسبة تحت المؤشر.</p>

<p><a href="https://github.com/Mushty-stack/enar-releases/releases/latest"><b>نزّل إنار</b></a> &nbsp;·&nbsp; <a href="https://github.com/Mushty-stack/enar-releases/releases/latest/download/ENAR-Install-Guide-AR.pdf">دليل التثبيت (PDF)</a></p>

<h3>ماذا يفعل؟</h3>

<ul>
<li><b>العجلة:</b> اضغط مطولًا على Caps Lock في أي مكان لتظهر حتى ثمانية إجراءات حول المؤشر. أشر إلى الإجراء واترك المفتاح. وتتبدّل العجلة تلقائيًا بحسب التطبيق الذي تعمل فيه.</li>
<li><b>تصحيح لغة الكتابة:</b> كتبت سطرًا بلغة لوحة المفاتيح الخطأ؟ اضغط Shift مرتين فيُعاد كتابته صحيحًا.</li>
<li><b>الترجمة على جهازك:</b> من الإنجليزية إلى العربية وبالعكس في مكانها، بنموذج <b>«جيس»</b> (من Inception وMBZUAI) الذي يكتب كالمحترفين في الاتجاهين، ويعمل على جهازك فلا يغادره النص.</li>
<li><b>رسالة بلغتين:</b> اكتب مرة واحدة واحصل على النسختين جنبًا إلى جنب، بالترتيب الذي يفضّله عميلك.</li>
<li><b>المكتبة:</b> رسائل وافتتاحيات وخواتيم ومحاضر جاهزة بالعربية والإنجليزية، تُملأ فراغاتها تلقائيًا، مع اختصارات مكتوبة مثل <bdi dir="ltr"><code>;kr</code></bdi>.</li>
<li><b>اسأل الذكاء الاصطناعي:</b> يرسل النص المحدد إلى خدمة الذكاء الاصطناعي التي تستخدمها أصلًا مع طلب مُحكم وجاهز، دون مفاتيح API.</li>
<li><b>جدول من الشاشة:</b> حدّد أي جدول بمربع، من ملف PDF أو صورة ممسوحة أو صفحة ويب، حتى العربي منها، فيصل جدولًا حقيقيًا منسّقًا في PowerPoint أو Word.</li>
<li><b>الملفات:</b> أحدث نسخة من الملف، وإرفاقها برسالتك، وإعادة التسمية، والتحويل إلى PDF، والدمج، والتصغير للبريد.</li>
<li><b>والتفاصيل الصغيرة:</b> سجل الحافظة، والمسودة، والتذكيرات، واجتماعات Teams بخطوة واحدة، والعملات والضريبة، والتاريخ الهجري، وتحويل الأرقام.</li>
</ul>

<h3>قريبًا في التحديث القادم (0.11)</h3>

<ul>
<li><b>هذا العرض بالعربية</b> <i>(نسخة أولى)</i>: عرض PowerPoint كامل، أو الشرائح التي تختارها، يترجمه «جيس» ويرتّبه من اليمين إلى اليسار في نسخة تُحفظ بجانبه. تنتقل الشعارات والخرائط والصور قطعةً واحدة، وتبقى الأرقام والأسماء كما كُتبت، مع قائمة قصيرة بما يستحق المراجعة. ولا يتغيّر عرضك الأصلي.</li>
<li><b>دفتر المصطلحات:</b> ترجماتك الخاصة للأسماء والعبارات (<bdi dir="ltr">Steering Committee</bdi> ← اللجنة التوجيهية)، يلتزم بها «جيس» في كل ترجمة ويتحقق من ذلك. أضف مصطلحًا من أي تطبيق، أو الصق مسردًا من Excel، أو دع إنار يتعلّم المصطلحات التي صحّحتها في نسخة عربية.</li>
<li><b>ملخص الشهر:</b> في بداية كل شهر تعرض الرئيسية ما أنجزه إنار لك في الشهر الماضي والوقت الذي وفّره تقريبًا، ويُحسب ذلك على جهازك فقط.</li>
<li><b>مظهر جديد:</b> عجلة بلون عنّابي مطفي، وتحكّم أدق في شفافية العجلة.</li>
</ul>

<h3>التثبيت</h3>

<ol>
<li><b>اعرف نسختك:</b> افتح <b>الإعدادات ‹ النظام ‹ حول</b> وانظر إلى <b>نوع النظام</b>:
<table>
<tr><th>نوع النظام</th><th>الملف</th></tr>
<tr><td>معالج x64 (معظم الأجهزة)</td><td><bdi dir="ltr"><code>ENAR_…_x64-setup.exe</code></bdi></td></tr>
<tr><td>معالج ARM (Surface Pro وأجهزة Snapdragon)</td><td><bdi dir="ltr"><code>ENAR_…_arm64-setup.exe</code></bdi></td></tr>
</table></li>
<li><b>نزّل الملف</b> من <a href="https://github.com/Mushty-stack/enar-releases/releases/latest">أحدث إصدار</a> تحت <b>Assets</b>. وإن ظهر أن الملف «لا يُنزَّل عادةً»، فانقر <b>…</b> ثم <b>الاحتفاظ</b> ثم <b>الاحتفاظ على أي حال</b>.</li>
<li><b>ثبّته:</b> افتح الملف، وإن ظهرت رسالة «حمى Windows جهاز الكمبيوتر الخاص بك» فانقر <b>مزيد من المعلومات</b> ثم <b>تشغيل على أي حال</b>.</li>
<li><b>أول تشغيل:</b> يسألك إنار عن لغتك والمظهر واسمك، ثم يعرّفك بالحركات الثلاث.</li>
</ol>

<p><img src="assets/install-windows-protected-ar.svg" alt="مزيد من المعلومات ثم تشغيل على أي حال" width="460"></p>

<blockquote><b>لماذا التحذيرات؟</b> إنار جديد ولم يُوقَّع بعد بشهادة ناشر مدفوعة، لذلك لا يتعرّف عليه Windows. ويُدرج كل إصدار البصمة الرقمية (SHA-256) لكل ملف، ليتأكد أي شخص أن الملف هو المنشور هنا تمامًا.</blockquote>

<h3>الخصوصية</h3>

<p>يعمل إنار على جهازك، ولا يُرسَل شيء مما تكتبه أو تحدده أو تنسخه إلى أي مكان، إلا إذا أرسلته بنفسك إلى الذكاء الاصطناعي عبر «اسأل الذكاء الاصطناعي». والترجمة بـ«جيس» تعمل على جهازك أيضًا بعد تنزيل النموذج مرة واحدة، ودفتر مصطلحاتك يبقى على جهازك. وتجد كل ما يحتفظ به إنار في صفحة «البيانات والخصوصية»، ويمكنك مسحه بنقرة واحدة.</p>

<p>اقرأ <a href="PRIVACY.md">سياسة الخصوصية</a> كاملة.</p>

<h3>التحديثات</h3>

<p>يحدّث إنار نفسه من هذه الصفحة، وكل تحديث موقَّع رقميًا ولا تقبل النسخ المثبتة غيره.</p>

</div>

---

<p align="center"><sub>
ENAR is in beta and free to use. © 2026 Abdullah Mushtaha. All rights reserved.<br>
Jais 3 by Inception and MBZUAI (Apache 2.0), run by <a href="https://github.com/ggml-org/llama.cpp">llama.cpp</a> (MIT), downloaded once, the first time you translate.
</sub></p>
