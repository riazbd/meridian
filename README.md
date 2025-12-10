# Meridian Unison - Operations Platform for Student Visa Consultancies

A comprehensive Laravel 11 monolith designed as the ultimate operational backbone for multi-branch student visa consultancies in Bangladesh.

## Overview

Meridian Unison solves the fragmented tool landscape that student visa consultancies currently face by providing an all-in-one platform integrating:

- **Lead & Student Management** - Complete journey tracking from prospect to alumni
- **Visitor Scheduling & Check-ins** - Advanced appointment and on-site management
- **Financial Management** - Invoicing, payments, commissions, VAT/tax compliance
- **HR Management** - Recruitment, attendance, leave, payroll, performance reviews
- **Document Management** - Version control, approval workflows, automated checklists
- **Task & Project Management** - Stewardship pods for collaborative responsibility
- **Communication & Notifications** - Unified messaging, email, SMS, in-app notifications
- **Analytics & Reporting** - Real-time dashboards, pre-built reports, custom report builder
- **Student Portal** - Document uploads, payments, application tracking, messaging

## Key Differentiators

### 1. Stewardship-First Architecture
Every entity (Lead, Student, Invoice, Task) has a **Pod** of stewards instead of single assignment. This eliminates information silos and enables collaborative responsibility.

### 2. Unbreakable Journey Chain
**Prospect** → **Lead** → **Visitor** → **Student** → **Alumni**

Every transition is an audited, ceremonial event with automatic workflow triggers.

### 3. True Monolithic Independence
- Built-in SMTP relay with configurable provider settings
- SMS provider abstraction layer (BulkSMSBD, SSL Wireless, etc.)
- Payment gateway plugin system (bKash, Nagad, SSLCommerz, Stripe, PayPal)
- Social media webhook receiver with field mapper

### 4. Bangladeshi Context Awareness
- Multi-currency support (BDT, USD, GBP, AUD, CAD)
- Mobile-first payment integration (bKash/Nagad)
- VAT/Tax compliance for Bangladesh
- Festival bonuses, provident fund management
- Commission tracking for regulatory compliance

## Technology Stack

- **Framework**: Laravel 11
- **Frontend**: Blade templates, Livewire components, Alpine.js
- **Styling**: Tailwind CSS
- **Database**: MySQL 8+
- **Queue System**: Laravel Queues
- **Cache**: Redis (optional)
- **File Storage**: Laravel Storage with S3 support
- **Authentication**: Laravel Sanctum (API) + Session-based

## Project Structure

```
/home/engine/project/
├── SPEC1.md              # Architecture & Database Design
├── SPEC2.md              # Finance & HRM Systems
├── SPEC3.md              # Notifications, Audit, Reporting
├── SPEC4.md              # Student Portal
├── app/
│   ├── Models/           # Eloquent models
│   ├── Services/         # Business logic services
│   ├── Repositories/     # Data access layer
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Requests/
│   │   └── Resources/
│   ├── Events/           # Domain events
│   ├── Jobs/             # Queued jobs
│   ├── Policies/         # Authorization policies
│   └── Exceptions/
├── database/
│   ├── migrations/       # Database schema
│   ├── factories/        # Model factories
│   └── seeders/          # Database seeders
├── resources/
│   ├── views/           # Blade templates
│   ├── js/              # Alpine.js & JavaScript
│   └── css/             # Tailwind CSS
├── routes/
│   ├── web.php          # Web routes
│   ├── api.php          # API routes
│   └── channels.php     # Broadcasting channels
├── config/              # Configuration files
├── storage/             # Logs, cache, uploads
├── public/              # Web root
├── tests/               # Unit & feature tests
└── vendor/              # Composer dependencies
```

## Installation & Setup

### Prerequisites
- PHP 8.3+
- Composer 2.7+
- MySQL 8+
- Node.js (for asset compilation)

### Initial Setup

```bash
# Clone the repository (already done)
cd /home/engine/project

# Install dependencies
composer install

# Install frontend dependencies
npm install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Create database and run migrations
php artisan migrate

# Build frontend assets
npm run build
```

### Development Server

```bash
# Start PHP artisan server
php artisan serve

# In another terminal, compile assets with hot reload
npm run dev
```

