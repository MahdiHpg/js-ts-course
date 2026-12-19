# فصل ۷ — Async کامل: Promise، `async/await`، `fetch` و Event Loop

> 🎯 **هدف این فصل:** رسیدیم به قلب تپنده‌ی JavaScript! توی دنیای وب، ۹۰٪ وقتت منتظر سرور، تایمر یا دیتابیس هستی. امروز با تمثیل رستوران یاد می‌گیری چطور JS با یک آشپز تنها، هم‌زمان هزار تا سفارش رو مدیریت می‌کنه: از **Promise** و **`async/await`** تا **`fetch`** و **Event Loop**!

---

## ۷.۱ — چرا Async؟ (داستان آشپزِ تک‌نفره!)

جاوااسکریپت **Single-threaded** (تک‌نخی — یعنی توی کل آشپزخونه‌ش فقط **یک دونه آشپز** بیشتر نداره!) است. تصور کن مشتری اول پیتزا سفارش بده که ۲۰ دقیقه توی فر طول می‌کشه. اگه آشپز دست‌به‌سینه جلوی فر وایسه تا پیتزا بپزه (**Synchronous / همگام**)، بقیه مشتری‌ها پشت در صف می‌بندن و کل صفحه مرورگر فریز می‌شه!

پس آشپز زرنگ چیکار می‌کنه؟ پیتزا رو می‌ذاره توی فر، یک **بیپر رسید** می‌ده دست مشتری، و فوراً می‌ره سفارش میز بعدی رو می‌گیره (**Asynchronous / ناهمگام**)!

```js
// نسل ۱ (قدیمی): Callback — توی فصل ۳ دیدیم چطور به «هرم مرگ» ختم می‌شد:
getUser(1, (user) => {
  getOrders(user, (orders) => {
    getDetails(orders[0], (details) => {
      // 💀 Callback Hell — مدیریت خطا و خوندنش کابوسه!
    });
  });
});
```

---

## ۷.۲ — Promise: رسیدِ سفارش پیتزا 🍕

**Promise** (پرامیس / وعده — همون رسید یا بیپر سفارش پیتزا! یا آخرش آماده می‌شه `fulfilled` ✅، یا می‌سوزه `rejected` ❌؛ تا قبلشم که تو فره یعنی `pending` ⏳!).

```mermaid
stateDiagram-v2
    [*] --> pending: "ثبت سفارش (شروع عملیات async)"
    pending --> fulfilled: "resolve(data) — پیتزا آماده شد ✅"
    pending --> rejected: "reject(err) — فر سوخت یا اینترنت قطع شد ❌"
```

```js
const p = fetch("https://api.example.com/user/1");
// p همون لحظه یک Promise (رسید) است — هنوز پیتزا نرسیده!

p.then((response) => response.json())           // وقتی آماده شد: تبدیل به JSON کن
 .then((data) => console.log(data))             // داده دستت رسید!
 .catch((err) => console.error("شکست:", err))   // اگه وسط راه خطا خورد
 .finally(() => console.log("تمام شد"));        // چه موفق چه شکست، این آخرش اجرا می‌شه

// ساختن Promise دستی (مثلاً تابع مکث / sleep):
const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
wait(1000).then(() => console.log("یک ثانیه گذشت!"));

// ساخت خطای فوری:
const fail = Promise.reject(new Error("اوپس!"));
fail.catch((e) => console.error(e.message));
```

---

## ۷.۳ — `async/await`: کد ناهمگام با خواناییِ داستان! ⭐

**`async/await`** یک **Syntactic Sugar** (قندِ سینتکسی — ظاهر شیرین و راحت روی همون Promiseهای قبلی!) است تا کدِ async را مثل کد خط‌به‌خط عادی بخونی:

