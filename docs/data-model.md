# Seatbook: Data model (v1)

This document describes the tables, how they relate, and why each one exists. Every table here earns its place; if a table cannot be justified, it should not be in the schema.

## 1. The central idea

A **seat** is a physical chair bolted to the floor of a screen. It exists for years and appears in five shows a day.

A **show** is one screening of one movie on one screen at one time.

"Is seat A5 free?" has no answer on its own. It only has an answer for a given show. So availability is a fact about the **pair** (show, seat), and that pair needs a row of its own. That table is `show_seat`, and it is the heart of this schema.

Everything else exists to support it.

## 2. Entities

### city

| Column | Type | Notes |
| --- | --- | --- |
| id | bigserial PK | |
| name | varchar(100) | e.g. Bengaluru |
| state | varchar(100) | |
| created_at | timestamptz | |

Unique on `name, state`.

### movie

| Column | Type | Notes |
| --- | --- | --- |
| id | bigserial PK | |
| title | varchar(200) | |
| description | text | |
| duration_minutes | int | Used to work out when a show ends |
| language | varchar(50) | |
| certificate | varchar(10) | U, UA, A |
| release_date | date | |
| poster_url | varchar(500) | Filled in from S3 later (Day 63) |
| created_at | timestamptz | |

A movie is not tied to a city or a theatre. It is shown in many places, and that link is the `show` table's job.

### theatre

| Column | Type | Notes |
| --- | --- | --- |
| id | bigserial PK | |
| city_id | bigint FK to city | The many side holds the key |
| name | varchar(200) | |
| address | varchar(500) | |
| created_at | timestamptz | |

Index on `city_id`, because every browse starts with a city.

### screen

| Column | Type | Notes |
| --- | --- | --- |
| id | bigserial PK | |
| theatre_id | bigint FK to theatre | |
| name | varchar(50) | e.g. "Screen 1", "Audi 3" |
| created_at | timestamptz | |

Unique on `theatre_id, name`, so one theatre cannot have two "Screen 1".

### seat

The physical chair. Created once, when the screen's layout is set up.

| Column | Type | Notes |
| --- | --- | --- |
| id | bigserial PK | |
| screen_id | bigint FK to screen | |
| row_label | varchar(5) | A, B, C ... |
| seat_number | int | 1, 2, 3 ... |
| seat_type | varchar(20) | REGULAR, PREMIUM, RECLINER |
| is_active | boolean | Default true. See the note on deletion below |
| created_at | timestamptz | |

Unique on `screen_id, row_label, seat_number`.

**No status column.** A seat is never "booked". That is the mistake this whole schema is built to avoid.

**Never delete a seat.** Bookings from last month refer to it. Removing a chair sets `is_active = false`, so old bookings still make sense and new shows skip it. This is called a soft delete.

### show

| Column | Type | Notes |
| --- | --- | --- |
| id | bigserial PK | |
| movie_id | bigint FK to movie | |
| screen_id | bigint FK to screen | |
| starts_at | timestamptz | Always stored in UTC |
| ends_at | timestamptz | starts_at + duration + cleaning time |
| base_price | numeric(10,2) | The price of a REGULAR seat for this show |
| status | varchar(20) | SCHEDULED, CANCELLED |
| created_at | timestamptz | |

Index on `screen_id, starts_at` (for the overlap check) and `movie_id, starts_at` (for browsing).

**Two shows on one screen must not overlap.** Checking this in application code has a race: two admins could pass the check at the same moment. The reliable fix is a database constraint. PostgreSQL can enforce it directly with an exclusion constraint over a time range per screen. The application check gives a friendly 409; the constraint guarantees correctness.

**Why `ends_at` is stored** rather than computed: the cleaning gap between shows is a theatre's choice, and the overlap constraint needs a concrete range to compare.

### show_seat

One row per seat per show. Generated when the show is created.

| Column | Type | Notes |
| --- | --- | --- |
| id | bigserial PK | |
| show_id | bigint FK to show | |
| seat_id | bigint FK to seat | |
| status | varchar(20) | AVAILABLE, HELD, BOOKED |
| price | numeric(10,2) | base_price adjusted for seat_type |
| booking_id | bigint FK to booking, nullable | Who currently holds or owns this seat |
| version | bigint | Used for optimistic locking (Day 25) |
| updated_at | timestamptz | |

