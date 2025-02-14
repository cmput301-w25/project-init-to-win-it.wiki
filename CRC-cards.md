# Participant 

## Participant

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Delegate participant-related actions to ParticipantController | ParticipantController |
| Retrieve the participant's mood history | MoodHistory |
| Retrieve participant activity logs | ParticipantActivity |
| Provide access to participant’s followers and following list | ParticipantDB |
| Store participant profile information (name, email, profile picture, etc.) |  |


## ParticipantController

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Manage all participant-related actions in the system | Participant |
| Control creation, updating, and retrieval of participants | ParticipantDB |
| Retrieve and log participant activity | ParticipantActivity |
| Interface between the UI and data layer | ParticipantDBConnector |
| Manage follow and unfollow operations for participants | ParticipantFollowManager |
| Retrieve followed participants' mood events |  |


## ParticipantDB

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Store and retrieve participant profile data from a database | Participant |
| Save, update, and delete participant records | ParticipantDBConnector |
| Retrieve participant’s follower and following lists | ParticipantFollowManager |

## ParticipantDBConnector

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Connect Participant to ParticipantDB | Participant |
| Handle database queries efficiently | ParticipantDB |
| Ensure data consistency between app and database | |

## ParticipantFollowManager

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Handle follow/unfollow logic | Participant |
| Retrieve followed participants' lists | ParticipantDB |
| Fetch and display followed participants' mood events | ParticipantActivity |

## ParticipantActivity

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Log participant interactions (e.g., edited profile, changed password, updated mood) | ParticipantDB |
| Store timestamps for each action | Participant |
| Provide a history of participant interactions | |

## ParticipantEditActivity

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Allow participants to update profile information (name, email, password, etc.) | Participant |
| Validate and store profile changes | ParticipantDB |
| Provide UI for editing profile details | |

## ParticipantFollowerActivity

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Display a list of followers, following, and pending requests | ParticipantDB |
| Provide a UI to follow/unfollow participants | ParticipantFollowManager |

# Mood

## Mood

| Responsibilities                         | Collaborators |
| ---------------------------------------- | ------------- |
| Maintains mood history with previous moods by participant | Participant   |
| Maintains date and time of mood          |               |
| Maintains emoticons and colors for emotional state |               |
| Maintains reason for mood event with photograph, if any |               |
| Maintains optional social situation as alone, with one other person, two to several people, or a crowd |               |
| Maintains optional emotional trigger     |               |
| Maintains optional location              |               |

## MoodHistory

| Responsibilities                         | Collaborators |
| ---------------------------------------- | ------------- |
| Allows addition of mood event for participant with relevant details | MoodDB        |
| Filters history to show moods in most recent week | Participant   |
| Displays participants' own moods in reverse chronological order | Mood          |
| Filters history to show moods with particular emotional state |               |
| Filters history to show moods using given word in reason why current mood |               |
| Displays map of mood events by participant from filtered list |               |

## MoodActivity

| Responsibilities                         | Collaborators    |
| ---------------------------------------- | ---------------- |
| Displays list of added moods by other participants | MoodHistory      |
| Maintains all details of given mood      | MoodController   |
| Filters current moods by other participants with particular emotional state | MoodEditActivity |
| Filters current moods by other participants in most recent week | Mood             |
| Filters current moods using given word in reason why current mood | Participant      |
| Displays map of mood events from filtered list by other participants |                  |

## MoodEditActivity

| Responsibilities                         | Collaborators  |
| ---------------------------------------- | -------------- |
| Allows editing or deletion of given mood owned by participant | MoodHistory    |
| Receives user input for edits for given mood | MoodDB         |
| Validates changes to mood event by participant | Participant    |
|                                          | MoodController |

## MoodDB

| Responsibilities                         | Collaborators   |
| ---------------------------------------- | --------------- |
| Fetches details of mood requested by participant | MoodDBConnector |
| Adds mood to Firebase database           | MoodController  |
| Edit or delete mood from the Firebase database | Mood            |
| Sorts moods requested by user based on date and time |                 |
| Allows filtering based on current week, given word or emotional state |                 |

## MoodDBConnector

| Responsibilities                    | Collaborators |
| ----------------------------------- | ------------- |
| Connects class to Firebase database | MoodDB        |

## MoodController

| Responsibilities                         | Collaborators      |
| ---------------------------------------- | ------------------ |
| Connects MoodDB and MoodActivity         | MoodEditActivity   |
| Adds mood to list of moods and updates MoodActivity and MoodDB accordingly | MoodDB             |
| Updates changes (edits/deletions) to reflect on MoodActivity and MoodDB as per user input in MoodEditActivity | MoodActivity       |
| Synchronizes offline changes in MoodOfflineManager to reflect on MoodActivity and MoodDB | MoodOfflineManager |

## MoodOfflineManager

| Responsibilities                         | Collaborators    |
| ---------------------------------------- | ---------------- |
| Maintains current moods created by participant temporarily | MoodDB           |
| Allows addition, edits or deletion of given mood event | MoodHistory      |
| Synchronizes changes once internet is accessible | MoodEditActivity |
|                                          | MoodController   |

# SysAdmin

## SysAdmin

| **Responsibilities** | **Collaborators** |
|----------------------|------------------|
| Access all participant information including mood history, follow activity, etc. | Participant |
| Enforce 65536 byte limit on Photographic images | Mood |
| Oversee System stability (off-on synchronization) |  |
