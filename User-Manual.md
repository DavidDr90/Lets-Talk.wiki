# User Manual

***

## Introduction
<p>
This document provides the end user with instructions on how to use and maintain the Lets-Talk app.
The app is designed to be easy to use and intuitive but its always important to provide user guide and manual for the functionality of the program.
<br>Pay attention- the application available in Hebrew only. 
</p>
The application is a personal communication board for Aphasia patient who has a problem to express themselves in words. every patient can create to himself his own electronic communication board, add useful words and phrases that he use on his daily activities or special ones, sort them into categories and upload a proper picture (from his gallery, by using his device camera, or search in Google photos). 

## Getting Started
Download tha application on play store (for Android devices) or App store (for ios devices). you can also open the application on browser.
First we land on LogIn/SignIn screen where the user should use his Google account in order to proceed, and fill a form with his personal details like-full name, Marital Status, medical condition, address, contact details, hobbies and anything else that he want to be playes for someone by pressing the opition "About Me".

## Home Screen
### Includes:
* The default list of categories, including "About Me", "Calendar/Time", "Numbers", "Letters", etc.
* User added categories.
* A Selection of favorite/most used phrases from different categories.
* Add category/item button
These can be navigated by scrolling up/down the screen.

We can select a category by clicking on it and it will open its item list, <br>
pressing on an item will present it on screen with its proper image and read aloud its text. 
Repeated pressing reads again. To return to the last category or home page, please use the "back" button on your device.

#### Add category/item screen
Allows the creation of new categories or items (phrases or a word) that must be associated with an existing category.<br>
Each element must be with a picture illustration, and the text box is used to add the text to the item.<br>
When the category is selected and the items text and picture are set we can press the apply button to add it to the lists.

#### Picture selection screen
Gives the user option to select picture from his phone gallery, search the net for proper picture or use his device camera.

#### Make sure that the application reads the item's name correctly
While adding a new item, use the "play" button to make sure that the application reads the item's name correctly. For any mistakes, use the Punctuation keyboard on the screen and play it again. Repeat those actions until the application reads the word correctly.

### Found a bug, what should I do?
Please contant us on our email address: donotreplay@dontgiveadamn.com, give a description of the problem, which set of actions cause the problem, add a screenshot (optional), and we will not fix it or give a fuck. Another option- open an "issue" on the application's Github page.


## Additional information for developments:
### The project's license:
MIT LICENSE-Open source license with Use rights for Azrieli – College of Engineering, Jerusalem.
<br>For the full license document please 
[click here](https://github.com/DavidDr90/Lets-Talk/blob/master/LICENSE).

### Structure of the classes and files
We created a [class diagram](https://github.com/DavidDr90/Lets-Talk/wiki/Software-Design-Specification#crc-cards--class-diagrams) to describe the classes hierarchy, for each class we created a component.<br> Another diagrams of the structure of the application can be found on the [SDS wiki page](https://github.com/DavidDr90/Lets-Talk/wiki/Software-Design-Specification).
<br><br>
**Modules that has been used in the application:**
* Google authentication module (Firebase module)- used to register or sign in אם the application.
* single Database module- used as a Database for saving the added items and categories by the user himself, and the String Path of the images that he added per item/category to the storage Server. 
* Speech Module- to be able to read an input text of any item correctly.
* Camera Module- used for taking a picture of an item that the user wants to add.


#### How to get the project's code?
The last version of the code can be found on the GitHub page of the project, under "code" tab. You can download the zip folder of the "main branch", extract it, and open it with "Visual Studio Code" to edit the application code.

#### How to compile the project's code?
The application was developed in ionic Framework as development enviroment based on Node and is managed through npm. To compile the application you have to get Node and NPM installed on your machine is through the NodeJS installer. Be sure to install the LTS version of Node. You can use the [Installing Ionic guide.](https://ionicframework.com/docs/intro/installation/)
Open the cmd in the project code folder, and enter "ionic serve". By default, ionic serve prints the external address on which the app is being served.

#### How to run a test 
//to be complited later

#### How to see the bug's list and get an issue to fix one
To see the list of the bugs to handle, please go to the [issues](https://github.com/DavidDr90/Lets-Talk/issues) page on the project's Github. Choose the issue of the bug that you want to fix, and leave a comment that you handle it. For any question leave a message on the issue, and we will answer you. When you done fixing the bug, close the issue.