Visit `http://localhost:8000` in your browser.

## Database Architecture

The system is built on a multi-tenant structure:

```
System (Super Admin manages)
└── Agency (Agency Owner's domain)
    ├── Branch 1 (Dhaka)
    │   ├── Employees
    │   ├── Leads/Visitors/Students
    │   └── Financials
    ├── Branch 2 (Chittagong)
    └── Branch 3 (Sylhet)
```

### Core Entities

**Organizational:**
- `agencies` - Multi-tenant organizations
- `branches` - Office locations within agencies
- `users` - Employees and staff members

**Client Journey:**
- `prospects` - Anonymous website visitors
- `leads` - Captured contacts
- `visitors` - Scheduled appointments
- `students` - Enrolled clients
- `student_contacts` - Family members/guardians

**Academic & Services:**
- `countries` - Study destination countries
- `universities` - Educational institutions
- `courses` - University courses
- `services` - Services offered by agency

**Operations:**
- `stewardships` - Pod membership (polymorphic)
- `activities` - Audit trail and timeline
- `comments` - Internal discourse
- `documents` - File management with versioning
- `tasks` - Work items with stewardship
- `communications` - Email, SMS, calls, meetings log

**Finance:**
- `invoices` - Service billing
- `payments` - Payment records
- `expenses` - Operational expenses
- `commissions` - Counselor commissions
- `journal_entries` - Accounting entries
- `accounts` - Chart of accounts

**HR:**
- `attendance` - Employee attendance records
- `leave_requests` - Time-off management
- `payslips` - Salary processing
- `performance_reviews` - Performance management

**Settings & Configuration:**
- `settings` - Key-value configuration
- `custom_fields` - Dynamic entity fields
- `notification_preferences` - User notification settings

## Key Features Implementation

### 1. Stewardship Pod System
- Polymorphic relationship pattern
- Role-based permissions within pods
- Automatic pod creation for entity lifecycles
- Calculated metrics (workload, collaboration index)

### 2. Activity & Audit Logging
- Immutable activity log for compliance
- Who-did-what-when tracking
- Old/new value tracking for updates
- Security monitoring dashboard

### 3. Multi-Currency Finance
- Currency conversion with real-time rates
- Bangladesh VAT (15%) management
- Revenue recognition (cash, accrual, milestone-based)
- Commission calculations with tiers
- Bank reconciliation

### 4. Workflow Automation
- Event-driven triggers
- Automatic status transitions
- Document checklist management
- Milestone-based revenue recognition
- Notification cascading

### 5. Student Portal
- Personal dashboard with progress tracking
- Document upload with approval workflow
- Payment processing (bKash, SSLCommerz, bank transfer)
- University application status tracking
- Messaging with pod members
- Resource library and FAQs

## Testing

Run the test suite:

```bash
# All tests
php artisan test

# Specific test file
php artisan test tests/Feature/LeadManagementTest.php

# With coverage
php artisan test --coverage
```

## Deployment

For production deployment, refer to Laravel documentation:
- Configure `.env` for production
- Set `APP_ENV=production` and `APP_DEBUG=false`
- Run migrations with `php artisan migrate --force`
- Optimize with `php artisan optimize`
- Set up supervisor for queue workers
- Configure caching and session drivers

## Documentation

Complete specifications are provided in:
- **SPEC1.md** - System architecture, database design, stewardship engine
- **SPEC2.md** - Financial systems and HRM module
- **SPEC3.md** - Notifications, audit trails, analytics, dashboards
- **SPEC4.md** - Student portal and user-facing features

## Development Standards

- **Code Style**: PSR-12 (enforced with Pint)
- **Testing**: PHPUnit for unit & feature tests
- **Linting**: Laravel Pint
- **Type Checking**: PHPStan
- **Documentation**: Comprehensive inline comments for complex logic

## Support & Contributions

For questions or contributions:
1. Review the relevant specification file
2. Follow the service-repository pattern
3. Write tests for new features
4. Create meaningful commit messages
5. Submit pull requests for review

## License

Proprietary - All rights reserved

---

**Project Status**: Initialization phase
**Last Updated**: December 10, 2024
**Version**: 0.1.0
