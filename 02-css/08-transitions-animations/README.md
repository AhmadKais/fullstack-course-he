<div dir="rtl" align="right">

# מודול 8 – מעברים ואנימציות

[⬅ הקודם: עיצוב רספונסיבי](../07-responsive/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: CSS מודרני ➡](../09-modern-css/)

---

## 🎯 מטרות המודול

1. להוסיף מעבר חלק עם `transition`.
2. להזיז, להגדיל ולסובב עם `transform`.
3. לבנות כרטיס עם אפקט ריחוף מקצועי.
4. ליצור אנימציה עצמאית עם `@keyframes`.
5. לבנות ספינר טעינה ותוכן שנכנס בהדרגה.
6. להנפיש רק `transform` ו-`opacity`, ולכבד `prefers-reduced-motion`.

> 🧭 **איך עובדים במודול הזה: מעתיקים, פותחים, משחקים.**
> כל נושא בנוי כך: 📖 הסבר קצר ← 🧪 **דוגמה להעתקה ולמשחק** – קובץ HTML שלם שמעתיקים כמו שהוא,
> עם הוראות צעד-אחר-צעד ← 🎮 טבלת **"עכשיו שחקו"**: שינוי אחד בכל פעם, שומרים (**Ctrl+S**), ורואים מה קרה.
> **לפני שמתחילים:** ודאו שיש לכם תיקייה בשם `css-playground` – כל הדוגמאות נשמרות בה.
>
> 🏗️ **הפרויקט המתמשך:** אחרי המודול בונים בכיתה את [שלב 15 – מעברים ואנימציות](../../00-class-project/steps/step-15-css-animations/) של אתר קפה עתיד.

## 🗂️ הנושאים והדוגמאות

| # | נושא | קובץ הדוגמה |
|---|------|--------------|
| 1 | `transition` – שינוי חלק במקום קפיצה | `m8-01-transition.html` |
| 2 | `transform` – להזיז, להגדיל, לסובב | `m8-02-transform.html` |
| 3 | כרטיס שקופץ בריחוף – אפקט מקצועי | `m8-03-hover-card.html` |
| 4 | `@keyframes` – אנימציה שרצה לבד | `m8-04-keyframes.html` |
| 5 | אנימציית טעינה וכניסה לדף | `m8-05-loader-fade.html` |
| 6 | ביצועים ונגישות – מה מותר להנפיש | `m8-06-performance.html` |

---
---

## 1. `transition` – שינוי חלק במקום קפיצה

### 📖 ההסבר

בלי `transition`, כשמרחפים על כפתור הצבע **קופץ** מיד. עם `transition` – הוא **מחליק** לאט.

</div>

```css
.btn {
  background-color: royalblue;
  transition: background-color 0.3s ease;   /* WHAT  HOW-LONG  HOW */
}
.btn:hover {
  background-color: crimson;
}
```

<div dir="rtl" align="right">

| חלק | מה זה | דוגמאות |
|------|--------|----------|
| מאפיין | מה משתנה בהדרגה | `background-color`, `all` |
| זמן | כמה זמן | `0.3s` (שניות), `300ms` |
| קצב | איך מאיץ/מאט | `ease`, `linear`, `ease-in`, `ease-out` |

⚠️ **ה-`transition` נכתב על המצב הרגיל**, לא על ה-`:hover` – ככה הוא עובד גם בכניסה וגם ביציאה.

### 🧪 דוגמה להעתקה ולמשחק – `transition` – שינוי חלק במקום קפיצה

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m8-01-transition.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שני כפתורים. רחפו: השמאלי קופץ מיד לאדום, הימני מחליק לאט.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>transition</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 40px; }
    .btn {
      background-color: royalblue;
      color: white;
      border: none;
      padding: 15px 30px;
      font-size: 18px;
      border-radius: 8px;
      margin: 10px;
    }
    .btn:hover { background-color: crimson; }

    .smooth { transition: background-color 0.5s ease; }   /* <-- CHANGE 0.5s */
  </style>
