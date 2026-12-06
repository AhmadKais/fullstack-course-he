<div dir="rtl" align="right">

# מודול 4 – Display ומיקום

[⬅ הקודם: מודל הקופסה](../03-box-model/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: Flexbox ➡](../05-flexbox/)

---

## 🎯 מטרות המודול

1. להבחין בין `block`, `inline` ו-`inline-block`.
2. להסתיר אלמנטים בדרך הנכונה.
3. למקם תווית על כרטיס עם `relative` + `absolute`.
4. ליצור כותרת דביקה וכפתור צף עם `sticky` ו-`fixed`.
5. לשלוט בשכבות עם `z-index` ובגלישה עם `overflow`.
6. לעטוף טקסט סביב תמונה עם `float`.

> 🧭 **איך עובדים במודול הזה: מעתיקים, פותחים, משחקים.**
> כל נושא בנוי כך: 📖 הסבר קצר ← 🧪 **דוגמה להעתקה ולמשחק** – קובץ HTML שלם שמעתיקים כמו שהוא,
> עם הוראות צעד-אחר-צעד ← 🎮 טבלת **"עכשיו שחקו"**: שינוי אחד בכל פעם, שומרים (**Ctrl+S**), ורואים מה קרה.
> **לפני שמתחילים:** ודאו שיש לכם תיקייה בשם `css-playground` – כל הדוגמאות נשמרות בה.
>
> 🏗️ **הפרויקט המתמשך:** אחרי המודול בונים בכיתה את [שלב 11 – כותרת דביקה ותווית מבצע](../../00-class-project/steps/step-11-css-display-pos/) של אתר קפה עתיד.

## 🗂️ הנושאים והדוגמאות

| # | נושא | קובץ הדוגמה |
|---|------|--------------|
| 1 | block, inline, inline-block | `m4-01-display.html` |
| 2 | להסתיר: `display: none` מול `visibility: hidden` | `m4-02-hide.html` |
| 3 | `position: relative` ו-`absolute` – תווית על כרטיס | `m4-03-relative-absolute.html` |
| 4 | `fixed` ו-`sticky` – דברים שנשארים במסך | `m4-04-fixed-sticky.html` |
| 5 | `z-index` – מי למעלה? | `m4-05-z-index.html` |
| 6 | `overflow` – מה עושים כשהתוכן לא נכנס | `m4-06-overflow.html` |
| 7 | `float` – טקסט שעוטף תמונה | `m4-07-float.html` |

---
---

## 1. block, inline, inline-block

### 📖 ההסבר

לכל אלמנט יש **התנהגות תצוגה** (`display`). שלוש העיקריות:

| `display` | מתנהג כמו | שורה חדשה? | `width`/`height` עובדים? | דוגמאות מובנות |
|-----------|-----------|-------------|---------------------------|-----------------|
| `block` | לבנה – תופסת את כל השורה | ✅ כן | ✅ כן | `div` `p` `h1` `ul` `section` |
| `inline` | מילה בתוך משפט | ❌ לא | ❌ **לא** | `span` `a` `strong` `img`* |
| `inline-block` | מילה – אבל עם גודל | ❌ לא | ✅ כן | `button` `input` |

אפשר לשנות כל אלמנט לכל התנהגות:

</div>

```css
a    { display: block; }          /* a link that takes the whole line */
li   { display: inline-block; }   /* list items side by side */
```

<div dir="rtl" align="right">

💡 **הבאג הקלאסי:** "כתבתי `width: 200px` ל-`span` וזה לא עובד!" – כי `span` הוא `inline`. הפתרון: `display: inline-block`.

### 🧪 דוגמה להעתקה ולמשחק – block, inline, inline-block

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m4-01-display.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שלוש שורות: קופסאות block אחת מתחת לשנייה, span-ים inline שמתעלמים מהרוחב, וקופסאות inline-block אחת ליד השנייה עם רוחב.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>display</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .item {
      background-color: lightblue;
      border: 2px solid navy;
      width: 120px;              /* only works on block / inline-block */
      height: 50px;
      margin: 5px;
    }

    .as-block        { display: block; }
    .as-inline       { display: inline; }
    .as-inline-block { display: inline-block; }
  </style>
