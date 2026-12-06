<div dir="rtl" align="right">

# מודול 6 – CSS Grid

[⬅ הקודם: Flexbox](../05-flexbox/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: עיצוב רספונסיבי ➡](../07-responsive/)

---

## 🎯 מטרות המודול

1. להבין מתי Grid ומתי Flex.
2. לבנות רשת עם `grid-template-columns`, `fr`, `repeat` ו-`gap`.
3. לגרום לפריט לתפוס כמה תאים.
4. לבנות פריסת אתר שלמה עם `grid-template-areas`.
5. לבנות גלריה רספונסיבית עם `auto-fit` + `minmax`.

> 🧭 **איך עובדים במודול הזה: מעתיקים, פותחים, משחקים.**
> כל נושא בנוי כך: 📖 הסבר קצר ← 🧪 **דוגמה להעתקה ולמשחק** – קובץ HTML שלם שמעתיקים כמו שהוא,
> עם הוראות צעד-אחר-צעד ← 🎮 טבלת **"עכשיו שחקו"**: שינוי אחד בכל פעם, שומרים (**Ctrl+S**), ורואים מה קרה.
> **לפני שמתחילים:** ודאו שיש לכם תיקייה בשם `css-playground` – כל הדוגמאות נשמרות בה.
>
> 🏗️ **הפרויקט המתמשך:** אחרי המודול בונים בכיתה את [שלב 13 – רשת התפריט והגלריה](../../00-class-project/steps/step-13-css-grid/) של אתר קפה עתיד.

## 🗂️ הנושאים והדוגמאות

| # | נושא | קובץ הדוגמה |
|---|------|--------------|
| 1 | `display: grid` ו-`fr` – טבלה של קופסאות | `m6-01-grid-fr.html` |
| 2 | `repeat()` ו-`gap` | `m6-02-repeat-gap.html` |
| 3 | פריט שתופס כמה תאים | `m6-03-span.html` |
| 4 | `grid-template-areas` – מציירים את הדף במילים | `m6-04-areas.html` |
| 5 | גלריה רספונסיבית בשורה אחת: `auto-fit` + `minmax` | `m6-05-auto-fit.html` |

---
---

## 1. `display: grid` ו-`fr` – טבלה של קופסאות

### 📖 ההסבר

**Flex = ממד אחד** (שורה **או** טור). **Grid = שני ממדים** (שורות **וגם** טורים) – כמו לוח שחמט או טבלת אקסל.

כותבים על האב כמה טורים רוצים, ומה הרוחב של כל אחד:

</div>

```css
.grid {
  display: grid;
  grid-template-columns: 200px 1fr 1fr;   /* 3 columns */
}
```

<div dir="rtl" align="right">

**`fr` = fraction = חלק.** "קח חלק מהמקום הפנוי".
`1fr 1fr 1fr` = שלושה טורים שווים. `1fr 2fr` = השני פי 2 מהראשון.
הפריטים פשוט ממלאים את התאים לפי הסדר, שורה אחרי שורה.

