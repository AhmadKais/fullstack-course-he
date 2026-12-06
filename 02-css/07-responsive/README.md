<div dir="rtl" align="right">

# מודול 7 – עיצוב רספונסיבי

[⬅ הקודם: CSS Grid](../06-grid/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: מעברים ואנימציות ➡](../08-transitions-animations/)

---

## 🎯 מטרות המודול

1. להוסיף את תגית ה-viewport ולהבין למה היא חובה.
2. להשתמש ביחידות יחסיות: `%`, `vw`, `vh`, `rem`.
3. לכתוב Media Queries עם `min-width`.
4. לבנות דף בגישת Mobile First.
5. לגרום לתמונות להתנהג יפה בכל מסך.
6. לבדוק תצוגת טלפון בכלי הפיתוח.

> 🧭 **איך עובדים במודול הזה: מעתיקים, פותחים, משחקים.**
> כל נושא בנוי כך: 📖 הסבר קצר ← 🧪 **דוגמה להעתקה ולמשחק** – קובץ HTML שלם שמעתיקים כמו שהוא,
> עם הוראות צעד-אחר-צעד ← 🎮 טבלת **"עכשיו שחקו"**: שינוי אחד בכל פעם, שומרים (**Ctrl+S**), ורואים מה קרה.
> **לפני שמתחילים:** ודאו שיש לכם תיקייה בשם `css-playground` – כל הדוגמאות נשמרות בה.
>
> 🏗️ **הפרויקט המתמשך:** אחרי המודול בונים בכיתה את [שלב 14 – האתר בטלפון](../../00-class-project/steps/step-14-css-responsive/) של אתר קפה עתיד.

## 🗂️ הנושאים והדוגמאות

| # | נושא | קובץ הדוגמה |
|---|------|--------------|
| 1 | תגית ה-viewport ויחידות יחסיות | `m7-01-viewport-units.html` |
| 2 | Media Queries – CSS שעובד רק במסכים מסוימים | `m7-02-media-queries.html` |
| 3 | Mobile First – מתחילים מהטלפון | `m7-03-mobile-first.html` |
| 4 | תמונות שלא בורחות מהמסך | `m7-04-images.html` |

---
---

## 1. תגית ה-viewport ויחידות יחסיות

### 📖 ההסבר

**שלב 0 – בלי זה שום דבר לא עובד בטלפון.** השורה הזו חייבת להיות ב-`<head>` של **כל** דף:

</div>

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

<div dir="rtl" align="right">

בלעדיה הטלפון "מעמיד פנים" שהוא מסך מחשב ברוחב 980px ומקטין הכול – טקסט זעיר.

**יחידות יחסיות** – גדלים שמשתנים לפי המסך:

| יחידה | ביחס ל... | דוגמה |
|--------|-----------|--------|
| `%` | האב | `width: 50%` = חצי מהאב |
| `vw` | רוחב המסך | `100vw` = כל הרוחב |
| `vh` | גובה המסך | `100vh` = כל הגובה |
| `rem` | גודל הגופן של הדף (בד״כ 16px) | `2rem` = 32px |
| `px` | קבוע – לא משתנה | `300px` תמיד 300 |

> 📱 **איך בודקים "בטלפון" בלי טלפון:** בדפדפן לחצו **F12** ואז **Ctrl+Shift+M** (או על אייקון הטלפון-טאבלט בפינה).
> למעלה תופיע שורה לבחירת מכשיר (iPhone, Galaxy...) או לגרירת הרוחב. לחזרה – שוב **Ctrl+Shift+M**.

### 🧪 דוגמה להעתקה ולמשחק – תגית ה-viewport ויחידות יחסיות

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m7-01-viewport-units.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** מסך פתיחה בגובה כל המסך עם כותרת, ומתחתיו שתי קופסאות: אחת ברוחב קבוע 500px ואחת ברוחב 80%.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>viewport and units</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: Arial, sans-serif; margin: 0; }

    .hero {
      height: 100vh;                     /* full screen height */
      background-color: navy;
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 3rem;                   /* 3 x 16 = 48px */
    }

    .fixed    { width: 500px; background-color: salmon;     padding: 20px; margin: 20px 0; }
    .relative { width: 80%;   background-color: lightgreen; padding: 20px; margin: 20px auto; }
  </style>
</head>
<body>
  <div class="hero">Hello!</div>
  <div class="fixed">I am 500px. On a phone I overflow the screen.</div>
  <div class="relative">I am 80%. I always fit.</div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | פתחו מצב טלפון (**F12** ואז **Ctrl+Shift+M**) ובחרו iPhone | הקופסה הסלמון יוצאת מהמסך, הירוקה תמיד נכנסת |
