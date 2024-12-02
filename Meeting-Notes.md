# October 03:
- Decided distribution of work Part 2: Figma UI Mockup & Storyboard (Cristina, David), CRC cards (Ishaan, Eric), and Backlog (Nathan, Harsh).

# October 10:
- Discussed some small details of Backlog, such as adding acceptance criteria and any unknowns, adding description, etc.

# October 17:
- Decided initial distribution of work for Part 3: 

Cristina, Nathan, Eric:
1. Create Base classes as defined by CRC cards.
2. Create respective tests for these classes to ensure proper functionality.
3. Create JavaDoc for each necessary class and method.
4. Create XML files for UI Mockups for Espresso

Harsh, David, Ishaan:
1. Create necessary Views, Activities, Dialog boxes, or fragments, to satisfy UI navigation requirements.
2. Ensure proper reads and writes from a Firebase database for login and events.
3. Implement the 21 user stories illustrated by the Half-way checkpoint issue.
4. Write tests for the activities, documentation, and ensure nothing crashes.


# October 31:
- The XML for the UI is mostly complete.
- All the model classes exist.
- Sign-in functionality exists using firebase.
- Users shouldn't have to "sign-in", rather the app should use the device ID.
- A UML diagram is required for part 3.
- If a non admin user attempts to log in, there should be an error message.
- We have to:
  - Update the UI mockups.
  - Finish the functionality.
  - Create UML diagrams.

# November 07:
- Write tests: UI tests and Unit tests (don't connect to firebase, make kinda like a mock firebase)
- Update UI Mockup (if needed)
- Update Wiki checklist of user stories for halfway point
- Update Meeting notes to have more dates and corresponding details - Cristina
- Organize files in Android project better.
- Update backlog every time we finish something or is in progress. Assign the main person(s) working on each User Story.

# November 21:
**_1. Some key things to change/fix in our project from functionality as seen from our demo:_**
- Fix some small bugs.
- Fix the QR code scan.
- Make sure each event is tied to a facility: if we delete a facility, the app should warn the user that all events linked to that facility will be deleted too.


**_2. For project pt 4 - work distribution:_**

David, Harsh, and Ishaan:
- Fix the issues with the app's functionality from what we saw in our demo.
- Implement remaining functionality.

Nathan:
- Testing (fix and finish)
- Update UML

Eric:
- Testing (fix and finish)

Cristina:
- Update XMLs according to UI Mockups
- Update Figma UI Mockup and Storyboard 


# November 28:
- Issues to be fixed:
  - Facilities need to be linked with Events (Two-way constraint).
  - Input constraints for Making events: Date must be a timestamp > current timestamp; don't allow random numbers as the date.
  - Event Page not opening upon scanning QR code.
  - Organizers can only see the IDs of the users, we need to show them the names as well.
  - If making an event on a different device and accepting it as an attendee on a different device, things break and it doesn't show accept / decline options.
  - Can't update description in the Pending events section when it is actually changed in the Firebase db

- Things to implement/finish: 
  - Need to implement waiting list logic (in case an attendee denies invitation)
  - Notifications for event decisions (Confirmed or Denied)
  - Notification for waiting list candidates who get picked. 
  - In the create new event form: allow the user to exit the form on both pages with the 'x' button (page 1) and the 'exit form' button (page 2), and allow them to use the 'go back' button to go from page 2 to page 1.
  - Fix Edit Event.
  - Implement Admin functionality (Ishaan, Harsh, David)

- Other things to finish and to remember:
  - Finish the tests: use Firebase emulator or mockito (Eric & Nathan)
  - Update UML (Nathan)
  - Finish updating Figma UI Mockup & Storyboard (Cristina)
  - Finish updating the last XMLs according to UI Mockups (Cristina)
  - Make sure to keep the Backlog up to date.
  - Group our files by MVC and then group them by admin, attendee, and organizer inside that.
  - Delete any commented code that we do not need before submitting.
  - Add custom icon/image for our app (extra)


# Dec 02:
- We met one last time to test out everything in our app (functionality, UI & Unit tests) and make sure it runs smoothly.
- We had a practice session for the demo.
