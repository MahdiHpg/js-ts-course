# فصل ۲ — کنترل جریان: شرط‌ها، حلقه‌ها و توابع پایه

> 🎯 **هدف این فصل:** تا اینجا فقط خط‌به‌خط از بالا به پایین می‌آمدیم؛ الان به برنامه‌ت مغز می‌دیم! یاد می‌گیری چطور شرط بذاری (**Control Flow**)، کارهای تکراری را بسپاری به حلقه، و منطق‌ها را توی بسته‌های تمیز به اسم تابع بسته‌بندی کنی.

---

## ۲.۱ — `if / else if / else`: پلیس راهنمایی کد

**Control Flow** (جریان کنترل — یعنی مسیر حرکت کد؛ کدوم دوراهی رو بپیچه؟) با `if` و `else` ساخته می‌شود:

```mermaid
flowchart TD
    S["نمره = score"] --> C1{"آیا score >= 90؟"}
    C1 -->|"بله ✅"| R1["عالی 🏆"]
    C1 -->|"نه"| C2{"آیا score >= 70؟"}
    C2 -->|"بله 👍"| R2["خوب"]
    C2 -->|"نه"| C3{"آیا score >= 50؟"}
    C3 -->|"بله"| R3["قبول"]
    C3 -->|"نه ❌"| R4["مردود"]
    style R1 fill:#22c55e,color:#fff
    style R4 fill:#ef4444,color:#fff
```

```js
const score = 78;

if (score >= 90) {
  console.log("عالی 🏆");
} else if (score >= 70) {
  console.log("خوب 👍");
} else if (score >= 50) {
  console.log("قبول");
} else {
  console.log("مردود");
}
```

### تله‌ی Truthy و Falsy (خیلی مهم!)

شرطِ داخل `if (...)` همیشه تبدیل می‌شود به `true` یا `false`. **Truthy / Falsy** (ذاتاً درست/غلط — چیزهایی که تو `if` مثل `true` یا `false` رفتار می‌کنن!) یکی از اولین سوالات مصاحبه است:

توی کل JavaScript فقط **۶ تا مقدار Falsy** (بی‌جان و غلط) وجود دارد — بقیه همه‌چیز، حتی چیزهای عجیب، **Truthy** حساب می‌شوند!

```js
// ۶ مقدار Falsy (حفظش کن، فقط ۶ تاست!):
// false, 0, "", null, undefined, NaN   (به همراه 0n و -0)

// بقیه همه‌چیز Truthy است — حتی این دوتا!
if ("")  console.log("اجرا نمی‌شه");     // رشته خالی = Falsy
if ("0") console.log("اجرا می‌شه! ⚠️");  // رشته پر (حتی اگه توش صفر باشه!) = Truthy
if ([])  console.log("اجرا می‌شه! ⚠️");  // آرایه خالی = Truthy!
if ({})  console.log("اجرا می‌شه! ⚠️");  // آبجکت خالی = Truthy!
```

> ⚠️ **تله کلاسیک روزمره:** وقتی می‌خوای چک کنی «کاربر عددی وارد کرده یا نه؟» و می‌نویسی `if (price)`، اگر قیمت کالا **۰ تومان (رایگان)** باشد، `0` چون Falsy است رد می‌شود و کد فک می‌کند قیمت وارد نشده! برای چک کردن خالی نبودن واقعی از `if (price != null)` یا `if (price !== undefined)` استفاده کن.

---

## ۲.۲ — Ternary و `switch`: شرط‌های خوش‌تیپ

**Ternary Operator** (عملگر سه‌تایی — همون `if/else` ولی جمع‌وجور توی یک خط!) و **`switch`** برای حالت‌های متعدد:

```js
// ternary:  شرط ? اگه_درست_بود : اگه_غلط_بود
const status = score >= 50 ? "قبول" : "مردود";
const label = score >= 90 ? "عالی" : score >= 70 ? "خوب" : "معمولی";

// switch — وقتی یک مقدار رو با چند گزینه ثابت مقایسه می‌کنی:
const day = "sat";
switch (day) {
  case "sat":
  case "sun":
    console.log("آغاز هفته");
    break;                       // ⚠️ اگه break نذاری، مثل دومینو می‌ریزه تو case بعدی (Fall-through)!
  case "fri":
    console.log("تعطیل 🎉");
    break;
  default:
    console.log("روز عادی");
}
```

