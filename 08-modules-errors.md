# فصل ۸ — ماژول‌ها، مدیریت خطا و دیباگ (پایان بخش JS)

> 🎯 **هدف این فصل:** دیگه قرار نیست کل پروژه توی یک فایل غول‌پیکر و شلوغ باشه! کد رو می‌شکنیم به فایل‌های منظم (**ESM**)، دور بخش‌های حساس تور ایمنی (`try/catch`) می‌کشیم، و مثل یک کارآگاه واقعی با **Debugger** و **Stack Trace** باگ‌ها را شکار می‌کنیم.

---

## ۸.۱ — ماژول‌ها (ESM): کتابخونه‌ی منظم فایل‌ها

**ESM** (**ECMAScript Modules** — سیستم استاندارد ماژول‌بندی در JS مدرن!) یعنی هر فایل فقط مسئول کار خودش است و هر چی بخواهد به بقیه بدهد را **`export`** (صادر) می‌کند و هر چی از بقیه بخواهد را **`import`** (وارد) می‌کند:

```mermaid
flowchart LR
    M1["math.js<br/>export add, PI<br/>export default calculate"] -->|"import"| App["app.js<br/>فایل اصلی اجرا"]
    M2["format.js<br/>export formatPrice"] -->|"import"| App
    style App fill:#22c55e,color:#fff
```

```js
// ── math.js ──
export function add(a, b) { return a + b; }        // Named Export (صادرات نام‌دار — هر چند تا بخوای)
export const PI = 3.14159;

export default function calculate(x, y) {          // Default Export — فقط یکی توی هر فایل!
  return { sum: add(x, y), area: PI * x * y };
}

// ── app.js ──
import calculate, { add, PI } from "./math.js";    // default بدون {}، نام‌دار توی {}
import { add as sumFn } from "./math.js";          // تغییر نام برای جلوگیری از تداخل
import * as math from "./math.js";                 // جمع کردن کل فایل توی یک Namespace

add(2, 3);
math.PI;
```

- مسیر نسبی: `./` یعنی هم‌اتاق (همون پوشه)، `../` یعنی یک طبقه بالاتر؛ و توی Node.js با ESM حتماً پسوند `.js` را بنویس.
- توی HTML: `<script type="module" src="app.js"></script>`.
- توی `package.json` اگر بخوای `import/export` توی Node بدون پسوند `.mjs` کار کند، کافیه `"type": "module"` بذاری.

> 💡 توی **Next.js** هم دقیقاً همین سیستم برقراره — فقط به‌جای `../../../lib/auth` با alias مثل `@/lib/auth` مسیرها رو کوتاه و شیک می‌نویسی!

---

## ۸.۲ — مدیریت خطا: تورِ ایمنی زیر بندباز 🎪

تصور کن یک بندباز روی طناب راه می‌ره: اگر پاش لیز بخوره (**`throw`**)، باید زیرش یک تور ایمنی (**`try / catch`**) باشه تا به جای سقوط کل برنامه، سالم بگیریش و به کاربر پیام محترمانه نشون بدی!

```js
// throw — پرتاب خطا وقتی قانون شکسته می‌شه:
function divide(a, b) {
  if (b === 0) throw new Error("تقسیم بر صفر ممنوعه!");
  return a / b;
}

// try / catch / finally:
try {
  const r = divide(10, 0);
} catch (err) {
  console.error("خطا:", err.message);
} finally {
  console.log("همیشه اجرا می‌شه");   // برای پاکسازی (مثلاً بستن لودینگ)
}

// کلاس خطای سفارشی برای تفکیک دقیق نوع خطاها:
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
  }
}
```

**استراتژی سه‌لایه‌ی شرکت‌ها:**

| لایه | کارش چیه؟ |
|---|---|
| **۱) جلوگیری در ورودی** | اعتبارسنجی داده قبل از مصرف (توی فصل ۱۲ با **Zod** انجامش می‌دی!) |
| **۲) گرفتن توی مرزها** | `try/catch` دقیق روی `fetch`، خواندن فایل و `JSON.parse` |
| **۳) گزارش شفاف** | پیام مهربان و قابل فهم به کاربر + ثبت لاگ دقیق برای خودت |

