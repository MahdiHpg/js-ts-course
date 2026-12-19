<div dir="rtl">

# 🎓 دوره جامع JavaScript و TypeScript — از «متغیر یعنی چی؟» تا «آماده کد زدن توی شرکت»

<div align="center">

[![Language](https://img.shields.io/badge/Language-%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-success?style=for-the-badge)](#)
[![Format](https://img.shields.io/badge/Format-PDF%20%2B%20Markdown-orange?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)](#)

</div>

> **تنظیم و گردآوری:** [مهدی حیدرپور](https://mahdi-hp.ir/)  
> **نسخه دوره:** ۲۰۲۶ — سازگار با **Node.js 22.18+ / Node 24** (اجرای مستقیم فایل `.ts`)، **TypeScript 5.8+** (`erasableSyntaxOnly`)، **React 19** و **Zod v4**  
> **مخاطب:** از اولین خط کد عمرت تا سطحی که در هر پروژه‌ای (React، Next.js، Node.js) با خیال راحت JS و TS بنویسی  
> **ساختار:** دو بخش — **JavaScript عمیق (فصل ۱ تا ۸)** و **TypeScript از صفر تا پروژه واقعی (فصل ۹ تا ۱۲)** — به‌علاوه چیت‌شیت و فرهنگ اصطلاحات (فصل ۱۳)

---

## 🎯 چرا JS و TS رو با هم یاد بگیری؟

- **JavaScript** زبون زنده وب است: هر مرورگر، هر فریم‌ورک فرانت (React/Next) و سمت سرور (Node.js) با این می‌چرخد. بدون JS عملاً هیچ وب‌اپ مدرن نداریم.
- **TypeScript** همون JavaScript است که یک سپر محافظ پوشیده: توی آگهی‌های شغلی جدی امروز، TS دیگر «امتیاز اضافه» نیست — **پیش‌فرض شرکت‌هاست**.
- ترتیب طلایی یادگیری هم همین است: اول JS را واقعی و عمیق بفهم (بدون حفظ کردن سطحی)، بعد برو سراغ TS — چون TS فقط قوانین سخت‌گیرانه‌تر و **Type Safety** (ایمنی تایپ — سپر ضد باگ قبل از اجرا!) روی همون JS است، نه یک زبان فضایی جدید.
- توی این دوره، همه‌چیز طوری توضیح داده شده که حتی یک بچه‌ی ۱۰ ساله‌ی کنجکاو هم **Closure**، **Event Loop**، **Promise** و **Generics** را در چند ثانیه توی ذهنش مجسم کند؛ و هم‌زمان نکات واقعی بازار کار و مصاحبه را دستت بگیری.

---

## 🗺️ نقشه دوره

### بخش اول — JavaScript (فصل ۱ تا ۸)

| فصل | موضوع | چی یاد می‌گیری |
|---|---|---|
| [فصل ۱](./01-setup-basics.md) | نصب و شروع از صفر | نصب Node روی ویندوز، سه راه اجرا، `const`/`let`، انواع داده، عملگرها، Template Literal |
| [فصل ۲](./02-control-flow.md) | تصمیم‌گیری و تکرار | `if/else`، **Truthy/Falsy**، `switch`، حلقه‌ها، توابع پایه |
| [فصل ۳](./03-functions-deep.md) | توابع عمیق 🧠 | **Scope**، **Hoisting**، **Closure** (کوله‌پشتی حافظه!)، Arrow Function، Callback |
| [فصل ۴](./04-objects-arrays.md) | آبجکت و آرایه | ساختار داده، Destructuring، Spread/Rest، `map`/`filter`/`find`/`reduce` |
| [فصل ۵](./05-strings-numbers-json.md) | ابزارهای داده | متدهای رشته، تله‌های اعشار، `Intl` فارسی، `Date`، و **JSON** |
| [فصل ۶](./06-dom-events.md) | DOM و رویدادها 🌐 | انتخاب و تغییر صفحه، امنیت در برابر XSS، رویدادها، پروژه Todo با JS خالص |
| [فصل ۷](./07-async.md) | Async کامل ⚡ | **Event Loop**، Callback → **Promise** → `async/await`، `Promise.all` و `fetch` |
| [فصل ۸](./08-modules-errors.md) | ماژول، خطا و دیباگ | ماژول‌های ESM (`import`/`export`)، `try/catch`، دیباگ با DevTools و `debugger` |

### بخش دوم — TypeScript (فصل ۹ تا ۱۲)

| فصل | موضوع | چی یاد می‌گیری |
|---|---|---|
| [فصل ۹](./09-ts-setup-basics.md) | TS از صفر 🛡️ | چرا TS، کامپایل با `tsc` vs اجرای مستقیم `node app.ts` در Node 24، `any` در برابر `unknown` |
| [فصل ۱۰](./10-ts-objects-types.md) | مدل‌سازی و Generics | `interface` و `type`، **Type Narrowing**، Discriminated Union، **Generics** `<T>` |
| [فصل ۱۱](./11-ts-advanced.md) | TS پیشرفته | Utility Types (`Partial`/`Pick`/`Omit`)، Type Guard با `is`، `satisfies`، `strict mode` |
| [فصل ۱۲](./12-ts-in-practice.md) | TS در پروژه واقعی 🚀 | تایپ کردن API، React 19 (`SubmitEvent` و Props)، اعتبارسنجی با **Zod v4** |

### فصل پایانی

| فصل | موضوع | چی یاد می‌گیری |
|---|---|---|
| [فصل ۱۳](./13-cheatsheet.md) | چیت‌شیت + گلاساری | مرور سریع JS و TS + فرهنگ اصطلاحات عامیانه (**Dev Slang**) + نقشه راه |

---

## 🧪 زمین تمرین

این دوره فقط برای خواندن نیست — باید دست‌به‌کیبورد بشی و کدها را اجرا کنی! همه‌چیز با Node.js اجرا می‌شود (توی فصل ۱ نصبش می‌کنیم):

```bash
mkdir js-ts-playground && cd js-ts-playground
node                # REPL — کد بنویس و همون لحظه جواب بگیر (خروج با .exit)
```

**قانون طلایی دوره:** هر مثال را **خودت تایپ کن و بشکونش** — JavaScript با خیره شدن به صفحه یاد گرفته نمی‌شود؛ با دیدن ارور قرمز و فهمیدن دلیلش می‌ره توی خونت. خطاها دشمن تو نیستند، راهنمایت هستند!

---

## 📋 پیش‌نیاز

هیچ! دوره از «متغیر دقیقاً چیه؟» شروع می‌شود. (فقط برای اجرای دستورات ترمینال، اگر کمی با خط فرمان آشنایی داری کارت سریع‌تر راه می‌افتد — فصل ۱ همه‌چیز را از اول می‌گوید.)

---

## 📄 نسخه PDF

نسخه PDF رنگی و راست‌به‌چپ (با فونت وزیرمتن) کنار فایل‌های همین پوشه است: **«دوره کامل JavaScript و TypeScript.pdf»**. اگر فصل‌ها را ویرایش کردی و خواستی PDF را دوباره بسازی:

```bash
python build/build_pdf.py
```

---

## 🏷️ کلمات کلیدی و برچسب‌های سئو (SEO Keywords & Tags)

> **تگ‌های پیشنهادی برای مخزن گیت‌هاب (Topics):**  
> `javascript, typescript, es6, async-await, modern-js, web-dev, persian-tutorial, farsi, آموزش-جاوااسکریپت, آموزش-تایپ-اسکریپت`

**کلمات کلیدی جستجو:**  
آموزش صفر تا صد جاوا اسکریپت و تایپ اسکریپت، کتاب آموزش TypeScript به زبان فارسی pdf، مفاهیم پیشرفته JS، پرامیس ها و Event Loop، جاوا اسکریپت برای بازار کار

---

## 📥 دانلود مستقیم نسخه نهایی کتاب (PDF)

اگه می‌خوای نسخه کامل کتاب رو با کیفیت بالا دانلود کنی و حتی آفلاین یا پرینت‌شده بخونیش:

👉 **[دانلود کتاب کامل PDF (حجم ۳.۸ مگابایت)](https://github.com/MahdiHpg/js-ts-course/releases/download/v1.0/JavaScript.TypeScript.pdf)**

</div>
