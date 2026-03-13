**February 15-21** **- INITIAL TASKS (PROJECT PART 2)**

Discord meeting to discuss splitting tasks
* Grace - CRC Cards, Figma UI for Admin
* Nathaniel - CRC Cards
* Karina - Backlog, Figma UI for Organiser
* Sarang - UI Explained, UI Storyboard
* Viktoria - UI Explained, UI Storyboard
* Rehaan - Backlog

***

**February 22-28** **- REFINING INITIAL TASKS**

* Grace - CRC Cards, Figma UI for Admin
* Nathaniel -  CRC Cards
* Karina -  Backlog, Figma UI for Organiser
* Sarang -  UI Explained, UI Storyboard
* Viktoria - UI Explained, UI Storyboard
* Rehaan -Backlog

***

**March 1-7** **– PLANNING STAGE**

* Grace - Plan general app structure with team, distribute responsibilities within the group
* Nathaniel -  Plan general app structure with team, distribute responsibilities within the group
* Karina -  Plan general app structure with team, distribute responsibilities within the group
* Sarang -  Plan general app structure with team, distribute responsibilities within the group
* Viktoria -  Plan general app structure with team, distribute responsibilities within the group
* Rehaan - Plan general app structure with team, distribute responsibilities within the group

***

**March 8-14 –  IMPLEMENTATION STAGE (PROJECT PART 3)**

Viktoria:
* Worked on Entrant issues/implemented views for Entrant - US 01.01.01, US 01.01.02, US 01.01.03, US 01.01.04, US 1.02.01, US 01.05.04, US 01.07.01.
* Implemented Splash Screen with auto-routing: checks Firestore for existing user profile by device ID, routes returning users to Main Menu and new users to Registration
* Implemented Registration Screen (US 01.07.01): entrants identified by device ID with no username/password, profile saved to Firestore "users" collection, role selection limited to Entrant/Organizer (Admin added manually via Firebase Console)
* Implemented Main Menu with event browsing (US 01.01.03): horizontal event cards and popular events list populated dynamically from Firestore, bottom navigation, search bar, Scan QR Code button, and filter tabs
* Implemented All Events screen with search and filtering (US 01.01.03, US 01.01.04): text search by event title, quick-access filter chips (All/Open), and category dropdown that populates dynamically from event data in Firestore
* Implemented Event Detail screen with Join Waitlist (US 01.01.01): displays event poster area, title, location, price, description, registration status, rating, and registered count; "Join Waitlist Now" button executes an atomic Firestore transaction adding the user to the event's waitlist array and creating a waitlist entry document
* Implemented Confirmation Dialog screen: displays event name with "You're on the waiting list!" confirmation and navigation to My Waitlist
* Implemented Your WaitList screen (US 01.01.01, US 01.01.02): shows all events the user has joined with colour-coded status badges (Waiting/Selected/Rejected), "Quit Waiting List" button lets users leave via Firestore transaction
* Set up Firebase integration: created FirebaseHelper with Firestore transactions for join/leave waitlist operations, DeviceUtils for stable device identification
* Created test cases using Mockito and Espresso for EventTest, WaitlistEntryTest, and EntrantFlowIntentTest
* Created supplementary app functionalities (buttons, bottom navigation between screens, fonts, app logo, icons drawables)

Karina: 
* Implemented Organiser views/stories:
* US 02.01.01 – Create Event and generate event QR code
* US 02.01.04 – Set and manage event registration period
* US 02.02.03 – Enable optional geolocation requirement for events
* US 02.03.01 – Set optional waitlist limit for events
* US 02.04.01 – Upload event poster
* US 02.04.02 – Store and display event poster image
* Updated figma UI pages for organiser corresponding to the changed UI stories
* Created Test cases and Javadocs:
 	“MainActivityTest”
 	“OrganiserCreateEventFragmentTest”
 	“OrganiserEventDetailFragmentTest”
 	“OrganiserHomeFragmentTest”
 	“OrganiserEntryActivityTest”
 	“OrganiserFirebaseUtilsTest”
 	“OrganiserPosterUtilsTest”