Unique on `show_id, seat_id`: a seat cannot appear twice in the same show.
Index on `show_id, status`: used by the seat map and by "how many seats are left".

**This is the row two competing requests fight over.** Because the row already exists before anyone tries to book, the database has something concrete to lock. That is the entire reason this table exists.

**Volume:** 2,000 shows a day x 200 seats = 400,000 rows a day, roughly 146 million a year. At a few dozen bytes per row that is single-digit gigabytes with indexes, and PostgreSQL handles hundreds of millions of rows routinely. The trade is cheap storage in exchange for precise locking, and it is worth it.

**Why `booking_id` is here** even though `booking_seat` also records the link: this column answers "who holds this seat right now?" in one lookup, which the hold, release and ownership checks need. It is a small, deliberate redundancy. Both must be written in the same transaction or they can disagree. The alternative, joining through `booking_seat` and filtering by booking status, avoids the redundancy but makes every ownership check a multi-table join.

### app_user

Named `app_user` because `user` is a reserved word in PostgreSQL.

| Column | Type | Notes |
| --- | --- | --- |
| id | bigserial PK | |
| email | varchar(255) | Unique |
| password_hash | varchar(255) | BCrypt hash, never the password |
| full_name | varchar(200) | |
| role | varchar(20) | USER, ADMIN |
| created_at | timestamptz | |

### booking

One purchase attempt for one show, covering one to six seats.

| Column | Type | Notes |
| --- | --- | --- |
| id | bigserial PK | |
| user_id | bigint FK to app_user | |
| show_id | bigint FK to show | Denormalised: reachable via show_seat, but every query needs it |
| status | varchar(20) | See the state machine below |
| total_amount | numeric(10,2) | Sum of the seat prices at the time of booking |
| hold_expires_at | timestamptz | When this hold dies. Null once confirmed |
| cancelled_at | timestamptz | Null unless cancelled |
| cancellation_reason | varchar(500) | Used for the admin's apology message |
| created_at | timestamptz | |
| updated_at | timestamptz | |

Index on `user_id, created_at desc` for "my bookings".
Index on `status, hold_expires_at` for the expiry job, which asks "which holds have died?".

**Why the hold expiry lives here and not on each show_seat:** one hold covers several seats and they all expire together. Keeping one timestamp per booking means the expiry job scans bookings, not hundreds of thousands of seat rows, and the seats cannot disagree with each other about when they expire.

### booking_seat

The permanent record of which seats a booking covered, and what each cost.

| Column | Type | Notes |
| --- | --- | --- |
| booking_id | bigint FK to booking | Part of the primary key |
| show_seat_id | bigint FK to show_seat | Part of the primary key |
| price_at_booking | numeric(10,2) | Frozen at the time of booking |

Primary key is `(booking_id, show_seat_id)`.

**Why it exists:** a booking has many seats and a seat is involved in many bookings over time (held, expired, then booked by someone else). That is a many-to-many relationship, which needs a table of its own.

**Why it stores the price:** `show_seat.price` can be changed by an admin later. A receipt must say what the customer actually paid, so the amount is copied, not referenced. The same reasoning applies to any line item in any system that handles money.

**Why `show_seat.booking_id` does not replace it:** that column is overwritten when a hold expires and the seat goes to someone else, so the history of the earlier booking would be lost.

### payment

| Column | Type | Notes |
| --- | --- | --- |
| id | bigserial PK | |
| booking_id | bigint FK to booking | |
| type | varchar(20) | PAYMENT, REFUND |
| status | varchar(20) | PENDING, SUCCESS, FAILED |
| amount | numeric(10,2) | |
| idempotency_key | varchar(100) | Unique. Supplied by the client |
| provider_reference | varchar(200) | The fake provider's transaction id |
| failure_reason | varchar(500) | |
| created_at | timestamptz | |
| updated_at | timestamptz | |

**Why it is a separate table and not a few columns on booking:** one booking can have several payment attempts (a failure, then a retry) and a refund later. Columns on `booking` could hold only the last one, which destroys the audit trail. Money movements are append-only facts, so each gets a row.

