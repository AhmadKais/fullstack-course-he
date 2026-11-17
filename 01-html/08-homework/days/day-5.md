<div dir="rtl" align="right">

# 5️⃣ יום 5 – טופס הרשמה, בדיקה סופית והגשה

> **היום בונים:** טופס "הצטרפו למועדון" עם 10 שדות, ואז בודקים את כל הדף ומגישים.
> **זמן:** כשעה וחצי · **נקודות:** 20 · **חוזר על:** מודול 5

**הטופס ייראה בערך כך:**

```
הצטרפו למועדון
┌ פרטים אישיים ─────────────┐
│ שם מלא:    [__________]   │
│ אימייל:    [__________]   │
│ טלפון:     [__________]   │
│ סיסמה:     [__________]   │
│ תאריך לידה: [__/__/____]  │
└───────────────────────────┘
┌ ההעדפות שלי ──────────────┐
│ רמה: ○ מתחיל ○ מתקדם      │
│ ...                       │
└───────────────────────────┘
[שליחה] [ניקוי]
```

---

## שלב 1: המעטפת של הטופס (5 דקות)

בתוך `<section id="join">`, מתחת ל-`h2`:

```html
<form action="https://httpbin.org/post" method="post">

  <!-- כאן יבואו שתי קבוצות השדות -->

  <button type="submit">שליחה</button>
  <button type="reset">ניקוי</button>
</form>
```

> 🧠 `action` = **לאן** הנתונים נשלחים. `httpbin.org` הוא אתר בדיקות שמחזיר לכם את מה ששלחתם.
> `method="post"` = שולחים "במעטפה סגורה", לא בכתובת הדף.

---

## שלב 2: הנוסחה של כל שדה (קראו לפני שממשיכים!)

**כל** שדה בטופס בנוי מאותם 3 חלקים:

```html
<label for="full-name">שם מלא:</label>
<input type="text" id="full-name" name="full-name">
<br>
```

| חלק | למה |
|------|------|
| `<label for="X">` | הטקסט שליד השדה |
| `id="X"` | **חייב להיות זהה** ל-`for`. כך לחיצה על הטקסט מכניסה לשדה. |
| `name="X"` | השם שבו השדה נשלח לשרת. בלי `name` – השדה **לא נשלח**! |

> 💡 **טריק:** תנו ל-`for`, ל-`id` ול-`name` את **אותו שם**. כך לא תתבלבלו.
> ✅ **בדיקה אחרי כל שדה:** לחצו על הטקסט של ה-label. הסמן קפץ לתוך השדה? מצוין.

---

## שלב 3: קבוצה 1 – פרטים אישיים (25 דקות)

עטפו את השדות ב-`<fieldset>` עם כותרת `<legend>`. בנו את **5 השדות** האלה, לפי הסדר:

```html
<fieldset>
  <legend>פרטים אישיים</legend>

  <label for="full-name">שם מלא:</label>
  <input type="text" id="full-name" name="full-name"
         required minlength="2" maxlength="40" placeholder="למשל: דנה כהן">
  <br>

  <label for="email">אימייל:</label>
  <input type="email" id="email" name="email" required placeholder="name@example.com">
  <br>

  <label for="phone">טלפון נייד:</label>
  <input type="tel" id="phone" name="phone"
         pattern="05[0-9]{8}" placeholder="0501234567">
  <br>

  <label for="password">סיסמה:</label>
  <input type="password" id="password" name="password" required minlength="8">
  <br>

  <label for="birthday">תאריך לידה:</label>
  <input type="date" id="birthday" name="birthday" min="1940-01-01" max="2015-12-31">
</fieldset>
```

**מה כל תכונת ולידציה עושה:**

| תכונה | המשמעות | מה קורה כשטועים |
|--------|-----------|-------------------|
| `required` | חובה למלא | "Please fill out this field" |
| `minlength="2"` / `maxlength="40"` | מינימום / מקסימום **תווים** | לא מאפשר לשלוח |
| `min` / `max` | ערך מינימלי / מקסימלי (מספר, תאריך) | לא מאפשר לשלוח |
| `pattern="05[0-9]{8}"` | "05" ואחריו בדיוק 8 ספרות | "Please match the requested format" |
| `placeholder` | טקסט דוגמה אפור בתוך השדה | – |

---

## שלב 4: קבוצה 2 – ההעדפות שלי (35 דקות)

`fieldset` **שני**, עם **5 סוגי שדות** נוספים. שנו את התוכן כך שיתאים לנושא שלכם:

### 4א. בחירה אחת מכמה: `radio`

כל כפתורי ה-radio באותה קבוצה – עם **אותו `name`**, אבל `id` ו-`value` **שונים**:

```html
<p>מה הרמה שלכם?</p>
<input type="radio" id="level-1" name="level" value="beginner" required>
<label for="level-1">מתחיל</label>
<input type="radio" id="level-2" name="level" value="advanced">
<label for="level-2">מתקדם</label>
<br>
```

### 4ב. תיבת סימון: `checkbox`

```html
<input type="checkbox" id="newsletter" name="newsletter" value="yes">
<label for="newsletter">אני רוצה לקבל עדכונים במייל</label>
<br>
```

### 4ג. רשימה נפתחת: `select` עם קבוצות

```html
<label for="favorite">הגזע האהוב עליי:</label>
<select id="favorite" name="favorite">
  <optgroup label="שיער קצר">
    <option value="siamese">סיאמי</option>
    <option value="british">בריטי</option>
  </optgroup>
  <optgroup label="שיער ארוך">
    <option value="persian">פרסי</option>
    <option value="maine-coon">מיין קון</option>
  </optgroup>
</select>
<br>
```

### 4ד. שדה עם הצעות: `datalist`

