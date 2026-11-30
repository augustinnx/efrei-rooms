# EF'Rooms

EF'Rooms is a web application that helps EFREI students find rooms, create study groups, and manage room reservations across multiple campuses.

Students can reserve a room for a specific time, choose an activity and subject, set a maximum group size, and invite other students to join an open study group. Administrators can also create office hours.

This project was created for the Advanced Web Programming course in 2026.

## Authors

- Augustin NANOUX
- Aurélien DEVAUX-RIVIERE

## Features

- Account registration and login restricted to `@efrei.net` email addresses
- Secure, session-based authentication
- Campus and room navigation
- Interactive room plans for all available campuses
- Weekly room-booking quota for free accounts
- Demonstration Pro plans with no real payment
- Study, project, relaxation, and administrator-managed office-hour bookings
- Open study groups that other students can join
- Visual time-slot availability with unavailable, occupied, past, and open-group states
- Booking creation, editing, deletion, and group membership management
- Student and administrator roles
- Dashboard with upcoming bookings, study groups, subjects, and teachers
- Responsive interface for desktop and mobile screens

## Technologies

| Area | Technologies |
|---|---|
| Frontend | Vue.js 3, Vite, Vue Router, HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js |
| Database | MySQL 8, Sequelize ORM |
| Authentication | bcrypt, express-session, connect-session-sequelize |
| Validation | Express validators and server-side booking rules |

## Project Structure

```text
efrei-rooms/
├── backend/
│   ├── config/          Database and Sequelize configuration
│   ├── controllers/     Authentication, room, and booking logic
│   ├── middleware/      Authentication and administrator checks
│   ├── migrations/      Database table definitions
│   ├── models/          Sequelize models and relationships
│   ├── routes/          Express API routes
│   ├── seeders/         Initial campuses, rooms, subjects, and teachers
│   ├── .env.example     Example environment configuration
│   └── server.js        Express application entry point
└── frontend/
    └── src/
        ├── assets/      Images and global design resources
        ├── components/  Reusable Vue components
        ├── data/        Campus plan data
        ├── router/      Routes and authenticated-route guard
        └── views/       Application pages
```

The backend follows an MVC-inspired structure: Sequelize models manage data, controllers implement business logic, and the Vue frontend displays JSON responses returned by the API.

## Prerequisites

