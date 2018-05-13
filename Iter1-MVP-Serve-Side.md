# Iteration 1 - MVP - Serve Side

## Opening:
In this iteration we where focusing on the server side and we planned to add the feature of dealing with items DB in the app. The reason for that decision is that the main functionality of the app is related to handling the stock data properly. we wanted to see where we might get stuck and confused early in the life of the project so we can prepare accordingly.

## Goals:
### Main Goal:
The MVP iteration is about creating some parts from the different first layers to demonstrate the primary capability of the product, and to give the user the initial inspiration from the product.
In our product MVP includes first user interface with basic functionality - Home page, navigation between the different app pages, a basic add-phrase page and communication with the FireBase server.
Details on our MVP tasks are in the [Product Backlog](https://github.com/DavidDr90/Lets-Talk/projects/1).

### Sub Goals:
* Learning and programming the server side
* Reading & writing data to FireBase DB.
* Add the HTTP request function for the TTS.

## Iteration roles
| Role | Assign To | Issue Link |
|------|-----------|------------|
| Add Phrase and Category and Wiki stuff | David | [Issue](https://github.com/DavidDr90/Lets-Talk/issues/22) |
|Google Image Search and Planing next Iteration | Alex | [Issue](https://github.com/DavidDr90/Lets-Talk/issues/20) |
| Server Side and DB | Dor | [Issue](https://github.com/DavidDr90/Lets-Talk/issues/19) |
| Server Side and DB | Or | [Issue](https://github.com/DavidDr90/Lets-Talk/issues/19) |
| HTML Provider and Weekly Report | Ofek | [Issue](https://github.com/DavidDr90/Lets-Talk/issues/18) |

## Related documentations
- Use cases of each feature are listed in our [SRS wiki page](https://github.com/DavidDr90/Lets-Talk/wiki/SRS).
- Class diagram and CRC cards of our data base can be found in our [SDS wiki page](https://github.com/DavidDr90/Lets-Talk/wiki/Software-Design-Specification).


## Velocity:

#### Strengths in this iteration:
The division of tasks for each member of the group, and the provision of dead time to the end of the assignment, proved to be more efficient.

#### Inertia weaknesses:
Failure to give proper time for some of the tasks that look small but are not.

#### Regulatory Compliance:
Failure to meet the requirements to the end, there was a plan to connect all the pages but we got stuck in the connection, There is a risk of non-compliance, so from now on we will work in a more massive format until we achieve the desired results.

#### Working as a team:
Until the last round we worked as a team very effectively, each team member contributed his best, when the team was in full coordination and meeting at least twice a week, during this round we stopped working together due to staff unavailability, Until we reached the understanding that the tasks need to be divided in a different way that has been discovered to be more efficient, we will divide the work at the beginning of each iteration into sub-tasks, where each team member must complete the task given to him until a specified date.

#### Lessons from the lecture or practice:
The materials of the lecture and the practice greatly helped us in this round especially the practice: Opening FireBase connection and uploading images to FireBase.


## Meeting Summery:
Due to unexpected issues and to the client request, we did not have a meeting in this iteration. We solved all the problems over the phone and via e-mail.
#### Summery of the client's feedback mail:
1. The photos that we need to choose per phrase/category shuld be clean, white background wanted, without copyrights.

2. The default categories& phrases is: [Medical category content](https://github.com/DavidDr90/Lets-Talk/blob/master/Wiki%20Stuff/TODO/%D7%93%D7%A4%D7%99%D7%9D%20%D7%9E%D7%95%D7%9B%D7%9F2.pdf), general content from [here](https://github.com/DavidDr90/Lets-Talk/blob/master/Wiki%20Stuff/TODO/%D7%A4%D7%A0%D7%A7%D7%A1%20%D7%90%D7%99%D7%AA%D7%9F%20%D7%A2%D7%91%D7%A8%D7%99%D7%AA.docx) and those [categories](https://github.com/DavidDr90/Lets-Talk/blob/master/Wiki%20Stuff/TODO/default%20pages.jpg)

3. The application style: background color-ligth blue, text-black or dark blue. each category/phrase on a list should be in another color

4. The form that the user should fill about himself has to include: full name, status, address, birth date, telephone number, names of family members, proffesion and education, year of "ALIA", medical state.
each detail will records separately.

#### Summery of the Team meeting:
the content of the DB could be found on that [exel file](https://github.com/DavidDr90/Lets-Talk/blob/master/Wiki%20Stuff/%D7%AA%D7%9B%D7%95%D7%9C%D7%AADB.xlsx).

## Testing Method:
We are testing our program and the server & client request and resposne by log the data to the console. To every function we create we are log to the console that the function has been called and the data which it get and post (if exists)

### Project progress:
Until now we have finished the beginning of the project. We hope that the project will continue to progress correct rhythm to be ready for the final deadline.
**Product Status Now**: We have a general skeleton for the main page, and a page for categorys and "about me".

### Future improvements:
- Succeed shared all team members in the project and divide the work properly between them.
- Succeed that all team members will be ready with their tasks on time.
- We just started working with Git, and we still do not know clearly how to work with the various commands it contains, we will have to invest time learning the way of working with Git properly.

### Board during the iteration:
#### Before:
![before](https://github.com/DavidDr90/Lets-Talk/blob/ofek-branch/images/iter1-board-screenshots/before.jpg)
#### During:
![During](https://github.com/DavidDr90/Lets-Talk/blob/ofek-branch/images/iter1-board-screenshots/%E2%80%8F%E2%80%8Fduring.jpg)
#### After:
![After](https://github.com/DavidDr90/Lets-Talk/blob/ofek-branch/images/iter1-board-screenshots/after.jpg)

## [Next Iteration - Iter2 - Server Side & UI](https://github.com/DavidDr90/Lets-Talk/wiki/Iter2):

- Login and logout with FireBase and other providers.
- Special Pages - Calendar and numbers.
- Favorite algorithem and mechanisem. 
- uploading all the database to the Firebase - and connect is to the project.
- Finishing designs.
- Material design - adding to the project.