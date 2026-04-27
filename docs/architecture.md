# Architecture Overview

## Clean Architecture Layers

```
┌─────────────────────────────────────────────────────────┐
│  VehiclePartsSystem.API (presentation)                  │
│  - Controllers, Middleware, Program.cs                  │
│  - JWT auth, Swagger, CORS                              │
└────────────────────┬────────────────────────────────────┘
                     │ depends on
┌────────────────────▼────────────────────────────────────┐
│  VehiclePartsSystem.Application (use cases)             │
│  - Services (AuthService, PartService, ...)             │
│  - DTOs, Interfaces (IAppDbContext, IJwtTokenService)   │
└────────────────────┬────────────────────────────────────┘
                     │ depends on
┌────────────────────▼────────────────────────────────────┐
│  VehiclePartsSystem.Domain (core)                       │
│  - Entities (User, Part, Vehicle, Vendor, Invoice, ...) │
│  - Enums (UserRole, PaymentStatus, ...)                 │
│  - No external dependencies                             │
└─────────────────────────────────────────────────────────┘
                     ▲
                     │ implements Application interfaces
┌────────────────────┴────────────────────────────────────┐
│  VehiclePartsSystem.Infrastructure (adapters)           │
│  - AppDbContext (EF Core + PostgreSQL)                  │
│  - JwtTokenService, EmailService (MailKit)              │
└─────────────────────────────────────────────────────────┘
```

**Dependency direction:** API → Application → Domain ← Infrastructure.
Infrastructure depends on Application & Domain, but Application never depends on Infrastructure (inversion of control via interfaces).

---

## Entities (ERD)

```
User ──< Vehicle
User ──< Appointment
User ──< Review
User ──< PartRequest
User ──< Notification
User ──< SalesInvoice (as Customer, and as Staff)

Vendor ──< Part
Vendor ──< PurchaseInvoice

PurchaseInvoice ──< PurchaseInvoiceItem >── Part
SalesInvoice    ──< SalesInvoiceItem    >── Part
SalesInvoice    ──> Vehicle (optional)
```

See `docs/erd.png` (to be added as a diagram export).

---

## Request Flow Example (Login)

1. `POST /api/auth/login` hits `AuthController.Login`
2. Controller calls `IAuthService.LoginAsync`
3. `AuthService` queries `IAppDbContext.Users` and verifies BCrypt hash
4. On success, calls `IJwtTokenService.GenerateToken`
5. Returns `AuthResponse { token, userId, fullName, email, role }`
6. Frontend stores token in `localStorage`, attaches via axios interceptor
