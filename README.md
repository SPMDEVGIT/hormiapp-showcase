# HormiApp 🐜

> Multi-tenant SaaS platform for appointment scheduling and business management.  
> **Live at [hormiapp.com](https://www.hormiapp.com)**

---

## What is HormiApp?

HormiApp lets local service businesses (barbershops, spas, salons) manage their entire operation digitally — appointments, staff, clients, schedules, and metrics — while giving their customers a clean public booking experience.

Built and shipped independently, end-to-end.

---

## Architecture
```
Next.js 16 (App Router) + TypeScript
        ↓
Firebase (Firestore · Auth · Cloud Functions v2 · Storage)
        ↓
Vercel (automatic deploy from master branch)
```

**Multi-tenant:** each business is an isolated tenant with its own data, users, and license.  
**Two environments:** `hormiapp-dev` / `hormiapp-prod` — feature branches deploy to preview, master deploys to production.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| State | TanStack Query v5, Zustand v5 |
| Backend | Firebase Cloud Functions v2 (Node.js, TypeScript) |
| Database | Firestore (real-time, offline persistence) |
| Auth | Firebase Auth + custom JWT claims |
| Integrations | Twilio (WhatsApp), Google Maps API |
| Deploy | Vercel (frontend) + Firebase (functions, rules) |
| Forms | Formik + Yup |

---

## Key Features

### 🔐 Role-based access system
Four roles with custom Firebase JWT claims: `superadmin`, `admin`, `worker`, `client` — plus guest booking (no account required). Single-session enforcement per device for admin and worker roles.

### 📅 Real-time booking engine
Atomic appointment validation: checks active license, professional availability, working hours, blocked dates, and slot conflicts in a single Firestore transaction. Supports authenticated users and guests.

### 📲 WhatsApp reminders
Scheduled Cloud Function runs every 30 minutes, detects upcoming appointments, and sends reminders via Twilio with approved templates. Per-tenant credit quota with live counter in the dashboard.

### 🧑‍💼 Admin panel
- Interactive calendar (day / week / month views)
- Manual appointment creation
- Client management with history
- Metrics dashboard
- Exportable reports (CSV / XLSX)
- Service and professional management with working hours editor

### 👷 Worker panel
- Personal agenda and calendar
- Working hours and date blocks (full day or time range)
- Private notes per appointment
- Direct scheduling link (shareable)

### 👤 Client panel
- Appointment history with filters
- Favorites
- Post-appointment reviews
- Add to calendar (.ics)

### 🛡️ Superadmin panel
- Platform-wide metrics and alerts
- Tenant management with detailed view
- License and plan configuration
- Audit logs

### 🎨 Custom design system
Built from scratch: `CalendarPicker` (Apple HIG-inspired), `TimePicker`, animated ant loader (`AntLoader`), skeleton screens, empty state illustrations, and a full component library.

### 🔍 Technical SEO
Dynamic metadata per establishment, XML sitemap (revalidates every hour), robots.txt, Open Graph image generated at the Edge (1200×630), and JSON-LD `LocalBusiness` structured data.

---

## Cloud Functions

| Function | Trigger | Description |
|---|---|---|
| `createAppointment` | HTTPS Callable | Full atomic booking validation |
| `setUserRole` | HTTPS Callable | Role management (superadmin only) |
| `sendAppointmentReminders` | Scheduled (30 min) | WhatsApp reminders via Twilio |
| `checkUncompletedAppointments` | Scheduled (daily) | Detects and logs missed appointments |
| `claimGuestAppointments` | HTTPS Callable | Links guest bookings to new accounts |
| `onUserCreate / onUserUpdate` | Firestore Trigger | Syncs custom JWT claims |

---

## Project Structure (simplified)
```
hormiapp/
├── app/                  # Next.js App Router pages
│   ├── (auth)/           # Login, register, forgot password
│   ├── (dashboard)/      # Admin, worker, client panels
│   ├── superadmin/       # Platform management
│   ├── book/[id]/        # Public booking flow
│   └── establishment/    # Public establishment pages
├── components/           # UI components and design system
├── hooks/queries/        # TanStack Query hooks
├── stores/               # Zustand stores
├── lib/                  # Firebase config, utilities, theme
├── firebase/functions/   # Cloud Functions (TypeScript)
└── types/                # Shared TypeScript types
```

---

## Status

✅ Live in production at [hormiapp.com](https://www.hormiapp.com)  
✅ Real tenants and users  
🔄 Actively developed — email notifications and PWA support coming next

---

*Built by [Sebastian Pinzon](mailto:spinzonmm@gmail.com)*
