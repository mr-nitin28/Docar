# Docar

**Docar** is a multi-role healthcare appointment booking and clinic management platform built with **Laravel 13** and **PHP 8.3+**. It connects **Patients**, **Doctors**, and **Platform Admins** across discovery, multi-step slot booking, invoicing, clinical records, prescriptions, real-time-style polling chat, payout management, and homepage CMS controls.

---

## Core Features

### Patient Portal (`/dashboard`, `/patient/*`)
- **Doctor Discovery & Filtering**: Browse doctors by speciality, availability today, minimum years of practice, and consultation fee sorting.
- **6-Step Booking Wizard**: Choose services, consultation type (`clinic`, `video_call`, `audio_call`, `chat`, `home_visit`), clinic location, 30-minute available time slot (AJAX), patient details + attachments, and card checkout with printable invoices and QR booking codes.
- **Medical Records & Prescriptions**: Upload, edit, download, and manage medical records (`MR-*`), and inspect doctor-issued prescriptions (`PRX-*`).
- **Favourites, Reviews & Chat**: Save favourite doctors, submit post-visit ratings/reviews (after a completed appointment), and message doctors via AJAX-polling chat.

### Doctor Portal (`/doctor/*`)
- **Profile & Practice Management**: Manage profile details, memberships, education, practice experience, clinics (with galleries), weekly business hours, and speciality service pricing.
- **Appointment Workflow**: Accept or reject pending booking requests, manage upcoming/cancelled/completed appointments, toggle live availability, and mark visits completed.
- **Patient Workspace & Prescriptions**: View completed patients' histories, medical records, and issue multi-item prescriptions.
- **Earnings & Payouts**: Track invoiced earnings, manage bank account details, and submit withdrawal requests (`PR-*`).

### Admin Portal (`/agent/*`)
- **Analytics Dashboard**: Monitor total doctors, patients, appointments, paid revenue, 12-month revenue area chart, and 6-month appointment status trends (Morris.js).
- **Platform Operations**: Manage specialities (CRUD with image uploads), doctors, patients, appointments, reviews, and doctor payout requests (approve/cancel with notes).
- **Homepage CMS (`Manage Home`)**: Manage hero banner (464×606 crop via Intervention Image), reasons/services copy, "Book Us" images & accordion content, testimonials, and FAQs.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | PHP `^8.3`, Laravel Framework `^13.0` |
| **Authentication** | Dual session guards (`web` for Patients/Doctors via `users`, `admin` for Admins via `admins`), role middleware (`patient`, `doctor`, `admin`) |
| **Database** | MariaDB / MySQL (25 migrations across 21 tables; SQLite `:memory:` configured in `phpunit.xml` for tests) |
| **Frontend (App UI)** | Server-rendered Blade templates, Bootstrap 5, jQuery 3.7.1, Owl Carousel, Select2, AOS, Morris.js (`public/backend/` & `public/admin/`) |
| **Frontend Tooling** | Vite `^8.0`, Tailwind CSS `^3.1`, Alpine.js `^3.4`, Axios `^1.15` (used for Breeze scaffolding layouts) |
| **Image Processing** | `intervention/image ^4.0` (GD driver) |
| **Testing & Quality** | Pest `^4.6`, `pestphp/pest-plugin-laravel ^4.1`, Laravel Pint `^1.27`, Laravel Pail `^1.2.5` |

---

## Repository Structure

```text
├── app/
│   ├── Http/
│   │   ├── Controllers/         # Public, Auth, Admin/, Doctor/, Patient/ controllers
│   │   ├── Middleware/          # EnsureAdmin, EnsureDoctor, EnsurePatient
│   │   └── Requests/            # BookingRequest, ProfileUpdateRequest, Auth/LoginRequest
│   └── Models/                  # 23 Eloquent models (User, Admin, Appointment, Invoice, etc.)
├── bootstrap/                   # App & middleware registration, service providers
├── config/                      # Laravel framework configuration (dual auth guards, DB, storage)
├── database/
│   ├── factories/               # Model factories
│   ├── migrations/              # 25 schema migrations
│   └── seeders/                 # DatabaseSeeder & AdminSeeder
├── docs/                        # Product requirements (PRD.md) & MVP scope (MVP.md)
├── public/
│   ├── admin/                   # Admin panel Bootstrap/Morris assets
│   └── backend/                 # Public & portal Bootstrap/jQuery assets
├── resources/
│   ├── css/ & js/               # Vite entry points (Tailwind + Alpine)
│   └── views/                   # Blade views (frontend/, doctor/, patient/, admin/, auth/, layouts/)
├── routes/
│   ├── web.php                  # Public, patient, doctor, admin, and chat routes
│   ├── auth.php                 # Breeze & doctor registration/auth routes
│   └── console.php              # Artisan console commands
└── tests/                       # Pest Feature & Unit test suites
```

---

## Local Setup

### Prerequisites
- PHP `>= 8.3` with GD, PDO MySQL/MariaDB, and mbstring extensions
- Composer `>= 2.x`
- Node.js `>= 20.x` & npm
- MySQL `8.0+` or MariaDB `10.4+`

### Installation

```bash
# 1. Install PHP and Node dependencies
composer install
npm install --ignore-scripts

# 2. Configure environment
cp .env.example .env
php artisan key:generate

# 3. Update .env with your database credentials, then run migrations & seeders
php artisan migrate --seed

# 4. Link public storage (required for uploaded photos, clinics, and CMS images)
php artisan storage:link

# 5. Build Vite assets
npm run build
```

Or run the bundled setup script after configuring `.env`:

```bash
composer run setup
```

### Development Server

Starts the Laravel dev server, queue listener, and Vite dev server concurrently:

```bash
composer run dev
```

### Testing & Code Style

```bash
# Run Pest test suite
composer run test

# Format PHP code with Laravel Pint
./vendor/bin/pint
```

---

## Authentication & Portals

- **Patient Registration / Login**: `/register` and `/login` (`web` guard, `role = patient`)
- **Doctor Registration / Login**: `/doctor/register` and `/login` (`web` guard, `role = doctor`)
- **Admin Portal Login**: `/agent/login` → `/agent/dashboard` (`admin` guard; see [AdminSeeder](database/seeders/AdminSeeder.php) for the seeded dev account and change credentials before deployment)

---

## Documentation

- [Product Requirements Document](docs/PRD.md)
- [MVP Scope & Feature Matrix](docs/MVP.md)
- [Engineering & Security Boundaries](CLAUDE.md)

---

## License

Licensed under the [MIT License](https://opensource.org/licenses/MIT).
