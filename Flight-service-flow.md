# Pilots
`Booking`, `Flightplan`, and `Logbook` belong to a `Flight`.

All the records are cascaded on deleting the parent Flight (except the Logbook).

A Flight record is deleted upon its completion or cancelation.

## Schema
- Booking: future flights reserved by pilots
- Flightplan: flight plans submitted by pilots
- Flight: live records of current flights
- Logbook: flight history

# Passengers
A `Ticket` belongs to a `Flight`.
An `Itinerary` record is created if the flight has been completed successfully.

## Schema
- Ticket: tickets sold to passengers
- Itinerary: journey records