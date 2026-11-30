# a-garden-for-mom

# 🌷 Mother's Day Garden

[English](#english) · [فارسی](#فارسی)

---

<a id="english"></a>

## English

A small, mobile-first interactive web gift for Mother's Day, built with plain **HTML, CSS and JavaScript** (no frameworks, no build step, no backend). Your mother opens an envelope, reads a letter, plants a garden, makes a wish on a floating lantern, receives a keepsake photo, swipes through reasons you love her, catches hearts, scratches off a gift and sees a finale.

**Versions:** `en/index.html` (English, left-to-right) and `fa/index.html` (Persian, right-to-left).

### Features
- Envelope, typed letter, sound effects and gentle background music
- A garden with 5 flower types (tulip, rose, daisy, narcissus, jasmine) and butterflies; **the garden is saved on her phone** (localStorage)
- Wish lantern, and a **keepsake photo** of the garden with her wish printed on it (save it or share it through the phone's share sheet)
- Swipeable reason cards, a heart-catching mini game (no losing), a scratch-off gift
- No tracking, no analytics, no server: everything stays in the browser

### Quick start
1. Download or clone this repository.
2. Open `en/index.html` (or `fa/index.html`) and edit the **`CONFIG`** block at the top of the `<script>`: names, letter, reasons, gifts, captions.
3. Replace `assets/music.mp3` with your own track (optional).
4. In the `<head>`, replace `YOUR-DOMAIN` and `YOUR-PATH` in the `og:image` tag with your real address.
5. Upload the **whole folder** (keep the structure) to any static host over **HTTPS** and send her the link, for example `https://example.com/mothers-day-garden/en/`.

To test locally you can run `python3 -m http.server` in the repo folder and open `http://localhost:8000/en/`.

### What you can change
| What | Where |
|---|---|
| Names, letter, reasons, gifts, final screen, photo caption and year, music volume | `CONFIG` at the top of the `<script>` |
| Colors and font | CSS variables in `:root` |
| Background music | replace `assets/music.mp3` (or change the `<audio src>`) |
| Flowers needed before "Continue", hearts to catch | `goal`, `GAME_GOAL` |
| Flower types | `.picks` buttons, the `.mini` bar and `drawFlowers()` |
| Order of the screens | order of `<section class="stage">` elements and the numbers in `go()` (advanced) |
| Link preview (Telegram, WhatsApp) | `og:` meta tags and `assets/og.png` |
| Where the garden is saved | `KEY` (use a different one per copy on the same domain) |

### Keeping it private (not in Google)
Each page has `noindex` meta tags, and `.htaccess` sends an `X-Robots-Tag` header on Apache servers. Use an unguessable folder name and do not post the link publicly. **Note:** `robots.txt` only works at the *root* of a domain; the copy in this repo is just an example. If you want the page to be indexed, delete the `robots`/`googlebot` meta tags and `.htaccess`.

### Browser support and notes
- Built for modern mobile browsers; tested by the author on Android Chrome.
- **iOS (Safari 15+): expected to work but not tested.** Things to know: Web Share with image files is supported; the iPhone **silent switch** mutes all sound (effects and music); there is no vibration on iOS; Safari may erase saved data after about 7 days without a visit unless the site is added to the Home Screen; the "Save photo" button may open the image instead, so long-press it as a fallback.
- Sharing the photo and some features require **HTTPS**.
- Fonts (Vazirmatn / Nunito) load from Google Fonts. For full privacy, self-host them.

### Credits and licensing
- Code: [MIT](LICENSE) (replace `[Your Name]` in the license file).
- `assets/music.mp3` is an original, synthesized loop released under CC0. If you add your own song, make sure you have the right to publish it.
- Fonts are under the SIL Open Font License (loaded from Google Fonts, not bundled).

---

<a id="فارسی"></a>

<div dir="rtl">

## فارسی

یک هدیه‌ی وب تعاملی و کوچک برای روز مادر که اول برای موبایل طراحی شده و فقط با **HTML، CSS و JavaScript** ساخته شده (بدون فریم‌ورک، بدون مرحله‌ی build و بدون بک‌اند). مادرت پاکت را باز می‌کند، نامه را می‌خواند، باغ می‌کارد، روی یک فانوس آرزو می‌کند، عکس یادگاری می‌گیرد، کارت دلیل‌ها را ورق می‌زند، قلب می‌گیرد، هدیه را می‌خراشد و به صفحه‌ی پایانی می‌رسد.

**نسخه‌ها:** `en/index.html` (انگلیسی، چپ‌به‌راست) و `fa/index.html` (فارسی، راست‌به‌چپ).

### ویژگی‌ها
- پاکت نامه، نامه‌ی تایپ‌شونده، افکت صوتی و موزیک آرام پس‌زمینه
- باغ با ۵ نوع گل (لاله، رز، گل‌ربیع، نرگس، یاس) و پروانه؛ **باغ روی گوشی او ذخیره می‌شود** (localStorage)
- فانوس آرزو و **عکس یادگاری** از باغ همراه با آرزوی او (ذخیره یا ارسال از طریق منوی اشتراک‌گذاری گوشی)
- کارت‌های دلیل (کشیدنی)، بازی گرفتن قلب (بدون باخت) و هدیه‌ی خراشیدنی
- بدون ردیابی، بدون آنالیتیکس و بدون سرور: همه‌چیز فقط در مرورگر می‌ماند

### شروع سریع
۱. این مخزن را دانلود یا clone کن.
۲. فایل `fa/index.html` (یا `en/index.html`) را باز کن و بلوک **`CONFIG`** بالای `<script>` را ویرایش کن: نام‌ها، نامه، دلیل‌ها، هدیه‌ها و نوشته‌ی عکس.
۳. فایل `assets/music.mp3` را با آهنگ خودت عوض کن (اختیاری).
۴. در `<head>` عبارت‌های `YOUR-DOMAIN` و `YOUR-PATH` را در تگ `og:image` با آدرس واقعی خودت عوض کن.
۵. **کل پوشه** را (با همین ساختار) روی یک هاست ایستا با **HTTPS** آپلود کن و لینک را برایش بفرست، مثلاً `https://example.com/mothers-day-garden/fa/`.

برای تست روی کامپیوتر می‌توانی در پوشه‌ی پروژه `python3 -m http.server` را اجرا کنی و `http://localhost:8000/fa/` را باز کنی.

### چه چیزهایی قابل تغییر است
| چه چیزی | کجا |
|---|---|
| نام‌ها، نامه، دلیل‌ها، هدیه‌ها، صفحه‌ی آخر، نوشته‌ی عکس و سال، بلندی موزیک | `CONFIG` بالای `<script>` |
| رنگ‌ها و فونت | متغیرهای CSS در `:root` |
| موزیک پس‌زمینه | فایل `assets/music.mp3` را عوض کن (یا `src` تگ `<audio>` را) |
| تعداد گل لازم برای «ادامه»، تعداد قلب‌ها | `goal` و `GAME_GOAL` |
| نوع گل‌ها | دکمه‌های `.picks`، نوار `.mini` و تابع `drawFlowers()` |
| ترتیب صفحه‌ها | ترتیب `<section class="stage">` و شماره‌ها در `go()` (پیشرفته) |
| پیش‌نمایش لینک (تلگرام، واتساپ) | تگ‌های `og:` و فایل `assets/og.png` |
| محل ذخیره‌ی باغ | `KEY` (اگر چند نسخه روی یک دامنه داری برای هر کدام یکی متفاوت بگذار) |

### خصوصی نگه داشتن (بدون ورود به گوگل)
هر صفحه تگ‌های `noindex` دارد و `.htaccess` روی سرورهای آپاچی هدر `X-Robots-Tag` می‌فرستد. اسم پوشه را غیرقابل‌حدس بگذار و لینک را عمومی منتشر نکن. **توجه:** `robots.txt` فقط در *ریشه‌ی* دامنه کار می‌کند و نسخه‌ی داخل این مخزن فقط نمونه است. اگر می‌خواهی صفحه در گوگل بیاید، تگ‌های `robots` و `googlebot` و فایل `.htaccess` را حذف کن.

### مرورگرها و نکته‌ها
- برای مرورگرهای مدرن موبایل ساخته شده؛ نویسنده روی کروم اندروید تست کرده است.
- **iOS (سافاری ۱۵ به بالا): انتظار می‌رود کار کند ولی تست نشده.** نکته‌ها: ارسال عکس با Web Share پشتیبانی می‌شود؛ **کلید بی‌صدای آیفون** همه‌ی صداها (افکت و موزیک) را قطع می‌کند؛ روی iOS لرزش وجود ندارد؛ سافاری ممکن است بعد از حدود ۷ روز بدون بازدید اطلاعات ذخیره‌شده را پاک کند، مگر اینکه سایت به صفحه‌ی اصلی اضافه شده باشد؛ دکمه‌ی «ذخیره‌ی عکس» ممکن است عکس را باز کند، پس انگشت را روی عکس نگه دار.
- ارسال عکس و بعضی قابلیت‌ها به **HTTPS** نیاز دارند.
- فونت‌ها (وزیرمتن / Nunito) از Google Fonts لود می‌شوند. برای حریم خصوصی کامل، خودت هاستشان کن.

### منابع و مجوز
- کد: [MIT](LICENSE) (عبارت `[Your Name]` را در فایل لایسنس عوض کن).
- فایل `assets/music.mp3` یک لوپ اورجینال و ساخته‌شده با کد است و با CC0 منتشر شده. اگر آهنگ خودت را گذاشتی، مطمئن شو حق انتشار آن را داری.
- فونت‌ها تحت SIL Open Font License هستند (از Google Fonts لود می‌شوند و داخل پروژه نیستند).

</div>