| 2 | ב-`.hero`: `100vh` → `50vh` | מסך הפתיחה תופס חצי מסך |
| 3 | ב-`.hero`: `3rem` → `10vw` | הכותרת גדלה וקטנה ביחד עם רוחב החלון |
| 4 | מחקו את שורת ה-`<meta name="viewport"...>` ובדקו במצב טלפון | הכול מוקטן וזעיר. החזירו! |
| 5 | ב-`.fixed`: `width: 500px` → `max-width: 500px` | עכשיו גם היא נכנסת בטלפון – לכל היותר 500 |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 2. Media Queries – CSS שעובד רק במסכים מסוימים

### 📖 ההסבר

**Media Query = "אם" של CSS.** "**אם** המסך רחב מ-768px – תפעיל את הכללים האלה".

</div>

```css
/* normal rules - always */
body { background-color: white; }

/* ONLY when the screen is at least 768px wide */
@media (min-width: 768px) {
  body { background-color: lightblue; }
}
```

<div dir="rtl" align="right">

**נקודות שבירה (breakpoints) נפוצות:**

| שם | מ- |
|-----|-----|
| טלפון | 0 |
| טאבלט | `min-width: 768px` |
| מחשב | `min-width: 1024px` |

> 📱 **איך בודקים "בטלפון" בלי טלפון:** בדפדפן לחצו **F12** ואז **Ctrl+Shift+M** (או על אייקון הטלפון-טאבלט בפינה).
> למעלה תופיע שורה לבחירת מכשיר (iPhone, Galaxy...) או לגרירת הרוחב. לחזרה – שוב **Ctrl+Shift+M**.

### 🧪 דוגמה להעתקה ולמשחק – Media Queries – CSS שעובד רק במסכים מסוימים

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m7-02-media-queries.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** דף שמשנה צבע רקע וכיתוב לפי רוחב המסך: ורוד = טלפון, צהוב = טאבלט, תכלת = מחשב.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>media queries</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; font-size: 22px; }

    .label::after { content: "PHONE"; }
    body { background-color: pink; }

    /* TABLET and up */
    @media (min-width: 768px) {
      body { background-color: lightyellow; }
      .label::after { content: "TABLET"; }
    }

    /* DESKTOP and up */
    @media (min-width: 1024px) {
      body { background-color: lightblue; }
      .label::after { content: "DESKTOP"; }
    }
  </style>
</head>
<body>
  <h1>Resize the window!</h1>
  <p class="label">You are on a: </p>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | גררו את קצה החלון לאט מרחב לצר (או במצב טלפון – גררו את הרוחב) | הצבע והמילה מתחלפים ב-1024 וב-768 |
| 2 | `768px` → `500px` | "TABLET" מופיע כבר ממסך צר יותר |
| 3 | הוסיפו לתוך ה-media של DESKTOP: `h1 { font-size: 60px; }` | במחשב הכותרת ענקית, בטלפון רגילה |
| 4 | הוסיפו media שלישי: `@media (min-width: 1400px) { body { background-color: lightgreen; } }` | מסך רחב מאוד = ירוק |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 3. Mobile First – מתחילים מהטלפון

### 📖 ההסבר

**Mobile First = כותבים קודם את העיצוב לטלפון** (טור אחד, פשוט), ואז **מוסיפים** עם `min-width` למסכים גדולים.

למה? כי רוב הגולשים בטלפון, וכי קל יותר **להוסיף** טורים מאשר להוריד.

</div>

```css
/* 1. PHONE (default): one column */
.cards { display: grid; grid-template-columns: 1fr; gap: 15px; }

/* 2. TABLET: two columns */
@media (min-width: 768px)  { .cards { grid-template-columns: 1fr 1fr; } }

/* 3. DESKTOP: four columns */
@media (min-width: 1024px) { .cards { grid-template-columns: repeat(4, 1fr); } }
```

<div dir="rtl" align="right">

> 📱 **איך בודקים "בטלפון" בלי טלפון:** בדפדפן לחצו **F12** ואז **Ctrl+Shift+M** (או על אייקון הטלפון-טאבלט בפינה).
> למעלה תופיע שורה לבחירת מכשיר (iPhone, Galaxy...) או לגרירת הרוחב. לחזרה – שוב **Ctrl+Shift+M**.

