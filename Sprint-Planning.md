# WAITWELL PROJECT SPRINT PLANNING
### **PROJECT PART II**

Division of work and what each person worked on

> **February 15-21 - INITIAL TASKS (PROJECT PART 2)**

Discord meeting to discuss splitting tasks

* Grace - CRC Cards, Figma UI for Admin
* Nathaniel - CRC Cards
* Karina - Backlog, Figma UI for Organiser
* Sarang - UI Explained, UI Storyboard
* Viktoria - UI Explained, UI Storyboard
* Rehaan - Backlog

> **February 22-28 - REFINING INITIAL TASKS**
* Grace - CRC Cards, Figma UI for Admin
* Nathaniel -  CRC Cards
* Karina -  Backlog, Figma UI for Organiser
* Sarang -  UI Explained, UI Storyboard
* Viktoria - UI Explained, UI Storyboard
* Rehaan -Backlog

> **March 1-7 – PLANNING STAGE**
* Grace - Plan general app structure with team, distribute responsibilities within the group
* Nathaniel -  Plan general app structure with team, distribute responsibilities within the group
* Karina -  Plan general app structure with team, distribute responsibilities within the group
* Sarang -  Plan general app structure with team, distribute responsibilities within the group
* Viktoria -  Plan general app structure with team, distribute responsibilities within the group
* Rehaan - Plan general app structure with team, distribute responsibilities within the group

***

### **PROJECT PART III**

> **March 8-14 –  IMPLEMENTATION STAGE**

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
* 	“MainActivityTest”
* 	“OrganiserCreateEventFragmentTest”
* 	“OrganiserEventDetailFragmentTest”
* 	“OrganiserHomeFragmentTest”
* 	“OrganiserEntryActivityTest”
* 	“OrganiserFirebaseUtilsTest”
* 	“OrganiserPosterUtilsTest”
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
* Implemented update profile page and firestore updates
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

***

### **PROJECT PART IV**

> **March 15 - March 21st**

Viktoria: 
* EventTest, EntrantFlow intent test, AllEventsFilterTest, .gitignore updates.
* Hamburger menu / navigation fixes for all the pages in Entrant + Organiser
* Created OrganiserBaseActivity for reuse, fixed Profile bug that opened the registration page.
* Worked on feedback from TA to fix the bugs.

Karina:
* Built the organizer waitlist request flow in ViewRequestsActivity and WaitlistEntrantAdapter, including loading waiting entrants, search filtering, accept/decline actions, and profile preview support (US 02.02.01).
* Added organizer-side notification sending from waitlist actions, including chosen and not-chosen notification paths through Firestore writes (US 02.05.01, US 02.07.01).
* Added lottery sampling flow wiring from waitlist requests into confirmation and sampled-entrant screens, including sample size handling and navigation setup (US 02.05.01).
* Implemented sampled entrant list behavior in SampledEntrantsActivity and SamplingConfirmationActivity, including removal/update flow for sampled entrants (US 02.05.01).
* Implemented calendar view for entrants showing all public events marked on dates, with event list filtered by selected date
* Implemented GUI for entrant viewing event details to include event date and time, and how many days remain until registration deadline
* Worked on event status pill display showing "closed," "open," "completed" depending on registration deadline and event date passing 

Grace: 
* Was not able to work on it until the next week

Sarang: 
* Implemented the new issues into backlog

Nathaniel: 
* Was not able to work on it until the next week

Rehaan: 
* Worked on Organizer issues for waitlist map - US 02.02.02
* Implemented WaitlistMapActivity showing entrant join locations on a Google Map with auto-fitting camera
* Modified EventDetailActivity to capture and save device location when geolocation is required for an event
* Added location read/write methods to FirebaseHelper
* Added map button to ViewRequestsActivity to open the waitlist map
<br>
<br>

> **March 22 - March 28th**

