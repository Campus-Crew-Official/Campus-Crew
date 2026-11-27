# 🎓 Campus Crew

> **The Next-Gen Operating System for University Clubs, Events, Governance & Volunteer Coordination.**

Campus Crew is a comprehensive, production-grade full-stack platform engineered to centralize collegiate extracurricular ecosystems. It unifies club constitution charters, member recruitment drives, conflict-free event venue reservation algorithms, live desk check-in rosters, volunteer delegation boards, and role-based permissions across Students, Club Coordinators, and Institutional Administrators.

---

## 🌟 Key Highlights & Architecture

- **Role-Based Access Control (RBAC):** Dedicated workflows, views, and navigation tailored for **Admin**, **Coordinator**, and **Student**.
- **Automated Venue Clash Prevention:** Algorithmic verification prevents overlapping event bookings for the same campus venue and time window.
- **Strict Governance Rules:**
  - Every chartered club has exactly **one student coordinator** appointed exclusively from its active member roster.
  - Multi-tier approval queue for club charters and event proposals before publication.
- **Recruitment & Application Tracking:** Open/close recruitment drives with custom questions, SOP submission, and real-time status transitions (`PENDING`, `SHORTLISTED`, `ACCEPTED`, `REJECTED`).
- **Volunteer Task Management:** Coordinate event volunteer forces with deadlines, priority tags, progress states, and coordinator verification audits.
- **Desk Check-In & Attendance Tracker:** Mark student attendance for campus events and export CSV attendance sheets for faculty records.
- **Real-Time Communication:** Integrated Socket.IO for instant announcement broadcasts and notifications.

---

## 🛠️ Technology Stack

### Frontend
- **Framework:** React 18 with Vite
- **Styling:** Tailwind CSS with custom glassmorphism design system
- **State & Data Fetching:** TanStack React Query v5
- **Routing:** React Router v6
- **Icons & UI:** Lucide React, Canvas Confetti
- **Sockets:** Socket.io Client

### Backend
- **Runtime:** Node.js (ES Modules)
- **Web Framework:** Express 4
- **ORM & Database:** Prisma ORM with PostgreSQL 16
- **Real-Time Engine:** Socket.IO
- **Validation:** Zod schemas
- **Security:** Helmet, CORS, Cookie-Parser, BcryptJS, JSON Web Tokens (JWT), Express Rate Limit
- **Testing:** Vitest & Supertest

---

## 📁 Repository Structure

```text
CampusCrew-v1/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma        # Complete relational schema (Users, Clubs, Events, Tasks, etc.)
│   │   └── seed.js              # Comprehensive seed script with demo clubs, users & events
│   ├── src/
│   │   ├── config/              # Database (Prisma) and environment setup
│   │   ├── controllers/         # Business logic for auth, clubs, events, tasks, users, etc.
│   │   ├── middleware/          # JWT auth, RBAC guard, input validation, error handling
│   │   ├── routes/              # Express API route definitions
│   │   ├── services/            # Socket notification & helper services
│   │   ├── sockets/             # Real-time event and room handlers
│   │   ├── validators/          # Zod request validation schemas
│   │   ├── app.js               # Express application initialization
│   │   └── server.js            # HTTP and Socket.IO server listener
│   ├── package.json
│   └── vitest.config.js
├── frontend/
│   ├── src/
│   │   ├── components/          # Reusable UI elements (Navbar, Sidebar, Modals, Badges)
│   │   ├── contexts/            # React Auth, Toast, and Socket contexts
│   │   ├── layouts/             # DashboardLayout and PublicLayout
│   │   ├── pages/
│   │   │   ├── admin/           # Platform Analytics, User Directory, Club & Venue Approvals
│   │   │   ├── coordinator/     # Event Manager, Recruitment, Task Board, Attendance
│   │   │   ├── public/          # Landing, Club Discovery, Event Details, Leaderboard
│   │   │   └── student/         # Student Dashboard, My Clubs, Registered Events, Tasks
│   │   ├── services/            # Axios API client instance
│   │   ├── App.jsx              # Application router setup
│   │   └── main.jsx             # React DOM entry point with QueryClientProvider
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
├── docker-compose.yml           # Containerized PostgreSQL service
├── package.json                 # Monorepo root scripts
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js**: v18.x or v20.x+
- **npm**: v9.x+
- **Docker & Docker Compose** (or a local PostgreSQL instance)

---

### 1. Clone & Install Dependencies

Clone the repository and install root, backend, and frontend dependencies:

```bash
git clone https://github.com/Campus-Crew-Official/Campus-Crew.git
cd CampusCrew-v1