* Created Test cases and Javadocs for Mainactivity
* Implemented Form validations for Event Creation (eg. required field validation, price validation, date ordering validation, numeric parsing validation, number picker dialog, calendar based date picker)
* Created supplementary app functionalities (eg. back button, bottom bar, log out button, main menu, event status types)
* Firebase / Backend Integration
* Firestore Event creations and updates （Event updates when editing existing events， Automatic event status updates when registration deadlines pass, DeviceUtils.getDeviceId(), local image selection using ActivityResultLauncher, QR generation based on event ID, share functionality using Android Intent)

Grace: 
* Worked on Admin issues/implemented views for Admin - US 03.05.01, US 03.04.01, US 03.02.01, US 03.01.01
* Implemented Main Menu for navigation to event and profile pages
* Implemented All Events screen for Admin browsing with delete events functionality
* Implemented Event Deletion Confirmation screen with event details
* Implemented All Profiles screen for Admin browsing with delete profiles functionality
* Implemented Profile Deletion Confirmation screen with profile details
* Implemented role login option for “admin” in FireStoreHelper which automatically takes admin to admin main menu
* Updated Figma UI pages for Admin corresponding to changed UI stories
* Created test cases for AdminEventRemovedActivity, AdminEventsActivity, AdminMainMenuActivity, AdminProfileRemovedActivity, AdminProfilesActivity
* Created supplementary app functionalities (eg. back button, main menu, top bar)
* Added Sprint Planning to Wiki

Nathaniel 
* Worked on issues for Entrants, mainly notifications and the redraw process for Entrants who did not make the draw: Issues US 01.04.01,US 01.04.02,US 01.04.03,US 01.05.01.
* Implemented the Notification page for entrants to see their notifications.
* Connected firestore to store notifications for each unique entrant.
* Connected the lottery system to the notification system so that redraws could happen for entrants that didn’t make the first draw. 
* Implemented Firestore updates for when an entrant accepts, declines, or redraws. 
* Implemented the accept and decline notification screens.
* Updated Figma UI pages for Entrant corresponding to changed UI stories.
* Created unit tests using Junit to test the notification flow by manually adding notifications.
* Created supplementary app functionalities (eg. navigation buttons, main menu )


Sarang
* Worked on issues for Entrants/implemented views for issues US 01.02.04, US 01.02.02, US 01.02.03
* Implemented update profile page
* Implemented delete profile page
* Implemented registered event history page
* Implemented supplementary app functionalities such as hamburger navigation
* Updated UI pages with UI stories
* Updated Figma UI pages for Entrant corresponding to changed UI stories


Rehaan:
* Worked on Organizer issues for lottery system and entrant list views - US 02.05.02, US 02.05.03, US 02.06.01, US 02.06.02.
* Implemented Lottery.java: pure Java lottery engine with no Android or Firebase dependencies, randomly samples entrants from the waiting list using Collections.shuffle()
* Implemented InvitedEntrantsActivity: queries waitlist_entries where status = "selected", fetches each user's name and email from the users collection, displays results in a list for the organizer
* Implemented CancelledEntrantsActivity: same pattern as InvitedEntrantsActivity but filters by status = "cancelled" with a red cancelled status badge
* Modified OrganizerEventDetailFragment: added lottery dialog with sample size input, draw replacement confirmation dialog, and wired buttons to InvitedEntrantsActivity and CancelledEntrantsActivity
* Modified FirebaseHelper: added executeLotterySampling() with batch Firestore writes and notification creation, drawReplacementApplicant() which reuses executeLotterySampling with sampleSize=1, and getEntriesByEventAndStatus() for querying by event and status
* Created UML class diagram for Part 3 halfway checkpoint covering all classes, relationships, navigation flows, and Firestore schema, exported as PNG and uploaded to GitHub Wiki
* Created unit tests: LotteryTest (11 tests), WaitlistEntryTest (5 tests), all passing