Viktoria: 
* Completed: 
* US 01.06.02 - Entrant: Sign Up via QR Details;
* US 01.06.01 - Entrant: Scan QR for Event Details
* Implemented QR code scanning end-to-end and verified it on a physical device (emulators don't have a usable camera for ZXing). 
* Removed the logout logic and adjusted some color values.  
* Fixed the hamburger menu and navigation glitches for both Entrant and Organiser screens.  
* Icon design changes

Karina: 
* Implemented invited/selected/cancelled entrant management in InvitedEntrantsActivity and InvitedEntrantAdapter, including status filters, selected entrant targeting, bulk notifications, and remove-applicant updates (US 02.05.01, US 02.07.02).
* Implemented cancelled entrant list and organizer bulk notify flow in CancelledEntrantsActivity (US 02.07.03).
* Implemented enrolled/final entrant list flows in EnrolledEntrantsActivity, FinalEntrantsActivity, and FinalEntrantAdapter, including loading confirmed entrants and organizer-facing list/search behavior (US 02.06.03).
* Added CSV export pipeline with CsvExportHelper and Final Entrants export/share integration using FileProvider and share intent flow (US 02.06.05).
* Fixed all back buttons and home buttons across organiser and entrant screens, making sure none are fake or unwired
* Fixed bottom navigation bar for entrant so notifications, waitlist, and home buttons work correctly from every screen
* Added filtering of entrants by status pill (cancelled, pending, confirmed) in organiser entrant list views 
* Added ability for organiser to share QR codes from the manage event screen after clicking "share" 
* Being able to delete an event upon confirmation message with cascading cleanup 
* Being able to invite entrants to a private event by phone number and email address via search bar 

Grace: 
* Worked on issues for Admin notifications viewing US 03.08.01
* Added and optimized keyword and filter searching for Admin profile pages, allows filtering by pill as “entrant” “organizer” “admin”, as well as device ID, name, and email
* Added search filtering for event pages, allowing filtering by name or organizer
* Worked on US 03.07.01 in order to allow filtering of organizers/entrants/admin on users page so that deletion of organizers is easier to manage
* Added confirmation to delete button for all deletion mechanisms

Sarang: 
* Worked on issues for comment related issues across Entrant, Organizer, Admin and rewrote Entrant History Registration configuration: US 01.08.01, US 02.08.02, US 03.10.01, US. 02.08.01, US 01.02.02
* Reupdated UI storyboard and UI descriptions

Nathaniel: 
* Worked on issues regarding keyword search for entrant interests /  content in descriptions and titles,  US 01.01.06, US 01.01.05
* Implemented event filtering for entrants , US 1.01.04

Rehaan: 
* Worked on Organizer co-organizer issues - US 02.09.01, US 01.09.01
* Implemented AssignCoOrganizerActivity: organizer can search entrants by name, phone, or email and assign them as co-organizer
* Sends a notification to the invited entrant when they are assigned
* Updated FirebaseHelper lottery method to send not-chosen notifications to all unsampled waiting entrants after a full draw
<br>
<br>

> **March 29 - April 6th**

Viktoria: 
* Connected Free Trial in Google Storage and fixed all the event cards frames to support image uploads.
* Fixed the “create event” activity for Organiser to support the new image upload functionality.
* Most Viewed / Latest tabs on MainActivity, each capped at 5 events. View counts are tracked by calling FieldValue.increment on the event doc whenever an event is  opened.
* Profile deletion changes; deleteUser() now queries by the deviceId field rather than by document path, so it works for both legacy and new account formats. Deletion atomically removes the user from every event's waitlist.
* Consistent account storage: RegisterActivity now writes entrant documents at users/{deviceId} instead of using a random .add()-generated ID, and SplashActivity queries by the deviceId field so it recognises old and new account documents alike.    
* Bottom nav active-tab highlighting on MainActivity, WaitListActivity, and EntrantNotificationScreen. 
* Registration History entry point: the chip on MainActivity now navigates correctly, and RegistrationHistoryActivity rows are clickable and open EventDetailActivity.           
* Responded notifications stay visible and turn grey: earlier behavior hid responded notifications entirely; changed the query/filter so they remain in the feed but are visually de-emphasised (grey instead of the active green). 
* Removed bookmark from event details - had no backing functionality, so removed to avoid misleading users.                          
* Restored the back button: the back button on event detail had regressed during a refactor.
* Font changes for all the organiser event detail screen buttons.
* Updated the Intent Tests.
* Event card sorting on entrant MainActivity; sorting logic for the featured/popular event rows.

Karina: 
* Completed entrant notification receive/display flow across EntrantNotificationScreen, NotificationAdapter, and Notification, including Firestore fetch, category mapping, expired/resolved handling, and notification action routing (US 01.05.06, US 01.05.07).
* Implemented entrant notification options behavior in EntrantNotificationOptions and integrated preference-based notification loading behavior (US 01.05.06, US 01.05.07).
* Implemented entrant not-chosen detail flow in EntrantNotChosenScreen and waitlist redraw checks/updates tied to event capacity and status paths (US 01.05.06).
* Updated supporting utility behavior used by Part IV flows, including event lifecycle/date status helpers and organizer Firebase helper handling used by list/notification paths (EventStatusUtils, EventDeletionHelper, OrganizerFirebaseUtils).
* Completed Part IV documentation/testing pass for these modules, including class/method Javadocs and associated unit test files for adapters, helpers, notification models/screens, entrant/organizer activity constants, and CSV/status logic.
* Fixed notification expiry bug where entrants could still accept or decline invitations past the event registration deadline 
* Fixed view sampled entrants glitch where more entrants than expected were showing, and sampled entrants were incorrectly disappearing after confirming invitation 
* Worked on notifications page improvements so notifications look different depending on type: confirmed, cancelled, reminder, etc 
* Javadocs and inline comments for all organiser and entrant files worked on in Part IV
* Unit tests for all new files implemented in part IV
* Main activity unit tests and Javadocs
* Created OrganiserIntentTesting, with javadocs and tests for all organiser views on UI intent.

Grace: 
* Worked on issues with allowing Admin to have multiple profiles (entrant, organizer, admin) US 03.09.01
* Worked on issues for Admin image browsing and deletion US 03.06.01 and US 03.03.01
* Made sure image consistency on profiles/events stayed in Admin side
* Created menu for Admin and implemented in all needed pages
* Debugged and fixed issues with database allowing only one account creation with a device ID/overwriting device ID
* Added function to switch from organizer/entrant in sign up screen once logged out, added function for Admin to also switch to organizer/entrant within the app for efficiency
* Added category filtering to events page for entrants as well as displaying of category on event detail page
* Added category addition feature when creating events for organizers
* Fixed logout button issues
* Added function for UI changes when date passes for the completion of an event - greying out as well as changes to the button when clicking on the event
* Admin demo plan created
* Worked on UI consistency for admin page, including formatting of user profile pictures on admin side
* Wrote unit tests for Admin java classes - AdminEventTest.java, AdminProfileTest.java, AdminImageTest.java, AdminNotificationTest.java. Also added EventUtils, ProfileUtils, ImageUtils, NotificationUtils for testing
* Wrote javadocs + inline comments for all Admin classes
* Updated sprint planning on repository wiki with markdown format

Sarang: 
* Worked on issues for comment related issues and rewrote Entrant History Registration configuration: US 01.08.01, US 02.08.02, US 03.10.01, US. 02.08.01, US 01.02.02 and bug fixes
* Reupdated UI storyboard and UI descriptions
* Worked on feedback for 1 entrant and 1 organizer login per deviceId functionality
* Changes Entrant History Registration display in terms of filtering for only completed events
* Combed through Entrant and Organizer to change UI font, button, functionality, etc for consistency and removed redundant functionalities
* Fixed Organizer home button crashes for every page
* Wrote unit tests for all related issues assigned

Nathaniel: 
* Updated CRC Cards
* Worked on issues for customizing entrant profiles, ie profile pictures and making them visible to organizers, based on TA feedback
* Went through all the UI elements to ensure color consistency
* Added a date and time display for events, and made them viewable by the entrant
* Updated organizer event status pill to display “Completed” status when the event date passes
* Added Javadocs and inline comments
* Added test cases for testing profile picture adding/removing flow, admin profile pic viewing 

Rehaan: 
* Implemented co-organizer invite accept/decline flow (US 02.09.01 Part 2)
* Added co-organizer events section to WaitList screen so accepted co-organizers can manage their events
* Updated notification routing so co-organizer invite notifications open the correct response screen
* Finalized and updated UML class diagram to reflect the complete codebase for the final submission.
* Closed issues: #108, #103, #23