</head>
<body>
  <button class="btn">No transition</button>
  <button class="btn smooth">With transition</button>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.smooth`: `0.5s` → `2s` | מעבר איטי מאוד – רואים בבירור את השינוי |
| 2 | ב-`.btn:hover`: הוסיפו `border-radius: 30px;` | בכפתור הימני הפינות **קופצות** – כי ה-transition רק על צבע |
| 3 | ב-`.smooth`: `background-color` → `all` | עכשיו גם הפינות מתעגלות בהדרגה |
| 4 | ב-`.smooth`: `ease` → `linear`, ואז `ease-in` | תחושה שונה של אותה תנועה |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 2. `transform` – להזיז, להגדיל, לסובב

### 📖 ההסבר

`transform` משנה את **הצורה והמיקום** של אלמנט – בלי להזיז את השכנים שלו.

</div>

```css
transform: translateY(-10px);   /* move up 10px         */
transform: scale(1.2);          /* grow to 120%         */
transform: rotate(15deg);       /* rotate 15 degrees    */
transform: translateY(-10px) scale(1.1);   /* combine - with a SPACE */
```

<div dir="rtl" align="right">

💡 **שילוב `transform` + `transition` = 90% מהאנימציות באתרים.**

### 🧪 דוגמה להעתקה ולמשחק – `transform` – להזיז, להגדיל, לסובב

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m8-02-transform.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** ארבעה ריבועים צבעוניים. רחפו על כל אחד – הוא עולה, גדל, מסתובב או עושה הכול ביחד.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>transform</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 40px; }
    .box {
      display: inline-block;
      width: 120px;
      height: 120px;
      margin: 20px;
      color: white;
      font-size: 18px;
      text-align: center;
      line-height: 120px;
      border-radius: 10px;
      transition: transform 0.4s ease;
    }
    .up     { background-color: royalblue; }
    .grow   { background-color: seagreen; }
    .spin   { background-color: darkorange; }
    .combo  { background-color: crimson; }

    .up:hover    { transform: translateY(-20px); }   /* <-- CHANGE ME */
    .grow:hover  { transform: scale(1.3); }
    .spin:hover  { transform: rotate(45deg); }
    .combo:hover { transform: translateY(-20px) scale(1.2) rotate(-10deg); }
  </style>
</head>
<body>
  <div class="box up">move up</div>
  <div class="box grow">grow</div>
  <div class="box spin">rotate</div>
  <div class="box combo">all three</div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.up:hover`: `-20px` → `20px` | הריבוע יורד במקום לעלות |
| 2 | ב-`.grow:hover`: `1.3` → `0.7` | הריבוע **מתכווץ** |
| 3 | ב-`.spin:hover`: `45deg` → `360deg` | סיבוב שלם |
| 4 | ב-`.box`: `0.4s` → `1.5s` | הכול לאט – הילוך איטי |
| 5 | ב-`.box`: מחקו את שורת ה-`transition` | הכול קופץ מיד, בלי תנועה |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 3. כרטיס שקופץ בריחוף – אפקט מקצועי

### 📖 ההסבר

מחברים `transition` + `transform` + `box-shadow` (צל) לאפקט שתראו כמעט בכל חנות אונליין:
הכרטיס **עולה מעט** והצל שלו **גדל** – כאילו הרמתם אותו מהשולחן.

</div>

```css
.card { transition: transform 0.3s, box-shadow 0.3s; }
.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.2);   /* x  y  blur  color */
}
```

<div dir="rtl" align="right">

