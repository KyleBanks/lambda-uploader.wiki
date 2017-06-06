API calls for classroom and lab displays have the same endpoint. Always include `uuid` & `room_id in` request body:

```json
{
    "uuid": "string",
    "room_id": int
}
```

I will be using a combination of the two to validate a request is legitimate. Both will need to be entered into the application manually.

## Endpoint

PRODUCTION: `https://[unknown]`

TEST: `https://[unknown]`





## API Call Template - `/path/to/resource`

**Function:** `[still working on what this should be]`

**Frequency:** iPad should call this every ### ####

**Request:**
```json
{
    "name": "value_type"
}
```

**Response:**
```json
{
    "name": "value_type"
}
```

**Other Details:**

In this api, include:
  * how data is fetched
  * Data source?





## Ping - `/ping`

**Function:** `[still working on what this should be]`

**Frequency:** iPad should call this every 15 seconds

**Request:**

Review CollabPad iOS code for `ping_status` object, match how it formats the fields returned.

```json
{
    "ping_status": {
        "locuspad_version": "string",
        "system_version": "float as string",
        "battery_state": "string",
        "system_name": "iOS",
        "battery_level": "float as string",
        "model": "string",
        "collabpad_bundle": "int as string",
        "IP": "string"
    }
}
```

**Response:**

Include status from the DPS emergency feed

```json
{
    "emergency_status": "int"
}
```



## Report a problem - `/room/report_problem/room_id`

**Function:** `[still working on what this should be]`

**Frequency:** iPad should call this once after a problem report submission

**Request:**

```json
{
  "uniqname": "string",
  "description": "string"
  "priority_status": "int"
}
```

**Response:**

```json
{
  "received": bool    // True if message was successfully processed
}
```

**Other Details:**

On page for problem report button, include emergency phone number contacts






## Data for a specific lab - `/room/details/room_id`

**Function:** `[still working on what this should be]`

**Frequency:** iPad should call this every ?????

**Request:**

```json
{
}
```

**Response:**

```json
{
  "room_name": string,    // Source: Room ID → Room name map
  "room_type": "string - Possible values: lab, classroom, conference room"
  "room_status": bool or int  // Source: Labwatch data source
  "seats_in_use": int,    // Source: " "
  "total_seats": int,   // Source: " "
  "events": {     // Source: Google Calendar
    "events_today": [{
      "event_name": string
      "begin_time": datetime
      "end_time": datetime
      //Public/private indication? ("public": boolean)
    }],
    "events_tomorrow": [{
      "event_name": string
      "begin_time": datetime
      "end_time": datetime
      //Public/private indication? ("public": boolean)
    }]
  }
}
```

**Other Details:**

Possibly have a separate, more frequent call for just the "seats_in_use"?

  * Open/closed
  * Today’s reservations (show as individual events)
  * Tomorrow’s reservations
  * # of seats available
  * ?


## List of all rooms with room stats - `/room/list_all`

**Function:** `[still working on what this should be]`

**Frequency:** iPad should call this every ### ####

**Request:**

```json
{
    "type": "string, Possible values: lab, classroom, conference room"
}
```

**Response:**

```json
{
  ???UNKNOWN???
}
```

**Other Details:**

If `type` is not specified in the request, default resuts to the type of room that is making the call

Again, possibly make separate frequent calls for just the "seats_in_use" data







Response:
  {
    "rooms_data": [
      "room_name": string,    //Source: Room ID → Room name map
**"seats_in_use": int,    //Source: Labwatch data source
**"total_seats": int,   //Source: " "
"current_events": [   //Source: Google Cal (for next 4 hours)
  "begin_time": datetime
  "end_time": datetime
]
"distance": float     //Source: Room-to-room distance lookup
]
"logo_source": string     //Source: ?
  }

  Include proximity value relative to the requesting room
Room name
# seats used
# seats total
Calendar info for next ?4 hours? (based on refresh frequency)
Returns Logo URL

Other Details:
  Called every ?hours? ?30 minutes? ?5 minutes?
  App-based sorting mechanism
  Indicate when a lab might be closed in the next # of hours (or the next closing) (perhaps a timeline bar)
Other info areas:

Service status (twitter feed)

Request (10-15 minutes):
  {
    …,
  }

Response:
  {
    "message": string,    //Source: Twitter
    "time_posted": datetime //Source: " "
  }

Logo

Why is weather listed?


Notes and ideas:

If we make the calls for "seats_total" and "seats_in_use" separate, we can use that call just for the labs, then the room data request-response could be used for all rooms.

I’m thinking we have something like:

Current Usage
Request (5 minutes):
  {
    ...,
  }

Response:
  {
    "lab_usage": [
      "lab_name": string,
      "seats_in_use": int,
      "seats_total": int
    ]
  }