# Change Log

- **2026-12-18**: Day Trips API: `passengers.adults` counts the lead passenger, and is now limited to 1–99 with up to 99 `children` ([PassengerDetails](#passengerdetails)); on [/update](#update-booking) `passengers` replaces the whole passenger list. Documentation corrected to match the API: the catalogue price `currency` is a number and the booking `pricing.currency` a lowercase ISO 4217 code, now described as two types, [DayTripPrice](#daytripprice) and [DayTripBookingPrice](#daytripbookingprice); updates close 36 hours before departure; the [/cancel](#cancel-booking) response fields `canceledAt` and `currency`; the error status codes of /book, /update, /details and /cancel; a warning that repeating a /book call creates a second booking. Day Trips API: [/book](#book-day-trip) accepts an optional `externalId` of at most 255 characters, the book, update and details responses return it (`null` when none was sent), and the new endpoint [/external/details/{externalId}](#get-booking-details-by-external-id) finds your day trip booking by it. Hourly Ride API: the 409 of [/book](#hourly-ride-book) carries no booking id; the `externalId` of /book is now limited to 255 characters and returned in the book response, and the new endpoint [/external/details/{externalId}](#hourly-ride-details-by-external-id) finds your hourly ride booking by it. Trip API [integration guide for AI coding agents](#ai-coding-agents): a lookup by `externalId` answers 404, not 403, for an id none of your bookings uses.
- **2026-12-11**: Added [webhooks](#webhooks) to the Trip API: Daytrip can send your endpoint the assigned driver and vehicle, the status of a tracked trip, the driver's live position and cancellations made by Daytrip. The [/drivers](#trip-drivers) endpoint now returns the `make` and `model` of the vehicle in [DriversVehicle](#driversvehicle).
- **2026-11-11**: Trip API documentation corrected to match the API: shared trips are no longer offered, so they were removed from the documentation together with the `includeShared` parameter and the properties only they used; the [/customize](#trip-customize) endpoint adds the selected stops to the stops already included in the option; a search with no available trip returns an empty `options` list; rules for removing values with [/update](#trip-update); `expiresAt` of options; the 429 status code. Example requests and responses of the Trip API and the Hourly Ride search were replaced with ones that return data on the sandbox. Added the [Trip API integration guide for AI coding agents](#ai-coding-agents).
- **2026-10-06**: Added vehicle type `PremiumVan` to the Trip API and Hourly Ride API [Vehicle](#vehicle) object. The [Day Trips API](#daytripvehicle) returns the same vehicle as `premiumVan`.
- **2026-09-11**: Trip API: added `over18` to [PassengerDetail](#passengerdetail) as the way to confirm the lead passenger is an adult; `birthday` is deprecated and only required when `over18` is not sent. Responses now include `over18: true` for the lead passenger, matching the Hourly Ride API.
- **2025-12-02**: Added Hourly Ride API endpoints documentation.
- **2025-08-01**: Added Day Trips API endpoints documentation.
- **2025-07-16**: Updated base endpoint addresses with the new domain name.
- **2025-06-03**: Added support for meeting positions in private trips.
- **2025-05-20**: Introduced multi-vehicle trip options.
- **2025-04-02**: Extended /search and /book endpoints to accept departure time in local time.
- **2025-03-28**: Added modelDescription field to Vehicle object.
- **2025-01-20**: Added the ability to search by airport code.
- **2024-12-10**: Added timezone information to pickup and dropoff positions in the search response.
- **2024-09-09**: Added the ability to search and book shared trips.
- **2024-05-24**: Introduced endpoints to retrieve drivers assigned to trips and track drivers' positions.
- **2023-11-06**: Added support for airport transfers.
- **2023-01-23**: Initial version.
