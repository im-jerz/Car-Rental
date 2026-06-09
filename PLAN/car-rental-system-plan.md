# Car Rental System — Comprehensive Business Plan

## 1. Business Overview

### 1.1 Mission
Magbigay ng seamless, reliable, at affordable na car rental experience para sa parehong **short-term** at **long-term** na pangangailangan ng customer — from leisure trips to business travel.

### 1.2 Target Market
- **Tourists** (local at foreign) na nangangailangan ng temporary vehicle
- **Professionals** na nangangailangan ng car habang nasa business trip
- **Locals** na ang sasakyan ay nasa repair shop
- **Students** at **groups** para sa field trips o events
- **Corporate accounts** (companies na nagrerent ng fleet para sa employees)

### 1.3 Revenue Streams
| Stream | Description |
|---|---|
| Daily Rental Fee | Base charge per day depende sa car class |
| Late Return Fee | Penalty kapag na-late ang return |
| Insurance Premium | Optional comprehensive insurance add-on |
| Delivery/Pickup Fee | Charge for delivering/picking up the car |
| GPS/Child Seat Add-on | Extra accessories |
| Damage/Sanitation Fee | One-time charge kung may issues |

---

## 2. User Roles & Permissions

### 2.1 Customer (End User)
- Mag-register, mag-login, mag-manage ng profile
- Mag-browse ng available cars
- Mag-book (instant o request-based)
- Magbayad online
- Mag-upload ng requirements (license, ID)
- Mag-request ng extension
- Mag-rate at mag-review
- Mag-file ng support ticket / report issue

### 2.2 Admin (System Administrator)
- Full access sa lahat ng modules
- Manage users (customers, staff, other admins)
- View system logs at audit trail
- Manage system settings, payment gateways, integrations
- Generate reports (financial, operational)

### 2.3 Staff / Agent
- Manage car inventory (add/edit/delete cars)
- Approve/reject bookings
- Mark cars as available, rented, under maintenance
- Process walk-in rentals
- Process car returns at inspections
- Manage pick-up/delivery schedules

### 2.4 Owner / Fleet Manager
- View analytics at performance reports
- Manage pricing at discounts
- Manage branch locations
- Manage insurance providers
- View revenue breakdown

### 2.5 Mechanic / Maintenance Team
- View scheduled maintenance
- Log repair records
- Mark car status (in-service, under-repair, condemned)

---

## 3. Core Modules / Features

### 3.1 Authentication & User Management
- Registration (email/phone + verification)
- Profile Management (personal info, address, license, valid ID upload)
- Role-Based Access Control
- Password Reset / Account Recovery

### 3.2 Car & Inventory Management
- Car CRUD (brand, model, year, plate number, color, fuel type, transmission, seats, doors)
- Car Images (multiple uploads)
- Car Categories / Classes (Economy, Sedan, SUV, Van, Luxury, Pickup)
- Car Status Tracking (Available, Rented, Reserved, Maintenance, Retired)
- Mileage / Odometer Tracking
- Maintenance Scheduling
- Branch Assignment
- Documents Storage (OR/CR, insurance papers, LTO registration)

### 3.3 Booking & Reservation Engine
- Search & Filter (location, date range, car type, price range, transmission)
- Real-Time Availability Calendar
- Booking Flow: Select car → Choose add-ons → Review pricing → Upload requirements → Confirm → Payment
- Instant Booking vs Request Booking (need admin approval)
- Booking Statuses: Pending, Approved, Active (rented), Completed, Cancelled, No-Show
- Contract Generation (auto-generate rental agreement)
- Digital Check-in / Check-out
- Extension Request Handling

### 3.4 Payment & Billing
- Payment Gateway Integration (online payment methods)
- Partial Payment / Deposit (e.g., 50% reservation fee)
- Full Payment upon pickup
- Refund Processing (for cancellations)
- Invoice Generation
- Security Deposit (hold amount, release upon return)
- Promo Codes & Discounts
- Loyalty Points (earn points per rental)

### 3.5 Customer Support & Notifications
- In-App Notifications
- SMS Notifications
- Email Notifications
- Live Chat (customer ↔ support agent)
- FAQ Section
- Support Ticket System
- 24hr Hotline Display

### 3.6 Fleet Operations & Logistics
- Vehicle Pickup / Delivery Scheduling
- Route Planning (for deliveries)
- Fuel Policy (full-to-full, full-to-empty, etc.)
- Car Inspection Checklist (pre-rental & post-rental with photo evidence)
- Damage Report & Incident Logging

### 3.7 Reports & Analytics
- Dashboard (total revenue, active bookings, fleet utilization rate)
- Revenue Reports (daily, weekly, monthly, yearly)
- Booking Reports (most booked cars, peak seasons)
- Fleet Utilization Reports
- Customer Insights (top customers, retention rate)
- Maintenance Cost Reports
- Export (CSV, Excel, PDF)

### 3.8 Reviews & Ratings
- Rate the car (1–5 stars)
- Rate the service
- Text review with photo upload
- Moderate reviews (admin approval)

---

## 4. Data Entities & Relationships

