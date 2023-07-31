# Service flow

## Scheduled flight
1. `Booking` and `Flightplan` record is inserted as soon as a pilot books his flight.
2. `Flight` record is inserted 30 minutes before EOBT.
3. `Booking` record is deleted 30 minutes before EOBT.

## Unscheduled flight
1. `Flight` and `Flightplan` record is inserted as soon as a pilot logs on via ACARS.

## End of flight
- `Logbook` and `Itinerary` record is inserted upon reaching its destination.
- `Flight` record is deleted if the pilot cancels the flight.
- `Flight` record is deleted if the pilot stays offline for 30 minutes.
- `Flight` record is deleted if it reached its destination and the pilot is offline.

# Database schema

## Pilots
> `Flightplan` belong to `Flight`, cascading on its deletion.

- Booking: future flights reserved by pilots
- Flightplan: plans and schedules of each flight
- Flight: live flights
- Logbook: flight history

## Passengers
> `Ticket` belongs to `Flight`.
- Ticket: tickets sold to each passenger
- Itinerary: journey history