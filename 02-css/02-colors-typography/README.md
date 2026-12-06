<div dir="rtl" align="right">

# מודול 2 – צבעים וטיפוגרפיה

[⬅ הקודם: מבוא וסלקטורים](../01-intro-selectors/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: מודול הקופסה ➡](../03-box-model/)

---

> ✅ **מצב:** חלק א׳ – **צבעים** (הסבר, 9 דוגמאות, 5 תרגילים ופתרונות) ·
> [חלק ב׳ – **טיפוגרפיה**](#-חלק-ב--טיפוגרפיה) (5 נושאים עם דוגמאות להעתקה) – נמצא בהמשך הדף, אחרי תרגילי הצבעים.

## 🎯 מטרות – חלק א׳: צבעים

1. לצבוע טקסט, רקע ומסגרת – ולדעת איזה מאפיין עושה מה.
2. לקרוא ולכתוב צבע בארבעה כתיבים: שם · HEX · `rgb()` · `hsl()`.
3. להשתמש בשקיפות נכון – ולהבחין בין `opacity` לבין שקיפות בצבע.
4. לבנות פלטת מותג מגוון אחד בעזרת HSL.
5. לכתוב מעברי צבע (`linear-gradient`, `radial-gradient`).
6. לבדוק ניגודיות בכלי הפיתוח – ולתקן טקסט שאי אפשר לקרוא.

> 🧭 **איך עובדים במודול הזה: מעתיקים ומשנים.**
> כל קובץ בתיקיית [`examples/`](examples/) קצר (30–40 שורות, באנגלית) – מעתיקים אותו, פותחים ב-Live Server,
> ובסוף ה-`<style>` יש הערת **`TRY IT`** עם 2–3 משימות קטנות – *שנו את זה, שמרו, תראו מה קרה*.
> הדרך הכי טובה ללמוד צבעים היא לשבור אותם.
>
> 🧪 **ובתוך הדף הזה:** בסוף כל נושא יש **"דוגמה להעתקה ולמשחק"** – קובץ שלם שמעתיקים כמו שהוא,
> עם הוראות צעד-אחר-צעד וטבלת **🎮 עכשיו שחקו** (שינוי אחד בכל פעם → שומרים → רואים מה קרה).
> שמרו את כל הקבצים בתיקייה אחת בשם `css-playground`.
>
> 🏗️ **הפרויקט המתמשך:** אחרי המודול בונים בכיתה את
> [שלב 09 – צבעי המותג והטיפוגרפיה](../../00-class-project/steps/step-09-css-colors-type/) של אתר קפה עתיד.

---

## 🗂️ הדוגמאות – בסדר ההוראה

| # | קובץ | מה רואים | זמן |
|---|------|-----------|-----|
| 1 | [01-color-names.html](examples/01-color-names.html) | `color` מול `background-color`, שמות צבעים, צבע מסגרת | 10 ד׳ |
| 2 | [02-hex.html](examples/02-hex.html) | `#RRGGBB`, ערבוב ערוצים, אפורים, קיצור ל-3 תווים | 10 ד׳ |
| 3 | [03-rgb-rgba.html](examples/03-rgb-rgba.html) | `rgb()`, הערך הרביעי – שקיפות, כיתוב על תמונה | 15 ד׳ |
| 4 | [04-hsl.html](examples/04-hsl.html) | גוון / רוויה / בהירות, 3 דרגות בהירות, כפתור עם hover | 15 ד׳ |
| 5 | [05-opacity-vs-alpha.html](examples/05-opacity-vs-alpha.html) | למה `opacity` מדהה גם את הטקסט | 10 ד׳ |
| 6 | [06-inheritance-currentcolor.html](examples/06-inheritance-currentcolor.html) | ירושת `color`, `inherit`, `currentColor` | 10 ד׳ |
| 7 | [07-gradients.html](examples/07-gradients.html) | `linear-gradient`, זווית, קו חד, `radial-gradient` | 15 ד׳ |
| 8 | [08-contrast.html](examples/08-contrast.html) | יחס ניגודיות, בדיקה ותיקון ב-F12 | 10 ד׳ |
| 9 | [09-palette-playground.html](examples/09-palette-playground.html) | 🎮 חנות קטנה – משנים רק את `:root` וכל הדף מחליף צבע | 15 ד׳ |

---
---

## 1. שני המאפיינים הבסיסיים

### 📖 ההסבר

</div>

```css
h1 {
  color: navy;              /* צבע הטקסט */
  background-color: ivory;  /* צבע הרקע */
  border: 3px solid tomato; /* צבע המסגרת – חלק מ-border */
}
```

<div dir="rtl" align="right">

⚠️ **הטעות הכי נפוצה:** `color` הוא **צבע הטקסט**, לא "הצבע של האלמנט".
רוצים לצבוע קופסה? `background-color`.

**שמות צבעים** (`red`, `navy`, `tomato`...) – יש 140 כאלה. נוחים להתחלה,
אבל בעולם האמיתי כמעט לא משתמשים בהם: המעצבת לא תשלח לכם "tomato",
היא תשלח `#E4572E`.

**🧪 בדוגמה 1:** כתבו שם צבע שלא קיים (`bananayellow`) ופתחו F12 –
הכלל מסומן בקו חוצה ו-⚠️. **הדפדפן לא זורק שגיאה – הוא פשוט מתעלם.**
זה נכון לכל CSS: ערך לא חוקי = השורה לא קיימת.

### 🧪 דוגמה להעתקה ולמשחק – טקסט · רקע · מסגרת

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-01-text-bg-border.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** כותרת כחולה-כהה על רקע שמנת עם מסגרת אדומה, פסקה לבנה על ירוק, ופסקת אזהרה אדומה עם מסגרת מקווקוות.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Color basics</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; background-color: whitesmoke; }

    h1 {
      color: navy;                /* TEXT color        <-- CHANGE ME */
      background-color: ivory;    /* BACKGROUND color  <-- CHANGE ME */
      border: 4px solid tomato;   /* BORDER: width  style  color */
      padding: 15px;
    }

    .note {
      color: white;
      background-color: seagreen;
      padding: 10px;
    }

    .warning {
      color: darkred;
      background-color: mistyrose;
      border: 2px dashed darkred;
      padding: 10px;
    }
  </style>
</head>
<body>
  <h1>Three kinds of color</h1>
  <p class="note">White text on a green background</p>
  <p class="warning">Warning: dark red text, light pink background, dashed border</p>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`h1`: החליפו בין הערכים של `color` ושל `background-color` | כותרת בצבע שמנת על רקע כחול-כהה |
