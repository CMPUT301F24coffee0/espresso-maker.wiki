# Main Activity

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Manages the main user interface and navigation     | Profile           |
| Handles authentication and user sessions           | Entrant           |
| Displays appropriate pages based on user roles     | Organizer         |
|                                                    | Admin             |
|                                                    | Login             |

# Login

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Allows users to input their login credentials      | Main Activity     |
| Enforce valid data checks                          | Entrant           |
| Display appropriate app view based on user roles   | Organizer         |
|                                                    | Admin             |

# Entrant

| Responsibilities                                                             | Collaborators     |
|------------------------------------------------------------------------------|-------------------|
| Join and leave event waiting lists                                            | EventList        |
| Manage personal profile (name, contact info, profile picture)                | Profile     |
| Receive notifications about lottery results and event updates                 | Notifications   |
| Accept or decline invitations to events                                       | Event           |
| Scan QR codes to view and register for events                                 | QRcode               |

# Profile

| Responsibilities                                                                 | Collaborators     |
|----------------------------------------------------------------------------------|-------------------|
| Store and manage user profile information                                        | Entrant           |
| upload/update profile picture                                                    | Organizer         |
| Generate a default profile picture if none uploaded                              | Images            |
|                                                                                  | Admin             |

# Organizer

| Responsibilities                                                  | Collaborators             |
|-------------------------------------------------------------------|---------------------------|
| Create, update, and manage event description/settings             | Event                  |
| Create and store a unique promotional QR code.                    | QRcode               |
| View and manage the waiting list, select/reply participants.      | WaitingList        |
| Notify entrants about invitations and updates.                    | Notifications              |
| Cancel ineligible entrants                                        | EntrantList          |
| Create and update facility profiles                               |FirebaseDB          |
|                                                                   | Facility            |


# Event

| Responsibilities                                                                                             | Collaborators             |
|-------------------------------------------------------------------------------------------------------------|---------------------------|
| Contains information on an event (name, dates, location, description, QR code, organizer)                             | Organizer                 |
| Display event poster                                                                                        | QRCode                  |
| Contain images for the event profile                                                                       | Images                    |
| Generate a unqiue QR code for an event                                                 | EntrantList           |

# Admin

| Responsibilities                                                                                            | Collaborators             |
|-------------------------------------------------------------------------------------------------------------|---------------------------|
| Manage and remove events                                                                                    | Event                     |
| Remove user profiles (entrants and organizers)                                                              | Entrant                   |
| Remove images and QR code data                                                                              | Organizer                 |
| Monitor app policy violations and remove violating facilities                                               | FacilityList              |
| Browse events, profiles, and images in the system                                                           | QRcode                    |
|                                                                                                             | Profile                   |

# WaitingList

| Responsibilities                                                                                             | Collaborators             |
|-------------------------------------------------------------------------------------------------------------|---------------------------|
| Manage the list of entrants for each event                                                                  | Event                     |
| Handle entry/exit of entrants to/from the waiting list                                                      | Entrant                   |
| Support querying for entrant details                                                                        | Lottery                          |
| Interact with the lottery system to select participants                                                     |                           |

# FirebaseDB
| Responsibilities                                                                                             | Collaborators             |
|-------------------------------------------------------------------------------------------------------------|---------------------------|
| Handle interactions with Firebase for storing event, entrant, organizer, and profile data.                  | Event                     |
| Manage real-time updates for event and waiting list changes                                                  | Entrant                   |
| Support notifications through Firebase                                                                      | Organizer                 |
| Manage authentication and security for all users                                                            | Notification       |

# EntrantList

| Responsibilities                                                                               | Collaborators     |
|------------------------------------------------------------------------------------------------|-------------------|
| Shows list of all entrants out of waiting list categorized as accepted, rejected or cancelled  | WaitingList       |
| Handle entry/exit of entrants to/from the list                                                 | Entrant           |
| Receive Notifications                                                                          | Notifications     |
| Updates to Firebase database                                                                   | FirebaseDB        |

# Facility

| Responsibilities                                                                               | Collaborators     |
|------------------------------------------------------------------------------------------------|-------------------|
| Stores profile for facility                                                                    | Profile           |

# FacilityList

| Responsibilities                                                                               | Collaborators     |
|------------------------------------------------------------------------------------------------|-------------------|
| Shows list of all facilities                                                                   | Facility          |
| Handle entry/exit of facilities to/from the list                                               | Entrant           |
| Updates to Firebase database                                                                   | FirebaseDB        |

# Notifications

| Responsibilities                                            | Collaborators                  |
|-------------------------------------------------------------|--------------------------------|
| Send notifications to all entrants on waiting list          | WaitingList                    |
| Send notifications to all accepted entrants                 | EntrantList                    |
| Send notifications to all rejected entrants                 | Organizer                      |
| Send notifications to all cancelled entrants                |                                |
| Manages organizer interaction to edit/delete notification   |                                |


# QRCode

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Store unique QR code                               | Organizer         |


# QRCodeGenerator

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Generate unique QR code                            | QRCode            |


# QRCodeScanner

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Allows entrant to see event details                | Entrant           |
| Allows entrant to sign up for event                | QRCode            |


# QRCodeList

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Store all QR codes in a list                       | QRCode            |
| Save QR codes to firebase database                 | FirebaseDB        |
| Edit/delete QR codes from firebase                 |                   |

# Images

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Stores image data                                  | ManageImages      |
|                                                    | Entrant           |
|                                                    | Organizer         |
|                                                    | Admin             |



# ManageImages

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Upload images                                      | Images            |
| Display images                                     | Events            |
| Edit/delete images                                 | Profile           |

# Maps

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Display map of where entrants joined event from    | Entrant           |
| Enable/disable geolocation requirement             | Organizer         |

# Lottery

| Responsibilities                                          | Collaborators            |
|-----------------------------------------------------------|--------------------------|
| Randomly select entrants from the waiting list            | WaitingList              |
| Handle re-selection when an invitation is declined        | EntrantsList             |
| Send notifications to entrants of their lottery outcome   | Notifications            |
