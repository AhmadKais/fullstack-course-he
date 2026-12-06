<div dir="rtl" align="right">

# מודול 3 – מודל הקופסה

[⬅ הקודם: צבעים וטיפוגרפיה](../02-colors-typography/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: Display ומיקום ➡](../04-display-position/)

---

## 🎯 מטרות המודול

1. להבין שכל אלמנט הוא קופסה עם 4 שכבות.
2. לשלוט ברווחים עם `padding` ו-`margin`, כולל קיצורים.
3. לעצב מסגרות ופינות מעוגלות.
4. להשתמש ב-`box-sizing: border-box` ולהבין למה.
5. למרכז קופסה ולהבין קריסת שוליים.

> 🧭 **איך עובדים במודול הזה: מעתיקים, פותחים, משחקים.**
> כל נושא בנוי כך: 📖 הסבר קצר ← 🧪 **דוגמה להעתקה ולמשחק** – קובץ HTML שלם שמעתיקים כמו שהוא,
> עם הוראות צעד-אחר-צעד ← 🎮 טבלת **"עכשיו שחקו"**: שינוי אחד בכל פעם, שומרים (**Ctrl+S**), ורואים מה קרה.
> **לפני שמתחילים:** ודאו שיש לכם תיקייה בשם `css-playground` – כל הדוגמאות נשמרות בה.
>
> 🏗️ **הפרויקט המתמשך:** אחרי המודול בונים בכיתה את [שלב 10 – מרווחים, מסגרות וכרטיסים](../../00-class-project/steps/step-10-css-box-model/) של אתר קפה עתיד.

## 🗂️ הנושאים והדוגמאות

| # | נושא | קובץ הדוגמה |
|---|------|--------------|
| 1 | ארבע השכבות של כל קופסה | `m3-01-four-layers.html` |
| 2 | קיצורים: ערך אחד, שניים, ארבעה | `m3-02-shorthand.html` |
| 3 | מסגרות ופינות מעוגלות | `m3-03-border-radius.html` |
| 4 | רוחב, גובה ו-`box-sizing` – למה 300 זה לא 300 | `m3-04-box-sizing.html` |
| 5 | מרכוז עם `margin: auto` וקריסת שוליים | `m3-05-margin-auto-collapse.html` |

---
---

## 1. ארבע השכבות של כל קופסה

### 📖 ההסבר

**כל אלמנט בדף הוא קופסה.** כותרת, פסקה, תמונה, כפתור – כולם מלבנים.
לכל קופסה יש ארבע שכבות, מבפנים החוצה – כמו **תמונה במסגרת על הקיר**:

| שכבה | מה זה | בדימוי של התמונה |
|------|--------|-------------------|
| **content** | התוכן עצמו – הטקסט או התמונה | התמונה |
| **padding** | רווח **בתוך** הקופסה, בין התוכן למסגרת | הפספרטו (השוליים הלבנים) |
| **border** | המסגרת | המסגרת מעץ |
| **margin** | רווח **מחוץ** לקופסה, בינה לבין השכנים | הרווח על הקיר עד התמונה הבאה |

</div>

```css
.box {
  padding: 20px;              /* space INSIDE  */
  border: 5px solid navy;     /* the frame     */
  margin: 30px;               /* space OUTSIDE */
}
```

<div dir="rtl" align="right">

⚠️ **ההבדל החשוב:** ל-`padding` יש את **צבע הרקע** של הקופסה. ה-`margin` תמיד **שקוף**.

🔍 **ב-F12:** לחצו על אלמנט → לשונית **Computed** (או גללו לתחתית **Styles**) – תראו ציור של ארבע השכבות עם המספרים.

