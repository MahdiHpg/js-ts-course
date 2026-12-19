# فصل ۱۰ — مدل‌سازی داده: `interface`/`type`، Narrowing و Generics

> 🎯 **هدف این فصل:** دیگه از برچسب‌های ساده می‌ریم سراغ معماری واقعی داده! یاد می‌گیری چطور فرم مشخصات بسازی (`interface`/`type`)، با **Type Narrowing** به TS ثابت کنی توی جعبه دقیقاً چیه، و با **Generics `<T>`** کدهایی بنویسی که هم همه‌کاره باشن، هم صددرصد تایپ‌سیف!

---

## ۱۰.۱ — `interface` در برابر `type`

```ts
// interface — مثل «فرم استاندارد مشخصات» برای آبجکت‌ها:
interface User {
  id: number;
  name: string;
  email?: string;              // اختیاری
  readonly createdAt: Date;    // قفل‌شده
}

// type — انعطاف کامل (برای Union، مقادیر ثابت، Utility ها و آبجکت):
type ID = string | number;
type Status = "active" | "banned";
type Users = Record<string, User>;

const u: User = { id: 1, name: "علی", createdAt: new Date() };
const uid: ID = 42;
```

| قابلیت | `interface` | `type` |
|---|---|---|
| تعریف آبجکت | ✅ | ✅ |
| Union و Literal (`"a" \| "b"`) | ❌ | ✅ |
| ترکیب (`extends` / `&`) | `extends` | `&` (Intersection) |
| ادغام خودکار اگر دو بار تعریف شه | ✅ (Declaration Merging) | ❌ (ارور تکرار می‌ده) |

> 💡 **قاعده تیمی:** برای شکل آبجکت‌ها و Propsهای React معمولاً `interface` (یا `type` یکدست در کل پروژه)؛ برای Unionها و ترکیب‌های پیچیده حتماً `type`. مهم‌تر از همه، **یکدستی** توی پروژه است!

### ارث‌بری (`extends`) و تقاطع (`&`)

```ts
interface Person { name: string }
interface Employee { salary: number }

interface Staff extends Person, Employee {}          // ارث‌بری interface
type StaffT = Person & Employee;                     // Intersection (هم این، هم اون!)

const s: Staff = { name: "علی", salary: 500 };
```

---

## ۱۰.۲ — Union و Type Narrowing: باریک کردن تایپ ⭐

**Type Narrowing** (باریک‌کردن تایپ — به TS قول می‌دی مطمئن شدی این چیه!). فرض کن یک جعبه جادویی داری که می‌تونه یا یه پاکت پر از داده باشه یا یه نامه خطا (`Result`). تا درش رو باز نکنی و با `if` نگاه نکنی، TS نمی‌ذاره دست بکنی توی پاکت داده!

```mermaid
flowchart TD
    In["state: FetchState<T><br/>(ممکنه یکی از ۴ حالت باشه)"] --> SW{"switch (state.status)<br/>بررسی کارت شناسایی"}
    SW -->|"'idle'"| B1["شاخه idle<br/>فقط status موجوده"]
    SW -->|"'loading'"| B2["شاخه loading<br/>فقط status موجوده"]
    SW -->|"'success'"| B3["شاخه success ✅<br/>TS مطمئنه state.data هست!"]
    SW -->|"'error'"| B4["شاخه error ❌<br/>TS مطمئنه state.message هست!"]
    style B3 fill:#22c55e,color:#fff
    style B4 fill:#ef4444,color:#fff
```

```ts
type Result = { ok: true; data: string[] } | { ok: false; error: string };

function show(res: Result) {
  // res.data ❌ — هنوز نمی‌دانی کدوم یکی‌یه!
  if (res.ok) {
    console.log(res.data);        // ✅ از این خط به بعد تایپ باریک شد به حالت اول!
  } else {
    console.error(res.error);     // ✅ اینجا حتماً حالت دوم است!
  }
}

// راه‌های رایج Narrowing:
function process(input: string | number | null | Date) {
  if (typeof input === "string") return input.toUpperCase();   // typeof
  if (input === null) return "خالی";                           // چک null
  if (input instanceof Date) return input.getTime();           // instanceof
  return input.toFixed(2);                                     // موند فقط number!
}
```

### Discriminated Union — الگوی طلایی State در اپ‌ها ⭐⭐

این الگو رو قاب بگیر بزن بالای میزت: هر حالت یک فیلد مشترک به اسم «کارت شناسایی» (مثل `status`) دارد:

```ts
type FetchState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; message: string };

function render(state: FetchState<string[]>) {
  switch (state.status) {          // چک کردن کارت شناسایی!
    case "idle":    return "شروع نشده";
    case "loading": return "در حال بارگذاری...";
    case "success": return state.data.join("، ");   // ✅ data فقط اینجا وجود داره!
    case "error":   return state.message;           // ✅ message فقط اینجا وجود داره!
  }
}
```

چرا انقدر فوق‌العاده‌ست؟ چون اگه یه حالت پنجم اضافه کنی و یادت بره توی `switch` هندلش کنی، TS فوری یادآوری می‌کنه!

---

## ۱۰.۳ — `enum` در برابر الگوی مدرن `as const`

یادت هست توی فصل ۹ گفتیم Node 24 فایل `.ts` رو مستقیم اجرا می‌کنه اگر سینتکس زمان‌اجرا مثل `enum` نداشته باشی؟ پس آشنا شو با جایگزین سبک‌تر و مدرن‌تر:

