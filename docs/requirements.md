# Seatbook: Requirements (v1)

## 1. Purpose

Seatbook is the backend for a movie ticket booking system. Users browse movies and shows in their city, pick seats, hold them for a few minutes and pay to confirm.

The hard problem is concurrency: when two people try to book the same seat at the same moment, exactly one of them must win, and nobody is charged twice.

## 2. Actors

| Actor | Who | Can do |
| --- | --- | --- |
| Guest | Anyone, not logged in | Browse cities, movies, shows and seat availability |
| User | A registered, logged-in customer | Everything a guest can, plus hold seats, pay, view and cancel their own bookings |
| Admin | Theatre staff | Add and manage theatres, screens, movies and shows |

## 3. In scope (v1)

- Browsing movies, theatres and shows by city. The user picks the city from a list. Guests can browse without an account.
- Login is required only to hold seats, pay, and view or cancel bookings.
- Holding selected seats for 10 minutes while the user pays. If the user does not pay in time, the hold expires and the seats go back on sale.
- Paying for held seats through a fake payment provider that can be told to delay, fail or time out.
- Cancelling a confirmed booking up to 2 hours before the show starts, with a full refund. The seats go back on sale.
- An admin cancelling a show: every booking for that show is cancelled automatically and fully refunded, and each user is told the reason with an apology. The customer never pays for the theatre's mistake. Refunds run in the background, so they may take time, but every one must eventually complete and none may be paid twice.
- Email notifications through one notification service for: booking confirmed, booking cancelled by the user, and show cancelled by an admin (with the reason and an apology). The current status of every booking is also always visible in the app, and the app is the source of truth.

## 4. Out of scope (v1)

- Distance-based "near me" search using GPS. Version 1 uses a city picker instead. Geolocation can be added later without changing the booking logic.
- Integration with a real payment gateway. Version 1 uses a fake provider behind a `PaymentProvider` interface, so failures such as timeouts and duplicate requests can be forced in tests. A real gateway can replace it later without changing the booking code.
- Partial refunds and refund amounts that depend on how close the show is. Version 1 refunds the full amount or nothing.
- SMS and push notifications. Version 1 uses email only, behind a notification interface, so another channel can be added later.

## 5. Functional requirements

**Browsing** (guest or user)

- FR-1: Can see the list of cities.
- FR-2: Can see the movies running in a selected city.
- FR-3: Can see the theatres and shows (date, time, screen) for a movie in a city, for a chosen date.
- FR-4: Can see the seat map for a show, with each seat marked available, held or booked.

**Accounts**

- FR-5: A person can register with an email and a password.
- FR-6: A user can log in and log out.
- FR-7: A user can see only their own bookings.

**Booking**

- FR-8: A user can hold between 1 and 6 available seats for one show.
- FR-9: A hold lasts 10 minutes. After that it expires and the seats become available again.
- FR-10: A user can release their own hold before it expires.

**Payment**

- FR-11: A user can pay for a hold. A successful payment confirms the booking and marks the seats as booked.
- FR-12: If a payment fails, the booking is not confirmed and the user is told.
- FR-13: Paying twice for the same hold (a double click or a retry) charges the user only once.

**Cancellation**

- FR-14: A user can cancel their own confirmed booking up to 2 hours before the show starts. The user is refunded in full and the seats become available.
- FR-15: A user can see a list of their bookings with the status of each.

**Admin**

- FR-16: An admin can add and edit theatres and screens, including the seat layout of each screen.
- FR-17: An admin can add movies.
- FR-18: An admin can create a show for a movie on a screen at a given time. Two shows on the same screen cannot overlap.
- FR-19: An admin can cancel a show. Every booking for it is cancelled and refunded in the background, and each user is told why.

**Notifications**

- FR-20: A user receives an email when a booking is confirmed, when they cancel a booking, and when a show they booked is cancelled (with the reason and an apology).

## 6. Non-functional requirements

### Scale (the numbers this design targets)

Based on 20 cities, 5 theatres per city, 4 screens per theatre, 200 seats per screen, 5 shows per screen per day, 60% of seats sold and 2.5 seats per booking:

| Measure | Value |
| --- | --- |
| Screens | 400 |
| Shows per day | 2,000 |
| Bookings per day | ~96,000 |
| Average bookings per second | ~1.1 |
| Peak when a popular show opens (50,000 users in a minute) | ~830 requests/second |
| Bookings stored per year | ~35 million |

The average load is small. The design target is the peak, and the peak is not spread out: those requests all land on the 200 seat rows of a single show. The problem is contention on a few rows, not total volume, so the locking strategy matters more than server size.

### Correctness

- NFR-1: A seat is never sold twice. If two users try to hold the same seat at the same moment, exactly one succeeds and the other is told the seat is gone. The system never oversells.
- NFR-2: A user is never charged twice for the same booking, and never refunded twice for the same cancellation, no matter how many times a request is retried.
- NFR-3: Reads may be slightly stale, writes may not. The seat map a user browses may be a few seconds out of date, because it is a hint, not a promise. Availability is decided at the moment of the hold, inside a lock. A user who picks a seat that was just taken gets a clear error and picks another.

### Latency

Targets are p99 (99 out of 100 requests), measured server-side.

| Operation | Target |
| --- | --- |
| Read a show's seat map | 300 ms |
| Hold seats | 500 ms |
| Browse cities, movies and shows | 300 ms |
| Confirm payment | 1000 ms (it calls an external provider) |

- NFR-4: The seat map read is the request that must feel instant, because a user loads and refreshes it several times per booking. It is cacheable.
- NFR-5: Holding seats is allowed to be slower than reading, because it takes a lock, verifies availability and writes. It happens once per booking. A hold that is correct and takes 400 ms is better than one that is fast and wrong.

### Availability and degraded behaviour

Each dependency degrades according to what it is for. The cache is an optimisation and must never take the system down; the database holds the truth, so nothing can be sold without it.

| Dependency down | What still works | What fails |
| --- | --- | --- |
| Redis | Everything. Reads go straight to the database, slower but correct | Nothing fails, but reads are slower |
| PostgreSQL | Browsing, as far as cached data allows | Holds, payments and cancellations return 503 |
| Payment provider | Browsing and holding seats | Payment returns a clear error. The hold stays alive so the user can retry before it expires |

- NFR-6: A Redis outage never returns an error to a user. The shared rate limiter fails open, with a smaller in-memory limiter in each instance as a fallback, so the system is loosely protected rather than unprotected.
- NFR-7: Nothing the user is waiting on is queued for later. A payment is done while the user waits and fails honestly if it cannot be done. Work the system owes the user, such as a refund after a show is cancelled, is queued and retried until it succeeds.
- NFR-8: Every failure returns a clear, consistent error response. A user is never told a booking succeeded unless it did.

### Security

- NFR-9: Passwords are stored only as salted hashes, never in a form that can be reversed.
- NFR-10: A user can only read or change their own bookings. Being logged in is not enough; ownership is checked on every booking operation.
- NFR-11: Admin operations are available only to admin accounts.
- NFR-12: Secrets are never committed to the repository or written to logs. Local development uses throwaway values, and deployed environments read secrets from the environment.
- NFR-13: Login and seat-hold endpoints are rate limited, so one client cannot brute-force passwords or grab every seat of a show.

### Observability and maintainability

- NFR-14: Every request is traceable through the logs by a request id, so one user's failed booking can be followed end to end.
- NFR-15: Health and key metrics (request rates, error rates, latency, database pool usage) are exposed for monitoring.
- NFR-16: Every design decision with a trade-off is written down in the docs folder, with the alternative that was rejected and why.
- NFR-17: The build runs all tests on every push, and a failing test blocks the change.

## 7. Assumptions

- A single booking holds at most 6 seats. This stops one user from blocking a large part of a screen.
- Cancellation closes 2 hours before the show starts. This is a placeholder and will be a config value, so it is easy to change.
- A failed email never fails or undoes a booking. Email is sent after the booking is saved, and the in-app status is always correct.
- A failed payment does not release the seats. The hold stays alive until it expires, so the user can retry.
- A seat hold lasts 10 minutes. It is long enough to pay without rushing, and short enough that abandoned seats come back to sale quickly.

## 8. Open questions

- Should a real payment gateway in test mode be added after the core booking flow works?
- How are admin accounts created in v1? One idea is to create them directly in the database.
