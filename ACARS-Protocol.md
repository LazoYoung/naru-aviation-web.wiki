This is the standard protocol of Naru ACARS, streaming flight data through the WebSocket.

The payload must be equivalent to the serialization of JSON data in string format.


## Authentication
Plain API Key must be presented once the connection is established.

Otherwise, any further messages will be rejected by the server.


## Fetching data
You may request to fetch information about the pilot.


### Latest flight booking
Request form:
```json
{
    "intent": "fetch",
    "bulk": {
        "type": "booking"
    }
}
```
Response form:
```json
{
    "status": "success",
    "response": {
        "flightplan": {
            "origin": "RKPC",
            "destination": "RKSS",
            "alternate": "RKPC",
            "flightno": "NA501",
            "cruise": "27000",
            "route": "DCT OLMEN OLME2T"
        },
        "schedule": {
            "departure": "0450",
            "arrival": "0600"
        }
    }
}
```


## Dispatch a new flight


### Charter flight
Pilots may conduct a charter flight whereby a booking is not required.

This request shall be used to submit a charter flight plan to begin a new flight.
```json
{
    "intent": "dispatch",
    "bulk": {
        "charter": "true",
        "flightplan": {
            "origin": "RKPC",
            "destination": "RKSS",
            "alternate": "RKPC",
            "flightno": "NA501",
            "cruise": "27000",
            "route": "DCT OLMEN OLME2T"
        }
    }
}
```


### Scheduled flight
This request is used to start a flight with the latest reserved schedule.

The `bulk.flightplan` object presents what data should be replaced from the original plan.

The server will respond with an error if it's unable to find a schedule that starts within an hour.

```json
{
    "intent": "dispatch",
    "bulk": {
        "charter": "false",
        "flightplan": {
            "alternate": "RKPC",
            "cruise": "29000",
            "route": "KAMI1W KAMIT Y722 OLMEN OLME2T"
        }
    }
}
```


## Status report
The aircraft status should be reported every less than a minute.

Failing to comply may result in a flight cancellation. The correct format is as follows.
```json
{
    "intent": "report",
    "bulk": {
        "latitude": "37.46",
        "longitude": "126.44",
        "altitude": "23",
        "ias": "0",
        "heading": "335"
    }
}
```


## Event relay
There is a series of operational events that you need to report.

|Event no.|Phase|Description|
|---------|-----|-----------|
|1|departure|Aircraft departs the gate. (EOBT)|
|2|arrival|Aircraft arrives at the destination gate.|

To relay a flight event, the following format is relevant.
```json
{
    "intent": "event",
    "bulk": {
        "phase": "departure"
    }
}
```