**The unique index on `idempotency_key` is what stops double charging.** A retried request carries the same key, the insert fails on the unique constraint, and the original result is returned instead of taking money again (Day 44).

**Whether a refund is due is decided by this table, not by booking status.** A cancelled booking needs a refund only if a SUCCESS payment exists for it. That keeps the refund rule in one place and is why a single CANCELLED state is enough.

## 3. Relationships

- A city has many theatres; a theatre belongs to one city.
- A theatre has many screens; a screen belongs to one theatre.
- A screen has many seats; a seat belongs to one screen.
- A screen hosts many shows; a show runs on one screen.
- A movie is screened in many shows; a show screens one movie.
- A show has many show_seats, one per seat of its screen.
- A seat appears in many show_seats, one per show on its screen.
- A user makes many bookings; a booking belongs to one user.
- A booking covers many show_seats, through booking_seat.
- A booking has many payments (attempts and refunds).

## 4. ER diagram

```mermaid
erDiagram
    CITY ||--o{ THEATRE : has
    THEATRE ||--o{ SCREEN : has
    SCREEN ||--o{ SEAT : has
    SCREEN ||--o{ SHOW : hosts
    MOVIE ||--o{ SHOW : "screened in"
    SHOW ||--o{ SHOW_SEAT : generates
    SEAT ||--o{ SHOW_SEAT : "appears as"
    APP_USER ||--o{ BOOKING : makes
    SHOW ||--o{ BOOKING : "booked in"
    BOOKING ||--o{ BOOKING_SEAT : contains
    SHOW_SEAT ||--o{ BOOKING_SEAT : "listed in"
    BOOKING ||--o{ PAYMENT : has
```

## 5. Booking states

```mermaid
stateDiagram-v2
    [*] --> HELD
    HELD --> PENDING_PAYMENT : user starts payment
    PENDING_PAYMENT --> CONFIRMED : payment succeeds
    PENDING_PAYMENT --> HELD : payment fails, hold still valid
    HELD --> EXPIRED : 10 minutes pass
    HELD --> CANCELLED : user releases the hold
    CONFIRMED --> CANCELLED : user cancels, or admin cancels the show
    EXPIRED --> [*]
    CANCELLED --> [*]
    CONFIRMED --> [*]
```

| State | Meaning | show_seat.status |
| --- | --- | --- |
| HELD | Seats reserved, payment not started or failed. `hold_expires_at` is set | HELD |
| PENDING_PAYMENT | A payment is in flight with the provider | HELD |
| CONFIRMED | Paid. The seats are sold | BOOKED |
| EXPIRED | The hold timed out. Seats returned to sale | AVAILABLE |
| CANCELLED | Released before payment, or cancelled after it | AVAILABLE |

Rules:

- CONFIRMED, EXPIRED and CANCELLED are terminal. Nothing leaves them.
- The only backwards transition is PENDING_PAYMENT to HELD, because a failed payment leaves the seats held so the user can retry before the hold expires.
- A payment that succeeds after the hold expired is the hard case: the seats are gone, so the booking stays EXPIRED and a refund row is created. The state machine makes this situation visible instead of surprising.
- `show_seat.status` and `booking.status` must always agree, and both are changed inside the same transaction.

## 6. Known problems to solve later

- **Seats remaining on a listing page.** Showing "32 seats left" for 50 shows means 50 counting queries over `show_seat`. The index on `show_id, status` makes each one cheap, but not free. Options are a counter column on `show`, updated in the same transaction, or a cached value. Decided on Day 38.
- **Show seat generation.** Creating a show inserts 200 rows. For a bulk import of a week of shows this is significant, and it must be all-or-nothing (Day 8).
- **Soft-deleted seats.** Every seat query must filter on `is_active`, which is easy to forget.

## 7. Conventions

- All timestamps are `timestamptz`, stored in UTC, converted only for display.
- Money is `numeric(10,2)`, never a floating point type, because floats cannot represent decimal amounts exactly.
- Status values are stored as strings rather than database enums, because adding a value to a database enum needs a migration.
- Nothing that a booking refers to is ever hard deleted.
