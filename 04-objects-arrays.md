# فصل ۴ — آبجکت‌ها و آرایه‌ها: قلب داده‌های JavaScript

> 🎯 **هدف این فصل:** ۹۰٪ داده‌هایی که توی هر اپلیکیشن جاوااسکریپت و React جابه‌جا می‌شن، یا **Object** (آبجکت) هستند یا **Array** (آرایه)! امروز ساختن، باز کردن (**Destructuring**)، کپی امن (**Spread**) و خط تولید افسانه‌ای `map / filter / find / reduce` رو یاد می‌گیری.

---

## ۴.۱ — آبجکت: کارت شناساییِ داده

**Object** (آبجکت — مثل یه کارت شناسایی یا کوله با جیب‌های برچسب‌دار `key: value`!) اطلاعات مرتبط را یک‌جا جمع می‌کند:

```js
const user = {
  name: "علی",
  age: 25,
  "favorite lang": "JS",          // کلیدِ فاصله‌دار حتماً کوتیشن می‌خواد
  email: "ali@dev.ir",
};

// دسترسی:
user.name             // "علی"     (نقطه‌ای — راحت و پرکاربرد)
user["favorite lang"] // براکتی — وقتی کلید فاصله دارد یا توی متغیره

// تغییر، افزودن و حذف:
user.age = 26;
user.city = "تهران";              // جیب جدید اضافه شد!
delete user.email;

// کلید از دل متغیر:
const key = "name";
user[key];                        // "علی"

// چک کردن وجود فیلد:
"name" in user                    // true
user.phone ?? "ثبت نشده"          // اگه نبود، مقدار پیش‌فرض امن

// پیمایش:
for (const k in user) {
  console.log(k, "←", user[k]);
}
Object.keys(user);                // ["name", "age", "city", ...]
Object.values(user);              // فقط مقادیر
Object.entries(user);             // [["name", "علی"], ...] — عالی برای تبدیل به آرایه
```

**متد داخل آبجکت:**

```js
const counter = {
  count: 0,
  increment() {               // Shorthand متد
    this.count++;             // this = همین آبجکتِ counter
  },
};
counter.increment();
counter.count;   // 1
```

---

## ۴.۲ — آرایه: واگن‌های شماره‌دار قطار

**Array** (آرایه — مثل قطاری که واگن‌هاش از **شماره صفر** شماره‌گذاری شدن!):

```js
const skills = ["JS", "TS", "React"];

skills[0];              // "JS"    (یادت باشه: ایندکس از صفر شروع می‌شه!)
skills.length;          // 3
skills.at(-1);          // "React" ← آخرین واگن (با ایندکس منفی بدون دردسر!)
skills.push("CSS");     // اضافه به آخر
skills.pop();           // حذف از آخر
skills.unshift("HTML"); // اضافه به اول
skills.shift();         // حذف از اول
skills.includes("JS");  // true
skills.indexOf("TS");   // 1 (اگه نبود: -1)
skills.slice(1, 3);     // برش بدون دست زدن به آرایه اصلی ["TS", "React"]
skills.join(" • ");     // "JS • TS • React"
```

---

## ۴.۳ — Destructuring: باز کردن جعبه‌ی کادو! ⭐

**Destructuring** (دیستراکچرینگ / بازکردن ساختار — به‌جای اینکه ده بار بنویسی `user.name` و `user.age`، یهو درِ جعبه رو باز می‌کنی و مستقیم برشون می‌داری!):

```js
// ۱) آبجکت:
const user = { name: "علی", age: 25, city: "تهران" };
const { name, age, city = "نامشخص" } = user;    // با مقدار پیش‌فرض!

// تغییر نام هم‌زمان:
const { name: fullName } = user;                 // fullName = "علی"

// تودرتو (Nested):
const response = { data: { user: { email: "a@b.c" } } };
const { data: { user: { email } } } = response;  // email = "a@b.c"

// ۲) آرایه (بر اساس ترتیب واگن‌ها):
const [first, second] = skills;                  // "JS", "TS"
const [head, ...rest] = skills;                  // head = "JS", rest = ["TS", "React"]

// ۳) توی ورودی تابع (پرکاربردترین جای ممکن در React!):
function printUser({ name, age }) {
  console.log(`${name} — ${age}`);
}
printUser(user);
```

