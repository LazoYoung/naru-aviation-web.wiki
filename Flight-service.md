# Service flow

## Scheduled flight
1. `Booking` and `Flightplan` is inserted as soon as a pilot books his flight.
2. `Flight` is inserted 30 minutes before EOBT.
3. Subsequently, `Flightplan`'s foreign key is updated.
4. Subsequently, `Booking` is deleted.

## Unscheduled flight
1. `Flight` and `Flightplan` is inserted as soon as a pilot logs on via ACARS.

## End of flight
- `Logbook` and `Itinerary` is inserted upon reaching its destination.
- `Flight` is deleted if the pilot cancels the flight.
- `Flight` is deleted if the pilot stays offline for 30 minutes.
- `Flight` is deleted if it reached its destination and the pilot is offline.

# Database schema

## Pilots
> `Flightplan` belongs to either `Booking` or `Flight`, cascading on its deletion.

- Booking: future flights reserved by pilots
- Flightplan: plans and schedules of each flight
- Flight: live flights
- Logbook: flight history

## Passengers
> `Ticket` belongs to `Flight`.
- Ticket: tickets sold to each passenger
- Itinerary: journey history