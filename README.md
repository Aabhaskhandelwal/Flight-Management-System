# Flight Management System (DBMS-Centric Project)

## Project Overview

This project implements a Flight Management System with a strong emphasis on Database Management System (DBMS) concepts.  
The primary objective is to design, normalize, and implement a robust relational database for airline operations.

The backend (FastAPI using `uv`) and frontend (Next.js) are intentionally kept minimal and are used only as interface layers to interact with the database.

This is not a full-stack–heavy project. The core focus is on database design, normalization, SQL, transactions, triggers, and integrity constraints.

---

## Project Objectives

- Design a centralized relational database for airline operations
- Apply Entity–Relationship modeling and convert it into a relational schema
- Normalize the database up to Third Normal Form (3NF)
- Implement SQL queries, constraints, triggers, and stored procedures
- Ensure ACID-compliant transactions for booking and payment operations
- Demonstrate real-world DBMS usage through a minimal application interface

---

## System Architecture (High Level)

Next.js (Minimal UI)
|
v
FastAPI (Thin API Layer)
|
v
Relational Database (PostgreSQL / MySQL)

- Frontend is limited to basic data input and display
- Backend exposes minimal CRUD APIs
- Database contains the core logic and validations

---

## Database Design (Core Component)

### Key Entities

- Airplane_Type
- Flight
- Route
- Airport
- Countries
- Passengers
- Employees
- AirFare
- Transactions

### Relationships

- Airplane_Type → Flight (1:M)
- Flight ↔ Airport (M:N)
- Flight ↔ Route (M:N)
- Passenger → Flight (N:1)
- Passenger → Transactions (1:M)
- Airport → Countries (N:1)
- Employee → Airport (N:1)
- AirFare → Flight (N:1)

### Normalization

- Database normalized up to Third Normal Form (3NF)
- No partial or transitive dependencies
- Minimal redundancy
- Referential integrity enforced using foreign keys

---

## Data Integrity and Transactions

- Primary key and foreign key constraints
- CHECK constraints for valid attribute values
- Triggers for automated validation and updates
- Stored procedures for controlled operations
- Transaction management using COMMIT, ROLLBACK, and SAVEPOINT

This ensures atomicity, consistency, isolation, and durability (ACID).

---

## Technology Stack

### Database (Primary Focus)

- PostgreSQL / MySQL
- SQL
- PL/pgSQL / PL-SQL

### Backend (Minimal)

- Python
- FastAPI
- uv (project initialization and dependency management)

### Frontend (Minimal)

- Next.js (React)
- Basic forms and read-only views

### Tools

- pgAdmin / MySQL Workbench
- SQL Developer (optional)

---

# Future Project Structure

```text
flight-management-system/
├── database/                          # CORE: Database design & logic
│   ├── schema/
│   │   ├── tables.sql                 # CREATE TABLE statements
│   │   ├── constraints.sql            # PK, FK, CHECK constraints
│   │   └── indexes.sql                # Indexes for optimization
│   │
│   ├── procedures/
│   │   ├── booking_procedures.sql     # Stored procedures
│   │   └── fare_functions.sql         # SQL / PL functions
│   │
│   ├── triggers/
│   │   ├── booking_triggers.sql       # Seat & validation triggers
│   │   └── audit_triggers.sql         # Optional logging triggers
│   │
│   ├── transactions/
│   │   └── transaction_flow.sql       # COMMIT / ROLLBACK examples
│   │
│   ├── queries/
│   │   ├── joins.sql                  # JOIN queries
│   │   ├── analytics.sql              # GROUP BY / HAVING queries
│   │   └── reports.sql                # Admin reports
│   │
│   ├── er-diagram/
│   │   └── er-diagram.png
│   │
│   ├── normalization/
│   │   └── normalization.md
│   │
│   └── README.md                      # Database documentation
│
├── backend/                           # Minimal backend (FastAPI + uv)
│   ├── app/
│   │   ├── main.py                    # FastAPI entry point
│   │   ├── api/
│   │   │   ├── flights.py             # CRUD APIs
│   │   │   ├── passengers.py
│   │   │   └── bookings.py
│   │   │
│   │   ├── db/
│   │   │   ├── connection.py          # DB connection
│   │   │   └── session.py
│   │   │
│   │   └── models/                    # Optional ORM models
│   │
│   ├── pyproject.toml                 # uv-managed dependencies
│   ├── .python-version
│   └── README.md
│
├── frontend/                          # Minimal frontend (Next.js)
│   ├── app/
│   │   ├── page.tsx                   # Home page
│   │   ├── bookings/
│   │   │   └── page.tsx               # Booking UI
│   │   └── flights/
│   │       └── page.tsx               # Flight listing
│   │
│   ├── public/
│   ├── package.json
│   ├── next.config.ts
│   ├── tsconfig.json
│   └── README.md
│
├── docs/                              # Project documentation
│   ├── project-report.pdf
│   ├── synopsis.pdf
│   └── screenshots/
│
├── README.md                          # Root project overview
└── .gitignore
```

## Setup Instructions

### Backend (FastAPI with uv)

```bash
uv init
uv add fastapi uvicorn psycopg2
uv run uvicorn app.main:app --reload
```

### Frontend (Next.js)

```bash
npx create-next-app frontend
cd frontend
npm run dev
```

---