### 🧪 דוגמה להעתקה ולמשחק – כרטיס שקופץ בריחוף – אפקט מקצועי

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m8-03-hover-card.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שלושה כרטיסי מוצר לבנים על רקע אפור. כשמרחפים – הכרטיס עולה, הצל מתחזק והתמונה מתקרבת מעט.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>hover card</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: Arial, sans-serif; padding: 40px; background-color: #eeeeee; }
    .cards { display: flex; gap: 25px; flex-wrap: wrap; }

    .card {
      width: 220px;
      background-color: white;
      border-radius: 12px;
      overflow: hidden;                                  /* keeps the zoomed image inside */
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
    .card:hover {
      transform: translateY(-8px);                       /* <-- CHANGE ME */
      box-shadow: 0 12px 24px rgba(0, 0, 0, 0.2);
    }

    .card img { width: 100%; height: 150px; object-fit: cover; display: block; transition: transform 0.5s; }
    .card:hover img { transform: scale(1.1); }
    .card h3 { margin: 15px; }
    .card p  { margin: 0 15px 15px; color: gray; }
  </style>
</head>
<body>
  <div class="cards">
    <div class="card"><img src="https://picsum.photos/id/292/400/300" alt=""><h3>Pasta</h3><p>$14</p></div>
    <div class="card"><img src="https://picsum.photos/id/312/400/300" alt=""><h3>Salad</h3><p>$9</p></div>
    <div class="card"><img src="https://picsum.photos/id/429/400/300" alt=""><h3>Dessert</h3><p>$7</p></div>
  </div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`.card:hover`: `-8px` → `-20px` | הכרטיס קופץ גבוה |
| 2 | ב-`.card:hover`: `0 12px 24px` → `0 25px 50px` | צל ענק ומרחף |
| 3 | ב-`.card:hover img`: `1.1` → `1.4` | התמונה מתקרבת הרבה |
| 4 | ב-`.card`: מחקו את `overflow: hidden;` | התמונה המוגדלת יוצאת מהכרטיס. החזירו |
| 5 | החליפו את המנות במוצרים / תחביבים שלכם | חנות קטנה עם אנימציה מקצועית |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 4. `@keyframes` – אנימציה שרצה לבד

### 📖 ההסבר

`transition` צריך "טריגר" (כמו hover). **`@keyframes`** היא אנימציה שרצה **לבד**, אפילו בלי שנוגעים.

**שני שלבים:** 1. מגדירים את התנועה ונותנים לה שם. 2. מחברים אותה לאלמנט.

</div>

```css
/* 1. define - a name + the steps */
@keyframes bounce {
  0%   { transform: translateY(0); }
  50%  { transform: translateY(-40px); }
  100% { transform: translateY(0); }
}

/* 2. use it */
.ball { animation: bounce 1s ease-in-out infinite; }
/*                 name   time  speed        how many times */
```

<div dir="rtl" align="right">

### 🧪 דוגמה להעתקה ולמשחק – `@keyframes` – אנימציה שרצה לבד

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m8-04-keyframes.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** כדור אדום שקופץ למעלה-למטה בלי הפסקה, ולב שפועם.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>keyframes</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 60px; display: flex; gap: 80px; align-items: flex-end; }

    @keyframes bounce {
      0%   { transform: translateY(0); }
      50%  { transform: translateY(-60px); }       /* <-- CHANGE ME */
      100% { transform: translateY(0); }
    }

    @keyframes pulse {
      0%   { transform: scale(1); }
      50%  { transform: scale(1.3); }
      100% { transform: scale(1); }
    }

    .ball {
      width: 60px;
      height: 60px;
      border-radius: 50%;
      background-color: crimson;
      animation: bounce 1s ease-in-out infinite;  /* <-- CHANGE 1s */
    }

    .heart {
      font-size: 60px;
      animation: pulse 0.8s infinite;
    }
  </style>
</head>
<body>
  <div class="ball"></div>
  <div class="heart">❤️</div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | ב-`bounce` 50%: `-60px` → `-150px` | הכדור קופץ גבוה מאוד |
