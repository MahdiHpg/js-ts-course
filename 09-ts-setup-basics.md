# فصل ۹ — TypeScript از صفر: نصب، کامپایل و تایپ‌های پایه

> 🎯 **هدف بخش دوم:** توی فصل‌های ۱ تا ۸ کل JavaScript رو یاد گرفتی؛ حالا وقتشه سپر ضدباگ بپوشی! **TypeScript** همون JavaScript است به‌علاوه چک کردن تایپ‌ها **قبل از اینکه حتی یک خط کد اجرا بشه**. امروز نصبش رو یاد می‌گیری، فرق کامپایل سنتی با اجرای مستقیم توی Node 24 رو می‌بینی، و راز بزرگ `any` در برابر `unknown` رو کشف می‌کنی.

---

## ۹.۱ — چرا TypeScript؟ (با یک زخم واقعی در محیط کار)

تصور کن یک مسابقه رانندگی داریم: JavaScript مثل اینه که با ماشین بری توی پیست، و وسط سرعت ۲۰۰ کیلومتر تازه بفهمی یکی از چرخ‌ها پیچ نداشته (**Runtime Error** — خطا توی مرورگر کاربر!). اما **TypeScript** مربی و بازرسیه که هنوز توی گاراژی (داخل VS Code)، دست می‌ذاره روی چرخ و می‌گه: «داداش پیچ این شُله، اصلاً اجازه استارت نمی‌دم!» (**Compile-time Error**).

```js
// ── JavaScript: ساکتِ خطرناک ──
function getTotal(items) {
  return items.reduce((sum, i) => sum + i.price, 0);
}
getTotal("سلام");              // 💥 ترکید وسط صفحه کاربر! (Runtime Error)
getTotal([{ price: "ده" }]);   // "0ده" — حتی ارور هم نمی‌ده، فاکتور مشتری رو خراب می‌کنه!
```

حالا همون کد با **TypeScript**:

```ts
// ── TypeScript: خطا همون ثانیه اول توی ادیتور ──
type Item = { price: number };

function getTotal(items: Item[]): number {
  return items.reduce((sum, i) => sum + i.price, 0);
}

getTotal("سلام");              // ❌ خط قرمز همون لحظه توی VS Code!
getTotal([{ price: "ده" }]);   // ❌ string به جای number قبول نیست
getTotal([{ price: 50 }]);     // ✅ امن و تمیز
```

> 🔑 **جمله طلایی:** «تایپ‌های TS فقط موقع برنامه‌نویسی و چک کردن وجود دارند؛ وقتی کد آماده اجرا می‌شه، تمام برچسب‌های تایپ پاک می‌شن و خروجی نهایی همون JavaScript خالص است!»

---

## ۹.۲ — نصب و دو مسیر اجرا (کامپایل سنتی در برابر Node 24!)

```mermaid
flowchart TD
    TS["فایل کد تو: app.ts"] --> PathA["مسیر ۱: کامپایل با tsc<br/>npx tsc app.ts"]
    TS --> PathB["مسیر ۲: اجرای بومی Node 22.18+ / Node 24<br/>node app.ts ⚡"]
    PathA --> JS["تولید فایل app.js (تایپ‌ها پاک شدن)"]
    JS --> RunA["node app.js"]
    PathB --> Strip["Type-Stripping در حافظه!<br/>(نیاز به erasableSyntaxOnly: true)"]
    Strip --> RunB["اجرای فوری بدون ساخت فایل اضافه ✅"]
    style PathB fill:#22c55e,color:#fff
    style PathA fill:#3b82f6,color:#fff
```

بیا زمین تمرین TypeScript رو راه بندازیم:

```bash
mkdir ts-playground && cd ts-playground
npm init -y
npm install -D typescript      # نصب محلی کامپایلر TS
npx tsc --init                 # ساخت فایل تنظیمات tsconfig.json

npx tsc app.ts                 # کامپایل دستی: فایل app.js می‌سازه
npx tsc --watch                # حالت مراقب: هر چی ذخیره کنی خودکار کامپایل می‌کنه
npx tsx app.ts                 # اجرای فوری TS توی نسخه‌های قدیمی‌تر Node
node app.ts                    # ⭐ جدید در Node 22.18+ / Node 24: اجرای مستقیم فایل .ts!
```

