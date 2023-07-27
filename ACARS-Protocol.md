# ACARS Protocol
This page describes the standard protocol for sending flight data through WebSocket.

The payload must be equivalent to the serialization of JSON data in string format.

## Authentication
The valid API Key must be presented once the connection is established.

Otherwise, any further messages will be rejected by the server.

```json
{
    "intent": "auth",
    "bulk": {
        "key": "as7!d98w3hkljd#saoih83s@a54w6azy"
    }
}
```

## Flight tracking report
To report the aircraft status, the following format is relevant.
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

## Event dispatch
There is a series of operational events that you need to report.

|Event no.|Phase|Description|
|---------|-----|-----------|
|1|off-block|Aircraft departs the gate to start taxi.|
|2|on-block|Aircraft arrives at the destination gate.|

To relay a flight event, the following format is relevant.
```json
{
    "intent": "event",
    "bulk": {
        "phase": "off-block"
    }
}
```