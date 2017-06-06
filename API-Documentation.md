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

**Details:**

In this api, include:
  * how data is fetched
  * at what frequency
  * Data source?



## Ping - `/ping`

**Function:** `[still working on what this should be]`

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
```json
{
    "emergency_status": "int"  // Source: Our error/emergency server
}
```

**Details:**

In this api, include:
  * how data is fetched
  * at what frequency
  * Data source?





iPad stats (battery level, USB status, IP, etc…)

Response:


	Emergency status
	?
Other Details:
	Called every 15 seconds

Data for a specific lab

Request (15 minutes):
	
	{
		...
	}

	**Possibly have a separate, more frequent call for just the “seats_in_use”?

Response:

	{
		“room_name”: string,		//Source: Room ID → Room name map
		“room_status”: bool or int	//Source: Labwatch data source
		**“seats_in_use”: int,		//Source: “ “	
		**“total_seats”: int,		//Source: “ “	
		“events”: {			//Source: Google Calendar
				“events_today”: [
				“event_name”: string
				“begin_time”: datetime
				“end_time”: datetime
				//Public/private indication? (“public”: boolean)
				]
			},
			{
				“events_tomorrow”: [
				“event_name”: string
				“begin_time”: datetime
				“end_time”: datetime
				//Public/private indication? (“public”: boolean)
				]
			}
	}

	Name
	Open/closed
	Today’s reservations (show as individual events)
	Tomorrow’s reservations
	# of seats available
	?
Other Details:
	Called every ?


Report a problem

Request (on Problem Report submit): 
	{
		…,
		“uniqname”: string,
		“description”: string
		“priority_status”: int
	}

Uniqname
	Problem description
	If this is an emergency text

Response: 
	{
		“received”: bool		//True if message was successfully processed
	}

	Acknowledgement

Other Details:
	Called per problem report

List of all rooms with room stats

Request (15-30 minutes?):

	{
		…,
}
	
	**Again, possibly make separate frequent calls for just the “seats_in_use” data

Response:
	{
		“rooms_data”: [
			“room_name”: string,		//Source: Room ID → Room name map 
**“seats_in_use”: int,		//Source: Labwatch data source
**“total_seats”: int,		//Source: “ “
“current_events”: [		//Source: Google Cal (for next 4 hours)
	“begin_time”: datetime
	“end_time”: datetime
]
“distance”: float 		//Source: Room-to-room distance lookup
]
“logo_source”: string			//Source: ?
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
		“message”: string,		//Source: Twitter
		“time_posted”: datetime	//Source: “ “
	}

Logo

Why is weather listed?


Notes and ideas:

If we make the calls for “seats_total” and “seats_in_use” separate, we can use that call just for the labs, then the room data request-response could be used for all rooms.

I’m thinking we have something like:

Current Usage
Request (5 minutes):
	{
		...,
	}

Response:
	{
		“lab_usage”: [
			“lab_name”: string,
			“seats_in_use”: int,
			“seats_total”: int
		]
	}