> 💡 **اجرای مستقیم در Node 22.18+/24 و TS 5.8 `erasableSyntaxOnly`:** نسخه‌های جدید Node.js تایپ‌های TS را خودکار در لحظه حذف (**Type-stripping** — کندنِ برچسب‌های تایپ بدون تغییر دادن خود کد!) می‌کنند و فایل `.ts` را مستقیم اجرا می‌کنند؛ به شرط آنکه از سینتکس‌های زمان‌اجرا مثل `enum` یا `namespace` استفاده نکنی — در **TS 5.8+** با فعال کردن `"erasableSyntaxOnly": true` در `tsconfig.json`، کامپایلر دقیقاً همین ساختارهای غیرقابل حذف را برایت خطا می‌گیرد تا کدت همیشه ۱۰۰٪ سازگار با اجرای بومی Node بماند.

---

## ۹.۳ — Type Annotation و حدس هوشمند (Inference)

**Type Annotation** (حاشیه‌نویسی تایپ — چسباندن برچسبِ جنس روی جعبه متغیر) و **Type Inference** (استنتاج تایپ — وقتی TS انقدر باهوشه که خودش از روی مقدار حدس می‌زنه جنسش چیه!):

```ts
// با برچسب صریح:
let name: string = "علی";
let age: number = 25;
let isAdmin: boolean = false;
let ids: number[] = [1, 2, 3];
let pair: [string, number] = ["علی", 25];   // Tuple (تاپل — آرایه با طول و جایگاه ثابت!)

// 💡 جادوی Type Inference — اغلب لازم نیست خودت تایپ بنویسی:
let city = "تهران";        // TS خودش فهمید string است!
// city = 5;               // ❌ خطا! چون از اول string حدس زده
// قاعده راحت: متغیرها رو بذار خودش حدس بزنه؛ پارامتر توابع رو حتماً خودت بنویس!
```

### نوع‌های ویژه: `union`، `literal`، `any` vs `unknown`، `void` vs `never`

```ts
let nothing: undefined = undefined;
let missing: null = null;

// Union (اجتماع نوع — «یا این، یا اون»):
let id: string | number;
id = "abc"; id = 42;       // ✅ هر دو مجاز

// Literal Type (مقدار ثابت — فقط همین کلمات دقیق!):
let direction: "up" | "down" | "left" | "right";
direction = "up";          // ✅
// direction = "diagonal"; // ❌

// ── any: چشم‌بند بستن! (دشمن پروژه) ──
let loose: any = "هرچی";
loose.doAnything();        // TS سکوت می‌کنه، ولی توی مرورگر می‌ترکه!

// ── unknown: جعبه دربسته و امن! ──
let safe: unknown = getData();
// safe.toUpperCase();     // ❌ اجازه نمی‌ده تا بازش نکردی و چک نکردی!
if (typeof safe === "string") safe.toUpperCase();  // ✅ الان مطمئن شدیم رشته‌ست!

// ── void و never ──
function log(msg: string): void { console.log(msg); }   // برمی‌گرده ولی چیزی پس نمی‌ده
function fail(): never { throw new Error(); }            // اصلاً هیچ‌وقت به انتهای تابع نمی‌رسه!
```

> 🔑 **جمله مصاحبه‌ای:** «`any` بازرسِ TS رو اخراج می‌کنه؛ `unknown` می‌گه بسته اومده ولی تا بازش نکنی و جنسشو چک نکنی (**Type Narrowing**) اجازه دست زدن بهش نداری!»

---

## ۹.۴ — تایپ توابع و آبجکت‌ها

