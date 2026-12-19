# فصل ۵ — رشته‌ها، اعداد، Date و JSON

> 🎯 **هدف این فصل:** ابزارهایی که توی هر پروژه واقعی لازمت می‌شن: تمیزکاری متن (**String**)، تله‌ی خنده‌دار اعشار در کامپیوتر (**Number**)، جواهر پنهان JS برای فارسی‌سازی تاریخ و قیمت (**`Intl`**)، کار با **Date**، و بسته پستچی‌های وب یعنی **JSON**!

---

## ۵.۱ — رشته‌ها (String): گردنبندِ مهره‌های ثابت

یک نکته مهم: رشته‌ها توی JS **Immutable** (تغییرناپذیر — مثل گردنبند مهره‌دوزی‌شده؛ نمی‌تونی یه مهره‌شو عوض کنی، باید یه گردنبند جدید بگیری!) هستند. پس متدهایی مثل `trim()` رشته جدید برمی‌گردونن و باید توی متغیر ذخیره‌ش کنی:

```js
const s = "  Hello JavaScript  ";

// پاکسازی و چک:
const clean = s.trim();          // "Hello JavaScript" — حذف فاصله‌های دو طرف
clean.length;                    // 16
clean.toUpperCase();             // همه بزرگ
"ali@dev.ir".includes("@");      // true — شامل هست؟
s.startsWith("  He");            // true
"report.pdf".endsWith(".pdf");   // true

// برش و چسب:
"2026-09-13".split("-");         // ["2026", "09", "13"] — شکستن به آرایه
["a", "b"].join(", ");           // "a, b" — برعکس split
"hello world".slice(0, 5);       // "hello" (برش با ایندکس)
"hello".replace("l", "L");       // "heLlo" — ⚠️ فقط اولین رو عوض می‌کنه!
"hello".replaceAll("l", "L");    // "heLLo" — همه رو عوض می‌کنه

// تبدیل بین متن و عدد:
Number("42");                    // 42
String(42);                      // "42"
parseInt("42px");                // 42 (تا جایی که عدد می‌بینه می‌خونه)
parseFloat("3.14x");             // 3.14
```

---

## ۵.۲ — اعداد و جواهرِ `Intl` برای فارسی ⭐

اول یک تله‌ی معروف از **Floating-Point Precision** (خطای دقت اعشار — چون کامپیوتر اعداد رو با صفر و یک دودویی ذخیره می‌کنه، همون‌طور که ۱/۳ توی ریاضی می‌شه `۰/۳۳۳...` و یه خُرده ته‌ش کم میاد!):

```js
0.1 + 0.2               // 0.30000000000000004  😳 طبیعی‌یه در استاندارد IEEE-754!
+(0.1 + 0.2).toFixed(2) // 0.3   ← برای نمایش؛ برای حساب پول واقعی همیشه ریال/سنت رو عدد صحیح نگه دار!

// بررسی NaN (Not-a-Number):
Number("abc");          // NaN
Number.isNaN(NaN);      // true — فقط با Number.isNaN چک کن (چون NaN === NaN می‌شه false!)
```

و حالا **`Intl` API** (ابزار بومی بین‌المللی‌سازی در JS — بدون نیاز به هیچ پکیج خارجی، تاریخ شمسی و جداکننده هزارگان فارسی می‌سازه!):

```js
const price = 1250000;
new Intl.NumberFormat("fa-IR").format(price);          // "۱٬۲۵۰٬۰۰۰"
new Intl.NumberFormat("fa-IR", {
  style: "currency", currency: "IRR",
}).format(price);                                      // "۱٬۲۵۰٬۰۰۰ ریال"

new Intl.DateTimeFormat("fa-IR").format(new Date());   // "۱۴۰۵/۶/۲۲" (تاریخ شمسی!)
new Intl.ListFormat("fa-IR").format(["علی", "سارا"]);   // "علی و سارا"
```

(همون `price.toLocaleString("fa-IR")` که توی پروژه‌های React می‌بینی، زیر پوستش دقیقاً از همین `Intl` قدرت می‌گیره!)

---

## ۵.۳ — Date: کار با زمان

```js
const now = new Date();               // لحظه الان
const bd = new Date("1995-06-15");    // از رشته استاندارد ISO

now.getFullYear();
now.getMonth();                       // ⚠️ تله قدیمی! از ۰ تا ۱۱ می‌شماره (ژانویه = 0)
now.getDate();                        // روز ماه
now.getDay();                         // روز هفته (۰ = یکشنبه)

// محاسبه فاصله زمانی (بر حسب میلی‌ثانیه):
const diffMs = now - bd;
const diffDays = Math.floor(diffMs / 86400000);

// فرمت کامل فارسی:
new Intl.DateTimeFormat("fa-IR", {
  dateStyle: "full",
  timeStyle: "short",
}).format(now);

// اندازه‌گیری سرعت اجرا:
const start = Date.now();
// ... عملیات ...
Date.now() - start;   // چند میلی‌ثانیه طول کشید
```

> ⚠️ توی پروژه‌های واقعی با منطقه‌زمانی‌های مختلف و تقویم شمسی پیشرفته، معمولاً از کتابخونه‌هایی مثل `date-fns` یا `dayjs` (با پلاگین جلالی) کمک می‌گیرن چون کار با تاریخ در **Production** (محیط واقعی) کلی جزئیات ظریف داره.