### 🧪 דוגמה להעתקה ולמשחק – ארבע השכבות של כל קופסה

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m3-01-four-layers.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שתי קופסאות: לכחולה יש padding ו-margin גדולים, לכתומה אין בכלל. הכחולה "נושמת", הכתומה צפופה.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Box model layers</title>
  <style>
    body { font-family: Arial, sans-serif; background-color: #eeeeee; }

    .blue {
      background-color: lightblue;
      padding: 20px;              /* inside space   <-- CHANGE ME */
      border: 5px solid navy;     /* frame          <-- CHANGE ME */
      margin: 30px;               /* outside space  <-- CHANGE ME */
    }

    .orange {
      background-color: orange;
      padding: 0;
      border: 0;
      margin: 0;
    }
  </style>
</head>
<body>
  <div class="blue">I have padding, border and margin</div>
  <div class="orange">I have nothing - I am squeezed</div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.blue`: `padding: 20px` → `padding: 60px` | הקופסה הכחולה גדלה מבפנים – הרקע התכלת גדל איתה |
| 2 | ב-`.blue`: `margin: 30px` → `margin: 80px` | הקופסה הכחולה מתרחקת מכל הצדדים – הרווח אפור, לא תכלת |
| 3 | ב-`.blue`: `5px` → `15px` | מסגרת עבה |
| 4 | ב-`.orange`: `padding: 0` → `padding: 25px` | הטקסט הכתום כבר לא נדבק לקצוות |
| 5 | **F12** → לחצו על הקופסה הכחולה → **Computed** | ציור של ארבע השכבות. רחפו על כל שכבה – היא נצבעת בדף |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 2. קיצורים: ערך אחד, שניים, ארבעה

### 📖 ההסבר

`padding` ו-`margin` יכולים לקבל 1 עד 4 ערכים. **הסדר של 4 ערכים הוא כמו מחוגי שעון, מלמעלה:**
**למעלה → ימין → למטה → שמאל.**

</div>

```css
padding: 20px;                 /* all 4 sides                       */
padding: 10px 40px;            /* top+bottom 10  |  left+right 40   */
padding: 10px 20px 30px 40px;  /* top  right  bottom  left (clock)  */

padding-top: 10px;             /* or one side only */
margin-left: 50px;
```

<div dir="rtl" align="right">

| כמה ערכים | מה קורה |
|-----------|----------|
| 1 | אותו ערך לכל הצדדים |
| 2 | ראשון = למעלה+למטה · שני = ימין+שמאל |
| 4 | למעלה · ימין · למטה · שמאל |

💡 **טריק זיכרון:** **T**op **R**ight **B**ottom **L**eft = **TRouBLe** (צרות) – אם לא תזכרו את הסדר, יהיו צרות 😄

### 🧪 דוגמה להעתקה ולמשחק – קיצורים: ערך אחד, שניים, ארבעה

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m3-02-shorthand.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** ארבעה כפתורים עם padding שונה: שווה, "שטוח ורחב", ארבעה ערכים שונים, וצד אחד בלבד.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Shorthand</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .btn { display: inline-block; background-color: seagreen; color: white; margin: 10px; }

    .a { padding: 20px; }                  /* 1 value  */
    .b { padding: 10px 40px; }             /* 2 values */
    .c { padding: 5px 20px 30px 60px; }    /* 4 values: top right bottom left */
    .d { padding-left: 50px; }             /* one side */
  </style>
</head>
<body>
  <span class="btn a">A - 20px</span>
  <span class="btn b">B - 10px 40px</span>
  <span class="btn c">C - 4 values</span>
  <span class="btn d">D - left only</span>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.b`: `10px 40px` → `40px 10px` | הכפתור הופך לגבוה וצר |
| 2 | ב-`.c`: שנו רק את המספר **השלישי** ל-`0` | הרווח **למטה** נעלם – השלישי הוא תמיד למטה |
| 3 | ב-`.d`: `padding-left` → `padding-top` | הרווח עובר למעלה |
| 4 | הוסיפו כפתור E משלכם עם class חדש ו-`padding: 15px 30px;` | בניתם צורת כפתור משלכם – כזה שתראו בהרבה אתרים |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 3. מסגרות ופינות מעוגלות

### 📖 ההסבר

`border` הוא קיצור לשלושה דברים: **עובי · סגנון · צבע** (בכל סדר, אבל זה הסדר המקובל).
**בלי סגנון – אין מסגרת!** `border: 3px red;` לא יעבוד, כי חסר `solid`.

</div>

```css
border: 3px solid navy;          /* width  style  color */
border-bottom: 4px dashed red;   /* one side only       */
border-radius: 12px;             /* rounded corners     */
border-radius: 50%;              /* a circle (on a square) */
```

<div dir="rtl" align="right">

| סגנון | איך נראה |
|--------|-----------|
| `solid` | קו רציף |
| `dashed` | קווקווים |
| `dotted` | נקודות |
| `double` | קו כפול |
| `none` | אין מסגרת |

### 🧪 דוגמה להעתקה ולמשחק – מסגרות ופינות מעוגלות

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m3-03-border-radius.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** כרטיס עם פינות מעוגלות, כותרת עם קו תחתון אדום, תמונת פרופיל עגולה (עיגול כחול עם אותיות) וכפתור "גלולה".

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Borders</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }

    .card {
      border: 2px solid lightgray;
      border-radius: 12px;          /* <-- CHANGE ME */
      padding: 20px;
      width: 280px;
    }
    .card h2 { border-bottom: 4px solid crimson; padding-bottom: 5px; }

    .avatar {
      width: 80px;
      height: 80px;
      background-color: royalblue;
      color: white;
      font-size: 30px;
      text-align: center;
      line-height: 80px;
      border-radius: 50%;           /* circle */
      border: 4px solid gold;
    }

    .pill {
      background-color: crimson;
      color: white;
      border: none;
      padding: 10px 25px;
      border-radius: 999px;         /* pill shape */
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="avatar">NC</div>
    <h2>Noa Cohen</h2>
    <p>Web student. Loves CSS.</p>
    <button class="pill">Follow</button>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.card`: `12px` → `0`, ואז `40px` | פינות חדות ← פינות מעוגלות מאוד |
| 2 | ב-`.avatar`: `50%` → `10px` | העיגול הופך לריבוע עם פינות רכות |
| 3 | ב-`.card h2`: `solid` → `dotted` | קו תחתון מנוקד |
| 4 | ב-`.card`: מחקו את המילה `solid` | המסגרת נעלמת! בלי סגנון אין מסגרת. החזירו |
| 5 | ב-HTML: שימו את **השם שלכם** ואת **ראשי התיבות** שלכם בעיגול | כרטיס פרופיל אישי |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 4. רוחב, גובה ו-`box-sizing` – למה 300 זה לא 300

### 📖 ההסבר

כותבים `width: 300px` ומוסיפים `padding: 20px` ו-`border: 5px`. כמה רחבה הקופסה?

- **ברירת המחדל (`content-box`):** 300 + 20 + 20 + 5 + 5 = **350px**. ה-`width` הוא רק התוכן. 😖
- **עם `border-box`:** בדיוק **300px**. ה-padding וה-border נכנסים **בתוך** ה-300. 😊

</div>

```css
/* put this at the top of EVERY project - professionals always do */
*, *::before, *::after {
  box-sizing: border-box;
}
```

<div dir="rtl" align="right">

💡 **כלל זהב:** תמיד מתחילים קובץ CSS עם השורות האלה. ככה מה שכותבים = מה שמקבלים.

### 🧪 דוגמה להעתקה ולמשחק – רוחב, גובה ו-`box-sizing` – למה 300 זה לא 300

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m3-04-box-sizing.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שתי קופסאות עם אותו `width: 300px` – אבל העליונה רחבה יותר! מתחתיהן סרגל של 300px להשוואה.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>box-sizing</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }

    .ruler { width: 300px; height: 10px; background-color: black; margin-bottom: 20px; }

    .box {
      width: 300px;
      padding: 20px;
      border: 5px solid navy;
      margin-bottom: 20px;
      background-color: lightblue;
    }

    .content-box { box-sizing: content-box; }   /* default: 300 + padding + border = 350 */
    .border-box  { box-sizing: border-box; }    /* exactly 300 */
  </style>
</head>
<body>
  <div class="ruler"></div>
  <div class="box content-box">content-box: I am 350px wide</div>
  <div class="box border-box">border-box: I am exactly 300px</div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | **F12** → רחפו על כל קופסה | הדפדפן כותב את הרוחב: 350 מול 300 |
| 2 | ב-`.box`: `padding: 20px` → `padding: 50px` | העליונה גדלה עוד, התחתונה נשארת 300 בדיוק |
| 3 | ב-`.box`: `width: 300px` → `width: 50%` | שתיהן חצי מסך – אבל העליונה עדיין רחבה יותר |
| 4 | ב-`.box`: הוסיפו `height: 100px;` | גם הגובה מתנהג באותה צורה |
| 5 | ב-`.content-box`: `content-box` → `border-box` | שתי הקופסאות זהות בדיוק לסרגל |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 5. מרכוז עם `margin: auto` וקריסת שוליים

### 📖 ההסבר

**מרכוז קופסה:** נותנים לה רוחב (או `max-width`) ו-`margin: 0 auto`. הדפדפן מחלק את המקום הפנוי שווה בשווה לשני הצדדים.

</div>

```css
.container {
  max-width: 600px;   /* never wider than 600 */
  margin: 0 auto;     /* top/bottom 0, left/right automatic = centered */
}
```

<div dir="rtl" align="right">

**קריסת שוליים (margin collapse):** שתי קופסאות אחת מעל השנייה – לעליונה `margin-bottom: 30px`, לתחתונה `margin-top: 20px`.
הרווח ביניהן **לא** 50 – הוא **30** (הגדול מביניהם). שוליים **אנכיים** "מתמזגים". זה קורה רק למעלה-למטה, אף פעם לא לצדדים.

### 🧪 דוגמה להעתקה ולמשחק – מרכוז עם `margin: auto` וקריסת שוליים

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m3-05-margin-auto-collapse.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** עמוד ממורכז ברוחב עד 600px על רקע אפור, ובתוכו שתי קופסאות – הרווח ביניהן 30px ולא 50px.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>margin auto and collapse</title>
  <style>
    body { font-family: Arial, sans-serif; background-color: #dddddd; margin: 0; }

    .container {
      max-width: 600px;          /* <-- CHANGE ME */
      margin: 0 auto;            /* centered */
      background-color: white;
      padding: 20px;
    }

    .top    { background-color: lightgreen; padding: 15px; margin-bottom: 30px; }
    .bottom { background-color: lightpink;  padding: 15px; margin-top: 20px; }
  </style>
</head>
<body>
  <div class="container">
    <div class="top">Top - margin-bottom: 30px</div>
    <div class="bottom">Bottom - margin-top: 20px</div>
    <p>The gap between them is 30px, not 50px. Check it in F12!</p>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | כווצו והרחיבו את חלון הדפדפן | העמוד הלבן תמיד באמצע, ולא עובר 600px |
| 2 | ב-`.container`: `margin: 0 auto` → `margin: 0` | העמוד נצמד לצד שמאל. החזירו |
| 3 | ב-`.container`: `600px` → `400px` | עמוד צר יותר, עדיין ממורכז |
| 4 | ב-`.top`: `30px` → `5px` | הרווח עכשיו 20 – הגדול מבין 5 ו-20 |
| 5 | **F12** → רחפו על `.top` ואחר כך על `.bottom` | רואים את ה-margin בכתום – שני האזורים הכתומים חופפים |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 🎯 שלושת הדברים שחייבים לזכור

1. `padding` = בפנים (עם צבע הרקע). `margin` = בחוץ (שקוף).
2. תמיד `box-sizing: border-box` בתחילת הקובץ.
3. מרכוז קופסה: רוחב + `margin: 0 auto`.

---

## ✅ מה הלאה?

| שלב | איפה |
|------|------|
| 1️⃣ ודאו שעשיתם את **כל** הדוגמאות וכל שורה בטבלאות "עכשיו שחקו" | למעלה בדף הזה |
| 2️⃣ בנו בכיתה את שלב הפרויקט | [שלב 10 – מרווחים, מסגרות וכרטיסים](../../00-class-project/steps/step-10-css-box-model/) |

[⬅ הקודם: צבעים וטיפוגרפיה](../02-colors-typography/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: Display ומיקום ➡](../04-display-position/)

</div>
