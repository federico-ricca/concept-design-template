# Sync: `CancelReservation*` (example)

> **Example only.** Shows a web request flowing through authentication into a
> concept action, plus a separate sync for the response.

| Field | Value |
|---|---|
| Status | example |
| Realizes stories | US-05 (cancel a booking) |
| Concepts involved | Requesting (boundary), Session, Reservation |
| Implemented in | `src/syncs/cancel-reservation.*` |

## Rationale
An authenticated user cancels their own reservation over HTTP. Neither
`Session` nor `Reservation` knows about the other, so this sync connects them.

## Specification
```
sync CancelReservationRequest
when
    Requesting.request (path: "/reservations/cancel", session: ?s, slot: ?slot): (request: ?req)
where
    in Session: _user(session: ?s) yields user ?u
then
    Reservation.cancel (user: ?u, slot: ?slot)

sync CancelReservationResponse
when
    Requesting.request (path: "/reservations/cancel"): (request: ?req)
    Reservation.cancel (): ()
then
    Requesting.respond (request: ?req, status: 200)

sync CancelReservationError
when
    Requesting.request (path: "/reservations/cancel"): (request: ?req)
    Reservation.cancel (): (error: ?e)
then
    Requesting.respond (request: ?req, status: 409, error: ?e)
```

## Edge cases and failure handling
- Invalid or expired session: `where` yields nothing, so no cancel happens. A
  separate `UnauthenticatedRequest` sync responds with 401.
- User isn't the holder: `cancel`'s precondition fails, and the error sync
  responds with 409.

## Test scenario
Given slot `s1` held by `alice` and an active session for `alice`, when
`/reservations/cancel {slot: s1}` is requested, then `Reservation._availableSlots`
includes `s1` and the response status is 200.