```ts
// توابع — پارامترها رو حتماً تایپ کن، خروجی معمولاً خودش حدس زده می‌شه:
function greet(name: string, excited: boolean = false): string {
  return excited ? `سلام ${name}!` : `سلام ${name}`;
}

// تعریف شکل یک تابع (عالی برای Callback ها):
type Mapper = (n: number) => string;
const mapNum: Mapper = (n) => String(n);   // n خودش خودکار number حساب می‌شه!

// آبجکت با فیلد اختیاری (?) و فقط‌خواندنی (readonly):
const user: { name: string; age: number; city?: string } = {
  name: "علی",
  age: 25,            // city؟ نداریم و مشکلی هم نیست چون ? داره
};

const config: { readonly port: number } = { port: 3000 };
// config.port = 4000;   // ❌ قفل شده! تغییر ممنوع
```

---

## ۹.۵ — `tsconfig.json`: قوانین زمین بازی

```jsonc
// حداقل تنظیمات حرفه‌ای یک پروژه مدرن:
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,                    // ⭐⭐ حالت سخت‌گیر — همیشه روشن!
    "noUncheckedIndexedAccess": true,  // یادت میندازه خونه آرایه ممکنه undefined باشه
    "erasableSyntaxOnly": true,        // ⭐ TS 5.8+: سازگاری کامل با node app.ts
    "skipLibCheck": true
  }
}
```

> 💡 همیشه **`"strict": true`** را روشن بذار — خاموش کردن `strict` یعنی زره پوشیده باشی ولی سپرت رو بذاری خونه!

---

## ✅ جمع‌بندی فصل

- **TypeScript** فقط در زمان توسعه وجود دارد و خطاها را قبل از اجرا می‌گیرد؛ خروجی نهایی همان JS خالص است.
- اجرا: با `npx tsc` (تولید `.js`) یا مستقیم با **`node app.ts`** در Node 22.18+/24 (به‌همراه `erasableSyntaxOnly`).
- **Type Inference**: لازم نیست همه‌جا تایپ بنویسی؛ متغیرها رو حدس می‌زند، پارامتر توابع رو تو بگو.
- **`any` ممنوع** — همیشه از **`unknown`** + چک کردن نوع استفاده کن.
- **`strict: true`** همیشه روشن.

## 📝 تمرین فصل ۹

1. یک پروژه تمرینی بساز و تابع باگ‌دار `getTotal` را یک‌بار در JS و یک‌بار در TS بنویس تا خطای قرمز فوری ادیتور را با چشم خودت ببینی.
2. به این تابع تایپ کامل بده (با مقدار پیش‌فرض برای `times`): `function repeat(text, times)`.
3. یک متغیر `status: "idle" | "loading" | "success" | "error"` بساز و امتحان کن یک مقدار غلط (مثل `"pending"`) داخلش بریزی — پیام خطای TS را بخوان.
4. فرق `any` و `unknown` را عملاً تست کن: روی هر دو `.toUpperCase()` صدا بزن و ببین چطور `unknown` جلوی باگ را می‌گیرد.
5. تایپ دقیق این آبجکت را بنویس (`city` اختیاری، `tags` آرایه رشته): `const user = { name: "علی", age: 25, city: "تهران", tags: ["js"] }`.

<details><summary>جواب‌ها</summary>

```ts
// ۲
function repeat(text: string, times: number = 1): string {
  return text.repeat(times);
}

// ۴: روی any خطایی نمی‌ده و اگه داده عدد باشه توی مرورگر می‌ترکه؛
// روی unknown همون‌جا ارور می‌ده: 'x' is of type 'unknown' — مجبورت می‌کنه اول typeof چک کنی.

// ۵
const user: {
  name: string;
  age: number;
  city?: string;
  tags: string[];
} = { name: "علی", age: 25, city: "تهران", tags: ["js"] };
```
</details>

➡️ **فصل بعد:** قلب مدل‌سازی در TypeScript — `interface` در برابر `type`، **Type Narrowing** (باریک کردن تایپ)، الگوی طلایی **Discriminated Union** و جادوی **Generics `<T>`**!