- **Fall-through** (ریزش به کیس بعدی — وقتی `break` یادت می‌ره و همه‌ی گزینه‌های پایینی هم الکی اجرا می‌شن!). همیشه حواست به `break` (یا `return` توی تابع) باشد.
- قاعده انتخاب: ۲ تا ۳ حالت → `if` یا `ternary`؛ ۴ حالت ثابت و بیشتر → `switch` (یا دیکشنری آبجکتی توی فصل ۴!).

---

## ۲.۳ — حلقه‌ها: بسپار به کارگرِ خستگی‌ناپذیر

به‌جای اینکه ۱۰ بار `console.log` کپی کنی، یک **Loop** (حلقه — تکرار خودکار تا وقتی شرط برقراره!) می‌ذاری:

```js
// ۱) for کلاسیک — وقتی شمارنده دقیق می‌خوای
for (let i = 1; i <= 5; i++) {
  console.log(`ردیف ${i}`);
}

// ۲) while — وقتی نمی‌دونی دقیقاً چند دور طول می‌کشه
let attempts = 0;
while (attempts < 3) {
  console.log(`تلاش ${attempts + 1}`);
  attempts++;              // ⚠️ یادت بره؟ Infinite Loop (حلقه بی‌نهایت — چرخ همستر!)؛ خروج با Ctrl+C
}

// ۳) for...of — پیمایش تمیز روی آرایه (مدرن و خوانا ⭐)
const skills = ["JS", "TS", "React"];
for (const skill of skills) {
  console.log(`در حال یادگیری ${skill}`);
}

// ۴) break و continue — ترمز و پرش
for (const n of [1, 2, 3, 4, 5]) {
  if (n === 3) continue;   // این یه دور رو بپر برو بعدی
  if (n === 5) break;      // کلاً از حلقه بپر بیرون!
  console.log(n);          // 1  2  4
}
```

> 💡 توی پروژه‌های واقعی، برای آرایه‌ها معمولاً از `for...of` یا متدهای `map`/`filter` (فصل ۴) استفاده می‌کنیم؛ `for` کلاسیک بیشتر وقتی به کار میاد که شماره دور (`i`) رو بخوای.

---

## ۲.۴ — توابع: کارخانه کوچکِ کد

**Function** (تابع — مثل یه دستگاه آبمیوه‌گیری! میوه می‌ندازی توش = **Parameter**، دکمه رو می‌زنی و آبمیوه تحویل می‌گیری = `return`!):

```js
// Function Declaration — تعریف تابع با اسم
function greet(name) {
  return `سلام ${name}!`;
}

const msg = greet("علی");     // "سلام علی!"
```

- `return` خروجی تابع را برمی‌گرداند و **همون‌جا** اجرای تابع تمام می‌شود (خط‌های بعدش اجرا نمی‌شوند).
- اگر تابعی `return` نداشته باشد، خروجی‌اش خودکار `undefined` می‌شود.
- **Default Parameter** (پارامتر پیش‌فرض — اگه کاربر چیزی نفرستاد چی بذاریم؟):

```js
function greet(name = "مهمان") {
  return `سلام ${name}!`;
}
greet();           // "سلام مهمان!"
```

- **First-class Citizen** (شهروند درجه‌یک — توی JS تابع عین عدد و رشته یه مقدار واقعیه؛ می‌تونی بذاریش تو متغیر یا بفرستیش داخل یه تابع دیگه!):

```js
const double = function (n) { return n * 2; };    // Function Expression
const triple = (n) => n * 3;                      // ⭐ Arrow Function — فصل ۳ کامل بازش می‌کنیم

function applyTwice(fn, value) {
  return fn(fn(value));        // تابع fn رو به عنوان ورودی گرفتیم!
}
applyTwice(double, 5);         // 20  (اول ۵ می‌شه ۱۰، بعد ۱۰ می‌شه ۲۰)
```

