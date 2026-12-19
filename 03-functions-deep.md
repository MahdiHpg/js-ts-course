# فصل ۳ — توابع عمیق: Scope، Closure، Arrow و Callback

> 🎯 **هدف این فصل:** دقیقاً همون جایی که خیلی‌ها توی مصاحبه گیر می‌افتن، تو قراره بدرخشی! چهار مفهوم طلایی: **Scope** (محدوده دید متغیرها)، **Hoisting** (بالا کشیدن)، **Closure** (کوله‌پشتی حافظه تابع!) و **Arrow Function** + **Callback**. این فصل رو با حوصله و حتی دو بار بخون — چون ستون فقرات JavaScript است.

---

## ۳.۱ — Scope: پنجره‌های یک‌طرفه

**Scope** (اسکوپ / محدوده دید — یعنی یک متغیر دقیقاً تو کدوم اتاق‌ها زنده است و دیده می‌شود؟). فرض کن توابع مثل **اتاق‌های شیشه‌ای دودی یک‌طرفه** توی هم هستند: کسی که توی اتاق کوچیکِ داخلی نشسته می‌تونه بیرون (اتاقِ والد) رو ببینه، ولی کسی که توی اتاق بیرونی هست اصلاً نمی‌تونه تو اتاق داخلی سرک بکشه!

```js
const global = "همه‌جا دیدنی";          // Global Scope

function outer() {
  const outerVar = "دیدنی در outer و بچه‌هاش";

  function inner() {
    const innerVar = "فقط همین‌جا";
    console.log(global);     // ✅ از پنجره یک‌طرفه بیرون رو می‌بینه
    console.log(outerVar);   // ✅ اتاق پدرش رو می‌بینه
    console.log(innerVar);   // ✅ اتاق خودش
  }
  inner();
  // console.log(innerVar);  // ❌ ReferenceError — بیرون از اتاق نمی‌بینه!
}
```

به این بالا رفتن از اتاق داخلی به اتاق بیرونی برای پیدا کردن متغیر می‌گویند **Scope Chain** (زنجیره اسکوپ).

### Block Scope با `let` و `const` (و رسواییِ `var`!)

توی JS مدرن، هر `{ ... }` (مثل `if` یا `for`) یک اتاقکِ **Block Scope** (اسکوپ بلوکی) است؛ اما `var` پیرمردِ کوری است که اصلاً دیوارهای `{ }` را نمی‌بیند!

```js
// ❌ var بلوک for رو نمی‌فهمه — همه با هم یه متغیر مشترک می‌سازن!
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i));   // 3  3  3  ← هر سه تا بعد حلقه، i نهایی رو می‌بینن!
}

// ✅ let برای هر دورِ حلقه یک کپیِ تازه می‌سازه
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log(j));   // 0  1  2  ✅
}
```

---

## ۳.۲ — Hoisting و TDZ: چیدمان قبل از اجرا

**Hoisting** (هویستینگ / بالا کشیدن — انگار قبل از اینکه بازی شروع بشه، JS یواشکی اسم متغیرها و توابع رو می‌بره بالای صفحه می‌نویسه!). اما رفتارش فرق دارد:

```js
sayHi();          // ✅ کار می‌کنه! — function declaration کامل میاد بالا
function sayHi() { console.log("سلام!"); }

console.log(x);   // undefined (خطا نمی‌ده ولی خالیه! منبع باگ ساکت)
var x = 5;

console.log(y);   // ❌ ReferenceError!
let y = 5;
```

فاصله بین اولِ بلوک تا خطی که `let` یا `const` تعریف شده را می‌گویند **TDZ (Temporal Dead Zone)** (منطقه زمانیِ مرده — تا به خط تعریفش نرسیدی، دست بزنی منفجر می‌شه!). این یعنی `let/const` جلوی استفاده اشتباه قبل از تعریف رو می‌گیرن.

---

## ۳.۳ — Closure: کوله‌پشتیِ حافظه تابع! 🎒⭐