```ts
// روش قدیمی‌تر (کد JS اضافی تولید می‌کنه و توی Node type-stripping گیر می‌ده):
enum OrderStatusOld {
  Pending = "PENDING",
  Paid = "PAID",
}

// ⭐ روش مدرن، سبک و سازگار با Node 24 (union + as const):
const ORDER_STATUS = {
  pending: "PENDING",
  paid: "PAID",
} as const;                        // همه مقادیر قفل و فقط‌خواندنی می‌شن!

type OrderStatus = (typeof ORDER_STATUS)[keyof typeof ORDER_STATUS];
// نتیجه دقیقاً: "PENDING" | "PAID"
```

---

## ۱۰.۴ — Generics `<T>`: کوله‌پشتیِ شفافِ تایپ! 🎒⭐

**Generics** (جنریک / قالبِ عمومی تایپ — مثل یک جعبه شیشه‌ایِ بدون برچسب ثابت!). فرض کن برای یک بچه‌ی ۱۰ ساله توضیح می‌دی: اگه یه کوله معمولی بسازی که فقط «سیب» توش جا بشه، برای «کتاب» مجبوری کوله جدید بدوزی؛ اگه بگی «هر آشغالی (`any`) بنداز توش»، دیگه نمی‌دونی چی توشه! اما کوله جنریک `<T>` می‌گه: **«هر چی اول بندازی توش، خودِ کوله همون لحظه می‌فهمه جنسش چیه و دقیقاً همونو برمی‌گردونه!»**

```ts
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

const n = first([1, 2, 3]);        // n: number | undefined — TS خودش جای T گذاشت number!
const s = first(["a", "b"]);       // s: string | undefined — اینجا خودش گذاشت string!
```

این هم چند تا ترکیب حرفه‌ای با Generics (محدود کردن با `extends`):

```ts
// K حتماً باید یکی از کلیدهای واقعی obj باشه (keyof T):
function pick<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: "علی", age: 25 };
pick(user, "name");    // ✅ خروجی دقیقاً string
// pick(user, "email"); // ❌ خطا! "email" توی کلیدهای user نیست

// Generic برای شکل پاسخ API:
interface ApiResponse<T> {
  data: T;
  status: number;
}
// const res: ApiResponse<User> = await fetchUser();
// res.data.name;      // ✅ Autocomplete کامل!
```

> 💡 **Generics رو هر روز توی React و JS می‌بینی:** `Array<T>`، `Promise<T>`، `Map<K, V>`، `useState<User | null>(null)` — همه‌شون دقیقاً همون جعبه شیشه‌ای `<T>` هستن!

---

## ✅ جمع‌بندی فصل

- `interface` برای آبجکت (+ `extends`)، `type` برای Union، Literal و ترکیب (`&`).
- **Type Narrowing**: تنگ کردن دایره شکِ TS با `if`، `typeof`، `instanceof` و الگوی **Discriminated Union + `switch`**.
- به جای `enum`، الگوی مدرن **`as const`** سبک‌تر و سازگار با اجرای بومی Node 24 است.
- **Generics `<T>`**: تابع و تایپ عمومی که نوع واقعی ورودی را حفظ می‌کند (`first<T>`، `ApiResponse<T>`، `K extends keyof T`).

## 📝 تمرین فصل ۱۰

1. یک `interface Product` بساز با فیلدهای `id`، `title`، `price`، `category` — یک محصول بساز و عمداً اسم یک فیلد را غلط بنویس تا خطای دقیق ادیتور را بخوانی.
2. یک **Discriminated Union** برای وضعیت پرداخت (`PaymentState`) بنویس: حالت‌های `idle`، `loading`، `success` (با `txId: string`) و `error` (با `message: string`) — و تابع `renderPay` را با `switch` پیاده کن.
3. تابع جنریک `wrapInArray<T>(value: T): T[]` بنویس و با سه نوع داده مختلف تست کن.
4. جنریک محدودشده: `function pluck<T, K extends keyof T>(items: T[], key: K): T[K][]` را بنویس و ببین چطور برای کلید غلط خطای کامپایل می‌دهد.
5. `interface User` را با `extends` به `AdminUser` (دارای `permissions: string[]`) گسترش بده.

<details><summary>جواب‌ها</summary>

```ts
// ۱
interface Product {
  id: number;
  title: string;
  price: number;
  category: string;
}
// const p: Product = { id: 1, title: "گوشی", price: 50, cat: "mobile" };
// ❌ Object literal may only specify known properties, and 'cat' does not exist in type 'Product'.

// ۲
type PaymentState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; txId: string }
  | { status: "error"; message: string };

function renderPay(state: PaymentState): string {
  switch (state.status) {
    case "idle":    return "آماده پرداخت";
    case "loading": return "در حال پردازش...";
    case "success": return `تراکنش ${state.txId} موفق ✅`;
    case "error":   return `خطا: ${state.message}`;
  }
}

// ۳
function wrapInArray<T>(value: T): T[] {
  return [value];
}
wrapInArray(5); wrapInArray("a"); wrapInArray({ x: 1 });

// ۴
function pluck<T, K extends keyof T>(items: T[], key: K): T[K][] {
  return items.map((item) => item[key]);
}

// ۵
interface AdminUser extends User {
  permissions: string[];
}
```
</details>

➡️ **فصل بعد:** ابزارهای حرفه‌ای‌های TS — **Utility Types**، **Type Guard** سفارشی با `is`، کلمه‌کلیدی مدرن **`satisfies`** و خواندنِ حرفه‌ای ارورهای `strict`!