### 🧪 דוגמה להעתקה ולמשחק – `display: grid` ו-`fr` – טבלה של קופסאות

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m6-01-grid-fr.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** תשעה ריבועים ירוקים בטבלה של 3×3, כל הטורים באותו רוחב.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>grid and fr</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .grid {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;   /* <-- CHANGE ME */
    }

    .cell {
      background-color: hsl(160, 60%, 40%);
      color: white;
      font-size: 24px;
      padding: 20px;
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="grid">
    <div class="cell">1</div>
    <div class="cell">2</div>
    <div class="cell">3</div>
    <div class="cell">4</div>
    <div class="cell">5</div>
    <div class="cell">6</div>
    <div class="cell">7</div>
    <div class="cell">8</div>
    <div class="cell">9</div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | `1fr 1fr 1fr` → `1fr 1fr` | שני טורים – הפריטים מסתדרים מחדש לבד |
| 2 | `1fr 1fr 1fr` → `1fr 2fr 1fr` | הטור האמצעי רחב פי 2 |
| 3 | `1fr 1fr 1fr` → `200px 1fr 1fr` | טור ראשון קבוע ב-200px, השאר מתחלקים במה שנשאר |
| 4 | `1fr 1fr 1fr` → `1fr 1fr 1fr 1fr 1fr` | חמישה טורים, שתי שורות |
| 5 | **F12** → לחצו על התגית `grid` שליד האלמנט | הדפדפן מצייר את קווי הרשת עם מספרים |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 2. `repeat()` ו-`gap`

### 📖 ההסבר

במקום לכתוב `1fr 1fr 1fr 1fr` – כותבים `repeat(4, 1fr)`. ו-`gap` עושה רווח בין התאים, בדיוק כמו ב-Flex.

</div>

```css
.grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);  /* 4 equal columns */
  grid-template-rows: 100px 200px;        /* row heights (optional) */
  gap: 15px;                              /* space between cells */
}
```

<div dir="rtl" align="right">

### 🧪 דוגמה להעתקה ולמשחק – `repeat()` ו-`gap`

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m6-02-repeat-gap.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** תשעה ריבועים ב-3 טורים, עם רווחים לבנים ביניהם.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>repeat and gap</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);   /* <-- CHANGE the 3 */
      gap: 15px;                               /* <-- CHANGE ME */
    }

    .cell {
      background-color: hsl(160, 60%, 40%);
      color: white;
      font-size: 24px;
      padding: 20px;
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="grid">
    <div class="cell">1</div>
    <div class="cell">2</div>
    <div class="cell">3</div>
    <div class="cell">4</div>
    <div class="cell">5</div>
    <div class="cell">6</div>
    <div class="cell">7</div>
    <div class="cell">8</div>
    <div class="cell">9</div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | `repeat(3, 1fr)` → `repeat(4, 1fr)` | ארבעה טורים |
| 2 | `gap: 15px` → `gap: 0` | התאים צמודים |
| 3 | `gap: 15px` → `gap: 30px 5px` | רווח גדול בין שורות, קטן בין טורים |
| 4 | הוסיפו ל-`.grid`: `grid-template-rows: 60px 150px;` | השורה הראשונה נמוכה, השנייה גבוהה |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 3. פריט שתופס כמה תאים

### 📖 ההסבר

פריט יכול "להתפרס" על כמה טורים או שורות – כמו מיזוג תאים באקסל:

</div>

```css
.big  { grid-column: span 2; }   /* takes 2 columns */
.tall { grid-row: span 2; }      /* takes 2 rows    */
.full { grid-column: 1 / -1; }   /* from the first line to the last = full width */
```

<div dir="rtl" align="right">

🌍 **בעולם האמיתי:** גלריית תמונות שבה תמונה אחת גדולה, או אתר חדשות שבו הכתבה הראשית תופסת שני טורים.

### 🧪 דוגמה להעתקה ולמשחק – פריט שתופס כמה תאים

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m6-03-span.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** גלריה של 4 טורים: פריט 1 רחב (2 טורים), פריט 2 גבוה (2 שורות), ופס רחב בתחתית.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>span</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      grid-auto-rows: 100px;
      gap: 10px;
    }
    .cell { background-color: hsl(30, 80%, 55%); color: white; font-size: 22px; padding: 10px; border-radius: 8px; }

    .wide { grid-column: span 2; background-color: crimson; }      /* <-- CHANGE 2 */
    .tall { grid-row: span 2;    background-color: royalblue; }
    .full { grid-column: 1 / -1; background-color: #333333; }
  </style>
</head>
<body>
  <div class="grid">
    <div class="cell wide">1 - wide</div>
    <div class="cell tall">2 - tall</div>
    <div class="cell">3</div>
    <div class="cell">4</div>
    <div class="cell">5</div>
    <div class="cell">6</div>
    <div class="cell full">7 - full width</div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.wide`: `span 2` → `span 3` | פריט 1 תופס 3 טורים – השאר מסתדרים מחדש |
| 2 | ב-`.tall`: `span 2` → `span 3` | פריט 2 גבוה עוד יותר |
| 3 | ב-HTML: הוסיפו `wide` גם לפריט 5 | עוד פריט רחב |
| 4 | מחקו את `grid-column: 1 / -1;` | פריט 7 הופך לתא רגיל |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 4. `grid-template-areas` – מציירים את הדף במילים

### 📖 ההסבר

הדרך הכי ויזואלית לבנות פריסת אתר: **מציירים את הדף עם מילים**, וכל אלמנט מקבל שם.

</div>

```css
.page {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-areas:
    "header  header"
    "sidebar main"
    "footer  footer";
}
header { grid-area: header; }
aside  { grid-area: sidebar; }
main   { grid-area: main; }
footer { grid-area: footer; }
```

<div dir="rtl" align="right">

כל מחרוזת = שורה. כל מילה = תא. שם שחוזר פעמיים = האלמנט תופס את שני התאים.

### 🧪 דוגמה להעתקה ולמשחק – `grid-template-areas` – מציירים את הדף במילים

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m6-04-areas.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** פריסת אתר קלאסית: כותרת למעלה, תפריט צד משמאל, תוכן ראשי מימין, ופוטר למטה.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>grid areas</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: Arial, sans-serif; margin: 0; }

    .page {
      display: grid;
      grid-template-columns: 200px 1fr;
      grid-template-rows: auto 1fr auto;
      min-height: 100vh;
      gap: 10px;
      grid-template-areas:
        "header  header"
        "sidebar main"
        "footer  footer";
    }

    header { grid-area: header;  background-color: navy;      color: white; padding: 20px; }
    aside  { grid-area: sidebar; background-color: lightblue; padding: 20px; }
    main   { grid-area: main;    background-color: white;     padding: 20px; border: 1px solid #ddd; }
    footer { grid-area: footer;  background-color: #333333;   color: white; padding: 15px; }
  </style>
</head>
<body>
  <div class="page">
    <header>Header</header>
    <aside>Sidebar</aside>
    <main>Main content - this is where the article goes.</main>
    <footer>Footer</footer>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | בשורה האמצעית: `"sidebar main"` → `"main sidebar"`, ושנו את הטורים ל-`1fr 200px` | התפריט עובר לצד ימין – בלי לגעת ב-HTML |
| 2 | החזירו את השינוי הקודם. בשורה העליונה: `"header  header"` → `"sidebar header"` | התפריט נמתח עד למעלה, לצד הכותרת |
| 3 | בשורה התחתונה: `"footer  footer"` → `"sidebar footer"` | התפריט תופס את כל הגובה של הדף |
| 4 | `200px` → `300px` | תפריט צד רחב יותר |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 5. גלריה רספונסיבית בשורה אחת: `auto-fit` + `minmax`

### 📖 ההסבר

זו **השורה הכי שימושית ב-Grid**. היא בונה גלריה שמתאימה את עצמה לכל מסך – בלי אף Media Query:

</div>

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
}
```

<div dir="rtl" align="right">

**בתרגום לעברית:** "תכניס כמה טורים שנכנסים (`auto-fit`). כל טור – **לפחות** 200px, ו**לכל היותר** חלק שווה מהמקום (`minmax(200px, 1fr)`)."
מסך רחב → 5 טורים. טאבלט → 3. טלפון → 1. **לבד.**

### 🧪 דוגמה להעתקה ולמשחק – גלריה רספונסיבית בשורה אחת: `auto-fit` + `minmax`

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m6-05-auto-fit.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** גלריה של 8 תמונות. כשמכווצים את החלון מספר הטורים יורד לבד – עד טור אחד בטלפון.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>auto-fit gallery</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; background-color: #f4f4f4; }
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));   /* <-- CHANGE 200px */
      gap: 15px;
    }
    .gallery img {
      width: 100%;
      height: 150px;
      object-fit: cover;           /* fill the box without stretching */
      border-radius: 10px;
    }
  </style>