</head>
<body>
  <h3>block</h3>
  <span class="item as-block">A</span>
  <span class="item as-block">B</span>

  <h3>inline (width and height are ignored!)</h3>
  <span class="item as-inline">C</span>
  <span class="item as-inline">D</span>

  <h3>inline-block</h3>
  <span class="item as-inline-block">E</span>
  <span class="item as-inline-block">F</span>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.item`: `width: 120px` → `width: 250px` | A, B, E, F גדלים. C ו-D לא זזים – inline מתעלם מרוחב |
| 2 | ב-`.as-block`: `block` → `inline-block` | A ו-B עוברים לאותה שורה |
| 3 | ב-`.as-inline`: `inline` → `block` | C ו-D מקבלים גודל, ועוברים לשורות נפרדות |
| 4 | הוסיפו עוד 5 קופסאות inline-block ב-HTML | הן מסתדרות בשורה ויורדות שורה כשאין מקום – כמו מילים |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 2. להסתיר: `display: none` מול `visibility: hidden`

### 📖 ההסבר

שתי דרכים להעלים אלמנט – ויש ביניהן הבדל חשוב:

| | `display: none` | `visibility: hidden` | `opacity: 0` |
|---|-----------------|----------------------|---------------|
| רואים אותו? | ❌ | ❌ | ❌ |
| תופס מקום? | ❌ **לא** – כאילו נמחק | ✅ כן – נשאר חור | ✅ כן |
| אפשר ללחוץ עליו? | ❌ | ❌ | ✅ (מפתיע!) |

🌍 **בעולם האמיתי:** תפריט נפתח, חלון קופץ, הודעת "נשלח בהצלחה" – כולם מתחילים ב-`display: none`, ו-JavaScript (או `:hover`) מציג אותם.

### 🧪 דוגמה להעתקה ולמשחק – להסתיר: `display: none` מול `visibility: hidden`

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m4-02-hide.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שלוש שורות של שלוש קופסאות. בכל שורה הקופסה האמצעית מוסתרת בדרך אחרת – בשורה הראשונה היא נעלמה לגמרי, בשנייה ובשלישית נשאר חור. בתחתית: תפריט שנפתח בריחוף.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>hide</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .box { display: inline-block; width: 100px; height: 60px; background-color: orange; margin: 5px; text-align: center; line-height: 60px; }

    .gone      { display: none; }          /* removed - no space   */
    .invisible { visibility: hidden; }     /* hidden - keeps space */
    .clear     { opacity: 0; }             /* transparent - keeps space */

    /* a real-world use: a menu that appears on hover */
    .menu-items { display: none; background-color: #eeeeee; padding: 10px; }
    .menu:hover .menu-items { display: block; }
  </style>
</head>
<body>
  <p>display: none</p>
  <div class="box">1</div><div class="box gone">2</div><div class="box">3</div>

  <p>visibility: hidden</p>
  <div class="box">1</div><div class="box invisible">2</div><div class="box">3</div>

  <p>opacity: 0</p>
  <div class="box">1</div><div class="box clear">2</div><div class="box">3</div>

  <div class="menu">
    <strong>Hover over me - Menu ▾</strong>
    <div class="menu-items">Home · About · Contact</div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-HTML: מחקו את `gone` מהקופסה 2 בשורה הראשונה | הקופסה חוזרת ומזיזה את 3 ימינה |
| 2 | רחפו על "Menu" | התפריט נפתח. הורידו את העכבר – נסגר |
| 3 | ב-`.menu-items`: `display: none` → `visibility: hidden`, וגם בכלל ה-hover: `display: block` → `visibility: visible` | עכשיו יש חור ריק גם כשהתפריט סגור |
| 4 | הוסיפו לתפריט עוד שורה עם קישורים משלכם | תפריט נפתח עם התוכן שלכם |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 3. `position: relative` ו-`absolute` – תווית על כרטיס

### 📖 ההסבר

`position` מאפשר להזיז אלמנט ל**מקום מדויק**, עם `top` `right` `bottom` `left`.

| ערך | מה עושה |
|------|----------|
| `static` | ברירת המחדל. `top`/`left` לא עובדים |
| `relative` | זז ביחס **למקום המקורי שלו**. המקום המקורי נשאר שמור |
| `absolute` | יוצא מהזרימה, וממוקם ביחס **לאב הקרוב ביותר שיש לו position** |

**הצמד המנצח – זכרו אותו בעל פה:**

</div>

```css
.card  { position: relative; }   /* 1. the parent becomes the "anchor" */
.badge {
  position: absolute;            /* 2. the child is placed inside it */
  top: 10px;
  right: 10px;
}
```

<div dir="rtl" align="right">

⚠️ **שכחתם `position: relative` על האב?** התווית תעוף לפינה של **כל הדף**. זו הטעות הנפוצה ביותר.

### 🧪 דוגמה להעתקה ולמשחק – `position: relative` ו-`absolute` – תווית על כרטיס

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m4-03-relative-absolute.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שני כרטיסי מוצר. על כל אחד תווית אדומה בפינה הימנית העליונה (SALE / NEW).

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>relative + absolute</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }

    .card {
      position: relative;           /* the anchor  <-- try deleting me */
      display: inline-block;
      width: 200px;
      height: 150px;
      border: 2px solid #cccccc;
      border-radius: 10px;
      margin: 10px;
      padding: 15px;
    }

    .badge {
      position: absolute;
      top: 10px;                    /* <-- CHANGE ME */
      right: 10px;                  /* <-- CHANGE ME */
      background-color: crimson;
      color: white;
      padding: 4px 10px;
      border-radius: 5px;
      font-size: 14px;
    }

    .moved { position: relative; top: 20px; left: 20px; background-color: yellow; }
  </style>
</head>
<body>
  <div class="card">
    <span class="badge">SALE</span>
    <h3>Sneakers</h3>
    <p>$59</p>
  </div>
  <div class="card">
    <span class="badge">NEW</span>
    <h3>Backpack</h3>
    <p>$35</p>
  </div>

  <p>Normal text. <span class="moved">I moved 20px down and right</span> but my old place is kept.</p>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.badge`: `right: 10px` → `left: 10px` | התוויות עוברות לפינה השמאלית |
