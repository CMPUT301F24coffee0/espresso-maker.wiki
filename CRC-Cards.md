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

