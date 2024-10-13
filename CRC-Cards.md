# Main Activity

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Manages the main user interface and navigation     | profile           |
| Handles authentication and user sessions           | entrant           |
| Displays appropriate pages based on user roles     | organizer         |
|                                                    | admin             |
|                                                    | login             |

# login

| Responsibilities                                   | Collaborators     |
|----------------------------------------------------|-------------------|
| Allows users to input their login credentials      | Main Activity     |
| Enforce valid data checks                          | entrant           |
| Display appropriate app view based on user roles   | organizer         |
|                                                    | admin             |

# entrant

| Responsibilities                                                             | Collaborators     |
|------------------------------------------------------------------------------|-------------------|
| Join and leave event waiting lists                                            | eventList        |
| Manage personal profile (name, contact info, profile picture)                | profile     |
| Receive notifications about lottery results and event updates                 | notificationManager   |
| Accept or decline invitations to events                                       | event           |
| Scan QR codes to view and register for events                                 | QRcode               |

# profile

| Responsibilities                                                                 | Collaborators     |
|----------------------------------------------------------------------------------|-------------------|
| Store and manage user profile information                                        | entrant           |
| upload/update profile picture                                                    | organizer         |
| Generate a default profile picture if none uploaded                              | images            |
|                                                                                  | admin             |

# organizer

| Responsibilities                                                  | Collaborators             |
|-------------------------------------------------------------------|---------------------------|
| Create, update, and manage event description/settings             | event                  |
| Create and store a unique promotional QR code.                    | QRcode               |
| View and manage the waiting list, select/reply participants.      | WaitingList        |
| Notify entrants about invitations and updates.                    | notificationManager              |
| Cancel ineligible entrants                                        | entrantList          |
|                                                                   |firebaseDB          |

# event

| Responsibilities                                                                                             | Collaborators             |
|-------------------------------------------------------------------------------------------------------------|---------------------------|
| Contains information on an event (name, dates, location, description, QR code, organizer)                             | Organizer                 |
| Display event poster                                                                                        | QRCode                  |
| Contain images for the event profile                                                                       | Images                    |
| Generate a unqiue QR code for an event                                                 | entrantList           |

# admin

| Responsibilities                                                                                            | Collaborators             |
|-------------------------------------------------------------------------------------------------------------|---------------------------|
| Manage and remove events                                                                                    | Event                     |
| Remove user profiles (entrants and organizers)                                                              | Entrant                   |
| Remove images and QR code data                                                                              | Organizer                 |
| Monitor app policy violations and remove violating facilities                                               | facilityList              |
| Browse events, profiles, and images in the system                                                           | QRcode                    |
|                                                                                                             | profile                   |

# waitingList

| Responsibilities                                                                                             | Collaborators             |
|-------------------------------------------------------------------------------------------------------------|---------------------------|
| Manage the list of entrants for each event                                                                  | Event                     |
| Handle entry/exit of entrants to/from the waiting list                                                      | Entrant                   |
| Support querying for entrant details                                                                        |                           |
| Interact with the lottery system to select participants                                                     |                           |

# firebaseDB
| Responsibilities                                                                                             | Collaborators             |
|-------------------------------------------------------------------------------------------------------------|---------------------------|
| Handle interactions with Firebase for storing event, entrant, organizer, and profile data.                  | Event                     |
| Manage real-time updates for event and waiting list changes                                                  | Entrant                   |
| Support notifications through Firebase                                                                      | Organizer                 |
| Manage authentication and security for all users                                                            | notificationManager       |

# AcceptedEntrantsList

| Responsibilities                                               | Collaborators     |
|----------------------------------------------------------------|-------------------|
| Shows list of accepted entrants from the waiting list          | WaitingList       |
| Handle entry/exit of entrants to/from the AcceptedEntrantsList | Entrant           |
| Receive Notifications                                          | Notifications     |
| Updates to Firebase database                                   | FirebaseDB        |


# CancelledEntrantsList

| Responsibilities                                                | Collaborators            |
|-----------------------------------------------------------------|--------------------------|
| Show list of cancelled entrants from AcceptedEntrantsList       | AcceptedEntrantsList     |
| Handle entry/exit of entrants to/from the CancelledEntrantsList | Entrant                  |
| Receive Notifications                                           | Notifications            |
| Updates to Firebase database                                    | FirebaseDB               |

# Notifications

| Responsibilities                                            | Collaborators                  |
|-------------------------------------------------------------|--------------------------------|
| Send notifications to all entrants on waiting list          | WaitingList                    |
| Send notifications to all accepted entrants                 | AcceptedEntrantsList           |
| Send notifications to all cancelled entrants                | CancelledEntrantsList          |
| Manages organizer interaction to edit/delete notification   | Organizer                      |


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
| Allows entrant to be event details                 | Entrant           |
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
| Enforce valid data checks                          | entrant           |
| Display appropriate app view based on user roles   | organizer         |
|                                                    | admin             |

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
| Handle re-selection when an invitation is declined        | AcceptedEntrantsList     |
| Send notifications to entrants of their lottery outcome   | RejectedEntrantsList     |
|                                                           | Notifications            |
