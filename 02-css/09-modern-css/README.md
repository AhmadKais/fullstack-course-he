<div dir="rtl" align="right">

# מודול 9 – CSS מודרני

[⬅ הקודם: מעברים ואנימציות](../08-transitions-animations/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: JavaScript ➡](../../03-javascript/)

---

## 🎯 מטרות המודול

1. להגדיר ולהשתמש במשתני CSS.
2. לחשב גדלים עם `calc`, `min`, `max` ו-`clamp`.
3. לבנות מצב כהה – אוטומטי ובכפתור.
4. לארגן קובץ CSS ולתת שמות מחלקות בשיטת BEM.

> 🧭 **איך עובדים במודול הזה: מעתיקים, פותחים, משחקים.**
> כל נושא בנוי כך: 📖 הסבר קצר ← 🧪 **דוגמה להעתקה ולמשחק** – קובץ HTML שלם שמעתיקים כמו שהוא,
> עם הוראות צעד-אחר-צעד ← 🎮 טבלת **"עכשיו שחקו"**: שינוי אחד בכל פעם, שומרים (**Ctrl+S**), ורואים מה קרה.
> **לפני שמתחילים:** ודאו שיש לכם תיקייה בשם `css-playground` – כל הדוגמאות נשמרות בה.
>
> 🏗️ **הפרויקט המתמשך:** אחרי המודול בונים בכיתה את [שלב 16 – משתנים ומצב כהה](../../00-class-project/steps/step-16-css-modern/) של אתר קפה עתיד.

## 🗂️ הנושאים והדוגמאות

| # | נושא | קובץ הדוגמה |
|---|------|--------------|
| 1 | משתני CSS – מגדירים פעם אחת, משתמשים בכל מקום | `m9-01-variables.html` |
| 2 | `calc()`, `min()`, `max()`, `clamp()` – חישובים ב-CSS | `m9-02-clamp.html` |
| 3 | מצב כהה – אוטומטי וגם בכפתור | `m9-03-dark-mode.html` |
| 4 | סדר בקוד: מבנה קובץ ושמות מחלקות (BEM) | `m9-04-bem.html` |

---
---

## 1. משתני CSS – מגדירים פעם אחת, משתמשים בכל מקום

### 📖 ההסבר

**משתנה = קופסה עם שם שמחזיקה ערך.** כותבים את הצבע פעם אחת, ומשתמשים בשם שלו בכל מקום.

</div>

```css
:root {                         /* :root = the whole page */
  --brand: #e63946;             /* define: two dashes + a name */
  --radius: 10px;
}
.btn  { background-color: var(--brand); border-radius: var(--radius); }   /* use: var() */
.link { color: var(--brand); }
```

<div dir="rtl" align="right">

רוצים להחליף את צבע המותג? **שורה אחת.** כל המקומות שמשתמשים ב-`var(--brand)` מתעדכנים.

💡 משתנה יכול להיות כל ערך: צבע, גודל, גופן, צל, זמן אנימציה.

### 🧪 דוגמה להעתקה ולמשחק – משתני CSS – מגדירים פעם אחת, משתמשים בכל מקום

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m9-01-variables.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** כרטיס עם כותרת, קישור, תגית וכפתור – כולם באותו אדום של המותג ובאותן פינות מעוגלות.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>css variables</title>
  <style>
    :root {
      --brand: #e63946;          /* <-- CHANGE ME */
      --radius: 10px;            /* <-- CHANGE ME */
      --space: 20px;
      --font: Arial, sans-serif;
    }

    body  { font-family: var(--font); padding: var(--space); }
    .card { border: 3px solid var(--brand); border-radius: var(--radius); padding: var(--space); max-width: 350px; }
    h2    { color: var(--brand); }
    a     { color: var(--brand); }
    .tag  { background-color: var(--brand); color: white; padding: 3px 10px; border-radius: var(--radius); }
    .btn  { background-color: var(--brand); color: white; border: none; padding: 10px 20px; border-radius: var(--radius); margin-top: 10px; }
  </style>
</head>
<body>
  <div class="card">
    <span class="tag">NEW</span>
    <h2>Summer Sale</h2>
    <p>Everything is 30% off. <a href="#">Read more</a></p>
    <button class="btn">Shop now</button>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`:root`: `--brand: #e63946` → `--brand: #2a9d8f` | **חמישה** דברים החליפו צבע משורה אחת |
| 2 | `--radius: 10px` → `--radius: 0`, ואז `30px` | כל הפינות בדף משתנות יחד |
| 3 | `--space: 20px` → `--space: 40px` | כל הרווחים גדלים |
| 4 | `--font: Arial, sans-serif` → `--font: Georgia, serif` | כל הדף בגופן אחר |
| 5 | הוסיפו משתנה `--text: #333333;` והשתמשו בו ב-`p { color: var(--text); }` | יצרתם משתנה משלכם |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 2. `calc()`, `min()`, `max()`, `clamp()` – חישובים ב-CSS

