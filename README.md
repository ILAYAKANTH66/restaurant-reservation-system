# Restaurant Reservation System

A table booking app for customers, restaurant owners and administrators. Customers can find a restaurant and request seats for a specific time. Owners can see incoming requests and update booking status.

**React 18 · Node.js · Express · MongoDB · Mongoose · Tailwind CSS**

[Booking routes](server/routes/reservations.js) · [Reservation model](server/models/Reservation.js) · [Access controls](server/middleware/auth.js) · [React client](client/src/)

## How a reservation works

The API checks the number of **seats** already reserved for the same restaurant, date and time. For example, if a restaurant has 10 seats and two parties of three have booked the 7 PM slot, a party of four can still book. A party of five would exceed capacity.

```mermaid
flowchart TD
    A["Customer selects a time and party size"] --> B["Check sign-in and booking details"]
    B --> C{"Active restaurant and future date?"}
    C -->|No| D["Return an error"]
    C -->|Yes| E["Count guests in pending and confirmed bookings for this slot"]
    E --> F{"Enough seats left?"}
    F -->|Yes| G["Save a pending reservation"]
    F -->|No| H["Return a capacity warning"]
```

## What each user can do

| Role | Actions |
| --- | --- |
| Customer | Search by name or cuisine, filter listings, request a table, add special requests and review personal bookings |
| Restaurant owner | Maintain restaurant details, review incoming requests and confirm, cancel or complete bookings |
| Administrator | Manage users, oversee restaurant listings and review activity |

## Inside the backend

- **Access control.** Express middleware verifies a JWT, loads the active user and checks role permissions on restricted routes.
- **Input validation.** Reservation requests require a restaurant, date, time, party size from 1 to 20 and contact details.
- **Data model.** Each reservation references a user and a restaurant. Compound indexes support queries by restaurant, date and time, and by user and date.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/reservations` | Request a reservation |
| GET | `/api/reservations/my-reservations` | List the signed-in customer's reservations |
| PATCH | `/api/reservations/:id/status` | Update the booking status as an owner or administrator |

## Run locally

Use Node.js 22, npm and a running MongoDB development instance. From the repository root, install both sets of dependencies.

```sh
npm ci
npm --prefix client ci
```

Create a local `.env` in the repository root. Replace the secret placeholder with a private random value and keep the file out of Git.

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/restaurant_dev
JWT_SECRET=<your-private-random-secret>
PORT=5000
```

Start both the API and the React client.

```sh
npm run dev
```

Open the [customer interface](http://localhost:3000) or the [API status page](http://localhost:5000). A new database starts without restaurant listings. Review the [seed script](server/seed/) before adding sample records to a disposable development database.

## License

MIT, as declared in [package.json](package.json).
