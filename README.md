# Flight-37 — Flight Booking & Recommendation System

A full-stack DBMS mini project simulating a flight booking platform. Users can register, log in, search and filter flights, receive **cheapest / fastest / best overall** recommendations, book tickets, view booking history, and cancel bookings. Admins can register, manage flights, inspect users/bookings, and view analytics powered by MongoDB aggregation pipelines.

A parallel relational **SQL schema** (`CREATE DATABASE`, tables, keys, constraints, indexes, and sample queries) is also included for DBMS lecture and presentation use.

## Tech Stack

- **Frontend:** HTML, CSS, Vanilla JavaScript
- **Backend:** Python FastAPI, Uvicorn, Pydantic
- **Database:** MongoDB (`flightDB`) via PyMongo (plus SQL schema files for reference)
- **Data Processing:** pandas + pymongo
- **Authentication:** JWT (`python-jose`) + bcrypt password hashing (`bcrypt`, `passlib`)

## Features

- User registration, login, and logout with JWT authentication
- Admin registration and login with protected management routes
- MongoDB unique indexes to prevent duplicate users and flights
- Flight search by source and destination
- Filtering by airline, stops, max price, and duration
- Sorting by cheapest and fastest flights
- Smart recommendations for **cheapest**, **fastest**, and **best overall** flights
- Booking confirmation, booking history, and cancellation with status updates
- Admin CRUD operations for flights (add, update, delete)
- Admin views for registered users and bookings
- Analytics dashboard powered by MongoDB aggregation pipelines
- JSON export utility for inspecting stored MongoDB records directly in VS Code

## Project Structure

```text
Flight-37/
├── README.md
└── flight-booking-system/
    ├── backend/
    │   ├── main.py              # FastAPI app entrypoint
    │   ├── config.py            # Environment & app settings
    │   ├── database.py          # MongoDB connection, indexes & admin seeding
    │   ├── import_data.py       # Cleans and imports dataset/flights.csv
    │   ├── export_data.py       # Exports MongoDB records to database/exports/
    │   ├── requirements.txt     # Python dependencies
    │   ├── models/              # Document builders
    │   ├── routers/             # auth, flights, bookings, admin endpoints
    │   ├── schemas/             # Pydantic request/response schemas
    │   └── utils/               # JWT/bcrypt auth, recommendations, JSON exports
    ├── frontend/
    │   ├── index.html           # Landing & search page
    │   ├── login.html           # User & admin login
    │   ├── register.html        # User registration
    │   ├── dashboard.html       # Search results & recommendations
    │   ├── booking.html         # Booking flow & history
    │   ├── admin.html           # Admin dashboard & analytics
    │   ├── css/style.css
    │   └── js/                  # app.js, auth.js, booking.js, admin.js
    ├── database/
    │   ├── flight_booking_system.sql
    │   ├── sample_queries.sql
    │   ├── exports/             # Generated JSON snapshots for demo/lecture
    │   └── README.md
    ├── dataset/
    │   └── flights.csv
    └── README.md
```

## Prerequisites

- Python 3.10+
- MongoDB Community Server running locally on `mongodb://localhost:27017`

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/Shreesh0300/Flight-37.git
cd Flight-37/flight-booking-system/backend
```

### 2. Set Up Virtual Environment & Install Dependencies

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure Environment Variables (Optional)

By default the backend connects to `mongodb://localhost:27017` and uses database `flightDB`. Override as needed:

```bash
# Windows (cmd)
set MONGO_URI=mongodb://localhost:27017
set DATABASE_NAME=flightDB
set JWT_SECRET_KEY=replace-this-with-a-strong-secret

# macOS / Linux
export MONGO_URI=mongodb://localhost:27017
export DATABASE_NAME=flightDB
export JWT_SECRET_KEY=replace-this-with-a-strong-secret
```

### 4. Import the Flight Dataset

```bash
cd flight-booking-system/backend
python import_data.py
```

The importer cleans missing values, normalizes columns, converts stops and duration, prevents duplicate entries using a unique MongoDB index, and prints inserted/skipped counts.

### 5. Run the Backend API Server

```bash
cd flight-booking-system/backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Interactive API documentation:

- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc

### 6. Run the Frontend

Open a second terminal:

```bash
cd flight-booking-system/frontend
python -m http.server 5500
```

Then visit http://localhost:5500.

> **Note:** The frontend calls `http://localhost:8000` by default. To point it at another API URL temporarily, run in the browser console:
> ```js
> localStorage.setItem("apiBase", "http://localhost:8000");
> ```

## Default Admin Account

The backend automatically seeds a default admin account in MongoDB (`flightDB.admins`):

```text
Email: admin@gmail.com
Password: admin123
```

You can also register additional admins via `POST /api/auth/register-admin`.

## Main API Routes

### Authentication
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register a new user account |
| `POST` | `/api/auth/register-admin` | Register a new admin account |
| `POST` | `/api/auth/login` | Log in as a user |
| `POST` | `/api/auth/admin-login` | Log in as an admin |
| `POST` | `/api/auth/logout` | Log out |

### Flights
| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/flights/search` | Search, filter, and sort flights |
| `GET` | `/api/flights/all` | List all flights |
| `POST` | `/api/flights/add` | Add a flight (admin) |
| `PUT` | `/api/flights/update/{id}` | Update a flight (admin) |
| `DELETE` | `/api/flights/delete/{id}` | Delete a flight (admin) |

### Bookings
| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/bookings/book` | Create a flight booking (JWT protected) |
| `GET` | `/api/bookings/my-bookings/{user_id}` | Fetch user booking history (JWT protected) |
| `DELETE` | `/api/bookings/cancel/{booking_id}` | Cancel a booking (JWT protected) |

### Admin Analytics
| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/admin/analytics` | Aggregated booking and flight analytics |
| `GET` | `/api/admin/users` | View all registered users |
| `GET` | `/api/admin/bookings` | View all bookings |

### Search Query Examples

```text
GET /api/flights/search?source=Delhi&destination=Bangalore
GET /api/flights/search?source=Delhi&destination=Bangalore&max_price=9000&sort_by=cheapest
GET /api/flights/search?source=Delhi&destination=Bangalore&stops=0&sort_by=fastest
```

## Exporting MongoDB Data (For Demos)

To export current MongoDB collections into readable JSON snapshots under `flight-booking-system/database/exports/`:

```bash
cd flight-booking-system/backend
python export_data.py
```

This generates:
- `users.json`
- `bookings.json`
- `flights_sample.json`

## Relational SQL Schema

For relational DBMS coursework, see [flight-booking-system/database/](flight-booking-system/database/):
- `flight_booking_system.sql` — schema (`users`, `admins`, `flights`, `bookings`), primary/foreign keys, constraints, indexes, and sample seed data
- `sample_queries.sql` — example queries for auth, search, bookings, recommendations, and analytics