| 2 | ב-`.badge`: `top: 10px` → `bottom: 10px` | התוויות עוברות למטה |
| 3 | ב-`.badge`: `top: 10px` → `top: -10px` | התווית "יוצאת" מעט מחוץ לכרטיס – כמו מדבקה |
| 4 | ב-`.card`: מחקו את `position: relative;` | שתי התוויות עפות לפינה של הדף ונערמות אחת על השנייה! החזירו |
| 5 | ב-`.moved`: `top: 20px` → `top: -20px` | הטקסט הצהוב קופץ למעלה – והרווח המקורי שלו נשאר ריק |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 4. `fixed` ו-`sticky` – דברים שנשארים במסך

### 📖 ההסבר

| ערך | מה עושה | דוגמה אמיתית |
|------|----------|---------------|
| `fixed` | נדבק **למסך**. גוללים – והוא לא זז | כפתור וואטסאפ בפינה, באנר עוגיות |
| `sticky` | גולל רגיל, **עד** שהוא מגיע לקצה – ואז נדבק | כותרת עליונה שנשארת, כותרות בטבלה |

</div>

```css
header { position: sticky; top: 0; }                         /* sticks when it reaches the top */
.chat  { position: fixed; bottom: 20px; right: 20px; }       /* always in the corner */
```

<div dir="rtl" align="right">

⚠️ `sticky` **חייב** `top` (או `bottom`) – אחרת הוא לא יודע מתי להידבק.

