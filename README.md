# EventHive — Database Design & SQL Queries

A PostgreSQL database project for **EventHive**, modeling users, events, and ticket bookings with relational constraints and four core SQL reporting queries.

## Project Overview

EventHive stores accounts (`users`), organized events (`events`), and ticket reservations (`bookings`). It handles seat capacity tracking, price snapshots at booking time, and cancellation history while answering practical reporting questions about bookings, unbooked events, available tech events, and confirmed revenue.

## Design Considerations

- **Three normalized tables:** `users`, `events`, and `bookings` with auto-generated `id` primary keys and `created_at` / `updated_at` timestamps.
- **Constraints over ENUMs:** `role` (`attendee`, `organizer`) and `status` (`confirmed`, `cancelled`) use `CHECK` constraints for easy future updates.
- **Seat and price integrity:** `total_seats > 0`, `0 <= available_seats <= total_seats`, `price >= 0`, and monetary values stored with two decimal places (`NUMERIC(10,2)`).
- **Booking snapshot:** `bookings.total_price` stores the ticket total at the time of booking, so later price changes do not affect earlier records.
- **Security:** User passwords are stored as hashes, never plain text.

## Database Tables

### `users`
- `id` (PK, auto-generated)
- `name` (NOT NULL)
- `email` (NOT NULL, UNIQUE)
- `password` (NOT NULL, hashed)
- `role` (NOT NULL, DEFAULT `'attendee'`, CHECK: `'attendee'`, `'organizer'`)
- `created_at`, `updated_at` (TIMESTAMPTZ, auto-populated)

### `events`
- `id` (PK, auto-generated)
- `title` (NOT NULL)
- `description` (NOT NULL)
- `category` (NOT NULL)
- `date` (TIMESTAMPTZ, NOT NULL)
- `location` (NOT NULL)
- `total_seats` (INT, NOT NULL, CHECK > 0)
- `available_seats` (INT, NOT NULL, CHECK BETWEEN 0 AND `total_seats`)
- `price` (NUMERIC(10,2), NOT NULL, CHECK >= 0)
- `organizer_id` (FK → `users.id`, NOT NULL)
- `created_at`, `updated_at` (TIMESTAMPTZ, auto-populated)

### `bookings`
- `id` (PK, auto-generated)
- `event_id` (FK → `events.id`, NOT NULL)
- `attendee_id` (FK → `users.id`, NOT NULL)
- `tickets_booked` (INT, NOT NULL, CHECK >= 1)
- `total_price` (NUMERIC(10,2), NOT NULL, CHECK >= 0)
- `status` (NOT NULL, DEFAULT `'confirmed'`, CHECK: `'confirmed'`, `'cancelled'`)
- `created_at`, `updated_at` (TIMESTAMPTZ, auto-populated)

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events (Attendance) | M:N | M:N | Handled through `bookings`, which links attendees to events and stores ticket count, total price, and status. |

## ERD

[EventHive ERD](https://drive.google.com/file/d/1Cy7s3Y2Bt5UjrdeWPFPIAzIK_FD72VEz/view?usp=sharing)

## `queries.sql` Explanation

- **Query 1 (`INNER JOIN`):** Returns all bookings (including cancelled ones) joined with attendee names and event titles, sorted by `booking_id` ascending.
- **Query 2 (`NOT EXISTS`):** Lists events that have never received any booking row (events with only cancelled bookings are excluded because they still have booking history).
- **Query 3 (`WHERE` & `AND`):** Lists `tech` events with `available_seats > 0` starting on or after `2027-02-01 09:00:00+06`, sorted by start time then `event_id`.
- **Query 4 (`WHERE`, `GROUP BY`, `HAVING`):** Reports events with more than two `confirmed` bookings, grouped by `event_id` and `title` to keep same-titled events separate, showing `confirmed_bookings`, `tickets_sold`, and `revenue` sorted highest revenue first (ties broken by `event_id`).

## Viva Video

[Viva Video Link](https://drive.google.com/drive/folders/1EGJYWgg9f4yZbiFDI-qxSwzFjEMKwvvv?usp=sharing)