```
Users — personal info, contact details, credentials, uploaded documents, role

Cars — basic specs, category, branch assignment, status, pricing, documents

Categories — car classes (Economy, SUV, Luxury, etc.)

Branches — name, address, contact info, operating hours, location data

Bookings — user, car, branch, dates, times, status, amounts, contract

BookingAddons — extra items linked to a booking (GPS, child seat, insurance, driver)

Payments — booking reference, amount, method, status, timestamps

MaintenanceLogs — car, type, description, cost, odometer, mechanic, dates

Inspections — linked to booking, pre/post type, checklist, photos, notes, damages

Reviews — booking, user, car, rating, comment, photos, moderation status

Notifications — user, type, message, read status, timestamp
```

---

## 5. System Flow Overview

```
[Customer]                   [System]                    [Staff/Admin]
    │                           │                           │
    ├─ Browses cars ───────────►│                           │
    │                           ├─ Shows available cars ───►│
    │◄─ List of cars ──────────┤                           │
    │                           │                           │
    ├─ Selects car + dates ───►│                           │
    │                           ├─ Checks availability ────►│
    │◄─ Price + add-ons ───────┤                           │
    │                           │                           │
    ├─ Uploads requirements ──►│                           │
    ├─ Confirms booking ──────►│                           │
    │                           ├─ Creates booking ───────►│
    │                           │   (Pending / Confirmed)   │
    │                           │                           │
    ├─ Pays deposit ──────────►│                           │
    │                           ├─ Verifies payment ──────►│
    │◄─ Receipt ───────────────┤                           │
    │                           │                           │
    │                           │◄─ Approves booking ──────┤
    │◄─ Approved ──────────────┤                           │
    │                           │                           │
    │                           │     [PICKUP DAY]          │
    │                           │                           │
    ├─ Arrives at branch ─────►│                           │
    │                           ├─ Pre-rental inspection ──►│
    │◄─ Signs contract ────────┤                           │
    ├─ Receives car keys ─────►│                           │
    │                           ├─ Marks car "Rented" ────►│
    │                           │                           │
    │                           │     [RENTAL PERIOD]       │
    │                           │                           │
    │                           │     [RETURN DAY]          │
    │                           │                           │
    ├─ Returns car ───────────►│                           │
    │                           ├─ Post-rental inspection ─►│
    │                           ├─ Checks for damages ─────►│
    │                           ├─ Computes penalties ─────►│
    │                           ├─ Settles payment ────────►│
    │◄─ Final invoice ─────────┤                           │
    │◄─ Deposit refund ────────┤                           │
    │                           ├─ Marks booking "Done" ───►│
    │                           │                           │
    ├─ Leaves review ─────────►│                           │
    │                           ├─ Moderates review ──────►│
    └───────────────────────────┴───────────────────────────┘
```

---

## 6. Key Business Processes (Flows)

### 6.1 Booking Flow
```
Customer browses cars
        │
        ▼
Selects car + dates
        │
        ▼
Reviews pricing + add-ons
        │
        ▼
Uploads requirements (license, ID)
        │
        ▼
Confirms booking
        │
        ├── Instant Booking ───► Confirmed
        │                           │
        └── Request Booking ───► Pending
                                    │
                              Admin approves/rejects
                                    │
                              Customer notified
                                    │
                              Car marked Reserved
        │
        ▼
Customer pays deposit/full amount
        │
        ▼
[Pickup Day]
        │
        ▼
Pre-rental inspection (both sign checklist)
        │
        ▼
Car released to customer
        │
        ▼
[Rental Period]
        │
        ▼
[Return Day]
        │
        ▼
Post-rental inspection
        │
        ▼
Payment settlement (remaining + penalties)
        │
        ▼
Deposit refunded (minus deductions)
        │
        ▼
Booking Completed → Review/Feedback
```

### 6.2 Maintenance Flow
```
Mileage threshold reached
        OR
Scheduled date arrived
        │
        ▼
Car marked "Under Maintenance"
        │
        ▼
Mechanic assigned
        │
        ▼
Inspection / Repair done
        │
        ▼
Maintenance record logged
        │
        ▼
Car marked "Available"
```

### 6.3 Payment Settlement Flow
```
Customer books
        │
        ▼
Total = (days × daily_rate) + add-ons
        │
        ▼
Customer pays deposit (e.g., 50%)
        │
        ▼
Remaining balance due upon pickup
        │
        ▼
[Upon return:]
        │
        ▼
Compute penalties (late, damage, fuel)
        │
        ▼
Deduct from deposit if any
        │
        ▼
Refund remaining deposit
        │
        ▼
Generate final invoice
```

### 6.4 Cancellation Flow
```
Customer requests cancellation
        │
        ├── Before pickup w/ sufficient notice
        │       └── Partial refund (minus processing fee)
        │
        ├── Before pickup w/ short notice
        │       └── No refund / forfeit deposit
        │
        └── No-show on pickup day
                └── Booking auto-cancelled, deposit forfeited
```

