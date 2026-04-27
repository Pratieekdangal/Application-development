# Vehicle Parts Selling and Inventory Management System

CS6004NT Application Development — Coursework 2 (Group project, 30%).

A full-stack web application that streamlines operations for a vehicle services and parts retail center. Three user roles — **Admin**, **Staff**, and **Customer** — each with role-specific functionality covering inventory management, sales, vendor management, customer service, and reporting.

---

## Tech Stack

**Backend** — ASP.NET Core 9 Web API (Clean Architecture)
- API layer (Controllers, Middleware, JWT auth, Swagger)
- Application layer (Services, DTOs, Interfaces)
- Domain layer (Entities, Enums)
- Infrastructure layer (EF Core, PostgreSQL, Email, JWT)

**Frontend** — React 19 + Vite + Tailwind CSS
- React Router v7 for routing
- React Query for server state
- Zustand for client state
- Axios with interceptors
- react-hot-toast for notifications
- lucide-react icons

**Database** — PostgreSQL (EF Core migrations)

**Auth** — JWT bearer tokens, BCrypt password hashing

**Email** — MailKit (SMTP) for invoice delivery and reminders

---

## Directory Structure

```
applicationdevelopment/
├── backend/                              # ASP.NET Core solution
│   ├── VehiclePartsSystem.sln
│   └── src/
│       ├── VehiclePartsSystem.API/            # Controllers, Program.cs, Middleware
│       ├── VehiclePartsSystem.Application/    # Services, DTOs, Interfaces
│       ├── VehiclePartsSystem.Domain/         # Entities, Enums
│       └── VehiclePartsSystem.Infrastructure/ # EF Core DbContext, Repositories, Email, JWT
├── frontend/                              # React + Vite client
│   └── src/
│       ├── api/             # Axios instance with JWT interceptors
│       ├── components/      # Shared components (ProtectedRoute, etc.)
│       ├── context/         # AuthContext
│       ├── hooks/
│       ├── pages/
│       │   ├── auth/        # Login, Register
│       │   ├── admin/       # Admin dashboard & pages
│       │   ├── staff/       # Staff dashboard & pages
│       │   └── customer/    # Customer dashboard & pages
│       ├── store/           # Zustand stores
│       └── utils/
├── docs/                                  # ERD, UML, screenshots, report assets
└── README.md
```

---

## Getting Started

### Prerequisites
- .NET 9 SDK
- Node.js 20+
- PostgreSQL 15+

### Backend
```bash
cd backend
# 1. Update the connection string in src/VehiclePartsSystem.API/appsettings.json
# 2. Apply migrations once EF tools are installed
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitialCreate --project src/VehiclePartsSystem.Infrastructure --startup-project src/VehiclePartsSystem.API
dotnet ef database update --project src/VehiclePartsSystem.Infrastructure --startup-project src/VehiclePartsSystem.API

# 3. Run the API
dotnet run --project src/VehiclePartsSystem.API
```
Swagger UI: `https://localhost:7xxx/swagger`

### Frontend
```bash
cd frontend
npm install
npm run dev
```
App: `http://localhost:5173`

---

## Feature Roadmap (Coursework Marking Scheme)

### Admin
1. Generate & view financial reports (daily/monthly/yearly)
2. Manage staff registration & roles
3. Parts management (CRUD + stock)
4. Create purchase invoices from vendors
5. Manage vendor details (CRUD)

### Staff
6. Register new customers with vehicle details
7. Sell parts & create sales invoices
8. View customer details, history, vehicle info
9. Customer reports (regulars, high spenders, pending credits)
10. Search customers (vehicle number, phone, ID, name)
11. Email invoices to customers

### Customer
12. Self-register & manage profile + vehicles
13. Book appointments, request unavailable parts, submit reviews
14. View purchase/service history
15. **Auto-notifications:** low stock (<10) to admin, overdue credit (>1 month) email to customer
16. **Loyalty Program:** 10% discount on purchases > Rs. 5,000

---

## Milestones

- **Pre-Milestone** (Apr 9, 2026) — task division, repos shared
- **Milestone 1** (Apr 29, 2026) — ≥10 features, setup complete, report
- **Final Submission** (May 20, 2026)

---

## Team

Group project — up to 5 members. Task division documented in `docs/task-division.md`.
