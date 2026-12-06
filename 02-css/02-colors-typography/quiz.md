<div dir="rtl" align="right">

# 📝 שאלות חזרה – מודול 2, חלק א׳: צבעים

**פתרונות:** [quiz-solutions.md](quiz-solutions.md)

---

## חלק א׳ – אמריקאיות

**1.** איזה מאפיין צובע את **הטקסט** של אלמנט?
- א. `background-color` &nbsp; ב. `color` &nbsp; ג. `text-color` &nbsp; ד. `font-color`

**2.** מה הצבע `#00ff00`?
- א. אדום &nbsp; ב. כחול &nbsp; ג. ירוק &nbsp; ד. שחור

**3.** איזה מהבאים **אינו** אפור?
- א. `#777777` &nbsp; ב. `rgb(200, 200, 200)` &nbsp; ג. `hsl(120, 0%, 40%)` &nbsp; ד. `#787870`

**4.** `#f60` שווה ל:
- א. `#f60000` &nbsp; ב. `#ff6600` &nbsp; ג. `#f6f6f6` &nbsp; ד. `#00f600`

**5.** ב-`hsl(200, 80%, 50%)` – מה צריך לשנות כדי לקבל את **אותו צבע, כהה יותר**?
- א. את 200 &nbsp; ב. את 80% &nbsp; ג. את 50% &nbsp; ד. את שלושתם

**6.** מה ההבדל בין `opacity: 0.5` לבין `background-color: rgba(0,0,0,0.5)`?
- א. אין הבדל
- ב. `opacity` מדהה את כל האלמנט כולל הטקסט; `rgba` רק את הרקע
- ג. `rgba` מדהה גם את הטקסט
- ד. `opacity` עובד רק על תמונות

**7.** איפה כותבים `linear-gradient`?
- א. `color` &nbsp; ב. `background-color` &nbsp; ג. `background` &nbsp; ד. `border-color`

**8.** מה יחס הניגודיות המינימלי (AA) לטקסט רגיל?
- א. 2:1 &nbsp; ב. 3:1 &nbsp; ג. 4.5:1 &nbsp; ד. 21:1

---

## חלק ב׳ – מה יקרה?

**9.** מה צבע המסגרת?

</div>

```css
.box { color: teal; border: 3px solid; }
```

<div dir="rtl" align="right">

**10.** הקישור בתוך `.card` – באיזה צבע יופיע, ולמה?

</div>

```css
.card { color: darkgreen; }
```
```html
<div class="card"><p>טקסט ו<a href="#">קישור</a></p></div>
```

<div dir="rtl" align="right">

**11.** מה יוצג?

</div>

```css
.strip { background: linear-gradient(90deg, red 50%, blue 50%); }
```

<div dir="rtl" align="right">

**12.** מה תהיה התוצאה, ואיך תגלו שמשהו לא בסדר?

</div>

```css
h1 { color: bananayellow; }
```

<div dir="rtl" align="right">

---

## חלק ג׳ – פתוחות

**13.** תנו שתי סיבות לכך ש-HSL נוח יותר מ-HEX לבניית פלטת צבעים.

**14.** הודעת שגיאה בטופס מוצגת רק בטקסט אדום. מה הבעיה, ואיך מתקנים?

**15.** כתבו כפתור כחול ב-HSL, עם hover כהה יותר ב-10% – בלי לשנות את הגוון.

</div>
