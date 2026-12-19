# فصل ۶ — DOM و رویدادها: زنده کردن صفحه وب

> 🎯 **هدف این فصل:** تا الان کدهامون فقط توی کنسول سیاه ترمینال چاپ می‌شدن؛ الان JavaScript را می‌بندیم به صفحه واقعی HTML! **DOM** (شجره‌نامه صفحه وب) رو می‌شناسی، با کلیک و تایپ کاربر تعامل می‌کنی و می‌بینی زیر کاپوت React دقیقاً چه خبر است.

---

## ۶.۱ — DOM چیست و چطور عنصر انتخاب کنیم؟

**DOM** (**Document Object Model** — مدل شئ‌گرای سند؛ فرض کن صفحه HTML تو یک **درخت خانوادگی** است! `document` ریشه‌ی درخته، `body` تنه‌ست و هر تگ `<h1>`، `<button>` یا `<li>` یک شاخه و برگ روی این درخت محسوب می‌شن که JS می‌تونه رنگ و متنشون رو عوض کنه!).

یک فایل `index.html` بساز و با مرورگر بازش کن:

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<body>
  <h1 id="title">سلام!</h1>
  <p class="msg">پیام اول</p>
  <p class="msg">پیام دوم</p>
  <button id="btn">کلیک کن</button>
  <ul id="list"></ul>
  <script src="app.js"></script>   <!-- آخر body بذار تا تگ‌های بالا قبلاً ساخته شده باشن! -->
</body>
</html>
```

```js
// شکار کردن عناصر با CSS Selector (مدرن‌ترین روش):
const title = document.getElementById("title");
const msgs  = document.querySelectorAll(".msg");   // لیست همه .msg ها (NodeList)
const btn   = document.querySelector("#btn");      // اولین عنصر منطبق

// تغییر متن و محتوا:
title.textContent = "سلام دنیای DOM!";             // ✅ امن و تمیز برای متن
title.innerHTML = "سلام <strong>دنیای</strong>!";  // ⚠️ فقط برای داده‌های مطمئن خودت!

// تغییر ظاهر و کلاس‌های CSS:
title.style.color = "crimson";
title.classList.add("active");
title.classList.toggle("hidden");                  // اگه بود برش دار، نبود بذارش!

// Attribute ها:
btn.setAttribute("disabled", "true");
btn.getAttribute("id");
```

> ⚠️ **هشدار امنیتی XSS (Cross-Site Scripting — تزریق اسکریپت مخرب):** هیچ‌وقت متنی که از کاربر یا API گرفتی رو مستقیم نریز توی `innerHTML`! اگه کاربر اسمشو بذاره `<img src=x onerror="stealCookie()">`، کُدش توی مرورگر بقیه اجرا می‌شه! برای متن ساده همیشه `textContent` بذار.

---

## ۶.۲ — ساخت و حذف تگ‌ها روی هوا

```js
const list = document.querySelector("#list");

const li = document.createElement("li");     // ساخت یک برگ جدید در حافظه
li.textContent = "یادگیری DOM";
li.classList.add("item");
list.appendChild(li);                        // وصل کردن برگ به شاخه #list روی صفحه

// حذف:
li.remove();
```

---

## ۶.۳ — رویدادها (Events): گوش‌به‌زنگِ کاربر ⭐

**Event Listener** (شنونده رویداد — مثل زنگِ درِ خونه! به مرورگر می‌گی «هر وقت کاربر روی این دکمه کلیک کرد یا تایپ کرد، این تابع رو صدا بزن!»):

```mermaid
flowchart LR
    U["کاربر کلیک یا سابمیت می‌کنه 🖱️"] --> L["Event Listener گوش می‌ده"]
    L --> P{"آیا فرمه؟"}
    P -->|"بله"| PD["e.preventDefault()<br/>جلوی رفرش صفحه رو بگیر!"]
    P -->|"نه"| DOM["تغییر DOM:<br/>textContent / classList / createElement"]
    PD --> DOM
    style PD fill:#f59e0b,color:#fff
    style DOM fill:#22c55e,color:#fff
```

```js
const btn = document.querySelector("#btn");

btn.addEventListener("click", (event) => {
  console.log("کلیک شد روی:", event.target);   // event = بسته اطلاعات رویداد
  title.textContent = "کلیک شد!";
});