# Install backend dependencies
cd backend && npm install

# Install frontend dependencies
cd ../frontend && npm install

# Return to root
cd ..
```

---

### 2. Configure Environment Variables

Create a `.env` file in the `backend/` directory:

```bash
cp backend/.env.example backend/.env
```

Ensure your `backend/.env` has the correct configurations:

```env
PORT=5001
NODE_ENV=development
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/campuscrew?schema=public"
JWT_SECRET=super_secret_campuscrew_jwt_key_2026
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
```

---

### 3. Start Database & Run Migrations

Start the PostgreSQL service using Docker Compose:

```bash
# Start PostgreSQL container
npm run db:up
```

Push the Prisma schema to the database:

```bash
npm run prisma:push
```

Seed the database with sample students, coordinators, admins, clubs, and events:

```bash
npm run prisma:seed
```

---

### 4. Run the Development Servers

Run backend and frontend concurrently in separate terminal windows:

#### Terminal 1 — Backend:
```bash
npm run dev:backend
# Server runs at http://localhost:5001 (or configured PORT)
```

#### Terminal 2 — Frontend:
```bash
npm run dev:frontend
# Client runs at http://localhost:5173
```

---

## 👥 Demo Credentials

The database seeder provisions pre-configured accounts for testing each role:

| Role | Email | Password | Permissions & Scope |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin@campuscrew.edu` | `Password123!` | System-wide oversight, user directory, charter approvals, venue clash resolution |
| **Club Coordinator** | `aarav@campuscrew.edu` | `Password123!` | Manages Software Development Club (SDC), recruitment, event creation, task delegation |
| **Student** | `sneha@campuscrew.edu` | `Password123!` | Club applications, event bookings, volunteer task execution |
| **Student** | `rohan@campuscrew.edu` | `Password123!` | Club applications, event bookings, volunteer task execution |

---

## 🔑 Core Features & Workflows

### 🏛️ Administrator Portal (`/admin`)
- **System Governance:** View total active clubs, enrolled student count, event bookings, and pending queue metrics.
- **Club Charter Queue (`/admin/club-approvals`):** Review club constitutions and faculty sponsors. Approve or reject newly registered student organizations.
- **Coordinator Appointment:** Select a club member and appoint them as the sole student coordinator with automatic handover enforcement.
- **Venue Approvals Queue (`/admin/event-approvals`):** Inspect requested event venues and time slots. The venue collision algorithm flags conflicting requests.
- **User Directory (`/admin/users`):** Search, inspect roles, appoint coordinators, and suspend or activate accounts.

### 📋 Coordinator Club Hub (`/coordinator`)
- **Event Scheduling:** Create event proposals with start/end schedules, venue requirements, seat capacities, and registration windows.
- **Live Conflict Warning:** Real-time venue availability check prevents submitting clashing schedules.
- **Volunteer Task Board (`/coordinator/tasks`):** Create and assign tasks to event volunteers with due dates and priority tags.
- **Recruitment Manager (`/coordinator/recruitment`):** Launch recruitment drives with questionnaires. Review SOP submissions and update applicant status.
- **Attendance Roster (`/coordinator/attendance`):** Live check-in desk for registered participants and export attendance records to CSV.

### 🎓 Student Experience (`/student`)
- **Club Discovery (`/clubs`):** Browse campus clubs, view faculty sponsors, member rosters, and open recruitment drives.
- **Event Registration (`/events`):** Concurrency-safe seat reservations for campus hackathons, workshops, and symposiums.
- **Volunteer Participation (`/student/tasks`):** Accept volunteer assignments, submit progress notes, and request reassignments when needed.
- **Digital Passes:** Instant access passes for approved event registrations.

---

## 🧪 Testing & Code Quality

The backend includes a comprehensive Vitest test suite covering authentication, club management, venue conflict checking, and task workflows:

```bash
# Run backend test suite
npm run test
```

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE).
