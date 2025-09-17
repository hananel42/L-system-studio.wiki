# מה זה **L-System**?

**L-System**, או **Lindenmayer System**, הוא מודל מתמטי שפותח על ידי הביולוג **Aristid Lindenmayer** בשנת 1968, במטרה **לתאר את צמיחת הצמחים** בצורה פורמלית.

ל-L-System יש מבנה פשוט אך כוח אדיר – הוא מאפשר ליצור **צורות מורכבות ומרהיבות** על ידי חוקים חזרתיים.

---

###  המרכיבים  של L-System

כל L-System מוגדר על ידי מספר אלמנטים בסיסיים:

1. **אקסיומה (Axiom)**
   – מחרוזת התחלית שממנה מתחיל התהליך.
   – לדוגמה: `"F"` (F מייצג "לצייר קדימה").

2. **חוקים (Rules / Productions)**
   – חוקים שמגדירים איך כל סמל יתפתח בכל שלב.
   – לדוגמה:

   ```
   F → F+F−F−F+F
   ```

   פירוש: כל `F` מוחלף לפי החוק הזה בכל דור חדש.

3. **סמלים (Symbols)**
   – כל סמל מייצג פעולה. בד"כ:

   * `F` – לצייר קדימה
   * `+` – לסובב בכיוון אחד
   * `-` – לסובב בכיוון ההפוך
   * `[ ]` – שמירת מצב הנקודה (stack) ויציאה ממנו

4. **מספר איטרציות (Iterations)**
   – כמה פעמים מיישמים את החוקים על המחרוזת.
   – כל איטרציה יוצרת מחרוזת חדשה ומורכבת יותר.

---

##  איך זה עובד – דוגמה בסיסית

**שלב 0 (אקסיומה):**

```
F
```

 **חוק:**

```
F → F+F−F−F+F
```

**1 שלב:**

```
F+F−F−F+F
```
**שלב 2:**

מחליפים כל `F` לפי החוק שוב → המחרוזת נהיית ארוכה ומסועפת יותר.

---

###  ציור הגרפיקה

כדי להפוך את המחרוזת ש-L-System מייצר לגרפיקה, משתמשים ב **Turtle Graphics** (גרפיקה בסגנון צב):

* מתחילים בנקודה מסוימת, עם כיוון מסוים.
* עוברים על המחרוזת סמל אחר סמל:

  * `F` → לצייר קדימה
  * `+` → לסובב ימינה
  * `-` → לסובב שמאלה
  * `[` → לשמור מצב (מיקום וכיוון)
  * `]` → לשחזר מצב

כך נוצרים **צמחים, עצים, פרחים או דגמים גאומטריים מורכבים**.

---

###  למה זה כל כך עוצמתי

* **פשטות מול מורכבות**: מספר חוקים קטן יכול ליצור דפוסים מורכבים ומרהיבים.
* **שחזור צמחים טבעיים**: L-System משקף את הדפוסים האמיתיים בצמחים.
### דוגמאות 
* [עץ](https://hananel42.github.io/L-system-studio/?data=eyJheGlvbSI6IlgiLCJydWxlcyI6W3siYSI6IlgiLCJiIjoiRitbWC1bRitYXVtGLVhdXS0ifSx7ImEiOiJGIiwiYiI6IkUifSx7ImEiOiJFIiwiYiI6IkVFIn1dLCJzeW1ib2xzIjp7IkYiOnsidHlwZSI6ImRyYXciLCJjb2xvciI6IiMwMDAwZmYiLCJsZW5ndGgiOjZ9LCIrIjp7InR5cGUiOiJ0dXJuIiwiYW5nbGUiOjI1fSwiLSI6eyJ0eXBlIjoidHVybiIsImFuZ2xlIjotMjV9LCJbIjp7InR5cGUiOiJwdXNoIn0sIl0iOnsidHlwZSI6InBvcCJ9LCJYIjp7InR5cGUiOiJkcmF3IiwibGVuZ3RoIjo2LCJjb2xvciI6IiMwMGZmMDAifSwiRSI6eyJ0eXBlIjoiZHJhdyIsImxlbmd0aCI6NiwiY29sb3IiOiIjZmYwMDAwIn19LCJpdGVyYXRpb25zIjo5LCJsZW5ndGgiOjZ9)

* [משהו אחר](https://hananel42.github.io/L-system-studio/?data=eyJheGlvbSI6IltYXStbWF0rW1hdK1tYXStbWF0rW1hdK1tYXStbWF0rW1hdK1tYXStbWF0rW1hdIiwicnVsZXMiOlt7ImEiOiJYIiwiYiI6IkZbK1hdWy1YXSJ9LHsiYSI6IkYiLCJiIjoiRltYXUYifV0sInN5bWJvbHMiOnsiRiI6eyJ0eXBlIjoiZHJhdyIsImNvbG9yIjoiI2ZmMDAwMCIsImxlbmd0aCI6Nn0sIisiOnsidHlwZSI6InR1cm4iLCJhbmdsZSI6MzB9LCItIjp7InR5cGUiOiJ0dXJuIiwiYW5nbGUiOi0zMH0sIlsiOnsidHlwZSI6InB1c2gifSwiXSI6eyJ0eXBlIjoicG9wIn0sIlgiOnsidHlwZSI6ImRyYXciLCJsZW5ndGgiOjYsImNvbG9yIjoiI2ZmZmYwMCJ9fSwiaXRlcmF0aW9ucyI6OSwibGVuZ3RoIjo2fQ==)


---
 [בקר באתר](https://hananel42.github.io/L-system-studio/)

[Wikipedia](https://en.wikipedia.org/wiki/L-system?wprov=sfla1)