اگر بخوای **Closure** (کلوژر / بستار — کوله‌پشتیِ حافظه تابع!) را به یک بچه‌ی ۱۰ ساله توضیح بدی، این تصویر را بساز:

> 🎒 فرض کن تابعِ پدر (`makeCounter`) یه خونه است با یه متغیر `count = 0`. وقتی تابعِ بچه (`inner`) ساخته می‌شه و از خونه می‌زنه بیرون، خونه پدر کارش تموم می‌شه و بسته می‌شه. اما تابعِ بچه یه **کوله‌پشتی نامرئی** رو دوشش داره که متغیرهای مورد نیازش از خونه پدر (`count`) رو توش قایم کرده! هر بار صداش بزنی، دست می‌کنه تو کوله‌پشتیش و همون `count` قبلی رو آپدیت می‌کنه!

```mermaid
flowchart LR
    M["تابع والد: makeCounter()<br/>(اجرا شد و تمام شد)"] -->|"می‌سازه و برمی‌گردونه"| F["تابع counter1()"]
    F -.->|"🎒 Closure (کوله‌پشتی حافظه)"| Mem["count = 0 → 1 → 2<br/>فقط داخل کوله‌پشتی زنده و خصوصیه!"]
    style F fill:#3b82f6,color:#fff
    style Mem fill:#f59e0b,color:#fff
```

```js
function makeCounter() {
  let count = 0;                    // متغیر خصوصی — هیچ‌کس از بیرون دستش نمی‌رسه!
  return function () {
    count++;                        // کوله‌پشتی: count رو یادش مونده
    return count;
  };
}

const counter1 = makeCounter();
const counter2 = makeCounter();     // هر کدوم کوله‌پشتی مستقل خودشون رو دارن!

counter1();  // 1
counter1();  // 2
counter2();  // 1  ← مستقل از counter1!
```

**سه کاربرد واقعی Closure در شرکت‌ها:**

```js
// ۱) ساخت داده خصوصی (بدون نیاز به class)
function makeWallet(initial) {
  let balance = initial;
  return {
    deposit: (n) => (balance += n),
    getBalance: () => balance,
  };
}

// ۲) Debounce (دیبانس — «صبر کن تایپ کاربر تموم شه، بعد سرچ بفرست!»)
function debounce(fn, delay) {
  let timer;                              // داخل کوله‌پشتی زنده می‌مونه
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

// ۳) کارخانه ساخت تابع
const multiplier = (factor) => (n) => n * factor;
const byTwo = multiplier(2);
byTwo(5);   // 10
```

> 💡 **جمله طلایی مصاحبه:** «Closure یعنی یک تابع به‌همراه کوله‌پشتیِ محیطی که توش متولد شده!»

---

## ۳.۴ — Arrow Function: کوتاه، خوش‌خط و Lexical `this`

**Arrow Function** (ارو فانکشن / تابع پیکانی `=>`) استاندارد کدنویسی امروز JS است:

```js
// از طولانی به فوق‌خلاصه:
const add1 = (a, b) => { return a + b; };
const add2 = (a, b) => a + b;             // تک‌عبارتی؟ return خودکار (ضمنی) داره!
const square = n => n * n;                // تک‌پارامتر: حتی پرانتز هم اختیاریه
const zero = () => 0;

// خواندن کدهای واقعی (متدهای آرایه فصل ۴):
const names = users.map(u => u.name).filter(n => n.length > 3);
```

**فرق پنهان و مهم با `function` معمولی:** Arrow Function **`this` خودش را نمی‌سازد** — از **Lexical `this`** (`this` محیطی — یعنی همون اتاق بیرونی که توش تعریف شده!) استفاده می‌کند. به تمرین ۳ نگاه کن تا دقیقاً دستت بیاد.

---

## ۳.۵ — Callback و جهنم کال‌بک‌ها!

**Callback** (کال‌بک — «فقط شماره‌ت رو بذار؛ کارم که تموم شد زنگ می‌زنم!»؛ یعنی تابعی که به عنوان آرگومان می‌دی به یه تابع دیگه تا سرِ وقت صداش بزنه):