### 📖 ההסבר

CSS יודע לחשב!

</div>

```css
width: calc(100% - 40px);            /* full width minus 40 */
width: min(600px, 90%);              /* the SMALLER of the two */
font-size: clamp(1.5rem, 5vw, 4rem); /* MIN, preferred, MAX */
```

<div dir="rtl" align="right">

**`clamp` = "מלקחיים":** "תהיה `5vw` (גדל עם המסך) – אבל **לא פחות** מ-`1.5rem` ו**לא יותר** מ-`4rem`".
כותרת אחת שמתאימה את עצמה לכל מסך – **בלי Media Query**.

### 🧪 דוגמה להעתקה ולמשחק – `calc()`, `min()`, `max()`, `clamp()` – חישובים ב-CSS

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m9-02-clamp.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** כותרת גדולה שגדלה וקטנה עם החלון (אבל לא יותר מדי), ומתחתיה קופסה ממורכזת שאף פעם לא רחבה מ-600px.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>clamp</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }

    h1 {
      font-size: clamp(1.5rem, 6vw, 4rem);    /* <-- CHANGE ME */
      color: navy;
    }

    .box {
      width: min(600px, 90%);                 /* never wider than 600, never more than 90% */
      margin: 0 auto;
      background-color: lightyellow;
      padding: 20px;
    }

    .bar {
      width: calc(100% - 100px);              /* full width minus 100px */
      height: 20px;
      background-color: seagreen;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <h1>I grow and shrink with the screen</h1>
  <div class="box">I am at most 600px wide, and always centered.</div>
  <div class="bar"></div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | גררו את רוחב החלון מרחב לצר | הכותרת קטנה בהדרגה – עד גבול מסוים, ואז נעצרת |
| 2 | `clamp(1.5rem, 6vw, 4rem)` → `clamp(1rem, 10vw, 8rem)` | טווח גדול יותר – כותרת ענקית במסך רחב |
| 3 | ב-`.box`: `min(600px, 90%)` → `min(300px, 90%)` | קופסה צרה יותר |
| 4 | ב-`.bar`: `100px` → `300px` | הפס הירוק קצר ב-300 מהרוחב המלא |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 3. מצב כהה – אוטומטי וגם בכפתור

### 📖 ההסבר

עם משתנים, מצב כהה הוא פשוט **סט ערכים אחר** לאותם משתנים.

**1. אוטומטי – לפי הגדרות המחשב של הגולש:**

</div>

```css
:root { --bg: white; --text: #222; }

@media (prefers-color-scheme: dark) {
  :root { --bg: #121212; --text: #eee; }
}
```

<div dir="rtl" align="right">

**2. בכפתור – מחלקה על ה-`<body>`:** (שורה אחת של JavaScript – ללמוד בחלק הבא, כאן רק מעתיקים)

</div>

```css
body.dark { --bg: #121212; --text: #eee; }
```

<div dir="rtl" align="right">

### 🧪 דוגמה להעתקה ולמשחק – מצב כהה – אוטומטי וגם בכפתור

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m9-03-dark-mode.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** דף בהיר עם כרטיס וכפתור "🌙 Dark mode". לוחצים – כל הדף עובר למצב כהה, לוחצים שוב – חוזר.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>dark mode</title>
  <style>
    :root {
      --bg: #ffffff;
      --text: #222222;
      --card: #f1f3f5;
      --brand: #3b5bdb;
    }

    /* the dark set - same names, different values */
    body.dark {
      --bg: #121212;
      --text: #eeeeee;
      --card: #1e1e1e;
      --brand: #91a7ff;
    }

    body {
      font-family: Arial, sans-serif;
      padding: 30px;
      background-color: var(--bg);
      color: var(--text);
      transition: background-color 0.4s, color 0.4s;
    }
    .card { background-color: var(--card); padding: 20px; border-radius: 10px; margin: 20px 0; }
    h1    { color: var(--brand); }
    button {
      background-color: var(--brand);
      color: var(--bg);
      border: none;
      padding: 10px 20px;
      border-radius: 8px;
      font-size: 16px;
    }
  </style>
</head>
<body>
  <button onclick="document.body.classList.toggle('dark')">🌙 Dark mode</button>
  <h1>My Blog</h1>
  <div class="card">
    <h2>First post</h2>
    <p>Dark mode is just a second set of values for the same variables.</p>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | לחצו על הכפתור כמה פעמים | הדף עובר בין בהיר לכהה, עם מעבר חלק |
| 2 | ב-`body.dark`: `--brand: #91a7ff` → `--brand: gold` | במצב כהה הכותרת והכפתור זהובים |
| 3 | ב-`body.dark`: `--bg: #121212` → `--bg: #001b2e` | מצב "לילה כחול" במקום שחור |
| 4 | הוסיפו בסוף ה-`<style>`: `@media (prefers-color-scheme: dark) { :root { --bg: #121212; --text: #eeeeee; --card: #1e1e1e; } }` | אם המחשב שלכם במצב כהה – הדף נפתח כהה לבד |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 4. סדר בקוד: מבנה קובץ ושמות מחלקות (BEM)

### 📖 ההסבר

כשהאתר גדל, CSS הופך לבלגן. שני הרגלים שמצילים:

**1. סדר קבוע בקובץ:**

</div>

```css
/* 1. VARIABLES   :root { ... }       */
/* 2. RESET       *, body { ... }     */
/* 3. LAYOUT      header, main, footer */
/* 4. COMPONENTS  .card, .btn ...     */
/* 5. UTILITIES   .text-center ...    */
/* 6. MEDIA       @media ...          */
```

<div dir="rtl" align="right">

**2. שמות מחלקות בשיטת BEM** – Block, Element, Modifier:

| חלק | כתיב | דוגמה | משמעות |
|------|-------|--------|---------|
| **B**lock | `.card` | `.card` | הרכיב עצמו |
| **E**lement | `__` (שני קווים תחתונים) | `.card__title` | חלק **בתוך** הרכיב |
| **M**odifier | `--` (שני מקפים) | `.card--featured` | **גרסה** של הרכיב |

היתרון: רואים את השם `.card__price` ויודעים מיד – זה המחיר שבתוך כרטיס. ואין התנגשויות ספציפיות – כל סלקטור הוא מחלקה אחת.

### 🧪 דוגמה להעתקה ולמשחק – סדר בקוד: מבנה קובץ ושמות מחלקות (BEM)

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m9-04-bem.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שני כרטיסים: רגיל, ו-featured עם מסגרת זהב וכפתור זהוב. כל הקוד מסודר לפי 6 החלקים.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BEM</title>
  <style>
    /* ===== 1. VARIABLES ===== */
    :root { --brand: #3b5bdb; --gold: #f59f00; --radius: 10px; }

    /* ===== 2. RESET ===== */
    * { box-sizing: border-box; }
    body { font-family: Arial, sans-serif; padding: 30px; background-color: #f1f3f5; }

    /* ===== 3. LAYOUT ===== */
    .cards { display: flex; gap: 20px; flex-wrap: wrap; }

    /* ===== 4. COMPONENTS ===== */
    .card { background-color: white; padding: 20px; border-radius: var(--radius); width: 220px; border: 3px solid transparent; }
    .card__title  { margin: 0 0 10px; }
    .card__price  { font-size: 24px; color: var(--brand); }
    .card__button { background-color: var(--brand); color: white; border: none; padding: 8px 16px; border-radius: var(--radius); }

    .card--featured { border-color: var(--gold); }
    .card--featured .card__button { background-color: var(--gold); }

    /* ===== 5. UTILITIES ===== */
    .text-center { text-align: center; }

    /* ===== 6. MEDIA ===== */
    @media (max-width: 500px) { .card { width: 100%; } }
  </style>
</head>
<body>
  <div class="cards">
    <div class="card">
      <h3 class="card__title">Basic</h3>
      <p class="card__price">$10</p>
      <button class="card__button">Choose</button>
    </div>
    <div class="card card--featured text-center">
      <h3 class="card__title">Pro</h3>
      <p class="card__price">$25</p>
      <button class="card__button">Choose</button>
    </div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | הוסיפו `card--featured` לכרטיס הראשון | גם הוא מקבל מסגרת זהב |
| 2 | בסוף חלק 4 (COMPONENTS) כתבו modifier חדש: `.card--dark { background-color: #222; color: white; }` והוסיפו לכרטיס | גרסה כהה של אותו רכיב |
| 3 | הוסיפו element חדש: `<p class="card__note">Best value!</p>` וכלל `.card__note { color: seagreen; }` | חלק חדש בכרטיס, עם שם ברור |
| 4 | הוסיפו כרטיס שלישי – **רק ב-HTML** | הוא נראה מושלם – כי הרכיב כבר מוכן |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 🎯 שלושת הדברים שחייבים לזכור

1. כל צבע / גודל שחוזר → משתנה ב-`:root`.
2. `clamp(min, preferred, max)` = גודל רספונסיבי בלי Media Query.
3. מצב כהה = אותם משתנים, ערכים אחרים.

---

## ✅ מה הלאה?

| שלב | איפה |
|------|------|
| 1️⃣ ודאו שעשיתם את **כל** הדוגמאות וכל שורה בטבלאות "עכשיו שחקו" | למעלה בדף הזה |
| 2️⃣ בנו בכיתה את שלב הפרויקט | [שלב 16 – משתנים ומצב כהה](../../00-class-project/steps/step-16-css-modern/) |
| 3️⃣ ראו את כל מה שלמדתם באתר אחד | [☕ האתר המוגמר](../../00-class-project/final/) |

[⬅ הקודם: מעברים ואנימציות](../08-transitions-animations/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: JavaScript ➡](../../03-javascript/)

</div>
