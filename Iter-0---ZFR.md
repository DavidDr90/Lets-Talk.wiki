# Iteration 0 - Zero Feature Release
----------------------------------------------------------
## Iteration Goals
This iteration, as the name suggests, is a zero feature release.
The main goals of this iteration is to build the visuality of phrase and category components.
Each category has many phrases in it.

The other goals are:
* Plan the main tasks that would be distributed among the team members
* Assign each team member his or her own area in the product
* Categorize the tasks to different priorities and assign them to their iteration
* Start writing the user manual
* Add important developers information to the Ionic - README
* Update on the prototype status

## Task Management
### Issues and boards
The current tasks, and their matching iterations and priority can be found in the [issues page](https://github.com/DavidDr90/Lets-Talk/issues)

The main project Kanban board can be found [here](https://github.com/DavidDr90/Lets-Talk/projects/1)

### Total Estimation
Each iteration estimation is set in each [milestone](https://github.com/DavidDr90/Lets-Talk/milestones)

## Prototype
The prototype at this point includes the general application structure including the dedicated ionic framework to build the application as a multi-platform program. The prototype shows the basic idea for the app pages and allows navigation between other pages. The prototype can be seen in our [live deployment](https://lets-talk-90356.firebaseapp.com/)

## Documentation
### Meeting Summaries

<div dir="rtl">

####  סיכום פגישה עם הלקוח

פ'יצרים שיש להוסיף:
* בחירת מאגר תמונות חינמי ללא זכויות יוצרים ושליחה להדסה לאישור.
* אפשרות להקלטה עצמית של שם פריט.
* קישור לפתיחת מפה (בעזרת גוגל מפס), לשקול אפשרות לשמירת נ"צ של מקומות.
* אפשרות להחלפת תמונה (עריכת תמונה).
* אפשרות למצב עריכת מסך-הצגה/הסתרה של קטגוריות.
* עבור קטגוריה תאריכים, תצוגה של לוח שנה.
* עבור קטגוריה מספרים, גלגלת של מספרים.

שינויים ושיפורים ביחס לאב טיפוס:
* בכל כפתור של קטגוריה/פריט התמונה תופיע בימין והטקס משמאל לתמונה.
* להוסיף תמונות לתפריט העליון (דף הבית, כל הקטגוריות, על עצמי).
* כפתור ה"+" להוספת פריטים/קטגוריות יהיה בצד השמאלי התחתון של המסך.

משימות שיש לצוות הדסה:
* לחשוב על צבעי האפליקציה.
* רשימת קטגוריות וביטויים דיפולטיביים מובנים באפליקציה.
* רשימת השדות שהמשתמש ימלא בטופס "על עצמי".

נקודות לציון:
* להנגיש כל טקסט עם תמונה מתאימה.
* חשוב שהעיצוב ותוכן האפליקציה יהיו חלקים, פשוטים ולא עמוסים.
* ניתן ליצור קשר עם איתן, המטופל הנסיין דרך עמוד הפייסבוק "כוח איתן".

#### סיכום פגישת צוות פיתוח

השלמות מאיטרציה קודמת:
* להוסיף תכונה למחלקה PHRASE- המקבלת URL של קובץ אודיו (שמע).
* במסך הוספת פריט- הוספת כפתור לאופציה להקלטה- קישור למודול המיקרופון במכשיר.
*לכל קטגוריה יהיו 2 מערכים- תתי קטגוריות, ופריטים. יש לשים לב כי קטגוריה יכולה להכיל תתי קטגוריות (שהם עצמם מסוג קטגוריה) ולא רק פריטים.

יישור קו:
* כל משפט/ביטוי/קטגוריה שיתווספו יגובה ישר בשרת.
- קטגוריות&פריטים דיפולטיביים יגובו בשרת FIREBASE הכללי של האפליקציה כאלה שנוספו ידנית יגובו בDRIVE של כל משתמש. יש לוודא הרשאות וחיבור לDRIVE
* DB שיקשר בין URL של תמונה/קובץ אודיו לבין פריט ימצא בFIREBASE.
* האפליקציה תעבוד ON SESSION-המערכים של פריטים וקטגוריות פר קטגוריה יובאו מהDB פר SESSION וישמרו בזיכרון של המכשיר עד תום הSESSION.

חלוקת עבודה לאיטרציה הבאה: 
<br>
דור&אור- תיקון הPAGING ועבודה על הDB, SERVER
<br>
אלכס- יצירת שאילתא לגוגל תמונות בעזרת שם הפריט שהוכנס בטופס "הוספת פריט"
<br>
אופקי- שליחת בקשת HTTP לשרת TEXT2SPEECH 
<br>
דוד- השלמת טפסים להוספת קטגוריה/פריט

</div>

### User Manual
You can take a look and read our User Manual in [here](https://github.com/DavidDr90/Lets-Talk/wiki/User-Manual)

## Retrospective
### Process, Methods & Tools
Used Ionic to product the phrases and category components. 
With Ionic every mobile divice can enter this web-app and get a compatible view to the device.

Created:
* Phrase:
  * Phrases page - will show a view of several phrases in it.
  * Phrase class - handles a single phrase. (name and URL)
  * Phrase component - many components inside the phrases page.
* Category:
  * Category page - will show a view of several categorys in it.
  * Category class - handles a single category.
  * Category component - many components inside a given page.

### Next Iteration Planning
The first iteration planning can be found [here](https://github.com/DavidDr90/Lets-Talk/wiki/Iter1-MVP-Serve-Side)












<!--
### Content
* [Iteration Goals](#Iteration-Goals)
* [Team Roles](#Team-Roles)
* [Task Management](#Task-Management)
* [Documentation](#Documentation)
* [Meeting Summaries](#Meeting-Summaries)
* [Retrospective](#Retrospective)
* [Process, Methods & Tools](Process-Methods--Tools)
* [Next Iteration Planning](#Next-Iteration-Planning)

## Iteration Goals


## Team Roles

## Task Management
#### links to [issues](../milestones/Iteration0%20-%20ZFR) and boards
#### Total Estimation
#### Screen shots

## Documentation
Example running on this [website](https://lets-talk-90356.firebaseapp.com/)

## Meeting Summaries

## Retrospective

### Process, Methods & Tools
Used Ionic to product the phrases. 
with Ionic every mobile divice can enter this web-app and get a compatible view to the device.

Created:
* Phrases page - will show a view of several phrases in it.
* Phrase class - handles a single phrase. (name and URL)
* Phrase component - many components inside the phrases page.


## Next Iteration Planning
- Link to [[Iter1-MVP-XXX]] page
-->