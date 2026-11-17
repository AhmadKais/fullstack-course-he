<div dir="rtl" align="right">

# 4️⃣ יום 4 – קישורים, תמונות ומדיה

> **היום בונים:** את דף ה**גלריה** (`gallery.html`): תמונות, וידאו, אודיו ומפה. ובכל 4 הדפים: לוגו, אייקון לשונית וקישורים בכותרת התחתונה.
> **זמן:** שעה וחצי עד שעתיים (היום קצת ארוך יותר) · **נקודות:** 20 · **חוזר על:** מודול 4 + מודול 7

---

## שלב 0: מורידים 3 תמונות (10 דקות)

1. היכנסו ל-[Unsplash](https://unsplash.com) או ל-[Pixabay](https://pixabay.com) וחפשו את הנושא שלכם (באנגלית).
2. הורידו **3 תמונות** (📇 או 4 – כתוב בכרטיס) ושימו אותן בתיקייה `images/`.
3. **שנו את השמות** לפי הכללים:

| ✅ שם טוב | ❌ שם רע | למה רע |
|-----------|-----------|---------|
| `cat-sleeping.jpg` | `חתול ישן.jpg` | עברית ורווחים שוברים נתיבים |
| `cat-kitten.jpg` | `IMG_20260112_093344.JPG` | אי אפשר לזכור, ו-`.JPG` ≠ `.jpg` |
| `cat-garden.jpg` | `cat garden (1).jpg` | רווחים וסוגריים |

> **כלל:** אנגלית, אותיות קטנות, מקף במקום רווח.

---

## שלב 1: תמונה עם `figure` (15 דקות)

📂 **שלבים 1–6: בקובץ `gallery.html`.** שלבים 7–8: **בכל 4 הדפים**.

בתוך `<section id="photos">`, מתחת ל-`h2`:

```html
<figure>
  <img src="images/cat-sleeping.jpg"
       alt="חתול כתום ישן מכורבל על כרית"
       width="600" height="400">
  <figcaption>חתולים ישנים עד 16 שעות ביום.</figcaption>
</figure>
```

**כל `<img>` בדף חייבת 3 תכונות:**

| תכונה | מה כותבים |
|--------|------------|
| `alt` | **מה רואים בתמונה**, כאילו מתארים אותה בטלפון למישהו שלא רואה. |
| `width` / `height` | מספרים בלבד (בלי `px`). אפשר `600` ו-`400`. |

| ✅ alt טוב | ❌ alt רע |
|-----------|-----------|
| `alt="חתול כתום ישן מכורבל על כרית"` | `alt="תמונה"` |
| `alt="גור אפור משחק עם כדור צמר"` | `alt="cat-kitten.jpg"` |

✅ **בדיקה:** התמונה מופיעה? אם רואים אייקון שבור – בדקו שהשם ב-`src` זהה **בדיוק** לשם הקובץ.

---

## שלב 2: `article` עם תמונה "עצלה" (15 דקות)

`article` הוא תוכן ש**מובן גם לבד**, כמו כתבה קצרה או כרטיס. כתבו אחד עם כותרת `h3`, פסקה ותמונה.
התמונה הזו נמצאת נמוך בדף, אז נוסיף לה `loading="lazy"`: הדפדפן יטען אותה רק כשגוללים אליה.

```html
<article>
  <h3>הגור הראשון שלי</h3>
  <p>כשאימצנו את מיצי היא הייתה בת חודשיים בלבד...</p>
  <img src="images/cat-kitten.jpg"
       alt="גור אפור משחק עם כדור צמר"
       width="600" height="400"
       loading="lazy">
</article>
```

---

## שלב 3: תמונה שמשתנה לפי גודל המסך `picture` (15 דקות)

במסך קטן (טלפון) נראה תמונה אחת, ובמסך גדול תמונה אחרת. מותר להשתמש בשתיים מ-3 התמונות שלכם.

```html
<picture>
  <source media="(max-width: 600px)" srcset="images/cat-kitten.jpg">
  <img src="images/cat-garden.jpg"
       alt="חתול שחור יושב בגינה ירוקה"
       width="800" height="500"
       loading="lazy">
</picture>
```

> 🧠 **איך זה עובד:** אם המסך צר מ-600 פיקסלים – הדפדפן לוקח את ה-`source`. אחרת – את ה-`img`.
> ✅ **בדיקה:** הקטינו את חלון הדפדפן מאוד. התמונה התחלפה?

---

## שלב 4: וידאו (15 דקות)

מכאן עוברים ל-`<section id="media">`, מתחת ל-`h2` שלו.

אין לכם קובץ וידאו? **זה בסדר.** כתבו את הקוד עם השמות האלה בדיוק. אנחנו בודקים את **הקוד**.

```html
<h3>סרטון</h3>
<video controls width="640" height="360" poster="images/cat-sleeping.jpg">
  <source src="media/intro.webm" type="video/webm">
  <source src="media/intro.mp4" type="video/mp4">
  <track src="media/captions-he.vtt" kind="subtitles" srclang="he" label="עברית" default>
  <p>הדפדפן שלכם לא תומך בווידאו. <a href="media/intro.mp4">להורדת הסרטון</a>.</p>
</video>
```

| חלק | למה |
|------|------|
| `controls` | כפתורי הפעלה/עצירה |
| `poster` | תמונה שמופיעה לפני שמפעילים |
| 2 × `<source>` | הדפדפן לוקח את הראשון שהוא מכיר |
| `<track>` | כתוביות. הקובץ `captions-he.vtt` כבר בתיקייה `media/` |
| ה-`<p>` בסוף | **תוכן גיבוי**: מופיע רק בדפדפן ישן מאוד |

### 4ב. סרטון רקע קצר (5 דקות)

סרטון שמתחיל **לבד**, **בלי קול**, וחוזר **שוב ושוב** (כמו ברקע של אתרים). אין לו `controls`:

```html
<video autoplay muted loop playsinline width="320" height="180">
  <source src="media/background.mp4" type="video/mp4">
  <p>סרטון רקע קצר.</p>
</video>
```

| תכונה | מה היא עושה |
|--------|--------------|
| `autoplay` | מתחיל לנגן לבד |
| `muted` | בלי קול. **חובה** עם `autoplay`, אחרת הדפדפן לא יתחיל לנגן |
| `loop` | כשנגמר – מתחיל מחדש |
| `playsinline` | בטלפון: מנגן בתוך הדף ולא במסך מלא |

---

## שלב 5: אודיו (5 דקות)

```html
<h3>האזינו</h3>
<audio controls>
  <source src="media/sound.mp3" type="audio/mpeg">
  <p>הדפדפן שלכם לא תומך באודיו.</p>
</audio>
```

---

## שלב 6: מפה או סרטון YouTube עם `iframe` (15 דקות)

> 📇 **מהכרטיס שלכם:** כתוב אם אתם עושים **מפה** או **סרטון YouTube**. עשו רק את מה שכתוב.

**אפשרות א – סרטון YouTube:** בסרטון לוחצים **Share ← Embed ← Copy**.
**אפשרות ב – Google Maps:** מחפשים מקום ← **Share ← Embed a map ← Copy HTML**.

הדביקו את הקוד, ו**תקנו אותו** כך שיהיו בו התכונות האלה:

```html
<h3>סרטון או מפה</h3>
<iframe src="https://www.youtube.com/embed/XXXXXXXXXXX"
        title="סרטון: חתולים משחקים"
        width="560" height="315"
        loading="lazy"
        allow="encrypted-media; picture-in-picture"
        sandbox="allow-scripts allow-same-origin allow-popups allow-presentation"
        allowfullscreen></iframe>
```

> 🧠 **`sandbox`** = "ארגז חול": האתר שבתוך ה-iframe מקבל **רק** את ההרשאות שכתבתם.
> בלי `allow-scripts` הסרטון/המפה לא יעבדו, אבל הוא לא יכול, למשל, לפתוח חלונות קופצים בלי אישור או לשלוט בדף שלכם.

> ⚠️ **מה למחוק ממה שהדבקתם:** כל `style="..."` ו-`frameborder="0"`. **אסור CSS** בעבודה הזו.
> ⚠️ **מה להוסיף:** `title` (מה יש בתוך ה-iframe, בשביל קורא מסך), `loading="lazy"` ו-`sandbox`.
> ✅ **בדיקה:** הסרטון/המפה עדיין עובדים? אם לא – בדקו שכתבתם את ה-`sandbox` בדיוק כמו בדוגמה.

---

## שלב 7: לוגו `svg` (10 דקות)

ב-`<header>`, **מעל** שם האתר. כתבו אותו ב-`index.html`, ואז **העתיקו לכל 4 הדפים**. ציור קטן עם **2 צורות לפחות** (עיגול, ריבוע, קו...).
כאן, למשל, ראש חתול: עיגול ושני משולשים:

```html
<svg width="60" height="60" viewBox="0 0 60 60" role="img" aria-label="לוגו: ראש חתול">
  <polygon points="12,22 18,4 28,16" fill="orange" />
  <polygon points="48,22 42,4 32,16" fill="orange" />
  <circle cx="30" cy="34" r="20" fill="orange" />
</svg>
```

> 💡 אפשר לשנות צבעים (`fill="blue"`), גדלים ומיקומים.

> 📇 **מהכרטיס שלכם:** כתוב **אילו צורות** חייבות להיות בלוגו ו**איזה צבע**. הדוגמה כאן היא רק דוגמה!
> 
> | צורה | איך כותבים |
> |------|-----------|
> | עיגול | `<circle cx="30" cy="30" r="20" fill="red" />` |
> | מלבן | `<rect x="10" y="10" width="40" height="30" fill="red" />` |
> | קו | `<line x1="5" y1="55" x2="55" y2="55" stroke="red" stroke-width="3" />` |
> | אליפסה | `<ellipse cx="30" cy="30" rx="25" ry="12" fill="red" />` |
> | מצולע | `<polygon points="30,5 55,55 5,55" fill="red" />` (משולש) |


---

## שלב 8: קישורים ב-footer (10 דקות)

בתוך `<footer>`, במקום ההערה של יום 4. **שלושה סוגי קישורים**. כתבו ב-`index.html`, ואז **העתיקו לכל 4 הדפים**:

```html
<p>
  <a href="mailto:dana@example.com">שלחו לי מייל</a> ·
  <a href="tel:+972501234567">התקשרו אליי</a>
</p>
<p>
  לקריאה נוספת:
  <a href="https://he.wikipedia.org/wiki/חתול" target="_blank" rel="noopener noreferrer">חתול בוויקיפדיה</a>
</p>
```

| קישור | מה קורה כשלוחצים |
|--------|-------------------|
| `mailto:` | נפתחת תוכנת המייל |
| `tel:` | בטלפון – מתחילה שיחה |
| `target="_blank"` | האתר נפתח **בלשונית חדשה** |
| `rel="noopener noreferrer"` | אבטחה: האתר החדש לא יכול לשלוט בדף שלכם. **תמיד** יחד עם `_blank` |

> ⚠️ אל תשימו מייל או טלפון **אמיתי** שלכם. השתמשו ב-`example.com` ובמספר מומצא.

---

## שלב 9: קישור להורדה `download` (5 דקות)

ב-`gallery.html`, מתחת לאחת התמונות: קישור שבמקום **לפתוח** את התמונה – **מוריד** אותה למחשב.

```html
<p><a href="images/cat-sleeping.jpg" download>להורדת התמונה</a></p>
```

✅ **בדיקה:** לחצו. התמונה ירדה לתיקיית ההורדות?

---

## שלב 10: אייקון לשונית ותצוגה ברשתות (15 דקות)

**א. אייקון בלשונית (favicon)** – בתוך `<head>` של **כל 4 הדפים**. אפשר להשתמש באחת התמונות שלכם:

```html
<link rel="icon" href="images/cat-kitten.jpg">
```

✅ **בדיקה:** בלשונית של הדפדפן, ליד שם הדף, מופיעה התמונה הקטנה?

**ב. Open Graph** – מה מופיע כששולחים את הקישור לאתר בוואטסאפ או בפייסבוק. רק ב-`<head>` של `index.html`:

```html
<meta property="og:title" content="חתולים – המדריך המלא">
<meta property="og:description" content="כל מה שצריך לדעת על חתולים">
<meta property="og:image" content="images/cat-sleeping.jpg">
```

| תגית | מה מופיע בהודעה |
|-------|-----------------|
| `og:title` | הכותרת המודגשת |
| `og:description` | שורת התיאור |
| `og:image` | התמונה הגדולה |

---

## 🚨 טעויות נפוצות היום

| הטעות | איך מתקנים |
|--------|-------------|
| התמונה לא מופיעה | בדקו: התמונה בתיקייה `images/`? השם זהה, כולל `.jpg` / `.png`? |
| כתבתי `src="C:\Users\dana\..."` | אסור נתיב מלא מהמחשב! רק `images/שם.jpg`. אחרת אצל המרצה זה לא יעבוד. |
| `alt` ריק או "תמונה" | תארו מה רואים. |
| יש `style=` ב-iframe | מחקו אותו. |
| הסרטון לא מתנגן | תקין! אין קובץ אמיתי. העיקר ש**הקוד** מלא. |

**נתקעתם?**
[מודול 4 – תרגיל 1](../../04-links-images/exercises/ex1-links.html) ·
[מודול 4 – תרגיל 3](../../04-links-images/exercises/ex3-gallery.html) ·
[מודול 7 – תרגיל 1](../../07-media-iframe/exercises/ex1-video-player.html) ·
[מודול 7 – תרגיל 3](../../07-media-iframe/exercises/ex3-embeds.html)

---

## ✅ רשימת בדיקה – יום 4

בודקים ב-[📇 כרטיס אישי ובודק](../checker.html): 4 הקבצים, **יום 4**. ימים 1–3 עדיין ירוקים?

- [ ] 3 תמונות לפחות בתיקייה `images/`, עם שמות באנגלית
- [ ] לכל `img`: `alt` טוב, `width`, `height`
- [ ] `loading="lazy"` על תמונה אחת לפחות
- [ ] `figure` + `figcaption`
- [ ] `picture` + `source`
- [ ] `article` עם כותרת
- [ ] `video` עם `controls`, `poster`, 2 `source`, `track` ותוכן גיבוי
- [ ] `audio` עם `controls`, `source` ותוכן גיבוי
- [ ] `iframe` עם `title` ו-`loading="lazy"`, בלי `style`
- [ ] `svg` בכל 4 הדפים, עם 📇 **הצורות והצבע מהכרטיס**
- [ ] קישורי `mailto:` ו-`tel:`, בכל 4 הדפים
- [ ] קישור חיצוני עם `target="_blank"` ו-`rel="noopener noreferrer"`
- [ ] סרטון רקע עם `autoplay`, `muted`, `loop`
- [ ] `sandbox` על ה-`iframe`, והוא עדיין עובד
- [ ] קישור `download`
- [ ] `<link rel="icon">` בכל 4 הדפים
- [ ] `og:title`, `og:description`, `og:image` ב-`index.html`

**איך מחלקים את 20 הנקודות:** תמונות ו-alt (5) · קישורים ו-download (3) · וידאו ואודיו (4) · iframe ו-sandbox (3) · svg (2) · favicon ו-Open Graph (3)

---

⬅️ [יום 3](day-3.md) &nbsp;·&nbsp; ➡️ [יום 5](day-5.md)

</div>
