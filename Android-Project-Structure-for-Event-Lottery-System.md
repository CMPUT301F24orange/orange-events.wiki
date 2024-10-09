
## Activities
1. MainActivity
   - Hosts the Navigation Drawer
   - Manages fragment transactions
   - Handles user authentication state

## Fragments
1. HomeFragment
   - Dashboard view for all users
   - Shows upcoming events, notifications, etc.

2. EventListFragment
   - Displays a list of available events
   - Allows filtering and searching

3. EventDetailFragment
   - Shows detailed information about a specific event
   - Allows users to join the waiting list

4. ProfileFragment
   - Displays user information
   - Allows users to edit their profile

5. MyEventsFragment
   - Shows events the user has joined or is waiting for

6. CreateEventFragment (Organizer only)
   - Form for creating new events

7. ManageEventFragment (Organizer only)
   - Interface for managing event details, waiting list, and selections

8. AdminDashboardFragment (Admin only)
   - Overview of system statistics
   - Access to admin-specific actions

9. QRScannerFragment
   - Camera interface for scanning QR codes

10. NotificationsFragment
    - Displays user notifications

## ViewModels
1. UserViewModel
   - Manages user data and authentication state

2. EventViewModel
   - Handles event-related data and operations

3. WaitingListViewModel
   - Manages waiting list data and operations

4. NotificationViewModel
   - Handles notification data and operations

## [Repositories](https://medium.com/draftkings-engineering/android-mvvm-and-repositories-in-the-real-world-e54c3582f832)
1. UserRepository
   - Interfaces with Firestore for user-related operations

2. EventRepository
   - Interfaces with Firestore for event-related operations

3. WaitingListRepository
   - Interfaces with Firestore for waiting list operations

4. NotificationRepository
   - Interfaces with Firestore for notification operations

## Services
1. QRCodeService
   - Generates and validates QR codes

2. NotificationService
   - Manages push notifications

## Utilities
1. DateTimeUtils
   - Helper functions for date and time operations

2. ValidationUtils
   - Input validation helper functions

3. ImageUtils
   - Image processing and upload helpers

## Custom Views
1. EventCardView
   - Custom view for displaying event information in lists

2. UserAvatarView
   - Custom view for user profile pictures

## Adapters
1. EventListAdapter
   - RecyclerView adapter for event lists

2. WaitingListAdapter
   - RecyclerView adapter for waiting list entries

3. NotificationAdapter
   - RecyclerView adapter for notifications