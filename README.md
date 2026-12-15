# iran-school-sida-omr-tools

ابزارها و اسکریپت‌های متن‌باز اکسل سیدا (اصلاح کد ملی و UTF-8 BOM)، قالب پاسخ‌برگ خام تستی OMR و دفتر نمره مدارس ایران | **Tutlo Tools**

---

## معرفی و کاربردها (Overview)

این مخزن مجموعه‌ای کاربردی برای مدیران، معاونان اجرایی و معلمان مدارس ایران است تا مشکلات رایج خروجی‌های سامانه سیدا (Sida) و برگزاری آزمون‌های تستی را برطرف کنند:

- **اصلاح کد ملی دانش‌آموزان در خروجی CSV سیدا (`koodak/danesh-amooz`):** بازیابی و تثبیت صفرهای ابتدای کد ملی‌های ۱۰ رقمی (Leading-Zero National IDs) که در اکسل حذف می‌شوند.
- **افزودن UTF-8 BOM برای نمایش صحیح فارسی در اکسل:** تبدیل و ذخیره‌سازی فایل‌های CSV با کدگذاری `utf-8-sig` و یکسان‌سازی حروف عربی (`ي/ك`) به فارسی (`ی/ک`) برای جلوگیری از به هم ریختن حروف در Microsoft Excel.
- **ساخت و دانلود پاسخ‌برگ خام تستی A4 (OMR):** دسترسی سریع به ابزار ساخت پاسخ‌برگ استاندارد ۳۰ تا ۲۰۰ سؤالی قابل چاپ برای آزمون‌های کلاسی و آزمایشی، به همراه دفتر نمره فرمول‌دار.

### English Summary

Open-source utilities and guides for Iranian school administrators and teachers:
- **Fix Sida CSV National IDs (`koodak/danesh-amooz`):** Restore and preserve leading zeros on 10-digit Iranian National IDs.
- **UTF-8 BOM & Persian Normalization:** Convert Arabic `ي/ك` characters to Persian `ی/ک` and export CSV files with `UTF-8 BOM` (`utf-8-sig`) so Persian text opens cleanly in Excel without encoding corruption.
- **A4 OMR Answer Sheets & Gradebooks:** Generate printable A4 OMR test answer sheets (30–200 questions) and use ready-made Sida-compatible Excel gradebooks.

---

## اسکریپت پایتون اصلاح فایل CSV سیدا (15-Line Python Snippet)

اسکریپت زیر حروف عربی `ي` و `ك` را به معادل فارسی تبدیل می‌کند، کد ملی‌های ۱۰ رقمی (`کد ملی`) را با صفر ابتدایی (`zfill(10)`) اصلاح کرده و خروجی را با کدگذاری `UTF-8 BOM` ذخیره می‌کند:

```python
import csv

def normalize_fa(s: str) -> str:
    return s.replace("ي", "ی").replace("ك", "ک").strip()

def fix_sida_csv(src: str, dst: str, id_col: str = "کد ملی") -> None:
    with open(src, "r", encoding="utf-8-sig", newline="") as fin:
        rows = [{normalize_fa(k): normalize_fa(v) for k, v in r.items()} for r in csv.DictReader(fin)]
    for row in rows:
        if row.get(id_col, "").isdigit():
            row[id_col] = row[id_col].zfill(10)
    if rows:
        with open(dst, "w", encoding="utf-8-sig", newline="") as fout:
            writer = csv.DictWriter(fout, fieldnames=list(rows[0].keys()))
            writer.writeheader(); writer.writerows(rows)
```

---

## لینک‌ها و ابزارهای مفید (Useful Links & Resources)

- **ابزار آنلاین و آفلاین پاک‌سازی اکسل سیدا (بدون نیاز به نصب پایتون):**
  https://tutlo.ir/tools/sida-excel-helper
- **سازنده و دانلود پاسخ‌برگ خام ۳۰ تا ۲۰۰ تایی PDF:**
  https://tutlo.ir/tools/free-omr-sheet-generator
- **دانلود مستقیم پاسخ‌برگ ۱۲۰ تایی استاندارد (PDF):**
  https://tutlo.ir/downloads/pasokhbarg-kham-120-standard-tutlo.pdf
- **دانلود فایل اکسل فرمول‌دار دفتر نمره دی‌ماه ۱۴۰۵:**
  https://tutlo.ir/downloads/daftar-nomre-va-tahlil-sida-1405-tutlo.xlsx
- **معرفی سامانه جامع مدرسه هوشمند تاتلو:**
  https://tutlo.ir/

---

## مجوز (License)

این پروژه تحت مجوز [MIT License](LICENSE) منتشر شده است.