---

## ۴.۴ — Spread و Rest (`...`): پخش‌کن و جمع‌کن

یک علامت سه نقطه (`...`) که بسته به جاش دو کار برعکس هم می‌کند:

```js
// ── Spread (پخش‌کن): محتوای جعبه رو می‌ریزه بیرون توی یه جعبه نو ──
const updated = { ...user, age: 27 };           // کپی امن + تغییر فقط یک فیلد
const merged = { ...defaults, ...overrides };   // دومی اگه کلید مشترک داشت برنده می‌شه
const all = [...arr1, ...arr2];                 // چسباندن دو آرایه

// ── Rest (جمع‌کن): باقی‌مانده آرگومان‌ها رو جمع می‌کنه تو یک آرایه ──
function sum(...numbers) {
  return numbers.reduce((a, b) => a + b, 0);
}
sum(1, 2, 3, 4);   // 10
```

> ⚠️ **تله Shallow Copy (کپی سطحی — مثل کپی کردن پوشه وقتی فایل سنگین توش فقط شورتکات باشه!):** `{ ...user }` فقط طبقه اول رو کپی می‌کنه؛ اگر توی `user` یک آبجکت دیگه مثل `user.address` باشه، هر دو کپی هنوز به **همون یک `address`** اشاره می‌کنن! برای کپی عمیقِ واقعی از `structuredClone(user)` استفاده کن.

---

## ۴.۵ — خط تولید افسانه‌ای: `map` / `filter` / `find` / `reduce` ⭐⭐

توی شرکت و پروژه‌های React، این چهار متد نونِ شب تو هستن! تصور کن یه خط تولید کارخانه سیب داریم:

```mermaid
flowchart LR
    In["آرایه محصولات<br/>(۳ کالا)"] -->|"filter (الک کردن)"| F["فقط موجودها<br/>(۲ کالا)"]
    F -->|"map (برچسب‌زنی)"| M["تبدیل به متن یا قیمت<br/>(همان ۲ کالا)"]
    M -->|"reduce (آبمیوه‌گیری!)"| R["یک نتیجه تکی:<br/>جمع کل یا دسته‌بندی"]
    style F fill:#3b82f6,color:#fff
    style M fill:#f59e0b,color:#fff
    style R fill:#22c55e,color:#fff
```

```js
const products = [
  { id: 1, title: "گوشی",   price: 50,  category: "mobile", inStock: true },
  { id: 2, title: "لپ‌تاپ",  price: 120, category: "laptop", inStock: false },
  { id: 3, title: "ایرپاد", price: 12,  category: "mobile", inStock: true },
];

// map — روی هر دونه یه تغییر می‌ده (تعداد دقیقاً یکی‌یه!)
const titles = products.map((p) => p.title);

// filter — الک می‌کنه: فقط اونایی که شرطشون true بشه می‌مونن
const available = products.filter((p) => p.inStock);

// find — اولین موردی که پیدا شد رو برمی‌داره (یا undefined)
const phone = products.find((p) => p.id === 1);

// some / every — «حداقل یکی هست؟» / «همه‌شون هستن؟»
products.some((p) => p.price > 100);    // true
products.every((p) => p.inStock);       // false

// sort — مرتب‌سازی (⚠️ مراقب باش! sort خودِ آرایه اصلی رو تغییر می‌ده، پس روی کپی بزن!)
[...products].sort((a, b) => a.price - b.price);   // صعودی

// reduce — جمع‌بندی / تجمیع کل آرایه توی یک نتیجه تکی:
const total = products.reduce((sum, p) => sum + p.price, 0);   // 182

// زنجیره‌سازی (Chaining) — قدرت واقعی:
const mobileTitles = products
  .filter((p) => p.category === "mobile")
  .map((p) => `${p.title} (${p.price}M)`);
// ["گوشی (50M)", "ایرپاد (12M)"]
```

