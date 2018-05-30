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



#TODO: this his old Retrospective, need to UPDATE ! ! ! !
## Retrospective:
#### Strengths in this iteration:
Focus on front end work makes it easier since we are working in a known environment, convenient to debug and view results.
We learned how to properly distribute work between us and work together in couples on specific tasks.

#### Inertia weaknesses:
Since we had previous iteration we have some unfinished issues (tasks),  they required a new time estimation and some tasks planned this iteration needed to be postponed.
#### Regulatory Compliance:
Failure to meet the requirements to the end, there was a plan to connect all the pages but we got stuck in the connection, There is a risk of non-compliance, so from now on we will work in a more massive format until we achieve the desired results.
#### Working as a team:
Team work is flowing like a river, after task assignment we stay in touch to monitor each others progress and provide support when needed, because the bigger picture and task ahead of us is making sure each goals issues are solved and we make as much progress as possible each iteration and meed our commitments to the client.
#### Lessons from the lecture or practice:
We learned so much, about teamwork, work division time management, interactions with client and negotiations.
The lectures provide us with the infrastructure to cope with such big projects.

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

## [Next Iteration - Deliver the App ](https://github.com/DavidDr90/Lets-Talk/wiki/Iter4):
* Finish all the issues.
* Fix all the bugs.
* Finish designing the app.
* Deploy the app to a privet google play account.
* Send the app to the client.
