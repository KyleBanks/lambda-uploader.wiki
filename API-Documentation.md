API calls for classroom and lab displays have the same endpoint. Always include `uuid` & `room_id in` request body:

```json
{
    "uuid": "string",
    "room_id": "int"
}
```

I will be using a combination of the two to validate a request is legitimate. Both will need to be entered into the application manually.

## Endpoint

PRODUCTION: `https://[unknown]`

TEST: `https://[unknown]`





## API Call Template

**Path:** `/path/to/resource`

**Function:** `[still working on what this should be]`

**Frequency:** iPad should call this every ### ####

**Request:**

Key Name | Type | Example | Notes
--- | --- | --- | ---
name | type | ?

**Response:**

Key Name | Type | Example | Notes
--- | --- | --- | ---
name | type | ?

**Other Details:**

In this api, include:
  * how data is fetched
  * Data source?





## Ping

**Path:** `/ping`

**Function:** `[still working on what this should be]`

**Frequency:** iPad should call this every 15 seconds

**Request:**

Review CollabPad iOS code for `ping_status` object, match how it formats the fields returned.

Key Name | Type | Example | Notes
--- | --- | --- | ---
ping_status | json | See sample data below | Data comes from iPad

Sample `ping_status`

```json
{
  "locuspad_version": "string",
  "system_version": "float as string",
  "battery_state": "string",
  "system_name": "iOS",
  "battery_level": "float as string",
  "model": "string",
  "collabpad_bundle": "int as string",
  "IP": "string"
}
```


**Response:**

Key Name | Type | Example | Notes
--- | --- | --- | ---
emergency_status | int | 1 | status from the DPS emergency feed




## Report a problem

**Path:** `/room/report_problem/room_id`

**Function:** `[still working on what this should be]`

**Frequency:** iPad should call this once after a problem report submission

**Request:**

Key Name | Type | Example | Notes
--- | --- | --- | ---
uniqname | string | jparisea |
description | string | The door to the room is broken |
priority_status | string | low/high/urgent |

**Response:**

Key Name | Type | Example | Notes
--- | --- | --- | ---
received | bool | true | will be true if it was successfully processed


**Other Details:**

On page for problem report button, include emergency phone number contacts






## Data for a specific lab

**Path:** `/room/details/room_id`

**Function:** `[still working on what this should be]`

**Frequency:** iPad should call this every ?????

**Request:**

Should include the two standard fields

**Response:**

Key Name | Type | Example | Notes
--- | --- | --- | ---
room_name | string| 1500 EECS | Source: Room ID → Room name map
room_type | string | classroom | Possible values: lab, classroom, conference room
room_status | bool or int | ? | Whether or not a room is available?
seats_in_use | int | 22 | Lab only
total_seats | int | 150 | Lab only
logo_url | string | http://google.com/image.jpg | URL to a logo that would be displayed somewhere on the screen
events | object | { "events_today": [], "events_tomorrow" : [] } | Contains two arrays, example below. For classrooms, source data will be from ITS, for labs Google Calendar

Events object example:

```json
{
  "events": {
    "events_today": [{
      "event_name": "string"
      "begin_time": "datetime"
      "end_time": "datetime"
    }],
    "events_tomorrow": [{
      "event_name": "string"
      "begin_time": "datetime"
      "end_time": "datetime"
    }]
  }
}
```

**Other Details:**

Possibly have a separate, frequently used call for just "seats_in_use"?

  * Open/closed
  * Today’s reservations (show as individual events)
  * Tomorrow’s reservations
  * # of seats available
  * ?


## List of all rooms with room stats - `/room/list_all`

**Function:** `[still working on what this should be]`

**Frequency:** iPad should call this every ### ####

**Request:**

Key Name | Type | Example | Notes
--- | --- | --- | ---
type | string | lab | Possible values: lab, classroom, conference room


**Response:**

Key Name | Type | Example | Notes
--- | --- | --- | ---
rooms_data | array | see example data below |


```
{
  "rooms_data": [
  {
    "room_name": "string",    // Source: Room ID → Room name map
    "seats_in_use": "int",    // Source: Labwatch data source
    "total_seats": "int",   // Source: " "
    "current_events": [   // Source: Google Cal (for next 4 hours)
      "begin_time": "datetime",
      "end_time": "datetime"
    ],
    "distance": "float"     //Source: Room-to-room distance lookup
  }]
}
```

**Other Details:**

  * Include proximity value relative to the requesting room
  * Calendar info for next ?4 hours? (based on refresh frequency)
  * App-based sorting mechanism
  * Indicate when a lab might be closed in the next # of hours (or the next closing) (perhaps a timeline bar)








# Other areas of the app

## Service status (twitter feed)

Should the app query Twitter directly? Or should the API make that call for it?

Request (10-15 minutes):

Response:
  {
    "message": string,    //Source: Twitter
    "time_posted": datetime //Source: " "
  }

## Why is weather listed?


## Notes and ideas:

If we make the calls for "seats_total" and "seats_in_use" separate, we can use that call just for the labs, then the room data request-response could be used for all rooms.

I’m thinking we have something like:

Current Usage

**Request (5 minutes):**

```json
  {
    ...,
  }
```

**Response:**

```json
  {
    "lab_usage": [{
      "lab_name": "string",
      "seats_in_use": "int",
      "seats_total": "int"
    }]
  }
```