**سه قانون طلایی این بخش:**
1. **`Immutable` (تغییرناپذیر — اصل طلایی React: به جای خط‌خطی کردن برگه قبلی، یه برگه جدید می‌گیری!):** `map` و `filter` آرایه اصلی را دست نمی‌زنند و نسخه جدید می‌دهند؛ ولی `sort` و `push` اصلی را تغییر می‌دهند — پس قبل از `sort` همیشه `[...arr]` کپی بگیر (یا از `arr.toSorted(...)` در JS مدرن استفاده کن!).
2. برای تبدیل ۱-به-۱ → `map`، برای حذف → `filter`، برای جمع و گروه‌بندی → `reduce`.
3. زنجیره را می‌شود خوانا شکست: خروجی هر متد، ورودی متد بعدی است.

### `groupBy` با `reduce` (سوال محبوب مصاحبه!)

```js
const byCategory = products.reduce((acc, p) => {
  (acc[p.category] ??= []).push(p);
  return acc;
}, {});
// { mobile: [...], laptop: [...] }
```

---

## ✅ جمع‌بندی فصل

- **Object**: کلید-مقدار؛ دسترسی نقطه‌ای/براکتی، `in`، `Object.keys/values/entries`.
- **Array**: شماره‌گذاری از `0`، `at(-1)` برای آخر، `slice` امن.
- **Destructuring**: استخراج شیک از آبجکت و آرایه (به‌خصوص توی پارامتر کامپوننت‌های React).
- **Spread / Rest (`...`)**: کپی سطحی (**Shallow Copy**) و جمع کردن آرگومان‌ها.
- **`map / filter / find / reduce`**: خط تولید تغییرناپذیر (**Immutable**) داده‌ها.

## 📝 تمرین فصل ۴

1. از آرایه `products` بالا با زنجیره متدها حساب کن: (الف) فقط عنوان موجودها (ب) گران‌ترین محصول (ج) میانگین قیمت کل.
2. تابع `pluck(items, key)` بنویس که آرایه آبجکت‌ها و نام یک کلید بگیرد و آرایه مقادیر آن کلید را برگرداند (`pluck(products, "title")`).
3. تمرین Destructuring: از `const meta = { info: { title: "t", tags: ["a", "b"] } }` دو تگ اول و دوم را توی یک خط استخراج کن.
4. چرا این کد باگ دارد؟ `const copy = products; copy.push(newItem);` — اصلاحش کن.
5. چالش: تابع `sumBy(items, keyFn)` را با `reduce` بنویس تا جمع یک فیلد دلخواه را حساب کند.

<details><summary>جواب‌ها</summary>

```js
// ۱
products.filter(p => p.inStock).map(p => p.title);
[...products].sort((a, b) => b.price - a.price)[0];
products.reduce((s, p) => s + p.price, 0) / products.length;

// ۲
function pluck(items, key) {
  return items.map((item) => item[key]);
}

// ۳
const { info: { tags: [firstTag, secondTag] } } = meta;

// ۴: copy فقط یک آدرس جدید به همون آرایه products است (Reference مشترک) — push روی جفتشون اثر می‌ذاره!
// درست: const copy = [...products]; copy.push(newItem);

// ۵
function sumBy(items, keyFn) {
  return items.reduce((sum, item) => sum + keyFn(item), 0);
}
sumBy(products, (p) => p.price);
```
</details>

➡️ **فصل بعد:** ابزارهای کار با متن، عدد، تاریخ شمسی با `Intl` و زبان مشترک همه APIها یعنی **JSON**!