</head>
<body>
  <div class="gallery">
    <img src="https://picsum.photos/id/10/400/300" alt="photo 1">
    <img src="https://picsum.photos/id/20/400/300" alt="photo 2">
    <img src="https://picsum.photos/id/30/400/300" alt="photo 3">
    <img src="https://picsum.photos/id/40/400/300" alt="photo 4">
    <img src="https://picsum.photos/id/50/400/300" alt="photo 5">
    <img src="https://picsum.photos/id/60/400/300" alt="photo 6">
    <img src="https://picsum.photos/id/70/400/300" alt="photo 7">
    <img src="https://picsum.photos/id/80/400/300" alt="photo 8">
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | כווצו והרחיבו לאט את חלון הדפדפן | מספר הטורים משתנה לבד: 5, 4, 3, 2, 1 |
| 2 | `200px` → `120px` | תמונות קטנות – הרבה טורים |
| 3 | `200px` → `350px` | תמונות גדולות – מעט טורים |
| 4 | ב-`.gallery img`: `150px` → `250px` | תמונות גבוהות יותר |
| 5 | החליפו את המספרים אחרי `/id/` (0–1000) בתמונות אחרות | גלריה משלכם |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 🎯 שלושת הדברים שחייבים לזכור

1. Flex = שורה **או** טור. Grid = שורות **וגם** טורים.
2. `fr` = חלק מהמקום הפנוי. `repeat(3, 1fr)` = שלושה טורים שווים.
3. `repeat(auto-fit, minmax(200px, 1fr))` = גלריה רספונסיבית בלי Media Query.

---

## ✅ מה הלאה?

| שלב | איפה |
|------|------|
| 1️⃣ ודאו שעשיתם את **כל** הדוגמאות וכל שורה בטבלאות "עכשיו שחקו" | למעלה בדף הזה |
| 2️⃣ בנו בכיתה את שלב הפרויקט | [שלב 13 – רשת התפריט והגלריה](../../00-class-project/steps/step-13-css-grid/) |
| 3️⃣ תרגלו במשחק | [Grid Garden](https://cssgridgarden.com/#he) – בעברית |

[⬅ הקודם: Flexbox](../05-flexbox/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: עיצוב רספונסיבי ➡](../07-responsive/)

</div>