### 6.5 Extension Flow
```
Customer requests extension
        │
        ▼
Check car availability for extended dates
        │
        ├── Available
        │       └── Approve extension, charge additional fee
        │
        └── Not available (car already booked by another)
                └── Deny extension, customer must return on time
```

---

## 7. UI/UX Design Considerations

### 7.1 Customer App
- Minimalist, modern design
- Quick booking widget sa homepage (location, dates, search)
- Car listing with card view (image, price, name, availability)
- Car detail page with gallery, specs, reviews
- Booking calendar — visual kung aling dates booked na
- Easy checkout — progress bar, minimal steps
- User dashboard — my bookings, history, profile, documents
- Push notifications

### 7.2 Admin Dashboard
- Sidebar navigation (collapsible)
- Data tables with search, sort, filter, export
- Action buttons inline (approve, reject, mark complete)
- Calendar view for bookings
- Role-based views

### 7.3 Responsive Design
- All pages optimized for mobile (most users book via phone)
- Touch-friendly buttons and inputs
- Image optimization for fast loading

---

## 8. Development Phases

### Phase 1: Foundation
- Project setup at repository initialization
- Database schema design
- User registration at login module
- Profile management
- Basic role-based access
- Admin panel layout

### Phase 2: Core Booking System
- Car inventory management (admin)
- Car listing at search (customer)
- Car detail page
- Booking engine (create, manage, cancel)
- Booking approval workflow
- Availability calendar
- Email at SMS notifications

### Phase 3: Payments & Contracts
- Payment gateway integration
- Deposit / partial payment flow
- Full payment flow
- Refund processing
- Contract at invoice generation
- Promo code engine

### Phase 4: Operations & Logistics
- Car inspection module (checklist + photos)
- Pickup/delivery scheduling
- Maintenance scheduling at logging
- Damage/incident reporting
- Fleet utilization dashboard

### Phase 5: Advanced Features
- Review at rating system
- Live chat support
- Analytics dashboard
- Reports export
- Loyalty points / rewards

### Phase 6: Mobile App & Polish
- Mobile app for customers
- Push notifications
- Performance optimization
- Security audit at testing
- Bug fixing at QA

---

## 9. Non-Functional Requirements

### 9.1 Security
- Encrypted data transmission
- Protection against common web vulnerabilities
- Password security
- File upload validation (type, size)
- Regular automated backups
- Audit logging (who did what, when)

### 9.2 Performance
- Fast page load times
- Image optimization
- Database indexing for fast queries
- Caching for frequently accessed data
- Ability to scale horizontally

### 9.3 Scalability
- Modular architecture
- Background job processing for heavy tasks
- Static file serving optimization

### 9.4 Compliance
- Data Privacy Act (RA 10173) — user consent, data retention policy
- BSP guidelines for payment processing
- Proper logging of financial transactions
- Terms of Service at Privacy Policy pages

---

## 10. Marketing & Business Growth

- **Referral program** — discount for referring a friend
- **Seasonal promos** — summer sale, holiday discounts
- **Long-term rental discount** — 7+ days, 30+ days
- **Corporate accounts** — special rates, monthly billing, dedicated manager
- **Partnerships** — hotels, airlines, travel agencies
- **Email marketing** — abandoned booking reminders, post-rental follow-up

---

## 11. Risk Management

| Risk | Mitigation |
|---|---|
| No-show customer | Charge cancellation fee; hold deposit |
| Car accident / damage | Require insurance; clear damage policy; deposit |
| Car theft | GPS tracker on all units; comprehensive insurance |
| Payment fraud | Verification for large transactions |
| System downtime | Auto-failover; backup infrastructure |
| Natural disaster | Off-site backup |
| Customer dispute | Photo evidence on inspection; clear terms signed |

---

## 12. Success Metrics (KPIs)

- **Monthly Active Users** — number of users na nag-book
- **Booking Conversion Rate** — % of visitors who completed booking
- **Average Order Value** — average amount per booking
- **Fleet Utilization Rate** — % of cars rented out at any time
- **Customer Acquisition Cost** — cost to acquire one customer
- **Customer Lifetime Value** — total revenue per customer
- **Net Promoter Score** — customer satisfaction
- **Repeat Booking Rate** — % of customers who book again
- **Churn Rate** — % of customers who don't return

---

## 13. Glossary

| Term | Definition |
|---|---|
| RBAC | Role-Based Access Control |
| OR/CR | Official Receipt / Certificate of Registration |
| DL | Driver's License |
| LTO | Land Transportation Office |
| Utilization Rate | Percentage of time a car is rented out |
| Deposit | Security hold amount (refundable) |

---

## 14. Next Steps

1. **Prioritize** — Alin sa modules ang MVP?
2. **Wireframe / Mockup** — Gumawa muna ng visual design
3. **Project Setup** — Initialize repository at database
4. **Sprint Planning** — Breakdown ng Phase 1 into tasks
5. **Develop MVP** — Focus sa core booking + payment flow
6. **Launch Soft Beta** — Test with 10–20 real users
7. **Iterate** — Ayon sa feedback

---

*Document version 2.0 — Comprehensive Car Rental System Plan (Broad)*