### 🧪 דוגמה להעתקה ולמשחק – `fixed` ו-`sticky` – דברים שנשארים במסך

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m4-04-fixed-sticky.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** כותרת כחולה למעלה, טקסט ארוך, ועיגול ירוק בפינה הימנית התחתונה. גללו למטה: הכותרת נשארת למעלה והעיגול לא זז.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>fixed and sticky</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; }

    header {
      position: sticky;          /* <-- try: static */
      top: 0;
      background-color: navy;
      color: white;
      padding: 15px;
      font-size: 22px;
    }

    .content { padding: 20px; height: 2000px; background-color: #f4f4f4; }  /* long, so we can scroll */

    .chat {
      position: fixed;           /* glued to the SCREEN */
      bottom: 20px;
      right: 20px;
      width: 60px;
      height: 60px;
      border-radius: 50%;
      background-color: seagreen;
      color: white;
      font-size: 28px;
      text-align: center;
      line-height: 60px;
    }
  </style>
</head>
<body>
  <p style="padding: 20px;">A small line above the header. Scroll down!</p>
  <header>My Site - I am sticky</header>
  <div class="content">
    <p>Scroll down... the header stays at the top and the green button never moves.</p>
  </div>
  <div class="chat">💬</div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | גללו למטה בדף | הכותרת נדבקת למעלה, העיגול הירוק נשאר בפינה |
| 2 | ב-`header`: `sticky` → `static` | הכותרת נגללת ונעלמת כמו כל דבר אחר |
| 3 | ב-`header`: `sticky` → `fixed` | הכותרת נדבקת **מהרגע הראשון** – ומכסה את השורה שמעליה |
| 4 | ב-`.chat`: `right: 20px` → `left: 20px` | העיגול עובר לפינה השמאלית |
| 5 | ב-`.chat`: החליפו את 💬 באימוג׳י משלכם ואת הצבע | כפתור צף אישי |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 5. `z-index` – מי למעלה?

### 📖 ההסבר

כשאלמנטים עם `position` עולים אחד על השני – מי מופיע מעל? **מי שה-`z-index` שלו גבוה יותר.**
תחשבו על ערימת דפים על השולחן: `z-index` הוא "כמה גבוה בערימה".

</div>

```css
.back  { z-index: 1; }
.front { z-index: 10; }   /* on top */
```

<div dir="rtl" align="right">

⚠️ `z-index` עובד **רק** על אלמנטים עם `position` (לא `static`). כתבתם `z-index: 999` וזה לא עובד? בדקו שיש `position`.

### 🧪 דוגמה להעתקה ולמשחק – `z-index` – מי למעלה?

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m4-05-z-index.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שלושה ריבועים צבעוניים (אדום, ירוק, כחול) חופפים חלקית. הכחול מעל כולם.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>z-index</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .stage { position: relative; height: 260px; }

    .sq {
      position: absolute;
      width: 150px;
      height: 150px;
      color: white;
      font-size: 22px;
      padding: 10px;
    }
    .red   { background-color: crimson;   top: 0;     left: 0;     z-index: 1; }
    .green { background-color: seagreen;  top: 40px;  left: 60px;  z-index: 2; }
    .blue  { background-color: royalblue; top: 80px;  left: 120px; z-index: 3; }
  </style>
</head>
<body>
  <div class="stage">
    <div class="sq red">red 1</div>
    <div class="sq green">green 2</div>
    <div class="sq blue">blue 3</div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.red`: `z-index: 1` → `z-index: 10` | האדום קופץ מעל כולם |
| 2 | ב-`.green`: `z-index: 2` → `z-index: 20` | עכשיו הירוק למעלה |
| 3 | מחקו את כל שלושת ה-`z-index` | הכחול למעלה – בלי z-index, מי שכתוב **אחרון** ב-HTML מופיע מעל |
| 4 | שנו את המספרים בטקסט של כל ריבוע כך שיתאימו ל-z-index | תרגול קריאה: המספר הגבוה = למעלה |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 6. `overflow` – מה עושים כשהתוכן לא נכנס

### 📖 ההסבר

קופסה בגובה קבוע, והטקסט ארוך מדי – הוא **גולש** החוצה. `overflow` מחליט מה לעשות:

| ערך | מה קורה |
|------|----------|
| `visible` | ברירת המחדל – הטקסט יוצא מהקופסה |
| `hidden` | מה שיוצא – נחתך |
| `scroll` | תמיד יש פס גלילה |
| `auto` | פס גלילה **רק כשצריך** ✅ הכי שימושי |

### 🧪 דוגמה להעתקה ולמשחק – `overflow` – מה עושים כשהתוכן לא נכנס

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m4-06-overflow.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** ארבע קופסאות זהות עם אותו טקסט ארוך – כל אחת מתמודדת אחרת: גולש החוצה, נחתך, עם פס גלילה, עם פס גלילה אוטומטי.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>overflow</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .box {
      display: inline-block;
      vertical-align: top;
      width: 180px;
      height: 100px;               /* fixed height - text is too long */
      border: 2px solid navy;
      margin: 10px 10px 80px 10px;
      padding: 8px;
    }
    .v { overflow: visible; }
    .h { overflow: hidden; }
    .s { overflow: scroll; }
    .a { overflow: auto; }
  </style>
</head>
<body>
  <div class="box v"><b>visible:</b> This text is much too long for this small box, so it flows out of the bottom edge.</div>
  <div class="box h"><b>hidden:</b> This text is much too long for this small box, so it flows out of the bottom edge.</div>
  <div class="box s"><b>scroll:</b> This text is much too long for this small box, so it flows out of the bottom edge.</div>
  <div class="box a"><b>auto:</b> This text is much too long for this small box, so it flows out of the bottom edge.</div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.box`: `height: 100px` → `height: 200px` | כל הטקסט נכנס. ב-`auto` הפס נעלם, ב-`scroll` נשאר |
| 2 | ב-`.box`: `height: 100px` → `height: 50px` | הבעיה מחמירה – ראו כמה `auto` נוח |
| 3 | ב-HTML: הוסיפו טקסט ארוך משלכם לקופסה האחרונה | פס הגלילה מתארך |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 7. `float` – טקסט שעוטף תמונה

### 📖 ההסבר

`float` נועד לדבר אחד: **תמונה בצד, והטקסט זורם סביבה** – כמו בעיתון.

</div>

```css
img { float: left; margin-right: 15px; }
```

<div dir="rtl" align="right">

⚠️ פעם בנו עם `float` פריסות שלמות. **היום לא** – לפריסות משתמשים ב-Flexbox (מודול 5) וב-Grid (מודול 6).
`float` נשאר רק לעטיפת טקסט סביב תמונה.

### 🧪 דוגמה להעתקה ולמשחק – `float` – טקסט שעוטף תמונה

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m4-07-float.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** כתבה עם תמונה בצד שמאל, והטקסט עוטף אותה מימין ומלמטה.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>float</title>
  <style>
    body { font-family: Georgia, serif; padding: 20px; max-width: 600px; line-height: 1.6; }
    .photo {
      float: left;                 /* <-- try: right / none */
      width: 180px;
      margin: 0 15px 10px 0;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <h2>A Day at the Beach</h2>
  <img class="photo" src="https://picsum.photos/id/1011/300/200" alt="A boat on a lake">
  <p>We arrived early in the morning, when the water was still calm and the sand was cool.
  The kids ran straight to the waves while we set up the umbrella and the chairs.</p>
  <p>By noon the beach was full. We ate watermelon, built a huge sand castle,
  and watched the boats go by. It was the best day of the summer.</p>
  <p>In the evening the sun went down slowly, painting the sky orange and pink.</p>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.photo`: `left` → `right`, וגם `margin: 0 15px 10px 0` → `margin: 0 0 10px 15px` | התמונה עוברת לצד ימין, הרווח עובר איתה |
| 2 | ב-`.photo`: `float: left` → `float: none` | התמונה עומדת לבד בשורה, הטקסט מתחתיה |
| 3 | ב-`.photo`: `180px` → `300px` | תמונה גדולה – הטקסט נדחס לטור צר |
| 4 | כתבו כתבה משלכם (חופשה, משחק, מתכון) והחליפו את ה-`id=1011` במספר אחר | כתבה אישית עם תמונה |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 🎯 שלושת הדברים שחייבים לזכור

1. `span` לא מקבל רוחב? `display: inline-block`.
2. תווית על כרטיס: **אב** `relative`, **ילד** `absolute`.
3. `z-index` עובד רק עם `position`.

---

## ✅ מה הלאה?

| שלב | איפה |
|------|------|
| 1️⃣ ודאו שעשיתם את **כל** הדוגמאות וכל שורה בטבלאות "עכשיו שחקו" | למעלה בדף הזה |
| 2️⃣ בנו בכיתה את שלב הפרויקט | [שלב 11 – כותרת דביקה ותווית מבצע](../../00-class-project/steps/step-11-css-display-pos/) |

[⬅ הקודם: מודל הקופסה](../03-box-model/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: Flexbox ➡](../05-flexbox/)

</div>
