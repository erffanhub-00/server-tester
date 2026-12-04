# Server Tester

> [English](README.md)

تست‌کننده شبکه چندپروتکلی برای استخرهای ماینینگ، CDNها، DNS و بیشتر.

[![CI](https://github.com/erffanhub-00/server-tester/actions/workflows/ci.yml/badge.svg)](https://github.com/erffanhub-00/server-tester/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Server Tester یک ابزار CLI پاورشل است که تاخیر شبکه، تلفات پکت، جیتر، اتصال TCP و پروتکل‌های سطح اپلیکیشن را روی چند سرور هم‌زمان تست می‌کند. هر لایه جدا اندازه‌گیری می‌شود — ICMP، بعد TCP، بعد پروتکل اپلیکیشن (HTTP / HTTPS / Stratum) — پس یک نتیجه HTTPS کند، شبکه سریع زیرش را پنهان نمی‌کند.

هسته مفید این ابزار به‌صورت [net-tester](https://github.com/erffanhub-00/net-tester) (گو، رابط گرافیکی) بازسازی شده؛ این ریپو پیاده‌سازی اصلی پاورشل باقی می‌ماند.

## امکانات

- تست لایه‌ای: تاخیر ICMP، زمان اتصال TCP، هندشیک پروتکل اپلیکیشن
- تست موازی با runspaceهای پاورشل (قابل تنظیم با `-MaxWorkers`)
- پروتکل‌ها: ICMP، TCP، HTTP، HTTPS، Stratum V1
- اعتبارسنجی گواهی TLS، به‌صورت پیش‌فرض روشن (`-ValidateTls`)
- آمار کامل: Min / Avg / P50 / P95 / P99 / Max، جیتر، انحراف معیار، تلفات پکت
- وضعیت هر سرور: `OK` / `Reachable` / `Degraded` / `Down`
- کانفیگ JSON با اعتبارسنجی سخت‌گیرانه (پورت بد، نام هاست بد و سرورهای تکراری قبل از تست گرفته می‌شوند)
- خروجی تمیز: CSV ساده‌شده + JSON ساخت‌یافته
- مهلت سخت تست با توقف اجباری ورکر
- منوی تعاملی + حالت CLI
- ویندوز / لینوکس / مک، بدون وابستگی خارجی

## شروع سریع

بدون نیاز به نصب. پاورشل ۷ به بالا روی همه پلتفرم‌ها توصیه می‌شود؛ Windows PowerShell 5.1 هم ابزار را با `run.bat` اجرا می‌کند، ولی تحت پوشش CI نیست. روی لینوکس، پینگ ICMP ممکن است به دسترسی بالا (CAP_NET_RAW) یا روت نیاز داشته باشد.

```bash
git clone https://github.com/erffanhub-00/server-tester.git
cd server-tester
```

ویندوز:

```cmd
run.bat
```

لینوکس / مک:

```bash
./run.sh
```

یا روی هر پلتفرمی:

```powershell
pwsh -File ServerTester.ps1
```

`run.bat` اول `pwsh` (پاورشل ۷) را ترجیح می‌دهد و اگر نباشد به Windows PowerShell 5.1 برمی‌گردد. `run.sh` چک می‌کند که `pwsh` وجود داشته باشد و نسخه ۷ یا جدیدتر باشد.

## استفاده

منوی تعاملی:

```powershell
pwsh -File ServerTester.ps1
```

تست یک دسته از خط فرمان:

```powershell
pwsh -File ServerTester.ps1 -CategoryName mining_viabtc -Packets 50 -NoMenu
```

فایل کانفیگ سفارشی:

```powershell
pwsh -File ServerTester.ps1 -ConfigFile my-categories.json -CategoryName custom -Packets 25 -NoMenu
```

ورکر کمتر، تایم‌اوت بیشتر:

```powershell
pwsh -File ServerTester.ps1 -CategoryName cdn -Packets 10 -MaxWorkers 5 -AppTimeoutMs 10000 -NoMenu
```

### مرجع CLI

| پارامتر | پیش‌فرض | توضیح |
| --- | --- | --- |
| `-CategoryName` | — | دسته از `categories.json` |
| `-Packets` | `20` | تعداد تست ICMP برای هر سرور (۱ تا ۵۰۰، اجباری) |
| `-ConfigFile` | `categories.json` | فایل کانفیگ |
| `-OutputDir` | `output` | پوشه گزارش |
| `-NoMenu` | خاموش | رد کردن منوی تعاملی (به `-CategoryName` نیاز دارد) |
| `-ValidateTls` | `true` | اعتبارسنجی گواهی‌های TLS (برای رد کردن: `-ValidateTls:$false`) |
| `-MaxWorkers` | `20` | حداکثر ورکرهای موازی (۱ تا ۵۰) |
| `-PingTimeoutMs` | `2000` | تایم‌اوت ICMP برای هر پکت به میلی‌ثانیه (۱۰۰ تا ۶۰۰۰۰) |
| `-TcpTimeoutMs` | `3000` | تایم‌اوت اتصال TCP به میلی‌ثانیه (۱۰۰ تا ۶۰۰۰۰) |
| `-AppTimeoutMs` | `5000` | تایم‌اوت تست اپلیکیشن به میلی‌ثانیه (۱۰۰ تا ۶۰۰۰۰) |
| `-HttpMethod` | `HEAD` | متد HTTP: ‏`HEAD` یا `GET` |
| `-HttpVersion` | `1.1` | نسخه HTTP: ‏`1.0` یا `1.1` |

`-NoMenu` بدون `-CategoryName` (یا برعکس) خطاست و با کد ۱ خارج می‌شود.

### کانفیگ

دسته‌ها در `categories.json` تعریف می‌شوند:

```json
{
  "mining_viabtc": {
    "name": "ViaBTC Mining Pools",
    "description": "ViaBTC Stratum mining endpoints",
    "servers": ["btc.viabtc.io", "btc.viabtc.cc"],
    "ports": [3333, 443, 80],
    "stratum_ports": [3333],
    "http_ports": [80],
    "https_ports": [443]
  }
}
```

قوانین اعتبارسنجی:

- پورت‌ها باید بین ۱ تا ۶۵۵۳۵ باشند
- پورت‌های پروتکل باید در `ports` وجود داشته باشند
- یک پورت فقط می‌تواند متعلق به یک پروتکل اپلیکیشن باشد؛ پورت‌های بدون پروتکل فقط با TCP تست می‌شوند
- نام سرورها باید نام هاست یا IP معتبر باشند (فقط حروف، رقم، `. - : [ ]` — بدون فاصله یا خط جدید، پس تزریق هدر ممکن نیست)
- سرورهای تکراری در یک دسته یک بار تست می‌شوند؛ تکراری‌ها فهرست و با هشدار رد می‌شوند

دسته‌ای که اعتبارسنجی را رد کند با یک پیام خطای واضح رد می‌شود، به‌جای اینکه اجرا کرش کند.

دسته‌های داخلی: ViaBTC Mining Pools، Major Mining Pools، CDN Endpoints، Public DNS Resolvers، Cloud Providers، Crypto Exchanges، Custom Test Set. دسته `dns` فقط دسترسی TCP/HTTPS سرورهای DNS عمومی را چک می‌کند — کوئری DNS واقعی نمی‌فرستد.

### آمار

| معیار | توضیح |
| --- | --- |
| Loss | درصد تلفات پکت |
| Min / Avg / P50 / P95 / P99 / Max | صدک‌های تاخیر |
| Jitter | میانگین اختلاف تاخیر متوالی |
| Std Dev | پراکندگی تاخیر |

### وضعیت سرور

| وضعیت | معنی |
| --- | --- |
| OK | بدون تلفات پکت + حداقل یک پروتکل اپلیکیشن سالم |
| Reachable | بدون تلفات پکت، ولی بدون پروتکل اپلیکیشن سالم |
| Degraded | مقداری تلفات پکت (بین ۰٪ و ۱۰۰٪) |
| Down | ۱۰۰٪ تلفات پکت |

### خروجی

نتیجه‌ها خودکار به‌صورت CSV و JSON خروجی گرفته می‌شوند در `output/server_tester_<category>_<timestamp>.csv` / `.json`.

CSV — ساده‌شده، ۱۴ ستون:

```csv
"Rank","Server","IP","Category","Status","Packet Loss %","Avg Latency","P95 Latency","Jitter","Best Port","Best Protocol","TLS Valid","HTTP Status","Score"
"1","1.1.1.1","1.1.1.1","dns","OK","0","148.3","165","12.89","443","HTTPS","True","301","101.02"
"5","208.67.222.222","208.67.222.222","dns","Down","100",,,,"","","","","11149"
```

کد وضعیت HTTP فقط برای ۲۰۰ تا ۳۹۹ به‌عنوان OK شمرده می‌شود؛ ۴۰۴ یا ۵۰۰ OK نیست. `TLS Valid` فقط وقتی `True` است که اعتبارسنجی TLS واقعاً اجرا شده و قبول شده باشد، وقتی گواهی اعتبارسنجی را رد کند `False` است، و وقتی اعتبارسنجی رد شده یا قابل اعمال نیست خالی است.

JSON — ساخت‌یافته، یک آبجکت برای هر سرور:

```json
[
  {
    "rank": 1,
    "server": "1.1.1.1",
    "ip": "1.1.1.1",
    "category": "dns",
    "status": "OK",
    "latency": { "avg_ms": 148.3, "min_ms": 126, "max_ms": 173, "p95_ms": 165, "jitter_ms": 12.89 },
    "packets": { "sent": 20, "received": 20, "lost": 0, "loss_pct": 0 },
    "ports": { "tcp_open": [53, 443], "https_ok": [443], "best": 443, "best_protocol": "HTTPS", "tls_valid": true, "http_status": 301 },
    "score": 101.02
  }
]
```

### امتیازدهی

یک امتیاز اکتشافی مخصوص این پروژه. کمتر بهتر است.

```text
score = (loss x 10) + (avg x 0.5) + (jitter x 0.3) + (p95 x 0.2) + protocol_bonus
```

جایزه پروتکل: Stratum سالم ‎-۳۰، HTTPS سالم ‎-۱۰، HTTP سالم ۰، بدون پروتکل سالم ‎+۱۵۰. این امتیاز یک استاندارد صنعتی یا معیار جهانی کیفیت شبکه نیست.

وقتی یک سرور هیچ نمونه ICMP برنمی‌گرداند، امتیاز به‌جای ساختن بی‌سروصدا عدد، از مقادیر جایگزین نام‌دار استفاده می‌کند (`$script:SCORE_NO_DATA` و `$script:SCORE_PROTO_ONLY_*` در `src/Scoring.ps1`):

- بدون داده ICMP و بدون پروتکل سالم: avg/jitter/p95 به **9999** برمی‌گردند، پس سرور همیشه آخر مرتب می‌شود. بنابراین یک سرور Down (۱۰۰٪ تلفات، بدون پروتکل) امتیاز **11149** می‌گیرد = 100x10 + 9999x0.5 + 9999x0.3 + 9999x0.2 + 150.
- بدون داده ICMP ولی با پروتکل اپلیکیشن که جواب می‌دهد: سرور در دسترس است، پس مقادیر جایگزین بدبینانه ولی محدود اعمال می‌شوند (avg 500، jitter 100، p95 500).

### محدودیت‌های شناخته‌شده

- ICMP ممکن است توسط فایروال یا ISP مسدود شود؛ تست‌های TCP/اپلیکیشن ممکن است وقتی ICMP ناموفق است باز هم کار کنند.
- اعتبارسنجی TLS به‌صورت پیش‌فرض روشن است؛ برای رد کردن `-ValidateTls:$false` را بدهید (توصیه نمی‌شود).
- Stratum V1 پشتیبانی می‌شود؛ Stratum V2 نه.
- P95/P99 با تعداد پکت خیلی کم معنای کمتری دارند.
- نتیجه‌ها با مسیریابی، تراکم، ISP و بار سرور فرق می‌کنند.
- هیچ محدودیت نرخ داخلی فراتر از `-MaxWorkers` و `-Packets` نیست — فقط سرورهایی را تست کنید که مال خودتان است یا اجازه تستشان را دارید، و هر دو مقدار را برای هدف‌های شکننده کمتر کنید.

## ساختار پروژه

```text
server-tester/
├── ServerTester.ps1          # اسکریپت ورود: پارامترها، مسیرها، بارگذاری ماژول
├── ServerTester.Tests.ps1    # تست‌های Pester
├── src/
│   ├── State.ps1             # نسخه، ثابت‌ها، تم، پاک‌سازی
│   ├── UI.ps1                # ابتدایی‌های خروجی کنسول
│   ├── Config.ps1            # بارگذاری و اعتبارسنجی categories.json
│   ├── Scoring.ps1           # وضعیت، امتیازدهی، انتخاب بهترین پورت
│   ├── Worker.ps1            # ورکر اندازه‌گیری موازی (ICMP/TCP/HTTP/HTTPS/Stratum)
│   ├── Output.ps1            # نمایش رتبه‌بندی، خروجی CSV/JSON، جزئیات سرور
│   └── Menu.ps1              # منوی تعاملی، انتخاب دسته، اجرای تست
├── categories.json
├── CHANGELOG.md
├── LICENSE
├── .gitignore
├── .gitattributes
├── run.bat
├── run.sh
└── output/
    └── .gitkeep
```

`ServerTester.ps1` یک نقطه ورود نازک است: پارامترهای CLI را می‌خواند، مسیرهای کانفیگ/خروجی را حل می‌کند، ماژول‌های `src/` را dot-source می‌کند (همان اسکوپ اسکریپت، پس همه state های `$script:` مشترک‌اند)، و بعد منو یا یک دسته را اجرا می‌کند. ورکر اندازه‌گیری (`$script:WorkerScript` در `src/Worker.ps1`) عمداً خودکفاست — runspaceها نشست اصلی را نمی‌بینند، پس هر تابعی که لازم دارد داخل خودش زندگی می‌کند.

## توسعه

تست‌ها را اجرا کن (Pester 5 یا جدیدتر):

```powershell
Invoke-Pester -Path ServerTester.Tests.ps1 -Output Detailed
```

لینت (PSScriptAnalyzer، خطاها CI را fail می‌کنند):

```powershell
Invoke-ScriptAnalyzer -Path ServerTester.ps1 -Severity Error
Invoke-ScriptAnalyzer -Path src -Severity Error
```

نکته‌ها برای مشارکت‌کننده‌ها:

- رابط تعاملی عمداً از `Write-Host` استفاده می‌کند — این یک ابزار کنسول است، و خروجی ماشین‌خوان خروجی CSV/JSON است. هشدارهای PSScriptAnalyzer درباره `Write-Host` مورد انتظارند.
- بلاک‌های خالی `catch {}` همه پاک‌سازی با بهترین تلاش‌اند (بستن سوکت‌ها، dispose کردن runspaceها، پاک‌کردن کنسول) یا مسیرهای غیرکشنده مستند (خطای DNS ← IP ‏`N/A`، JSON ناقص Stratum ← ادامه خواندن). یک پاک‌سازی ناموفق نباید خطای دوم بالا بیاورد.
- `Get-Percentile` داخل اسکریپت‌بلاک ورکر زندگی می‌کند (`src/Worker.ps1`) چون runspaceها نشست اصلی را نمی‌بینند؛ تست‌ها آن را از طریق AST برای تست واحد استخراج می‌کنند.

مشارکت‌ها خوش‌آمدند: فورک کن، یک برنچ فیچر بساز، تغییرهات را بده، تست‌ها را اجرا کن و پول ریکوئست باز کن. گزارش باگ و درخواست فیچر هم خوش‌آمدند.

## لایسنس

MIT — فایل [LICENSE](LICENSE) را ببینید. این ابزار را فقط برای سرورها و زیرساختی استفاده کنید که مال خودتان است یا اجازه تستشان را دارید.

---

## Me

[![Telegram](https://img.shields.io/badge/Telegram-erffan__hub-blue?style=for-the-badge&logo=telegram)](https://t.me/erffan_hub)
[![Twitter](https://img.shields.io/badge/Twitter-@Erffanhub__00-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Erffanhub_00)
[![Gist](https://img.shields.io/badge/Gist-Profile-000000?style=for-the-badge&logo=github)](https://gist.github.com/erffanhub-00)
[![Github](https://img.shields.io/badge/Github-Profile-000000?style=for-the-badge&logo=github)](https://github.com/erffanhub-00)
