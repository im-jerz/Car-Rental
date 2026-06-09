# Car Rental System — Technical Architecture Plan (MERN Stack)

## 1. Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript + Vite + Tailwind CSS |
| Backend | Node.js + Express + TypeScript |
| Database | MongoDB (Mongoose ODM) |
| Auth | JWT (access + refresh tokens) + bcrypt |
| File Upload | Multer → Cloudinary (or local) |
| Payments | Stripe / PayMongo / GCash (webhook-based) |
| Real-time | Socket.io (live chat, notifications) |
| State Management | Zustand or Redux Toolkit |
| Form Handling | React Hook Form + Zod validation |
| UI Library | Shadcn/ui or Material UI |
| Deployment | Docker + VPS (DigitalOcean / AWS EC2) |
| CI/CD | GitHub Actions |

---

## 2. Monorepo Structure

```
car-rental/
├── server/                 # Express API
│   ├── src/
│   │   ├── config/         # DB, env, passport config
│   │   ├── models/         # Mongoose schemas
│   │   ├── routes/         # Express routers
│   │   ├── controllers/    # Route handlers
│   │   ├── middleware/     # Auth, validation, error handler
│   │   ├── services/       # Business logic layer
│   │   ├── utils/          # Helpers, email, sms
│   │   └── types/          # TypeScript interfaces
│   ├── uploads/
│   ├── package.json
│   └── tsconfig.json
├── client/                 # React SPA
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Route pages
│   │   ├── hooks/          # Custom hooks
│   │   ├── services/       # API client (axios)
│   │   ├── store/          # Zustand/Redux stores
│   │   ├── utils/          # Formatters, validators
│   │   └── types/          # TypeScript types
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
├── docker/
├── .github/workflows/
├── .env.example
└── README.md
```

---

## 3. MongoDB Collections (Mongoose Schemas)

| Collection | Key Fields |
|---|---|
| users | name, email, phone, password, role, license, idUpload, status |
| cars | brand, model, year, plateNo, color, fuelType, transmission, seats, status, category, branch, images, rate, documents |
| categories | name, description, dailyRateMultiplier |
| branches | name, address, contact, hours, coordinates |
| bookings | user, car, branch, pickupDate, returnDate, status, totalAmount, deposit, addons, contract |
| bookingAddons | bookingId, type (GPS/childSeat/insurance/driver), fee |
| payments | bookingId, amount, method, status, reference, timestamps |
| inspections | bookingId, type (pre/post), checklist[], photos[], notes, damages |
| maintenanceLogs | car, type, description, cost, odometer, mechanic, dates |
| reviews | booking, user, car, rating, comment, photos, moderated |
| notifications | user, type, message, read, createdAt |
| auditLogs | admin, action, target, details, timestamp |

---

## 4. API Routes

### Auth
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/refresh
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
```

### Users
```
GET    /api/users/me
PATCH  /api/users/me
POST   /api/users/me/documents
GET    /api/admin/users
PATCH  /api/admin/users/:id
```

### Cars
```
GET    /api/cars?category=&status=&dates=&branch=
GET    /api/cars/:id
POST   /api/admin/cars
PATCH  /api/admin/cars/:id
DELETE /api/admin/cars/:id
POST   /api/admin/cars/:id/images
```

### Bookings
```
POST   /api/bookings
GET    /api/bookings/me
GET    /api/bookings/:id
PATCH  /api/admin/bookings/:id/status
POST   /api/bookings/:id/extend
POST   /api/bookings/:id/cancel
```

### Payments
```
POST   /api/payments/create-intent
POST   /api/payments/webhook
GET    /api/payments/:bookingId
```

### Inspections
```
POST   /api/admin/inspections
GET    /api/admin/inspections/:bookingId
```

### Maintenance
```
GET    /api/admin/maintenance
POST   /api/admin/maintenance
PATCH  /api/admin/maintenance/:id
```

### Reviews
```
POST   /api/reviews
GET    /api/cars/:id/reviews
PATCH  /api/admin/reviews/:id/moderate
```

### Notifications
```
GET    /api/notifications
PATCH  /api/notifications/:id/read
```

### Dashboard
```
GET    /api/admin/dashboard/stats
GET    /api/admin/dashboard/revenue
GET    /api/admin/dashboard/utilization
```

---

## 5. Frontend Routes

| Route | Description | Access |
|---|---|---|
| `/` | Landing page + search widget | Public |
| `/cars` | Car listing (filters: category, dates, price) | Public |
| `/cars/:id` | Car detail + booking form | Public |
| `/login` | Login page | Guest |
| `/register` | Registration page | Guest |
| `/forgot-password` | Password reset | Guest |
| `/account` | Customer dashboard | Customer |
| `/account/bookings` | My bookings | Customer |
| `/account/bookings/:id` | Booking detail | Customer |
| `/account/profile` | Profile & documents | Customer |
| `/account/reviews` | My reviews | Customer |
| `/admin` | Admin dashboard | Admin |
| `/admin/cars` | Car inventory | Admin |
| `/admin/bookings` | Manage bookings | Admin |
| `/admin/users` | User management | Admin |
| `/admin/categories` | Car categories | Admin |
| `/admin/branches` | Branch management | Admin |
| `/admin/maintenance` | Maintenance logs | Admin/Mechanic |
| `/admin/reports` | Reports & analytics | Admin/Owner |
| `/admin/settings` | System settings | Admin |

---

## 6. React Component Tree

```
App
├── PublicLayout
│   ├── Navbar
│   ├── Footer
│   └── <Outlet>
├── AuthLayout
│   └── AuthForm (login/register)
├── AccountLayout
│   ├── Sidebar
│   ├── MobileNav
│   └── <Outlet>
├── AdminLayout
│   ├── AdminSidebar (collapsible)
│   ├── AdminHeader
│   └── <Outlet>

Shared Components
├── CarCard
├── CarGallery
├── BookingCalendar
├── PriceSummary
├── FileUpload (drag & drop)
├── DataTable (sortable, filterable)
├── StatusBadge
├── ConfirmDialog
└── LoadingSkeleton
```

---

## 7. Auth Flow

```
Register → Verify email → Login
  → Access token (15min) + Refresh token (7d)
  → Axios interceptor catches 401 → silent refresh
  → Role-based route guards (ProtectedRoute component)
  → Admin routes check role === 'admin'
```

---

## 8. Payment Flow (Stripe / PayMongo)

```
Customer books → Server creates payment intent
  → Client confirms payment → Webhook confirms
  → Booking status = confirmed
  → Deposit held on card
  → On return: capture remaining or refund deposit
```

---

## 9. Deployment Strategy

- **Dockerize** both client & server with multi-stage builds
- **Nginx** reverse proxy with SSL termination
- **MongoDB Atlas** for managed database
- **CI/CD:** GitHub Actions → build → push to registry → deploy via SSH
- **Process Manager:** PM2 or Docker Compose on VPS
- **Environment:** `.env` per stage (dev / staging / production)
- **Backups:** Daily mongodump + off-site storage