- [Node.js](https://nodejs.org/) 22.18 or newer, or Node.js 24.12 or newer
- npm
- MySQL Server 8
- Git
- MySQL Workbench is recommended but optional

Check your installations:

```bash
node --version
npm --version
mysql --version
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/augustinnx/efrei-rooms.git
cd efrei-rooms
```

### 2. Create the MySQL database

Open MySQL Workbench and run:

```sql
CREATE DATABASE efrei_rooms
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

### 3. Configure and start the backend

```bash
cd backend
npm install
```

Create the local environment file:

```bash
# macOS or Linux
cp .env.example .env

# Windows PowerShell
Copy-Item .env.example .env
```

Update `.env` with your MySQL credentials:

```env
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=efrei_rooms
SESSION_SECRET=replace_with_a_long_random_string
PORT=3000
```

Create the tables and load the initial data:

```bash
npx sequelize-cli db:migrate
npx sequelize-cli db:seed:all
```

Start the API server:

```bash
npm run dev
```

The backend should display:

```text
Connexion à MySQL réussie
Serveur lancé sur http://localhost:3000
```

Health check:

```text
http://localhost:3000/api/health
```

### 4. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the application at:

```text
http://localhost:5173
```

## Using the Application

1. Register with an `@efrei.net` email address.
2. Sign in to open the dashboard.
3. Choose a campus and select a date and time in the room plan.
4. Click a free room to open the booking form.
5. Choose an available start time and duration. Past, unavailable, and occupied time slots cannot be selected.
6. Enter the purpose, subject, group size, and optional group note.
7. Join an open group by selecting its room in the campus plan.
8. Open **My bookings** to edit or delete your bookings and leave joined groups.
9. Open **My subscription** to compare the Free and demonstration Pro plans.

Free accounts receive one room booking per week. Pro plans are demonstration-only: no real payment or banking integration is used.

## Booking Rules

- Reservations are available Monday through Friday.
- Starting times use full hours.
- The supported time range is 8:00 AM to 8:00 PM.
- Reservations cannot start in the past.
- Users can book only up to seven days in advance.
- A room cannot be double-booked for the same time.
- The room capacity is the maximum group size.
- Only the booking creator or an administrator can edit or delete a booking.
- Edited dates and times use the same validation and conflict rules as new bookings.
- Only administrators can create office hours.

## Database

The application uses seven Sequelize models:

| Model | Purpose |
|---|---|
| Campus | Represents an EFREI campus |
| User | Stores accounts, hashed passwords, roles, and premium status |
| Room | Represents a room and its campus |
| Subject | Represents a study subject |
| Teacher | Stores a teacher and its subject |
| Booking | Stores room reservations and group details |
| BookingParticipant | Links students to bookings they joined |

The session library automatically creates a `Sessions` table. It contains MySQL-backed authentication sessions, not application passwords.

## API Overview

The `/api/bookings` and `/api/auth/me` routes require an authenticated session.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Sign in |
| POST | `/api/auth/logout` | Sign out |
| GET | `/api/auth/me` | Get the current account |
| POST | `/api/auth/premium` | Activate or switch a demonstration plan |
| GET | `/api/health` | Check backend availability |
| GET | `/api/rooms/campuses` | List campuses |
| GET | `/api/rooms?campusId=1` | List rooms for a campus |
| GET | `/api/rooms/subjects` | List subjects |
| GET | `/api/rooms/teachers` | List teachers |
| GET | `/api/bookings?campusId=1&date=YYYY-MM-DD` | List bookings for a campus and date |
| GET | `/api/bookings/mine` | List created and joined bookings |
| GET | `/api/bookings/upcoming` | List upcoming activity |
| GET | `/api/bookings/stats/subjects` | Rank the most-booked subjects |
| POST | `/api/bookings` | Create a booking |
| POST | `/api/bookings/:id/join` | Join an open group |
| DELETE | `/api/bookings/:id/leave` | Leave a joined group |
| PUT | `/api/bookings/:id` | Update a booking |
| DELETE | `/api/bookings/:id` | Delete a booking |

## Administrator Setup

An administrator account cannot be created directly through registration. After creating a student account, update the role in MySQL Workbench:

```sql
SELECT id, email FROM efrei_rooms.Users;

UPDATE efrei_rooms.Users
SET role = 'admin'
WHERE id = 1;
```

Replace `1` with the ID of the account. Sign out and sign in again to refresh the session.

## Security

- Passwords are hashed with bcrypt and never stored as plain text.
- Registration, login, and booking inputs are validated.
- Business rules are enforced again by the backend.
- Sequelize prevents SQL values from being interpreted as SQL syntax.
- Sessions are stored in MySQL and protected by `httpOnly`, `sameSite`, and signed session settings.
- Protected API routes use `requireAuth`.
- Protected Vue routes use the router authentication guard.
- The registration endpoint always creates a `student` account; roles cannot be supplied by a client.
- The `.env` file is excluded from Git and must remain local.

## Troubleshooting

### `Access denied for user`

The `DB_PASSWORD` value in `backend/.env` does not match the MySQL account.

### `Unknown database 'efrei_rooms'`

Create the database using the SQL command in the installation section.

### `Connexion à MySQL impossible`

Make sure the MySQL server is running and that the host and port in `.env` are correct.

### Seeder validation error

Seeders may have already been applied. Inspect or reset them before rerunning them:

```bash
npx sequelize-cli db:seed:undo:all
npx sequelize-cli db:seed:all
```

### bcrypt installation error

Use the supported Node.js version, then reinstall dependencies:

```bash
cd backend
Remove-Item -Recurse -Force node_modules
npm install
```

On macOS or Linux, remove `node_modules` with:

```bash
rm -rf node_modules
npm install
```

## Current Improvements and Known Issues

- [ ] Add social and contact links in the footer: Instagram, LinkedIn, and email
- [ ] Replace the generic footer placeholders with real project or author links
- [ ] Improve the booking modal with a clear continuous timeline of occupied and available hours
- [ ] Keep the room availability grid synchronized after joining or editing a group
- [ ] Standardize the room naming format to match EFREI room names
- [ ] Improve feedback and error handling for inaccessible or expired sessions
- [ ] Add automated tests for authentication, booking conflicts, quotas, and access control

The visual availability grid is already implemented in the booking modal. The next step is to extend this information consistently throughout the campus plan and booking-management views.

## Future Ideas

- Add filters for campus, availability, hours, subject, private groups, and open groups
- Add exact EFREI room names and floor or building information
- Add real Instagram, LinkedIn, and email contact actions
- Send booking reminders and group notifications
- Add real subscription and payment providers
- Add group invitations and private-room access codes
- Add calendar export with `.ics` files
- Add room search and advanced date-range filters
- Add automated end-to-end tests and continuous integration