---

## ۲.۵ — برنامه واقعی: بازی حدس عدد

ترکیب شرط + حلقه + تابع توی یک مینی‌گیم:

```js
// guess.js — چرخه کامل منطق
function checkGuess(guess, secret) {
  if (guess === secret) return "درست بود! 🎉";
  if (guess < secret) return "بزرگ‌تر بگو ⬆️";
  return "کوچک‌تر بگو ⬇️";
}

const secret = Math.floor(Math.random() * 100) + 1;   // عدد تصادفی ۱ تا ۱۰۰
let guess = 50;

for (let i = 1; i <= 5; i++) {
  console.log(`تلاش ${i}: ${guess} ← ${checkGuess(guess, secret)}`);
  if (guess === secret) break;
  guess = guess < secret ? guess + 7 : guess - 3;
}
```

---

## ✅ جمع‌بندی فصل

- **Truthy / Falsy**: فقط ۶ مقدار Falsy داریم (`false, 0, "", null, undefined, NaN`)؛ مراقب `0` توی شرط `if (price)` باش!
- **Ternary** برای شرط یک‌خطی، `switch` برای چند حالت ثابت (با `break` تا **Fall-through** نخوری).
- حلقه‌ها: `for` (شمارنده)، `while` (تا وقتی شرط برقراره — حواست به **Infinite Loop** باشه)، `for...of` (پیمایش تمیز آرایه) + `break` / `continue`.
- **تابع**: دستگاه ورودی/خروجی با `return` و پارامتر پیش‌فرض — و توی JS توابع شهروند درجه‌یک‌اند.

## 📝 تمرین فصل ۲

1. `fizzbuzz(n)`: اعداد ۱ تا `n` را چاپ کن؛ اگر مضرب ۳ بود `"Fizz"`، مضرب ۵ بود `"Buzz"`، مضرب هر دو بود `"FizzBuzz"`، وگرنه خود عدد! (معروف‌ترین سوال گرم‌کردن مصاحبه‌ها!)
2. `max3(a, b, c)`: بزرگ‌ترینِ سه عدد را برگرداند — هم با `if` بنویس، هم با `ternary`.
3. حلقه‌ای بنویس که جدول ضرب ۷ را چاپ کند: `7 × 1 = 7` ... `7 × 10 = 70`.
4. تابع `isEven(n)` بنویس **بدون استفاده از `%`**! (راهنما: عملگر بیتی `& 1` یا چک کردن رقم آخر رشته).
5. چالش: تابع `countVowels(text)` تعداد حروف صدادار انگلیسی (`a, e, i, o, u`) را بشمارد.

<details><summary>جواب‌ها</summary>

```js
// ۱) FizzBuzz
function fizzbuzz(n) {
  for (let i = 1; i <= n; i++) {
    if (i % 15 === 0) console.log("FizzBuzz");
    else if (i % 3 === 0) console.log("Fizz");
    else if (i % 5 === 0) console.log("Buzz");
    else console.log(i);
  }
}
// نکته: اول % 15 (هر دو) رو چک کن — وگرنه فقط Fizz می‌گیره!

// ۲) max3
function max3(a, b, c) {
  if (a >= b && a >= c) return a;
  return b >= c ? b : c;
}
// با Math.max از همه راحت‌تر: Math.max(a, b, c)

// ۳)
for (let i = 1; i <= 10; i++) console.log(`7 × ${i} = ${7 * i}`);

// ۴)
function isEven(n) {
  return (n & 1) === 0;    // بیت آخر عدد زوج همیشه صفره
}

// ۵)
function countVowels(text) {
  let count = 0;
  for (const ch of text.toLowerCase()) {
    if ("aeiou".includes(ch)) count++;
  }
  return count;
}
```
</details>

➡️ **فصل بعد:** مرز جونیور و حرفه‌ای — **Scope**، **Hoisting**، **Closure** (کوله‌پشتی حافظه!)، Arrow Function و Callback!