```js
async function loadUser(id) {
  try {
    const res = await fetch(`https://api.example.com/user/${id}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);   // ⚠️ fetch روی 404 خطا نمی‌ده!
    const user = await res.json();
    return user;
  } catch (err) {
    console.error("خطا:", err.message);
    return null;
  } finally {
    console.log("تمام شد");
  }
}
```

قوانین سریع:
- `await` فقط داخل تابع `async` (یا سطح اول ماژول ESM) مجاز است.
- `await` فقط **منتظر موندنِ منطقی** توی همون تابع رو نگه می‌داره — کل صفحه رو فریز نمی‌کنه!
- هر خطایی توی `await` می‌پره توی `catch`.
- هر تابع `async` همیشه یک `Promise` برمی‌گرداند.

### تله‌ی Waterfall در برابر اجرای موازی ⭐

**Waterfall** (آبشار کُند — وقتی دو تا کارِ مستقل رو الکی پشت‌سرهم صف می‌بندی تا یکی یکی تموم شن!):

```js
// ❌ سریالی (Waterfall): ۵۰۰ms + ۳۰۰ms = ۸۰۰ms تلف شد!
const user = await getUser();
const posts = await getPosts();

// ✅ موازی با Promise.all: جفتشون با هم میرن تو فر → ۵۰۰ms!
const [user, posts] = await Promise.all([getUser(), getPosts()]);

// ✅ با Promise.allSettled: گزارش همه رو می‌خوای حتی اگه یکیش شکست بخوره
const results = await Promise.allSettled([getUser(), getPosts()]);
// [{ status: "fulfilled", value: ... }, { status: "rejected", reason: ... }]

// ✅ Timeout دستی با race:
const result = await Promise.race([
  fetch(url),
  wait(3000).then(() => { throw new Error("timeout"); }),
]);
```

| ابزار | رفتار |
|---|---|
| `Promise.all` | همه با هم — یکی شکست بخوره، کلش `reject` می‌شه |
| `Promise.allSettled` | صبر می‌کنه همه تموم شن و نتیجه تک‌تکشون رو گزارش می‌ده |
| `Promise.race` | اولین کسی که جواب داد (موفق یا شکست) برنده است |
| `Promise.any` | اولین کسی که **موفق** شد برنده است |

---

## ۷.۴ — `fetch`: درخواست واقعی به سرور

```js
// GET ساده:
const res = await fetch("https://api.site.com/products");
if (!res.ok) throw new Error(`HTTP ${res.status}`);
const data = await res.json();       // ⚠️ دو مرحله‌ست: هدر جواب → خواندن بدنه JSON (اونم await می‌خواد!)

