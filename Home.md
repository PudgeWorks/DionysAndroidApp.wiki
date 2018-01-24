# Summary

The function of this app is to be able to browse your local venues such as restaurants, bars, pubs, cafes etc. and by clicking on them the user can see all the dionys-users present in that location. User can further examine the other users profiles and create their own. Further more, the user can message any user in the same physical location (registered venue recognized by the app) and message any other dionys-user present. App usage is reliant on GPS tracking, and will update the users location in intervals. 

# User Stories

## MVP
1. As a user I want to be able to browse the local venues so that I can browse their users.
2. As a user I want to be able to browse the users under each venue so that I can see who is where and see their profiles.
3. As a user I want to be able to browse the profile under each user so that I can decide whether to try and contact them.
4. As a user I want to be able to be seen with my profile in the user list for the venue I'm physically at so that others browsing that venue can read my profile and see where I am.

## Full feature
1. As a user I want to be able to register a user account so that I can enter my information.
2. As a user I want to be able to login with my user account so that I can use the application.
3. As a user I want to be able to edit my profile information, including a picture, display name, marital status, age and profile text. 
4. As a user I want to be able to read and write messages to and from any user in the same venue location I am physically at so that I can talk to them.

## Use Case Diagram

![ucg](https://www.lucidchart.com/publicSegments/view/149aedcb-7cd4-4fc9-8043-c0ab09d538c0/image.png)

# Architecture

![architecture](https://www.lucidchart.com/publicSegments/view/b7413b41-05a7-43ee-8779-a6859386a62f/image.png)

# User Interface

Arrows leaving the circle indicates swipe direction. Arrow to the left means finger movement to the left that then swipes the current view to the left, moving screen right to the new view. Arrow towards the center of the circle means tap.

![](https://github.com/PudgeWorks/DionysDocumentation/blob/master/ui%201.png)

![](https://github.com/PudgeWorks/DionysDocumentation/blob/master/ui%202.png)

# Database structure

![db](https://github.com/PudgeWorks/DionysDocumentation/blob/master/tietokantakaavio.png)

# Class diagram

Check [here](https://raw.githubusercontent.com/PudgeWorks/DionysDocumentation/master/luokkakaavio.jpg) for larger version.

![cd](https://github.com/PudgeWorks/DionysDocumentation/blob/master/luokkakaavio.jpg)

# Knowledge areas involved

* Activities
* Fragments
* Gestures
* Views (+ holders, managers, adapters)
* Async-threading
* SQLite connection and CRUD
* HTTP Request
* JSON-parsing
* Object-parsing
* Interfacing
* Bundling
* Dispatching
* Parceling
* Access Rights
* GPS usage