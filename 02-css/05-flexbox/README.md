<div dir="rtl" align="right">

# מודול 5 – Flexbox

[⬅ הקודם: Display ומיקום](../04-display-position/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: CSS Grid ➡](../06-grid/)

---

## 🎯 מטרות המודול

1. להפעיל Flex ולהבין ציר ראשי וציר משני.
2. לשנות כיוון עם `flex-direction`.
3. לפזר ולישר עם `justify-content` ו-`align-items`.
4. למרכז כל דבר – אופקית ואנכית.
5. להשתמש ב-`gap`, `flex-wrap` ו-`flex: 1`.
6. לבנות סרגל ניווט ושורת כרטיסים.

> 🧭 **איך עובדים במודול הזה: מעתיקים, פותחים, משחקים.**
> כל נושא בנוי כך: 📖 הסבר קצר ← 🧪 **דוגמה להעתקה ולמשחק** – קובץ HTML שלם שמעתיקים כמו שהוא,
> עם הוראות צעד-אחר-צעד ← 🎮 טבלת **"עכשיו שחקו"**: שינוי אחד בכל פעם, שומרים (**Ctrl+S**), ורואים מה קרה.
> **לפני שמתחילים:** ודאו שיש לכם תיקייה בשם `css-playground` – כל הדוגמאות נשמרות בה.
>
> 🏗️ **הפרויקט המתמשך:** אחרי המודול בונים בכיתה את [שלב 12 – סרגל ניווט ופוטר ב-Flex](../../00-class-project/steps/step-12-css-flexbox/) של אתר קפה עתיד.

## 🗂️ הנושאים והדוגמאות

| # | נושא | קובץ הדוגמה |
|---|------|--------------|
| 1 | `display: flex` – הקופסאות עומדות בשורה | `m5-01-display-flex.html` |
| 2 | `flex-direction` – שורה או טור | `m5-02-direction.html` |
| 3 | `justify-content` – פיזור על הציר הראשי | `m5-03-justify.html` |
| 4 | `align-items` – יישור על הציר המשני (ומרכוז מושלם) | `m5-04-align.html` |
| 5 | `gap` ו-`flex-wrap` – רווחים וירידת שורה | `m5-05-gap-wrap.html` |
| 6 | `flex: 1` – מי גדל כדי למלא את המקום | `m5-06-flex-grow.html` |
| 7 | פריסות אמיתיות: סרגל ניווט וכרטיסים | `m5-07-layouts.html` |

---
---

## 1. `display: flex` – הקופסאות עומדות בשורה

### 📖 ההסבר

Flexbox הוא כלי לסידור דברים **בשורה או בטור** – ולישר אותם בקלות.

**שני תפקידים – תמיד:**
- **ה-container (האב)** – מקבל `display: flex`. הוא "המנהל" שמסדר.
- **ה-items (הילדים הישירים)** – מסתדרים לפי ההוראות של האב.

</div>

```css
.container { display: flex; }   /* ONE line - and all children stand in a row */
```

<div dir="rtl" align="right">

**שני צירים:**
- **ציר ראשי (main axis)** – הכיוון שבו הפריטים עומדים. ברירת מחדל: **שורה** →
- **ציר משני (cross axis)** – הכיוון השני, בניצב. ברירת מחדל: למעלה-למטה ↓

💡 כמעט כל מאפייני ה-Flex שנלמד שואלים שאלה אחת: **על איזה ציר?**