| 2 | ב-`.ball`: `1s` → `0.3s` | קפיצות מהירות ומטורפות |
| 3 | ב-`.ball`: `infinite` → `3` | הכדור קופץ 3 פעמים ונעצר |
| 4 | הוסיפו ל-`bounce` ב-50%: `background-color: gold;` | הכדור מחליף צבע באוויר |
| 5 | ב-HTML: החליפו את ❤️ ב-⭐ או 🔔 | אייקון פועם משלכם |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 5. אנימציית טעינה וכניסה לדף

### 📖 ההסבר

עוד מאפייני אנימציה שימושיים:

| מאפיין | מה עושה | דוגמה |
|---------|----------|--------|
| `animation-delay` | מחכה לפני שמתחיל | `0.5s` |
| `animation-fill-mode: forwards` | נשאר במצב הסופי אחרי שנגמר | |
| `animation-direction: alternate` | הלוך ושוב | |

🌍 **בעולם האמיתי:** עיגול טעינה (spinner) ותוכן ש"נכנס" לדף בהדרגה – שניהם `@keyframes`.

### 🧪 דוגמה להעתקה ולמשחק – אנימציית טעינה וכניסה לדף

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m8-05-loader-fade.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** עיגול טעינה שמסתובב, ומתחתיו שלוש שורות שנכנסות לדף אחת אחרי השנייה – עולות ומופיעות.

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>loader and fade in</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 40px; }

    /* SPINNER */
    @keyframes spin { to { transform: rotate(360deg); } }
    .spinner {
      width: 50px;
      height: 50px;
      border: 6px solid #dddddd;
      border-top-color: royalblue;      /* only the top is colored */
      border-radius: 50%;
      animation: spin 1s linear infinite;
    }

    /* FADE IN + UP */
    @keyframes fade-up {
      from { opacity: 0; transform: translateY(30px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    .line {
      opacity: 0;                        /* hidden before it starts */
      animation: fade-up 0.8s ease forwards;
      font-size: 24px;
      margin: 15px 0;
    }
    .line-2 { animation-delay: 0.5s; }   /* <-- CHANGE ME */
    .line-3 { animation-delay: 1s; }
  </style>
</head>
<body>
  <div class="spinner"></div>
  <p class="line line-1">Welcome</p>
  <p class="line line-2">to my</p>
  <p class="line line-3">website!</p>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | רעננו את הדף (**F5**) | השורות נכנסות שוב אחת אחרי השנייה |
| 2 | ב-`.line-3`: `1s` → `3s` | השורה האחרונה מחכה הרבה |
| 3 | ב-`.line`: מחקו את `forwards` | השורות מופיעות – ונעלמות שוב בסוף! `forwards` משאיר אותן |
| 4 | ב-`.spinner`: `royalblue` → `crimson` ו-`1s` → `0.5s` | ספינר אדום ומהיר |
| 5 | ב-`fade-up`: `translateY(30px)` → `translateX(-100px)` | השורות נכנסות מהצד |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 6. ביצועים ונגישות – מה מותר להנפיש

### 📖 ההסבר

**מהיר וחלק ✅:** `transform` ו-`opacity`. הדפדפן מזיז אותם בלי לחשב מחדש את הדף.
**איטי וקופצני ❌:** `width`, `height`, `top`, `left`, `margin`. כל פריים – הדפדפן מחשב את כל הדף מחדש.

**נגישות:** לחלק מהאנשים תנועה גורמת לסחרחורת. יש הגדרה במערכת ההפעלה "הפחת תנועה", וצריך לכבד אותה:

</div>

```css
@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; transition: none !important; }
}
```

<div dir="rtl" align="right">

🔍 **לבדיקה:** **F12** → **Ctrl+Shift+P** → הקלידו `reduced motion` → **Emulate CSS prefers-reduced-motion: reduce**.

### 🧪 דוגמה להעתקה ולמשחק – ביצועים ונגישות – מה מותר להנפיש

**📋 מה עושים – שלב אחר שלב:**

1. ב-VS Code, בתוך תיקיית התרגול שלכם (`css-playground`): **File → New File**.
2. שמרו את הקובץ בשם **`m8-06-performance.html`** (חשוב: הסיומת `.html`).
3. בקוד שלמטה – לחצו על כפתור ההעתקה 📋 שבפינה העליונה (או סמנו הכול והעתיקו עם **Ctrl+C**).
4. הדביקו בקובץ הריק (**Ctrl+V**) ושמרו (**Ctrl+S**).
5. קליק ימני על הקובץ → **Open with Live Server**. הדף ייפתח בדפדפן.

**👀 מה אמורים לראות:** שני ריבועים זזים הלוך ושוב: הכחול עם `transform` (חלק), הכתום עם `left` (אותה תנועה, פחות יעיל).

</div>

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>performance</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 40px; }
    .track { position: relative; height: 80px; margin-bottom: 20px; background-color: #f4f4f4; }
    .sq { position: absolute; width: 60px; height: 60px; top: 10px; left: 0; color: white; font-size: 12px; text-align: center; line-height: 60px; }

    @keyframes move-good { to { transform: translateX(300px); } }   /* GOOD: transform */
    @keyframes move-bad  { to { left: 300px; } }                    /* BAD: left */

    .good { background-color: royalblue;  animation: move-good 1.5s ease-in-out infinite alternate; }
    .bad  { background-color: darkorange; animation: move-bad  1.5s ease-in-out infinite alternate; }

    /* respect users who asked for less motion */
    @media (prefers-reduced-motion: reduce) {
      * { animation: none !important; transition: none !important; }
    }
  </style>
</head>
<body>
  <div class="track"><div class="sq good">transform</div></div>
  <div class="track"><div class="sq bad">left</div></div>
</body>
</html>
```

<div dir="rtl" align="right">

**🎮 עכשיו שחקו!** כל שורה בטבלה = שינוי אחד. משנים → שומרים (**Ctrl+S**) → מסתכלים בדפדפן.
(Live Server מרענן לבד. לא קרה כלום? בדקו ששמרתם.)

| # | מה משנים בקוד | מה יקרה בדפדפן |
|---|----------------|-----------------|
| 1 | הפעילו את "Emulate prefers-reduced-motion: reduce" לפי ההוראות למעלה | שני הריבועים עוצרים. כבו – וחוזרים לזוז |
| 2 | ב-`.good`: `alternate` → מחקו את המילה | הריבוע קופץ חזרה להתחלה בכל סיבוב, במקום לחזור בהדרגה |
| 3 | `300px` → `600px` בשני ה-keyframes | תנועה ארוכה יותר |
| 4 | **F12** → **Performance** → הקליטו 3 שניות | מתקדמים: רואים כמה עבודה כל אנימציה דורשת מהדפדפן |

> 🎨 **תורכם:** אחרי הטבלה – החליפו את כל הטקסטים בטקסטים שלכם (שם, תחביב, קבוצה אהובה)
> ואת כל הצבעים בצבעים שאתם אוהבים. **אי אפשר לשבור כלום** – במקרה הכי גרוע מעתיקים שוב.

---
---

## 🎯 שלושת הדברים שחייבים לזכור

1. `transition` כותבים על המצב **הרגיל**, לא על `:hover`.
2. `transition` צריך טריגר. `@keyframes` רץ לבד.
3. מנפישים רק `transform` ו-`opacity`.

---

## ✅ מה הלאה?

| שלב | איפה |
|------|------|
| 1️⃣ ודאו שעשיתם את **כל** הדוגמאות וכל שורה בטבלאות "עכשיו שחקו" | למעלה בדף הזה |
| 2️⃣ בנו בכיתה את שלב הפרויקט | [שלב 15 – מעברים ואנימציות](../../00-class-project/steps/step-15-css-animations/) |

[⬅ הקודם: עיצוב רספונסיבי](../07-responsive/) | [חזרה לחלק ה-CSS](../) | [תוכן העניינים](../../README.md) | [הבא: CSS מודרני ➡](../09-modern-css/)

</div>