// POST با بدنه JSON و توکن:
await fetch("https://api.site.com/orders", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${token}`,
  },
  body: JSON.stringify({ productId: 1, qty: 2 }),
});
```

> ⚠️ **دو نکته‌ای که ۹۰٪ مبتدی‌ها فراموش می‌کنن:** (۱) `fetch` اگر سرور `404` یا `500` برگردونه ارور **پرتاب نمی‌کنه** (فقط اگه اینترنت قطع شه خطا می‌ده!)؛ پس همیشه `if (!res.ok)` رو چک کن؛ (۲) `res.json()` خودش یک Promise است و `await` لازم دارد.

---

## ۷.۵ — Event Loop: ناظم نوبت‌دهی JS (سوال شماره ۱ مصاحبه ⭐)

**Event Loop** (حلقه رویداد — ناظمِ نوبت‌دهنده JS!) دقیقاً تعیین می‌کنه کدها به چه ترتیبی برن توی **Call Stack** (میزِ کار آشپز):

```mermaid
flowchart TD
    CS["۱) Call Stack<br/>(میز کار آشپز — کدهای Sync فوری)"] -->|"کار طولانی؟ بفرست بیرون"| API["Web APIs / Node<br/>(fetch، setTimeout)"]
    API -->|"Promise / await آماده شد"| Micro["۲) Microtask Queue<br/>(صف VIP! ⚡ اولویت اول)"]
    API -->|"setTimeout آماده شد"| Macro["۳) Macrotask Queue<br/>(صف عادی 🐢 اولویت دوم)"]
    Micro -->|"Event Loop اول کل صف VIP رو خالی می‌کنه"| CS
    Macro -->|"وقتی VIP خالی شد، یکی از صف عادی برمی‌داره"| CS
    style Micro fill:#22c55e,color:#fff
    style Macro fill:#f59e0b,color:#fff
    style CS fill:#3b82f6,color:#fff
```

بیا با چشم خودت امتحانش کنی:

```js
console.log("1 — sync");
setTimeout(() => console.log("4 — macrotask"), 0);
Promise.resolve().then(() => console.log("3 — microtask"));
console.log("2 — sync");

// خروجی دقیق:
// 1 — sync
// 2 — sync
// 3 — microtask   ← صف VIP (Promise) جلوتر از setTimeout میاد، حتی با تاخیر 0ms!
// 4 — macrotask
```

قانون طلایی در یک خط: **اول همه‌ی کدهای Sync → بعد کل صف VIP (`Microtask` مثل Promise و بعد از `await`) → بعد یک دونه از صف عادی (`Macrotask` مثل `setTimeout`) → دوباره چک کردن VIP → ...**

---

## ✅ جمع‌بندی فصل

- جاوااسکریپت تک‌نخی است؛ کارهای زمان‌بر برای فریز نشدن برنامه **Async** اجرا می‌شوند.
- **Promise**: رسید سفارش با ۳ حالت `pending` / `fulfilled` / `rejected`.
- **`async/await`**: ظاهر خوانای sync روی Promise؛ با `try/catch` و `Promise.all` (ضد **Waterfall**).
- **`fetch`**: حتماً `if (!res.ok)` و `await res.json()` را رعایت کن.
- **Event Loop**: ترتیب همیشگی `Sync ← Microtask (Promise) ← Macrotask (setTimeout)`.

## 📝 تمرین فصل ۷ (تست واقعی با API رایگان `https://jsonplaceholder.typicode.com`)

1. `getUser(id)`: با `fetch` کاربر را بگیر و برگردان — همراه با چک کردن `res.ok` و `try/catch`.
2. دو درخواست موازی (`users` و `posts`) با `Promise.all` بفرست و تعداد هرکدام را چاپ کن.
3. تابع `withTimeout(promise, ms)` بنویس: اگر `promise` تا `ms` میلی‌ثانیه جواب نداد، با `"timeout"` خطا بدهد (با `Promise.race`).
4. بدون اجرا حدس بزن خروجی چیه:
```js
(async () => {
  console.log("A");
  await Promise.resolve();
  console.log("B");
})();
console.log("C");
```
5. چالش واقعی: تابع `retry(fn, times)` بنویس که اگر درخواست شکست خورد، تا `times` بار با تاخیر دو برابر شونده (**Exponential Backoff**) دوباره تلاش کند!

<details><summary>جواب‌ها</summary>

```js
// ۱
async function getUser(id) {
  try {
    const res = await fetch(`https://jsonplaceholder.typicode.com/users/${id}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    console.error("خطا:", err.message);
    return null;
  }
}

// ۲
const [users, posts] = await Promise.all([
  fetch("https://jsonplaceholder.typicode.com/users").then(r => r.json()),
  fetch("https://jsonplaceholder.typicode.com/posts").then(r => r.json()),
]);

// ۳
function withTimeout(promise, ms) {
  const timeout = new Promise((_, reject) =>
    setTimeout(() => reject(new Error("timeout")), ms)
  );
  return Promise.race([promise, timeout]);
}

// ۴: خروجی ← A  C  B
// توضیح: تا خط await فوری اجرا می‌شه (A چاپ می‌شه)؛ بقیه تابع می‌ره توی صف VIP (Microtask)؛
// پس اول C (sync) چاپ می‌شه و بعد نوبت B می‌رسه!

// ۵
const wait = (ms) => new Promise((r) => setTimeout(r, ms));
async function retry(fn, times = 3, delay = 500) {
  try {
    return await fn();
  } catch (err) {
    if (times <= 1) throw err;
    await wait(delay);
    return retry(fn, times - 1, delay * 2);
  }
}
```
</details>

➡️ **فصل بعد:** آخرین فصل JavaScript — چیدن کد توی ماژول‌های تمیز (`import/export`)، شکار باگ‌ها با **DevTools** و ساخت تور ایمنی برای خطاها!
