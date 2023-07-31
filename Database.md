# Flight models
A pair of `Booking` and `Flightplan` records belong to a `Flight`. If the flight is either canceled or completed, those records are deleted.

A `Logbook` record is created if the flight has been completed as planned.

## Booking
Represents future flights reserved by pilots.

## Flightplan
Represents flight plans.

## Flight
Represents flights.

## Logbook
Represents a previous flight.