---

## ۵.۴ — JSON: زبان مشترک پستچی‌های اینترنت ✉️

وقتی بک‌اند و فرانت‌اند می‌خوان با هم حرف بزنن، نمی‌تونن آبجکت زنده توی رم رو پرت کنن تو سیم اینترنت! باید تبدیلش کنن به متن استاندارد؛ به این متن می‌گن **JSON** (**JavaScript Object Notation** — زبان مشترک همه APIها):

```mermaid
flowchart LR
    Obj1["آبجکت زنده JS<br/>{ name: 'علی', age: 25 }"] -->|"JSON.stringify()<br/>(Serialization / بسته‌بندی متنی)"| Str["رشته متنی JSON<br/>'{\"name\":\"علی\",\"age\":25}'"]
    Str -->|"عبور از شبکه / ذخیره در حافظه"| Str2["رشته دریافتی از API"]
    Str2 -->|"JSON.parse()<br/>(Parsing / باز کردن بسته)"| Obj2["آبجکت زنده جدید JS"]
    style Str fill:#f59e0b,color:#fff
    style Obj2 fill:#22c55e,color:#fff
```

```js
const user = { name: "علی", age: 25, skills: ["JS", "TS"] };

// ۱) Serialization (متنی‌کردن بسته برای ارسال یا ذخیره در localStorage):
const json = JSON.stringify(user);
// '{"name":"علی","age":25,"skills":["JS","TS"]}'

// با فاصله و تورفتگی خوانا برای دیباگ:
JSON.stringify(user, null, 2);

// ۲) Parsing (باز کردن بسته متنی رسیده از API):
const parsed = JSON.parse(json);
parsed.name;    // "علی"

// ⚠️ اگه رشته JSON خراب باشه، JSON.parse برنامه رو می‌ترکونه — همیشه بذار تو try/catch:
try {
  const data = JSON.parse(rawString);
} catch {
  console.error("JSON خراب یا ناقص است!");
}
```

قوانین سفت‌وسخت JSON: کلیدها حتماً باید با دبل‌کوتیشن `"..."` باشند؛ کامنت قبول نمی‌کند؛ و تابع یا `undefined` توی JSON جا نمی‌شوند (حذف می‌شوند).

---

## ✅ جمع‌بندی فصل

- **رشته‌ها** تغییرناپذیر (**Immutable**) هستند؛ `trim`، `split`، `join`، `replaceAll`، `includes` پرکاربردترین‌هایند.
- **اعشار** خطای `0.1 + 0.2` دارد؛ برای نمایش فارسی قیمت و تاریخ شمسی از جواهر بومی **`Intl`** استفاده کن.
- **Date**: حواست به `getMonth()` از صفر شروع می‌شه باشه!
- **JSON**: با `JSON.stringify` بسته‌بندی و ارسال کن، با `JSON.parse` توی `try/catch` بازش کن.

## 📝 تمرین فصل ۵

1. `slugify(title)`: رشته‌ای مثل `"  Hello JS World  "` را تمیز کند و تبدیل به `"hello-js-world"` کند (با `trim`، `toLowerCase` و `replaceAll`).
2. قیمت `1234567` را با ۳ فرمت چاپ کن: جداکننده فارسی، به‌همراه کلمه «تومان»، و `toFixed(2)`.
3. تابع `getAge("1995-06-15")` را بنویس که سن دقیق (با چک کردن اینکه امسال تولدش گذشته یا نه!) را برگرداند.
4. یک آبجکت بساز، `stringify` کن، دوباره `parse` کن و ببین چرا مقایسه عمیق دو آبجکت با `JSON.stringify(a) === JSON.stringify(b)` شکننده است (راهنما: ترتیب کلیدها!).
5. چالش: تابع `formatRelative(days)` بنویس که خروجی‌هایی مثل «امروز»، «دیروز»، «فردا»، «۳ روز پیش» بدهد.

<details><summary>جواب‌ها</summary>

```js
// ۱
function slugify(title) {
  return title.trim().toLowerCase().replaceAll(/\s+/g, "-");
}

// ۲
new Intl.NumberFormat("fa-IR").format(1234567);             // ۱٬۲۳۴٬۵۶۷
new Intl.NumberFormat("fa-IR").format(1234567) + " تومان";
Number(1234567).toFixed(2);                                // "1234567.00"

// ۳
function getAge(birthDateString) {
  const birth = new Date(birthDateString);
  const today = new Date();
  let age = today.getFullYear() - birth.getFullYear();
  const beforeBirthday =
    today.getMonth() < birth.getMonth() ||
    (today.getMonth() === birth.getMonth() && today.getDate() < birth.getDate());
  if (beforeBirthday) age--;
  return age;
}

// ۴: اگه ترتیب کلیدها فرق کنه ({a:1, b:2} vs {b:2, a:1})، رشته JSON متفاوت می‌شه!

// ۵
function formatRelative(days) {
  if (days === 0) return "امروز";
  if (days === 1) return "دیروز";
  if (days === -1) return "فردا";
  return days > 0 ? `${days} روز پیش` : `${-days} روز بعد`;
}
```
</details>

➡️ **فصل بعد:** صفحه‌های وب رو زنده می‌کنیم — **DOM**، ساخت و حذف تگ‌ها، امنیت در برابر **XSS** و مدیریت کلیک و فرم!
