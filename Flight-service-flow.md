# Pilots
A pair of `Booking` and `Flightplan` belong to a `Flight`. Those 3 records are deleted if the flight is either canceled or completed.

A `Logbook` record is also created if the flight has been completed successfully.

## Schema
- Booking: future flights reserved by pilots
- Flightplan: flight plans submitted by pilots
- Flight: live records of current flights
- Logbook: records of previous flights

# Passengers
A `Ticket` belongs to a `Flight`.
An `Itinerary` record is created if the flight has been completed successfully.

## Schema
- Ticket: tickets sold to passengers
- Itinerary: records of previous journeys