// رویدادهای معروفی که هر روز می‌بینی:
// click, input (هر کلید تایپ زنده), change (تغییر مقدار), submit (ارسال فرم)
// keydown, mouseenter, scroll, load

// فرم — همیشه ترمزِ رفرش (preventDefault) رو بکش!
const form = document.querySelector("#contact");
form.addEventListener("submit", (e) => {
  e.preventDefault();                          // بدون این، صفحه رفرش می‌شه و کل اطلاعات می‌پره!
  const name = form.elements.name.value;
  console.log("ارسال:", name);
});

// جستجوی زنده با input:
const search = document.querySelector("#search");
search.addEventListener("input", (e) => {
  console.log("تایپ شد:", e.target.value);     // توی اپ واقعی با debounce فصل ۳ ترکیبش می‌کنی!
});
```

> 🔗 **پل به React:** اون `<button onClick={handleClick}>` توی React، زیر پوستش دقیقاً همین `addEventListener` است! وقتی دستت توی JS خالص راه بیفته، میفهمی React دقیقاً چه کارهای تکراری‌ای رو داره برات خودکار می‌کنه.

---

## ۶.۴ — پروژه کوچک: لیست کارها (Vanilla JS)

**Vanilla JS** (جاسکریپت خالص / وانیلی — اصطلاح دولوپرها وقتی بدون هیچ کتابخونه و فریم‌ورکی فقط با خودِ JS خالص کد می‌زنی!):

```js
const form  = document.querySelector("#todo-form");
const input = document.querySelector("#todo-input");
const list  = document.querySelector("#todo-list");

form.addEventListener("submit", (e) => {
  e.preventDefault();
  const text = input.value.trim();
  if (!text) return;                       // خالی بود؟ بی‌خیال شو

  const li = document.createElement("li");
  li.textContent = text;                   // امن در برابر XSS!
  li.addEventListener("click", () => {
    li.classList.toggle("done");           // کلیک روی کار = خط بخوره / انجام شده
  });

  list.appendChild(li);
  input.value = "";                        // خالی کردن کادر برای کار بعدی
});
```

---

## ✅ جمع‌بندی فصل

- **DOM** درخت صفحه وب است؛ با `querySelector` شکار کن، با `textContent` امن متن بذار (حواست به **XSS** توی `innerHTML` باشه!).
- ساخت و حذف پویا: `createElement` + `appendChild` و `remove()`.
- **Event Listener** (`addEventListener`): در فرم‌ها حتماً `e.preventDefault()` بزن تا صفحه رفرش نشود.
- تجربه **Vanilla JS** چشمت را به نحوه کارکرد واقعی React باز می‌کند.

## 📝 تمرین فصل ۶

1. صفحه‌ای با یک `<input>` و یک `<h2>` بساز: هر چی تایپ می‌شه همون لحظه توی `h2` نمایش داده شه (رویداد `input`).
2. دکمه‌ای بساز که با هر کلیک، عدد داخلش را یکی زیاد کند.
3. یک آرایه رنگ‌ها توی JS بساز و با `for...of` برای هر رنگ یک `<li>` با `style.background` همون رنگ بساز و بچسبون به لیست.
4. فرمی بساز که تا وقتی طول متن کمتر از ۳ حرف است، دکمه `submit` غیرفعال (`disabled = true`) بماند.
5. چالش: دکمه «تغییر تم» — با هر کلیک کلاس `dark` را روی `document.body` حالت `toggle` بزن و متن دکمه را بین `"☀️ روشن"` و `"🌙 تاریک"` عوض کن.

<details><summary>جواب‌های ۱، ۲ و ۵</summary>

```js
// ۱
const input = document.querySelector("#name-input");
const preview = document.querySelector("#preview");
input.addEventListener("input", (e) => {
  preview.textContent = e.target.value;
});

// ۲
let count = 0;
const btn = document.querySelector("#counter");
btn.addEventListener("click", () => {
  count++;
  btn.textContent = `کلیک‌ها: ${count}`;
});

// ۵
const themeBtn = document.querySelector("#theme-btn");
themeBtn.addEventListener("click", () => {
  const dark = document.body.classList.toggle("dark");
  themeBtn.textContent = dark ? "☀️ روشن" : "🌙 تاریک";
});
```
</details>

➡️ **فصل بعد:** مهم‌ترین و پُرسوال‌ترین فصل JavaScript در مصاحبه‌ها — دنیای **Async**، **Promise**، `async/await`، `fetch` و راز **Event Loop**!
