<div align="center">

# کتاب زبان برنامه‌نویسی Rust — نسخهٔ HTML فارسی

**Persian Rust Book · Prebuilt mdBook Website**

[![Source CI](https://github.com/persian-rust/book/actions/workflows/main.yml/badge.svg)](https://github.com/persian-rust/book/actions/workflows/main.yml)
[![Automated Build](https://github.com/persian-rust/book/actions/workflows/deploy.yml/badge.svg)](https://github.com/persian-rust/book/actions/workflows/deploy.yml)
[![GitHub Pages](https://github.com/persian-rust/persian-book/actions/workflows/static.yml/badge.svg)](https://github.com/persian-rust/persian-book/actions/workflows/static.yml)

**[📖 مطالعهٔ آنلاین](https://rustbook.drunkleen.com/) · [📝 مخزن منبع کتاب](https://github.com/persian-rust/book) · [🐛 گزارش مشکل](https://github.com/persian-rust/book/issues) · [🤝 مشارکت در ترجمه](https://github.com/persian-rust/book/blob/main/CONTRIBUTING.md)**

</div>

---

<div dir="rtl">

## معرفی

این مخزن، **نسخهٔ HTML آمادهٔ انتشار** کتاب فارسی *The Rust Programming Language* را نگه‌داری می‌کند. فایل‌های اینجا خروجی تولیدشده با [mdBook](https://github.com/rust-lang/mdBook) هستند؛ **متن اصلی فارسی، مثال‌های Rust، تنظیمات ساخت، قالب و ابزارهای توسعه در مخزن جداگانهٔ [persian-rust/book](https://github.com/persian-rust/book) قرار دارند**.

هدف از جداسازی، انتشار سریع یک وب‌سایت ایستا روی GitHub Pages و جدا نگه‌داشتن کد منبع کتاب از فایل‌های HTML تولیدشده است. برای مطالعهٔ کتاب نیازی به نصب Rust یا mdBook ندارید: [وب‌سایت کتاب را باز کنید](https://rustbook.drunkleen.com/).

> **نکته برای مشارکت‌کنندگان:** برای اصلاح ترجمه، مثال‌ها، لینک‌ها، مشکلات راست‌به‌چپ (RTL) یا قالب، ابتدا در **مخزن منبع** Issue یا Pull Request باز کنید. ویرایش دستی HTML تولیدشده در این مخزن پایدار نیست؛ خروجی‌های بعدی می‌توانند آن را بازنویسی کنند.

## پیوندهای اصلی

| بخش | لینک |
| :--- | :--- |
| خواندن کتاب فارسی | [rustbook.drunkleen.com](https://rustbook.drunkleen.com/) |
| مخزن منبع Markdown و Rust | [persian-rust/book](https://github.com/persian-rust/book) |
| مخزن خروجی HTML (همین مخزن) | [persian-rust/persian-book](https://github.com/persian-rust/persian-book) |
| مخزن کتاب انگلیسی Rust | [rust-lang/book](https://github.com/rust-lang/book) |
| نسخهٔ رسمی انگلیسی برای مطالعه | [doc.rust-lang.org/book](https://doc.rust-lang.org/book/) |
| CI منبع | [Run tests / package tests / lints](https://github.com/persian-rust/book/actions/workflows/main.yml) |
| ساخت و ارسال خروجی HTML | [Deploy Persian Rust Book](https://github.com/persian-rust/book/actions/workflows/deploy.yml) |
| انتشار GitHub Pages مقصد | [Deploy compiled Persian RustBook to Pages](https://github.com/persian-rust/persian-book/actions/workflows/static.yml) |
| گزارش باگ یا پیشنهاد اصلاح | [Issues در مخزن منبع](https://github.com/persian-rust/book/issues) |
| راهنمای مشارکت | [CONTRIBUTING.md](https://github.com/persian-rust/book/blob/main/CONTRIBUTING.md) |

## این مخزن چه چیزی دارد؟

برخلاف [مخزن منبع](https://github.com/persian-rust/book)، فایل‌های اصلی این مخزن **صفحات ساخته‌شده** هستند. ساختار نمونه:

```text
persian-book/
├── index.html                   # صفحهٔ اصلی کتاب
├── print.html                    # نسخهٔ یکپارچهٔ مناسب چاپ
├── ch01-*.html                # صفحات فصل‌های کتاب
├── ch21-*.html
├── appendix-*.html        # پیوست‌ها
├── searchindex.json       # داده‌های جست‌وجو
├── searchindex.js
├── book.js                       # اسکریپت‌های رابط کتاب
├── css/                            # فایل‌های استایل تولیدشده
├── fonts/                         # فونت‌های موردنیاز
├── theme/                       # دارایی‌های قالب
├── img/                           # تصاویر
├── FontAwesome/         # آیکون‌ها
├── CNAME                      # دامنهٔ اختصاصی
├── .nojekyll                     # جلوگیری از پردازش Jekyll
├── .mdbook-generated.json   # فهرست فایل‌های تحت مدیریت Build
├── README.md             # همین مستند؛ دستی و حفاظت‌شده
└── .github/workflows/
    └── static.yml              # ارسال محتوای مخزن به GitHub Pages
```

این فهرست، نمایی ساده‌شده از ساختار است؛ نام صفحات و دارایی‌های تولیدی می‌تواند با نسخهٔ کتاب تغییر کند. برخی صفحات با نام‌های قدیمی برای حفظ لینک‌های پیشین به صفحه‌های جدید Redirect می‌شوند.

### فایل‌های تولیدی و فایل‌های تحت مدیریت مقصد

- **تولیدی:** صفحات `*.html`، فهرست جست‌وجو، CSS و JavaScript، تصاویر و سایر فایل‌های خروجی mdBook.
- **تحت مدیریت مقصد:** `README.md`، `CNAME`، `.nojekyll` و تنظیمات `.github/`.
- **فهرست مدیریت‌شده:** `.mdbook-generated.json` ثبت می‌کند کدام فایل‌ها در انتشار قبلی توسط سیستم ساخت ایجاد شده‌اند تا فایل‌های قدیمی تولیدی با اطمینان حذف شوند، بدون اینکه فایل‌های مستقل مقصد حذف شوند.

اسکریپت [`ci/sync-deployment.py`](https://github.com/persian-rust/book/blob/main/ci/sync-deployment.py) مالکیت فایل‌ها را کنترل می‌کند و در صورت برخورد خروجی تولیدشده با یک فایل متعلق به مقصد، فرایند را متوقف می‌کند. بنابراین README نباید در خروجی mdBook تولید شود یا به‌عنوان فایل تولیدی ثبت شود.

## کتاب چگونه ساخته و منتشر می‌شود؟

```mermaid
flowchart TD
    A["تغییر و Push در book / main"] --> B["GitHub Actions: CI"]
    B --> C{"همهٔ Jobها موفق‌اند؟"}
    C -- "خیر" --> X["انتشار جدید متوقف می‌شود"]
    C -- "بله" --> D["Deploy workflow: انتخاب SHA تأییدشده"]
    D --> E["نصب Rust، mdBook و پردازنده‌های کتاب"]
    E --> F["mdbook build → HTML/CSS/JS"]
    F --> G["همگام‌سازی خروجی با persian-book / master"]
    G --> H{"فایلی تغییر کرده؟"}
    H -- "خیر" --> I["بدون Commit جدید"]
    H -- "بله" --> J["Commit و Push در master"]
    J --> K["GitHub Pages"]
    K --> L["rustbook.drunkleen.com"]
```

این فرایند شامل **سه مرحلهٔ مجزا** است:

**۱. اعتبارسنجی منبع در `book`** — Workflow با عنوان [CI](https://github.com/persian-rust/book/actions/workflows/main.yml) روی Push و Pull Request اجرا می‌شود و تست‌های کتاب، تست‌های Package و Lint را بررسی می‌کند.

**۲. تولید و انتقال سایت** — Workflow [`deploy.yml`](https://github.com/persian-rust/book/blob/main/.github/workflows/deploy.yml) پس از **موفقیت CI ناشی از Push به `main`** فعال می‌شود. از SHA تأییدشده استفاده می‌کند، با `mdbook build` سایت را می‌سازد و پس از بررسی تازه‌بودن نسخه، خروجی را به `persian-rust/persian-book` می‌فرستد. امکان اجرای دستی برای بررسی/ساخت و انتشار کنترل‌شده نیز تعریف شده است.

**۳. انتشار وب‌سایت** — تنظیمات GitHub Pages مقصد از شاخهٔ `master` در ریشهٔ مخزن (`/`) استفاده می‌کنند. علاوه بر این، Workflow [`static.yml`](https://github.com/persian-rust/persian-book/blob/master/.github/workflows/static.yml) برای انتشار محتوای استاتیک در GitHub Pages وجود دارد. پس از تأیید تنظیمات و موفقیت فرایند Pages، فایل‌ها از دامنهٔ کتاب قابل دسترسی‌اند.

> **نکته:** تعریف Workflow به‌تنهایی تضمین نمی‌کند که هر انتشار موفق بوده است. برای وضعیت هر انتشار، تاریخچهٔ [Build و Deployment](https://github.com/persian-rust/book/actions/workflows/deploy.yml) و [GitHub Pages](https://github.com/persian-rust/persian-book/actions/workflows/static.yml) را بررسی کنید.

### حفاظت‌های انتشار خودکار

- انتشار فقط برای Commit تأییدشدهٔ شاخهٔ اصلی انجام می‌شود، نه هر تغییر در Branch یا Pull Request.
- Workflow پیش از ساخت و پیش از Push دوباره بررسی می‌کند که SHA همچنان نوک شاخهٔ `main` باشد؛ نسخهٔ قدیمی نباید نسخهٔ جدیدتر را جایگزین کند.
- انتشارهای Production با تنظیمات Concurrency به‌صورت سریالی انجام می‌شوند.
- در صورت یکسان بودن خروجی، Commit بی‌مورد ساخته نمی‌شود.
- فایل‌های تولیدی قدیمی حذف می‌شوند ولی فایل‌های تحت مدیریت مقصد حفظ می‌شوند.
- توکن ارسال خروجی باید در Secret محیط `production` با نام `BOOK_DEPLOY_TOKEN` ذخیره شود؛ مقدار آن هرگز نباید در مخزن قرار گیرد.
- متغیر Repository با نام `BOOK_DEPLOY_ENABLED` کنترل می‌کند که مرحلهٔ Publish فعال باشد یا نه.

## ساخت محلی از روی سورس

**این مخزن برای Build کردن منبع کتاب نیست** و فایل `book.toml` و متن Markdown اصلی را ندارد. برای بازسازی فایل‌های HTML باید از مخزن [`book`](https://github.com/persian-rust/book) شروع کنید.

### پیش‌نیازها

- [Git](https://git-scm.com/)
- [Rust و rustup](https://rustup.rs/)؛ Toolchain پروژه در `rust-toolchain` نسخهٔ `1.99` را مشخص کرده است.
- [mdBook](https://github.com/rust-lang/mdBook) نسخهٔ `0.4.45` مطابق Workflow انتشار.
- پردازنده‌های اختصاصی mdBook که در `packages/mdbook-trpl` منبع کتاب قرار دارند.

### دستورات نمونه (Linux / macOS)

```bash
git clone https://github.com/persian-rust/book.git
cd book

rustup toolchain install 1.99 --profile minimal

# نصب نسخهٔ mdBook استفاده‌شده در Pipeline
cargo +1.99 install mdbook --locked --version 0.4.45

# نصب پردازنده‌های موردنیاز کتاب
cargo +1.99 install --locked --path packages/mdbook-trpl

# ساخت HTML
mdbook build

# خروجی عادی در پوشهٔ book/ تولید می‌شود
```

برای اجرای سرور پیش‌نمایش، از ریشهٔ مخزن منبع:

```bash
mdbook serve --open
```

با این روش، قالب، فونت‌ها، CSS اختصاصی، فهرست‌ها، لینک‌های قدیمی Redirect شده و جهت متن فارسی/کدهای Rust طبق تنظیمات مخزن منبع تولید می‌شوند.

### ساخت دقیق‌تر مانند GitHub Actions

در Workflow انتشار، خروجی با مسیر جداگانه ساخته می‌شود:

```bash
mdbook build --dest-dir /tmp/persian-rust-site
```

**توجه:** دستورهای بالا برای Build محلی هستند و خروجی را خودکار در مخزن مقصد Push نمی‌کنند. انتشار رسمی و همگام‌سازی مالکیت فایل‌ها را به Pipeline اصلی بسپارید.

## نمونهٔ مسیر کاری توسعه‌دهنده

اگر مثلاً ترجمهٔ یک بخش از فصل چهارم نیاز به اصلاح داشته باشد:

1. در [مخزن منبع](https://github.com/persian-rust/book) فایل مرتبط در `src/` را اصلاح کنید.
2. تغییرات را با Build و تست‌های مناسب بررسی و به `main` ارسال کنید.
3. پس از موفقیت CI، Pipeline خروجی را با mdBook می‌سازد.
4. HTML جدید به مخزن حاضر در `master` Push می‌شود (در صورت فعال بودن انتشار).
5. GitHub Pages نسخهٔ ساخته‌شده را در [سایت کتاب](https://rustbook.drunkleen.com/) ارائه می‌کند.

هیچ ویرایش دستی در فایل‌های `ch*.html` این مخزن لازم نیست.

## بررسی کیفیت

معیارهای بررسی در مخزن منبع نگه‌داری می‌شوند. از جمله:

| بررسی | محل اجرا |
| :--- | :--- |
| نمونه‌کدها و مثال‌های Rust | [CI — Run tests](https://github.com/persian-rust/book/actions/workflows/main.yml) |
| آزمون ابزارها و پردازنده‌ها | [CI — Run package tests](https://github.com/persian-rust/book/actions/workflows/main.yml) |
| Spellcheck، Shellcheck، مراجع و لینک‌ها | [CI — Run lints](https://github.com/persian-rust/book/actions/workflows/main.yml) |
| ساخت فایل‌های HTML | [Deploy workflow](https://github.com/persian-rust/book/actions/workflows/deploy.yml) |
| انتشار خروجی در وب | [GitHub Pages workflow](https://github.com/persian-rust/persian-book/actions/workflows/static.yml) |

فایل‌های این مخزن خروجی این فرایند هستند و جایگزین آزمون خود کد منبع نمی‌شوند.

## مشارکت و گزارش اشکال

برای گزارش غلط املایی، مشکل فنی مثال‌ها، خطای لینک، نقص ترجمه، ایراد جست‌وجو یا نمایش RTL:

- [Issue جدید در مخزن منبع باز کنید](https://github.com/persian-rust/book/issues/new).
- پیش از مشارکت، [راهنمای مشارکت](https://github.com/persian-rust/book/blob/main/CONTRIBUTING.md) را بخوانید.
- درخواست تغییر در متن کتاب باید به مخزن `book` ارسال شود، نه به HTML ساخته‌شده.
- برای گزارش اشکال مخصوص GitHub Pages یا Sync، نام Workflow، لینک Run، SHA مربوط و URL صفحهٔ آسیب‌دیده را ضمیمه کنید؛ **هیچ‌گاه Token یا Secret را منتشر نکنید**.

## دامنه و میزبانی

وب‌سایت در [**rustbook.drunkleen.com**](https://rustbook.drunkleen.com/) منتشر می‌شود. دامنهٔ اختصاصی در فایل [`CNAME`](CNAME) ثبت شده و [`.nojekyll`](.nojekyll) باعث می‌شود GitHub Pages فایل‌های خروجی mdBook را از مسیر پردازش Jekyll عبور ندهد.

برای بررسی وضعیت HTTPS، گواهی و تنظیمات دامنه، از [Settings → Pages](https://github.com/persian-rust/persian-book/settings/pages) استفاده کنید.

## مجوزها و انتساب

این پروژه ترجمهٔ فارسی کتاب *The Rust Programming Language* است. نویسندگان و مشارکت‌کنندگان اثر اصلی در [مخزن رسمی Rust](https://github.com/rust-lang/book) و [مخزن منبع فارسی](https://github.com/persian-rust/book) معرفی شده‌اند.

کد و محتوای منبع طبق مستندات پروژه تحت مجوز **MIT یا Apache License 2.0، به انتخاب استفاده‌کننده** ارائه می‌شوند. برای شرایط دقیق و متن کامل مجوزها، به [LICENSE-MIT](https://github.com/persian-rust/book/blob/main/LICENSE-MIT)، [LICENSE-APACHE](https://github.com/persian-rust/book/blob/main/LICENSE-APACHE) و [COPYRIGHT](https://github.com/persian-rust/book/blob/main/COPYRIGHT) مراجعه کنید. مجوزها و حق انتساب منابع ثالث همراه خروجی نیز باید رعایت شوند.

---

<div align="center">

**برای خواندن کتاب:** [rustbook.drunkleen.com](https://rustbook.drunkleen.com/)

**برای اصلاح کتاب:** [github.com/persian-rust/book](https://github.com/persian-rust/book)

**این مخزن = خروجی ساخته‌شدهٔ mdBook، نه منبع ویرایش ترجمه**

</div>

</div>