### 🧪 דוגמה להעתקה ולמשחק – Mobile First – מתחילים מהטלפון

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m7-03-mobile-first.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** כרטיסי מוצרים: בטלפון טור אחד, בטאבלט שניים, במחשב ארבעה. התפריט בטלפון בטור, ובמחשב בשורה.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>mobile first</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: Arial, sans-serif; margin: 0; background-color: #f4f4f4; }

    /* ===== 1. PHONE first (no media query) ===== */
    nav { background-color: #222222; padding: 10px; }
    nav a { display: block; color: white; padding: 10px; text-decoration: none; }

    .cards { display: grid; grid-template-columns: 1fr; gap: 15px; padding: 15px; }
    .card  { background-color: white; padding: 20px; border-radius: 10px; }

    /* ===== 2. TABLET ===== */
    @media (min-width: 768px) {
      nav { display: flex; gap: 10px; }
      .cards { grid-template-columns: 1fr 1fr; }
    }

    /* ===== 3. DESKTOP ===== */
    @media (min-width: 1024px) {
      .cards { grid-template-columns: repeat(4, 1fr); padding: 30px; }
    }
  </style>
</head>
<body>
  <nav>
    <a href="#">Home</a>
    <a href="#">Shop</a>
    <a href="#">Contact</a>
  </nav>
  <div class="cards">
    <div class="card">Product 1</div>
    <div class="card">Product 2</div>
    <div class="card">Product 3</div>
    <div class="card">Product 4</div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | עברו בין iPhone, iPad ו-"Responsive" רחב במצב טלפון | 1 → 2 → 4 טורים, והתפריט עובר מטור לשורה |
| 2 | ב-media של DESKTOP: `repeat(4, 1fr)` → `repeat(3, 1fr)` | במחשב 3 טורים |
| 3 | הוסיפו בחלק של הטלפון: `.card { font-size: 20px; }` ובמחשב: `.card { font-size: 16px; }` | טקסט גדול בטלפון, רגיל במחשב |
| 4 | הוסיפו עוד 4 כרטיסים | הם מסתדרים נכון בכל מסך |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 4. תמונות שלא בורחות מהמסך

### 📖 ההסבר

תמונה ברוחב 1200px בטלפון של 375px = גלילה הצידה ודף שבור. **הפתרון – שורה אחת לכל פרויקט:**

</div>

```css
img {
  max-width: 100%;   /* never wider than the parent */
  height: auto;      /* keep the proportions */
}
```

<div dir="rtl" align="right">

ולתמונה שצריכה למלא קופסה בגודל קבוע (כרטיס, תמונת פרופיל) בלי להימתח – `object-fit: cover`:

</div>

```css
.thumb { width: 100%; height: 200px; object-fit: cover; }
```

<div dir="rtl" align="right">

> 📱 **איך בודקים "בטלפון" בלי טלפון:** בדפדפן לחצו **F12** ואז **Ctrl+Shift+M** (או על אייקון הטלפון-טאבלט בפינה).
> למעלה תופיע שורה לבחירת מכשיר (iPhone, Galaxy...) או לגרירת הרוחב. לחזרה – שוב **Ctrl+Shift+M**.

### 🧪 דוגמה להעתקה ולמשחק – תמונות שלא בורחות מהמסך

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m7-04-images.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** תמונה גדולה שמתכווצת עם החלון, ומתחתיה שלוש תמונות באותו גובה: מעוותת, cover, contain.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>responsive images</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }

    .big {
      max-width: 100%;          /* <-- try deleting me */
      height: auto;
    }

    .row { display: flex; gap: 10px; }
    .row img { width: 33%; height: 150px; border: 2px solid #333333; }
    .stretch { }                       /* default: stretched / squished */
    .cover   { object-fit: cover; }    /* fills, cuts the edges */
    .contain { object-fit: contain; }  /* whole image, empty space around */
  </style>
</head>
<body>
  <img class="big" src="https://picsum.photos/id/1018/1200/500" alt="mountains">

  <div class="row">
    <img class="stretch" src="https://picsum.photos/id/237/400/600" alt="dog">
    <img class="cover"   src="https://picsum.photos/id/237/400/600" alt="dog">
    <img class="contain" src="https://picsum.photos/id/237/400/600" alt="dog">
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | כווצו את החלון | התמונה הגדולה מתכווצת יחד איתו |
| 2 | ב-`.big`: מחקו את `max-width: 100%;` | בחלון צר התמונה בורחת ומופיע פס גלילה לרוחב. החזירו |
| 3 | השוו את שלוש תמונות הכלב | הראשונה מעוותת, השנייה חתוכה אבל יפה, השלישית שלמה עם שוליים |
| 4 | ב-`.row img`: `150px` → `300px` | ההבדל בין cover ל-contain בולט יותר |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 🎯 שלושת הדברים שחייבים לזכור

1. תגית `viewport` בכל דף – בלי זה כלום לא עובד.
2. Mobile First: קודם טלפון בלי media, ואז `@media (min-width: ...)`.
3. `img { max-width: 100%; height: auto; }` – תמיד.

---

## ✅ מה הלאה?

| שלב | איפה |
|------|------|
| 1️⃣ ודאו שעשיתם את **כל** הדוגמאות וכל שורה בטבלאות "עכשיו שחקו" | למעלה בדף הזה |
| 2️⃣ בנו בכיתה את שלב הפרויקט | [שלב 14 – האתר בטלפון](../../00-class-project/steps/step-14-css-responsive/) |

[⬅ הקודם: CSS Grid](../06-grid/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: מעברים ואנימציות ➡](../08-transitions-animations/)

</div>
