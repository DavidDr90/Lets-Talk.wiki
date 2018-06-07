# Edit Mode & Error Handling

## Opening:
The iteration 3 is about focus on one new feature and make it the best way we can, together with another part of the interface.
In our product iteration 3 includes enabling an "Edit mode" that can allow the user to edit, delete, add, rearrange, hide or make visible category or phrase. Additionally we will finish the relevant documents and fix all the bugs from the last iteration.

## Goals:
- Enable "Edit Mode" - Edit, Remove, Add, Rearrange, Visible and Hide - Categories and Phrases
- Error Handling
- Finish the relevant documents.
- Volume and storage testing at Firebase.
- Completion of information in the forms we created at the beginning of the project.
- Improve the design.
 
## Iteration roles
| Role | Assign To | Issue Link |
|------|-----------|------------|
| Upgrade Add Page and Wiki Page | David | [Issue](https://github.com/DavidDr90/Lets-Talk/issues/53) |
| Edit Mode and App Gate  | Alex | [Issue](https://github.com/DavidDr90/Lets-Talk/issues/50) |
| Sub Categories and Fix the DB | Dor | [Issue](https://github.com/DavidDr90/Lets-Talk/issues/51) |
| Google Auth and Special Categories | Or | [Issue](https://github.com/DavidDr90/Lets-Talk/issues/49) |
| Design and Order the Defaults | Ofek | [Issue](https://github.com/DavidDr90/Lets-Talk/issues/52) |

## Related documentations
- Use cases of each feature are listed in our [SRS wiki page](https://github.com/DavidDr90/Lets-Talk/wiki/SRS).
- Class diagram and CRC cards of our data base can be found in our [SDS wiki page](https://github.com/DavidDr90/Lets-Talk/wiki/Software-Design-Specification).


## Retrospective:

#### Strengths in this iteration:
The meeting with the client was good. He liked the app's development so far and there were not many comments.
Our tests came out good.

#### Inertia weaknesses:
Time estimation needs additional calculation. More detailed planning is needed to improve progress. That is, an accurate definition of the tasks, will facilitate understanding.
The structure that the user enter into his account in the app -is complete, but the connection to his account  database of firsbase don't work yet.

#### Regulatory Compliance:
we improved the regulatory, but routing categories pages is not working yet

#### Working as a team:
Task division was good, but the progress have been a little slowly on old tasks. We'll improve the pace in the last round.

#### Product Status Now:
We managed to read and write from the Fairbase.
The design has improved.
The customer is satisfied

## Meeting Summery:

<div dir="rtl">

## סיכום פגישה: פגישת עדכון והצגת תוצאות נוכחיות
תאריך: 27/05/18
נושאים שעלו לדיון במהלך השיחה
1.	דיון על הלוגו לאפליקציה
2.	סדר התחלתי של הקטגוריות
3.	הוחלט לא להתעסק עם המימון של השירות מילים (לגרסא הנוכחית)
4.	הלקוח רוצה שתיהיה אפשרות לבחור צבעים פר קטגוריה מתוך רשימת צבעים סופית ומוגדרת מראש.
הצבע יעבור גם לעמוד של ביטויים.

#### משימות ותחומי אחריות נוספים:
1.	הלקוח צריך לספק תמונה ללוגו.
2.	סידור הקטגוריות הדיפולטיביות בסדר של הלקוח – ממש חשוב ללקוח.
3.	בתוך כל קטגוריה, שתיהיה חלוקה בין משפטים לשמות עצם.
בעת לחיצה על "משפטים", המשפטים יפתחו (כרשימה כלפי מטה ולא כדף).
ביטוי יוגדר כ"משפט" או "שם עצם" בטופס הוספת ביטוי (איזשהו check box ).
4.	הלקוח יעביר לנו רשימת צבעים – לקטגוריות.
5.	להגדיל את הכפתורים של הניקוד ולהוסיף את השמות של הניקוד מתחת.
6.	להוסיף תתי קטגוריות לקטגוריות מסויימות (ניתן לבחירת המשתמש), התתי קטגויות לא יופיע כקטגוריות ראשיות במסך קטגוריות. ותיהיה הירככיה אחת בלבד של תתי קטגוריות!.
7.	עמוד ABOUT  שמסביר מהי אפזיה ולמי האפליקציה מיועדת – צריך להחליט איפה לשלב את העמוד הזה.
8.	צריך למצוא דרך חלופית להעלות את הAPK  שיהיה ניתן להורדה לא דרך google store.
9.	הוספת שפת הערבית – לטיפולו של דוד.
10.	קביעת שיחת סיכום – 24.6.18 ,בשעה 13:30.

</div>


## Testing:
We will test our code using manual testing. Depending on these tests, we will change and improve the code.
For example:
* Try to sign in to the app in android device.
* Try to sign in to the app in iOS device.
* Go to the google maps app using our app.
* Change the order in check if the UI changed.
* Add category and check the order.
* Check the new design on a different android devices.
* Try to remove a phrase or category.
* Try to rearenge the phrases order in some category.
* Test the gate way logic.

## [Next Iteration - Deliver the App ](https://github.com/DavidDr90/Lets-Talk/wiki/Iter4---Deliver-the-App):
* Finish all the issues.
* Fix all the bugs.
* Finish designing the app.
* Deploy the app to a privet google play account.
* Send the app to the client.