המשתמש יכול לבחור מההצעות **או** לכתוב משהו משלו. ה-`list` חייב להיות זהה ל-`id` של ה-`datalist`:

```html
<label for="city">עיר מגורים:</label>
<input type="text" id="city" name="city" list="cities">
<datalist id="cities">
  <option value="תל אביב">
  <option value="ירושלים">
  <option value="חיפה">
  <option value="באר שבע">
</datalist>
<br>
```

### 4ה. מספר, טווח, צבע, הודעה

```html
<label for="age">גיל החתול:</label>
<input type="number" id="age" name="age" min="0" max="30">
<br>

<label for="love">כמה אתם אוהבים חתולים (1–10)?</label>
<input type="range" id="love" name="love" min="1" max="10">
<br>

<label for="color">הצבע האהוב עליכם:</label>
<input type="color" id="color" name="color">
<br>

<label for="message">ספרו לנו עוד:</label>
<br>
<textarea id="message" name="message" rows="4" cols="40" maxlength="500"
          placeholder="כתבו כאן..."></textarea>
```

> ✅ **ספירה:** text, email, tel, password, date, radio, checkbox, number, range, color = **10 סוגים** של `input`.
> החובה היא **8 לפחות**, אז יש לכם גם מרווח לטעויות.

---

## שלב 5: בודקים שהטופס עובד (10 דקות)

עשו את 4 הבדיקות האלה בדפדפן:

1. לחצו **שליחה** כשהטופס ריק. ← צריכה להופיע הודעה "Please fill out this field".
2. כתבו בטלפון `123` ולחצו שליחה. ← צריכה להופיע הודעה על פורמט לא נכון.
3. מלאו הכל נכון ולחצו שליחה. ← עוברים לדף של httpbin, ובו (תחת `"form"`) רואים את מה שכתבתם.
4. חזרו אחורה ולחצו **ניקוי**. ← כל השדות מתרוקנים.

---

## 🏁 בדיקה סופית של כל הדף (20 דקות)

לפני ההגשה עוברים על **כל** הרשימה:

- [ ] **[🔍 הבודק](../checker.html)**: בחרו **"כל הימים"**. הכל ירוק?
- [ ] **[W3C Validator](https://validator.w3.org/#validate_by_input)**: העתיקו את כל הקוד ולחצו Check. המטרה: **0 errors**.
  (שגיאה באנגלית שאתם לא מבינים? העתיקו את השורה שלה ובדקו באיזו שורה בקובץ היא.)
- [ ] **מקלדת בלבד:** רעננו את הדף, ולחצו רק <kbd>Tab</kbd>. הדבר הראשון שמסומן הוא "דלג לתוכן"? מגיעים לכל קישור ולכל שדה?
- [ ] **כל הקישורים:** לחצו על **כל** קישור בדף. אף אחד לא שבור?
- [ ] **Lighthouse:** <kbd>F12</kbd> ← לשונית Lighthouse ← סמנו רק Accessibility ← Analyze. המטרה: **90 ומעלה**.
- [ ] **אין TODO:** <kbd>Ctrl</kbd>+<kbd>F</kbd> ב-VS Code, חפשו `TODO`. נשארו רק ההערות של הימים, בלי משימות פתוחות?

---

## 📦 הגשה

1. ודאו שהתיקייה נראית כך:
   ```
   homework-html-dana/
   ├── index.html
   ├── images/   (3 תמונות לפחות)
   └── media/
       └── captions-he.vtt
   ```
2. קליק ימני על **התיקייה** ← Compress / Send to ← Compressed (zip) folder.
3. העלו את קובץ ה-zip למקום שהמרצה ביקש (או שלחו קישור ל-GitHub).

---

## 🚨 טעויות נפוצות היום

| הטעות | איך מתקנים |
|--------|-------------|
| לחיצה על ה-label לא עושה כלום | ה-`for` וה-`id` לא זהים. בדקו אות-אות. |
| אפשר לסמן שני radio ביחד | חסר להם **אותו** `name`. |
| ב-httpbin חסר שדה | לשדה הזה אין `name`. |
| ההצעות של datalist לא מופיעות | ה-`list` של ה-input לא זהה ל-`id` של ה-datalist. |
| השליחה עוברת גם כשהשדה ריק | חסר `required`. |
| יש שני `id` זהים בדף | כל `id` חייב להיות **ייחודי** בכל הדף. |

**נתקעתם?**
[מודול 5 – תרגיל 1](../../05-forms/exercises/ex1-login.html) ·
[מודול 5 – תרגיל 4](../../05-forms/exercises/ex4-pizza-order.html) ·
[מודול 5 – תרגיל 5](../../05-forms/exercises/ex5-loan-application.html)

---

## ✅ רשימת בדיקה – יום 5

- [ ] `form` עם `action` ו-`method`
- [ ] 2 `fieldset`, לכל אחד `legend`
- [ ] לכל שדה `label for` שמתאים ל-`id`
- [ ] לפחות 8 סוגי `input` שונים
- [ ] קבוצת `radio` עם אותו `name`
- [ ] `select` + `optgroup` + `option`
- [ ] `input list` + `datalist`
- [ ] `textarea`
- [ ] `required`, `minlength`/`maxlength`, `min`/`max`, `pattern`, `placeholder`
- [ ] כפתורי `submit` ו-`reset`
- [ ] הבדיקה הסופית עברה, והעבודה הוגשה 🎉

**איך מחלקים את 20 הנקודות:** 10 שדות מחוברים ל-label (8) · ולידציה שעובדת בפועל (6) · fieldset, select, datalist, כפתורים (6)

---

⬅️ [יום 4](day-4.md) &nbsp;·&nbsp; 🏠 [חזרה להוראות הכלליות](../)

</div>
