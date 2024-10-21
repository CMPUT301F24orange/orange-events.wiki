# Users
## Entrant
| Responsibilities | Collaborations |
|------------------|----------------|
|Joins and unjoins waiting list | Event |
|Manage personal profile and information | ProfileManager |
|Register for events | NotificationService |
|Accepts or delines invitation | QRCodeManager |
|Receives Notifications|WaitingList|
|QR Code Interaction||
|Device-Based Identification||

## Organizer
| Responsibilities | Collaborations |
|------------------|----------------|
|Creates and manages events|Event|
|Generates QR code and stores hash data|Lottery System|
|Sends Notification to entrants|NotificationService|
|Lottery Management to select entrants|QRCodeManager|
|Manages and replaces entrants|WaitingList|
|Manages WaitList|ImageManager|
|Creates and manages facilities||

## Administrator
| Responsibilities | Collaborations |
|------------------|----------------|
|Removes Events|Event|
|Removes Profiles|ProfileManager|
|Removes Images|ImageManager|
|Removes QR code data|QRCodeManager|
|Browses (Events/Profiles/Images)|FacilityManager|
|Removes Facilities that violate policy||

# Event Management
## Event
| Responsibilities | Collaborations |
|------------------|----------------|
|Generates QR code for each event|Organizer|
|WaitList of Entrants who joined the event|WaitingList|
|Updates and stores event posters|QRCodeManager|
|Maintians event details (Description, Location, Registration Period, and Capacity)|ImageManager|
|Handles capacity limits for events|NotificationService|
|Maintains a waitlist||

## WaitingList
| Responsibilities | Collaborations |
|------------------|----------------|
|Adds/Removes Entransts|Event|
|Manages Events Capacity Limit| Entrant|
|Maintians list of entrants for each event|LotterySystem|
|Provides list for lottery||

## LotterySystem
| Responsibilities | Collaborations |
|------------------|----------------|
|Randomly chooses the number of entrants| Event|
|Redraws entries for entrant| Notification Service|
||WaitingList|
||Organizer|

## QRCodeManager
| Responsibilities | Collaborations |
|------------------|----------------|
|Generates Promotional QR-code|Entrant|
|Stores Hash-Data|Organzier|
|Allows the user to scan code to view or register|Administrator|
|Provides administrator hash removal capability|Event|


## NotificationService
| Responsibilities | Collaborations |
|------------------|----------------|
|Sends Notification to entrants|Entrant|
|Lottery result notification|Organizer|
|Event-Update Notification|Administrator|
|Cancellation Notification|Event|

## ImageManager
| Responsibilities | Collaborations |
|------------------|----------------|
|Uploads and stores event posters and profile pictures|Organizer|
|Updates event posters and profile pictures|Entrant|
|Allows administrators to remove images|Event|
||Administrator|

## ProfileManager
| Responsibilities | Collaborations |
|------------------|----------------|
|Stores and manages entrants/organizers profiles|Entrant|
|Allows profile updates|Administrator|
|Allows profile picture uploads and removals|ImageManager|


## FacilityManager
| Responsibilities | Collaborations |
|------------------|----------------|
|Maintains facility data for events|Administrator|
|Allows administrators to remove facilities that violate policies|Event|
||Organizer|

## Location
|Responsibilities | Collaborations |
|-----------------|----------------|
|Store user's geolocation data | Event|
|Verify geolocation for event sign-up | Entrant |
| Location-based notification | Organizer |
|Allow organizers to view the location of entrants| Notification System |
