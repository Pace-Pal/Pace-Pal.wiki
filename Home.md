Welcome to the Pace-Pal wiki!

[1. Introduction](https://github.com/AzureDoritos/Pace-Pal/wiki#1introduction)
[2. Software Description](https://github.com/AzureDoritos/Pace-Pal/wiki#2-description)
[3. Database](https://github.com/AzureDoritos/Pace-Pal/wiki#3-database)
[4. Requirements](https://github.com/AzureDoritos/Pace-Pal/wiki#4-requirements)
[5. Plan](https://github.com/AzureDoritos/Pace-Pal/wiki#5-plan)

# 1.********Introduction********
***

## **1.1 Application Overview**
  
Pace Pal in an app that communicates the real-time distance traveled between two people who happen to be walking or running.

In a world of fitness, PacePal allows friends to do Collaborative Cardio. How does this work? Two people in completely different locations are able to walk or run together in real-time.

Users will have the freedom to choose from 3 modes: **Competitive, Collaborative, and Social.**

* **In the Competitive mode,** friends decide on a Goal Distance; for example, two friends want to see who runs 3 miles first. PacePal will silmutaneously track each friend, although they may be competing in two completely different neighborhoods. 

* **In the Collaborative mode,** two friends work towards a common goal; for example, two friends want to walk a **combined** distance of 4 miles. PacePal gives those friends the flexibility to walk in their own respective locations, while still working on the same goal.

* **In Social mode,** users are able to have a stress-free experience, void of any goals or competition. PacePal will facilitate a friendly cardio session, tracking their stats, but not encouraging competition. 

## **1.2 Scope**

In a growing world of fitness an app to revolutionize fitness is essential. That is where PacePal comes in. PacePal is an app that will encourage friends to come together and work out. PacePal will encourage people to go out and work out together by allowing friends to run or walk in real time. PacePal will provide several functionalities that will allow individuals to track their daily, weekly and monthly stats.
Every user will have an account where they can track their statistics and connect with their friends.



Features:

&#127939; Keep Track of distance of a person (two people, more?)

&#10084; Cardio stats 

&#127908; Voice Feedback

# 2. Software Description

## 2.1 The Client
The client for Pace-Pal will be a mobile application created using c++ with Android Studio as an IDE. The application will be the primary interface through which users initiate actions provided by our app. These actions include signing in, messaging other users, initiating one of the three modes (competitive, collaborative, and casual), and viewing their cardio stats. A GUI will be provided to enhance the user experience as they initiate these actions and will be created with Android Studio's Layout Editor. 

## 2.4 The User
The user for Pace-Pal only interacts with the mobile application GUI. From this GUI they must be able to perform all of the applications functionalities with ease.

# 3. Database

## **3.1 Database Overview**

The database stores user accounts, statistics and real time information such as current individuals logged onto Pace-Pal. User accounts and statistics will be stored via Firebase, a mobile and web application development platform. Firebase has a real time database service called Firestore which allows the app data to be synchronized with the users. With Firestore  data can easily stored, synced and queried on mobile and web apps. 

## **3.2 Structured Database**
Since Pace-Pal will give the user the ability to check statistics for daily, weekly, and monthly achievements it is necessary to have a well structured database. With Firestore it is possible to structure data in many ways. A hierarchy can be created to store related data that can be easily retrieved using expressive queries.

# 4. Requirements 

## 4.1 UI Requirements
Login Page, Main Menu, Stats Page, Map Display W/ Live Distance Tracking Feed,etc

## 4.2 Functional Requirements 
Profile System, Messaging System, Distance Tracking, Competitive Mode, Collaborative Mode, Social Mode, Stat Tracking System

## 4.3 Usability Requirements
Things our app needs in order to ensure good user quality of life. Examples would be quick creation of sessions, responsive menus, support for multiple phone resolutions, etc.

# 5. Plan
Outlines the timeline we want for getting this thing done on time. 

| Week   | Front-End Goal| Back-End Goal |
|--------|---------------|---------------|     
| 1-2    | UI Plan Finished| Firebase Integrated into Project

## 6. Team Members
* Aaron Marroquin
* Feliciano Murillo
* Marissa Palos
* Mason Juarez

## 7. Lab hour
3:30 Lab

# Diagrams

![](https://i.imgur.com/phwEQZq.png)
<iframe src="https://marvelapp.com/5j1dga3?emb=1&iosapp=false&frameless=false" width="390" height="755" allowTransparency="true" frameborder="0"></iframe>

