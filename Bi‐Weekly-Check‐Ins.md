# October 13, 2023 - Friday:
### Cohen: 
* I have not looked into the UMI or interface layout yet, hoping someone else can take the lead on that one
* I have mostly set up the Backlog and created issues for what we need to get done by next week, please check it out
https://github.com/CMPUT301F23T24/KeepItAll/issues
* I will also work on setting up the Git Wiki page so that we can actually organize our submissions. ill try to get this stuff fully done by Monday. at that point i will be more avaliable to help with UI

### Silin, Karl:
* Worked on CRC cards, UML diagram
![image](https://github.com/CMPUT301F23T24/KeepItAll/assets/106904498/8065126c-d336-46b4-9e1a-5e446f8719bd)
![image](https://github.com/CMPUT301F23T24/KeepItAll/assets/106904498/152702d5-92e1-4869-a550-f05d1cb1422b)

### Tristan, Aryan, Anurag:
* Worked on UI storyboard

# October 16, 2023 - Monday:
### Karl: 
* working a little bit on the UI diagram
* expanded the Change Logo Page
![image](https://github.com/CMPUT301F23T24/KeepItAll/assets/106904498/2750be76-a5bf-41ea-96c9-a6dd71593b14)
* added meeting summary for last Wednesday

### Cohen:
* Also helped work on the UI diagram, we transtioned it over to a different version of figma that has alot more options and freedom https://www.figma.com/file/D0Koqnn0qrD376s2Uh0h0Y/KeepItAll?type=design&node-id=0%3A1&mode=design&t=wClUmFls3jafvprd-1 we are just copy pasting sections of the template over, to have a more visual representation

### Silin:
* looking into UI diagram as well
* added features to our wiki home page

### Aryan, Tristan, Anurag:
* Modified the UI diagram and added the comments

# October 20, 2023 - Friday:
### Cohen:
* I started work on the user class, but I haven't got around to finishing it yet, but I should have it ready to merge by Monday

### Silin:
* I started work on the item class, will try to finish before Monday night

### Karl:
* Just started working on the tag class

### Anurag/Aryan:
* Have looked at out work. We’ll be dividing it accordingly and start coding

### Tristan:
* I haven’t had the time to start coding yet.

# October 23, 2023 - Monday:
### Silin:
* I finished Item base class, will finish the corresponding test class before lab

### Cohen:
* My user class is "done" (as done as i really can be until UI is added), and i have the class created for testing (but no test cases yet, not much to test)
* I decided to take a peek and start looking into UI a bit, just so its easier to do once we get more into UI

### Karl:
* I made a PR for my tag class

### Anurag/Aryan:
* Have started working on the base class and will finish it soon 

### Tristan:
* I’ll get going with my branch and coding when I get the time to do so

# October 27, 2023 - Friday:
### Cohen:
* I havent had much time to work on login yet

### Silin:
* I just start a little bit on the add new item page, will continue work on it during weekend

### Karl:
* I've started working on the view page as well

### Tristan:
* Wrapping up KeepItAll class. I’ll try to start the Tags if I can squeeze some time for it over the weekend.

### Anurag/Aryan:
* Have started the work and will continue working on it  on the weekend as well.

# October 30, 2023 - Monday:
### Cohen:
* I'm still a bit behind due to how chaotic of a week i have with 229, but I should be able to get the Login screen functional by Wednesday.

### Silin:
* I finished the add new item page layout, I plan to complete the functionality by Wednesday.

### Karl:
* I worked on the frontend of home page and view item page, I'll work on the backend today and tomorrow. The frontend isn't final. 
![image](https://github.com/CMPUT301F23T24/KeepItAll/assets/106904498/b90ac2ae-aa48-447f-bc0c-e4a9f6db7c74)
![image](https://github.com/CMPUT301F23T24/KeepItAll/assets/106904498/6ee637ea-891a-43b6-8b16-120bfe712df5)

### Tristan:
* Not much change from me except doing the function in KeepItAll to check if the usernames of two users are the same.

### Anurag/Aryan:
* We’re almost through with the logo and starting with the documentation on the firestore. Will push it to git soon.

# November 3, 2023 - Friday:
### Silin:
* I finished the ability to create a new item, will continue work on adding it to our item Manager/edit item.

### Cohen:
* Finished the keep it all singleton, general user login / registration page along with full UI testing (will get to function testing soon).
* Currently working on adding firestore to the login page for user account.
* Also working on making adjustments to User to actually give it an item Manager.
* Which also notes I have created the forestore database, I needed it for testing. I'll figure out out to send it to everyone once I do my pull request.

### Karl:
* Haven't had too much time to work on this, but i just integrated the ItemManager to homePage and edited viewItem to include name and serial number.

### Anurag/Aryan:
* Have started looking into firestore for USERS and would be ready for the functionality for the ChangeLogo by end of today.
* About the uml and crc cards, I think we’ll be looking at that this weekend.

### Tristan:
* Started Tag. In the middle of doing a “tags menu” right now. I finished the outlook of an individual tag.


# November 6, 2023 - Monday:
### Silin:
* I finished the ability to make new item visible on the Home Screen. Will continue work on error checking.

### Cohen:
* Synced the project to Firestore, Now when you created a user, that user is stored in the system and you can close the app and re-open it and login.
* Also it stores / loads any EXISTING items that are within the users ItemManager.
* Just need to figure out how to update the items of an existing user, and firebase will be good to go. 

### Anurag/Aryan:
* I think we’re already done with the change logo functionality. This weekend was a busy one so running a lil bit behind on uml and crc cards.

### Karl:
* Worked on UI on itemGallery, changeItemLogo during the weekend. added the option to select multiple items when deleting, just modified the homePageActivity to get the itemManager from user.
* Finished transferring our check-ins from discord to Wiki.

### Tristan:
* Sorry for the late check-in. I’m still doing the tag menu. Hopefully finish by tomorrow or Wednesday.

# November 10, 2023 - Friday: Reading Week / NO CHECK-IN
# November 13, 2023 - Monday: Reading Week / NO CHECK-IN
# November 17, 2023 - Friday: Reading Week / NO CHECK-IN
# November 21, 2023 - Monday: NO CHECK-IN as meeting has not commenced for the following week yet.

# November 24, 2023 - Friday:
### Karl:
* I started working on search/filter, it works for name, description keywords, and make for now.

### Anurag/Aryan:
* Worked on scanning functionality. Not fully working. Camera’s having a problem and will continue working on it to get it done asap.

### Cohen:
* Created a way for the user to take pictures can also access the phones gallery, and select up to n photos and pulls them into a list.

### Silin:
* Works done:
1. created add tag UI
2. created view tag UI
3. created tag testing
4. create TagsManager 
5. created TagsManager testing