### 🧪 דוגמה להעתקה ולמשחק – `display: flex` – הקופסאות עומדות בשורה

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m5-01-display-flex.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שלוש קופסאות כחולות **אחת ליד השנייה** בתוך מסגרת אפורה מקווקוות.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>display flex</title>
  <style>
    .container {
      display: flex;
      background-color: #eeeeee;
      border: 3px dashed gray;
      padding: 10px;
      min-height: 200px;
    }
    .item {
      background-color: royalblue;
      color: white;
      font-size: 24px;
      padding: 20px;
      margin: 5px;
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="item">1</div>
    <div class="item">2</div>
    <div class="item">3</div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.container`: מחקו את `display: flex;` | הקופסאות חוזרות להיות אחת מתחת לשנייה (block רגיל). החזירו |
| 2 | ב-HTML: הוסיפו עוד 3 פריטים (`<div class="item">4</div>`...) | כולם נדחסים באותה שורה |
| 3 | שימו בפריט 2 טקסט ארוך: `2 - I have much more text` | הוא רחב יותר – כל פריט רחב כמו התוכן שלו |
| 4 | **F12** → לחצו על התגית `flex` הקטנה שליד ה-container ב-Elements | הדפדפן מצייר את הפריטים – כלי מצוין לדיבאג Flex |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 2. `flex-direction` – שורה או טור

### 📖 ההסבר

`flex-direction` קובע **לאן הולך הציר הראשי**:

| ערך | כיוון |
|------|--------|
| `row` | שורה (ברירת המחדל) |
| `column` | טור – אחד מתחת לשני |
| `row-reverse` | שורה הפוכה |
| `column-reverse` | טור הפוך |

⚠️ **הכי חשוב להבין:** כשמשנים ל-`column`, **הצירים מתחלפים**. עכשיו הציר הראשי הוא למעלה-למטה.

</div>

```css
.container { display: flex; flex-direction: column; }
```

<div dir="rtl" align="right">

### 🧪 דוגמה להעתקה ולמשחק – `flex-direction` – שורה או טור

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m5-02-direction.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שלוש קופסאות כחולות בשורה. (אחרי השינוי הראשון – בטור.)

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>flex-direction</title>
  <style>
    .container {
      display: flex;
      background-color: #eeeeee;
      border: 3px dashed gray;
      padding: 10px;
      min-height: 200px;
    }
    .item {
      background-color: royalblue;
      color: white;
      font-size: 24px;
      padding: 20px;
      margin: 5px;
    }

    .container { flex-direction: row; }   /* <-- CHANGE ME: column / row-reverse / column-reverse */
  </style>
</head>
<body>
  <div class="container">
    <div class="item">1</div>
    <div class="item">2</div>
    <div class="item">3</div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | `row` → `column` | הקופסאות אחת מתחת לשנייה – ומתמתחות לכל הרוחב |
| 2 | `row` → `row-reverse` | 3 · 2 · 1 – הסדר מתהפך בלי לגעת ב-HTML |
| 3 | `row` → `column-reverse` | טור הפוך: 3 למעלה |
| 4 | הוסיפו `<html dir="rtl">` (שנו את `<html lang="en">` ל-`<html lang="he" dir="rtl">`) עם `row` | בעברית `row` מתחיל **מימין**! ה-Flex מכבד את כיוון הקריאה |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 3. `justify-content` – פיזור על הציר הראשי

### 📖 ההסבר

`justify-content` מחליט **איפה הפריטים עומדים לאורך הציר הראשי**, ומה עושים עם המקום הפנוי.

</div>

```css
justify-content: flex-start;     /* all at the start (default) */
justify-content: center;         /* all in the middle          */
justify-content: flex-end;       /* all at the end             */
justify-content: space-between;  /* first and last at the edges, equal gaps between */
justify-content: space-around;   /* equal space around each item */
justify-content: space-evenly;   /* all gaps exactly equal       */
```

<div dir="rtl" align="right">

💡 **`space-between` הוא הכוכב:** לוגו בצד אחד, תפריט בצד השני – כל סרגל ניווט באינטרנט.

### 🧪 דוגמה להעתקה ולמשחק – `justify-content` – פיזור על הציר הראשי

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m5-03-justify.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שלוש קופסאות **באמצע** השורה.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>justify-content</title>
  <style>
    .container {
      display: flex;
      background-color: #eeeeee;
      border: 3px dashed gray;
      padding: 10px;
      min-height: 200px;
    }
    .item {
      background-color: royalblue;
      color: white;
      font-size: 24px;
      padding: 20px;
      margin: 5px;
    }

    .container { justify-content: center; }   /* <-- CHANGE ME */
  </style>
</head>
<body>
  <div class="container">
    <div class="item">1</div>
    <div class="item">2</div>
    <div class="item">3</div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | `center` → `flex-end` | הקופסאות בסוף השורה |
| 2 | `center` → `space-between` | 1 בקצה אחד, 3 בקצה השני, 2 באמצע |
| 3 | `center` → `space-evenly` | כל הרווחים שווים בדיוק |
| 4 | השאירו `space-between` ומחקו את פריט 2 מה-HTML | שני פריטים – אחד בכל קצה. ככה נראה סרגל ניווט |
| 5 | הוסיפו `flex-direction: column;` ונסו שוב `center` | עכשיו הם ממורכזים **למעלה-למטה** – כי הציר הראשי התחלף |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 4. `align-items` – יישור על הציר המשני (ומרכוז מושלם)

### 📖 ההסבר

`align-items` מיישר את הפריטים **על הציר המשני** – בשורה, זה למעלה-למטה.

</div>

```css
align-items: stretch;     /* stretch to full height (default) */
align-items: flex-start;  /* top    */
align-items: center;      /* middle */
align-items: flex-end;    /* bottom */
```

<div dir="rtl" align="right">

🏆 **מרכוז מושלם – שלוש השורות הכי מפורסמות ב-CSS:**

</div>

```css
.container {
  display: flex;
  justify-content: center;   /* horizontal */
  align-items: center;       /* vertical   */
}
```

<div dir="rtl" align="right">

### 🧪 דוגמה להעתקה ולמשחק – `align-items` – יישור על הציר המשני (ומרכוז מושלם)

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m5-04-align.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שלוש קופסאות בגבהים שונים, מיושרות לאמצע הגובה של המסגרת. מתחת: ריבוע עם עיגול מושלם במרכז.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>align-items</title>
  <style>
    .container {
      display: flex;
      background-color: #eeeeee;
      border: 3px dashed gray;
      padding: 10px;
      min-height: 200px;
    }
    .item {
      background-color: royalblue;
      color: white;
      font-size: 24px;
      padding: 20px;
      margin: 5px;
    }

    .container { align-items: center; }       /* <-- CHANGE ME */
    .tall  { padding-top: 50px; padding-bottom: 50px; }

    /* perfect centering */
    .center-me {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 250px;
      background-color: lightyellow;
      margin-top: 20px;
    }
    .dot { width: 80px; height: 80px; border-radius: 50%; background-color: crimson; }
  </style>
</head>
<body>
  <div class="container">
    <div class="item">1</div>
    <div class="item tall">2</div>
    <div class="item">3</div>
  </div>

  <div class="center-me">
    <div class="dot"></div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | `center` → `flex-start` | כל הקופסאות צמודות למעלה |
| 2 | `center` → `stretch` | כל הקופסאות נמתחות לגובה המלא |
| 3 | `center` → `flex-end` | צמודות למטה |
| 4 | ב-`.center-me`: מחקו את `align-items: center;` | העיגול עולה למעלה – נשאר ממורכז רק לרוחב |
| 5 | ב-`.center-me`: `height: 250px` → `height: 100vh` | העיגול באמצע **המסך כולו** – מסך פתיחה |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 5. `gap` ו-`flex-wrap` – רווחים וירידת שורה

### 📖 ההסבר

- **`gap`** – רווח **בין** הפריטים (לא בקצוות). הרבה יותר נוח מ-`margin` על כל פריט.
- **`flex-wrap: wrap`** – כשאין מקום, פריטים **יורדים שורה** במקום להידחס.

</div>

```css
.gallery {
  display: flex;
  flex-wrap: wrap;   /* go to the next line when full */
  gap: 15px;         /* space between items */
}
```

<div dir="rtl" align="right">

### 🧪 דוגמה להעתקה ולמשחק – `gap` ו-`flex-wrap` – רווחים וירידת שורה

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m5-05-gap-wrap.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** גלריה של 10 תגיות צבעוניות עם רווחים שווים ביניהן. כשמכווצים את החלון – הן יורדות שורה.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>gap and wrap</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .tags {
      display: flex;
      flex-wrap: wrap;           /* <-- try: nowrap */
      gap: 15px;                 /* <-- CHANGE ME */
      border: 2px dashed gray;
      padding: 10px;
    }
    .tag {
      background-color: hsl(200, 70%, 45%);
      color: white;
      padding: 10px 20px;
      border-radius: 999px;
      width: 120px;
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="tags">
    <span class="tag">HTML</span>
    <span class="tag">CSS</span>
    <span class="tag">JavaScript</span>
    <span class="tag">Flexbox</span>
    <span class="tag">Grid</span>
    <span class="tag">Colors</span>
    <span class="tag">Fonts</span>
    <span class="tag">Responsive</span>
    <span class="tag">Animations</span>
    <span class="tag">Git</span>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | כווצו את חלון הדפדפן | התגיות יורדות שורה, הרווחים נשמרים |
| 2 | `flex-wrap: wrap` → `flex-wrap: nowrap` | כולן נדחסות בשורה אחת ונמעכות |
| 3 | `gap: 15px` → `gap: 40px` | רווחים ענקיים |
| 4 | `gap: 15px` → `gap: 30px 5px` | 30 בין שורות, 5 בין פריטים באותה שורה |
| 5 | החליפו את התגיות בתחביבים שלכם | ענן תגיות אישי |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 6. `flex: 1` – מי גדל כדי למלא את המקום

### 📖 ההסבר

כברירת מחדל כל פריט רחב כמו התוכן שלו. `flex: 1` אומר לפריט: **"קח את כל המקום הפנוי"**.

- אם לכמה פריטים יש `flex: 1` – הם מתחלקים **שווה בשווה**.
- `flex: 2` לוקח **פי 2** מ-`flex: 1`.

</div>

```css
.search-input { flex: 1; }   /* the input grows, the button stays small */
```

<div dir="rtl" align="right">

### 🧪 דוגמה להעתקה ולמשחק – `flex: 1` – מי גדל כדי למלא את המקום

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m5-06-flex-grow.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שורת חיפוש (שדה ארוך + כפתור קטן), ומתחתיה שלושה טורים ברוחבים 1:2:1.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>flex grow</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }

    .search { display: flex; gap: 10px; margin-bottom: 30px; }
    .search input  { flex: 1; padding: 12px; font-size: 16px; }    /* grows */
    .search button { padding: 12px 20px; font-size: 16px; }         /* stays */

    .columns { display: flex; gap: 10px; }
    .col { padding: 20px; color: white; font-size: 20px; }
    .side { flex: 1; background-color: slategray; }
    .main { flex: 2; background-color: royalblue; }                  /* twice as wide */
  </style>
</head>
<body>
  <div class="search">
    <input type="text" placeholder="Search...">
    <button>Search</button>
  </div>

  <div class="columns">
    <div class="col side">side (1)</div>
    <div class="col main">main (2)</div>
    <div class="col side">side (1)</div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.search input`: מחקו את `flex: 1;` | השדה מתכווץ לגודל רגיל. החזירו |
| 2 | ב-`.main`: `flex: 2` → `flex: 4` | הטור האמצעי רחב פי 4 |
| 3 | ב-`.main`: `flex: 2` → `flex: 1` | שלושה טורים שווים |
| 4 | כווצו את החלון | השדה מתכווץ, הכפתור נשאר באותו גודל |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 7. פריסות אמיתיות: סרגל ניווט וכרטיסים

### 📖 ההסבר

עכשיו מחברים הכול. שתי הפריסות שתבנו הכי הרבה פעמים בחיים:

1. **סרגל ניווט:** `justify-content: space-between` + `align-items: center` – לוגו בצד אחד, קישורים בצד השני.
2. **שורת כרטיסים:** `flex-wrap: wrap` + `gap` + `flex: 1` + `min-width` – כרטיסים שווים שיורדים שורה בטלפון.

### 🧪 דוגמה להעתקה ולמשחק – פריסות אמיתיות: סרגל ניווט וכרטיסים

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m5-07-layouts.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** סרגל ניווט כהה (לוגו משמאל, קישורים מימין), ומתחתיו שלושה כרטיסים שווים ברוחבם.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>flex layouts</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: Arial, sans-serif; margin: 0; background-color: #f4f4f4; }

    /* NAVBAR */
    nav {
      display: flex;
      justify-content: space-between;   /* logo left, links right */
      align-items: center;
      background-color: #222222;
      padding: 15px 30px;
    }
    .logo { color: gold; font-size: 24px; font-weight: bold; }
    .links { display: flex; gap: 20px; }
    .links a { color: white; text-decoration: none; }
    .links a:hover { color: gold; }

    /* CARDS */
    .cards { display: flex; flex-wrap: wrap; gap: 20px; padding: 30px; }
    .card {
      flex: 1;
      min-width: 200px;                 /* below this - go to next line */
      background-color: white;
      padding: 20px;
      border-radius: 10px;
    }
  </style>
</head>
<body>
  <nav>
    <div class="logo">☕ Cafe</div>
    <div class="links">
      <a href="#">Home</a>
      <a href="#">Menu</a>
      <a href="#">Contact</a>
    </div>
  </nav>

  <div class="cards">
    <div class="card"><h3>Espresso</h3><p>Strong and short.</p></div>
    <div class="card"><h3>Latte</h3><p>Milky and soft.</p></div>
    <div class="card"><h3>Mocha</h3><p>With chocolate.</p></div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`nav`: `space-between` → `center` | לוגו וקישורים צמודים באמצע. החזירו |
| 2 | ב-HTML: הוסיפו קישור `About` לתפריט | הוא מצטרף לשורה, הרווחים נשמרים |
| 3 | הוסיפו כרטיס רביעי | ארבעה כרטיסים שווים |
| 4 | כווצו את החלון לרוחב של טלפון | הכרטיסים יורדים שורה, כל אחד ברוחב מלא |
| 5 | החליפו את בית הקפה בעסק משלכם (חנות, מספרה, קבוצת כדורגל) | דף בית ראשון שבניתם לבד |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 🎯 שלושת הדברים שחייבים לזכור

1. `display: flex` שמים על **האב**. הילדים מסתדרים.
2. `justify-content` = ציר ראשי. `align-items` = ציר משני. `column` מחליף ביניהם.
3. מרכוז מושלם: `display: flex; justify-content: center; align-items: center;`

---

## ✅ מה הלאה?

| שלב | איפה |
|------|------|
| 1️⃣ ודאו שעשיתם את **כל** הדוגמאות וכל שורה בטבלאות "עכשיו שחקו" | למעלה בדף הזה |
| 2️⃣ בנו בכיתה את שלב הפרויקט | [שלב 12 – סרגל ניווט ופוטר ב-Flex](../../00-class-project/steps/step-12-css-flexbox/) |
| 3️⃣ תרגלו במשחק | [Flexbox Froggy](https://flexboxfroggy.com/#he) – בעברית |

[⬅ הקודם: Display ומיקום](../04-display-position/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: CSS Grid ➡](../06-grid/)

</div>
