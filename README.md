# EventHive — Database Design & SQL Queries

EventHive is an event booking system built on PostgreSQL. Organizers create events, and users (attendees or organizers) book tickets for them. One booking can cover several tickets. Cancelling a booking releases its seats but keeps the record in booking history.

## Tables

- users: id, name, email (unique), password (hashed), role (`attendee` default or `organizer`), created_at, updated_at
- events: id, title, description, category, date, location, total_seats, available_seats, price, organizer_id (FK), created_at, updated_at
- bookings: id, event_id (FK), attendee_id (FK), tickets_booked, total_price, status (`confirmed` default or `cancelled`), created_at, updated_at

## ERD

ERD Link: [EventHive ERD (drawSQL)](https://drawsql.app/teams/designer-debraz/diagrams/eventhive)

## Relationships

| Relationship | Forward | Reverse | Meaning |
|---|---|---|---|
| users → events (`events.organizer_id`) | 1:N | N:1 | A user (organizer) can run many events. Each event has one organizer. |
| users → bookings (`bookings.attendee_id`) | 1:N | N:1 | A user can make many bookings. Each booking belongs to one user. |
| events → bookings (`bookings.event_id`) | 1:N | N:1 | An event can have many bookings. Each booking is for one event. |

Attendance is a many-to-many relationship between users and events. It is represented through the `bookings` table.

## Key rules

- `total_seats > 0`; `available_seats` stays between 0 and `total_seats`
- `price >= 0`, stored as `NUMERIC(10,2)`
- `tickets_booked >= 1`
- `bookings.total_price` is fixed at the time of booking (tickets × price then), so later price changes do not affect it
- Cancelled bookings are excluded from sales and revenue

## Files

- `queries.sql`: the four SQL reports (booking history, events with no bookings, available tech events, ticket sales and revenue)