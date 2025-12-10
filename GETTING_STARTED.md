# Getting Started - Meridian Unison Development Guide

## Quick Start

You now have a fully initialized Laravel 11 project ready for development. Follow these steps to begin:

### 1. Project Overview

**What is Meridian Unison?**
An all-in-one operations platform for student visa consultancies in Bangladesh. Read `README.md` for full overview.

**What are the SPEC files?**
- **SPEC1.md** - System architecture, database design, stewardship pods
- **SPEC2.md** - Financial systems (invoicing, commissions, VAT) and HR module
- **SPEC3.md** - Notifications, audit trails, analytics, reporting
- **SPEC4.md** - Student portal features and user-facing interfaces

### 2. Environment Setup

```bash
# Navigate to project
cd /home/engine/project

# Install dependencies (if not already installed)
composer install
npm install

# Set up environment file
cp .env.example .env
php artisan key:generate

# Create SQLite database (for development)
touch database/database.sqlite

# Run migrations
php artisan migrate

# Build frontend assets
npm run build
# Or for development with hot reload:
npm run dev
```

### 3. Start Development Server

```bash
# Terminal 1: PHP artisan server
php artisan serve
# Runs at http://localhost:8000

# Terminal 2: Frontend assets (if you made `npm run dev` above)
npm run dev

# Terminal 3: Queue worker (if working with jobs)
php artisan queue:work
```

### 4. Project Structure for Development

```
app/
├── Models/                 # Database models (start here!)
│   ├── Agency.php
│   ├── Branch.php
│   ├── User.php
│   ├── Lead.php
│   ├── Visitor.php
│   ├── Student.php
│   └── ... (other models)
├── Services/               # Business logic
│   ├── LeadService.php
│   ├── StudentService.php
│   └── ... (other services)
├── Repositories/           # Data access layer
│   ├── LeadRepository.php
│   └── ... (other repositories)
├── Http/Controllers/       # Controllers
├── Policies/               # Authorization policies
├── Events/                 # Domain events
└── Jobs/                   # Queued jobs

database/
├── migrations/             # Database schema (create here!)
│   ├── 2024_12_10_000000_create_agencies_table.php
│   ├── 2024_12_10_000001_create_branches_table.php
│   └── ... (other migrations)
├── factories/              # Test data generators
└── seeders/                # Database seeders

resources/
├── views/                  # Blade templates
│   ├── layouts/
│   └── components/
├── js/                     # Alpine.js & JavaScript
└── css/                    # Tailwind CSS

routes/
├── web.php                 # Web routes
└── api.php                 # API routes

tests/
├── Feature/                # Feature tests
└── Unit/                   # Unit tests
```

### 5. First Development Task: Create Migrations

Start by creating the core database tables according to SPEC1.md:

```bash
# Create a migration
php artisan make:migration create_agencies_table

# Or use model generation with migration
php artisan make:model Agency -m
```

Key migrations to create (in order):
1. `agencies` - Multi-tenant organization
2. `branches` - Office locations
3. `users` - Employees
4. `leads` - Captured contacts
5. `visitors` - Scheduled appointments
6. `students` - Enrolled clients
7. `stewardships` - Pod membership (polymorphic)
8. `activities` - Audit log (polymorphic)
9. `documents` - File management (polymorphic)
10. `comments` - Internal discourse (polymorphic)
11. `tasks` - Work items (polymorphic)
12. `communications` - Unified communication log

### 6. Create Models

Create Eloquent models for each table:

```bash
php artisan make:model Agency
php artisan make:model Branch
# ... etc
```

Key relationships to implement:
- Agency has many Branches
- Branch has many Users (employees)
- Users have many Stewardships
- Lead/Visitor/Student belong to Agency and Branch
- Polymorphic: Stewardship, Activity, Document, Comment, Task

### 7. Code Patterns to Follow

#### Service-Repository Pattern

```php
// Repository (data access)
class LeadRepository {
    public function find($id)
    public function getByAgency($agencyId)
    public function create($data)
    public function update($id, $data)
}

// Service (business logic)
class LeadService {
    public function __construct(LeadRepository $repository) {}
    
    public function convertToVisitor($leadId, $data) {
        // Business logic, event dispatch, etc.
    }
}

// Controller (HTTP handling)
class LeadController {
    public function __construct(LeadService $service) {}
    
    public function store(Request $request) {
        $lead = $this->service->create($request->validated());
        return redirect()->route('leads.show', $lead);
    }
}
```

#### Stewardship Management

