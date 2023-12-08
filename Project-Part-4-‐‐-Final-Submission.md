# 1) Addressing Feedback:
- We were not provided much (if any) feedback on the progress of part 3 of our app. Most of the feedback we obtained was to do with general flow of how we could avoid potential issues, such as implementing a system to force a compile before a git upload, or encrypted user authentication. We chose to not incorporate these features, as they weren't required by the assignment specifications, and due to our time restraints we were unable to look into them further. They was no other feedback given to us to fix for part 4
# 2) Code Base of Prototype:
- We happy with the current state of our app, and we have all of the features originally planned to have completed. Here is a list of all the features available in the app (and if there is any "outstanding exceptions" they will be listed aswell
- A Login screen with authentication (non-encrypted).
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
- you can click the item icon on the home screen to open the camera to take a picture (pictures taken this way are saved to the phones gallery)
- you can click the scan button to open up the phone scanner, this will allow you to scan a bar-code and add an ENTIRE item to our app, including all of its properties and properly synced to the database
- you can click the apply tags button to allow the selection of multiple different items, and apply one of more tags from the app to the desired items
- At the bottom of the screen you can sort (in ascending or descending order) by all the required criteria, such as name, date, make, ect.
- Filtering is *built into the search bar*. as a search and filter are primarily the same thing, anytime you search by a key-word, it will also filter according to look for tags, and other like keywords
- Filtering by date is a separate button found at the bottom of the screen to allow a date range to be selected
- when viewing an item, you can click the Image Gallery button to view images attached to that item
- You can either take a picture from the image gallery page, or you can open up your phones gallery to select 1 -> n images to sync to your item.
- you can edit an items properties if its data ever needs to be changed (with the exception of the *name*, as this is an identifyer for the item. in order to change the name, you must create a new item).
- when updating or adding an item, you can scan to obtain serial numbers and description

These are all of the features of the app!
# 3) Code Documentation:
- Code has been well documented to explain the purpose of each function, and what complex parts of each function are doing. Each class and function also are filled with proper javadoc to allow for easier viewing of the functions and proper conventions
# 4) Test Cases:
- Each Relevant class and UI has been vividly tested to account for many different possible situations
- Due to the nature of our app being connected to firestore, we have some of our Function JUnit tests within the ( androidTest ) folder to allow them access to the android system. this allows us to properly tests our system including the ability to access our database
- getters and Setters are not tested, as there is simply no logic to test within them
# 5) Object-Oriented Design:
- All information about our OOD can be found at the following link. please view the "part 4" entries on this page [[https://github.com/CMPUT301F23T24/KeepItAll/wiki/Object-Oriented-Design]]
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
- Bi-weekly: [[https://github.com/CMPUT301F23T24/KeepItAll/wiki/Bi%E2%80%90Weekly-Check%E2%80%90Ins]] (this wasnt used in part 4, only the meetings)
# 9) Demonstration::
- We plan to demo our App to the Lab
# 10) Tool use:
- we actively use discord commits and a saftey "pull request" system to ensure quality code is always added to our app
- in order for any code to reach our primary code, we must have another member of the group view it. this allows for feedback and quality control for our project
- we also use the issue system and backlog to track what work needs to get done
- Discord was our primary source for Scrum meetings, but we have recently started to transfer the information over to our Meeting wiki


#11)

CUSTOM BARCODES FOR  SCANNING PURPOSES-


<img width="305" alt="barcode1" src="https://github.com/CMPUT301F23T24/KeepItAll/assets/95205707/231b674b-9095-4115-b6ce-8cf4cc6afc32">


<img width="296" alt="barcode2" src="https://github.com/CMPUT301F23T24/KeepItAll/assets/95205707/58814cd5-fa9d-47e4-9854-bf25b6e2f1b5">
