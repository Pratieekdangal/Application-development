# Application Development — VPS Team Working Copy

> ⚠️ **This is the team's working copy** — kept here so each member can grab their assigned files.
> **Final coursework submission goes to the two dedicated repos:**
> - Backend: https://github.com/Pratieekdangal/VehiclePartsInventorySystem-Backend
> - Frontend: https://github.com/Pratieekdangal/VehiclePartsInventorySystem-Frontend

CS6004NT Application Development · Coursework 2 · London Metropolitan University / Itahari International College.

---

## What's in here

```
backend/    — full ASP.NET Core 9 + EF Core + JWT backend (all 16 features wired)
frontend/   — full React 19 + Vite + Tailwind frontend (design system + loyalty moment)
docs/       — task division, architecture notes, ERD references
```

---

## Group task division

| Member | Features |
|---|---|
| **Pratik Dangal** (Leader) | F1, F4, F6, F15, F16 |
| Ribesh Raut | F3, F5, F7, F11 |
| Prajwal Niroula | F8, F9, F10 |
| Shreya Basnet | F2, F12, F13, F14 |

---

## How each teammate uses this repo

1. **Clone this repo** to get the full working code (reference + your assigned files).
   ```bash
   git clone https://github.com/Pratieekdangal/Application-development.git
   ```

2. **Identify the files for your features** (see the file list below).

3. **Clone the actual submission repo:**
   ```bash
   # Backend features:
   git clone https://github.com/Pratieekdangal/VehiclePartsInventorySystem-Backend.git
   # Frontend features:
   git clone https://github.com/Pratieekdangal/VehiclePartsInventorySystem-Frontend.git
   ```

4. **Copy your assigned files** from this repo into the submission repo.

5. **Set git identity to yourself in the submission repo:**
   ```bash
   git config user.name "Your Name"
   git config user.email "your-github-email"
   ```

6. **Commit and push:**
   ```bash
   git add <your files>
   git commit -m "feat(F3): admin parts CRUD — Your Name"
   git push
   ```

---

## File map (which files belong to which feature)

### Ribesh Raut — F3, F5, F7, F11

**Backend:**
- `backend/src/VehiclePartsSystem.Domain/Entities/Vendor.cs` (F5)
- `backend/src/VehiclePartsSystem.Domain/Entities/Part.cs` (F3)
- `backend/src/VehiclePartsSystem.Domain/Entities/SalesInvoice.cs` (F7)
- `backend/src/VehiclePartsSystem.Application/DTOs/VendorDtos.cs` (F5)
- `backend/src/VehiclePartsSystem.Application/DTOs/PartDtos.cs` (F3)
- `backend/src/VehiclePartsSystem.Application/DTOs/SalesDtos.cs` (F7)
- `backend/src/VehiclePartsSystem.Application/Services/VendorService.cs` (F5)
- `backend/src/VehiclePartsSystem.Application/Services/PartService.cs` (F3)
- `backend/src/VehiclePartsSystem.Application/Services/SalesService.cs` (F7 + F11 email)
- `backend/src/VehiclePartsSystem.API/Controllers/VendorsController.cs` (F5)
- `backend/src/VehiclePartsSystem.API/Controllers/PartsController.cs` (F3)
- `backend/src/VehiclePartsSystem.API/Controllers/SalesController.cs` (F7 + F11 email endpoint)

### Prajwal Niroula — F8, F9, F10

Customer detail view, customer reports (regulars, top spenders, pending credits), and 5-way customer search are all inside files Pratik already authored:
- `backend/src/VehiclePartsSystem.Application/Services/CustomerService.cs` — `SearchAsync`, `GetByIdAsync` methods (F8, F10)
- `backend/src/VehiclePartsSystem.Application/Services/ReportService.cs` — `GetTopSpendersAsync`, `GetRegularsAsync`, `GetPendingCreditsAsync` (F9)

> Coordinate with Pratik on attribution — these features ride on top of his code. Frontend pages for customer detail / search / reports are open territory.

### Shreya Basnet — F2, F12, F13, F14

**Backend:**
- `backend/src/VehiclePartsSystem.Application/DTOs/StaffDtos.cs` (F2)
- `backend/src/VehiclePartsSystem.Application/DTOs/AppointmentDtos.cs` (F13)
- `backend/src/VehiclePartsSystem.Application/Services/StaffService.cs` (F2)
- `backend/src/VehiclePartsSystem.Application/Services/AppointmentService.cs` (F13)
- `backend/src/VehiclePartsSystem.Application/Services/ReviewService.cs` (F13)
- `backend/src/VehiclePartsSystem.Application/Services/PartRequestService.cs` (F13)
- `backend/src/VehiclePartsSystem.Domain/Entities/Appointment.cs` (F13)
- `backend/src/VehiclePartsSystem.Domain/Entities/Review.cs` (F13)
- `backend/src/VehiclePartsSystem.Domain/Entities/PartRequest.cs` (F13)
- `backend/src/VehiclePartsSystem.API/Controllers/StaffController.cs` (F2)
- `backend/src/VehiclePartsSystem.API/Controllers/AppointmentsController.cs` (F13)
- `backend/src/VehiclePartsSystem.API/Controllers/ReviewsController.cs` (F13)
- `backend/src/VehiclePartsSystem.API/Controllers/PartRequestsController.cs` (F13)

F12 (customer self-register + profile + vehicles) — logic is in `CustomerService.cs` `UpdateProfileAsync` + vehicle methods. Frontend customer profile page is open territory.

F14 (customer purchase history) — backend uses `SalesService.GetByCustomerAsync`. Frontend customer history page is open territory.

---

## Important: also update shared files when adding your features

When committing to the submission repo, you'll likely need to **edit** these shared files (don't replace — add to them):

- `backend/src/VehiclePartsSystem.Infrastructure/Data/AppDbContext.cs` — add your new `DbSet<>` lines
- `backend/src/VehiclePartsSystem.Application/DependencyInjection.cs` — register your services
- `frontend/src/App.jsx` — add your routes
- `frontend/src/components/layout/Sidebar.jsx` (via App.jsx nav arrays) — add nav items

---

## Locale rules to maintain (apply everywhere)

- Money: `Rs. 1,234.56` (NPR, comma thousands, two decimals, monospace)
- Phones: `+977 9XXXXXXXXX`
- Dates: `25 Apr 2026` (DD MMM YYYY, never US format)
- Vehicle numbers: `BA 12 PA 3456` (uppercase, single spaces, monospace)
- Names: Nepali (Hari Sharma, Sita Thapa, Ram Shrestha, Bishnu Adhikari)