> ⚠️ **گناه بزرگ برنامه‌نویسی:** هیچ‌وقت `catch (e) {}` را خالی نگذار! این کار مثل اینه که چراغ چک موتور ماشینت روشن شه و تو روش چسب سیاه بزنی تا نبینیش — باگ خفه می‌شه ولی توی تاریکی خرابکاری می‌کنه!

---

## ۸.۳ — دیباگ حرفه‌ای: خداحافظ `console.log("here 1")`!

```js
// خانواده کامل console:
console.log("پیام عادی");
console.warn("هشدار زرد");
console.error("خطای قرمز");
console.table(users);            // ⭐ آرایه آبجکت‌ها رو عین جدول Excel چاپ می‌کنه!
console.group("جزئیات سفارش");
console.log("آیتم ۱");
console.groupEnd();
console.time("حلقه"); /* کد */ console.timeEnd("حلقه");   // اندازه‌گیری دقیق زمان اجرا

// debugger — دکمه Pause زمان!
function tricky(data) {
  debugger;         // اگه DevTools باز باشه، اجرا دقیقاً همین‌جا فریز می‌شه تا متغیرها رو ببینی
  return data.map(process);
}
```

- **Stack Trace** (ردپای پله‌ای خطا — نقشه کارآگاه که از بالا به پایین می‌گه خطا از کدوم تابع به کدوم تابع رسیده): همیشه از بالا بگرد دنبال **اولین فایلی که خودت نوشتی** — ۹۹٪ سرنخ همون‌جاست!
- در **DevTools (`F12`) → تب Sources**: روی شماره خط کلیک کن تا **Breakpoint** (نقطه توقف) بذاری و خط‌به‌خط با `F10` / `F11` حرکت کنی. توی Node هم با `node --inspect app.js` همین کار رو مستقیم توی VS Code انجام می‌دی.

---

## ✅ جمع‌بندی فصل — پایان بخش JavaScript!

- **ESM**: هر فایل یک ماژول ایزوله‌ست؛ با `export` و `export default` عرضه و با `import` مصرف می‌شه.
- **Error Handling**: `throw` سفارشی + `try/catch/finally` + کلاس خطا؛ و هیچ‌وقت `catch` خالی نذار!
- **دیباگ**: `console.table`، `console.time`، **Breakpoint** و خوندن **Stack Trace**.
- تبریک! تو الان **کل ستون فقرات JavaScript** رو از متغیر تا Async و ماژول بلدی — آماده‌ای سپر جادویی **TypeScript** رو برداری!

## 📝 تمرین فصل ۸

1. پروژه‌ات را به ۳ فایل بشکن: `math.js` (توابع ریاضی)، `format.js` (توابع فرمت فصل ۵) و `app.js` که هر دو را `import` کند و خروجی بگیرد (یادت باشد توی `package.json` بذاری `"type": "module"`).
2. کلاس `HttpError extends Error` با فیلد `status` بنویس؛ تابعی بنویس که روی پاسخ غیرموفق (`!res.ok`) آن را `throw` کند و مصرف‌کننده با `err instanceof HttpError` وضعیت دقیق را چاپ کند.
3. در DevTools مرورگر (`F12`) دستور `console.table` را روی آرایه‌ای از ۳ آبجکت تست کن و یک Breakpoint واقعی روی یک تابع بذار.
4. باگ‌یابی: این کد چرا اصلاً به `catch` نمی‌رسه و همون اول منفجر می‌شه؟
```js
try {
  const data = await fetch(url).then(r => r.json());
  console.log(data);
} catch { console.log("خطا"); }
```

<details><summary>جواب تمرین ۴</summary>

اگر فایل ماژول نباشد یا داخل یک تابع عادی (غیر `async`) باشد، `await` بدون `async` همون لحظه‌ی خواندن کد **SyntaxError** می‌دهد و اصلاً وارد بلوک `try` نمی‌شود! راه‌حل: کد را داخل یک تابع `async` قرار بده:

```js
async function load(url) {
  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    console.log(data);
  } catch (err) {
    console.log("خطا:", err.message);
  }
}
```
</details>

➡️ **فصل بعد:** ورود به بخش دوم دوره — **TypeScript از صفر**! چطور باگ‌ها رو قبل از اجرای کد توی ادیتور شکار کنی (هم با کامپایلر `tsc`، هم با اجرای مستقیم `node app.ts` در Node 24!).
