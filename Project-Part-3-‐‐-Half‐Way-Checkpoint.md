# 1) Addressing Feedback:
- Primary Feedback we got on project part 2, was the need to improve our CRC and design for our app. this was accomplished by doing a complete overhaul of our CRC cards to add all the cards we were missing in part 2, along with all the extra cards we realized we would need for project parts 3 and 4. We have also updated our UML diagrams to match with the Corresponding changes to the CRC cards.
These can be viewed by looking at our OOP design page and viewing the ladder half. [[https://github.com/CMPUT301F23T24/KeepItAll/wiki/Object-Oriented-Design]]
# 2) Code Base of Prototype:
- We are very happy with the Code Base of our Prototype, we have alot of functionality to allow for for a user to have a very accurate idea of what our app has to offer. we have the following features within our Prototype:
- A Login screen with authentication
- Unique user profiles
- User profiles syncd to an online database (firestore)
- Registration system, to sync to firebase
- Each user has a unique set of items saved to their profile
- View your active list of items
- press the Delete button to toggle "delete" mode, where you can select multiple items and delete everything selected (synced to the database)
- press the Add button to traverse to our add item screen!
- Add item details to create an item and then press the Save icon in the top right to save your new item (which will be saved in the database in your account)
- At the buttom of the home screen, the sum total cost of all your items will be displayed
- There is also a search and sort buttons, however those will be implemented in the final release!
- Click on an item within the home screen to view its properties, here you will see all the information you entered within the item
- Clicking on the Edit symbol in the top right will allow for you to edit the properties of an item (however, this is currently not-synced to the database, but will be done for the final release)
- You can also click the icon of the item to traverse to a page to allow you to change the items image aswell ( not syncd to database yet )

# 3) Code Documentation:
- Code has been well documented to explain the purpose of each function, and what complex parts of each function are doing. Each class and function also are filled with proper javadoc to allow for easier viewing of the functions and proper conventions
# 4) Test Cases:
- Each Relevant class and UI has been vividly tested to account for many different possible situations
- Due to the nature of our app being connected to firestore, we have some of our Function JUnit tests within the ( androidTest ) folder to allow them access to the android system. this allows us to properly tests our system including the ability to access our database
- getters and Setters are not tested, as there is simply no logic to test within them
# 5) Object-Oriented Design:
- Based off the feedback we have gotten in the previous part, we have well expanded our OOD. to view all our changes, please view the ladder half of this page. [[https://github.com/CMPUT301F23T24/KeepItAll/wiki/Object-Oriented-Design]]
# 6) Product Backlog:
- We have kept an active backlog of our work through the use of issues. We designate the stories (and other needed specifications we see that we need) as issues and attach them to our backlog
- As we finish and pull updates to our app, we work through these based off story points, priorities, and specific developer timeframes.
- We typically connect these to our sprint planning, as we attempt to keep constant progress working through the stories and requirements
# 7) User Interface Mockups and Storyboard Sequences:
- We are actually very happy with the current state of our UI. each currently accessible page has a close to final UI design
- We have designed to take the approach of having good UI for each accessible part of our app, rather than having access to the entire app with broken and non-working UI
- As we add our next primarily classes for Scanning and Photographs, we will be adding the UI for them
# 8) Sprint Planning and Reviews:
- We created a simple scrum meeting plan at the start of our app. we have been having two different primarily meetings, our main meetings and our Bi-Weekly meetings.
- Weekly meetings take place on Wednesday, and is when we all meet up, discuss what we got done, what didnt get done, and what we want to try to get done for the following week. this is also when we would classify stuff as "due" to ensure that by the next weekly meeting we could start.
- Secondly we had Bi-weekly meetings which we used as a form of "check-in" this would allow for members of the group to let the rest of the group know how progress on their part of the app is going, and if they are behind or need help with something.
- For logs of each members contribution to these meetings, please view
- Meetings: [[https://github.com/CMPUT301F23T24/KeepItAll/wiki/Meetings]]
- Bi-weekly: [[https://github.com/CMPUT301F23T24/KeepItAll/wiki/Bi%E2%80%90Weekly-Check%E2%80%90Ins]]
# 9) Demonstration::
- We plan to demo our App to the TA
# 10) Tool use:
- we actively use discord commits and a saftey "pull request" system to ensure quality code is always added to our app
- in order for any code to reach our primary code, we must have another member of the group view it. this allows for feedback and quality control for our project
- we also use the issue system and backlog to track what work needs to get done
- Discord was our primary source for Scrum meetings, but we have recently started to transfer the information over to our Meeting wiki