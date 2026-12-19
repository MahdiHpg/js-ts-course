# فصل ۱۱ — TS پیشرفته: Utility Types، Type Guards و `satisfies`

> 🎯 **هدف این فصل:** اینجاست که کد TS تو از «فقط تایپ‌خورده» می‌رسه به سطح «معماری تمیز و شرکتی»! یاد می‌گیری به‌جای تکرار کردن ۱۰ تا تایپ شبیه هم، از روی یک تایپ مادر مشتق بسازی (**Utility Types**)، به عنوان مامور گمرک برای داده‌های `unknown` مهر تایید بزنی (`is`)، و با **`satisfies`** بدون از دست دادن autocomplete کد چک‌شده بنویسی.

---

## ۱۱.۱ — Utility Types: قالب‌سازهای آماده ⭐

اصل طلایی مهندسی نرم‌افزار: **Single Source of Truth** (تک‌منبع حقیقت — مدل اصلی `User` رو فقط یک‌بار بنویس و بقیه شکل‌هاش رو از روش بتراش تا اگه فردا یه فیلد عوض شد، همه‌جا خودکار آپدیت شه!).

```mermaid
flowchart LR
    U["تایپ مادر: User<br/>{ id, name, email, age }"] --> P["Partial&lt;User&gt;<br/>همه فیلدها اختیاری (فرم ویرایش)"]
    U --> Pi["Pick&lt;User, 'id' | 'name'&gt;<br/>فقط کارت خلاصه"]
    U --> Om["Omit&lt;User, 'email'&gt;<br/>حذف فیلد محرمانه"]
    U --> Ro["Readonly&lt;User&gt;<br/>قفل‌شده و غیرقابل تغییر"]
    style U fill:#3b82f6,color:#fff
    style P fill:#f59e0b,color:#fff
    style Om fill:#22c55e,color:#fff
```

```ts
interface User {
  id: number;
  name: string;
  email: string;
  age: number;
}

// Partial — همه فیلدها رو می‌کنه اختیاری (عالی برای آپدیت جزئی!):
function updateUser(id: number, changes: Partial<User>) {
  // فقط فیلدهایی که عوض شدن رو می‌فرستی
}
updateUser(1, { name: "علی جدید" });

// Required — برعکس Partial: همه فیلدهای اختیاری هم اجباری می‌شن
// Pick — گلچین فقط چند فیلد:
type UserCard = Pick<User, "id" | "name">;      // { id: number; name: string }

// Omit — قیچی کردن بعضی فیلدها:
type PublicUser = Omit<User, "email">;          // بدون ایمیل (برای حفظ حریم خصوصی!)

// Record — ساخت دیکشنری با نوع کلید و مقدار مشخص:
const roles: Record<string, string[]> = {
  admin: ["read", "write"],
  viewer: ["read"],
};
const counts: Record<"a" | "b", number> = { a: 1, b: 2 };

// Readonly — قفل کردن کل فیلدها:
// const frozen: Readonly<User> = { ... };
// frozen.name = "x";  // ❌ خطا!

// ReturnType و Parameters — استخراج تایپ از دلِ خود تابع:
function createOrder(input: { productId: number; qty: number }) {
  return { id: 1, ...input, total: input.qty * 100 };
}
type Order = ReturnType<typeof createOrder>;          // { id, productId, qty, total }
type OrderInput = Parameters<typeof createOrder>[0];  // دیگه لازم نیست تایپ ورودی رو کپی کنی!
```

---

## ۱۱.۲ — Type Guard اختصاصی با `is`: مامور گمرک! 🛂

**Type Guard** (نگهبان تایپ — تابعی که مثل مامور گمرک بسته رو بررسی می‌کنه و به TS مهر تایید `animal is Cat` می‌زنه!). هر وقت TS با `typeof` نتونست تشخیص بده داده چیه (مثلاً داده رسیده از API)، خودت یک نگهبان می‌سازی:

```ts
interface Cat { meow(): void }
interface Dog { bark(): void }

function isCat(animal: Cat | Dog): animal is Cat {   // ⭐ Type Predicate
  return "meow" in animal;
}

function speak(animal: Cat | Dog) {
  if (isCat(animal)) animal.meow();   // ✅ TS مطمئنه Cat است
  else animal.bark();                 // ✅ پس اینجا حتماً Dog است
}
```

**مثال واقعی برای پاسخ API:**

```ts
interface ApiUser { id: number; name: string }

function isApiUser(data: unknown): data is ApiUser {
  return (
    typeof data === "object" && data !== null &&
    "id" in data && "name" in data
  );
}

// const raw: unknown = await getData();
// if (isApiUser(raw)) console.log(raw.name); // ✅ هم در runtime چک شد هم در TS!
```

(توی فصل ۱۲ می‌بینی چطور **Zod** این نگهبان‌های دستی رو برات با ۲ خط کد می‌سازه!)

---

## ۱۱.۳ — `satisfies` (TS 4.9+): بخور و ببر! 🍰

مشکل قدیمی: اگر روی یک آبجکت annotation بذاری، نوع دقیقش له می‌شه و autocomplete از دست می‌ره؛ اگر نذاری، اشتباه تایپی در کلیدها رو نمی‌گیره! **`satisfies`** هم چک می‌کنه و هم نوع دقیقِ تک‌تک مقادیر رو دست‌نخورده نگه می‌داره:

```ts
type Routes = "/home" | "/about" | "/contact";

// ✅ با satisfies: هم چک می‌کنه هیچ مسیر جا نیفته، هم نوع دقیق مقادیر حفظ می‌شه!
const routes = {
  "/home": { title: "خانه" },
  "/about": { title: "درباره" },
  "/contact": { title: "تماس" },
} satisfies Record<Routes, { title: string }>;

routes["/home"].title;    // نوع دقیقش حفظ شده (نه صرفاً string گنگ!)
// اگه یکی از مسیرها رو جا بندازی یا مسیر غلط اضافه کنی → خطای فوری کامپایل!
```

---

## ۱۱.۴ — ترفندهای پرکاربرد: `keyof`، Lookup و `as const`

```ts
// keyof — لیست کلیدهای یک تایپ به شکل Union:
type UserKeys = keyof User;         // "id" | "name" | "email" | "age"

// Indexed Access (Lookup Type) — برداشتن نوع یک فیلد:
type UserEmail = User["email"];     // string

// ساخت Union تایپ از دلِ یک آرایه واقعی:
const colors = ["red", "green", "blue"] as const;
type Color = (typeof colors)[number];   // "red" | "green" | "blue"

// Exclude — حذف یک عضو از Union:
type EditableKeys = Exclude<keyof User, "id">;   // "name" | "email" | "age"
```

---

## ۱۱.۵ — `strict mode` و هنر خواندن ارورهای TS

وقتی `"strict": true` روشن است، دو سپر حیاتی فعالند:
- `strictNullChecks`: هرگز اجازه نمی‌ده `null` یا `undefined` رو یادت بره.
- `noImplicitAny`: اگر جایی نفهمید تایپ چیه، مجبورت می‌کنه شفافش کنی.

**چطور ارورهای طولانی TS رو مثل حرفه‌ای‌ها بخونی؟**
خطا را از **آخر به اول** بخوان! مثلاً:
`Type 'string' is not assignable to type 'number'` → یعنی «رشته توی خونه عدد جا نمی‌شه!».

```ts
// Type Assertion (as) و Non-null (!) — یعنی «TS ساکت شو، خودم حواسم هست!»
const el = document.getElementById("input") as HTMLInputElement;
el.value = "...";
// ⚠️ هر بار as یا ! نوشتی، یادت باشه مسئولیت باگش دیگه گردن خودته، نه TS!
```

---

## ✅ جمع‌بندی فصل

- **Utility Types**: `Partial`، `Pick`، `Omit`، `Record`، `Readonly`، `ReturnType` — اصل **Single Source of Truth**.
- **Type Guard (`is`)**: تابعی که برای داده‌های `unknown` حکم نگهبان و مهر تایید دارد.
- **`satisfies`**: هم الگو را چک می‌کند، هم دقت کامل تایپ را نگه می‌دارد.
- ترکیب `keyof`، `as const` و `(typeof arr)[number]` جلوی دوباره‌کاری را می‌گیرد.
- از `as` و `!` فقط وقتی خیلی مطمئنی (و با دلیل موجه) استفاده کن.

## 📝 تمرین فصل ۱۱

1. از `interface Invoice { id: number; customerId: number; total: number; createdAt: Date }`: تایپ‌های `InvoiceDraft` (بدون `id` و `createdAt`)، `InvoiceSummary` (فقط `id` و `total`) و دیکشنری `InvoicesById` را با Utility Types بساز.
2. یک Type Guard بنویس: `isStringArray(data: unknown): data is string[]` و توی یک تابع تستش کن.
3. `satisfies` را روی یک آبجکت `titles` با کلیدهای `"home" | "about"` تست کن و یک کلید اشتباه اضافه کن تا ارورش را ببینی.
4. با `as const` و `[number]` تایپ `Theme = "light" | "dark"` را از یک آرایه واقعی استخراج کن.
5. چالش: تابعی بنویس با جنریک `K extends keyof T` که مقدار یک کلید از آبجکت را بخواند و برگرداند.

<details><summary>جواب‌ها</summary>

```ts
// ۱
type InvoiceDraft = Omit<Invoice, "id" | "createdAt">;
type InvoiceSummary = Pick<Invoice, "id" | "total">;
type InvoicesById = Record<string, Invoice>;

// ۲
function isStringArray(data: unknown): data is string[] {
  return Array.isArray(data) && data.every((x) => typeof x === "string");
}

// ۳
type Page = "home" | "about";
const titles = {
  home: "خانه",
  about: "درباره",
  // extra: "❌" // ارور کامپایل: Object literal may only specify known properties
} satisfies Record<Page, string>;

// ۴
const themes = ["light", "dark"] as const;
type Theme = (typeof themes)[number];   // "light" | "dark"

// ۵
function getProp<T extends Record<string, unknown>, K extends keyof T>(
  obj: T, key: K
): T[K] {
  return obj[key];
}
```
</details>

➡️ **فصل بعد:** لحظه موعود — اتصال کامل TypeScript به **API**، کامپوننت‌ها و رویدادهای **React 19**، و اعتبارسنجی زمان اجرا با **Zod v4**!