| 2 | ב-`h1`: `color: navy` → `color: bananayellow` | הטקסט שחור – צבע שלא קיים = הדפדפן מתעלם. ב-F12 תראו ⚠️ |
| 3 | ב-`h1`: `solid` → `dotted`, ואז `double`, ואז `dashed` | סגנונות מסגרת שונים |
| 4 | ב-`.note`: `seagreen` → `royalblue` | פס כחול במקום ירוק |
| 5 | ב-`.note`: מחקו את השורה `color: white;` | טקסט שחור על ירוק – קשה לקרוא. החזירו |
| 6 | נסו שמות צבעים מהרשימה ב-[htmlcolorcodes.com/color-names](https://htmlcolorcodes.com/color-names/) | מצאו את שלושת השמות שאתם הכי אוהבים |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.


---

## 2. HEX – `#RRGGBB`

### 📖 ההסבר

כל צבע על המסך מורכב משלושה אורות: **אדום, ירוק, כחול**.
ב-HEX כל זוג תווים הוא עוצמה של ערוץ אחד, מ-`00` (כבוי) עד `FF` (מקסימום, 255).

</div>

```
#  FF  80  00
   ↑   ↑   ↑
   R   G   B      →  כתום
```

<div dir="rtl" align="right">

| HEX | מה קורה | צבע |
|-----|----------|-----|
| `#ff0000` | רק אדום | 🟥 |
| `#ffff00` | אדום + ירוק | 🟨 |
| `#000000` | הכול כבוי | ⬛ |
| `#ffffff` | הכול דולק | ⬜ |
| `#808080` | כולם שווים, באמצע | אפור |

**שני טריקים לזכור:**
- **שלושה זוגות שווים = אפור.** `#333` כהה, `#ccc` בהיר.
- **קיצור:** כשכל זוג כפול, אפשר לכתוב 3 תווים: `#ff6600` = `#f60`.

### 🌍 מהעולם האמיתי

כל כלי עיצוב (Figma, Canva, Photoshop) מציג HEX. כשמעצב שולח לכם
"צבע מותג", זה כמעט תמיד HEX. ב-VS Code – רחפו על ריבוע הצבע
שליד הקוד וייפתח בוחר צבעים.

### 🧪 דוגמה להעתקה ולמשחק – ערבוב אורות ב-HEX

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-02-hex.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שמונה ריבועי צבע: אדום, ירוק, כחול, כתום, אפור כהה, אפור בהיר, כתום מקוצר – והריבוע שלכם (סגול). על כל ריבוע כתוב הקוד שלו.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>HEX colors</title>
  <style>
    body { font-family: monospace; padding: 20px; }

    /* helper - puts boxes side by side (display is module 4) */
    .swatch {
      display: inline-block;
      width: 150px;
      height: 80px;
      margin: 5px;
      padding: 8px;
      color: white;
      font-size: 16px;
    }

    /*              #RRGGBB  */
    .s1   { background-color: #ff0000; }                  /* only RED      */
    .s2   { background-color: #00ff00; color: black; }    /* only GREEN    */
    .s3   { background-color: #0000ff; }                  /* only BLUE     */
    .s4   { background-color: #ff8000; }                  /* red + half green = orange */
    .s5   { background-color: #333333; }                  /* equal = gray (dark)  */
    .s6   { background-color: #cccccc; color: black; }    /* equal = gray (light) */
    .s7   { background-color: #f60; }                     /* short for #ff6600    */
    .mine { background-color: #8e44ad; }                  /* YOUR color  <-- CHANGE ME */
  </style>
</head>
<body>
  <div class="swatch s1">#ff0000</div>
  <div class="swatch s2">#00ff00</div>
  <div class="swatch s3">#0000ff</div>
  <div class="swatch s4">#ff8000</div>
  <div class="swatch s5">#333333</div>
  <div class="swatch s6">#cccccc</div>
  <div class="swatch s7">#f60</div>
  <div class="swatch mine">#8e44ad - mine</div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.s1`: `#ff0000` → `#ffff00` (הדליקו גם ירוק) | צהוב! אדום + ירוק = צהוב באור |
| 2 | ב-`.s3`: `#0000ff` → `#ff00ff` | ורוד-סגול (מג׳נטה) – אדום + כחול |
| 3 | ב-`.s5`: נסו `#000000`, `#666666`, `#999999`, `#ffffff` | סולם אפורים משחור ללבן – כל עוד שלושת הזוגות שווים |
| 4 | ב-`.s5`: `#333333` → `#333` | אותו צבע בדיוק – הקיצור עובד כשכל זוג כפול |
| 5 | ב-VS Code: רחפו עם העכבר על הריבוע הקטן שליד `#8e44ad` | נפתח בוחר צבעים! גררו ובחרו צבע – הקוד משתנה לבד |
| 6 | ב-`.mine`: הדביקו צבע מ-[colorhunt.co](https://colorhunt.co) ועדכנו את הטקסט ב-HTML | הריבוע שלכם בצבע שבחרתם |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.


---

## 3. `rgb()` ושקיפות

### 📖 ההסבר

אותו רעיון כמו HEX – רק במספרים עשרוניים 0–255:

</div>

```css
color: #ff6600;
color: rgb(255, 102, 0);        /* אותו צבע בדיוק */

/* ערך רביעי = alpha = שקיפות: 0 שקוף לגמרי, 1 אטום */
background-color: rgba(0, 0, 0, 0.5);   /* שחור חצי-שקוף */
background-color: rgb(0 0 0 / 0.5);     /* כתיב מודרני – אותו דבר */
```

<div dir="rtl" align="right">

### 🌍 מהעולם האמיתי

**כיתוב על תמונה.** כל באנר באתר חדשות, מלון או חנות: תמונה בהירה,
טקסט לבן – ובאמצע פס שחור חצי-שקוף (`rgba(0,0,0,0.5)`) שמציל את הקריאות.
ראו בדוגמה 3, ונסו למצוא את ערך השקיפות הנמוך ביותר שעדיין קריא.

### 🧪 דוגמה להעתקה ולמשחק – כיתוב על תמונה עם `rgba`

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-03-rgba.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** פס כתום, תמונת נוף (אם אין אינטרנט – רקע כחול) עם פס שחור חצי-שקוף ועליו טקסט לבן, ופס כחלחל-שקוף למטה.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>rgb and rgba</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }

    .solid {
      background-color: rgb(255, 102, 0);   /* same as #ff6600 */
      color: white;
      padding: 15px;
    }

    .hero {
      height: 150px;
      padding-top: 150px;
      background-image: url("https://picsum.photos/id/1015/900/400");
      background-size: cover;
      background-color: steelblue;          /* backup if there is no internet */
    }

    .caption {
      background-color: rgba(0, 0, 0, 0.5); /* black, 50% see-through  <-- CHANGE 0.5 */
      color: white;
      padding: 15px;
      font-size: 24px;
    }

    .modern {
      background-color: rgb(0 128 255 / 0.3);   /* modern syntax, same idea */
      padding: 15px;
    }
  </style>
</head>
<body>
  <p class="solid">rgb(255, 102, 0) - the same as #ff6600</p>

  <div class="hero">
    <div class="caption">Text on a photo - readable thanks to rgba</div>
  </div>

  <p class="modern">Modern syntax: rgb(0 128 255 / 0.3)</p>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.caption`: `0.5` → `0` | הפס השחור נעלם לגמרי – הטקסט הלבן קשה לקריאה על התמונה |
| 2 | ב-`.caption`: `0.5` → `1` | פס שחור אטום – לא רואים את התמונה מאחוריו |
| 3 | נסו `0.1`, `0.2`, `0.3`... | מצאו את המספר **הכי נמוך** שעדיין קל לקרוא בו |
| 4 | ב-`.caption`: `rgba(0, 0, 0, 0.5)` → `rgba(255, 255, 255, 0.7)` ו-`color: white` → `color: black` | פס לבן-שקוף עם טקסט שחור – סגנון אחר לגמרי |
| 5 | ב-`.solid`: `rgb(255, 102, 0)` → `rgb(0, 150, 136)` | פס טורקיז |
| 6 | ב-URL של התמונה: `1015` → `1025` (או כל מספר אחר) | תמונה אחרת – בדקו שהכיתוב עדיין קריא |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.


---

## 4. HSL – הדרך האנושית

### 📖 ההסבר

</div>

```css
hsl(גוון, רוויה, בהירות)
hsl(210,  80%,   50%)
```

<div dir="rtl" align="right">

| חלק | טווח | משמעות |
|------|-------|---------|
| **H**ue – גוון | 0–360 | מעלה על גלגל הצבעים: 0 אדום · 120 ירוק · 240 כחול |
| **S**aturation – רוויה | 0%–100% | 0% = אפור · 100% = צבע חי |
| **L**ightness – בהירות | 0%–100% | 0% = שחור · 50% = הצבע "הטהור" · 100% = לבן |

**למה זה הכי שימושי?** תנסו לענות: מה הגרסה הכהה של `#3b82f6`?
ב-HEX – צריך לנחש שלושה מספרים. ב-HSL:

</div>

```css
.btn       { background: hsl(217, 91%, 60%); }
.btn:hover { background: hsl(217, 91%, 50%); }   /* רק L ירד – אותו כחול, כהה יותר */
```

<div dir="rtl" align="right">

### 🌍 מהעולם האמיתי – פלטת מותג

מערכות עיצוב (Tailwind, Bootstrap, Material) בונות לכל צבע **סולם**:
`blue-50`, `blue-100` ... `blue-900`. זה בדיוק **אותו גוון בבהירויות שונות**.
ב-HSL בונים סולם כזה בדקה – בדוגמה 4 החליפו את 210 ב-340 בשלוש התיבות:
פלטה ורודה שלמה, משינוי מספר אחד.

### 🧪 דוגמה להעתקה ולמשחק – סולם צבעים וכפתור – מגוון אחד

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-04-hsl.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** חמישה פסים כחולים מבהיר מאוד ועד כהה מאוד, וכפתור ירוק שמתכהה כשמרחפים עליו.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>HSL</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .shade { padding: 15px; }

    /*            hsl(HUE, SATURATION, LIGHTNESS)
                  same hue (210) - only lightness changes          */
    .shade-1 { background-color: hsl(210, 80%, 92%); }
    .shade-2 { background-color: hsl(210, 80%, 75%); }
    .shade-3 { background-color: hsl(210, 80%, 55%); }
    .shade-4 { background-color: hsl(210, 80%, 35%); color: white; }
    .shade-5 { background-color: hsl(210, 80%, 18%); color: white; }

    .btn {
      background-color: hsl(150, 60%, 35%);
      color: white;
      border: none;
      padding: 12px 24px;
      font-size: 18px;
      margin-top: 15px;
    }
    .btn:hover {
      background-color: hsl(150, 60%, 25%);   /* same color, 10% darker */
    }
  </style>
</head>
<body>
  <div class="shade shade-1">lightness 92%</div>
  <div class="shade shade-2">lightness 75%</div>
  <div class="shade shade-3">lightness 55%</div>
  <div class="shade shade-4">lightness 35%</div>
  <div class="shade shade-5">lightness 18%</div>

  <button class="btn">Hover me</button>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | בחמשת ה-`.shade`: `210` → `340` (בכל החמישה) | פלטה ורודה שלמה – שיניתם רק את הגוון |
| 2 | נסו גוונים: `0` אדום · `30` כתום · `60` צהוב · `120` ירוק · `270` סגול | כל פעם פלטה חדשה ומסודרת |
| 3 | ב-`.shade-3`: `80%` → `0%` (רוויה) | אפור! בלי רוויה אין צבע, לא משנה מה הגוון |
| 4 | ב-`.btn` וגם ב-`.btn:hover`: `150` → `25` | כפתור כתום שמתכהה בריחוף |
| 5 | ב-`.btn:hover`: `25%` → `45%` | עכשיו הכפתור **מתבהר** בריחוף במקום להתכהות |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

> 💡 **הסוד:** ב-HSL לא מנחשים. רוצים כהה יותר? מורידים את המספר האחרון. רוצים צבע אחר? משנים את הראשון.


---

## 5. `opacity` מול שקיפות בצבע

</div>

```css
.a { opacity: 0.5; }                          /* כל האלמנט שקוף: רקע + טקסט + ילדים */
.b { background-color: rgba(255,255,255,0.5); } /* רק הרקע שקוף, הטקסט חד */
```

<div dir="rtl" align="right">

| רוצה... | משתמש ב- |
|----------|-----------|
| רקע שקוף, טקסט קריא | `rgba()` / `hsl(... / 0.5)` |
| שהרכיב כולו ידהה (כפתור מושבת, אנימציית הופעה) | `opacity` |

⚠️ `opacity: 0` **לא מעלים** את האלמנט – הוא עדיין תופס מקום ועדיין לחיץ.

### 🧪 דוגמה להעתקה ולמשחק – שני כרטיסים: אחד מדהה הכול, אחד רק את הרקע

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-05-opacity-vs-alpha.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** רקע סגול-כתום. כרטיס A – גם הטקסט דהוי. כרטיס B – רקע שקוף אבל טקסט חד. כפתור מושבת דהוי, ורווח ריק בין שתי פסקאות (שם מסתתרת תיבה בלתי נראית).

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>opacity vs alpha</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      padding: 20px;
      background-image: linear-gradient(90deg, purple, orange);  /* colorful, so we SEE transparency */
    }
    .card { background-color: white; color: black; padding: 20px; margin: 15px 0; font-size: 20px; }

    .card-a { opacity: 0.5; }                                  /* EVERYTHING fades */
    .card-b { background-color: rgba(255, 255, 255, 0.5); }    /* ONLY the background fades */

    .disabled { opacity: 0.4; padding: 10px 20px; }

    .ghost { opacity: 0; background-color: yellow; padding: 20px; }
    .ghost:hover { opacity: 1; }
  </style>
</head>
<body>
  <div class="card card-a">A - opacity: 0.5 (my text is faded too)</div>
  <div class="card card-b">B - rgba background (my text is sharp)</div>

  <button class="disabled">Disabled button</button>

  <p>Paragraph above the ghost.</p>
  <div class="ghost">Boo! I was here all the time.</div>
  <p>Paragraph below the ghost.</p>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | השוו את הטקסט בכרטיס A ובכרטיס B | ב-A הטקסט אפרפר ודהוי, ב-B הוא שחור וחד – למרות ששני הרקעים שקופים |
| 2 | ב-`.card-a`: `0.5` → `0.2` | הכרטיס כמעט נעלם – **כולל** הטקסט |
| 3 | ב-`.card-b`: `0.5` → `0.9`, ואז `0.2` | הרקע משתנה, הטקסט תמיד נשאר חד |
| 4 | רחפו עם העכבר על הרווח הריק בין שתי הפסקאות | התיבה הצהובה מופיעה! `opacity: 0` לא מעלים – האלמנט עדיין תופס מקום |
| 5 | ב-`body`: `purple, orange` → `teal, pink` | רקע חדש – והשקיפות נראית עליו אחרת |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.


---

## 6. ירושה ו-`currentColor`

- `color` **עובר בירושה** – צובעים את ההורה, וכל הטקסט בפנים מקבל את הצבע.
- `background-color` **לא** עובר בירושה (הילדים שקופים, אז "רואים" דרכם).
- ⚠️ קישורים וכפתורים **לא** יורשים צבע כברירת מחדל → `color: inherit;`.
- `currentColor` = "הצבע של `color` באלמנט הזה". שימושי למסגרות ואייקונים:

</div>

```css
.tag { border: 2px solid currentColor; }
.tag-red  { color: crimson; }     /* טקסט + מסגרת אדומים */
.tag-blue { color: royalblue; }   /* טקסט + מסגרת כחולים */
```

<div dir="rtl" align="right">

### 🧪 דוגמה להעתקה ולמשחק – תגיות צבעוניות עם `currentColor`

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-06-currentcolor.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** תיבה כחולה שכל הטקסט בה כחול (כולל קישור אחד שיורש), ושלוש תגיות – לכל אחת טקסט ומסגרת באותו צבע.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Inheritance and currentColor</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }

    .panel { color: royalblue; border: 2px solid lightgray; padding: 15px; }  /* children inherit color */
    .panel a.fixed { color: inherit; }                                       /* links need "inherit" */

    /* ONE rule for all tags: border = same color as the text */
    .tag {
      display: inline-block;           /* helper - module 4 */
      border: 2px solid currentColor;
      padding: 5px 12px;
      margin: 5px;
      font-weight: bold;
    }
    .tag-red   { color: crimson; }
    .tag-green { color: seagreen; }
    .tag-blue  { color: royalblue; }
  </style>
</head>
<body>
  <div class="panel">
    <p>I am blue because my parent .panel is blue.</p>
    <p>A normal link: <a href="#">I stay the default link color</a></p>
    <p>A fixed link: <a href="#" class="fixed">I inherit the blue</a></p>
  </div>

  <span class="tag tag-red">Sale</span>
  <span class="tag tag-green">In stock</span>
  <span class="tag tag-blue">New</span>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.panel`: `royalblue` → `darkorange` | כל הטקסט בתיבה כתום – כולל הקישור המתוקן |
| 2 | ב-`.tag-red`: `crimson` → `deeppink` | **גם הטקסט וגם המסגרת** ורודים – שינוי אחד |
| 3 | הוסיפו תגית: `<span class="tag tag-gold">VIP</span>` וכלל `.tag-gold { color: goldenrod; }` | תגית רביעית עם מסגרת זהב – בלי לכתוב `border` בכלל |
| 4 | ב-`.tag`: `currentColor` → `black` | כל המסגרות שחורות – זה מה ש-`currentColor` חסך לנו. החזירו |
| 5 | ב-`.panel`: הוסיפו `background-color: lightyellow;` | הרקע לא "עובר" לילדים – הם פשוט שקופים ורואים דרכם |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.


---

## 7. מעברי צבע – Gradients

⚠️ גרדיאנט הוא **תמונה**, לא צבע. לכן: `background` או `background-image` –
**לא** `background-color`.

</div>

```css
/* כיוון: מילים או מעלות */
background: linear-gradient(to left, #f7971e, #ffd200);
background: linear-gradient(45deg, #00c6ff, #0072ff);

/* עצירות: איפה כל צבע נמצא */
background: linear-gradient(90deg, red 0%, gold 70%, green 100%);

/* קו חד – אותה נקודה לשני צבעים */
background: linear-gradient(90deg, navy 50%, gold 50%);

/* מעגלי */
background: radial-gradient(circle at top right, #a5d8ff, #1c3d5a);

/* שתי שכבות: גרדיאנט שקוף מעל תמונה */
background:
  linear-gradient(to top, rgba(0,0,0,0.8), transparent),
  url("hero.jpg") center / cover;
```

<div dir="rtl" align="right">

🛠️ כלי מומלץ: [cssgradient.io](https://cssgradient.io) – בונים בעכבר, מעתיקים קוד.

### 🧪 דוגמה להעתקה ולמשחק – חמישה מעברי צבע

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-07-gradients.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** חמש תיבות: שקיעה כתומה, אלכסון כחול, קשת אדום-זהב-ירוק, פס חד חצי כחול חצי צהוב, ועיגול אור כחול.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Gradients</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }
    .g { height: 90px; margin: 10px 0; padding: 10px; color: white; font-size: 18px; }

    /* a gradient is an IMAGE -> use background, NOT background-color */
    .g1 { background: linear-gradient(to left, #f7971e, #ffd200); }              /* direction in words */
    .g2 { background: linear-gradient(45deg, #00c6ff, #0072ff); }                /* angle */
    .g3 { background: linear-gradient(90deg, red 0%, gold 70%, green 100%); }    /* color stops */
    .g4 { background: linear-gradient(90deg, navy 50%, gold 50%); }              /* hard line */
    .g5 { background: radial-gradient(circle at top right, #a5d8ff, #1c3d5a); }  /* circle */
  </style>
</head>
<body>
  <div class="g g1">1. to left</div>
  <div class="g g2">2. 45deg</div>
  <div class="g g3">3. color stops</div>
  <div class="g g4">4. hard line</div>
  <div class="g g5">5. radial</div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.g1`: `to left` → `to bottom` | השקיעה עכשיו מלמעלה למטה |
| 2 | ב-`.g2`: `45deg` → `135deg`, ואז `180deg` | הכיוון מסתובב כמו מחוג שעון |
| 3 | ב-`.g3`: `gold 70%` → `gold 20%` | הזהב זז שמאלה – העצירה קובעת **איפה** הצבע נמצא |
| 4 | ב-`.g4`: `navy 50%, gold 50%` → `navy 33%, white 33%, white 66%, red 66%` | דגל בשלושה פסים חדים |
| 5 | ב-`.g5`: `top right` → `center` | האור יוצא מהאמצע |
| 6 | ב-`.g2`: `background` → `background-color` | התיבה **לבנה** – גרדיאנט הוא תמונה, לא צבע. החזירו |
| 7 | בנו גרדיאנט ב-[cssgradient.io](https://cssgradient.io), העתיקו והדביקו ל-`.g1` | המעבר שעיצבתם בעצמכם |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.


---

## 8. ניגודיות – האם אפשר לקרוא?

### 📖 ההסבר

**יחס ניגודיות** = כמה הטקסט בולט מהרקע, מ-`1:1` (אותו צבע) עד `21:1` (שחור על לבן).
תקן הנגישות (WCAG, ובישראל גם תקנות הנגישות) דורש:

| טקסט | מינימום (AA) |
|-------|---------------|
| רגיל | **4.5:1** |
| גדול (24px, או 19px מודגש) | **3:1** |

### 🔨 איך בודקים – 10 שניות

1. F12 → בוחרים אלמנט עם טקסט.
2. בלשונית **Styles**, לוחצים על הריבוע הצבעוני שליד `color`.
3. בבוחר הצבעים: **Contrast ratio** עם ✅ או 🚫.
4. 🚫? גוררים את העיגול בבוחר עד שמופיע ✅ – ומעתיקים את הצבע החדש.

### 🌍 מהעולם האמיתי

- **אפור-בהיר-על-לבן** הוא הבאג העיצובי הנפוץ ביותר באינטרנט. "נראה אלגנטי" במסך של המעצב,
  בלתי קריא בטלפון בשמש.
- **אל תסמכו על צבע בלבד.** כ-8% מהגברים עיוורי צבעים אדום-ירוק. הודעת שגיאה צריכה
  גם אייקון (❌) או מילה ("שגיאה:"), לא רק טקסט אדום.

### 🧪 דוגמה להעתקה ולמשחק – ארבע תיבות – מי קריאה?

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-08-contrast.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** ארבע תיבות טקסט. שתיים קשות מאוד לקריאה (אפור-בהיר על לבן, צהוב על לבן), אחת גבולית ואחת מצוינת.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Contrast</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; background-color: white; }
    .box { padding: 15px; margin: 10px 0; font-size: 18px; border: 1px solid #ddd; }

    .bad-1  { color: #cccccc; }                                   /* light gray on white  - FIX ME */
    .bad-2  { color: gold; }                                      /* yellow on white      - FIX ME */
    .meh    { color: white; background-color: #4caf50; }          /* white on light green - FIX ME */
    .good   { color: #222222; background-color: #fffbe6; }        /* dark on cream - OK */
  </style>
</head>
<body>
  <div class="box bad-1">1. Light gray text. Can you read me in the sun?</div>
  <div class="box bad-2">2. Yellow text on white. Hard, right?</div>
  <div class="box meh">3. White on light green. Almost OK...</div>
  <div class="box good">4. Dark text on cream. Easy to read.</div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | **F12** → לחצו על תיבה 1 → **Styles** → לחצו על הריבוע הקטן שליד `color` | נפתח בוחר צבעים עם **Contrast ratio** ו-🚫 |
| 2 | בבוחר: גררו את העיגול למטה (צבע כהה יותר) עד שמופיע ✅ AA | הטקסט קריא. העתיקו את הקוד החדש לקובץ שלכם |
| 3 | עשו את אותו דבר לתיבה 2 ולתיבה 3 | שלוש תיבות עם ✅. בתיבה 3 אפשר גם להכהות את **הרקע** במקום הטקסט |
| 4 | בדקו את תיבה 4 | ✅ כבר עכשיו – יחס גבוה |
| 5 | ב-`body`: `white` → `#111111` | הכול התהפך! עכשיו התיבות הכהות הן הבעיה. בדקו שוב ב-F12 |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

> ✅ **היעד:** כל ארבע התיבות עם ✅ AA (לפחות **4.5:1**). כתבו ליד כל תיקון הערה: `/* was 1.6:1, now 7:1 */`.


---

## 9. 🎮 מגרש המשחקים – פלטה של אתר שלם

[דוגמה 9](examples/09-palette-playground.html) היא דף חנות קטן שכל הצבעים שלו מוגדרים
**במקום אחד** – בבלוק `:root` בראש הקובץ:

</div>

```css
:root {
  --primary: hsl(220, 80%, 50%);
  --accent:  hsl(35, 95%, 55%);
  --bg:      #f8f9fa;
  /* ... */
}
.btn { background: var(--primary); }
```

<div dir="rtl" align="right">

התלמידים משנים **רק** את `:root` – ורואים את כל האתר מחליף מותג, ואפילו עובר למצב כהה.
(משתני CSS נלמדים לעומק ב[מודול 9](../09-modern-css/); כאן מספיק "מגדירים פעם אחת, משתמשים בכל מקום".)

### 🧪 דוגמה להעתקה ולמשחק – חנות קטנה – משנים רק את `:root`

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-09-palette-playground.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** דף חנות קטן: פס עליון כחול, שני כרטיסי מוצר עם מחיר כתום וכפתור כחול, ופוטר כהה.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Palette playground</title>
  <style>
    /* ===== ALL the colors of the site live HERE. Change only this block! ===== */
    :root {
      --primary: hsl(220, 80%, 50%);   /* buttons, top bar */
      --primary-dark: hsl(220, 80%, 38%);
      --accent: hsl(35, 95%, 50%);     /* prices, badges */
      --bg: #f8f9fa;                   /* page background */
      --card: #ffffff;                 /* card background */
      --text: #222222;                 /* normal text */
    }

    /* ===== Below this line: do NOT touch, just watch ===== */
    body   { margin: 0; font-family: Arial, sans-serif; background-color: var(--bg); color: var(--text); }
    header { background-color: var(--primary); color: white; padding: 20px; font-size: 24px; }
    main   { padding: 20px; }
    .card  { background-color: var(--card); border: 2px solid var(--primary); padding: 15px; margin-bottom: 15px; }
    .price { color: var(--accent); font-size: 22px; font-weight: bold; }
    .btn   { background-color: var(--primary); color: white; border: none; padding: 10px 20px; font-size: 16px; }
    .btn:hover { background-color: var(--primary-dark); }
    footer { background-color: var(--text); color: var(--bg); padding: 15px; text-align: center; }
  </style>
</head>
<body>
  <header>My Little Shop</header>
  <main>
    <div class="card">
      <h2>Coffee Mug</h2>
      <p class="price">$12</p>
      <button class="btn">Add to cart</button>
    </div>
    <div class="card">
      <h2>T-Shirt</h2>
      <p class="price">$25</p>
      <button class="btn">Add to cart</button>
    </div>
  </main>
  <footer>Made with CSS variables</footer>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`:root`: ב-`--primary` וב-`--primary-dark`: `220` → `150` | **כל** האתר ירוק: פס עליון, מסגרות, כפתורים |
| 2 | ב-`--accent`: `35` → `340` | המחירים ורודים |
| 3 | **מצב כהה:** `--bg: #121212`, `--card: #1e1e1e`, `--text: #eeeeee` | האתר עובר למצב לילה – בלי לגעת בשורה אחת מתחת ל-`:root` |
| 4 | בחרו פלטה ב-[coolors.co](https://coolors.co) והדביקו את הקודים ב-`:root` | המותג שלכם |
| 5 | הוסיפו כרטיס שלישי ב-HTML (העתיקו `<div class="card">...</div>`) | הכרטיס החדש מקבל מיד את כל הצבעים |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

> 💡 **למה זה קסם:** כל צבע כתוב **פעם אחת**. לקוח מבקש "תחליפו לנו את צבע המותג"? משנים שורה אחת ב-`:root` – והאתר כולו מתעדכן.


---

## 📋 סיכום – הכתיבים

| כתיב | דוגמה | מתי |
|------|--------|------|
| שם | `tomato` | ניסויים, `white`/`black`/`transparent` |
| HEX | `#ff6347` | הכי נפוץ – מה שמגיע מהמעצב |
| rgb | `rgb(255 99 71 / 0.5)` | כשצריך שקיפות |
| hsl | `hsl(9 100% 64%)` | כשבונים פלטה, גוונים ו-hover |

### 🎯 שלושת הדברים שחייבים לזכור

1. `color` = טקסט. `background-color` = רקע. גרדיאנט = `background`.
2. **HSL** = לשנות בהירות בלי לנחש. רוצים כהה יותר? מורידים את L.
3. **בודקים ניגודיות** ב-F12 לפני שמגישים. 4.5:1 לפחות.

---

## 🏋️ תרגילי הכיתה

> קובצי השלד: [`exercises/`](exercises/) · פתרונות מלאים: [`solutions/`](solutions/)
>
> פתחו כל קובץ ב-VS Code, הריצו עם **Live Server**, וערכו עד שהתוצאה
> תואמת את הדרישה. **הציצו בפתרונות רק אחרי שניסיתם.**

### תרגיל 1 – אותו צבע, ארבעה כתיבים 🟢

**קובץ:** [`exercises/ex1-color-formats.html`](exercises/ex1-color-formats.html) ·
[פתרון](solutions/ex1-color-formats.html)

חמש שורות, בכל שורה ארבע תיבות: שם · HEX · `rgb()` · `hsl()`.
צבעו את כולן כך שכל ארבע התיבות בשורה **זהות**. בשורה האחרונה (אפור) –
הסבירו בהערה למה ב-HSL לא משנה איזה גוון כותבים.

**🔗 מתבסס על:** סעיפים [2](#2-hex--rrggbb), [3](#3-rgb-ושקיפות), [4](#4-hsl--הדרך-האנושית)

---

### תרגיל 2 – הצילו את הדף! 🟢

**קובץ:** [`exercises/ex2-fix-the-colors.html`](exercises/ex2-fix-the-colors.html) ·
[פתרון](solutions/ex2-fix-the-colors.html)

דף של סטודיו יוגה עם **6 בעיות צבע**: טקסט שאי אפשר לקרוא, צבעים ש"רועדים",
טקסט לבן על רקע לבן ו-`opacity` שמדהה את הכול. תקנו – **רק ערכי צבע, בלי לגעת ב-HTML** –
וכתבו ליד כל תיקון מה הייתה הבעיה. כל תיקון נבדק ב-F12 (✅ AA).

**🔗 מתבסס על:** סעיפים [3](#3-rgb-ושקיפות), [5](#5-opacity-מול-שקיפות-בצבע), [8](#8-ניגודיות--האם-אפשר-לקרוא)

---

### תרגיל 3 – פלטת מותג ב-HSL 🟡

**קובץ:** [`exercises/ex3-hsl-palette.html`](exercises/ex3-hsl-palette.html) ·
[פתרון](solutions/ex3-hsl-palette.html)

בוחרים גוון אחד, ובונים ממנו: 5 דרגות בהירות, כפתור ראשי ומשני עם hover,
ושלוש הודעות מערכת (הצלחה / אזהרה / שגיאה) באותה "נוסחה" של בהירויות.
בונוס: להחליף גוון – ולספור כמה שורות היה צריך לשנות.

**🔗 מתבסס על:** [סעיף 4 – HSL](#4-hsl--הדרך-האנושית)

---

### תרגיל 4 – באנר: מעברי צבע ושקיפות 🟡

**קובץ:** [`exercises/ex4-gradient-banner.html`](exercises/ex4-gradient-banner.html) ·
[פתרון](solutions/ex4-gradient-banner.html)

באנר לפסטיבל אוכל: גרדיאנט אלכסוני, כיתוב על רקע חצי-שקוף (בלי `opacity`!),
כפתור עם hover שקוף, פס "דגל" עם קווים חדים, וכרטיס VIP עם `radial-gradient`
ומסגרת `currentColor`.

**🔗 מתבסס על:** סעיפים [3](#3-rgb-ושקיפות), [6](#6-ירושה-ו-currentcolor), [7](#7-מעברי-צבע--gradients)

---

### תרגיל 5 – העתיקו ושנו: ערכת צבעים למותג ⭐

**קובץ:** [`exercises/ex5-brand-theme.html`](exercises/ex5-brand-theme.html) ·
[פתרון](solutions/ex5-brand-theme.html) · [פתרון – גרסה כהה](solutions/ex5-brand-theme-dark.html)

דף מסעדה שבו אותו כחול כתוב שש פעמים. מעבירים את כל הצבעים לבלוק `:root`,
מחליפים כל צבע קשיח ב-`var()`, ואז – **בונים מותג משלכם** בשינוי `:root` בלבד.
לסיום: מעתיקים את הקובץ ובונים גרסה כהה.

**🌍 למה זה תרגיל אמיתי:** "תחליפו לנו את צבע המותג" היא אחת הבקשות הנפוצות
ביותר מלקוחות. באתר שבו הצבעים מפוזרים – זה יום עבודה ובאגים.
באתר שבו הם ב-`:root` – זה שתי דקות.

**🔗 מתבסס על:** כל החלק

---

## ✅ צ׳ק-ליסט לפני הגשה

- [ ] כל קובץ נפתח ב-Live Server בלי כללים מסומנים ⚠️ ב-F12.
- [ ] לא השתמשתם ב-`opacity` כשרציתם רק רקע שקוף.
- [ ] גרדיאנטים כתובים ב-`background`, לא ב-`background-color`.
- [ ] כל טקסט עובר ✅ AA בבדיקת הניגודיות.
- [ ] ההערות המבוקשות (תרגילים 1, 2, 3, 4) כתובות בפועל.

---

# 🔤 חלק ב׳ – טיפוגרפיה

> אותה שיטה: 📖 הסבר קצר ← 🧪 דוגמה להעתקה ← 🎮 משחקים. שמרו את הקבצים באותה תיקיית `css-playground`.
>
> 🎯 **מטרות החלק:** לבחור גופן עם רשימת גיבוי · להוסיף גופן מ-Google Fonts · לבחור גודל ב-`rem` ·
> לשלוט במשקל, בגובה שורה ובריווח · ליישר, לקשט ולהוסיף צל לטקסט.

---
---

## 10. `font-family` – בחירת גופן ורשימת גיבוי

### 📖 ההסבר

`font-family` קובע את הגופן. כותבים **רשימה** – אם לגולש אין את הראשון, הדפדפן עובר לבא בתור:

</div>

```css
body { font-family: "Segoe UI", Arial, sans-serif; }
/*                   1st choice   2nd    last resort - ALWAYS at the end */
```

<div dir="rtl" align="right">

| משפחה כללית | איך נראה | דוגמאות |
|---------------|-----------|----------|
| `sans-serif` | נקי, בלי "רגליים" – הכי נפוץ באתרים | Arial, Helvetica |
| `serif` | עם "רגליים" קטנות – עיתון, ספר | Georgia, Times New Roman |
| `monospace` | כל אות באותו רוחב – קוד | Courier New, Consolas |
| `cursive` | כתב יד | Comic Sans MS |

⚠️ שם עם רווח – **במרכאות**: `"Times New Roman"`.

### 🧪 דוגמה להעתקה ולמשחק – `font-family` – בחירת גופן ורשימת גיבוי

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-10-font-family.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** ארבע שורות, כל אחת במשפחת גופנים אחרת: נקי, עיתון, מכונת כתיבה וכתב יד.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>font-family</title>
  <style>
    body { padding: 20px; font-size: 24px; }

    .sans  { font-family: Arial, Helvetica, sans-serif; }
    .serif { font-family: Georgia, "Times New Roman", serif; }
    .mono  { font-family: "Courier New", Consolas, monospace; }
    .hand  { font-family: "Comic Sans MS", cursive; }
  </style>
</head>
<body>
  <p class="sans">Sans-serif: clean, modern websites.</p>
  <p class="serif">Serif: newspapers and books.</p>
  <p class="mono">Monospace: code and typewriters.</p>
  <p class="hand">Cursive: handwriting.</p>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.sans`: `Arial` → `Verdana` | גופן נקי אחר – רחב יותר |
| 2 | ב-`.serif`: `Georgia` → `NoSuchFont` | הדפדפן מדלג ומשתמש ב-"Times New Roman" – בגלל זה רשימת גיבוי |
| 3 | ב-`.mono`: מחקו את המרכאות סביב `Courier New` | עדיין עשוי לעבוד, אבל זה לא תקין – תמיד מרכאות לשם עם רווח |
| 4 | כתבו בכל שורה משפט על עצמכם | בחרו איזה גופן הכי מתאים לכם |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 11. Google Fonts – כל גופן שבעולם, בחינם

### 📖 ההסבר

הגופנים שבמחשב מוגבלים. [Google Fonts](https://fonts.google.com) נותן מאות גופנים בחינם – **כולל בעברית** (Heebo, Rubik, Assistant, Secular One).

**איך מוסיפים – 4 צעדים:**

1. נכנסים ל-[fonts.google.com](https://fonts.google.com) ובוחרים גופן (למשל **Rubik**).
2. לוחצים **Get font** ← **Get embed code**.
3. מעתיקים את שורות ה-`<link>` ומדביקים ב-`<head>`, **לפני** ה-`<style>`.
4. משתמשים בשם ב-CSS: `font-family: "Rubik", sans-serif;`

### 🧪 דוגמה להעתקה ולמשחק – Google Fonts – כל גופן שבעולם, בחינם

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-11-google-fonts.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** כותרת בגופן Rubik מודגש וטקסט בגופן Heebo – בעברית ובאנגלית.

</div>

```html
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Google Fonts</title>

  <!-- 1. the fonts from Google (copied from fonts.google.com) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Heebo:wght@400;700&family=Rubik:wght@700&display=swap" rel="stylesheet">

  <style>
    /* 2. use them */
    h1 { font-family: "Rubik", sans-serif; font-size: 48px; color: #3b5bdb; }
    p  { font-family: "Heebo", sans-serif; font-size: 20px; }
    body { padding: 20px; }
  </style>
</head>
<body>
  <h1>שלום עולם – Hello</h1>
  <p>הטקסט הזה כתוב בגופן Heebo. This text uses Heebo.</p>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`h1`: `"Rubik"` → `"Heebo"` | הכותרת בגופן Heebo |
| 2 | מחקו את שורת ה-`<link href="https://fonts.googleapis.com/css2...">` | הגופנים חוזרים לברירת המחדל – בלי הקישור הדפדפן לא מכיר אותם. החזירו |
| 3 | ב-Google Fonts בחרו **Secular One**, העתיקו את ה-`<link>` שלו והחליפו את הקיים. ב-`h1` כתבו `"Secular One"` | כותרת בגופן עברי חדש שבחרתם בעצמכם |
| 4 | סננו ב-Google Fonts לפי **Language: Hebrew** ונסו עוד גופן | יש עשרות גופנים בעברית |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 12. `font-size` – פיקסלים, `em` ו-`rem`

### 📖 ההסבר

| יחידה | ביחס ל... | מתי |
|--------|-----------|------|
| `px` | קבוע | גבולות דקים, אייקונים |
| `rem` | גודל הגופן של **הדף** (`html`, בד״כ 16px) | ✅ **גודל טקסט – כמעט תמיד** |
| `em` | גודל הגופן של **האב** | ריווח פנימי שגדל עם הטקסט |

</div>

```css
h1 { font-size: 2rem; }     /* 2 x 16 = 32px */
p  { font-size: 1rem; }     /* 16px          */
```

<div dir="rtl" align="right">

**למה `rem` ולא `px`?** גולש עם ראייה חלשה מגדיל בדפדפן את גודל הגופן. עם `rem` – כל האתר גדל איתו. עם `px` – לא.

### 🧪 דוגמה להעתקה ולמשחק – `font-size` – פיקסלים, `em` ו-`rem`

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-12-font-size.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שלוש פסקאות בגדלים שונים, וקופסה מקוננת שבה `em` גדל שוב ושוב.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>font-size</title>
  <style>
    html { font-size: 16px; }                 /* the base for rem  <-- CHANGE ME */
    body { font-family: Arial, sans-serif; padding: 20px; }

    .px  { font-size: 24px; }
    .rem { font-size: 1.5rem; }               /* 1.5 x 16 = 24px */

    /* em: relative to the PARENT - so it grows inside itself */
    .em { font-size: 1.2em; border-left: 3px solid royalblue; padding-left: 10px; }
  </style>
</head>
<body>
  <p class="px">24px - fixed</p>
  <p class="rem">1.5rem - also 24px</p>

  <div class="em">1.2em
    <div class="em">1.2em inside 1.2em
      <div class="em">and again - I keep growing!</div>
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
| 1 | ב-`html`: `16px` → `24px` | שורת ה-`rem` גדלה (וגם ה-em), שורת ה-px לא זזה |
| 2 | ב-`.rem`: `1.5rem` → `3rem` | פי 3 מגודל הבסיס |
| 3 | ב-`.em`: `1.2em` → `0.8em` | כל רמה **קטנה** מהקודמת |
| 4 | בדפדפן: **Ctrl +** כמה פעמים | הכול גדל (זום). **Ctrl 0** מחזיר |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 13. משקל, סגנון וגובה שורה

### 📖 ההסבר

</div>

```css
font-weight: 400;        /* normal  (also: normal)           */
font-weight: 700;        /* bold    (also: bold)             */
font-style: italic;      /* slanted                          */
line-height: 1.6;        /* space between lines - no unit!   */
letter-spacing: 2px;     /* space between letters            */
```

<div dir="rtl" align="right">

**`line-height` הוא הסוד של טקסט נעים לקריאה.** ברירת המחדל (בערך 1.2) צפופה מדי לפסקאות. לטקסט ארוך: **1.5–1.7**.
כותבים **בלי יחידה** (`1.6`, לא `1.6px`) – זה אומר "פי 1.6 מגודל הגופן".

### 🧪 דוגמה להעתקה ולמשחק – משקל, סגנון וגובה שורה

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-13-weight-lineheight.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שתי פסקאות זהות – הימנית צפופה וקשה לקריאה, השמאלית מרווחת ונעימה. מעליהן כותרת עם רווח בין האותיות.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>weight and line-height</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }

    .title {
      font-weight: 700;              /* <-- try 100, 400, 900 */
      letter-spacing: 4px;           /* <-- CHANGE ME */
      text-transform: uppercase;
    }

    .cols { display: flex; gap: 30px; }
    .cols p { flex: 1; font-size: 18px; }
    .tight { line-height: 1; }
    .nice  { line-height: 1.7; }     /* <-- CHANGE ME */

    em { font-style: italic; color: crimson; }
  </style>
</head>
<body>
  <h1 class="title">Easy reading</h1>
  <div class="cols">
    <p class="tight">Tight: line-height 1. Reading a long paragraph like this is tiring. The lines are too close and the eyes jump to the wrong line. <em>Ouch.</em></p>
    <p class="nice">Nice: line-height 1.7. Reading a long paragraph like this is easy. The lines have room to breathe and the eyes find the next line. <em>Ahh.</em></p>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.nice`: `1.7` → `3` | רווח מוגזם – גם זה קשה לקריאה |
| 2 | ב-`.tight`: `1` → `1.5` | הפסקה הצפופה נהיית נעימה |
| 3 | ב-`.title`: `700` → `100`, ואז `900` | דק מאוד ← עבה מאוד (תלוי בגופן) |
| 4 | ב-`.title`: `4px` → `-2px` | האותיות נדחסות זו לזו |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 14. יישור, קישוט וצל לטקסט

### 📖 ההסבר

</div>

```css
text-align: center;               /* left / right / center / justify */
text-decoration: none;            /* removes the line under links    */
text-decoration: underline wavy red;
text-transform: uppercase;        /* UPPERCASE / lowercase / Capitalize */
text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.4);   /* x  y  blur  color */
```

<div dir="rtl" align="right">

🌍 **הכי נפוץ בעולם האמיתי:** `a { text-decoration: none; }` – כמעט כל אתר מוריד את הקו מהקישורים בתפריט.

### 🧪 דוגמה להעתקה ולמשחק – יישור, קישוט וצל לטקסט

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m2-14-text-styles.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** כותרת ממורכזת עם צל, קישורי תפריט בלי קו תחתון, מילה עם קו גלי אדום, וטקסט באותיות גדולות.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>text styles</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; }

    h1 {
      text-align: center;                              /* <-- CHANGE ME */
      font-size: 50px;
      color: gold;
      text-shadow: 3px 3px 0 crimson;                  /* <-- CHANGE ME */
    }

    nav a { text-decoration: none; color: navy; margin: 0 10px; font-weight: bold; }
    nav a:hover { text-decoration: underline; }

    .typo  { text-decoration: underline wavy red; }
    .shout { text-transform: uppercase; letter-spacing: 2px; }
  </style>
</head>
<body>
  <h1>Text Styles</h1>
  <nav><a href="#">Home</a> <a href="#">Blog</a> <a href="#">Contact</a></nav>
  <p>This word is spelled wrong: <span class="typo">recieve</span>.</p>
  <p class="shout">this sentence was written in small letters</p>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`h1`: `center` → `right` | הכותרת עוברת לימין |
| 2 | ב-`h1`: `3px 3px 0 crimson` → `0 0 15px orange` | אפקט "ניאון" זוהר |
| 3 | ב-`nav a`: מחקו את `text-decoration: none;` | הקו התחתון חוזר לכל הקישורים |
| 4 | ב-`.shout`: `uppercase` → `capitalize` | רק האות הראשונה בכל מילה גדולה |
| 5 | כתבו את השם שלכם בכותרת ונסו צל בצבע אחר | לוגו טקסט אישי |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## ✅ מה הלאה?

| שלב | איפה |
|------|------|
| 1️⃣ העתיקו את תשע הדוגמאות ועשו כל `TRY IT` | [`examples/`](examples/) |
| 2️⃣ פתרו את התרגילים | [`exercises/`](exercises/) |
| 3️⃣ השוו לפתרונות | [`solutions/`](solutions/) |
| 4️⃣ ענו על שאלות החזרה | [quiz.md](quiz.md) |
| 5️⃣ תרגלו עין לצבע | [Color Hunt](https://colorhunt.co) · [Coolors](https://coolors.co) |

[⬅ הקודם: מבוא וסלקטורים](../01-intro-selectors/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: מודול הקופסה ➡](../03-box-model/)

</div>
