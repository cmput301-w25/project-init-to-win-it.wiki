# Participant 

## Participant

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Store participant profile information (name, email, profile picture, etc.) | ParticipantDb |
| Manage and retrieve the participant's mood history | MoodHistory |
| Handle following and unfollowing other participants | ParticipantFollowManager |
| Retrieve participant activity logs | ParticipantActivity |
| Update profile information (e.g., name, password, email) | ParticipantEditActivity |
| Provide access to participant’s followers and following list | ParticipantDb |
| Delegate participant-related actions to ParticipantController | ParticipantController |

## ParticipantController

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Manage all participant-related actions in the system | Participant |
| Control creation, updating, and retrieval of participants | ParticipantDb |
| Handle follow/unfollow logic | ParticipantFollowManager |
| Retrieve followed participants' mood events | ParticipantFollowManager |
| Retrieve and log participant activity | ParticipantActivity |
| Interface between the UI and data layer | ParticipantDbConnector |

## ParticipantDb

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Store and retrieve participant profile data from a database | Participant |
| Save, update, and delete participant records | ParticipantDbConnector |
| Retrieve participant’s follower and following lists | ParticipantFollowManager |

## ParticipantDbConnector

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Connect Participant to ParticipantDb | Participant |
| Handle database queries efficiently | ParticipantDb |
| Ensure data consistency between app and database | |

## ParticipantFollowManager

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Manage follow and unfollow operations for participants | Participant |
| Retrieve followed participants' lists | ParticipantDb |
| Fetch and display followed participants' mood events | ParticipantActivity |

## ParticipantActivity

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Log participant interactions (e.g., edited profile, changed password, updated mood) | ParticipantDb |
| Store timestamps for each action | Participant |
| Provide a history of participant interactions | |

## ParticipantEditActivity

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Allow participants to update profile information (name, email, password, etc.) | Participant |
| Validate and store profile changes | ParticipantDb |
| Provide UI for editing profile details | |

## ParticipantFollowerActivity

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Display a list of followers, following, and pending requests | ParticipantDb |
| Provide a UI to follow/unfollow participants | ParticipantFollowManager |
| Fetch participant lists from the database | ParticipantDb |





