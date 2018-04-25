# SDS - Software Design Specification

## Introduction Document Goals
This document will outline in detail the software architecture and design for the Project 'Let's Talk' web and mobile application that developed for the Rehabilitation Department at Hadassah Hospital (Mount Scopus). 
<br>
This document will provide several views of the system's design in order to facilitate communication and understanding of the system. It intends to capture and convey the significant architectural and design decisions that have been made for this project.
<br>
The diagrams attached to this document will help understand the infrastructure needed for the app and the relations between parts in the app. Along side with the diagrams we added a discussion part that explain the motivation behind the architecture.

### The main objectives:
* Preparation for clear implementation code.
* Assistance in division of implementation tasks between the team members.
* Assistance in analysis of the designs' correctness.
* Avoid coding cumbersome and code duplication.
* Planning the system behavior to be organized and efficient.

### Diagrams included in this document:
#### 1. Deployment Diagram:
The diagram describes the connection between the hardware components (dll, jar, exe, etc.) and software components.
#### 2. CRC Cards & Class/Object Diagrams:
Class diagrams are static diagrams describing the systems' structure by presenting its classes, their features and the relations between the classes. The diagrams' two main purposes: general conceptual modelling of the systematic's of the application, and translating the models into programming code for detailed modelling.
#### 3. Sequence Diagrams:
The sequence diagram uses UML to describe the way the system makes a single process. Sequence diagrams intend to describe a single process and explain how the system and its components perform this process in time sequence.

#### In addition, the document consists of:
* Data Base information - how to save the data and the type of files the system will keep.
* Non-functional requirements – we will explain how the design meets the requirements.
* Risk management – we will present a table reviewing the risks that may arise during the project. We will discuss the severity of the risks' impact on the project, the probability that the risk will occur, and describe the steps we will take in lowering the risk and dealing with the risk if it will occur.
* Product documentation - documentation is scheduled to be delivered with the system and contains user manual.

### Main Product Features & Capabilities

| # | Capability | Description | Risk Level |
|---|------------|-------------|------------|
| 1 | Text-to-Speech | To meet the client needs the system should read the input sentences out loud | Critical |
| 2 | User Interface | present all the user's relevant data in a concise and easy to understand manner. | Critical |
| 3 | Add new Item (sentence or category) | The user can add new items to the system. In the adding process the user must specify the parent category. | Medium |
| 4 | Add Image to Item | The user can add new items to any category, and attach image to it. The user can choose to attach the image from the web, the phone gallery or the phone camera.  | Medium |
| 5 | Google API's | In the app we will us a variety of google's service like log-in and search images online. The connection between our app and Google services should be smooth as possible. The work with Google's API is known for the moment | Medium |
| 6 | Saving app's Information | We want to give the user the full user experience, that for we want to save the user information on a cloud that can offer access from different platforms (like Google Keep) or at least create backup and save the user's backup online for restoring the app if needed (like WhatsUp). | Low | 

## Related Documentation
- [Risk Management](https://github.com/DavidDr90/Lets-Talk/wiki/Inception#risk-management)
- [[User Manual]]

## UML Modeling

### Deployment Diagrams
* Each user connects to the website-app server with firebase authentication.
The firebase is the hosting server and also the database (NoSQL) of the application.
* Each user has images that relevant to his categories and phases, because of that we need data hosting server. (Image hosting) the user will upload or select relevant image and it will be uploaded to our hosting server.
* On saving a phase, the application will request audio files from Kolfix speech server. the data will return to the application and will be saved on our Hosting server.

![Deployment Diagram](https://github.com/DavidDr90/Lets-Talk/blob/master/images/DeploymentDiagram.jpg)

### CRC Cards & Class Diagrams
![Class Diagram](https://github.com/DavidDr90/Lets-Talk/blob/master/images/UML%20Diagrams/Class%20Diagram.jpg)

### Behaviour : Sequence and State Diagrams
#### The State Diagram:
Each state represent a functionality of the application, and the transitions between states represent the behavior of the systems.The first state is the login to the system- be logged in to the system is a pre-condition for using the system. Then, the main screen displayed to the user. The user can choose which fuctional of the application he want to use, the state chart shows the hierarchy of states for each function.

![state Diagram](https://github.com/DavidDr90/Lets-Talk/blob/master/images/stateChart%20.jpg)

#### The Sequence Diagram:
The Sequence diagram represents the situations hierarchy for each function of the application by set of actions between diffrent actors as a function of time. This diagram gives a peek behind the Scene of each action that the user can do, the implications of the action on the database and the connection between the actors that supply the service to the user.

##### To see all the sequence diagrams please visit the [diagrams folder](https://github.com/DavidDr90/Lets-Talk/tree/master/images/UML%20Diagrams)

### Data Storage and Management
The system data will be managed by a database that will coordinate and link all customer information.
In addition, our system will store images and audio files that will be stored on an external storage server.
For good measure, each user will have a storage folder within the main storage server, which will only have access to this folder, download and upload its files.

#### Diagram of DB relationships:
![DB Relationships](https://github.com/DavidDr90/Lets-Talk/blob/master/images/DB%20relationships.png)


### Non-functional Requirements
* Intuitive user interface, clearly navigatable
* Editing can be done with exactly 2 clicks from main screen
* Cloud sync after every user session
* The app will be ready within 2 sec from starting it
* Responsive GUI
* Conviniet UX for users suffering from Aphasia
* The GUI will be designed in three dominant colors
* Communication with the TTS server will be establishd under 30sec 


<!--
#### Security

### Initial Test Plan (optional)

### Wireframes

-->