```js
function processUser(user, onSuccess, onError) {
  if (user.age >= 18) onSuccess(user);
  else onError(new Error("زیر ۱۸ سال"));
}

processUser(
  { name: "علی", age: 20 },
  (u) => console.log(`خوش اومدی ${u.name}`),
  (err) => console.error(err.message)
);
```

> ⚠️ **Callback Hell** (جهنم کال‌بک‌ها / «هرم مرگ» — وقتی چند کار ناهمگام رو پله‌پله می‌ذاری تو دل هم و کد از سمت راست صفحه می‌زنه بیرون 💀):

```js
getUser(id, (user) => {
  getOrders(user, (orders) => {
    getDetails(orders[0], (details) => {
      // 💀 غیرقابل خوندن و کابوس مدیریت خطا!
    });
  });
});
```

راه نجاتش **Promise** و `async/await` است که توی فصل ۷ منتظرته!

---

## ✅ جمع‌بندی فصل

- **Scope**: پنجره یک‌طرفه — بچه پدرش رو می‌بینه، برعکس نه؛ `let/const` بلوکی‌اند، `var` نه.
- **Hoisting**: `function` کامل میاد بالا، `var` با `undefined`، و `let/const` توی **TDZ** محافظت می‌شن.
- **Closure**: تابع + کوله‌پشتیِ متغیرهای محل تولدش (عالی برای داده خصوصی و **Debounce**).
- **Arrow Function**: سینتکس کوتاه + `return` ضمنی + **Lexical `this`**.
- **Callback**: پاس دادن تابع به تابع؛ زیاده‌روی تو در تو = **Callback Hell**.

## 📝 تمرین فصل ۳

1. خروجی را قبل از اجرا حدس بزن:
```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i));
}
```
2. `makePasswordChecker(minLength)` بنویس که تابعی برگرداند: رمز بگیرد و `true/false` بدهد — با Closure (هر چکر حداقلِ خودش را توی کوله‌پشتی نگه دارد).
3. خروجی چیست و چرا؟
```js
const obj = {
  name: "علی",
  say: function () { console.log(this.name); },
  sayArrow: () => console.log(this.name),
};
obj.say();      // ?
obj.sayArrow(); // ?
```
4. با Callback: تابع `repeat(n, action)` بنویس که `action` را `n` بار اجرا کند. تست: `repeat(3, (i) => console.log("دور", i))`.
5. چالش: با Closure یک `makeCache()` بنویس که `get(key)` و `set(key, value)` بدهد و داده‌ها را بین فراخوانی‌ها حفظ کند.

<details><summary>جواب‌ها</summary>

1. سه بار `"var: 3"` — چون `var` بلوکی نیست؛ هر سه تایمر بعد از پایان حلقه اجرا می‌شوند و همون `i` نهایی (`3`) را می‌بینند. با `let` می‌شد `0`، `1`، `2`.
2.
```js
function makePasswordChecker(minLength) {
  return (password) => password.length >= minLength;
}
const check8 = makePasswordChecker(8);
check8("abc"); // false
```
3. اولی `"علی"` (`this` می‌شه خودِ `obj`)؛ دومی `undefined` (چون arrow تابع `this` ندارد و از بیرونِ آبجکت می‌گیرد که `name` ندارد!). سوال محبوب مصاحبه.
4.
```js
function repeat(n, action) {
  for (let i = 0; i < n; i++) action(i);
}
```
5.
```js
function makeCache() {
  const store = new Map();     // توی کوله‌پشتی زنده می‌مونه
  return {
    get: (key) => store.get(key),
    set: (key, value) => store.set(key, value),
  };
}
```
</details>

➡️ **فصل بعد:** پرکاربردترین ابزارهای روزمره یک برنامه‌نویس JS — آبجکت‌ها، آرایه‌ها، Destructuring و خط تولید `map / filter / reduce`!
