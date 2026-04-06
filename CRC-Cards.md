  
**Entrants**

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Registers for an event | Event |
Participates in the lottery | Lottery |
Sign up as entrant Sign in using device ID View settings Delete profile Edit profile View notification settings Manage payments View selection criteria View all events View single event description Join waitlist for an event View waitlist  Accept invite Decline invite View waitlist history | Register Page, Waiting List  |
Receive notifications for waitlist Receive a notification if chosen to be a co-organizer  | Notification |
Receive notification if invited to join private event | Notification, Private Event |
Administrators are able to act as entrants | Admin |
Can be a co-organizer with an organizer | Organizer |
Accept or decline invitation to a private event | Organizer, Private event |
View comments on an event Post comments on an event | Comments |
Search for events with keyword, with filtering | Events | 
View registration/selection history | Waiting list |
View events on a calendar | Event | 
Upload and delete profile picture | Profile

**Organizer**

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Sign up as organizer Sign in using device ID Create new event | Register Page Entrants Event| 
Create and update event poster Optionally set capacity of entrants Optionally turn on or off geolocation restrictions | Map | 
Create date and deadline of registration View an event View final entrants View waiting list View canceled entrants View invited entrants | Organizer |
Remove entrants Replace entrants Replace canceled entrants View applicant profile Send notifications to entrants Notify all entrants Notify all canceled entrants Notify all enrolled entrants Notify all invited entrants Remove all canceled entrants | Organizer, Admin, Entrants | 
Export list of final entrants as CSV Edit event Sample attendees View sampled entrants View entrants location | Organizer |
Administrators are able to act as organizers View and delete entrant comments | Admin |
Make, view and delete comments | Comments |
Choose an entrant to be a co-organizer  | Entrants |
Create a private event  | Private Event |
Invite specific entrants to a private event | Entrants, Private event |
Search for entrants to be invited to a private event | Entrants, Profile |
Edit an event | Event |
Can view entrant profile | Entrant, Profile |

**Administrator**

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Sign up as administrator Sign in using device ID | Register Page | View notification logs | Notifications | 
View organizers Remove organizers | Organizers | 
View users Manage users Remove users | Entrants |
Manage events Remove events View uploaded images Remove uploaded images | Event |
Remove event comments that violate app policy | Comments |

**Event** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Store the name, description, time, place, price, capacity/waitlist limit| Organizer |
Can have entrants, be added to and removed from wait lists and enrolled lists | Entrants, Waiting List, Lottery | 
Be accessible with a QR code | QR code |
Has an event poster | Event Poster | 
Has a register close and open date | Event |
Created and deleted  | Admin |
Store registration open and close dates | Waiting list |
Track event status Store geolocation requirement | Organizer, lottery map |
Comments can be added | Entrant |
Comments can be added or deleted | Organizer|
Comments can be deleted | Admin |
Keyword searchable and filterable in a search | Entrant | 
Store the number of registered entrants | Waiting list |

**Waiting List** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Entrants can join and leave | Entrants |
Can be sampled by  | Organizer, lottery |
Can be viewed, including entrant data | Organizer |
Enforce max entrant number | Event |
Sampled by the lottery  | Lottery |
Return total number of entrants | Organizer |
Cannot be joined by co-organizers |Entrants|

**Notification** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Notifies the entrant of their event registration status | Entrants | 
Appears in notification logs | Admin | 
Created when the lottery is done | Lottery | 
Allow entrant to opt out of notifications  | Entrants |
Notifies the entrant if they have been selected to be a co-organizer for an event | Entrants | 
Notifies the entrant if they have been invited to join the waiting list for a private event | Private Event | 

**QR code** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Can be used to register for an event  | Entrants |
Corresponds to an event  | Event |
Displayed for entrants to register | Organizer |
Generate a unique qr code for an event  | Event, organizer  | 

**Profile** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Can be created and deleted by the entrant | Entrant |
Viewed in a list by admin  | Admin |
Removed from the event list  | Admin |
Can be viewed by an organizer | Organizer |
Stores personal info  | Admin, organizer, entrant |
Users with an admin profile can act as an organizer and/or entrant | Admin |
Upload, update, and remove profile image | Entrant |

**Event poster**

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Put in the event description page | Event |
Can be added and removed  | Admin |
Organizer can upload, update, and remove the poster | Organizer |
Accessible via QR code | QR code |


**Lottery**

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Chooses entrants for an event randomly from the waiting list | Waiting List |
Choose replacements when someone declines | Waiting list, notification |
Track the accepted, selected, declined, cancelled status of users to events  Cannot be joined by an entrant who is a co-organizer | Entrant |
Creates notifications when done | Notification |

**Register Page** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Accounts can be created and signed into   | Admins, Organizers, Entrants   |

**Map** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Shows entrant’s location  | Organizers |

**Comments** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
|  Viewable Comments that violate app policy can be deleted Can be viewed and deleted | Admin |
Comments can be made | Organizer |
Viewable Can be added | Entrants |

**Private Event** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Store the name, description, time, place, price, capacity | Organizer |
Can have entrants, be added to and removed from wait lists and enrolled lists by invitation | Entrants, Private Event Waiting List, Lottery | 
Has an event poster | Event Poster | 
Has a register close and open date | Event |
Created and deleted  | Admin |
Store registration open and close dates | Private Event Waiting list |
Track event status Store geolocation requirement | Organizer, lottery map |
Invite created | Organizers |


**Private Event Waiting List** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Entrants can join and leave | Entrants |
Can be sampled by  | Organizer, lottery |
Can be viewed, including entrant data | Organizer |
Enforce max entrant number | Event |
Sampled by the lottery  | Lottery |
Return total number of entrants | Organizer |

**Waitlist Entry** 

| Responsibilities  | Collaborators  |
| :---- | :---- |
| Store entrant's waitlist status | Entrant, Event |
Store geolocation data when joined | Map |
Store the join timestamp | Waiting List |
Attach an entrant to an event | Entrant, Event |
