# Requirement Checklist: Event Ticket Booking System

Source: Incubyte TDD Kata PDF. Tick a box only after the code exists and its test has been run and passes.
Test names are planned and may change.

## Backend and data
- [ ] R01 Node.js/TypeScript REST API with Express. Code: `backend/src`. Proof: all API tests. Phase 2
- [ ] R02 Persistent database (PostgreSQL), not in-memory. Code: `prisma/schema.prisma`. Proof: integration tests on real Postgres. Phase 3
- [ ] R03 Event has ID, event code, name, venue, category, date/time, price, seats. Code: schema. Test: `events.create`. Phase 3, 5

## Authentication
- [ ] R04 `POST /api/auth/register`. Tests: success, duplicate email, invalid input, role in body ignored. Phase 4
- [ ] R05 `POST /api/auth/login`. Tests: success, wrong password, unknown email. Phase 4
- [ ] R06 Token-based auth on protected routes. Tests: missing, invalid, expired token give 401. Phase 4
- [ ] R07 Admin-only actions. Tests: USER gets 403 on create, update, delete, add-seats. Phase 4, 5

## Events (all require login)
- [ ] R08 `POST /api/events` (admin). Tests: success, invalid input. Phase 5
- [ ] R09 `GET /api/events`, upcoming only. Tests: past events excluded, sorted by date. Phase 5
- [ ] R10 `GET /api/events/search` by name, venue, category, date range, price range. Tests: each filter, combined, invalid range. Phase 6
- [ ] R11 `PUT /api/events/:id` (admin). Tests: success, not found. Phase 5
- [ ] R12 `DELETE /api/events/:id` (admin). Tests: success, not found, event with bookings. Phase 5, 7
- [ ] R13 Unique event code on create and update, clear error. Tests: duplicate on both. Phase 5

## Bookings
- [ ] R14 `POST /api/events/:id/book` with `{ "tickets": n }`, seats decrease. Test: valid booking. Phase 7
- [ ] R15 Tickets are a whole number, at least 1, at most seats available; seats unchanged on failure. Tests: 0, negative, decimal, string, too many. Phase 7
- [ ] R16 Past events cannot be booked. Test: past event. Phase 7
- [ ] R17 Booking stores user, event, tickets, total price, booking time, status. Test: price changed later, old total unchanged. Phase 7
- [ ] R18 No overbooking under concurrency (our own requirement). Test: parallel requests for last seats. Phase 7
- [ ] R19 `POST /api/events/:id/add-seats` with `{ "seats": n }` (admin). Tests: success, invalid number. Phase 7
- [ ] R20 `GET /api/bookings/me`. Test: only own bookings. Phase 7
- [ ] R21 `POST /api/bookings/:id/cancel`, owner only. Tests: success, other user. Phase 8
- [ ] R22 Cancel only before event starts; status CANCELLED; seats restored. Tests: started event, seat count. Phase 8
- [ ] R23 No double cancellation. Tests: sequential and parallel. Phase 8

## Frontend (React, Tailwind, HTML5, CSS3, single-page app)
- [ ] R24 Register and login forms. Component tests. Phase 9
- [ ] R25 Dashboard of upcoming events. Tests: loading, empty, error, list. Phase 10
- [ ] R26 Search and filter. Test: filters sent to API. Phase 10
- [ ] R27 Book button with quantity; disabled if sold out or started. Tests: both disabled cases. Phase 11
- [ ] R28 My Bookings, Cancel only when allowed. Test: button visibility. Phase 11
- [ ] R29 Admin UI: add, update, delete events, add seats. Tests: hidden from USER. Phase 12
- [ ] R30 Visually appealing, responsive, good user experience. Manual check at phone and desktop widths. Phase 13

## Process
- [ ] R31 TDD with visible Red-Green-Refactor commits
- [ ] R32 High, meaningful test coverage
- [ ] R33 Clean, SOLID, well-documented code with meaningful comments
- [ ] R34 Frequent, descriptive commits
- [ ] R35 AI co-author trailer on every AI-assisted commit
- [ ] R36 New repository; first commit dated after receiving the assessment; nothing reused or copied

## Deliverables
- [ ] R37 Public repository, or verified Git bundle (`git bundle verify`)
- [ ] R38 README: explanation, backend and frontend setup, screenshots
- [ ] R39 README section "My AI Usage": tools, how used, reflection
- [ ] R40 Test report
- [ ] R41 `prompts/`: every AI session, unedited, or public share links
- [ ] R42 Optional: deployed application
- [ ] R43 Be ready to discuss AI usage in the interview