```php
// When creating an entity, assign stewards:
$student = Student::create($data);

// Add stewards through relationship
$student->stewards()->attach(
    [
        $primaryCounselorId => ['role' => 'Primary Counselor', 'is_primary' => true],
        $appManagerId => ['role' => 'Application Manager', 'is_primary' => false],
    ]
);

// Access stewards
$primarySteward = $student->stewards()->where('role', 'Primary Counselor')->first();
$allStewards = $student->stewards;
```

#### Activity Logging

```php
// Log activities automatically
event(new StudentConverted($student, $causer));

// Or manually
Activity::create([
    'agency_id' => $student->agency_id,
    'subject_type' => Student::class,
    'subject_id' => $student->id,
    'causer_id' => auth()->id(),
    'causer_type' => User::class,
    'event_type' => 'status_changed',
    'description' => "Status changed from Lead to Student",
    'properties' => ['old' => 'lead', 'new' => 'student'],
]);
```

### 8. Testing Your Code

```bash
# Run all tests
php artisan test

# Run specific test
php artisan test tests/Feature/LeadTest.php

# Run with coverage
php artisan test --coverage
```

Example test structure:
```php
class LeadTest extends TestCase {
    public function test_can_create_lead() {
        $lead = Lead::factory()->create();
        $this->assertDatabaseHas('leads', ['id' => $lead->id]);
    }
}
```

### 9. Key Development Guidelines

#### Database Queries
- Always filter by `agency_id` (hard isolation)
- Use query scopes for common filters
- Add indexes for frequently queried columns

#### Authentication & Authorization
- Use Policies for authorization checks
- Check permission before allowing action: `$this->authorize('update', $student);`
- Consider multi-tenant context in policies

#### API Development
- Use API resources for consistent responses
- Add proper HTTP status codes
- Implement pagination for list endpoints

#### Frontend Development
- Use Blade templates with components
- Leverage Livewire for complex interactions
- Alpine.js for lightweight DOM manipulation
- Tailwind CSS for styling

### 10. Useful Artisan Commands

```bash
# Database
php artisan migrate               # Run migrations
php artisan migrate:rollback      # Rollback migrations
php artisan migrate:refresh       # Rollback & re-run
php artisan seed                  # Run seeders
php artisan tinker                # Laravel REPL

# Code Generation
php artisan make:model            # Create model
php artisan make:controller       # Create controller
php artisan make:migration        # Create migration
php artisan make:policy           # Create policy
php artisan make:event            # Create event
php artisan make:job              # Create job
php artisan make:request          # Create form request
php artisan make:resource         # Create API resource

# Running
php artisan serve                 # Start dev server
php artisan queue:work            # Process jobs
php artisan tinker                # Interactive shell

# Optimization
php artisan optimize              # Optimize app
php artisan cache:clear           # Clear cache
```

### 11. Branch Information

- **Branch**: `init-project-read-md-files`
- **Status**: Ready for feature development
- **Base Laravel Version**: 12.42.0 (Laravel 11+ framework)

### 12. Next Steps

1. **Create Core Migrations** - Implement database schema from SPEC1.md
2. **Build Models** - Create Eloquent models with relationships
3. **Implement Services** - Business logic layer
4. **Setup Controllers** - HTTP request handling
5. **Write Tests** - Test-driven development
6. **Create Views** - Blade templates for UI
7. **Add Policies** - Authorization logic
8. **Implement Events** - Domain events for cross-module communication

### 13. Learning Resources

- [Laravel Documentation](https://laravel.com/docs/11.x)
- [Livewire Documentation](https://livewire.laravel.com)
- [Alpine.js Documentation](https://alpinejs.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)

### 14. Common Issues & Solutions

**Q: Database not found**
```bash
# Create database
touch database/database.sqlite
php artisan migrate
```

**Q: Artisan command not found**
```bash
# Ensure you're in project root
cd /home/engine/project
php artisan
```

**Q: Dependencies not installed**
```bash
composer install
npm install
```

**Q: .env file missing**
```bash
cp .env.example .env
php artisan key:generate
```

### 15. Git Workflow

```bash
# Create feature branch
git checkout -b feature/lead-management

# Commit with clear messages
git add .
git commit -m "Add lead creation with stewardship assignment"

# Push to branch
git push origin feature/lead-management
```

---

**Ready to start building? Begin with the migrations!** 🚀

For detailed specifications, refer to:
- SPEC1.md - Architecture & Database
- SPEC2.md - Finance & HR
- SPEC3.md - Notifications & Analytics
- SPEC4.md - Student Portal
