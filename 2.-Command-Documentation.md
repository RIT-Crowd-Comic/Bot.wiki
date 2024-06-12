All subcommands append to its parent command with a space afterwards.
Example: `/help general`
### /help

#### general

Show all of the commands along with a brief description


#### remember

Shows a brief description of all of the remember subcommands


#### availability

Shows a brief description of all of the availability subcommands

#### check-in

Shows a brief description of all of the check-in subcommands
  
### /check-in-interface

Check in with how your are feeling for the day

### /check-in

#### schedule
Create a schedule for receiving check in notifications

| Parameters | Description |
| --- | --- |
| days | List days to notify. This can be comma or space separated. Not case sensitive |
| time | Time of day to be notified. When sending verbose to the user, this time is converted to 24 hour time. Ex: "1:00" (infers am), "15:00", "3:00pm" |

| Days | Valid Inputs |
| ----------- | ----------- |
| Monday | monday, m |
| Tuesday | tuesday, t |
| Wednesday | wednesday, w |
| Thursday | thursday, th, h |
| Friday | friday, f |
| Saturday | saturday, sa |
| Sunday | sunday, su |

#### view
View your check-in schedules

#### remove
See a list of schedules to remove

### /remember

#### message

Remember and save a specific message

| Parameters | Description |
| --- | --- |
| message-id | The id of the message that will be saved |

#### clear-messages

Clear all messages currently saved in remembrance

#### past

Saves messages from past set amount of "hours" and "minutes" in a specific channel

| Parameters | Description |
| --- | --- |
| hours | The number of hours to save. Max 5. |
| minutes | The number of minutes to save to save. Max 59. |
| channel (optional) | The channel that messages will be saved from. If not provided, the text channel that the command was sent from will be chosen. |
| speed | Speed of the Search. Lower value is more accurate but slower. Range 25-100 inclusive |
| exclude-bot-messages (optional) | If bot messages should be excluded in the message collection. Default is `true` |

#### recall

Creates and sends a JSON of all the saved message

#### number

Saves a number of the most recent messages from a specific channel.

| Parameters | Description |
| --- | --- |
| number-of-messages | The number of messages to save. 1 - 1000 inclusively. |
| channel (optional) | The channel that messages will be saved from. If not provided, the text channel that the command was sent from will be chosen. |
| exclude-bot-messages (optional) | If bot messages should be excluded in the message collection. Default is `true` |

#### range

Remember all messages between two specific messages inclusively

| Parameters | Description |
| --- | --- |
| start-message-id | The first message's id |
| end-message-id | The second message's id |
| channel (optional) | The channel that messages will be saved from. If not provided, the text channel that the command was sent from will be chosen. |
| exclude-bot-messages (optional) | If bot messages should be excluded in the message collection. Default is `true` |

#### start-remembering

Start remembering messages in a specific channel

| Parameters | Description |
| --- | --- |
| channel (optional) | The channel that messages will be saved from. If not provided, the text channel that the command was sent from will be chosen.|
| exclude-bot-messages (optional) | If bot messages should be excluded in the message collection. Default is true |

#### stop-remembering

Stop remembering messages in a specific channel
### /role

#### add
Adds the unavailable role to a specific user
| Parameters | Description |
| --- | --- |
| user (optional) | The user who will receive the unavailable role. If not provided, the user who sent the command will get the role |

#### remove
Removes the unavailable role to a specific user
| Parameters | Description |
| --- | --- |
| user (optional) | The user who will be removed of the unavailable role. If not provided, the user who sent the command will be revoked of the role |

### /availability

#### set-availability

Saves the times and days provided by the user to record when they are (typically) available during the week.

| Parameters | Description |
| --- | --- |
| time-from | Time that the user begins work for the day |
| time-to| Time the user stops work for the day|
| days (optional) | Days of the week that the user is active. If not provided, active days will be set as "daily" |

#### set-unavailability

Saves individual instances where the user will be unavailable.

| Parameters | Description |
| --- | --- |
| date-from | First day of unavailability |
| date-to| Final day of unavailability|
| time-from (optional) | Time on the first day that the user will be unavailable. Set to 12:00 am of that day if not entered. |
| time-to (optional) | Time on the final day that the user will no longer be unavailable. Set to 11:59 pm of that day if not entered. |
| reason (optional) | Reason for being unavailable |

#### view-availability

Sends the user a message with the requested availability.

| Parameters | Description |
| --- | --- |
| member (optional) | The server member to request the availability of. Requests for the sender if left empty |

#### view-unavailability

Sends the user a message that lists all of the days the requested server member is unavailable.

| Parameters | Description |
| --- | --- |
| member (optional) | The server member to request the availability of. Requests for the sender if left empty |
