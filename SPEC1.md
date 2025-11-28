# MERIDIAN UNISON - COMPLETE PRODUCT SPECIFICATION

---

## EXECUTIVE SUMMARY:

### The Core Problem We're Solving
We're building the **ultimate operational backbone** for multi-branch student visa consultancies in Bangladesh that currently suffer from:
- Fragmented tools (CRM + Accounting + HR + Communication scattered)
- Lost information during handoffs (Tele-counselor → Counselor → Application team)
- No visibility into team collaboration
- Dependency on expensive external SaaS subscriptions
- Manual, paper-based HR and finance processes
- No systematic way to maintain relationships post-visa

### The Unison Solution: Key Differentiators

**1. Stewardship-First Architecture**
- Every entity (Lead, Student, Invoice, Project, Document) can have a **Pod** of stewards
- Not "assigned to one person" but "cared for by a team"
- Roles within pods are contextual (Primary, Observer, Specialist, etc.)
- This eliminates "not my job" syndrome and information silos

**2. Unbreakable Journey Chain**
- **Prospect** (anonymous website visitor) → **Lead** (captured contact) → **Visitor** (scheduled appointment) → **Student** (enrolled) → **Alumnus** (visa granted/traveled)
- **Critical flexibility**: Must also support **Lead → Student** (direct conversion without office visit)
- Every transition is an audited, ceremonial event with automatic workflow triggers

**3. True Monolithic Independence**
- No Zapier, no Mailchimp, no Twilio dependencies
- Built-in SMTP relay (configurable to use any email provider's SMTP settings)
- SMS provider abstraction layer (admin configures API credentials for local BD providers like BulkSMSBD, SSL Wireless, etc.)
- Payment gateway plugin system (admin adds Stripe, PayPal, bKash, Nagad, SSLCommerz via GUI)
- Social media webhook receiver with visual field mapper

**4. Bangladeshi Context Awareness**
- Multi-currency (BDT primary, but track USD, GBP, AUD, CAD for tuition/commissions)
- Mobile-first financial habits (bKash/Nagad/Rocket integration critical)
- High-touch, relationship-driven sales (hence the elaborate visitor/appointment module)
- Common practice: Family members handle finances (hence multi-contact support per student)
- Regulatory: Must track commission declarations for tax purposes
- Staff culture: Attendance tracking, festival bonuses, provident fund management

---

## DESIGN PHILOSOPHY REFINEMENTS

**1. Progressive Disclosure:**
The system will be powerful but not overwhelming. New users see simplified views. Power users can enable advanced features per module.

**2. Mobile Responsiveness (But Desktop-First):**
Core workflows (lead management, student tracking) work beautifully on mobile. But complex tasks (financial reconciliation, report building) are optimized for desktop.

**3. Offline-First Thinking:**
While not a full PWA, the system will gracefully handle poor connectivity (common in Bangladesh). Form data auto-saves as drafts. Critical actions queue and retry.

**4. Delight in Micro-Interactions:**
- Confetti animation when a visa is approved
- Smooth transitions when a Lead becomes a Visitor
- Satisfying checkmarks when tasks complete
- Pulsing indicators for waiting visitors

**5. Accessibility:**
- Bangla language support (switchable UI)
- High contrast mode for low-light offices
- Keyboard shortcuts for power users

---

## 1. SYSTEM ARCHITECTURE OVERVIEW

### 1.1 The Three-Tier Monolith

**Presentation Layer (Frontend):**
- Server-side rendered Blade templates as the foundation
- Laravel Livewire components for stateful, reactive sections (Kanban boards, real-time timeline, visitor check-in dashboard)
- Alpine.js for lightweight interactions (dropdowns, modals, tabs, accordion menus)
- Tailwind CSS-based custom design system ("Meridian UI")
- Minimal JavaScript footprint - no SPA complexity

**Application Layer (Business Logic):**
- Laravel 11+ with strict service-repository pattern
- Domain-driven design for core modules (Lead Management, Student Management, Finance, HRM)
- Event-driven architecture for cross-module communication (e.g., "StudentConverted" event triggers finance invoice creation and document checklist)
- Job queues for heavy operations (bulk email sending, report generation, PDF creation)
- Policy-based authorization (every action checks permissions)

**Data Layer:**
- MySQL 8+ with strict relational integrity
- Optimized indexes for common queries (timeline retrieval, pod member lookups)
- JSON columns only for truly dynamic data (custom field values, integration settings)
- Full-text search indexes for student names, email, phone searches
- Soft deletes across all primary entities (never hard delete leads or students)

### 1.2 Multi-Tenancy Model

**Hierarchy:**
```
System (Super Admin manages)
  └── Agency (Agency Owner's domain)
      ├── Branch 1 (Dhaka Office)
      │   ├── Employees
      │   ├── Leads/Visitors/Students
      │   └── Financials
      ├── Branch 2 (Chittagong Office)
      └── Branch 3 (Sylhet Office)
```

**Data Isolation Strategy:**
- **Agency-level isolation:** Each agency is completely isolated. Agency A cannot see Agency B's data (for future SaaS model)
- **Branch-level soft isolation:** Within an agency, data belongs to a branch, but Agency Owner sees consolidated view
- **Cross-branch collaboration:** A counselor from Dhaka branch can be added to a student's pod in Chittagong branch (permission-based)

**Implementation Pattern:**
- Every major entity has `agency_id` (hard filter - always in query scopes)
- Most entities have `branch_id` (soft filter - used for reporting/segmentation)
- Global scope automatically applies `agency_id` filter based on authenticated user's agency
- Branch Manager role sees filtered queries by their `branch_id`
- Agency Owner role bypasses branch filter, sees all branches

---

## 2. THE STEWARDSHIP ENGINE (DETAILED)

### 2.1 The Stewardships Table (Core Pivot)

**Purpose:** The single source of truth for "who is responsible for what."

**Schema:**
- `id` - Primary key
- `user_id` - Foreign key to users table (the steward)
- `stewardable_id` - ID of the stewarded entity
- `stewardable_type` - Class name (e.g., `App\Models\Lead`, `App\Models\Student`, `App\Models\Invoice`, `App\Models\Project`)
- `role` - String defining the steward's role in this context
- `assigned_at` - Timestamp when stewardship began
- `assigned_by` - User ID who created this stewardship
- `is_primary` - Boolean flag (only one primary steward per entity, but can be null for observer roles)
- `is_active` - Boolean (allows archiving old stewards without deletion)
- `created_at`, `updated_at`

**Role Examples by Entity Type:**
- **Lead:** `Primary Curator`, `Secondary Curator`, `Observer`
- **Visitor:** `Primary Counselor`, `Supporting Counselor`, `Observer`
- **Student:** `Primary Counselor`, `Application Manager`, `Finance Contact`, `Observer`, `University Liaison`
- **Invoice:** `Issuer`, `Approver`, `Collection Responsible`
- **Task:** `Assignee`, `Reviewer`, `Observer`
- **Project:** `Project Lead`, `Team Member`, `Stakeholder`

**Indexes:**
- Composite index on (`stewardable_type`, `stewardable_id`) - Fast pod retrieval
- Index on `user_id` - Fast "show me all my stewardships" queries
- Index on `is_primary` and `is_active` for filtered queries

### 2.2 Stewardship Business Rules

**Primary Steward Logic:**
- Most entities should have exactly one primary steward at any time
- Primary steward receives priority notifications
- Primary steward shown larger/first in UI pod displays
- System prevents removing the last primary steward (must reassign first)

**Pod Assembly UI Pattern:**
- When creating or editing a stewardship pod:
  - Multi-select user dropdown (filterable by role, branch)
  - Selected users appear as avatar chips below
  - Each chip has a role dropdown (defaults to "Team Member")
  - One chip can be starred as "Primary"
  - Save button commits all stewardships in a single transaction

**Automatic Stewardship Scenarios:**
- When a Lead is created by webform: The default "Lead Intake Pod" (defined in branch settings) is auto-assigned
- When a Visitor appointment is scheduled: The selected counselor(s) become stewards with "Primary Counselor" role
- When a Student is converted: The visitor's pod transfers to student, but roles may transform (counselor becomes Primary Counselor)
- When an Invoice goes 7+ days overdue: Branch Manager auto-added as "Escalation Steward"

### 2.3 Derived Metrics from Stewardships

These are calculated, not stored, but frequently displayed:

**User-Level Metrics:**
- **Active Stewardship Count:** How many active entities is this user stewarding?
- **Primary Stewardship Count:** How many entities is this user the primary for?
- **Workload Score:** Weighted calculation (Primary Lead = 2 points, Student = 5 points, Task = 1 point, etc.)
- **Collaboration Index:** Number of unique pods this user is part of (higher = better collaborator)

**Entity-Level Metrics:**
- **Pod Size:** How many active stewards?
- **Pod Completeness:** Are all required roles filled? (e.g., Student should have Primary Counselor + Application Manager + Finance Contact)

---

## 3. CORE DATABASE ENTITIES & RELATIONSHIPS

### 3.1 Organizational Structure

**agencies**
- `id`, `name`, `slug`, `subdomain` (for future multi-tenant SaaS), `logo_path`, `address`, `phone`, `email`, `website`
- `primary_currency` (default BDT), `timezone`, `date_format`, `is_active`, `trial_ends_at`, `subscription_tier`
- `created_at`, `updated_at`

**branches**
- `id`, `agency_id` (FK), `name`, `code` (e.g., 'DKA', 'CTG'), `address`, `phone`, `email`, `city`, `country`
- `is_headquarter` (boolean), `opening_time`, `closing_time`, `working_days` (JSON array: [1,2,3,4,5,6] for Sat-Thu)
- `manager_id` (FK to users - the Branch Manager), `is_active`
- `created_at`, `updated_at`

**users** (Employees)
- `id`, `agency_id`, `branch_id`, `employee_code` (auto-generated, e.g., EMP-DKA-001)
- `first_name`, `last_name`, `email` (unique per agency), `phone`, `avatar_path`
- `password`, `remember_token`, `email_verified_at`
- `role` (enum or FK to roles table: see next section), `designation` (job title, e.g., "Senior Counselor")
- `date_of_birth`, `gender`, `nid_number` (National ID), `blood_group`
- `joining_date`, `confirmation_date`, `resignation_date`, `employment_status` (Active, On Leave, Resigned, Terminated)
- `is_active`, `last_login_at`
- `created_at`, `updated_at`, `deleted_at`

### 3.2 Contact & Client Entities

**prospects** (Anonymous Website Visitors - Optional Entity)
- `id`, `agency_id`, `session_id`, `ip_address`, `user_agent`, `referrer_url`, `landing_page`
- `country_code` (from IP geolocation), `visit_count`, `last_seen_at`
- `converted_to_lead_id` (nullable FK to leads), `converted_at`
- `created_at`, `updated_at`
- **Note:** This is a low-priority entity for analytics. Can be skipped for MVP.

**leads**
- `id`, `agency_id`, `branch_id`, `lead_source` (Webform, Facebook, Walk-in, Referral, Phone Inquiry)
- `source_details` (JSON: if Facebook, store campaign ID; if Referral, store referrer name)
- `first_name`, `last_name`, `email`, `phone`, `whatsapp_number`, `preferred_contact_method` (Email, Phone, WhatsApp)
- `current_address`, `city`, `country` (defaults to Bangladesh)
- `date_of_birth`, `gender`, `highest_education` (SSC, HSC, Bachelor's, Master's)
- `interested_countries` (JSON array: ['USA', 'UK', 'Canada']), `interested_intake` (e.g., Fall 2025)
- `lead_status` (New, Contacted, Qualified, Appointment Scheduled, Disqualified, Converted)
- `qualification_score` (0-100, calculated or manual), `disqualification_reason` (if disqualified)
- `converted_to_visitor_id` (nullable FK), `converted_to_student_id` (nullable FK), `converted_at`
- `last_contacted_at`, `next_followup_at`
- `created_at`, `updated_at`, `deleted_at`

**visitors**
- `id`, `agency_id`, `branch_id`, `lead_id` (nullable FK - null if walk-in visitor)
- `first_name`, `last_name`, `email`, `phone`, `whatsapp_number`
- `current_address`, `city`, `country`, `date_of_birth`, `gender`, `highest_education`
- `interested_countries` (JSON), `interested_intake`
- `appointment_datetime`, `appointment_duration_minutes` (default 30)
- `appointment_type` (In-Person, Online - Zoom link generated), `meeting_link` (if online)
- `visitor_status` (Scheduled, Checked In, In Progress, Completed, No Show, Cancelled, Rescheduled, Converted)
- `checked_in_at`, `checked_in_by` (user_id of receptionist), `waiting_time_minutes` (calculated)
- `consultation_started_at`, `consultation_ended_at`, `consultation_duration_minutes`
- `consultation_notes` (rich text), `outcome` (Enrolled, Follow-up Required, Not Interested, Needs More Time)
- `converted_to_student_id` (nullable FK), `converted_at`
- `created_at`, `updated_at`, `deleted_at`

**students**
- `id`, `agency_id`, `branch_id`, `student_code` (auto-generated: STD-DKA-2025-001)
- `lead_id` (nullable FK), `visitor_id` (nullable FK) - traceability
- **Personal Information:**
  - `first_name`, `last_name`, `email`, `phone`, `whatsapp_number`, `date_of_birth`, `gender`
  - `nid_or_passport_number`, `passport_issue_date`, `passport_expiry_date`
  - `fathers_name`, `mothers_name`, `emergency_contact_name`, `emergency_contact_phone`
  - `permanent_address`, `current_address`, `city`, `country`
- **Academic Background:**
  - `highest_education`, `institution_name`, `graduation_year`, `gpa_or_percentage`
  - `english_test_type` (IELTS, TOEFL, PTE, Duolingo, None), `english_test_score`, `english_test_date`
  - `has_backlogs` (boolean), `backlog_count`
- **Application Details:**
  - `destination_country`, `intake_season` (Fall, Spring, Summer), `intake_year`
  - `preferred_course_level` (Bachelor's, Master's, PhD, Diploma), `preferred_field` (Engineering, Business, etc.)
- **Service Information:**
  - `service_type` (Study Abroad, Visitor Visa, Migration, IELTS Prep) - can be multiple, stored as JSON
  - `enrollment_date`, `expected_departure_date`
  - `student_status` (Active, Application in Progress, Visa Approved, Visa Rejected, Deferred, Withdrawn, Alumni)
  - `current_stage` (Document Collection, University Application, Offer Received, Visa Lodged, Visa Approved, Pre-Departure, Traveled)
- **Financial Snapshot:**
  - `total_service_fee`, `total_paid`, `total_due` (calculated fields, synced from finance module)
  - `payment_status` (Not Paid, Partially Paid, Fully Paid, Refunded)
- **Metadata:**
  - `referred_by_student_id` (nullable FK to students - for alumni referrals), `referral_code` (unique, for alumni to share)
  - `conversion_source` (Lead, Visitor, Direct) - audit field
  - `primary_counselor_id` (denormalized from stewardships for quick access)
  - `created_at`, `updated_at`, `deleted_at`

**alumni**
- **Option 1:** Same table as students, status changes to 'Alumni'
- **Option 2:** Separate table for extended alumni-specific fields
- **Decision:** Use same `students` table with `student_status = 'Alumni'` and additional nullable fields:
  - `alumni_current_university`, `alumni_current_country`, `alumni_course_name`
  - `actual_departure_date`, `graduation_date`, `current_employment` (if known)
  - `is_testimonial_given`, `is_referral_active`, `total_referrals_made`

**student_contacts** (Family Members / Guardians)
- `id`, `student_id` (FK), `contact_type` (Father, Mother, Guardian, Sponsor, Sibling, Self)
- `name`, `relationship`, `phone`, `email`, `address`
- `is_primary_contact` (boolean), `is_financial_contact` (boolean)
- `occupation`, `annual_income` (if financial sponsor)
- `created_at`, `updated_at`

### 3.3 Academic & Service Catalog

**countries**
- `id`, `name`, `code` (ISO 2-letter), `currency_code`, `flag_emoji`, `is_popular` (for quick filters)
- `visa_processing_time_days` (average), `is_active`
- `created_at`, `updated_at`

**universities**
- `id`, `agency_id`, `name`, `country_id` (FK), `city`, `website`, `logo_path`
- `ranking_qs`, `ranking_times`, `university_type` (Public, Private)
- `is_partner` (boolean - do we have commission agreement?), `commission_rate_percentage`
- `commission_type` (Fixed, Percentage, Tiered), `commission_notes` (rich text)
- `contact_person_name`, `contact_person_email`, `contact_person_phone`
- `application_fee_amount`, `application_fee_currency`
- `requirements_overview` (rich text), `documents_checklist` (JSON array of required documents)
- `is_active`, `notes` (internal)
- `created_at`, `updated_at`, `deleted_at`

**courses**
- `id`, `university_id` (FK), `course_name`, `course_code`, `course_level` (Bachelor's, Master's, PhD, Diploma)
- `field_of_study` (Engineering, Business, Arts, Medicine, etc.), `specialization`
- `duration_years`, `duration_months`, `is_full_time` (boolean)
- `tuition_fee_amount`, `tuition_fee_currency`, `tuition_fee_frequency` (Per Year, Total Program)
- `intake_seasons` (JSON: ['Fall', 'Spring']), `application_deadline_notes` (rich text)
- `english_requirement` (IELTS 6.5, TOEFL 90, etc.), `academic_requirement` (GPA 3.0+, etc.)
- `scholarships_available` (boolean), `scholarship_details` (rich text)
- `is_active`, `created_at`, `updated_at`, `deleted_at`

**services** (Service Catalog - What the agency offers)
- `id`, `agency_id`, `service_name` (Study Abroad - USA, IELTS Preparation, Visitor Visa, etc.)
- `service_category` (Study Abroad, Visa Services, Test Prep, Migration)
- `description` (rich text), `features` (JSON array of bullet points)
- `base_price`, `currency`, `price_type` (Fixed, Custom, Free Consultation)
- `is_active`, `created_at`, `updated_at`

---

## 4. POLYMORPHIC DESIGN PATTERNS

Beyond stewardships, the system uses polymorphism extensively for maximum flexibility:

### 4.1 Timeline / Activity Stream

**activities** (The "Scroll of Truth")
- `id`, `agency_id`, `subject_type` (e.g., App\Models\Student), `subject_id` (the student's ID)
- `causer_type` (usually App\Models\User), `causer_id` (who did the action)
- `event_type` (created, updated, deleted, commented, status_changed, document_uploaded, email_sent, payment_received, etc.)
- `description` (human-readable: "Sadia Islam marked SOP as approved")
- `properties` (JSON - stores old/new values, metadata)
- `batch_id` (UUID - groups related activities, e.g., all changes from one form submission)
- `created_at` (activity timestamp)

**Indexes:**
- Composite on (`subject_type`, `subject_id`, `created_at` DESC) - blazing fast timeline queries
- Index on `causer_id` - "show me all my actions"

### 4.2 Comments / Internal Discourse

**comments**
- `id`, `agency_id`, `commentable_type`, `commentable_id` (can comment on Student, Lead, Task, Project, etc.)
- `user_id` (FK - who wrote it), `parent_id` (nullable FK - for threaded replies)
- `body` (rich text with @mention support), `mentioned_users` (JSON array of user IDs mentioned in this comment)
- `is_internal` (boolean - internal comments vs. student-visible notes)
- `is_pinned` (boolean - pin important comments to top)
- `created_at`, `updated_at`, `deleted_at`

**Mention Notification Logic:**
When a comment is created:
1. Parse `body` for `@username` patterns
2. Look up user IDs
3. Store in `mentioned_users` JSON
4. Create notification records for each mentioned user

### 4.3 Documents & Files

**documents**
- `id`, `agency_id`, `documentable_type`, `documentable_id` (Student, Application, Task, Employee, etc.)
- `uploaded_by_user_id` (nullable - could be student or staff), `uploaded_by_student_id` (nullable)
- `document_category` (Passport, Academic Transcript, SOP, LOR, Financial Documents, Contract, etc.)
- `document_type_id` (nullable FK to document_types for structured categorization)
- `file_name`, `file_original_name`, `file_path`, `file_size_kb`, `mime_type`
- `version_number` (default 1), `replaces_document_id` (nullable FK - creates version chain)
- `status` (Pending Review, Approved, Rejected, Expired, Archived), `status_changed_by`, `status_changed_at`
- `expiry_date` (for passports, police clearance, medical certificates)
- `visibility` (Staff Only, Student Visible, Alumni Visible)
- `notes` (internal staff notes about this document)
- `created_at`, `updated_at`, `deleted_at`

**document_types** (Template/Category Definitions)
- `id`, `agency_id`, `name` (Passport Bio Page, 10th Grade Mark Sheet, Bank Statement, etc.)
- `category`, `description`, `is_required_for_students` (boolean), `is_required_for_employees` (boolean)
- `expiry_applicable` (boolean - does this document type have expiry?), `validation_rules` (JSON - file size, formats allowed)
- `created_at`, `updated_at`

### 4.4 Tasks

**tasks**
- `id`, `agency_id`, `branch_id`
- `taskable_type`, `taskable_id` (nullable - task can be related to Student, Application, Project, or standalone)
- `title`, `description` (rich text), `priority` (Low, Normal, High, Urgent)
- `task_status` (To Do, In Progress, Blocked, Completed, Cancelled)
- `due_date`, `due_time`, `reminder_before_hours` (send reminder X hours before due)
- `completed_at`, `completed_by` (user_id)
- `created_by` (user_id), `created_at`, `updated_at`, `deleted_at`
- **Note:** Task assignees are managed via stewardships table (taskable = Task)

### 4.5 Addresses (Polymorphic but Simple)

**Option 1:** JSON field in each entity (Lead, Student, Branch, Employee)
**Option 2:** Separate `addresses` table (over-engineering for this use case)

**Decision:** Use dedicated fields in each entity, not polymorphic. Simpler queries, better validation.

---

## 5. COMMUNICATION LOGS

### 5.1 Unified Communication Table

**communications**
- `id`, `agency_id`, `communicable_type`, `communicable_id` (Student, Lead, Visitor, Alumni)
- `communication_type` (Email, SMS, Phone Call, WhatsApp, Meeting Note)
- `direction` (Inbound, Outbound), `initiated_by_user_id` (nullable)
- **Email-specific:**
  - `from_email`, `to_email` (can be JSON array for CC/BCC), `subject`, `body_html`, `body_plain`
  - `email_status` (Queued, Sent, Delivered, Opened, Clicked, Bounced, Failed)
  - `opened_at`, `clicked_at`, `bounce_reason`
- **SMS-specific:**
  - `from_number`, `to_number`, `message_body`, `sms_status` (Queued, Sent, Delivered, Failed)
  - `sms_provider` (e.g., 'BulkSMSBD'), `sms_provider_message_id`, `delivery_status`, `delivery_at`
- **Call-specific:**
  - `phone_number`, `call_duration_minutes`, `call_outcome` (Answered, No Answer, Busy, Voicemail)
  - `call_notes` (rich text)
- **Meeting-specific:**
  - `meeting_date`, `meeting_duration_minutes`, `meeting_notes` (rich text), `attendees` (JSON array of user IDs)
- `created_at`, `updated_at`

**Why unified table?**
- Single timeline query retrieves all communication types
- Consistent interface for logging
- Simpler reporting (all touchpoints in one query)

**Indexes:**
- Composite on (`communicable_type`, `communicable_id`, `created_at` DESC)
- Index on `communication_type` and `email_status` for campaign analytics

---

## 6. SETTINGS & CONFIGURATION ARCHITECTURE

### 6.1 Flexible Settings Storage

**settings**
- `id`, `agency_id` (nullable - null means system-wide setting), `branch_id` (nullable)
- `group` (general, email, sms, payment, notification, etc.), `key` (unique within group+agency)
- `value` (JSON - stores any data type), `type` (string, number, boolean, json, encrypted)
- `is_public` (boolean - can non-admin users see this?), `description`
- `created_at`, `updated_at`

**Example Settings:**
```
group: 'email', key: 'smtp_host', value: '"mail.agency.com"', type: 'string'
group: 'email', key: 'smtp_port', value: '587', type: 'number'
group: 'sms', key: 'default_provider', value: '"BulkSMSBD"', type: 'string'
group: 'sms', key: 'bulksmsbd_api_key', value: 'xxxxx', type: 'encrypted'
group: 'notification', key: 'visitor_wait_time_alert_minutes', value: '15', type: 'number'
```

### 6.2 Custom Fields (Meta Fields)

**custom_fields**
- `id`, `agency_id`, `entity_type` (Lead, Student, Employee, etc.), `field_name`, `field_label`
- `field_type` (text, number, date, dropdown, checkbox, file), `field_options` (JSON - for dropdown/checkbox)
- `is_required`, `is_searchable`, `display_order`, `is_active`
- `created_at`, `updated_at`

**custom_field_values**
- `id`, `custom_field_id` (FK), `entity_type`, `entity_id`, `value` (JSON - can store any type)
- `created_at`, `updated_at`

**Example Use Case:**
Agency wants to track "IELTS Coaching Branch Preference" for leads:
1. Admin creates custom field: entity_type='Lead', field_name='ielts_branch', field_type='dropdown', options=['Dhaka','Chittagong','Online']
2. When lead form is rendered, system fetches active custom fields for 'Lead' and renders them
3. On save, value stored in custom_field_values table
4. Lead detail page displays custom fields dynamically

---

## 7. DATA INTEGRITY & AUDIT PATTERNS

### 7.1 Soft Deletes Everywhere

**Entities with Soft Deletes:**
- Leads, Visitors, Students, Users, Universities, Courses, Tasks, Projects, Documents

**Why:**
- Regulatory compliance (visa agencies often audited)
- Revenue attribution (deleted counselor's commissions still need to calculate)
- Data recovery (accidental deletion)

**Implementation:**
- `deleted_at` timestamp field (null = active, not-null = deleted)
- Global query scope excludes soft-deleted by default
- "Trash" views for admins to restore

### 7.2 Audit Trail

**Use the `activities` table for comprehensive audit:**
- Every create/update/delete on critical entities logs an activity
- Store `properties` JSON with old/new values
- Filterable audit log UI: "Show me all changes to student STD-DKA-2025-001 in the last 30 days"

### 7.3 Immutable Financial Records

**Principle:** Once a transaction is posted (invoice paid, expense approved), it cannot be edited, only reversed.

**Implementation:**
- `is_posted` boolean on invoices/expenses
- When `is_posted = true`, edit UI is disabled
- "Void" or "Refund" creates a new reversing transaction, preserving the original

---

## 8. DATA FLOW: CRITICAL JOURNEYS

### 8.1 Lead → Visitor → Student (The Happy Path)

**Step 1: Lead Creation**
1. Webform submitted or Facebook lead captured
2. `leads` record created with status='New'
3. Default stewardship pod assigned (based on branch settings)
4. Activity logged: "Lead created from Webform"
5. Workflow engine fires: Send auto-reply email

**Step 2: Lead Qualification**
1. Tele-counselor contacts lead (logged in `communications`)
2. Tele-counselor updates `qualification_score`, sets `lead_status='Qualified'`
3. Activity logged
4. Tele-counselor clicks "Schedule Appointment"

**Step 3: Visitor Creation**
1. Appointment modal opens, pre-filled with lead data
2. Tele-counselor selects date/time, selects Counselor Pod
3. On save:
   - `visitors` record created, `visitor_status='Scheduled'`
   - Lead record updated: `converted_to_visitor_id`, `lead_status='Converted'`
   - Stewardships created for selected counselors
   - Calendar event created
   - Email confirmation sent to visitor
   - Activity logged on both Lead and Visitor timelines

**Step 4: Visitor Check-In**
1. Visitor arrives, receptionist searches name
2. Clicks "Check In" button
3. `visitor_status='Checked In'`, `checked_in_at` = now
4. Notification sent to all stewards
5. Visitor appears in "Antechamber" widget

**Step 5: Student Conversion**
1. Counselor completes consultation, clicks "Convert to Student"
2. Student creation form pre-filled with visitor data
3. Counselor fills additional details (destination country, service fee, etc.)
4. On save:
   - `students` record created
   - Visitor record: `converted_to_student_id`, `visitor_status='Converted'`
   - Stewardship pod transferred (counselor roles may change)
   - **Workflow Engine fires multiple actions:**
     - Generate "Onboarding Fee" invoice
     - Create "Document Collection" checklist
     - Send "Welcome" email to student
     - Create student portal login credentials
   - Activity logged on Visitor and Student timelines

### 8.2 Lead → Student (Direct Conversion)

**When:** Returning client, referral, or walk-in who enrolls immediately without formal appointment

**Flow:**
1. From lead detail page, counselor clicks "Convert Directly to Student"
2. Confirmation modal: "Skip visitor stage? This is irreversible."
3. On confirm:
   - `students` record created
   - Lead updated: `converted_to_student_id`, `lead_status='Converted'`
   - No visitor record created
   - Same workflow triggers as above
   - Activity: "Lead converted directly to student (bypassed visitor stage)"

---

## 9. PERFORMANCE & SCALABILITY CONSIDERATIONS

### 9.1 Indexing Strategy

**Critical Indexes:**
- All foreign keys (automatic in Laravel migrations)
- Composite index on stewardships: (`stewardable_type`, `stewardable_id`, `is_active`)
- Composite index on activities: (`subject_type`, `subject_id`, `created_at`)
- Full-text index on students: (`first_name`, `last_name`, `email`, `phone`, `student_code`)
- Index on students: (`branch_id`, `student_status`, `created_at`)
- Index on communications: (`communicable_type`, `communicable_id`)

### 9.2 Query Optimization Patterns

**Eager Loading:**
- When loading a student, eager load stewardships.user, documents, activities
- Prevents N+1 query problem

**Caching:**
- Cache dropdown options (countries, document types, service catalog) for 24 hours
- Cache user permissions for session duration
- Cache branch settings for 1 hour

**Queue Jobs:**
- Sending bulk emails (campaign to 500 students)
- Generating large PDF reports
- Importing data from external sources
- Processing webhook payloads

---

## 10. SECURITY & DATA PROTECTION

### 10.1 Sensitive Data Handling

**Encrypted Fields:**
- User passwords (bcrypt)
- API keys in settings (Laravel encryption)
- Employee salary details
- Financial account numbers

**Access Control:**
- Policy classes for every major entity
- Before showing/editing a student, check: `StudentPolicy::view($user, $student)`
- Policy checks: Is user in student's pod? Is user a Branch Manager of student's branch? Is user Agency Owner?

### 10.2 File Storage

**Strategy:**
- Store files outside public directory (`storage/app/documents/{agency_id}/{entity_type}/{entity_id}/`)
- Access via authenticated route: `/documents/{document_id}/download`
- Route checks permission before serving file
- Generate signed temporary URLs for student portal access (expires in 1 hour)

**Backups:**
- Daily automated MySQL dump
- Weekly file storage backup
- Store backups on separate server/cloud storage

---

## 1. USER MANAGEMENT ARCHITECTURE

### 1.1 User Types & Distinction

The system has **three distinct user types**, each with separate authentication realms:

**Staff Users (Internal - `users` table):**
- Employees of the agency (counselors, managers, receptionists, etc.)
- Access the main application at `/dashboard`
- Full role-based permission system
- Can be part of stewardship pods
- Track attendance, leave, payroll

**Student/Alumni Users (`students` table with portal access):**
- Clients of the agency
- Access the student portal at `/portal`
- Limited permissions (view own data, upload documents, communicate with pod)
- No role hierarchy - all students have same base permissions
- Can be granted alumni-specific features when status changes

**Partner Users (`partners` table - future consideration):**
- University representatives, sub-agents
- Access limited partner dashboard at `/partner`
- Can only view applications/students related to their university/territory
- Not included in MVP, but architecture should allow for future addition

**For this spec, we focus on Staff Users and Student Users.**

---

## 2. STAFF USER AUTHENTICATION

### 2.1 Registration & Onboarding

**Staff User Creation Flow:**

**Who Can Create:**
- Super Admin: Can create Agency Owners
- Agency Owner: Can create Branch Managers and any staff across all branches
- Branch Manager: Can create staff only for their branch
- HR Manager: Can create staff for their branch (with Branch Manager approval workflow optional)

**Creation Process:**
1. Authorized user navigates to "Add New Employee"
2. Form fields:
   - **Basic Info:** First Name, Last Name, Email, Phone, Date of Birth, Gender, Blood Group, NID Number
   - **Employment:** Branch, Role, Designation (Job Title), Department, Joining Date, Employment Type (Full-Time, Part-Time, Contractual, Intern)
   - **Reporting:** Reports To (select user), Shift (if applicable)
   - **Access:** Role (determines permissions), Status (Active/Inactive)
   - **Photo:** Upload avatar (optional, defaults to initials)
3. On submit:
   - `employee_code` auto-generated: `EMP-{BRANCH_CODE}-{SEQUENTIAL_NUMBER}` (e.g., EMP-DKA-0042)
   - Password auto-generated (secure random string) or user sets temporary password
   - Email sent with credentials and "Set Password" link
   - Activity logged: "Employee {name} created by {creator}"
   - User record created with `email_verified_at = null`, `must_change_password = true`

**First Login Flow:**
1. User receives email: "Welcome to Meridian Unison"
2. Clicks "Set Your Password" (signed URL, expires in 48 hours)
3. Lands on password setup page (auto-login via signed URL)
4. Sets strong password (min 8 chars, 1 uppercase, 1 number, 1 special char)
5. On save: `email_verified_at = now`, `must_change_password = false`
6. Redirected to Dashboard with welcome tour (optional feature)

### 2.2 Login & Session Management

**Login Page:** `/login`

**Login Fields:**
- Email (or Employee Code - flexible)
- Password
- "Remember Me" checkbox (extends session to 30 days)
- "Forgot Password?" link

**Authentication Logic:**
1. Check if user exists in `users` table with matching email/employee_code
2. Verify `is_active = true` and `employment_status = 'Active'`
3. Verify password with bcrypt
4. Check if `must_change_password = true`, redirect to change password
5. Update `last_login_at`, `last_login_ip`
6. Create session (default 2 hours idle timeout)
7. Log activity: "User logged in from {IP} using {Browser}"
8. Redirect to intended page or `/dashboard`

**Multi-Device Management:**
- Track active sessions in `sessions` table (Laravel default)
- User can view "Active Sessions" in profile
- Option to "Log Out All Other Devices"

**Session Security:**
- Session ID regenerated on login (prevent fixation)
- HTTPOnly and Secure cookies
- CSRF protection on all forms
- IP-based anomaly detection (optional): Alert if login from unusual location

### 2.3 Password Management

**Password Reset Flow:**
1. User clicks "Forgot Password" on login page
2. Enter email → System sends password reset link (expires in 1 hour)
3. User clicks link, lands on reset page
4. Enters new password (twice for confirmation)
5. On submit: Password updated, all sessions invalidated except current
6. Activity logged: "Password reset requested and completed"

**Forced Password Change:**
- Branch Manager or HR can mark "Require Password Change on Next Login"
- Use case: Security breach, employee role change, periodic policy

**Password Policy:**
- Minimum 8 characters (configurable in settings)
- Cannot reuse last 3 passwords (store hashed history in `password_histories` table)
- Optional: Enforce change every 90 days (configurable)

### 2.4 Two-Factor Authentication (2FA) - Optional Feature

**Not for MVP, but design should accommodate:**
- Users can enable 2FA in profile settings
- Method: TOTP (Google Authenticator, Authy)
- Recovery codes generated (10 single-use codes)
- If enabled, login requires OTP after password verification

---

## 3. ROLE-BASED ACCESS CONTROL (RBAC)

### 3.1 Role Architecture

**Predefined System Roles:**

These roles are **seeded** into the database and cannot be deleted (can be deactivated if unused):

| Role ID | Role Name | Slug | Hierarchy Level | Description |
|---------|-----------|------|-----------------|-------------|
| 1 | Super Admin | `super_admin` | 0 (Highest) | System architect, manages multiple agencies (for future SaaS) |
| 2 | Agency Owner | `agency_owner` | 1 | Business owner, sees all branches, P&L, settings |
| 3 | Branch Manager | `branch_manager` | 2 | Manages single branch operations, staff, financials |
| 4 | Finance Manager | `finance_manager` | 3 | Manages financial operations (can be branch or agency-wide) |
| 5 | HR Manager | `hr_manager` | 3 | Manages recruitment, payroll, employee relations |
| 6 | Counselor | `counselor` | 4 | Primary client-facing role, guides students |
| 7 | Tele-Counselor | `tele_counselor` | 4 | Qualifies leads remotely, schedules appointments |
| 8 | Application Manager | `application_manager` | 4 | Specialist in university/visa applications |
| 9 | Receptionist | `receptionist` | 5 | Front desk, visitor check-in, phone handling |
| 10 | Accountant | `accountant` | 4 | Financial data entry, invoice creation |
| 11 | Document Officer | `document_officer` | 4 | Manages document collection and verification |
| 12 | Marketing Manager | `marketing_manager` | 3 | Manages campaigns, lead generation, alumni outreach |
| 13 | Employee | `employee` | 6 (Lowest) | Generic staff, minimal permissions |

**Database Schema:**

**roles**
- `id`, `name`, `slug` (unique), `hierarchy_level`, `description`, `is_system_role` (cannot delete if true)
- `agency_id` (nullable - null for system roles, agency-specific for custom roles)
- `is_active`, `created_at`, `updated_at`

**User-Role Assignment:**

**Option A:** Single role per user (simpler, clearer hierarchy)
- `users.role_id` (FK to roles)

**Option B:** Multiple roles per user (more flexible, complex)
- Pivot table: `role_user` (user_id, role_id, assigned_at, assigned_by)

**Decision for this system: Option A (Single Role)**
- Clearer reporting lines
- Simpler permission checks
- If a user needs combined permissions, create a custom role
- User's permissions = Role's permissions + Direct permissions (exceptions)

**Custom Roles:**
- Agency Owner can create custom roles: "Senior Counselor", "Team Lead", "Regional Manager"
- When creating custom role:
  - Select a base role to clone permissions from
  - Customize specific permissions
  - Assign hierarchy level (affects what they can see/manage)

### 3.2 Permission System

**permissions**
- `id`, `name`, `slug` (e.g., `view_students`, `edit_invoices`, `delete_leads`), `module` (Student Management, Finance, HRM, etc.)
- `description`, `is_system_permission` (seeded, cannot delete)
- `created_at`, `updated_at`

**Permission Categories (Modules):**

1. **Dashboard & Reports**
   - `view_dashboard`, `view_agency_reports`, `view_branch_reports`, `export_reports`

2. **Lead Management**
   - `view_leads`, `create_leads`, `edit_leads`, `delete_leads`, `assign_leads`, `qualify_leads`, `export_leads`

3. **Visitor Management**
   - `view_appointments`, `create_appointments`, `edit_appointments`, `cancel_appointments`, `checkin_visitors`, `view_calendar`

4. **Student Management**
   - `view_students`, `create_students`, `edit_students`, `delete_students`, `view_student_financials`, `edit_student_status`, `export_students`

5. **Application Management**
   - `view_applications`, `create_applications`, `edit_applications`, `submit_applications`, `track_applications`

6. **Document Management**
   - `view_documents`, `upload_documents`, `approve_documents`, `reject_documents`, `delete_documents`, `download_documents`

7. **Financial Management**
   - `view_invoices`, `create_invoices`, `edit_invoices`, `delete_invoices`, `record_payments`, `issue_refunds`
   - `view_expenses`, `create_expenses`, `approve_expenses`, `view_financial_reports`, `reconcile_accounts`
   - `view_commissions`, `calculate_commissions`, `approve_commission_payouts`

8. **Human Resource Management**
   - `view_employees`, `create_employees`, `edit_employees`, `delete_employees`, `view_attendance`, `edit_attendance`
   - `view_leave_requests`, `approve_leave`, `reject_leave`, `view_payroll`, `process_payroll`, `view_salary_details`

9. **Settings & Configuration**
   - `manage_branches`, `manage_roles`, `manage_permissions`, `manage_integrations`, `manage_workflows`, `manage_email_templates`

10. **Communication**
    - `send_emails`, `send_sms`, `view_communications`, `create_campaigns`, `view_campaign_analytics`

11. **University & Course Management**
    - `view_universities`, `create_universities`, `edit_universities`, `delete_universities`, `manage_courses`, `manage_partnerships`

12. **Tasks & Projects**
    - `view_tasks`, `create_tasks`, `edit_tasks`, `delete_tasks`, `complete_tasks`, `view_projects`, `manage_projects`

**role_permissions** (Pivot Table)
- `role_id`, `permission_id`, `granted` (boolean - true=granted, false=explicitly denied)
- `created_at`

**user_permissions** (Direct User Permission Overrides - Optional)
- `user_id`, `permission_id`, `granted`
- Use case: Grant Branch Manager extra permission "manage_workflows" for testing, or revoke "delete_students" from a specific counselor

### 3.3 Permission Checking Logic

**Hierarchy-Based Implicit Permissions:**

Principle: Higher hierarchy roles inherit view permissions from lower roles (but not edit/delete).

Example:
- **Counselor** can view their own stewarded students
- **Branch Manager** can view ALL students in their branch (even if not steward)
- **Agency Owner** can view ALL students across all branches

**Permission Check Flow (in application logic):**

When user attempts action "edit student X":
1. Check if user has direct permission `edit_students` (from user_permissions)
2. If not found, check user's role permissions (role_permissions)
3. If permission = false (explicitly denied), reject
4. If permission = true (granted), proceed to context check:
   - Is user a steward of this student? ✓ Allow
   - Is user Branch Manager of student's branch? ✓ Allow
   - Is user Agency Owner? ✓ Allow
   - Else: ✗ Deny

**Context-Aware Permissions:**

Some permissions depend on relationship, not just role:

- `edit_own_profile`: Any user can edit their own profile
- `view_own_payslip`: Any user can view their own payslip
- `edit_stewarded_students`: Users can edit students they steward
- `view_branch_data`: Users can view data from their assigned branch

### 3.4 Default Permission Matrix (Seeded)

**Sample Matrix (abbreviated - full matrix has 100+ permissions):**

| Permission | Super Admin | Agency Owner | Branch Manager | Counselor | Tele-Counselor | Receptionist |
|------------|-------------|--------------|----------------|-----------|----------------|--------------|
| view_dashboard | ✓ | ✓ | ✓ (branch) | ✓ (own data) | ✓ (own data) | ✓ (minimal) |
| create_leads | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| delete_leads | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| edit_students | ✓ | ✓ | ✓ | ✓ (stewarded) | ✗ | ✗ |
| view_student_financials | ✓ | ✓ | ✓ | ✓ (stewarded) | ✗ | ✗ |
| approve_expenses | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| process_payroll | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| manage_roles | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| send_campaigns | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |

**Permission Inheritance Rules:**
- Super Admin: ALL permissions (hardcoded, bypasses checks)
- Agency Owner: All permissions except system-level (multi-agency) management
- Branch Manager: All operational permissions within branch scope
- Department Heads (Finance/HR/Marketing Managers): Full access within their domain
- Staff roles: Scoped to their stewardships and basic operational needs

---

## 4. EMPLOYEE MANAGEMENT FOUNDATION

### 4.1 Employee Data Structure (Extended)

**users** table (extended fields for HR):

**Personal Information:**
- `first_name`, `last_name`, `email`, `phone`, `avatar_path`
- `date_of_birth`, `gender`, `blood_group`, `marital_status`, `religion`
- `nid_number` (National ID), `passport_number`, `driving_license_number`

**Contact Information:**
- `present_address`, `permanent_address`, `city`, `postal_code`, `country` (defaults to Bangladesh)
- `emergency_contact_name`, `emergency_contact_phone`, `emergency_contact_relationship`

**Employment Details:**
- `employee_code` (unique, auto-generated)
- `agency_id`, `branch_id`, `department_id` (nullable FK to departments)
- `role_id` (FK to roles), `designation` (job title string)
- `employment_type` (Full-Time, Part-Time, Contractual, Intern)
- `employment_status` (Active, On Leave, Resigned, Terminated, Retired)
- `joining_date`, `confirmation_date` (after probation), `probation_period_months` (default 3)
- `resignation_date`, `termination_date`, `last_working_date`, `exit_reason` (text)
- `reports_to_user_id` (nullable FK to users - reporting manager)

**Work Configuration:**
- `work_shift_id` (nullable FK to shifts), `default_weekly_hours` (default 40)
- `is_remote_worker` (boolean), `office_location` (building/floor for large offices)

**Account & Access:**
- `is_active` (boolean), `can_login` (boolean - may be inactive but retain data access)
- `last_login_at`, `last_login_ip`, `password_changed_at`

**Timestamps:**
- `created_at`, `updated_at`, `deleted_at`

### 4.2 Supporting HR Tables

**departments**
- `id`, `agency_id`, `branch_id` (nullable - null means agency-wide department)
- `name` (Sales, Operations, Finance, HR, Marketing, IT, Admin), `code` (SALES, OPS, FIN, HR, MKT, IT, ADM)
- `head_user_id` (nullable FK - department head), `description`, `is_active`
- `created_at`, `updated_at`

**designations** (Job Titles - Optional Table)
- `id`, `agency_id`, `title` (Senior Counselor, Junior Accountant, Marketing Executive)
- `department_id` (FK), `level` (Entry, Junior, Mid, Senior, Lead, Manager, Director)
- `description`, `is_active`, `created_at`, `updated_at`

**Alternative:** Store designation as string in `users.designation` (simpler, more flexible)
**Decision:** Use string field for MVP, can normalize later if needed.

**shifts** (Work Shifts)
- `id`, `agency_id`, `branch_id`, `shift_name` (Morning, Evening, Night, General)
- `start_time` (e.g., '09:00:00'), `end_time` (e.g., '18:00:00')
- `working_days` (JSON array: [0,1,2,3,4,5] for Sun-Fri), `break_duration_minutes` (default 60)
- `is_default`, `is_active`, `created_at`, `updated_at`

**employee_documents** (Extends generic documents table with employee-specific context)
- Uses polymorphic `documents` table with `documentable_type = 'App\Models\User'`
- Document categories: Resume, NID Copy, Passport Copy, Educational Certificates, Experience Letters, Offer Letter, Contract, Increment Letter, Warning Letter, Clearance Certificate

---

## 5. BRANCH-BASED ACCESS CONTROL

### 5.1 Data Visibility Rules

**Branch Scoping Logic:**

**For Branch Manager:**
- Dashboard shows: Own branch metrics only
- Lead list shows: Leads where `branch_id = user's branch_id`
- Student list shows: Students where `branch_id = user's branch_id`
- Employee list shows: Employees where `branch_id = user's branch_id`
- Financial reports: Own branch revenue, expenses, commissions

**For Agency Owner:**
- Dashboard shows: Consolidated metrics from all branches + branch-wise breakdown
- All lists show: All records across branches (with branch filter dropdown)
- Financial reports: Agency-wide P&L + branch-wise comparison

**For Cross-Branch Collaboration:**
- A Dhaka counselor can be added to a Chittagong student's stewardship pod
- When viewing that student, Dhaka counselor has full access (via stewardship, not branch)
- Student's `branch_id` remains Chittagong (for revenue attribution)

**Branch Selection for New Records:**
- When creating a lead/student, default to user's branch
- Agency Owner/Branch Managers can override to assign to different branch
- Prevents accidental cross-branch data pollution

### 5.2 Branch Transfer Workflow

**Use Case:** Student enrolled at Dhaka branch, family relocates to Chittagong, wants to transfer service.

**Transfer Process:**
1. Current Branch Manager or Agency Owner clicks "Transfer Student"
2. Modal: Select Target Branch, Select New Primary Counselor (from target branch)
3. Optional: Transfer Reason (text), Transfer Notes
4. On confirm:
   - Student's `branch_id` updated to target branch
   - Activity logged: "Student transferred from Dhaka to Chittagong by {user}"
   - Old stewardship pod marked `is_active = false`
   - New stewardship pod created with target branch counselors
   - Notification sent to old and new pods
   - Financial records remain attributed to original branch (for commission fairness)

**Financial Implication:**
- Revenue stays with originating branch (Dhaka gets credit for enrollment)
- Ongoing support costs attributed to current branch (Chittagong handles queries)
- Configurable in settings: "Transfer revenue attribution?" (Yes/No)

---

## 6. STUDENT/ALUMNI PORTAL AUTHENTICATION

### 6.1 Student Account Creation

**When Student is Created:**
1. Student record created with email and phone
2. System generates:
   - `portal_password` (random secure string, stored hashed)
   - `portal_activation_token` (UUID, expires in 7 days)
3. Email sent: "Welcome! Activate your student portal account"
4. Email contains: Student Code, Username (email or student code), Activation Link

**Activation Flow:**
1. Student clicks activation link
2. Lands on portal setup page (unauthenticated, signed URL)
3. Page shows: "Welcome {Student Name}, set your portal password"
4. Student enters new password (confirmation field)
5. On submit:
   - `portal_password` updated
   - `portal_activated_at = now`
   - `portal_activation_token = null`
6. Auto-login, redirect to `/portal/dashboard`

### 6.2 Student Portal Login

**Login Page:** `/portal/login` (completely separate design from staff login)

**Login Credentials:**
- Option 1: Email + Password
- Option 2: Student Code + Password
- Option 3: Phone + OTP (optional, for low digital literacy users)

**Login Flow:**
1. Enter credentials
2. System checks `students` table
3. Verify `portal_activated_at` is not null (account activated)
4. Verify password
5. Update `last_portal_login_at`
6. Create separate session (guards: web for staff, student for portal)
7. Redirect to `/portal/dashboard`

**Forgot Password:**
- Similar flow to staff password reset
- Email with reset link (or SMS with OTP if email not accessible)

### 6.3 Student Portal Permissions (Simplified)

**Students have fixed permissions (no role system):**
- View own profile and application details
- Upload documents to assigned checklists
- View own financial summary (invoices, payments)
- Communicate with stewardship pod (post comments, reply)
- View university/course information related to their application
- Access resource library (visa guides, pre-departure docs)
- View own timeline/activity history

**Alumni-Specific Permissions (when `student_status = 'Alumni'`):**
- Access alumni directory (opt-in)
- Submit testimonials
- Access referral system and track referrals
- Participate in alumni forum/community

**Students CANNOT:**
- View other students' data
- Edit financial records
- Approve/reject their own documents
- Access staff-only sections (settings, employee data, etc.)

---

## 7. SESSION & SECURITY MANAGEMENT

### 7.1 Session Configuration

**Session Lifetime:**
- Staff: 120 minutes idle timeout (configurable)
- Student Portal: 60 minutes idle timeout
- "Remember Me" extends to 30 days for staff, 14 days for students

**Concurrent Session Handling:**
- Allow multiple sessions per user (staff may be on desktop + mobile)
- Track active sessions in database
- User can view and revoke sessions from profile

**Automatic Logout:**
- After idle timeout, redirect to login with message: "Session expired for security"
- After business hours (optional): Force logout all staff at 11 PM (configurable, disabled by default)

### 7.2 Security Features

**IP Whitelisting (Optional, for high-security agencies):**
- Agency Owner can enable "Office IP Restriction"
- Staff can only login from registered IP ranges
- VPN/remote access requires exception approval

**Login Attempt Limiting:**
- Max 5 failed attempts per IP/email combination in 15 minutes
- After 5 failures: Lock account for 30 minutes (or until password reset)
- Send email alert to user: "Multiple failed login attempts detected"

**Suspicious Activity Detection:**
- Login from new device/location: Send email alert with session details
- Optional: Require email verification for new device (link in email)

**Account Lockout:**
- Branch Manager or HR can lock an employee's account (suspend login)
- Use case: Investigation, policy violation, pending termination
- Locked account cannot login, existing sessions invalidated

### 7.3 Activity Monitoring

**login_activities** Table (Security Audit)
- `id`, `user_id` (nullable), `email_attempted`, `login_type` (staff/student)
- `status` (success, failed, locked_out), `ip_address`, `user_agent`, `country_code` (from IP)
- `failure_reason` (invalid_password, account_inactive, account_locked, etc.)
- `created_at`

**Use Cases:**
- Security dashboard: "Show failed login attempts in last 24 hours"
- User profile: "Your recent login activity" (last 10 logins with device/location)
- Compliance audit: "Export all login records for employee X in date range"

---

## 8. PROFILE MANAGEMENT

### 8.1 Staff User Profile

**Profile Sections (Accessible via top-right avatar dropdown → "My Profile"):**

**1. Personal Information (Tab 1):**
- Editable: Phone, Present Address, Emergency Contact
- Read-only: Name, Email, Employee Code, NID (must request HR to change)
- Upload/Change Avatar
- Change Password (requires current password)

**2. Employment Details (Tab 2):**
- Read-only: Branch, Department, Designation, Joining Date, Reporting Manager
- Displays: Current Shift, Work Schedule

**3. Security & Sessions (Tab 3):**
- Change Password
- Enable/Disable 2FA (if implemented)
- View Active Sessions (list with device, location, last activity, "Revoke" button)
- Download Login Activity Report (last 90 days)

**4. Preferences (Tab 4):**
- Language: English / বাংলা
- Timezone (defaults to branch timezone)
- Email Notifications: Toggle categories (New Lead Assignment, Task Due Soon, Payment Received, etc.)
- SMS Notifications: Toggle On/Off
- Dashboard Widgets: Customize which widgets appear, order

**5. My Documents (Tab 5):**
- View documents uploaded during onboarding (Resume, NID, Certificates)
- Upload additional documents (Training Certificates, etc.)

### 8.2 Student Portal Profile

**Profile Sections (Accessible in Student Portal):**

**1. Personal Details:**
- Editable: Phone, WhatsApp, Current Address, Emergency Contact
- Read-only: Name, Email, Student Code, Date of Birth
- Upload/Change Photo

**2. Academic Background:**
- View: Education history, Test scores
- Request Edit: If incorrect, submit request to counselor

**3. Documents:**
- View all uploaded documents with status (Pending, Approved, Rejected)
- Download approved documents
- Upload new versions if rejected

**4. Security:**
- Change Password
- View Login Activity (last 10 logins)

**5. Preferences:**
- Language: English / বাংলা
- Notification Preferences: Email, SMS toggles

---

## 9. USER SEARCH & FILTERING

### 9.1 Global User Search (Staff)

**Location:** Top navigation bar, search icon

**Functionality:**
- Type in search box: "Sadia", "EMP-DKA-0042", "sadia@agency.com"
- Searches across: Name, Employee Code, Email, Phone, Designation
- Results dropdown shows:
  - Avatar + Name + Designation + Branch
  - Click to view profile or add to pod

**Advanced Search (Staff Directory Page):**
- Filters: Branch, Department, Role, Employment Status, Joining Date Range
- Sort: Name, Employee Code, Joining Date, Designation
- Export: Filtered list to Excel

### 9.2 Steward Selection Interface (Pod Assembly)

**Use Case:** When adding stewards to a lead/student/task

**Interface:**
1. Click "Add to Pod" or "Assign Stewards"
2. Modal opens with multi-select dropdown
3. Dropdown shows:
   - Grouped by: Branch > Department
   - Each user: Avatar + Name + Designation + Current Workload (badge: "12 active")
4. Search box filters list
5. Selected users appear as chips below dropdown
6. Each chip has role dropdown: Primary, Team Member, Observer, etc.
7. "Save" commits all stewardships

**Intelligent Suggestions:**
- If selecting for a student application to UK: Suggest counselors who have "UK" expertise (tagged in profile)
- If student from Dhaka branch: Default to showing Dhaka staff first

---

## 10. DELEGATION & TEMPORARY ACCESS

### 10.1 Delegation Feature (Out of Office)

**Use Case:** Counselor Sadia going on leave, delegates her students to colleague Fahim.

**Implementation:**

**delegations** Table
- `id`, `delegator_user_id` (Sadia), `delegate_user_id` (Fahim)
- `start_date`, `end_date`, `is_active`, `delegation_scope` (all/specific_students)
- `specific_stewardships` (JSON array of stewardship IDs if scope is specific)
- `created_at`, `updated_at`

**Delegation Flow:**
1. Sadia navigates to Profile → Delegation
2. Clicks "Create Delegation"
3. Form: Select Delegate (Fahim), Start Date, End Date
4. Scope: "All my students" or "Select specific students" (multi-select)
5. On save:
   - Delegation record created
   - Fahim receives notification: "Sadia delegated {X} students to you from {date} to {date}"
   - During delegation period:
     - Fahim sees delegated students in his dashboard under "Delegated to Me" section
     - Fahim can view/edit delegated students
     - Activities logged as: "Fahim Ahmed (on behalf of Sadia Islam) updated..."
   - After end date: Delegation auto-expires, Fahim loses access

**Auto-Delegation on Leave:**
- When HR approves Sadia's leave, system prompts: "Delegate your active work?"
- If yes, auto-creates delegation for leave period

---

## 11. ONBOARDING & OFFBOARDING WORKFLOWS

### 11.1 Employee Onboarding Checklist

**When new employee created, trigger:**

**onboarding_checklists** (Can use generic tasks + checklist template)
- Create project: "Onboarding - {Employee Name}"
- Add tasks (auto-assigned to HR Manager + Reporting Manager):
  1. Collect signed offer letter
  2. Collect NID copy and photo
  3. Create email account
  4. Assign desk and equipment
  5. System access setup (add to Meridian Unison)
  6. Add to communication channels
  7. Conduct orientation session
  8. Assign mentor/buddy
  9. Probation review scheduled (3 months out)

**Onboarding Dashboard (HR Manager view):**
- Shows all active onboarding projects
- Progress bar for each (tasks completed / total)
- Alerts for overdue tasks

### 11.2 Employee Offboarding Checklist

**When employee status changes to 'Resigned' or 'Terminated', trigger:**

**offboarding_checklists**
- Create project: "Offboarding - {Employee Name}"
- Tasks (assigned to HR + Branch Manager):
  1. Conduct exit interview
  2. Collect resignation letter / termination letter
  3. Transfer active students to other counselors (delegation made permanent)
  4. Revoke system access (set `is_active = false`, invalidate sessions)
  5. Collect company assets (laptop, ID card, keys)
  6. Settle final payroll (pending salary, leave encashment, provident fund)
  7. Issue clearance certificate
  8. Remove from email lists and communication channels
  9. Archive employee records

**Post-Offboarding:**
- Employee account marked `is_active = false`, `can_login = false`
- Employee still appears in historical data (timeline activities, commission reports)
- Employee profile shows banner: "Former Employee - Left on {date}"

---

## 12. ORGANIZATIONAL HIERARCHY VISUALIZATION

### 12.1 Org Chart (Agency Owner / HR Manager View)

**Page:** `/organization/chart`

**Display:**
- Visual tree diagram (using library like OrgChart.js or custom with Tailwind)
- Top: Agency Owner
- Second level: Branch Managers
- Third level: Department Heads under each branch
- Fourth level: Staff under each department
- Each node shows: Avatar, Name, Designation
- Click node: Quick view panel (contact, email, active stewardships count, "View Profile" button)

**Filters:**
- View by Branch (show only one branch's hierarchy)
- Collapse/Expand departments

### 12.2 Reporting Lines

**On Employee Profile:**
- Section: "Reporting Structure"
  - Reports To: {Manager Name} (clickable)
  - Direct Reports: List of employees reporting to this user (if any)

**Chain of Command:**
- Useful for escalation workflows
- Example: Task approval → If assigned user doesn't approve in 48 hours, escalate to their reporting manager

## The Complete Client Journey (Prospect → Lead → Visitor → Student → Alumnus)

---

## 1. THE CLIENT LIFECYCLE OVERVIEW

### 1.1 Journey Stages & Philosophy

The client journey in Meridian Unison is a **unidirectional, audited progression** through five distinct stages:

```
PROSPECT → LEAD → VISITOR → STUDENT → ALUMNUS
(Optional)  (Entry)  (Optional) (Core)    (Lifecycle)
```

**Stage Definitions:**

1. **Prospect** (Optional, Analytics-Focused)
   - Anonymous website visitor, tracked via session
   - Becomes Lead upon form submission or contact
   - Minimal data: IP, page views, referrer
   - **MVP Status:** Nice-to-have, can be Phase 2

2. **Lead** (The Entry Point)
   - Identified contact with intent to study abroad
   - Under active curation by Tele-Counselor pod
   - Can transition to: Visitor (appointment scheduled) OR Student (direct enrollment) OR Disqualified (dead end)

3. **Visitor** (The Physical Bridge)
   - Lead with confirmed in-person or online appointment
   - Managed through appointment lifecycle (scheduled → checked-in → consulted)
   - Can transition to: Student (enrolled) OR back to Lead (needs more nurturing)

4. **Student** (The Core Business Entity)
   - Enrolled client receiving services
   - Managed through application stages (documents → university → visa → departure)
   - Active revenue relationship
   - Can transition to: Alumnus (visa approved + departed)

5. **Alumnus** (The Lifetime Relationship)
   - Former student who completed journey
   - Source of testimonials, referrals, repeat business
   - Community member

**Critical Business Rules:**

- **No Backwards Movement:** A Student cannot revert to Visitor or Lead (data integrity)
- **Traceability:** Every entity maintains FK links to previous stage (`lead_id`, `visitor_id`)
- **Flexible Path:** Lead can skip Visitor stage and go directly to Student
- **Status Independence:** Within each stage, entity can have various statuses (e.g., Student can be "Active", "Withdrawn", "Deferred" but remains a Student record)

---

## 2. LEAD MANAGEMENT (THE GENESIS ENGINE)

### 2.1 Lead Capture Mechanisms

**A. Webform Capture (Primary)**

**Implementation:**
- Public-facing form on agency website: `/apply` or `/contact`
- Form fields (minimum):
  - Full Name (or First Name + Last Name)
  - Email
  - Phone (with country code selector, defaults to +880)
  - WhatsApp Number (optional, defaults to same as phone)
  - Interested Country (multi-select dropdown)
  - Preferred Intake (dropdown: Fall 2025, Spring 2026, etc.)
  - Message/Query (textarea, optional)
  - Consent checkbox: "I agree to be contacted" (required for GDPR-style compliance)
- Hidden fields captured automatically:
  - `utm_source`, `utm_medium`, `utm_campaign` (from URL params)
  - `referrer_url`, `landing_page`, `ip_address`, `user_agent`
- On submit:
  - AJAX POST to `/api/leads/webform`
  - Server validates, creates Lead record
  - Lead assigned to default "Intake Pod" (configured per branch)
  - Auto-reply email sent immediately
  - User sees success message: "Thank you! We'll contact you within 24 hours."
  - Optionally redirect to WhatsApp: "Chat with us now" (opens WhatsApp with pre-filled message)

**Form Embedding:**
- Agency can embed form on multiple pages (homepage, country-specific pages)
- Form has `landing_page` field to track which page converted

**B. Facebook Lead Ads Integration**

**Setup Workflow (Admin Interface):**
1. Navigate to Settings → Integrations → Facebook Lead Ads
2. Click "Connect Facebook"
3. OAuth flow: User logs into Facebook, grants permission to access Lead Ads
4. System retrieves list of active Lead Ad forms
5. For each form, admin clicks "Configure Mapping"
6. Visual field mapper:
   - Left column: Facebook fields (full_name, email, phone_number, country, etc.)
   - Right column: Meridian fields (first_name, last_name, email, phone, interested_countries, etc.)
   - Drag and drop to map, or use dropdowns
   - For name splitting: Map `full_name` → system auto-splits to first_name + last_name
   - For multi-value fields: Map `country` → `interested_countries` (array)
7. Set default values:
   - Lead Source: "Facebook Lead Ads"
   - Assigned Branch: Select branch
   - Assigned Pod: Select default stewardship pod
8. Save configuration, activate webhook

**Technical Implementation:**
- System generates unique webhook URL: `https://agency.meridian.com/webhooks/facebook/{unique_token}`
- Agency adds this URL to Facebook Lead Ads webhook settings
- When lead submitted on Facebook:
  - Facebook POSTs payload to webhook URL
  - System validates signature (security)
  - Extracts data based on saved mapping
  - Creates Lead record
  - Assigns to configured pod
  - Auto-reply sent (if Facebook provided email)
  - Activity logged: "Lead captured from Facebook Ad Campaign: {campaign_name}"

**C. Manual Lead Entry**

**Use Case:** Phone inquiry, walk-in inquiry (not ready for appointment)

**Workflow:**
1. Receptionist/Tele-Counselor clicks "Add Lead" button (always visible in navigation)
2. Quick-add modal or full form page (configurable)
3. Form fields (same as webform + additional):
   - Lead Source: Dropdown (Phone Inquiry, Walk-In, Referral, Email, Other)
   - If Referral: "Referred By" field (free text or search existing students)
   - Initial Notes: Quick notes from phone conversation
4. On save:
   - Lead created
   - Creator automatically added to stewardship pod as "Primary Curator"
   - Option: "Assign to colleague" checkbox → Opens pod assembly interface

**D. Email Parser (Inbound Email to Lead)**

**Setup:**
1. Agency creates dedicated email: `leads@agency.com`
2. In Settings → Integrations → Email Parser:
   - Enter email credentials (IMAP)
   - System polls inbox every 5 minutes (cron job)
3. When new email received:
   - Extract: Sender email, sender name, subject, body
   - Create Lead:
     - Email → lead.email
     - Sender name → attempt to parse first/last name
     - Subject + Body → lead.initial_notes
     - Lead Source: "Email Inquiry"
   - Assign to default Intake Pod
   - Mark email as read, optionally move to "Processed" folder
   - Send auto-reply: "Thank you, we've received your inquiry..."

**E. Import from CSV/Excel**

**Use Case:** Bulk lead import from event, education fair, purchased database

**Workflow:**
1. Navigate to Leads → Import
2. Download CSV template (with required columns)
3. Upload filled CSV
4. System validates:
   - Required fields present (name, email or phone)
   - Email format valid
   - Phone format valid
   - Duplicate check: "12 leads with matching email already exist, skip or update?"
5. Preview screen: Shows first 10 rows, total count
6. Map columns to fields (if not using template)
7. Select: Lead Source, Branch, Assigned Pod
8. Click "Import"
9. Background job processes (queued)
10. Email sent when complete: "{X} leads imported successfully, {Y} failed (download error log)"

**F. WhatsApp Integration (Future Enhancement, Not MVP)**

### 2.2 Lead Data Structure & Fields

**Core Fields (Already defined, expanded here):**

**Personal Information:**
- `first_name`, `last_name` (required)
- `email` (required, unique validation within agency)
- `phone` (required), `whatsapp_number` (optional)
- `preferred_contact_method` (Email, Phone, WhatsApp) - defaults to Email
- `date_of_birth` (optional at lead stage, required for student conversion)
- `gender` (optional)

**Location:**
- `current_address` (text)
- `city`, `country` (defaults to Bangladesh)

**Educational Background:**
- `highest_education` (dropdown: SSC, HSC, Bachelor's, Master's, Other)
- `institution_name` (optional)
- `graduation_year` (optional)
- `has_backlogs` (nullable boolean)

**Intent & Interest:**
- `interested_countries` (JSON array, multi-select: ['USA', 'UK', 'Canada', 'Australia'])
- `interested_intake` (dropdown: Fall 2025, Spring 2026, Fall 2026, etc.)
- `interested_course_level` (Bachelor's, Master's, PhD, Diploma, Language Course)
- `interested_field` (Engineering, Business, Medicine, Arts, IT, etc.)
- `budget_range` (Low: <10L BDT, Medium: 10-20L, High: >20L, Not Sure)

**Lead Management:**
- `lead_source` (Webform, Facebook, Walk-In, Phone, Referral, Email, Event, Import, Other)
- `source_details` (JSON: campaign_id, referrer_name, event_name, etc.)
- `lead_status` (New, Contacted, Qualified, Nurturing, Appointment Scheduled, Disqualified, Converted)
- `qualification_score` (0-100, calculated or manual override)
- `disqualification_reason` (text, required if status=Disqualified)
- `initial_notes` (captured from form or first contact)

**Engagement Tracking:**
- `first_contacted_at` (timestamp when first communication logged)
- `last_contacted_at` (timestamp of most recent communication)
- `contact_attempt_count` (increments with each outreach)
- `next_followup_at` (datetime for next scheduled follow-up)
- `response_received` (boolean - has lead responded to any outreach?)

**Conversion Tracking:**
- `converted_to_visitor_id` (nullable FK)
- `converted_to_student_id` (nullable FK)
- `converted_at` (timestamp)
- `conversion_type` (to_visitor, to_student_direct)

**System Fields:**
- `agency_id`, `branch_id`, `created_at`, `updated_at`, `deleted_at`
- `created_by_user_id` (who created this lead)

### 2.3 Lead Qualification System

**Purpose:** Prioritize high-intent leads, identify unqualified leads early.

**Qualification Criteria (Configurable Scoring):**

Default score calculation (Agency can customize weights):

| Criterion | Points | Logic |
|-----------|--------|-------|
| Has valid email | 10 | Email format valid |
| Has valid phone | 10 | Phone number format valid |
| Interested country specified | 15 | Not empty |
| Intake specified | 10 | Not "Not Sure" |
| Educational background provided | 15 | Highest education + institution |
| Budget indicated | 10 | Budget range selected |
| Responded to first contact | 20 | Response received within 48h |
| Booked appointment | 30 | Ultimate qualification signal |

**Score Ranges:**
- 0-30: Low Quality (likely unqualified or incomplete data)
- 31-60: Medium Quality (needs nurturing)
- 61-80: High Quality (ready for appointment)
- 81-100: Hot Lead (responded + booked or ready to book)

**Auto-Qualification Rules:**
- Score ≥ 70 → Auto-set status to "Qualified"
- Score < 30 AND no response in 7 days → Flag for review ("Consider disqualifying?")

**Manual Override:**
- Tele-Counselor can manually set qualification score
- Reason required for manual adjustment (logged in activity)

### 2.4 Lead List View (UI Specification)

**Page:** `/leads`

**Layout:**
- Header: 
  - Page title: "Leads" with count badge (e.g., "Leads (347)")
  - Primary action: "Add Lead" button (top-right)
  - Secondary actions: "Import", "Export", "Settings" (dropdown)

**Filter Panel (Left Sidebar, Collapsible):**
- Lead Status (multi-select checkboxes)
- Lead Source (multi-select)
- Branch (multi-select, Agency Owner only)
- Assigned Pod Member (multi-select user list)
- Interested Country (multi-select)
- Intake (multi-select)
- Qualification Score (range slider: 0-100)
- Created Date Range (date picker)
- Last Contact Date Range
- "My Leads Only" toggle (shows only stewarded leads)
- "Unassigned Leads" toggle (no stewards assigned)
- Apply Filters / Clear All buttons

**Main Content Area:**

**View Options (Toggle buttons):**
- List View (default)
- Kanban View (grouped by status)
- Grid View (cards)

**List View Table:**

| Column | Content | Sortable |
|--------|---------|----------|
| (Checkbox) | Multi-select for bulk actions | - |
| Lead ID | `LD-00347` (clickable, opens detail) | Yes |
| Name | Avatar (initials if no photo) + Full Name | Yes |
| Contact | Email (icon) + Phone (icon) + WhatsApp (icon if available) | - |
| Interest | Flag emoji + Countries, Course Level | - |
| Source | Badge (color-coded by source type) | Yes |
| Score | Progress bar (0-100) with number, color: red<30, yellow 30-60, green>60 | Yes |
| Status | Dropdown (inline editable for quick status change) | Yes |
| Pod | Stacked avatars (max 3 visible, +2 if more) | - |
| Last Contact | "2 days ago" (relative time, tooltip shows exact datetime) | Yes |
| Next Follow-up | "Tomorrow 10 AM" (red if overdue) | Yes |
| Created | "5 days ago" | Yes |
| Actions | Dropdown: View, Edit, Schedule Appointment, Disqualify, Delete | - |

**Aging Indicators:**
- Row background subtle color shift:
  - No contact in 3+ days: Light yellow
  - No contact in 7+ days: Light orange
  - Overdue follow-up: Light red
  - Contacted today: Light green (fades after 1 day)

**Bulk Actions (When rows selected):**
- Assign to Pod (opens multi-assign modal)
- Change Status (dropdown)
- Set Next Follow-up (date picker)
- Export Selected
- Delete Selected (confirmation required)

**Pagination:**
- 25/50/100 per page selector
- Standard pagination controls
- "Load More" option (infinite scroll toggle)

### 2.5 Lead Detail View (UI Specification)

**Page:** `/leads/{id}`

**Layout:** 3-column layout

**Left Column (30% width): Lead Summary Card**
- Profile photo (large circular avatar, click to upload)
- Full Name (editable inline)
- Lead Code (e.g., LD-00347)
- Lead Status (dropdown badge, change triggers modal for notes)
- Qualification Score (circular progress indicator)
- Lead Source badge
- Created date + "by {User Name}"

**Quick Actions (Icon buttons):**
- Send Email (opens email composer modal)
- Send SMS (opens SMS composer)
- Log Call (opens call log modal)
- Schedule Appointment (primary action button, full width, prominent)

**Stewardship Pod Section:**
- Header: "Curation Pod" with "Edit Pod" button
- List of stewards:
  - Avatar + Name + Role
  - Primary steward has star icon
- "Add to Pod" button

**Key Dates:**
- First Contact: {date or "Not contacted yet" in red}
- Last Contact: {date}
- Next Follow-up: {date} with "Set Reminder" button

**Center Column (45% width): Tabbed Interface**

**Tab 1: Timeline (Default Active)**
- Unified activity + communication stream
- Filters: All / Communications / Activities / Comments
- Items chronologically (newest first):
  - Communication logs (email sent, SMS sent, call logged) with expand/collapse
  - Status changes ("Status changed from New to Contacted by Sadia")
  - Field updates ("Interested country changed from UK to USA, Canada")
  - Comments/notes (with @mention support)
  - Stewardship changes ("Added to pod by Fahim")
- Comment box at top:
  - Rich text editor (basic formatting)
  - @mention dropdown (types @, shows pod members)
  - Attach file option
  - "Post Comment" button (with checkbox: "Notify all pod members")

**Tab 2: Details**
- Sub-tabs: Personal | Interest | Education
- **Personal Sub-tab:**
  - All contact fields (inline editable or edit mode toggle)
  - Address information
  - Preferred contact method
- **Interest Sub-tab:**
  - Interested countries (multi-select tags)
  - Intake preference
  - Course level, field of study
  - Budget range
  - Notes about preferences
- **Education Sub-tab:**
  - Highest education
  - Institution details
  - Graduation year
  - Academic performance (GPA, percentage)
  - Backlogs information
  - English test status (Taken, Scheduled, Not Taken)

**Tab 3: Communications ({count})**
- Filtered view of only communication items
- Group by type: Emails | SMS | Calls | Meetings
- Each item expandable
- "Log New Communication" button (opens dropdown: Email, SMS, Call, Meeting Note)

**Tab 4: Tasks ({count})**
- List of tasks related to this lead
- Quick add task (inline form)
- Task items with checkbox, assignee, due date
- Completed tasks collapsed by default

**Tab 5: Documents ({count})**
- Any documents uploaded (rare for leads, more common for students)
- Upload button

**Right Column (25% width): Context & Actions**

**Qualification Panel:**
- "Qualification Checklist" (visual checklist):
  - ✓ Contact information complete
  - ✓ Interest defined
  - ✗ Education background provided
  - ✗ Responded to outreach
  - ✗ Appointment booked
- "Calculate Score" button (recalculates based on latest data)
- Manual score override input (with reason field)

**Suggested Actions (Intelligent Prompts):**
Based on lead state, show contextual suggestions:
- "No contact in 5 days → Send follow-up email" (button: "Send Now")
- "High qualification score → Schedule appointment" (button: "Schedule")
- "Low score, no response → Consider disqualifying" (button: "Review")

**Recent Similar Leads:**
- "Leads with similar profile" (same country interest, similar background)
- Shows 3-5 similar leads (name, status, outcome)
- Purpose: Learn from past patterns

**Danger Zone (Collapsible):**
- Disqualify Lead (button, requires reason)
- Delete Lead (button, confirmation modal)
- Merge with Duplicate (if duplicate detection triggered)

### 2.6 Lead Status Workflow

**Status Lifecycle & Transitions:**

```
NEW → CONTACTED → QUALIFIED → APPOINTMENT SCHEDULED → CONVERTED
  ↓         ↓           ↓                ↓
  └─────────┴───────────┴────────> DISQUALIFIED
                        ↓
                   NURTURING (can loop back to CONTACTED)
```

**Status Definitions & Actions:**

**1. NEW**
- Default status on creation
- Triggers: Auto-reply email sent (if configured)
- SLA: Should be contacted within 24 hours
- Visual indicator: Blue badge
- Auto-action: After 24h, if still NEW, alert assigned pod

**2. CONTACTED**
- Set manually when first outreach logged (email sent, call made, SMS sent)
- Or auto-set when first communication logged
- Visual: Yellow badge
- Next step: Qualify or nurture

**3. QUALIFIED**
- Set manually by tele-counselor or auto-set when score ≥ 70
- Indicates lead is ready for appointment
- Visual: Green badge
- Next step: Schedule appointment or continue nurturing

**4. NURTURING**
- Lead needs more time/information before committing
- Set manually
- Visual: Orange badge
- Typical path: Back to CONTACTED after some time
- SLA: Follow-up scheduled, should not stay in nurturing > 30 days without activity

**5. APPOINTMENT SCHEDULED**
- Auto-set when appointment created from lead
- Visual: Purple badge with calendar icon
- This is a terminal status for Lead stage → Lead converts to Visitor

**6. CONVERTED**
- Auto-set when lead converts to Student (direct conversion, bypassing Visitor)
- Visual: Checkmark badge, green
- Terminal status, Lead record locked (read-only)

**7. DISQUALIFIED**
- Set manually with required reason
- Reasons (dropdown):
  - Not Financially Capable
  - Not Serious / Time Waster
  - Outside Service Area
  - Competitor / Spam
  - Duplicate Entry
  - Not Eligible (academic requirements)
  - Went with Another Agency
  - Other (free text required)
- Visual: Red badge
- Lead hidden from default list view (show only with filter)
- Can be re-qualified (status change back with reason)

**Status Change Modal:**
- When changing status (except auto-changes), modal appears:
  - Dropdown: New Status
  - Text area: Reason / Notes (required for Disqualified, optional for others)
  - Checkbox: "Set next follow-up" (shows date/time picker)
  - Checkbox: "Notify pod members"
  - Save button

### 2.7 Lead Assignment & Stewardship

**Default Assignment Rules (Configurable per Branch):**

**Settings:** Settings → Branches → {Branch} → Lead Assignment

**Options:**
1. **Round Robin:**
   - Assign to Tele-Counselor pod in rotation
   - System tracks last assigned user, assigns to next in sequence
   - Fair distribution

2. **Workload-Based:**
   - Assign to Tele-Counselor with lowest current active lead count
   - Prevents overload

3. **Expertise-Based:**
   - Tele-Counselors tagged with country expertise (USA, UK, Canada, etc.)
   - Lead interested in USA → Auto-assign to USA specialist
   - Fallback to Round Robin if no specialist available

4. **Manual Assignment Only:**
   - All new leads go to "Unassigned Pool"
   - Branch Manager distributes manually

**Stewardship Pod Assembly for Leads:**

**Typical Lead Pod Structure:**
- **Primary Curator** (Tele-Counselor): Main contact, responsible for qualification
- **Secondary Curator** (optional): Backup, assists with follow-ups
- **Observer** (optional): Branch Manager or team lead monitoring quality

**Pod Management:**
- Click "Edit Pod" on lead detail
- Modal shows current pod members
- Add/remove users
- Change roles
- Save → Activity logged, notifications sent

**Pod Notifications:**
- When added to pod: "You've been added to {Lead Name}'s curation pod as {Role}"
- When lead status changes: All pod members notified
- When lead inactive for 3 days: Primary curator reminded
- When lead disqualified: All pod members notified

### 2.8 Lead Nurturing & Follow-up System

**Follow-up Scheduler:**

**Setting Next Follow-up:**
- From lead detail, click "Set Next Follow-up"
- Modal:
  - Date picker (defaults to 3 days from now)
  - Time picker (optional)
  - Follow-up type: Call, Email, SMS, WhatsApp
  - Notes: Reminder note ("Discuss scholarship options")
  - Assign to: (defaults to current user, can assign to pod member)
- Save → Follow-up reminder created

**Follow-up Reminders:**
- System checks every 30 minutes for due follow-ups
- Sends notification to assigned user: "Follow-up due for {Lead Name}: {Notes}"
- Notification includes quick actions: Call Now, Send Email, Mark Complete, Snooze (reschedule)

**Follow-up Dashboard Widget:**
- On main dashboard: "My Follow-ups Today" widget
- Lists all leads with follow-up due today, grouped by time
- Click to open lead detail
- Quick mark as complete button

**Automated Nurture Sequences (Email Drip Campaigns):**

**Setup:** Settings → Automation → Nurture Sequences

**Example Sequence: "New Lead Welcome Series"**
1. Trigger: Lead created from webform
2. Action sequence:
   - Immediately: Send "Thank you for your interest" email
   - Day 2: Send "Study Abroad Guide" (PDF attached)
   - Day 5: Send "Success Stories from {Interested Country}"
   - Day 7: Send "Book your free consultation" (CTA to schedule appointment)
3. Stop condition: Lead books appointment OR lead disqualified OR lead unsubscribes

**Sequence Configuration:**
- Visual flowchart builder (drag-and-drop)
- Nodes: Trigger, Wait (X days), Send Email, Send SMS, End
- Branch logic: If lead opened email → Send follow-up A, else → Send follow-up B
- Detailed in (Workflow Automation)

### 2.9 Lead to Visitor Conversion (Appointment Scheduling)

**Trigger:** Tele-Counselor clicks "Schedule Appointment" button on lead detail

**Appointment Scheduling Modal:**

**Step 1: Appointment Details**
- Appointment Type: In-Person (default) / Online (generates Zoom/Google Meet link)
- Date: Calendar picker (shows counselor availability)
- Time: Time slot selector (based on branch working hours, 30-min intervals)
- Duration: Dropdown (30 min, 60 min, 90 min) - default 60 min
- Counselor Pod: Multi-select (defaults to suggesting counselors based on lead interest)
  - Shows each counselor's availability status (Available, Busy, Partially Available)
  - Select Primary Counselor (radio button on one)

**Step 2: Pre-fill Visitor Details**
- Auto-fills from lead data (name, email, phone, interests)
- Tele-Counselor can edit/add missing info
- Field: "Special Notes for Counselor" (e.g., "Very interested in scholarships")

**Step 3: Confirmation & Actions**
- Preview summary
- Checkbox: "Send confirmation email to visitor" (checked by default)
- Checkbox: "Send notification to counselor pod"
- Checkbox: "Add calendar invite (.ics file)"
- Button: "Schedule Appointment"

**On Confirmation:**
1. **Visitor Record Created:**
   - Data copied from lead
   - `lead_id` FK set
   - `visitor_status = 'Scheduled'`
   - `appointment_datetime` set

2. **Lead Record Updated:**
   - `lead_status = 'Appointment Scheduled'`
   - `converted_to_visitor_id` set
   - `converted_at` = now

3. **Calendar Event Created:**
   - Event in system calendar
   - Assigned to all counselor pod members
   - Reminder 30 min before (configurable)

4. **Stewardship Transferred:**
   - Lead's curation pod marked `is_active = false` (archived but visible in history)
   - New stewardship pod created for visitor (selected counselors)

5. **Notifications Sent:**
   - Email to visitor: "Your appointment is confirmed for {date} at {time} with {counselor names}"
     - Includes: Date, time, location/meeting link, preparation checklist, contact info
     - Calendar invite attached
   - Email to counselors: "New appointment scheduled: {Lead Name} on {date}"
   - In-app notifications to pod

6. **Activities Logged:**
   - On Lead timeline: "Appointment scheduled, converted to Visitor"
   - On Visitor timeline: "Visitor created from Lead {LD-00347}"

**Post-Scheduling:**
- User redirected to Visitor detail page
- Success message: "Appointment scheduled successfully!"

---

## 3. VISITOR & APPOINTMENT MANAGEMENT (THE BRIDGE)

### 3.1 The Visitor Entity

**Purpose:** Manage the critical in-person or online consultation phase.

**Visitor States & Lifecycle:**

```
SCHEDULED → CONFIRMED → CHECKED-IN → IN-PROGRESS → COMPLETED → CONVERTED
     ↓           ↓            ↓             ↓            ↓
     └───────────┴────────────┴─────────────┴────────────┴──> NO SHOW / CANCELLED
                                                           ↓
                                                      RESCHEDULED
```

**Status Definitions:**

- **SCHEDULED:** Appointment booked, awaiting confirmation/arrival
- **CONFIRMED:** Visitor confirmed they will attend (via SMS reply or call, optional)
- **CHECKED-IN:** Visitor arrived, receptionist marked check-in
- **IN-PROGRESS:** Counselor started consultation
- **COMPLETED:** Consultation finished, outcome recorded
- **CONVERTED:** Visitor enrolled as student
- **NO SHOW:** Visitor did not arrive, no prior cancellation
- **CANCELLED:** Visitor or agency cancelled before appointment
- **RESCHEDULED:** Original appointment cancelled, new appointment created

### 3.2 The Collaborative Chronograph (Calendar)

**Page:** `/calendar`

**View Modes:**

**A. Individual View**
- Shows single user's appointments
- User selector dropdown (defaults to logged-in user)
- Color-coded by appointment status

**B. Branch View**
- Shows all appointments for a branch
- Color-coded by assigned counselor (each counselor gets a color)
- Filter by counselor (multi-select)

**C. Pod View**
- Shows appointments for a specific pod/team
- Example: "UK Counseling Team" pod
- Shows combined availability and appointments

**Calendar Display Options:**
- Month view (default)
- Week view (detailed, shows time slots)
- Day view (hourly breakdown)
- Agenda view (list of upcoming appointments)

**Appointment Block (in calendar):**
- Time: 10:00 AM - 11:00 AM
- Visitor Name: Rahim Ahmed
- Pod: (Avatars of counselor pod)
- Status badge (color-coded)
- Click → Opens appointment quick-view popover
- Drag & drop to reschedule (if not checked-in yet)

**Quick-View Popover:**
- Visitor name + phone + email
- Appointment time
- Counselor pod
- Status
- Quick actions: View Full Detail, Check-In (if status=Scheduled/Confirmed), Cancel, Reschedule

**Creating Appointment from Calendar:**
- Click on empty time slot
- Quick-add modal:
  - Search existing lead (autocomplete) OR Enter new visitor details
  - Select counselor pod
  - Save → Creates visitor/appointment
- Or drag existing appointment to new slot (reschedule)

### 3.3 Visitor Check-In Process (The Arrival Protocol)

**Scenario:** Visitor arrives at branch office for 10 AM appointment.

**Receptionist Workflow:**

**Step 1: Search Visitor**
- Receptionist navigates to Dashboard or `/visitors/checkin`
- "Antechamber" widget shows today's scheduled appointments:
  - List view: Time | Visitor Name | Counselor Pod | Status | Actions
  - Sorted by appointment time
  - Highlighted: Appointments within next 30 minutes
- Receptionist searches by:
  - Visitor name (autocomplete)
  - Phone number
  - Appointment time
  - Visitor code

**Step 2: Check-In**
- Receptionist clicks "Check In" button next to visitor
- Confirmation modal (optional, can be disabled):
  - "Check in {Visitor Name} for {Time} appointment with {Counselor}?"
  - Button: "Confirm Check-In"
- On confirm:
  - `visitor_status = 'Checked In'`
  - `checked_in_at = now`
  - `checked_in_by = receptionist_user_id`
  - `waiting_time_minutes` starts calculating (difference between checked_in_at and consultation_started_at)

**Step 3: Notifications Triggered**
- **To all counselor pod members:**
  - In-app notification (toast): "{Visitor Name} has checked in and is waiting"
  - Desktop notification (if enabled)
  - Browser tab title flashes (if tab not active)
- **To primary counselor:**
  - More prominent notification (sound alert optional)
  - SMS (if configured): "Your 10 AM appointment {Visitor Name} is waiting"

**Step 4: Antechamber Widget Updates**
- Visitor row background changes to light green (checked-in)
- Shows live waiting timer: "Waiting 03:25" (minutes:seconds, updates every second)
- If waiting > 15 minutes: Background changes to yellow (alert)
- If waiting > 30 minutes: Background changes to red, Branch Manager notified

**Counselor View (Dashboard Widget):**
- Widget: "Waiting Visitors"
- Shows checked-in visitors assigned to user
- Sorted by check-in time (longest wait first)
- Each row:
  - Visitor name
  - Appointment time
  - Waiting duration (live updating, color-coded)
  - "Start Consultation" button

### 3.4 Consultation Process

**Step 1: Start Consultation**
- Counselor clicks "Start Consultation" from dashboard or visitor detail page
- System updates:
  - `visitor_status = 'In Progress'`
  - `consultation_started_at = now`
  - Activity logged: "{Counselor} started consultation"
- Notification to receptionist: "{Visitor} consultation in progress"

**Step 2: During Consultation**
- Counselor accesses visitor detail page (full information available)
- Can view lead history (if converted from lead)
- Takes notes in timeline (comments)
- May upload documents (e.g., visitor brought certificates)
- May create tasks (e.g., "Follow up on scholarship inquiry")

**Step 3: Complete Consultation**
- Counselor clicks "Complete Consultation" button
- Modal: "Consultation Outcome"
  - Outcome (required dropdown):
    - **Enrolled** (will convert to student)
    - **Follow-up Required** (needs more time/documents)
    - **Not Interested** (decided not to proceed)
    - **Considering Options** (comparing agencies)
    - **Deferred** (will decide later, maybe next intake)
  - Consultation Notes (rich text, required)
  - Next Steps (rich text, optional)
  - If outcome = "Enrolled": Checkbox "Convert to Student Now" (checked by default)
  - If outcome = "Follow-up Required": Set follow-up date/time
  - Save button

**On Save:**
- `visitor_status = 'Completed'`
- `consultation_ended_at = now`
- `consultation_duration_minutes = calculated`
- `outcome` stored
- `consultation_notes` stored
- Activity logged

**If "Convert to Student" checked:** Proceed to Student Conversion (Section 3.5)

**If Follow-up Required:**
- Visitor status stays "Completed" but not converted
- Follow-up reminder created
- Visitor can be contacted again, potentially rescheduled

### 3.5 Visitor to Student Conversion (The Conversion Ceremony)

**Trigger:** Counselor clicks "Convert to Student" (from outcome modal or visitor detail page)

**Student Creation Form (Modal or Full Page):**

**Pre-filled from Visitor:**
- Personal information (name, email, phone, DOB, gender, address)
- Interested country, intake, course level
- Lead/Visitor history

**Additional Required Fields:**
- **Service Information:**
  - Service Package: Dropdown (Standard Counseling, Premium, Application Only, Visa Only, etc.) - from services catalog
  - Destination Country: Dropdown (if multiple interests, select final choice)
  - Intake: Confirm or update
  - Course Level: Confirm
  - Field of Study: Dropdown or free text
  
- **Financial Information:**
  - Total Service Fee: Auto-filled from selected service package, editable
  - Payment Plan: Dropdown (Full Payment, Installment - 2 parts, Installment - 3 parts, Custom)
  - First Payment Amount: Number input (if installment, auto-calculates)
  - First Payment Due Date: Date picker (defaults to today)
  - Payment Method: Dropdown (Cash, bKash, Bank Transfer, Card, etc.)

- **Stewardship Pod:**
  - Pre-selected: Visitor's counselor pod
  - Editable: Add Application Manager, Finance Contact
  - Designate Primary Counselor (radio button)

**Optional Fields:**
- Passport Number (if available)
- English Test Status
- Referral Source (if referred by alumnus, select from dropdown)

**Step: Review & Convert**
- Preview panel shows summary
- Checkbox: "Generate welcome email" (checked)
- Checkbox: "Create onboarding tasks" (checked)
- Checkbox: "Generate first invoice" (checked)
- Button: "Convert to Student" (primary, prominent)

**On Conversion:**

1. **Student Record Created:**
   - All data transferred
   - `student_code` auto-generated: `STD-{BRANCH_CODE}-{YEAR}-{SEQUENTIAL}`
   - Example: `STD-DKA-2025-0123`
   - `visitor_id` FK set
   - `lead_id` FK set (if applicable)
   - `enrollment_date = today`
   - `student_status = 'Active'`
   - `current_stage = 'Document Collection'` (first stage)

2. **Visitor Record Updated:**
   - `visitor_status = 'Converted'`
   - `converted_to_student_id` set
   - `converted_at = now`
   - Record becomes read-only (historical reference)

3. **Stewardship Pod Created:**
   - Counselors from visitor pod transferred with roles
   - Additional stewards added (Application Manager, Finance Contact)

4. **Workflow Engine Triggers (if enabled):**
   - **Create Invoice:**
     - Invoice generated for first payment
     - Invoice amount = First Payment Amount
     - Due date = First Payment Due Date
     - Status = Unpaid
     - Stewards: Primary Counselor + Finance Contact
   - **Create Document Checklist:**
     - Project created: "Document Collection - {Student Name}"
     - Tasks created from template based on destination country:
       - Passport bio page
       - Academic transcripts
       - English test scorecard
       - Financial documents
       - SOP, LOR (if applicable)
     - Assigned to Application Manager + Primary Counselor
   - **Send Welcome Email:**
     - Template: "Welcome to {Agency Name}! Your journey begins..."
     - Includes: Student code, portal login link, next steps
     - Attached: Service agreement PDF (auto-generated)
   - **Create Portal Account:**
     - Student portal credentials created
     - Activation email sent

5. **Activities Logged:**
   - Visitor timeline: "Converted to Student {STD-DKA-2025-0123}"
   - Student timeline: "Student enrolled from Visitor {V-00234}, enrolled by {Counselor}"

6. **Notifications:**
   - All pod members: "New student enrolled: {Student Name}"
   - Finance team: "New invoice generated for {Student}"
   - Application Manager: "Document checklist assigned for {Student}"

**Post-Conversion:**
- User redirected to Student detail page
- Confetti animation plays (celebratory micro-interaction)
- Success message: "🎉 {Student Name} successfully enrolled!"

### 3.6 Alternative Conversion: Lead Directly to Student

**Scenario:** Walk-in lead who enrolls immediately, or returning client skipping consultation.

**Trigger:** From lead detail page, button "Convert to Student" (bypasses Visitor stage)

**Confirmation Modal:**
- "Skip Visitor Stage and Convert Directly to Student?"
- Warning: "This action cannot be undone. A visitor record will not be created."
- Checkbox: "I confirm this lead is ready for enrollment"
- Buttons: Cancel, Proceed

**On Proceed:**
- Same student creation form as Section 3.5
- Difference: `visitor_id` remains NULL
- Lead updated: `converted_to_student_id` set, `conversion_type = 'direct'`
- All other workflows identical

**Use Case Tracking:**
- Activity log distinguishes: "Student created from Lead (direct conversion, no appointment)"
- Reporting can track: How many students came via appointment vs. direct?

### 3.7 Visitor List & Management

**Page:** `/visitors`

**Similar to Lead list, with visitor-specific columns:**

**List View Table:**

| Column | Content |
|--------|---------|
| Visitor ID | V-00234 |
| Name | Avatar + Name |
| Appointment Date/Time | "Tomorrow 10:00 AM" (highlighted if today) |
| Counselor Pod | Stacked avatars |
| Status | Badge (Scheduled, Checked In, In Progress, Completed, etc.) |
| Checked In | "15 min ago" or "-" if not checked in |
| Waiting Time | Live timer if checked-in, "-" otherwise |
| Outcome | (if completed) |
| Actions | Check In, Start Consultation, Complete, Reschedule, Cancel, Convert to Student |

**Filters:**
- Status, Counselor, Branch, Appointment Date Range, Outcome (for completed)

**Kanban View (grouped by status):**
- Columns: Scheduled | Checked-In | In Progress | Completed
- Drag-drop to change status (with confirmation)

---

## 4. STUDENT MANAGEMENT (THE WAR ROOM)

### 4.1 Student Entity Deep Dive

**(Core fields already defined, additional context here)**

**Student Stages (Journey Within Student Status):**

The student's journey from enrollment to departure is tracked via `current_stage`:

1. **Document Collection:** Gathering required documents
2. **University Application:** Applying to universities
3. **Offer Received:** University acceptance received
4. **Visa Application:** Applying for student visa
5. **Visa Approved:** Visa granted
6. **Pre-Departure:** Preparing for travel (tickets, accommodation, etc.)
7. **Traveled:** Student has departed (transitions to Alumni status)

**Parallel Status Tracking:**

- `student_status` (overall state): Active, On Hold, Withdrawn, Deferred, Visa Rejected, Alumni
- `current_stage` (process step): Where they are in the journey
- `payment_status` (financial): Not Paid, Partially Paid, Fully Paid, Refunded

### 4.2 The Student War Room (Detail Page UI)

**Page:** `/students/{id}`

**Layout: Enhanced 3-column**

**Header (Full Width):**
- Left: Student avatar (large) + Name + Student Code
- Center: Status badges (Student Status, Current Stage, Payment Status)
- Right: Primary action buttons:
  - "Quick Actions" dropdown (Send Email, SMS, Log Call, Upload Document, Create Task)
  - "Change Stage" button (prominent)
  - "More" dropdown (Edit Details, Change Status, Transfer Branch, Archive)

**Stewardship Pod Header (Full Width, Below Main Header):**
- Label: "Success Pod"
- Primary Counselor: Large avatar + name + role badge ("Primary")
- Other Pod Members: Medium avatars in row + names on hover + roles
- "Edit Pod" button (icon)

**Left Column (25%): Student Summary**

**Personal Information Card:**
- Email (with "Send Email" icon)
- Phone (with "Call" icon, opens call log modal)
- WhatsApp (with WhatsApp icon, opens web.whatsapp.com in new tab)
- Date of Birth (shows age)
- Gender
- Passport Number (if entered)
- Passport Expiry (shows "Expires in 8 months" with color: green >12mo, yellow 6-12mo, red <6mo)

**Academic Background Card:**
- Highest Education
- Institution
- GPA / Percentage
- English Test: IELTS 7.0 (if taken)
- Backlogs: Yes (2) / No

**Application Information Card:**
- Destination Country (flag emoji)
- Intake: Fall 2025
- Course Level: Master's
- Field: Computer Science
- Preferred Universities: (list or "View All" link)

**Financial Summary Card:**
- Total Service Fee: ৳ 1,50,000
- Total Paid: ৳ 50,000 (green)
- Total Due: ৳ 1,00,000 (red if overdue invoice exists)
- Progress bar (33% paid)
- "View Invoices" link

**Key Dates Card:**
- Enrolled: 15 Jan 2025
- Expected Departure: Sept 2025
- Days Since Enrollment: 45 days
- Next Follow-up: (if scheduled)

**Quick Stats:**
- Documents: 8/12 Submitted
- Tasks: 3 Pending, 12 Completed
- Last Activity: 2 hours ago

**Center Column (50%): The Unified Timeline (The Scroll of Truth)**

**This is the heart of the Student War Room.**

**Timeline Header:**
- Title: "Timeline"
- Filters (Icon buttons, toggle on/off):
  - All (default)
  - Communications (email, SMS, call icons)
  - Documents (file icon)
  - Tasks (checkmark icon)
  - Payments (money icon)
  - Status Changes (flag icon)
  - Comments (chat icon)
- Search timeline (text input, searches within timeline content)
- "Load More" at bottom (infinite scroll)

**Timeline Item Types:**

**1. Comment / Internal Discourse:**
- User avatar (left)
- User name + role + timestamp
- Comment body (rich text, rendered HTML)
  - @mentions highlighted, clickable
- Actions: Reply, Edit (if own comment), Delete (if own)
- Replies nested (indented, threaded)

**2. Communication Log:**
- Icon (email/SMS/phone) + Type badge
- Timestamp + Initiated by user
- Expandable:
  - Collapsed: "Email sent to student: {Subject}"
  - Expanded: Full email body, from/to, status (Sent, Delivered, Opened)
- Actions: View Full, Reply (opens composer)

**3. Document Upload:**
- File icon + Document name
- Uploaded by: {User or Student}
- Status badge (Pending, Approved, Rejected)
- Actions: Download, Preview (if PDF/image), Approve, Reject

**4. Status Change:**
- Flag icon
- "{User} changed {field} from {old} to {new}"
- Example: "Sadia Islam changed Current Stage from Document Collection to University Application"
- Reason (if provided)

**5. Task Activity:**
- Checkbox icon
- "{User} completed task: {Task Title}"
- Or: "Task '{Task Title}' assigned to {User}"
- Link to task detail

**6. Payment Recorded:**
- Money icon (green)
- "Payment received: ৳ 25,000 via bKash"
- Invoice link, receipt number
- Recorded by: {User}

**7. Application Milestone:**
- Trophy icon
- "Applied to University of Toronto"
- "Offer received from University of Manchester"
- "Visa application submitted"

**8. System Event:**
- Gear icon
- "Student created from Visitor V-00234"
- "Invoice auto-generated: INV-00567"
- "Welcome email sent"

**Comment Composer (Pinned at Top of Timeline):**
- User's avatar
- Text area: "Add a comment or update..." (expands on focus)
- Formatting toolbar (bold, italic, list, link)
- @mention: Type @ to trigger user dropdown (searches all pod members + other staff)
- Attach file button (uploads to student documents)
- Visibility dropdown: Internal (staff only) / Student Visible (shows in student portal)
- "Post" button
- Checkbox: "Notify all pod members via email"

**Timeline Loading:**
- Initial load: Last 50 items
- Scroll down: Load more (paginated, 50 at a time)
- Scroll to top: "New activity" banner if real-time updates available (Livewire polling)

**Right Column (25%): Context Panels**

**Current Stage Panel:**
- Large badge: Current Stage (e.g., "University Application")
- Stage progress indicator:
  - List of all stages
  - Completed stages: Checkmark (green)
  - Current stage: Highlighted (blue)
  - Future stages: Grayed out
- "Change Stage" button (opens modal)

**Change Stage Modal:**
- Dropdown: Select new stage
- Text area: Reason / Notes (required if moving backwards)
- Date picker: Effective date (defaults to today)
- Checkbox: "Notify pod members"
- Checkbox: "Create tasks for new stage" (if stage templates configured)
- Save button
- On save: Status changed, timeline updated, workflows triggered

**Pending Tasks Panel:**
- List of incomplete tasks assigned to this student
- Each task: Checkbox, Title, Assignee avatar, Due date
- Click checkbox: Mark complete (inline)
- "View All Tasks" link (opens Tasks tab)
- "Add Task" button (inline quick-add)

**Recent Documents Panel:**
- Last 5 uploaded documents
- File name, upload date, status badge
- Quick actions: Download, Approve (if pending)
- "View All Documents" link

**Active Invoices Panel:**
- List of unpaid/partially paid invoices
- Each: Invoice number, amount, due date, amount paid
- Overdue invoices highlighted red
- "Record Payment" quick button (opens payment modal)
- "View All Invoices" link

**Suggested Actions (Intelligent):**
- Based on student state:
  - "3 documents pending approval → Review documents"
  - "Invoice overdue by 5 days → Follow up on payment"
  - "No activity in 7 days → Reach out to student"
  - "Current stage 'Visa Application' for 45 days → Check visa status"

**Bottom Tabs (Full Width, Below 3 Columns):**

**Tab 1: Overview (Default, shows the 3-column layout above)**

**Tab 2: Documents**
- Organized view of all documents
- Group by category: Passport, Academic, Financial, Application Documents, Visa Documents, Other
- Each category expandable
- Document list table:
  - Thumbnail (if image/PDF)
  - File name
  - Category
  - Uploaded by
  - Upload date
  - Version (if multiple versions)
  - Status
  - Actions: Download, Preview, Approve, Reject, Request Replacement, Delete
- "Upload Document" button (opens upload modal)
- Filter: By status, by category, by date range

**Tab 3: Applications**
- List of university applications
- Each application card:
  - University name + logo
  - Course name
  - Application status (Draft, Submitted, Offer Received, Rejected, Accepted, Deferred)
  - Application date, decision date
  - Assigned Application Manager (from pod)
  - Quick actions: View Detail, Update Status, Upload Documents
- "Add Application" button
- Detailed in (Application Orchestration)

**Tab 4: Financials**
- Sub-tabs: Invoices | Payments | Commission
- **Invoices Sub-tab:**
  - List of all invoices (paid and unpaid)
  - Table: Invoice #, Date, Description, Amount, Paid, Due, Status, Actions
  - "Create Invoice" button
- **Payments Sub-tab:**
  - List of all payment transactions
  - Table: Date, Amount, Method, Invoice, Receipt #, Recorded By
  - "Record Payment" button
- **Commission Sub-tab:**
  - Shows commission calculation for this student (once visa approved)
  - Breakdown by pod member with percentages
  - Status: Pending, Claimed, Paid
  - Detailed in (Finance)

**Tab 5: Tasks & Projects**
- List of all tasks related to student
- Filters: Status (Pending, Completed), Assigned to, Due date
- Grouped view: By project (if tasks part of projects like "Document Checklist")
- Task table: Checkbox, Title, Assigned to, Due date, Priority, Status
- "Create Task" button

**Tab 6: Communications**
- Filtered timeline showing only communication items
- Sub-filters: Emails, SMS, Calls, Meetings
- Each expandable
- "Compose Email" / "Send SMS" buttons

**Tab 7: History & Audit**
- Full audit log (all activities, including field changes)
- Filterable by: Date range, User, Event type
- Export option (CSV/PDF)
- Shows: Timestamp, User, Action, Old Value, New Value, IP Address

**Tab 8: Family/Contacts**
- List of associated contacts (from `student_contacts` table)
- Each contact card: Name, Relationship, Phone, Email, Is Primary, Is Financial Contact
- "Add Contact" button
- Use case: Father handles finances, mother emergency contact, guardian in destination country

### 4.3 Student List View

**Page:** `/students`

**Similar structure to Leads, with student-specific features:**

**Filters:**
- Student Status, Current Stage, Payment Status
- Branch, Destination Country, Intake
- Counselor Pod Member
- Date Range (Enrollment date, Expected departure)
- Service Type
- Visa Status (Pending, Approved, Rejected)

**List Columns:**
- Student Code
- Name + Avatar
- Destination Country (flag)
- Intake
- Current Stage (badge)
- Payment Status (progress bar: ৳ X / ৳ Y)
- Primary Counselor
- Enrollment Date
- Last Activity
- Actions (Quick view, Edit, View Detail)

**Bulk Actions:**
- Assign to pod
- Change stage (bulk update)
- Send email campaign (select students, send mass email)
- Export selected

**Views:**
- List (default)
- Kanban (group by Current Stage)
- Cards (grid of student cards with key info)

**Saved Views (Custom Filters):**
- "My Students" (stewarded by logged-in user)
- "Pending Documents" (stage = Document Collection, >7 days)
- "Payment Overdue" (due amount > 0, invoice overdue)
- "Visa Stage" (stage = Visa Application or Visa Approved)
- User can save custom filters as named views

---

## 5. ALUMNI MANAGEMENT (THE LIFETIME RELATIONSHIP)

### 5.1 Student to Alumni Transition

**Trigger:** Manual status change or automatic on criteria

**Manual Transition:**
- From student detail, counselor clicks "Mark as Alumni"
- Modal: "Convert to Alumni Status?"
  - Actual Departure Date (date picker, required)
  - Current University (text input)
  - Current Country (dropdown, defaults to destination country)
  - Course Name (text input)
  - Notes (optional)
  - Checkbox: "Send alumni welcome email"
  - Checkbox: "Add to alumni network"
  - Save button

**On Transition:**
- `student_status = 'Alumni'`
- `actual_departure_date` set
- Alumni-specific fields updated
- Activity logged: "Student transitioned to Alumni status"
- Alumni welcome email sent (if checked)
- Alumni portal features unlocked (referral system, community, testimonials)

**Automatic Transition (Optional Workflow):**
- Trigger: Current Stage changed to "Traveled"
- Auto-sets status to Alumni
- Prompts counselor to fill additional details

### 5.2 Alumni Features

**Alumni Portal Access:**
- Same login as student portal
- Additional menu items appear:
  - Alumni Community (forum/network)
  - Submit Testimonial
  - Referral Dashboard
  - Success Stories

**Referral System:**
- Each alumnus has unique referral link: `https://agency.com/apply?ref={alumni_code}`
- When new lead signs up via this link:
  - Lead record captures `referred_by_student_id`
  - Activity logged: "Lead referred by {Alumnus Name}"
  - If lead converts to student:
    - Alumnus credited
    - Optional: Referral reward (discount, cash back, gift) - configurable
- Alumni Referral Dashboard:
  - Shows: Total referrals, Conversions, Pending, Rewards earned
  - List of referred leads with status

**Testimonial Engine:**
- Alumni navigates to "Submit Testimonial" in portal
- Form:
  - Your experience (rich text area)
  - Rating (5 stars)
  - University attended
  - Course
  - Graduation year
  - Upload photo (optional)
  - Consent to publish on website
  - Submit button
- On submit:
  - Testimonial saved in database
  - Status: Pending Approval
  - Notification to Marketing Manager
  - Marketing Manager reviews, approves/rejects
  - If approved: Testimonial flagged "Ready for Website"
  - Marketing Manager can copy HTML/text for website use

**Alumni Community (Simple Forum):**
- Categories: By country (USA Alumni, UK Alumni, Canada Alumni, etc.)
- Threads: Alumni can post questions, experiences, tips
- Moderation: Staff can moderate, pin important threads
- Search functionality

**Staff View: Alumni Management:**
- Alumni list (filterable by university, country, graduation year, referral activity)
- Alumni can be tagged: "Potential Ambassador", "Active Referrer", "Testimonial Provider"
- Communication: Send alumni newsletters, event invitations

---

## 6. CROSS-JOURNEY FEATURES

### 6.1 Duplicate Detection

**On Lead Creation:**
- System checks for duplicates (matching email or phone)
- If found: "Potential duplicate detected: {Existing Lead Name} (LD-00234)"
- Options:
  - View Existing (opens in new tab)
  - Create Anyway (if false positive)
  - Merge (if confirmed duplicate)

**Merge Flow:**
- Select primary record (keeps this ID)
- Select secondary record (will be archived)
- Preview: Shows field-by-field comparison
- Choose which values to keep for conflicting fields
- Merge stewardships (combine pods)
- Merge timelines (secondary timeline appended to primary)
- Confirm merge
- Secondary record soft-deleted, marked as "Merged into {Primary ID}"

### 6.2 Data Export & Reporting

**Export Options (from list views):**
- Export All (respects current filters)
- Export Selected (checked rows)
- Format: CSV, Excel, PDF
- Choose columns to include

**Scheduled Exports:**
- Settings: Create recurring export
- Example: "Export all students enrolled this month, send to owner@agency.com, every 1st of month"

## Application Orchestration, Document Management & Task/Project Systems

---

## 1. APPLICATION ORCHESTRATION (THE KANBAN ENGINE)

### 1.1 Application Entity & Structure

**Purpose:** Track each university application a student submits as a distinct, manageable entity.

**applications** Table

**Core Fields:**
- `id`, `agency_id`, `branch_id`, `student_id` (FK - one student can have multiple applications)
- `application_code` (auto-generated: `APP-{STUDENT_CODE}-{SEQ}` e.g., `APP-STD-DKA-2025-0123-01`)

**University & Course:**
- `university_id` (FK to universities)
- `course_id` (FK to courses)
- `intake_season` (Fall, Spring, Summer)
- `intake_year` (2025, 2026)
- `course_level` (Bachelor's, Master's, PhD, Diploma)
- `specialization` (specific field within course)

**Application Details:**
- `application_status` (Draft, Document Preparation, Submitted, Under Review, Interview Scheduled, Offer Received, Offer Accepted, Offer Rejected, Waitlisted, Rejected, Withdrawn)
- `application_stage` (for Kanban visualization - explained below)
- `application_type` (Direct, Through Agent, Online Portal)
- `application_fee_paid` (boolean)
- `application_fee_amount`, `application_fee_currency`
- `application_fee_payment_date`

**Important Dates:**
- `application_start_date` (when application process began)
- `submission_date` (when application submitted to university)
- `decision_date` (when university made decision)
- `offer_expiry_date` (deadline to accept offer)
- `course_start_date` (expected program start)

**Outcome & Documents:**
- `offer_type` (Conditional, Unconditional, null if no offer)
- `offer_conditions` (rich text: e.g., "Submit final IELTS 6.5 by May 1")
- `rejection_reason` (text, if rejected)
- `offer_letter_document_id` (FK to documents)
- `acceptance_letter_document_id` (FK)

**Financial (University Fees):**
- `tuition_fee_amount`, `tuition_fee_currency`
- `scholarship_offered` (boolean)
- `scholarship_amount`, `scholarship_type` (Merit, Need-Based, etc.)
- `deposit_required` (boolean), `deposit_amount`, `deposit_paid_date`

**Tracking:**
- `portal_username`, `portal_password` (encrypted - university application portal credentials)
- `application_reference_number` (university's tracking number)
- `notes` (internal notes, rich text)
- `priority` (Low, Normal, High, Urgent)

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**Relationships:**
- Applications use stewardships (pod managing this specific application)
- Applications have tasks (checklist items)
- Applications have document requirements (mapped from university requirements)

### 1.2 Application Stages (Kanban Columns)

**The application journey visualized as a Kanban board with stages:**

**Stage 1: Document Preparation**
- Application created, gathering required documents
- Preparing SOP, LOR, transcripts
- Application fee not yet paid

**Stage 2: Ready to Submit**
- All documents collected and approved
- Application form filled
- Application fee paid
- Awaiting final review before submission

**Stage 3: Submitted**
- Application submitted to university
- Waiting for university acknowledgment
- Tracking application status

**Stage 4: Under Review**
- University acknowledged receipt
- Application under evaluation
- May include interview stage

**Stage 5: Decision Received**
- University made decision (offer or rejection)
- If offer: Evaluating terms
- If rejection: Considering alternatives

**Stage 6: Offer Accepted**
- Student accepted offer
- Paid deposit (if required)
- Proceeding to visa stage

**Stage 7: Closed**
- Application process complete (accepted or rejected)
- Archived for reference

**Flexible Configuration:**
- Agency can customize stage names, order, and count
- Settings → Application Management → Stages
- Each stage can have:
  - Required checklist before moving to next stage
  - Auto-notification triggers
  - SLA (Service Level Agreement) time limits

### 1.3 Application Kanban Board (UI Specification)

**Page:** `/applications` or `/students/{id}/applications` (student-specific view)

**Header:**
- Title: "Application Pipeline"
- View toggles: 
  - "All Applications" (agency-wide, Agency Owner only)
  - "Branch Applications" (Branch Manager default)
  - "My Applications" (shows applications where user is steward)
- Filter button (opens filter sidebar)
- "New Application" button

**Filter Sidebar (Collapsible):**
- Student (search/select)
- Branch (multi-select)
- Destination Country
- Intake (season + year)
- University
- Course Level
- Application Status
- Priority
- Assigned Pod Member
- Created Date Range
- Submission Date Range
- Apply Filters / Clear

**Kanban Board:**

**Column Layout:**
- Horizontal scrollable columns (one per stage)
- Each column:
  - **Header:**
    - Stage name
    - Card count badge (e.g., "Under Review (12)")
    - Column color indicator (customizable)
    - "+" button (quick-add application to this stage)
    - "⋮" menu (collapse column, edit stage settings)
  - **Body:**
    - Scrollable list of application cards
    - Drag-and-drop enabled

**Application Card (in Kanban column):**

**Card Layout (Compact):**
- **Header Row:**
  - University logo (small, left)
  - University name (truncated if long)
  - Priority indicator (colored dot: red=urgent, yellow=high, blue=normal, gray=low)
  - "⋮" menu (View, Edit, Delete)
- **Student Info:**
  - Student avatar + name (clickable, opens student detail in modal or new tab)
  - Student code (small, gray text)
- **Course Info:**
  - Course name (truncated)
  - Intake badge: "Fall 2025"
- **Key Dates:**
  - Icon + "Submitted: 15 Jan" or "Due: 20 Feb" (depending on stage)
  - If deadline approaching (< 7 days): Text turns red
- **Status Indicators:**
  - Document completion: "8/10 docs" with mini progress bar
  - Task completion: "3/5 tasks" with checkmark icon
- **Stewardship Pod:**
  - Small stacked avatars (max 2 visible, +N if more)
- **Footer:**
  - Days in current stage: "5 days" (turns orange if > SLA limit)
  - Comments count: "3" (chat icon)
  - Attachment count: "12" (paperclip icon)

**Card Interaction:**
- Click anywhere on card: Opens application detail modal (quick view)
- Drag card: Smooth animation, drop into another column to change stage
- Hover: Card slightly elevates (shadow effect)

**Drag & Drop Behavior:**
- Grab card from one column
- Hover over target column (column highlights)
- Drop into column
- Confirmation modal (if required for stage):
  - "Move {Application} to {New Stage}?"
  - If moving to "Submitted": "Confirm submission date: [Date Picker]"
  - If moving to "Offer Accepted": "Record deposit payment? [Yes/No]"
  - Text area: "Reason / Notes" (optional)
  - Save button
- On save:
  - `application_stage` updated
  - Activity logged: "{User} moved application to {Stage}"
  - If stage change triggers workflow: Execute (e.g., send notification to student)
  - Card animates to new position

**Board Controls (Top Right):**
- Search applications (text input, searches student name, university, course)
- Group By dropdown: None (default) / Student / University / Intake / Priority
- Sort cards dropdown: Created Date / Submission Date / Priority / Student Name
- View density toggle: Compact (default) / Comfortable / Spacious

**Empty Column State:**
- If no cards in column: "No applications in this stage"
- Illustration or icon
- "Add Application" button

**Kanban Limits (Optional, Configurable):**
- WIP (Work In Progress) limits per column
- Example: "Under Review" max 20 applications
- If limit reached, column header shows warning: "20/20 FULL"
- Prevents drag-drop into full column (encourages processing backlog)

### 1.4 Application Detail View (Modal or Full Page)

**Trigger:** Click on application card, or navigate directly `/applications/{id}`

**Layout: Modal (Quick View) or Full Page (Detailed View)**

**Header:**
- University logo + name
- Course name
- Application code
- Stage badge (current stage, color-coded)
- Status badge (application status)
- Priority dropdown (change inline)
- Close/Back button

**Stewardship Pod (Below Header):**
- Label: "Application Team"
- Pod members with roles:
  - Primary Counselor
  - Application Manager (primary responsible for this application)
  - Document Officer
  - Observer
- "Edit Pod" button

**Tab Navigation:**

**Tab 1: Overview (Default)**

**Two-Column Layout:**

**Left Column:**

**Application Information Card:**
- University: {Name} (link to university detail)
- Course: {Full Course Name}
- Course Level: Master's
- Specialization: Data Science
- Intake: Fall 2025
- Application Type: Direct / Through Agent / Online Portal
- Application Fee: $100 (Paid ✓ on 12 Jan) or (Unpaid ✗)
- Application Reference #: UofT-2025-123456

**Important Dates Card:**
- Application Started: 10 Jan 2025
- Submission Deadline: 15 Mar 2025 (45 days remaining - color-coded)
- Submitted On: (if submitted)
- Decision Expected By: (if known)
- Decision Received On: (if decided)
- Offer Expiry: (if offer received)
- Course Start Date: Sept 2025

**Financial Details Card:**
- Tuition Fee: CAD $45,000/year
- Scholarship: Yes - Merit Scholarship CAD $10,000
- Net Fee: CAD $35,000/year
- Deposit Required: CAD $5,000 (Paid ✓ on 20 Feb)

**Outcome Card (if decision received):**
- Offer Type: Conditional
- Conditions: 
  - Submit final IELTS 6.5 overall by May 1
  - Submit final transcripts by June 1
- Offer Letter: [Download] [View]
- Acceptance Deadline: 1 Apr 2025
- Action buttons:
  - Accept Offer (if not yet accepted)
  - Reject Offer
  - Request Extension

**Right Column:**

**Progress Checklist Card:**
- Visual checklist of application stages
- Each stage: Checkmark (completed), Current (highlighted), Future (gray)
- Progress bar showing % complete

**Document Requirements:**
- List of required documents for this application
- Each item:
  - Document name (e.g., "Academic Transcripts")
  - Status: Not Uploaded / Pending Review / Approved / Rejected
  - Uploaded by: {User/Student}
  - Upload date
  - Actions: Upload, Approve, Reject, Request Revision
- "Upload Document" button

**Tasks for This Application:**
- List of tasks specific to this application
- Each task: Checkbox, Title, Assignee, Due date
- Quick add task (inline)

**Notes & Updates:**
- Internal notes section
- Rich text area for counselor to log updates
- Previous notes listed with timestamp and author
- "Add Note" button

**Tab 2: Timeline**
- All activities related to this application
- Similar to student timeline but filtered to this application
- Communication logs (emails to university, follow-ups)
- Status changes
- Document uploads
- Comments

**Tab 3: Documents**
- All documents associated with this application
- Organized by requirement category:
  - Academic Documents
  - Personal Documents
  - Financial Documents
  - Application Forms
  - Correspondence (offer letters, emails from university)
- Upload interface
- Document approval workflow (detailed in Section 2)

**Tab 4: Tasks & Checklist**
- Complete task list for this application
- Grouped by status: Pending / In Progress / Completed
- Can create task templates per university (e.g., "Toronto application checklist" auto-creates 15 tasks)

**Tab 5: Communication**
- Emails sent to university
- Emails from university (if forwarded/logged)
- Portal messages (if captured)
- Call logs to university admissions
- "Send Email to University" button (opens template)

**Tab 6: Financial**
- Application fee payment details
- Deposit payment details
- Tuition fee breakdown
- Scholarship details
- Invoices related to this application (if agency charges per application)

**Application Actions (Floating Action Bar or Top Right):**
- Change Stage (dropdown, changes Kanban column)
- Update Status (dropdown)
- Upload Document
- Create Task
- Send to Student (share application status via email/portal)
- Print Summary (PDF export of application details)
- Delete Application (confirmation required)

### 1.5 Creating a New Application

**Trigger:** From student detail page → Applications tab → "Add Application" button
Or from Kanban board → "New Application" button

**Application Creation Wizard (Multi-Step Form):**

**Step 1: Select Student**
- If coming from student page: Pre-selected, read-only
- If from Kanban: Search/select student (autocomplete dropdown)
- Shows student basic info (name, code, destination preference)

**Step 2: University & Course Selection**
- Country filter (defaults to student's destination country)
- Search university (autocomplete, searches name)
- Selected university shows: Logo, name, location, ranking
- Course dropdown (filtered by university)
  - Shows: Course name, level, duration, tuition fee
- Intake dropdown: Fall 2025, Spring 2026, etc.
- Or: "University not in system" checkbox → Opens quick-add university form (lightweight)

**Step 3: Application Details**
- Application Type: Direct / Through Agent / Online Portal
- Application Fee: Amount + Currency (pre-filled from university data, editable)
- Application Fee Paid: Yes/No toggle
  - If Yes: Payment date picker
- Priority: Normal (default) / Low / High / Urgent
- Submission Deadline: Date picker (if known)
- Application Portal Credentials:
  - Username (optional)
  - Password (optional, encrypted)
- Initial Stage: Dropdown (defaults to "Document Preparation")

**Step 4: Assign Team (Stewardship Pod)**
- Primary Application Manager: Search/select user (required)
- Additional Team Members: Multi-select
  - Suggested: Student's primary counselor, document officer
- Roles assigned to each (dropdown per member)

**Step 5: Review & Create**
- Summary of all entered data
- Checkbox: "Create document checklist from template" (if template exists for this university)
- Checkbox: "Create task checklist from template"
- Checkbox: "Notify team members"
- "Create Application" button

**On Creation:**
1. Application record created
2. Stewardship pod created
3. If templates enabled:
   - Document requirements created (from university template)
   - Tasks created (from application template)
4. Activity logged on student timeline: "Application created for {University} - {Course}"
5. Notifications sent to pod members
6. User redirected to application detail page
7. Success message: "Application created successfully!"

### 1.6 Application Templates & Checklists

**Purpose:** Standardize application process for each university/country.

**Template Management Page:** Settings → Universities → {University} → Application Templates

**Document Requirement Template:**
- List of documents universally required for this university
- Each item:
  - Document name
  - Category
  - Is Required (boolean)
  - Description / Instructions
  - Accepted formats (PDF, JPEG, etc.)
  - Max file size
- When application created for this university, these requirements auto-populate

**Task Checklist Template:**
- List of standard tasks for applications to this university
- Each task:
  - Task title
  - Description
  - Default assignee role (Application Manager, Counselor, etc.)
  - Estimated due date (relative: e.g., "7 days from application start")
  - Priority
- Example tasks for Canadian university:
  - "Complete online application form"
  - "Obtain official transcripts"
  - "Request LOR from professors"
  - "Write Statement of Purpose"
  - "Pay application fee"
  - "Submit application"
  - "Follow up after 2 weeks"
  - "Respond to offer within deadline"

**Country-Specific Templates:**
- Different countries have different document requirements
- USA: I-20 form, SEVIS fee, etc.
- UK: CAS letter, TB test, etc.
- Canada: Study permit documents, GIC, etc.
- Australia: Genuine Temporary Entrant statement, etc.
- Templates categorized by country, then by university

### 1.7 Bulk Application Operations

**From Application List/Kanban:**
- Select multiple applications (checkboxes on cards, or select all in stage)
- Bulk Actions toolbar appears:
  - Change Stage (move all to selected stage)
  - Assign to Team Member (add user to all selected applications' pods)
  - Set Priority
  - Send Update Email (to students of selected applications)
  - Export (CSV/Excel with application details)
  - Delete (confirmation with count)

**Use Case:** 
- All applications in "Decision Received" stage with "Offer Received" status
- Select all (12 applications)
- Bulk action: "Change Stage" → "Offer Accepted"
- System prompts for confirmation
- All 12 applications moved, activities logged

---

## 2. DOCUMENT MANAGEMENT SYSTEM

### 2.1 Document Architecture Overview

**Core Principle:** Centralized document repository with polymorphic associations, version control, approval workflows, and expiry tracking.

**Documents belong to:**
- Students (passport, transcripts, SOP, LOR, financial docs, etc.)
- Applications (application-specific documents)
- Employees (resume, certificates, contracts, NID, etc.)
- Agency (licenses, partnership agreements, policies)
- Projects (internal documents)

**documents** Table (Defined in, expanded here)

**Key Features:**
1. **Version Control:** New upload can replace old document, creating version chain
2. **Approval Workflow:** Documents go through states (Pending → Approved/Rejected)
3. **Expiry Tracking:** Passports, visas, certificates have expiry dates
4. **Access Control:** Visibility levels (Staff Only, Student Visible, Public)
5. **Categorization:** Organized by type and category

### 2.2 Document Categories & Types

**Predefined Categories:**

**For Students:**
1. **Personal Documents:**
   - Passport (Bio Page, Full Passport)
   - National ID
   - Birth Certificate
   - Photographs

2. **Academic Documents:**
   - SSC Certificate & Marksheet
   - HSC Certificate & Marksheet
   - Bachelor's Degree & Transcripts
   - Master's Degree & Transcripts
   - Provisional Certificates
   - Course Completion Certificates

3. **Test Scores:**
   - IELTS Scorecard
   - TOEFL Scorecard
   - PTE Scorecard
   - Duolingo Certificate
   - GRE Score
   - GMAT Score
   - SAT Score

4. **Financial Documents:**
   - Bank Statements (6 months)
   - Sponsorship Letter
   - Income Tax Returns
   - Property Valuation
   - Fixed Deposit Receipts
   - Loan Sanction Letter
   - Scholarship Award Letter

5. **Application Documents:**
   - Statement of Purpose (SOP)
   - Letter of Recommendation (LOR)
   - Resume/CV
   - Portfolio (for creative fields)
   - Research Proposal (for PhD)
   - Work Experience Letters

6. **Visa Documents:**
   - Visa Application Form
   - Medical Certificate
   - Police Clearance Certificate
   - TB Test Results
   - Biometric Appointment Letter
   - Visa Decision Letter
   - Student Visa (stamped)

7. **Offer & Enrollment:**
   - University Offer Letter (Conditional/Unconditional)
   - Acceptance Letter
   - CAS/I-20/CoE (country-specific enrollment docs)
   - Tuition Fee Receipt
   - Accommodation Confirmation

8. **Service Documents:**
   - Service Agreement (contract with agency)
   - Payment Receipts
   - Refund Request Forms

**For Employees:**
- Resume/CV
- Educational Certificates
- National ID Copy
- Passport Copy
- Offer Letter
- Employment Contract
- Appointment Letter
- Increment Letters
- Warning Letters
- Resignation Letter
- Clearance Certificate
- Training Certificates

**For Agency:**
- Business License
- Trade License
- Tax Registration
- Partnership Agreements with Universities
- Legal Documents
- Policy Documents
- Insurance Certificates

**document_types** Table (Template)
- Predefines all document categories with metadata
- Agency can add custom document types
- Each type has:
  - Category
  - Required fields (description, format restrictions)
  - Whether expiry date is applicable
  - Default visibility
  - Approval required (boolean)

### 2.3 Document Upload Interface

**Upload Locations:**

**A. From Student Detail Page:**
- Navigate to Documents tab
- "Upload Document" button
- Upload modal opens

**B. From Document Request:**
- Student receives notification: "Counselor requested: Updated Passport Copy"
- Student logs into portal, sees pending requests
- Clicks "Upload" next to request
- Upload interface opens (simplified for student)

**C. Bulk Upload (Staff Only):**
- Upload multiple files at once
- Assign each to category after upload
- Use case: Student brings USB with all documents

**Upload Modal (Staff):**

**Step 1: Select Files**
- Drag-and-drop zone: "Drag files here or click to browse"
- Multi-file selection supported
- Shows preview list of selected files
- Each file shows: Filename, size, type icon
- Can remove files before upload

**Step 2: Categorize & Tag**
- For each file (or apply to all):
  - Document Type: Dropdown (searchable, categorized)
  - Document Category: Auto-filled based on type, editable
  - Version: "New Document" (default) or "New Version of..." (dropdown of existing docs)
  - Description: Text input (optional)
  - Tags: Add searchable tags (e.g., "original", "certified", "translated")
  - Expiry Date: Date picker (if applicable to doc type)
  - Visibility: Dropdown (Staff Only, Student Visible, Alumni Visible)
  - Requires Approval: Checkbox (checked by default for student-facing docs)

**Step 3: Upload & Process**
- Progress bar for each file
- On upload complete:
  - File stored in structured directory: `/storage/documents/{agency_id}/students/{student_id}/{document_type}/{filename}`
  - Database record created
  - If "Requires Approval": Status = Pending Review
  - Else: Status = Approved (auto-approved, e.g., internal staff uploads)
  - Activity logged: "{User} uploaded document: {Document Name}"
  - If approval required: Notification sent to pod members with "Approve Documents" permission

**Student Upload Modal (Simplified):**
- Student logs into portal
- Navigates to "My Documents"
- Sees list of required documents (from checklists)
- Each requirement shows:
  - Document name
  - Status: Not Uploaded / Uploaded (Pending) / Approved / Rejected
  - "Upload" or "Re-upload" button
- Upload interface:
  - Drag-and-drop or browse
  - Document type pre-selected (from requirement)
  - Description optional
  - Submit button
- On upload:
  - File uploaded
  - Status: Pending Review (automatically)
  - Student sees: "Document uploaded successfully! Our team will review shortly."
  - Notification to counselor pod: "Student uploaded: {Document Name}"

### 2.4 Document Approval Workflow

**Workflow States:**
1. **Pending Review:** Newly uploaded, awaiting staff review
2. **Approved:** Document verified and accepted
3. **Rejected:** Document has issues, needs replacement
4. **Expired:** Document past expiry date (auto-flagged)
5. **Archived:** Old version replaced by new version

**Approval Process (Staff):**

**Document Review Queue:**
- Dashboard widget: "Documents Pending Approval" (count badge)
- Click to open queue page: `/documents/pending`
- List view:
  - Student name + code
  - Document type
  - Uploaded by (Student or Staff member)
  - Upload date
  - File preview (thumbnail if image/PDF)
  - Actions: Approve, Reject, View Full

**Approve Action:**
- Staff clicks "Approve"
- Quick confirmation: "Approve {Document}?" or Modal with options:
  - Approval notes (optional): "Verified against original"
  - Set expiry date (if not already set and applicable)
  - Notify student (checkbox, default checked)
- On approve:
  - Status = Approved
  - `status_changed_by = user_id`, `status_changed_at = now`
  - Activity logged: "{User} approved document: {Document Name}"
  - If notify student: Email sent "Your {Document Name} has been approved ✓"
  - Document removed from pending queue

**Reject Action:**
- Staff clicks "Reject"
- Rejection modal (required fields):
  - Rejection reason: Dropdown (Poor Quality, Incorrect Document, Expired, Incomplete, Other)
  - Detailed explanation: Text area (required) - explain to student what's wrong
  - Request replacement: Checkbox (default checked) - prompts student to re-upload
  - Notify student: Checkbox (default checked)
- On reject:
  - Status = Rejected
  - Rejection details stored
  - Activity logged
  - If notify student: Email sent with rejection reason and instructions
  - If request replacement: Document request created, student sees in portal "Action Required: Re-upload {Document}"

**Bulk Approval:**
- From pending queue, select multiple documents (checkboxes)
- "Approve Selected" button
- Confirmation: "Approve {X} documents?"
- All approved in one action
- Use case: Student submitted 10 documents, all are good quality, approve all quickly

**Auto-Approval Rules (Optional, Configurable):**
- Settings → Document Management → Auto-Approval
- Rules:
  - If uploaded by staff with "Trusted Uploader" role → Auto-approve
  - If document type is "Internal Only" → Auto-approve
  - If re-uploaded after rejection by same student within 24h → Auto-pend (no auto-approve, ensure review)

### 2.5 Document Versioning

**Scenario:** Student uploads Passport copy (version 1). Later, passport renewed, student uploads new passport.

**Version Chain:**
- Original document: ID=100, version=1, status=Approved
- Student uploads new passport:
  - Upload modal: "Is this a new version of an existing document?"
  - Dropdown shows: "Passport Bio Page (Current)"
  - Student selects, uploads
- New document created: ID=101, version=2, `replaces_document_id=100`
- Original document (ID=100): Status changed to "Archived" (or "Superseded")
- New document (ID=101): Status = Pending Review
- Version chain preserved: ID=101 → replaces → ID=100

**Document History View:**
- On document detail page: "Version History" section
- Shows all versions in chronological order
- Each version: Version #, Upload date, Uploaded by, Status, Download link
- Current version highlighted

**Reverting to Previous Version:**
- Staff can mark an old version as current (if new version incorrect)
- Click "Restore This Version"
- Confirmation modal
- On confirm: Old version status = Approved, new version status = Archived

### 2.6 Document Expiry Tracking

**Applicable Documents:**
- Passport (expiry date)
- Visa (expiry date)
- Police Clearance (valid for 6 months typically)
- Medical Certificate (valid for 6 months)
- English Test Scores (valid for 2 years typically)
- Insurance Policies (annual)

**Expiry Date Handling:**
- When uploading/editing document with expiry applicable type:
  - Expiry Date field required
  - System calculates days until expiry
- Document list shows expiry status:
  - Expired: Red badge, "Expired 15 days ago"
  - Expiring Soon (<30 days): Yellow badge, "Expires in 12 days"
  - Valid: Green badge, "Valid until Dec 2026"

**Expiry Alerts:**
- Daily cron job checks for documents expiring soon
- Notifications triggered:
  - 60 days before expiry: First warning to student + counselor
  - 30 days before: Second warning
  - 7 days before: Urgent warning
  - On expiry day: Document status auto-changed to "Expired"
  - Post-expiry: Daily reminders until renewed

**Dashboard Widget:**
- "Expiring Documents" widget (for counselors)
- Lists all stewarded students' documents expiring in next 30 days
- Grouped by urgency
- Click to view document, request renewal

### 2.7 Document Templates

**Purpose:** Provide students with templates for documents they need to create (SOP, LOR, CV, etc.)

**Template Library:**
- Navigate to: Settings → Document Management → Templates
- List of template categories:
  - Statement of Purpose (SOP) - by country/course
  - Letter of Recommendation (LOR) - format templates
  - Resume/CV - various formats
  - Cover Letters
  - Sponsorship Letters
  - Study Plans

**Template Management:**
- Upload template files (Word, PDF, Google Docs link)
- Each template:
  - Name: "SOP Template - UK Master's"
  - Category: SOP
  - Applicable to: Country, Course Level
  - File: .docx download
  - Instructions: Rich text with guidance
  - Sample/Example: Link to example document
  - Is Active: Boolean

**Student Access to Templates:**
- Student portal → Resources → Document Templates
- Filtered by student's destination country and course level
- Student downloads template, fills, uploads as final document

**Staff Access:**
- From document upload, link: "Need a template? Browse library"
- Download template, share with student

### 2.8 Document Requests (Staff → Student)

**Use Case:** Counselor needs updated bank statement from student.

**Request Process:**
1. From student detail page → Documents tab → "Request Document" button
2. Modal:
   - Document Type: Dropdown (or free text if custom)
   - Description/Instructions: Rich text (e.g., "Please provide updated bank statements for last 6 months showing minimum balance of 30 lakh BDT")
   - Due Date: Date picker (optional)
   - Priority: Normal / Urgent
   - Notify Student: Checkbox (checked)
   - Send via: Email, SMS, Both (defaults to email)
3. Click "Send Request"

**On Request:**
- Document request record created
- Status: Pending
- Activity logged: "{User} requested document from student: {Document Type}"
- Student notified:
  - Email: "Action Required: Upload {Document Type}"
  - In-app notification (if logged into portal)
  - SMS (if "Send via SMS" checked): "Hi {Name}, please upload {Document} to your portal by {Date}. Login: {Portal Link}"

**Student View:**
- Student logs into portal
- Dashboard shows: "Pending Requests (2)" badge
- Navigate to "Requested Documents" page
- List of pending requests:
  - Document type
  - Requested by (counselor name)
  - Request date
  - Due date (highlighted if overdue)
  - Instructions (expandable)
  - "Upload" button
- Student clicks upload, same upload flow as before
- On upload: Request status = Fulfilled, Document status = Pending Review

**Staff Tracking:**
- Document requests widget on dashboard
- Shows: Open requests per student
- Overdue requests highlighted
- Can send reminder: Click "Remind Student"
- On reminder: Notification sent again

### 2.9 Document Sharing & Downloads

**Internal Sharing (Staff to Staff):**
- From document detail, "Share" button
- Modal: Select users or send link
- Generate temporary signed URL (expires in 24h)
- Send via email or copy link

**External Sharing (to University, Embassy):**
- Select documents to share
- "Generate Share Package" button
- Options:
  - Download as ZIP file
  - Generate secure link (password-protected, expiry date)
  - Email directly to recipient
- Package includes:
  - All selected documents
  - Optional: Cover letter (generated from template)
  - Optional: Document checklist (PDF showing all included docs)

**Student Downloads:**
- Students can download their own approved documents anytime from portal
- Download log maintained (who downloaded what, when) for audit

**Bulk Download:**
- From student documents tab, select multiple docs
- "Download Selected" → Downloads as ZIP with organized folder structure

### 2.10 Document Search & Filtering

**Global Document Search:**
- Search bar in main navigation
- Search by:
  - Student name
  - Document type
  - Document content (OCR text extraction for scanned docs - optional advanced feature)
  - Upload date range
  - Status
- Results show: Document name, Student, Type, Upload date, Status, Quick preview

**Advanced Filters (Document List Page):**
- Filter sidebar:
  - Document Type (multi-select)
  - Category
  - Status (Pending, Approved, Rejected, Expired)
  - Uploaded by (User or Student)
  - Upload date range
  - Expiry date range
  - Student (search/select)
  - Requires approval (Yes/No)
  - Has expiry date (Yes/No)
- Apply filters
- Save filter as "Saved View" (e.g., "Expired Passports", "Pending Approvals")

---

## 3. TASK & PROJECT MANAGEMENT

### 3.1 Task Entity Structure

**tasks** Table (Defined, expanded)

**Core Fields:**
- `id`, `agency_id`, `branch_id`
- `title` (required, max 255 chars)
- `description` (rich text, optional but recommended)

**Association (Polymorphic):**
- `taskable_type`, `taskable_id` (can be associated with Student, Application, Lead, Project, or standalone)
- Example: Task "Collect Transcripts" → taskable = Student ID 123
- Example: Task "Follow up with university" → taskable = Application ID 456
- Example: Task "Update website content" → taskable = Project ID 789
- Standalone task: taskable = NULL (general task not tied to entity)

**Task Properties:**
- `task_status` (To Do, In Progress, On Hold, Blocked, Completed, Cancelled)
- `priority` (Low, Normal, High, Urgent) - color-coded
- `task_type` (General, Document Collection, Follow-up, Application Submission, Meeting, Internal, etc.) - categorization

**Dates & Time:**
- `start_date` (optional - when task work should begin)
- `due_date` (required or optional based on settings)
- `due_time` (optional - specific time if deadline is time-sensitive)
- `estimated_hours` (optional - for workload planning)
- `actual_hours` (optional - logged time spent)
- `completed_at`, `completed_by_user_id`

**Reminders:**
- `reminder_enabled` (boolean)
- `reminder_before_hours` (number - send reminder X hours before due)
- `reminder_sent_at` (track if reminder already sent)

**Dependencies:**
- `depends_on_task_id` (nullable FK - this task can't start until dependency completed)
- Use case: "Submit Application" depends on "Upload All Documents"

**Recurring Tasks:**
- `is_recurring` (boolean)
- `recurrence_pattern` (JSON - daily, weekly, monthly, yearly with specific rules)
- `recurrence_end_date` (when to stop creating recurring instances)
- `parent_recurring_task_id` (links instances to original recurring task)

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`
- `project_id` (nullable FK - if task belongs to a project)

**Stewardship:**
- Task assignees managed via `stewardships` table
- Multiple users can be assigned to a task
- Roles: Assignee (responsible), Reviewer (approves completion), Observer (just notified)

### 3.2 Task List Views

**Page:** `/tasks`

**View Options:**

**A. List View (Default)**

**Layout:**
- Header:
  - Title: "Tasks" with count badge
  - "Create Task" button
  - View toggles: My Tasks / Team Tasks / All Tasks
  - Filter button

**Filter Sidebar:**
- Status (multi-select: To Do, In Progress, Completed, etc.)
- Priority
- Due Date: Today, This Week, This Month, Overdue, No Due Date, Custom Range
- Assigned to Me / Assigned to My Team / Unassigned
- Associated with: Student, Application, Lead, Project, None (standalone)
- Task Type
- Branch (Agency Owner/Branch Manager)
- Created by
- Apply / Clear

**Task List Table:**

| Column | Content | Sortable |
|--------|---------|----------|
| (Checkbox) | Multi-select | - |
| Priority | Colored dot (red, yellow, blue, gray) | Yes |
| Title | Task title (clickable) | Yes |
| Status | Badge/Dropdown (inline editable) | Yes |
| Associated | Icon + Name (Student/App/Lead/Project), clickable | - |
| Assigned To | Stacked avatars (pod members) | - |
| Due Date | "Tomorrow", "In 3 days", "Overdue 2 days" (color-coded) | Yes |
| Progress | For tasks with subtasks: "3/5 completed" | - |
| Actions | Checkbox (mark complete), View, Edit, Delete | - |

**Row Colors/Styling:**
- Overdue tasks: Light red background
- Due today: Light yellow background
- Completed tasks: Strikethrough text, grayed out (collapsible section or filtered out)

**Quick Complete:**
- Click checkbox in row
- Task marked complete instantly (no modal)
- Row animates out or moves to completed section
- Activity logged
- Notification sent to task creator and observers

**B. Kanban View (Group by Status)**

- Columns: To Do | In Progress | On Hold | Blocked | Completed
- Task cards similar to application cards
- Drag-drop to change status
- Same filtering applies

**C. Calendar View**

- Tasks displayed on calendar by due date
- Color-coded by priority or status
- Click date to see all tasks due that day
- Click task to open detail modal

**D. Grouped View**

- Group by: Associated Entity, Assigned User, Priority, Project
- Accordion sections
- Example: Group by Student → Shows students with tasks, expandable to see task list

### 3.3 Task Detail View (Modal or Page)

**Header:**
- Task title (editable inline)
- Status dropdown (change inline)
- Priority dropdown
- Completion checkbox (large, prominent if status = To Do)

**Main Content Area:**

**Details Section:**
- Description: Rich text display, click to edit
- Associated with: Link to Student/Application/Lead (clickable, opens in new tab)
- Project: (if part of project, link to project)
- Task Type: Badge
- Due Date: Date + Time
  - Visual indicator: "Due in 2 days" or "Overdue by 3 days" (color-coded)
  - Edit button (opens date/time picker)
- Start Date: (if set)
- Estimated Time: "4 hours"
- Actual Time: "5.5 hours" (if tracked)

**Assignees Section:**
- Label: "Assigned to"
- List of stewards with roles
- Add/remove assignees (opens stewardship modal)
- Each assignee:
  - Avatar + Name + Role
  - If completed: Shows who marked it complete and when

**Dependencies Section (if configured):**
- "Depends on:" Link to dependency task(s)
  - Shows status: If dependency not complete, show "Waiting for: {Task Title}"
  - If dependency complete: ✓ Dependency met
- "Blocks:" Link to tasks that depend on this one

**Subtasks Section (Optional):**
- List of subtasks (child tasks)
- Each: Checkbox, Title, Assignee, Due date
- Add subtask (inline quick-add)
- Subtasks contribute to parent task progress
- Parent task auto-completes when all subtasks done (optional setting)

**Attachments:**
- Files attached to this task
- Upload button
- List with preview, download

**Comments:**
- Timeline of comments on this task
- Comment composer (similar to student timeline)
- @mention assignees

**Activity Log:**
- All changes to this task
- Collapsed by default, expandable

**Actions (Footer or Sidebar):**
- Mark Complete (if not completed)
- Mark Incomplete (if completed, reopen)
- Edit Task (opens edit form or inline editing)
- Duplicate Task
- Convert to Recurring Task
- Delete Task

### 3.4 Creating a Task

**Quick Add (Inline from lists):**
- Text input: "Add a task..."
- Type title, press Enter
- Task created with minimal details (defaults: status=To Do, no due date, assigned to creator)
- Can be edited later

**Full Task Creation Form:**

**Modal/Page:**

**Basic Information:**
- Title (required)
- Description (rich text)
- Task Type (dropdown)
- Priority (dropdown, default Normal)

**Association:**
- Associate with: Dropdown (Student, Application, Lead, Project, None)
- If Student selected: Search/select student
- If Application: Search/select application
- If Project: Select from project list
- None: Standalone task

**Assignment:**
- Assign to: Multi-select users
- Role for each: Assignee, Reviewer, Observer
- Or "Assign to me" checkbox (quick self-assign)

**Scheduling:**
- Start Date (optional)
- Due Date (required by default, can be made optional in settings)
- Due Time (optional)
- Estimated Hours (optional)

**Reminders:**
- Send reminder: Checkbox
- Before: Dropdown (1 hour, 1 day, 3 days, 1 week before due date)

**Advanced (Collapsible):**
- Depends on task: Search/select another task
- Recurring: Setup recurrence pattern
- Tags: Add custom tags for search/filter

**Actions:**
- Save & Add Another
- Save & Close
- Cancel

**On Save:**
- Task created
- Stewardships created for assignees
- Notifications sent to assignees
- If associated with entity: Activity logged on entity timeline
- Creator sees success message

### 3.5 Task Templates & Checklists

**Purpose:** Standardize recurring workflows.

**Example Use Case:** Every new student needs same 15 onboarding tasks.

**Template Creation:**

**Page:** Settings → Task Management → Templates

**Create Template:**
- Template Name: "Student Onboarding Checklist"
- Description
- Applicable to: Student (entity type)
- Tasks in template (list):
  - Each task: Title, Description, Task Type, Priority, Estimated Duration
  - Relative due date: "3 days from trigger", "1 week from trigger"
  - Default assignee role: "Primary Counselor", "Application Manager", etc.
  - Dependencies: Task 2 depends on Task 1, etc.

**Applying Template:**

**Automatic (via Workflow):**
- Workflow: "When Student created → Apply 'Student Onboarding Checklist' template"
- System creates all tasks from template
- Due dates calculated relative to trigger date (student creation date)
- Assignees mapped from student's stewardship pod

**Manual:**
- From student detail, Tasks tab
- "Apply Template" button
- Select template from dropdown
- Preview tasks to be created
- Adjust dates/assignees if needed
- Confirm
- Tasks created

**Pre-built Templates (Seeded):**
- Student Onboarding
- Document Collection (generic)
- USA Application Process
- UK Application Process
- Canada Application Process
- Visa Application Process
- Pre-Departure Preparation
- Employee Onboarding (HR)
- Monthly Financial Close (Finance)

### 3.6 Task Notifications & Reminders

**Notification Triggers:**

1. **Task Assigned:**
   - Recipient: Assignees
   - Message: "You've been assigned a task: {Title} due {Date}"
   - Channels: In-app, Email (optional SMS for urgent)

2. **Task Due Soon:**
   - Recipient: Assignees
   - Message: "Reminder: Task '{Title}' due in {X hours/days}"
   - Timing: Based on reminder settings (default 24h before)
   - Channels: In-app, Email

3. **Task Overdue:**
   - Recipient: Assignees + Task Creator + (if configured) Reporting Manager
   - Message: "Task '{Title}' is overdue by {X days}"
   - Timing: Daily reminder while overdue
   - Escalation: After 3 days overdue, notify assignee's manager

4. **Task Completed:**
   - Recipient: Task creator, observers, associated entity stewards
   - Message: "{User} completed task: {Title}"
   - Channels: In-app notification

5. **Task Commented:**
   - Recipient: Assignees, creator, @mentioned users
   - Message: "{User} commented on task: {Title}"
   - Channels: In-app, Email (for @mentions)

6. **Dependency Met:**
   - Recipient: Assignees of dependent task
   - Message: "Dependency completed! You can now start: {Task Title}"
   - Channels: In-app

**Reminder Settings (User Preferences):**
- Users can customize in Profile → Preferences:
  - Task reminder timing (1 day, 3 days, 1 week before)
  - Notification channels (In-app, Email, SMS)
  - Daily digest: Summary of tasks due today/this week (email at 9 AM)

### 3.7 Task Analytics & Reporting

**Dashboard Widgets:**

**For Individual Users:**
- "My Tasks Summary"
  - Count: Overdue (red), Due Today (yellow), This Week (blue), Total Active
  - Quick links to filtered views
- "Task Completion Rate"
  - Chart: Completed vs. Created over time (last 30 days)
  - Percentage on-time completion

**For Managers:**
- "Team Task Overview"
  - Each team member: Active tasks, Overdue tasks, Completion rate
  - Click to see detail
- "Overdue Tasks Alert"
  - List of all overdue tasks in team
  - Filterable by assignee

**Reports Page:**

**Task Reports:**
1. **Task Completion Report:**
   - Date range selector
   - Filters: User, Status, Priority, Task Type
   - Metrics: Total completed, Avg completion time, On-time rate, Overdue rate
   - Chart: Completion trend over time
   - Export to Excel

2. **User Productivity Report:**
   - Select users (or all)
   - Date range
   - Shows per user: Tasks assigned, Completed, In Progress, Overdue, Avg completion time
   - Leaderboard view (gamification)

3. **Task Type Analysis:**
   - Breakdown by task type
   - Shows: Count, Avg duration, Most common assignees
   - Helps identify bottlenecks (e.g., "Document Collection tasks take longest")

4. **Overdue Task Report:**
   - All currently overdue tasks
   - Grouped by: Assignee, Associated entity, Branch
   - Action plan: Bulk reassign, extend deadlines, escalate

---

## 4. PROJECT MANAGEMENT

### 4.1 Project Entity

**Purpose:** Group related tasks, documents, and activities into a project. Used for internal initiatives, campaigns, complex student cases, or structured workflows.

**projects** Table

**Core Fields:**
- `id`, `agency_id`, `branch_id`
- `project_code` (auto-generated: `PRJ-{YEAR}-{SEQ}`, e.g., PRJ-2025-001)
- `project_name` (required)
- `description` (rich text)

**Project Classification:**
- `project_type` (Student Project, Internal Project, Marketing Campaign, HR Initiative, Office Setup, etc.)
- `project_category` (custom categories, configurable)

**Association:**
- `projectable_type`, `projectable_id` (polymorphic - can be linked to Student, or standalone)
- Example: "Document Collection Project for Student X" → projectable = Student
- Example: "Q1 Marketing Campaign" → projectable = NULL (standalone)

**Status & Progress:**
- `project_status` (Planning, Active, On Hold, Completed, Cancelled)
- `progress_percentage` (0-100, can be manual or auto-calculated from tasks)

**Dates:**
- `start_date`, `end_date` (planned)
- `actual_start_date`, `actual_end_date`
- `expected_completion_date` (updated estimate)

**Stewardship:**
- Projects have stewardship pods
- Roles: Project Lead, Team Member, Stakeholder, Observer

**Budget (Optional):**
- `budget_amount`, `budget_currency`
- `actual_cost` (tracked if project incurs expenses)

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

### 4.2 Project Views

**Project List Page:** `/projects`

**View Modes:**
- List view (table)
- Card view (grid of project cards)
- Kanban view (grouped by status)

**Filters:**
- Project Type, Status, Branch
- Project Lead (user)
- Date Range (start date, end date)
- Associated Entity (Student, None)

**Project Card (in list/grid):**
- Project name
- Project code
- Status badge
- Progress bar (percentage)
- Start - End dates
- Team (stacked avatars of pod)
- Task summary: "12/20 tasks completed"
- Quick actions: View, Edit, Archive

### 4.3 Project Detail Page

**Page:** `/projects/{id}`

**Layout: Tabbed Interface**

**Header:**
- Project name (editable inline)
- Project code (read-only)
- Status dropdown (change inline)
- Progress: Circular progress indicator (percentage)
- Stewardship pod display
- Primary action: "Add Task" button

**Tab 1: Overview**

**Left Column:**

**Project Information:**
- Description
- Project Type, Category
- Status
- Start Date - End Date
- Actual dates (if started/completed)
- Associated with: (link to student/entity if applicable)
- Created by, Created date

**Progress Summary:**
- Tasks: X/Y completed (progress bar)
- Documents: Z uploaded
- Milestones: (if defined)
- Budget: Spent/Total (if budget tracking enabled)

**Project Team (Stewardship Pod):**
- Project Lead (larger avatar)
- Team Members (list)
- "Edit Team" button

**Right Column:**

**Quick Stats:**
- Days until deadline: (color-coded)
- Overdue tasks: (count, red if > 0)
- Pending approvals: (if project has approval gates)

**Recent Activity:**
- Last 10 activities related to project
- Tasks completed, documents uploaded, comments posted

**Tab 2: Tasks**

- Embedded task list (filtered to this project)
- All task management features available
- "Add Task" button (auto-associates with project)
- Task grouping: By status, By assignee, By due date
- Gantt chart view (optional, for timeline visualization)

**Tab 3: Documents**

- All documents associated with project
- Upload interface
- Document categories specific to project type
- Approval workflows (if applicable)

**Tab 4: Timeline**

- Unified activity stream for project
- All tasks, documents, comments, status changes
- Comment composer for team collaboration

**Tab 5: Team**

- Detailed view of project pod
- Each member: Role, Tasks assigned, Tasks completed, Contribution percentage
- Add/remove team members
- Change roles

**Tab 6: Settings (Project Lead only)**

- Edit project details
- Change status
- Set milestones
- Configure approval gates
- Budget settings
- Archive project
- Delete project (confirmation)

### 4.4 Project Templates

**Pre-built Project Templates:**

1. **Student Document Collection:**
   - Creates project with tasks for collecting all required documents
   - Tasks mapped to document types
   - Assignees: Primary Counselor, Document Officer
   - Timeline: 14-day completion target

2. **Marketing Campaign:**
   - Tasks: Planning, Content Creation, Design, Approval, Publishing, Analytics
   - Assignees: Marketing Manager, Designers, Copywriters
   - Milestones: Draft ready, Approved, Launched

3. **Branch Opening:**
   - Tasks: Location scouting, Lease agreement, Interior setup, Hiring, IT setup, Launch event
   - Assignees: Agency Owner, HR, IT, Branch Manager
   - Timeline: 3-month project

4. **Employee Onboarding:**
   - Tasks: HR checklist (from Task templates)
   - Project tracks overall onboarding progress
   - Assignees: HR Manager, Reporting Manager, IT

**Applying Project Template:**
- Click "New Project" → "From Template"
- Select template
- Customize: Name, Dates, Team
- System creates project + all tasks
- Adjustable before finalizing

### 4.5 Project Milestones (Optional Enhancement)

**milestones** Table
- `id`, `project_id`, `milestone_name`, `description`
- `target_date`, `completion_date`, `is_completed`
- `created_at`, `updated_at`

**Usage:**
- Define key milestones for project
- Example: "All documents collected", "University applied", "Offer received"
- Visual milestone timeline on project page
- Milestone completion triggers notifications, workflows

---

## 5. INTEGRATION: TASKS, DOCUMENTS, APPLICATIONS

### 5.1 Unified Workflow Examples

**Scenario 1: Student Onboarding**

**Trigger:** Visitor converted to Student

**Workflow Actions:**
1. Create Project: "Onboarding - {Student Name}"
2. Apply task template: "Student Onboarding Checklist"
3. Create document requests: Passport, Transcripts, Test Scores
4. Assign stewardship pod: Primary Counselor, Application Manager, Document Officer
5. Send welcome email to student with portal access
6. Create first invoice for onboarding fee

**Result:** Structured 14-day onboarding process, all tasks tracked, documents requested, team notified.

**Scenario 2: University Application**

**Trigger:** New Application created for Student

**Workflow Actions:**
1. Create Project: "Application - {University Name} - {Student Name}"
2. Apply task template: "{Country} Application Checklist" (e.g., "UK Application Checklist")
3. Create document checklist from university requirements
4. Assign Application Manager as Project Lead
5. Set project deadline: Application submission deadline
6. Notify student: "Your application to {University} has begun!"

**Result:** Organized application process, clear responsibilities, deadline tracking.

**Scenario 3: Document Approval Cascades**

**Trigger:** All required documents for an application approved

**Workflow Actions:**
1. Auto-complete task: "Collect all documents"
2. Create task: "Review application form"
3. Notify Application Manager: "All documents approved, ready to submit"
4. Change application stage: "Ready to Submit"

**Result:** Seamless progression through application stages based on document status.

---

## 6. TASK & DOCUMENT PERMISSIONS

### 6.1 Task Permissions

**Permission Matrix:**

| Action | Own Task | Pod Task | Branch Task | All Tasks |
|--------|----------|----------|-------------|-----------|
| View | ✓ | ✓ | Manager | Owner/Super Admin |
| Create | ✓ | ✓ | ✓ | ✓ |
| Edit | ✓ | ✓ | Manager | Owner/Super Admin |
| Delete | ✓ | Creator/Manager | Manager | Owner/Super Admin |
| Complete | Assignee | Assignee | Manager | Owner/Super Admin |
| Assign to others | ✓ | ✓ | ✓ | ✓ |

**Business Rules:**
- Users can always view/edit tasks assigned to them
- Users can view tasks for entities they steward (student's tasks visible to student's counselor)
- Branch Managers see all tasks in their branch
- Agency Owners see all tasks across agency

### 6.2 Document Permissions

**Permission Matrix:**

| Action | Upload | View | Approve | Reject | Delete |
|--------|--------|------|---------|--------|--------|
| Student (own docs) | ✓ | ✓ | ✗ | ✗ | Request only |
| Counselor (stewarded student) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Document Officer | ✓ | ✓ | ✓ | ✓ | ✓ |
| Branch Manager | ✓ | ✓ (branch) | ✓ | ✓ | ✓ |
| Agency Owner | ✓ | ✓ (all) | ✓ | ✓ | ✓ |

**Visibility Rules:**
- Documents marked "Staff Only": Students cannot see
- Documents marked "Student Visible": Students see in portal
- Documents marked "Alumni Visible": Alumni see in portal
- Sensitive documents (contracts, financial): Restricted to specific roles

## Financial Management - Part A (Core Financial Structure, Invoicing & Payments)

---

## 1. FINANCIAL MANAGEMENT OVERVIEW

### 1.1 Financial Philosophy for Student Visa Consultancy

**Unique Financial Characteristics:**

1. **Service-Based Revenue:** No inventory, pure service fees
2. **Installment-Heavy:** Students rarely pay full fees upfront (2-3 installments common)
3. **Multi-Currency Reality:** 
   - Service fees in BDT (Bangladeshi Taka)
   - University fees in foreign currency (USD, GBP, CAD, AUD, EUR)
   - Commission from universities in foreign currency
4. **Commission-Based Income:** Secondary revenue from university partnerships
5. **Pod-Based Earnings:** Revenue attribution to teams, not individuals
6. **Cash-Heavy Operations:** Bangladesh still heavily cash-based, mobile money (bKash/Nagad) prevalent
7. **Payment Fragmentation:** Students pay via multiple methods (partial cash, partial bKash, partial bank transfer)
8. **Refund Complexity:** Visa rejections trigger partial refunds with complex calculation

### 1.2 Financial Module Scope

**What the Finance Module Manages:**

✅ **Revenue Side:**
- Student service fee invoicing and collection
- Installment plans and payment schedules
- Commission tracking from university partnerships
- Revenue recognition (when to book income)

✅ **Expense Side:**
- Operational expenses (rent, utilities, salaries, marketing)
- Staff salaries and commissions
- Vendor payments
- Petty cash disbursements

✅ **Reconciliation:**
- Bank account reconciliation
- Cash register reconciliation
- Payment gateway settlement matching

✅ **Reporting:**
- P&L statements (branch-wise, agency-wide)
- Cash flow statements
- Revenue reports (by service, by country, by counselor)
- Commission reports (pending, paid)
- Tax/VAT reports

**What It Doesn't Do (Integration Required):**
- Full double-entry bookkeeping (can export to Tally/QuickBooks)
- Payroll tax calculations (Bangladesh labor law is complex, integrate with payroll service)
- Government tax filing (generates reports, doesn't file)

---

## 2. CHART OF ACCOUNTS & FINANCIAL STRUCTURE

### 2.1 Account Categories

**accounts** Table (Chart of Accounts)

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - null means agency-wide account)
- `account_code` (unique, e.g., "1000", "4100") - Allows custom numbering
- `account_name` (e.g., "Service Revenue - Study Abroad")
- `account_type` (Asset, Liability, Equity, Revenue, Expense)
- `account_category` (sub-type for granular classification)
- `parent_account_id` (nullable FK - for hierarchical chart, e.g., sub-accounts under main account)
- `currency` (default BDT, can be USD, GBP, etc. for foreign currency accounts)
- `is_active`, `is_system_account` (system accounts can't be deleted)
- `opening_balance`, `current_balance` (calculated field, updated with transactions)
- `description`, `created_at`, `updated_at`

**Predefined Account Structure (Seeded for Bangladeshi Consultancy):**

**ASSETS (1000-1999)**
- 1000: Cash on Hand (BDT)
- 1010: Petty Cash
- 1100: Bank Account - {Bank Name} BDT
- 1110: Bank Account - {Bank Name} USD
- 1200: bKash Business Account
- 1210: Nagad Business Account
- 1220: Rocket Business Account
- 1300: Accounts Receivable (Student Payments Due)
- 1400: Security Deposits (Office rent deposits)
- 1500: Fixed Assets (Furniture, Equipment)

**LIABILITIES (2000-2999)**
- 2000: Accounts Payable (Vendor dues)
- 2100: Salaries Payable
- 2200: Commission Payable (to staff)
- 2300: Tax Payable - VAT (15% in Bangladesh)
- 2400: Student Advance Payments (payments received before service delivery)
- 2500: Refunds Payable

**EQUITY (3000-3999)**
- 3000: Owner's Equity
- 3100: Retained Earnings
- 3200: Current Year Profit/Loss

**REVENUE (4000-4999)**
- 4000: Service Revenue - Study Abroad Counseling
- 4010: Service Revenue - Visa Consultation
- 4020: Service Revenue - IELTS Preparation
- 4030: Service Revenue - Migration Services
- 4100: Commission Revenue - University Partnerships
- 4200: Other Income (Late fees, document charges)

**EXPENSES (5000-5999)**
- 5000: Salary Expense
- 5100: Staff Commission Expense
- 5200: Rent Expense
- 5300: Utilities (Electricity, Water, Internet)
- 5400: Marketing Expense
  - 5410: Digital Marketing (Facebook Ads, Google Ads)
  - 5420: Events & Exhibitions (Education fairs)
  - 5430: Print Media
- 5500: Office Supplies
- 5600: Travel & Conveyance
- 5700: Professional Fees (Legal, Accounting)
- 5800: Bank Charges & Payment Gateway Fees
- 5900: Depreciation
- 6000: Other Expenses

**Hierarchy Example:**
- 5000: Salary Expense (parent)
  - 5001: Basic Salary (child)
  - 5002: House Rent Allowance (child)
  - 5003: Medical Allowance (child)
  - 5004: Conveyance Allowance (child)
  - 5005: Bonuses (child)

### 2.2 Financial Settings

**Page:** Settings → Finance → General Settings

**Configurable Parameters:**

**General:**
- Default Currency: BDT (dropdown: all supported currencies)
- Currency Display Format: ৳ 1,50,000 vs 150,000.00 BDT
- Decimal Places: 2 (for most currencies), 0 (for BDT if preferred)
- Fiscal Year Start Month: July (common in Bangladesh) or January
- Tax Identification Number (TIN): Agency's TIN
- VAT Registration Number

**Invoice Settings:**
- Invoice Number Prefix: INV- (customizable per branch: INV-DKA-, INV-CTG-)
- Invoice Number Format: {PREFIX}{YEAR}{SEQUENTIAL} (e.g., INV-2025-00123)
- Next Invoice Number: 124 (auto-increments)
- Invoice Terms & Conditions: Default text (rich text editor)
- Invoice Footer: Company info, bank details
- Invoice Due Date Default: 7 days from issue (configurable: 0, 7, 15, 30 days)
- Late Payment Fee: % or fixed amount per day/week/month overdue
- Enable Partial Payments: Yes (default)
- Auto-send Invoice on Creation: Yes/No

**Payment Settings:**
- Accept Cash: Yes
- Accept Mobile Money: Yes (bKash, Nagad, Rocket)
- Accept Bank Transfer: Yes
- Accept Card Payments: Yes (via payment gateway)
- Accept Checks: Yes/No (less common now in Bangladesh)
- Payment Receipt Prefix: RCP- (customizable)
- Auto-send Receipt on Payment: Yes/No

**Revenue Recognition:**
- Method: Cash Basis (recognize when paid) or Accrual Basis (recognize when invoiced)
- For student consultancy: Hybrid (recognize partial on payment, partial on milestones like visa approval)

**Multi-Currency:**
- Exchange Rate Update: Manual or Auto (from API like fixer.io, exchangerate-api.io)
- Base Currency for Reporting: BDT
- Foreign Currency Accounts: Enable/Disable

---

## 3. INVOICE MANAGEMENT

### 3.1 Invoice Entity Structure

**invoices** Table

**Core Fields:**
- `id`, `agency_id`, `branch_id`
- `invoice_number` (unique, auto-generated, format: INV-DKA-2025-00123)
- `invoice_type` (Service Fee, Commission, Installment, Refund, Other)

**Association (Polymorphic):**
- `invoiceable_type`, `invoiceable_id` (Student, Application, Lead - rare, Employee - for salary advance recovery)
- Most common: Student (for service fees)

**Parties:**
- `bill_to_student_id` (FK - primary student)
- `bill_to_contact_id` (nullable FK to student_contacts - if billing to parent/guardian)
- `bill_to_name`, `bill_to_email`, `bill_to_phone`, `bill_to_address` (denormalized for invoice snapshot)

**Financial Details:**
- `subtotal` (sum of line items before tax)
- `discount_amount`, `discount_percentage`, `discount_reason`
- `tax_amount` (VAT 15% in Bangladesh, configurable)
- `tax_percentage` (15)
- `total_amount` (subtotal - discount + tax)
- `currency` (BDT, USD, etc.)
- `exchange_rate` (if foreign currency, rate on invoice date for conversion to base currency)
- `total_in_base_currency` (for reporting in BDT)

**Payment Tracking:**
- `amount_paid` (sum of all payments against this invoice)
- `amount_due` (total_amount - amount_paid - refunded_amount)
- `payment_status` (Unpaid, Partially Paid, Fully Paid, Overpaid, Refunded, Cancelled)

**Dates:**
- `invoice_date` (issue date)
- `due_date` (payment deadline)
- `paid_date` (when fully paid, nullable)

**Status:**
- `invoice_status` (Draft, Issued, Sent, Viewed, Overdue, Paid, Cancelled, Refunded)
- `is_posted` (boolean - once posted, invoice is immutable, can only be cancelled/refunded)

**Notes & Terms:**
- `notes` (internal notes, not shown to student)
- `terms_and_conditions` (text shown on invoice)
- `payment_instructions` (bank details, bKash number, etc.)

**Metadata:**
- `created_by_user_id`, `issued_by_user_id`
- `created_at`, `updated_at`, `deleted_at`
- `sent_at` (when emailed to student), `viewed_at` (when student opened in portal)

**Stewardship:**
- Invoices have stewardship pods
- Roles: Issuer (created invoice), Collection Responsible (follows up), Approver (if approval workflow)

### 3.2 Invoice Line Items

**invoice_items** Table

**Schema:**
- `id`, `invoice_id` (FK)
- `item_type` (Service, Product - rare, Discount, Tax, Fee)
- `description` (e.g., "Study Abroad Counseling - USA", "IELTS Preparation Course")
- `service_id` (nullable FK to services catalog)
- `quantity` (usually 1 for services)
- `unit_price`, `line_total` (quantity × unit_price)
- `tax_percentage` (can differ per line item), `tax_amount`
- `discount_percentage`, `discount_amount`
- `subtotal` (line_total - discount + tax)
- `sort_order` (for display order on invoice)
- `created_at`, `updated_at`

**Example Invoice Breakdown:**

**Invoice INV-DKA-2025-00123 for Student "Rahim Ahmed":**

| Description | Qty | Unit Price | Line Total | Discount | Subtotal |
|-------------|-----|------------|------------|----------|----------|
| Study Abroad Counseling - Canada | 1 | ৳ 1,00,000 | ৳ 1,00,000 | - | ৳ 1,00,000 |
| University Application Fee (3 unis) | 3 | ৳ 5,000 | ৳ 15,000 | - | ৳ 15,000 |
| Document Processing | 1 | ৳ 10,000 | ৳ 10,000 | - | ৳ 10,000 |
| **Subtotal** | | | | | **৳ 1,25,000** |
| Early Bird Discount (10%) | | | | - ৳ 12,500 | - ৳ 12,500 |
| **Subtotal after Discount** | | | | | **৳ 1,12,500** |
| VAT @ 15% | | | | | ৳ 16,875 |
| **Total Amount** | | | | | **৳ 1,29,375** |

### 3.3 Invoice Creation

**Trigger Points:**

1. **Manual Creation:** Finance team or counselor creates invoice
2. **Automated (Workflow):** Student conversion triggers onboarding fee invoice
3. **Recurring Invoice:** Monthly installment invoices auto-generated
4. **Application-Linked:** When application created, invoice for application fee

**Invoice Creation Form:**

**Page:** `/invoices/create` or from Student detail → Financials tab → "Create Invoice"

**Step 1: Basic Information**

**Invoice Details:**
- Invoice Type: Dropdown (Service Fee, Installment, Application Fee, Other)
- Associated with: Pre-selected if coming from student page, else search/select student
- Bill To: Defaults to student, can change to family contact (dropdown)
- Invoice Date: Date picker (defaults to today)
- Due Date: Date picker (defaults to +7 days, configurable)
- Payment Terms: Dropdown (Due on Receipt, Net 7, Net 15, Net 30, Custom)

**Step 2: Line Items**

**Add Line Items Interface:**
- "Add Item" button (repeatable)
- Each line item:
  - Service: Dropdown (from services catalog) OR Free text description
  - Description: Auto-filled from service, editable (rich text for detailed breakdown)
  - Quantity: Number input (default 1)
  - Unit Price: Number input (auto-filled from service catalog, editable)
  - Discount: % or fixed amount (optional)
  - Tax: Checkbox "Apply VAT" (checked by default), % input (defaults to 15%)
  - Line Total: Auto-calculated, displayed
  - Remove button (trash icon)

**Quick Add Templates:**
- "Add from Template" button
- Dropdown: "Standard Counseling Package", "USA Application Package", "IELTS Course", etc.
- Template auto-populates multiple line items

**Summary Panel (Right Sidebar, Live Updates):**
- Subtotal: ৳ X
- Discount: - ৳ Y
- Tax (VAT 15%): + ৳ Z
- **Total: ৳ A** (large, bold)
- Currency: Dropdown (if multi-currency enabled)
- If foreign currency: Exchange rate input (auto-fetched or manual), Total in BDT: ৳ B

**Step 3: Additional Details**

**Payment Instructions:**
- Rich text editor (defaults to template from settings)
- Include bank details, bKash merchant number, office address for cash payment

**Terms & Conditions:**
- Rich text editor (defaults to template)
- Refund policy, late payment fee clause, etc.

**Internal Notes:**
- Text area (not shown on invoice, for staff reference)

**Attachments:**
- Attach files (service agreement, course details, etc.) to be sent with invoice

**Step 4: Stewardship & Workflow**

**Assign Stewardship:**
- Collection Responsible: Search/select user (defaults to student's primary counselor)
- Finance Contact: Search/select (defaults to branch's finance manager)
- Observers: Multi-select

**Actions on Save:**
- Save as Draft (invoice not issued, can be edited freely)
- Save and Issue (invoice posted, becomes immutable, status = Issued)
- Save, Issue and Send (invoice posted + email sent to student)

**Step 5: Review & Create**

- Preview invoice (shows exactly how student will see it)
- PDF preview in modal or new tab
- Edit button (go back to any step)
- Confirm button: "Issue Invoice" or "Save Draft"

**On Issue (is_posted = true):**
1. Invoice number assigned (if was draft without number)
2. Invoice status = Issued
3. is_posted = true (invoice now immutable)
4. Activity logged on student timeline: "Invoice issued: INV-DKA-2025-00123 for ৳ 1,29,375"
5. Accounts Receivable updated (if accrual accounting)
6. If "Send Email" selected: Email queued with PDF attachment
7. If workflow enabled: Trigger reminders, notifications
8. Stewardship created for assigned users
9. User redirected to invoice detail page

**Draft Invoices:**
- Can be edited freely
- Not counted in financial reports
- Useful for quotes/estimates (can be converted to invoice later)

### 3.4 Invoice Templates

**Purpose:** Pre-define invoice structures for common scenarios.

**invoice_templates** Table

**Schema:**
- `id`, `agency_id`, `template_name`, `description`
- `service_type` (Study Abroad, Visa, IELTS, Migration)
- `default_line_items` (JSON array of line items with description, price, tax)
- `default_terms`, `default_payment_instructions`
- `is_active`, `created_at`, `updated_at`

**Example Templates:**

**Template 1: "Standard Study Abroad Package - USA"**
- Line Items:
  - Counseling Fee: ৳ 80,000
  - 5 University Applications: ৳ 25,000
  - Visa Consultation: ৳ 30,000
  - Document Processing: ৳ 10,000
- Total: ৳ 1,45,000 + VAT
- Terms: 30% upfront, 40% on offer received, 30% on visa approval

**Template 2: "IELTS Preparation - 3 Months"**
- Line Items:
  - Course Fee: ৳ 15,000
  - Study Materials: ৳ 2,000
- Total: ৳ 17,000 + VAT
- Terms: Full payment before course start

**Template 3: "Installment 1 of 3"**
- Line Items:
  - Service Fee - Installment 1: ৳ 50,000
- Total: ৳ 50,000 + VAT
- Terms: Due immediately

**Using Templates:**
- During invoice creation, "Load Template" button
- Select template from dropdown
- Line items auto-populate
- Edit as needed before saving

### 3.5 Invoice Detail View

**Page:** `/invoices/{id}`

**Layout:**

**Header:**
- Invoice Number (large, prominent)
- Status Badge (color-coded: Draft=gray, Issued=blue, Sent=purple, Overdue=red, Paid=green)
- Payment Status Badge (Unpaid, Partially Paid, Fully Paid)
- Student Name + Code (link to student detail)
- Amount Due: ৳ X (red if overdue, green if paid)

**Actions Bar:**
- View PDF (opens invoice PDF in new tab)
- Download PDF
- Send Email (opens email composer with invoice attached)
- Send SMS Reminder (opens SMS composer)
- Record Payment (primary action button, prominent)
- Edit (only if status = Draft)
- Cancel Invoice (if issued but not paid, requires reason)
- More: Duplicate, Convert to Receipt, Activity Log

**Main Content (Two Columns):**

**Left Column (70%): Invoice Display**

**Rendered Invoice (HTML matching PDF):**

```
[Agency Logo]                                    INVOICE

{Agency Name}                                    Invoice #: INV-DKA-2025-00123
{Branch Address}                                 Date: 15 January 2025
{Phone, Email}                                   Due Date: 22 January 2025
TIN: {Tax ID}

BILL TO:
{Student Name}
{Student Address}
{Phone}
{Email}

---

DESCRIPTION                         QTY    UNIT PRICE    TAX     AMOUNT
Study Abroad Counseling - Canada    1      ৳ 1,00,000    15%     ৳ 1,00,000
University Application Fee          3      ৳ 5,000       15%     ৳ 15,000
Document Processing                 1      ৳ 10,000      15%     ৳ 10,000

                                                    Subtotal:    ৳ 1,25,000
                                        Discount (10%):  - ৳ 12,500
                                    Subtotal after Discount:    ৳ 1,12,500
                                             VAT @ 15%:    ৳ 16,875
                                                =============================
                                            TOTAL DUE:    ৳ 1,29,375

---

PAYMENT INSTRUCTIONS:
{Bank details, bKash number, office address}

TERMS & CONDITIONS:
{Terms text}

---
Thank you for your business!
```

**Right Column (30%): Invoice Details & Actions**

**Summary Card:**
- Invoice Date
- Due Date
- Days Overdue: X (if overdue, red text)
- Currency: BDT
- If foreign currency: Exchange Rate, Total in BDT

**Payment Summary Card:**
- Total Amount: ৳ 1,29,375
- Amount Paid: ৳ 50,000 (green)
- Amount Due: ৳ 79,375 (red if overdue)
- Progress Bar: 38.6% paid

**Payment History:**
- List of all payments made against this invoice
- Each payment:
  - Date, Amount, Method, Receipt #
  - Recorded by (user)
  - View Receipt link

**Stewardship Card:**
- Collection Responsible: {User name + avatar}
- Finance Contact: {User name}
- Change Pod button

**Timeline (Collapsible):**
- Invoice created by {User}
- Invoice sent to {Student Email}
- Invoice viewed by student (timestamp)
- Payment received: ৳ 50,000 (timestamp)
- Reminder sent (timestamp)
- All activities chronological

**Related Documents:**
- Service Agreement (if attached)
- Payment Receipts (links)
- Refund Records (if any)

### 3.6 Invoice Status Workflow

**Status Progression:**

```
DRAFT → ISSUED → SENT → VIEWED → PARTIALLY PAID → FULLY PAID
   ↓       ↓        ↓                    ↓
   └───────┴────────┴────────────────> OVERDUE
                                          ↓
                                     CANCELLED / REFUNDED
```

**Status Definitions:**

**DRAFT:**
- Invoice created but not finalized
- Can be edited freely
- Not counted in financial reports
- Not visible to student
- Actions: Edit, Delete, Issue

**ISSUED:**
- Invoice finalized and posted
- Immutable (can't edit, only cancel/refund)
- Counted in financial reports
- Visible to student in portal (if auto-published)
- Actions: Send, Record Payment, Cancel

**SENT:**
- Invoice emailed to student
- `sent_at` timestamp recorded
- Can track if email delivered/opened (email tracking)
- Actions: Resend, Record Payment, Send Reminder

**VIEWED:**
- Student opened invoice in portal or email
- `viewed_at` timestamp
- Indicates student is aware
- Actions: Record Payment, Send Reminder

**PARTIALLY PAID:**
- Some payment received, but not full amount
- `amount_paid > 0` and `amount_due > 0`
- Actions: Record Additional Payment, Send Reminder for Balance

**FULLY PAID:**
- `amount_due = 0`
- `paid_date` set to last payment date
- Actions: View Receipts, Generate Completion Certificate

**OVERDUE:**
- `due_date` passed and `amount_due > 0`
- Auto-flagged daily by cron job
- Actions: Send Overdue Notice, Apply Late Fee, Record Payment, Escalate

**CANCELLED:**
- Invoice voided (e.g., student withdrew before payment)
- Requires cancellation reason
- Cancellation creates reversing entry in accounting
- Actions: View Cancellation Details

**REFUNDED:**
- Payment was made, but refunded (e.g., visa rejection, service cancellation)
- Refund amount recorded
- Partial or full refund
- Actions: View Refund Details

**Automated Status Updates:**
- Issued → Sent: When email sent
- Sent → Viewed: When email opened or portal accessed
- Any → Overdue: Nightly cron checks due_date
- Any → Partially Paid: When first payment recorded
- Partially Paid → Fully Paid: When amount_due reaches 0

### 3.7 Invoice List & Management

**Page:** `/invoices`

**View Options:**
- List View (table)
- Summary View (cards with key metrics)

**Filters:**
- Status (Draft, Issued, Sent, Overdue, Paid, All)
- Payment Status (Unpaid, Partially Paid, Fully Paid)
- Student (search/select)
- Branch (multi-select)
- Date Range (Invoice Date, Due Date)
- Amount Range (min-max)
- Currency
- Assigned to (stewardship filter)
- Invoice Type

**List Table:**

| Column | Content | Sortable |
|--------|---------|----------|
| Invoice # | INV-DKA-2025-00123 (clickable) | Yes |
| Student | Name + Code | Yes |
| Date | Invoice Date | Yes |
| Due Date | Due Date (red if overdue) | Yes |
| Amount | Total amount with currency | Yes |
| Paid | Amount paid (green) | Yes |
| Due | Amount due (red if overdue) | Yes |
| Status | Status badge | Yes |
| Payment Status | Progress bar + badge | - |
| Actions | View, Send, Record Payment, More | - |

**Color Coding:**
- Overdue invoices: Entire row light red background
- Due today: Light yellow
- Paid: Light green (optional, can be filtered out)

**Summary Cards (Top of Page):**
- Total Outstanding: ৳ X,XXX,XXX (sum of all due amounts)
- Overdue Amount: ৳ Y,YYY,YYY (sum of overdue dues)
- This Month Revenue: ৳ Z,ZZZ,ZZZ (sum of paid invoices this month)
- Pending Collection: Count of unpaid invoices

**Bulk Actions:**
- Select multiple invoices (checkboxes)
- Bulk Send Email (send reminders to all selected)
- Bulk Send SMS
- Export Selected (CSV/Excel/PDF)
- Bulk Mark as Sent (if sent offline)

**Quick Search:**
- Search bar: Search by invoice number, student name, amount
- Autocomplete results dropdown

### 3.8 Recurring Invoices

**Use Case:** Monthly installment payments, recurring IELTS course fees, monthly retainer services.

**recurring_invoices** Table

**Schema:**
- `id`, `agency_id`, `branch_id`, `student_id`
- `template_name` (e.g., "Monthly Installment for Rahim Ahmed")
- `invoice_template_id` (FK to invoice templates)
- `recurrence_pattern` (daily, weekly, monthly, yearly)
- `recurrence_interval` (every X days/weeks/months, e.g., every 1 month)
- `start_date` (when to generate first invoice)
- `end_date` (nullable - when to stop, or after X occurrences)
- `occurrences_limit` (e.g., generate 3 invoices then stop)
- `occurrences_count` (how many generated so far)
- `next_invoice_date` (calculated, when to generate next)
- `auto_send` (boolean - auto-email when generated)
- `is_active` (can pause/resume)
- `line_items` (JSON - invoice line items template)
- `total_amount`, `currency`
- `created_at`, `updated_at`

**Recurring Invoice Setup:**

**From Student Detail → Financials → "Set Up Recurring Invoice"**

**Form:**
1. **Invoice Details:**
   - Service Description
   - Line items (same as regular invoice)
   - Total amount

2. **Recurrence Settings:**
   - Frequency: Dropdown (Monthly, Quarterly, Yearly, Custom)
   - Interval: If custom, specify (every X days/weeks/months)
   - Start Date: When to generate first invoice
   - End After: Radio buttons
     - Number of occurrences: Input (e.g., 3 invoices)
     - Specific end date: Date picker
     - Never (until manually stopped)

3. **Invoice Settings:**
   - Payment Terms: Due X days after invoice date
   - Auto-send email: Checkbox
   - Assign collection to: User selector

4. **Preview:**
   - Shows schedule: "Invoice 1 on 15 Jan, Invoice 2 on 15 Feb, Invoice 3 on 15 Mar"
   - Total commitment: ৳ X

5. **Save Recurring Invoice**

**Automatic Generation:**
- Daily cron job (runs at 12:01 AM)
- Checks all active recurring invoices where `next_invoice_date = today`
- Generates invoice from template
- Links to recurring invoice record
- Updates `next_invoice_date` based on pattern
- Increments `occurrences_count`
- If `occurrences_count >= occurrences_limit`, sets `is_active = false`
- If `auto_send = true`, emails invoice to student
- Notification to collection responsible user

**Managing Recurring Invoices:**

**Page:** `/invoices/recurring`

**List View:**
- Active recurring invoices
- Each row: Student, Description, Frequency, Next Invoice Date, Total per Invoice, Occurrences (3 of 5), Actions

**Actions:**
- View Schedule (shows all past and future invoices)
- Pause (temporarily stop generation)
- Resume
- Edit (change amount, frequency - affects future invoices only)
- Cancel (stop and don't generate more)
- Generate Now (manually trigger next invoice before scheduled date)

---

## 4. PAYMENT PROCESSING

### 4.1 Payment Entity Structure

**payments** Table

**Core Fields:**
- `id`, `agency_id`, `branch_id`
- `payment_number` (unique, auto-generated: PAY-DKA-2025-00456 or RCP-DKA-2025-00456)
- `payment_type` (Invoice Payment, Advance Payment, Refund, Expense Payment, Salary Payment)

**Association:**
- `payable_type`, `payable_id` (Invoice, Student - for advance, Expense, Employee)
- Most common: Invoice

**Payer Information:**
- `paid_by_student_id` (FK)
- `paid_by_contact_id` (if family member paid)
- `payer_name`, `payer_phone` (denormalized for receipt)

**Financial Details:**
- `amount` (payment amount)
- `currency` (BDT, USD, etc.)
- `exchange_rate` (if foreign currency)
- `amount_in_base_currency` (for reporting)

**Payment Method:**
- `payment_method` (Cash, Bank Transfer, bKash, Nagad, Rocket, Card, Cheque, Other)
- `payment_gateway` (nullable - if card: SSLCommerz, Stripe, PayPal, etc.)
- `transaction_id` (payment gateway transaction ID or bank reference number)
- `payment_account_id` (FK to accounts - which bank/bKash account received payment)

**Method-Specific Details (JSON):**
- `payment_details` (JSON field storing method-specific data):
  - **Cash:** `{ "received_by": "User Name", "denomination_breakdown": {...} }`
  - **Bank Transfer:** `{ "bank_name": "...", "account_number": "...", "reference": "..." }`
  - **bKash/Nagad/Rocket:** `{ "sender_number": "01712345678", "transaction_id": "ABC123XYZ", "fee": 0 }`
  - **Card:** `{ "card_last4": "1234", "card_brand": "Visa", "gateway_fee": 50 }`
  - **Cheque:** `{ "cheque_number": "123456", "bank": "...", "cheque_date": "...", "clearing_date": "..." }`

**Status:**
- `payment_status` (Pending, Completed, Failed, Reversed, Refunded)
- For most payments: Created as Completed immediately
- For Cheque: Pending → Completed (after clearing)
- For Card: Pending → Completed/Failed (based on gateway response)

**Dates:**
- `payment_date` (when payment made)
- `recorded_at` (when entered in system, usually same as payment_date)
- `cleared_date` (for cheques, when bank cleared)

**Reconciliation:**
- `is_reconciled` (boolean - matched with bank statement)
- `reconciled_at`, `reconciled_by_user_id`

**Receipt:**
- `receipt_number` (unique, can be same as payment_number or separate: RCP-00456)
- `receipt_sent_at` (when emailed/SMS to student)

**Metadata:**
- `recorded_by_user_id` (staff who recorded payment)
- `notes` (internal notes)
- `created_at`, `updated_at`, `deleted_at`

### 4.2 Recording Payment (Manual Entry)

**Trigger:** Staff receives payment (cash, bank transfer notification, bKash confirmation)

**Record Payment Form:**

**Access Points:**
1. From Invoice Detail → "Record Payment" button (most common)
2. From Student Detail → Financials → "Record Payment"
3. From Payments List → "New Payment"

**Form Fields:**

**Step 1: Payment Basics**

**If from Invoice:** Invoice pre-selected, amount defaults to amount_due
**If from Student:** Select invoice from dropdown (shows unpaid/partially paid invoices) OR "Advance Payment (no invoice yet)"

**Payment Information:**
- Payment Date: Date picker (defaults to today, can backdate if needed)
- Amount: Number input (defaults to full amount due, can be partial)
  - If amount > amount_due: Warning "Overpayment detected. Excess: ৳ X will be credited."
- Currency: Dropdown (defaults to invoice currency)
- If foreign currency: Exchange rate input (auto-fetched)

**Step 2: Payment Method**

**Method Selector (Radio buttons or Tabs):**

**A. Cash**
- Received by: User dropdown (defaults to logged-in user)
- Denomination breakdown (optional, for cash register reconciliation):
  - ৳ 1000 × ___ = ৳ ___
  - ৳ 500 × ___ = ৳ ___
  - ৳ 100 × ___ = ৳ ___
  - ৳ 50 × ___ = ৳ ___
  - Total: ৳ ___ (must match payment amount)
- Cash Account: Dropdown (Cash on Hand, Petty Cash)

**B. Bank Transfer**
- Bank Account: Dropdown (agency's bank accounts)
- Reference/Transaction ID: Text input (from bank SMS or statement)
- Sender Account Name: Text input (student or parent name)
- Sender Bank: Text input (optional)
- Transfer Date: Date picker (can differ from recording date)

**C. bKash**
- Agency bKash Account: Dropdown (if multiple accounts)
- Sender Number: Phone input (e.g., 01712345678)
- Transaction ID: Text input (bKash TrxID, e.g., BKJ123XYZ)
- bKash Fee: Number input (if agency absorbs fee, record here)
- Screenshot: File upload (optional, attach bKash SMS screenshot)

**D. Nagad**
- Similar to bKash
- Agency Nagad Account, Sender Number, Transaction ID, Fee, Screenshot

**E. Rocket**
- Similar to bKash/Nagad

**F. Card (via Payment Gateway)**
- Payment Gateway: Dropdown (SSLCommerz, Stripe, bKash Payment Gateway, etc.)
- This option triggers online payment (explained in Section 5)
- For manual entry (offline card swipe):
  - Card Last 4 Digits: Input
  - Card Brand: Dropdown (Visa, MasterCard, Amex)
  - Transaction ID: Input
  - Gateway Fee: Input
  - Gateway Account: Dropdown

**G. Cheque**
- Cheque Number: Input
- Bank Name: Input
- Cheque Date: Date picker
- Cheque Amount: (should match payment amount)
- Expected Clearing Date: Date picker (usually +3-7 days)
- Status: Dropdown (Received, Deposited, Cleared, Bounced)
  - If Received/Deposited: Payment status = Pending
  - If Cleared: Payment status = Completed
- Cheque Image: File upload (scan of cheque)

**Step 3: Additional Details**

**Receipt Information:**
- Auto-generate Receipt Number: Checkbox (checked, generates RCP-DKA-2025-XXX)
- Send Receipt Email: Checkbox (checked, sends email with PDF receipt)
- Send Receipt SMS: Checkbox (sends SMS with receipt number and amount)

**Notes:**
- Internal Notes: Text area (not shown on receipt)
- Receipt Notes: Text area (shown on receipt, e.g., "Thank you for your payment")

**Allocation (if Overpayment or Multiple Invoices):**
- If paying ৳ 60,000 but invoice due is ৳ 50,000:
  - Option 1: Overpayment (৳ 10,000 credit to student account for future invoices)
  - Option 2: Allocate to multiple invoices (show list, allocate ৳ 50K to Invoice 1, ৳ 10K to Invoice 2)

**Step 4: Review & Record**

- Summary panel shows all details
- Preview receipt (optional)
- Button: "Record Payment" (primary, prominent)

**On Record:**

1. **Payment Record Created:**
   - Payment saved with all details
   - If payment_method = Card/bKash/Nagad and via gateway: Payment status = Pending (until gateway confirms)
   - Else: Payment status = Completed

2. **Invoice Updated:**
   - `amount_paid` increased by payment amount
   - `amount_due` decreased
   - If `amount_due = 0`: `payment_status = Fully Paid`, `paid_date = payment_date`
   - If `amount_due < total_amount` and `> 0`: `payment_status = Partially Paid`

3. **Accounting Entry (if enabled):**
   - Debit: Bank/Cash/bKash Account (asset)
   - Credit: Accounts Receivable (asset) OR Service Revenue (revenue, if cash basis)

4. **Receipt Generated:**
   - PDF receipt created (template-based)
   - Stored with payment record
   - If "Send Email" checked: Email queued with PDF attachment
   - If "Send SMS" checked: SMS sent "Payment received: ৳ X. Receipt: RCP-XXX. Thank you! - {Agency}"

5. **Activities Logged:**
   - On invoice timeline: "Payment received: ৳ X via {Method} by {User}"
   - On student timeline: Same
   - On payment record: "Payment recorded by {User}"

6. **Notifications:**
   - If invoice now fully paid: Notification to all invoice stewards "Invoice INV-XXX fully paid"
   - If counselor has commission on this payment: Notification "Commission eligible from payment RCP-XXX"

7. **Workflow Triggers (if configured):**
   - If "First Payment Received" event: Trigger "Start Document Collection" tasks
   - If "Final Payment Received" event: Trigger "Issue Completion Certificate"

8. **User Redirected:**
   - To payment detail page OR back to invoice detail
   - Success message: "Payment of ৳ X recorded successfully. Receipt sent to student."

### 4.3 Payment Detail View

**Page:** `/payments/{id}`

**Header:**
- Receipt Number: RCP-DKA-2025-00456
- Payment Status Badge (Completed, Pending, Failed)
- Amount: ৳ 50,000 (large, prominent)
- Payment Method Badge (Cash, bKash, Bank Transfer)

**Actions:**
- View Receipt (PDF)
- Download Receipt
- Send Receipt Email
- Send Receipt SMS
- Edit (only if payment_status = Pending, or within X hours of creation - configurable)
- Reverse Payment (creates reversing entry, used for errors)
- Mark as Reconciled (finance manager action)

**Main Content:**

**Payment Information Card:**
- Payment Number: RCP-DKA-2025-00456
- Payment Date: 16 Jan 2025
- Amount: ৳ 50,000
- Currency: BDT
- Payment Method: bKash
- Transaction ID: BKJ123XYZ456
- Sender Number: 01712345678
- bKash Fee: ৳ 0
- Received in Account: bKash Business Account - 01700000000

**Invoice Information Card:**
- Invoice Number: INV-DKA-2025-00123 (link)
- Invoice Total: ৳ 1,29,375
- Amount Paid (Before): ৳ 0
- This Payment: ৳ 50,000
- Amount Paid (After): ৳ 50,000
- Amount Due: ৳ 79,375

**Payer Information Card:**
- Student: Rahim Ahmed (STD-DKA-2025-0123)
- Paid by: Rahim Ahmed (Self) OR Father - Kamal Ahmed (if contact)
- Phone: 01712345678
- Email: rahim@email.com

**Receipt Information:**
- Receipt Number: RCP-DKA-2025-00456
- Receipt Generated: 16 Jan 2025 10:45 AM
- Receipt Sent: Yes (Email sent to rahim@email.com on 16 Jan 10:46 AM)
- SMS Sent: Yes (on 16 Jan 10:46 AM)

**Reconciliation Status:**
- Bank Reconciled: No
- (Or) Reconciled: Yes on 20 Jan 2025 by Finance Manager Sadia

**Internal Notes:**
- (If any notes added)

**Timeline:**
- Payment recorded by User X
- Receipt generated
- Email sent to student
- SMS sent to student
- Payment reconciled (if applicable)

**Rendered Receipt Preview:**
- Shows receipt as student sees it (HTML or embedded PDF)

---

## 5. PAYMENT GATEWAY INTEGRATION SYSTEM

### 5.1 Integration Philosophy

**Goal:** Admin can integrate ANY payment gateway (local Bangladesh or international) without developer help, using GUI-only configuration.

**Supported Payment Types:**
1. **Online Card Payments:** SSLCommerz (most popular in Bangladesh), Stripe, PayPal
2. **Mobile Wallets:** bKash Payment Gateway API, Nagad Payment API, Rocket
3. **International:** Stripe, PayPal, Razorpay (for Indian students)

**Integration Architecture:**

**payment_gateways** Table

**Schema:**
- `id`, `agency_id`
- `gateway_name` (e.g., "SSLCommerz", "bKash PGW", "Stripe")
- `gateway_type` (Card, MobileWallet, BankTransfer, Other)
- `gateway_provider` (sslcommerz, stripe, paypal, bkash_pgw, nagad, custom)
- `is_active` (enable/disable gateway)
- `is_test_mode` (sandbox/production toggle)
- `display_name` (shown to students: "Pay with Credit Card", "Pay with bKash")
- `logo_url` (gateway logo to display on payment page)
- `supported_currencies` (JSON array: ["BDT", "USD"])
- `configuration` (JSON - stores all API credentials and settings)
- `webhook_url` (auto-generated unique URL for gateway to send callbacks)
- `webhook_secret` (for signature verification)
- `transaction_fee_type` (Fixed, Percentage, Both)
- `transaction_fee_fixed`, `transaction_fee_percentage`
- `who_pays_fee` (Agency, Customer, Split)
- `sort_order` (display order on payment page)
- `created_at`, `updated_at`

### 5.2 Gateway Configuration Interface (Admin GUI)

**Page:** Settings → Integrations → Payment Gateways

**Gateway List View:**
- Table: Gateway Name, Type, Status (Active/Inactive), Test Mode, Actions
- "Add Payment Gateway" button

**Add/Edit Gateway Form:**

**Step 1: Select Gateway Provider**

**Provider Selection (Radio cards with logos):**
- **Popular in Bangladesh:**
  - SSLCommerz (recommended for Bangladeshi agencies)
  - bKash Payment Gateway
  - Nagad Payment Gateway
  - Rocket Payment (if available)
- **International:**
  - Stripe
  - PayPal
  - Razorpay
- **Custom API (Advanced):**
  - For any other gateway with API documentation

**Step 2: Basic Configuration**

**Gateway Details:**
- Gateway Name: Text input (e.g., "SSLCommerz Live")
- Display Name: Text input (shown to customers: "Pay with Card/Mobile Banking")
- Gateway Type: Auto-filled based on provider, editable dropdown
- Upload Logo: File upload (shown on payment page)
- Supported Currencies: Multi-select (BDT, USD, GBP, EUR, etc.)

**Mode:**
- Test Mode: Toggle (enables sandbox/test credentials)
- Live Mode: (uses production credentials)

**Step 3: API Credentials (Provider-Specific)**

**For SSLCommerz:**
```
Store ID: [text input] (provided by SSLCommerz)
Store Password: [password input]
API Endpoint: [auto-filled: https://securepay.sslcommerz.com]
(If test mode: https://sandbox.sslcommerz.com)
```

**For bKash Payment Gateway:**
```
App Key: [text input]
App Secret: [password input]
Username: [text input]
Password: [password input]
API Version: [dropdown: v1.2.0-beta]
API Base URL: [auto-filled based on mode]
```

**For Stripe:**
```
Publishable Key: [text input] (starts with pk_live_ or pk_test_)
Secret Key: [password input] (starts with sk_live_ or sk_test_)
Webhook Signing Secret: [password input] (for webhook verification)
```

**For PayPal:**
```
Client ID: [text input]
Client Secret: [password input]
Mode: [dropdown: Sandbox / Live]
```

**For Custom API:**
```
API Endpoint (Initiate Payment): [URL input]
HTTP Method: [dropdown: POST / GET]
Authentication Type: [dropdown: API Key / OAuth / Basic Auth / Custom Header]
API Key Header Name: [text input] (e.g., "X-API-Key")
API Key Value: [password input]
Request Payload Format: [Code editor - JSON template with variables]
Example:
{
  "amount": "{{amount}}",
  "currency": "{{currency}}",
  "reference": "{{invoice_number}}",
  "callback_url": "{{callback_url}}",
  "customer_email": "{{customer_email}}"
}

Response Success Field: [text input] (JSON path, e.g., "data.payment_url")
Response Transaction ID Field: [text input] (e.g., "data.transaction_id")

Callback/Webhook URL: [auto-generated, read-only, copyable]
Webhook Verification Method: [dropdown: Signature / Secret / None]
Webhook Secret: [password input]
```

**Step 4: Transaction Fees**

**Fee Configuration:**
- Gateway charges transaction fee: Yes/No toggle
- If Yes:
  - Fee Type: Dropdown (Fixed Amount, Percentage, Fixed + Percentage)
  - Fixed Fee: Number input (e.g., ৳ 25 per transaction)
  - Percentage Fee: Number input (e.g., 2.5%)
  - Who Pays: Radio (Agency absorbs / Customer pays / Split 50-50)
  - Display Fee to Customer: Toggle (show fee breakdown before payment)

**Step 5: Advanced Settings**

**Payment Flow:**
- Redirect vs. Embedded: Radio
  - Redirect: Customer redirected to gateway's payment page
  - Embedded: Payment form embedded in Meridian portal (if gateway supports)
- Success Redirect URL: Auto-filled (`https://agency.meridian.com/payments/success`)
- Failure Redirect URL: Auto-filled (`https://agency.meridian.com/payments/failed`)
- Cancel Redirect URL: Auto-filled (`https://agency.meridian.com/payments/cancelled`)

**Webhook Configuration:**
- Webhook URL: [Display only, copyable] `https://agency.meridian.com/webhooks/payment/{unique_token}`
- Instructions: "Add this URL to your {Gateway} webhook settings"
- Webhook Events to Listen: Checkboxes (payment.success, payment.failed, payment.pending, refund.completed)

**Auto-Reconciliation:**
- Auto-mark payment as completed on webhook: Toggle (enabled by default)
- Require manual verification for large amounts: Toggle
  - If enabled, Threshold: Number input (e.g., > ৳ 1,00,000 requires manual approval)

**Step 6: Test Connection**

- "Test Connection" button
- System makes test API call with dummy data
- If Test Mode: Uses sandbox credentials
- Shows result: ✓ Connection successful OR ✗ Error: {error message}
- If successful: "Gateway ready to use!"

**Step 7: Save & Activate**

- Save Gateway Configuration
- Toggle: Activate Gateway (makes it available on payment page)

**On Save:**
- Gateway configuration stored in database (API keys encrypted)
- Webhook URL generated if not exists
- Gateway appears in payment options for students

### 5.3 Student-Facing Online Payment Flow

**Trigger:** Student receives invoice, clicks "Pay Now" in email or portal

**Payment Page:** `/invoices/{id}/pay` (student portal)

**Page Layout:**

**Header:**
- Invoice Summary:
  - Invoice #: INV-DKA-2025-00123
  - Amount Due: ৳ 79,375
  - Due Date: 22 Jan 2025 (X days remaining)

**Payment Method Selection:**

**Displayed as Cards/Tiles (active gateways only):**

**Tile 1: bKash**
- bKash logo
- "Pay with bKash"
- "Instant payment via bKash app"
- If fee: "Fee: ৳ 20 (2.5%)"
- Radio button

**Tile 2: Credit/Debit Card**
- Card icons (Visa, MasterCard, Amex)
- "Pay with Card"
- "Secure payment via SSLCommerz"
- If fee: "Fee: ৳ 50 (2%)"
- Radio button

**Tile 3: Bank Transfer (Manual)**
- Bank icon
- "Bank Transfer"
- "Transfer to our bank account and upload proof"
- "No fees"
- Radio button

**Tile 4: Pay at Office**
- Office icon
- "Pay in Person"
- "Visit our office to pay via cash/card"
- "No online fees"
- Radio button (doesn't process payment, just shows instructions)

**Step 2: Payment Details**

**If bKash selected (via bKash Payment Gateway API):**
- Amount to Pay: ৳ 79,375 (if customer pays fee: ৳ 79,395)
- Your bKash Number: Input field (01XXXXXXXXX)
- Agreement Checkbox: "I agree to the payment terms"
- "Proceed to Pay" button

**On Proceed:**
1. System calls bKash API `/checkout/create`
2. Receives `paymentID` and `bkashURL`
3. Redirects student to bKash app/web
4. Student enters PIN, confirms
5. bKash redirects back with payment status
6. System calls bKash API `/checkout/execute` to finalize
7. If success: Payment record created, invoice updated, receipt sent
8. Student sees success page

**If Card selected (via SSLCommerz):**
- Amount to Pay: ৳ 79,375 + fee
- Customer Details (pre-filled from student profile):
  - Name
  - Email
  - Phone
- "Proceed to Secure Payment" button

**On Proceed:**
1. System calls SSLCommerz API `/gwprocess/v4.php` with payload:
   ```json
   {
     "store_id": "...",
     "store_passwd": "...",
     "total_amount": 79375,
     "currency": "BDT",
     "tran_id": "INV-DKA-2025-00123-PAY-001",
     "success_url": "https://agency.meridian.com/payments/sslcommerz/success",
     "fail_url": "https://agency.meridian.com/payments/sslcommerz/fail",
     "cancel_url": "https://agency.meridian.com/payments/sslcommerz/cancel",
     "cus_name": "Rahim Ahmed",
     "cus_email": "rahim@email.com",
     "cus_phone": "01712345678",
     "product_name": "Study Abroad Counseling Service",
     "product_category": "Service",
     "product_profile": "general"
   }
   ```
2. SSLCommerz returns `GatewayPageURL`
3. Student redirected to SSLCommerz payment page
4. Student enters card details, 3D Secure OTP
5. SSLCommerz processes payment
6. Redirects to success/fail URL
7. SSLCommerz also sends IPN (Instant Payment Notification) to webhook

**Webhook Handler: `/webhooks/payment/sslcommerz/{token}`**

**On Webhook Received:**
1. Verify signature (validate `verify_sign` from SSLCommerz)
2. Extract data: `tran_id`, `amount`, `status`, `card_type`, `bank_tran_id`
3. Find pending payment by `tran_id`
4. If status = "VALID" or "VALIDATED":
   - Update payment: `payment_status = Completed`, `transaction_id = bank_tran_id`
   - Update invoice: `amount_paid += amount`, update payment_status
   - Generate receipt
   - Send receipt email/SMS
   - Log activity
   - Trigger workflows
5. If status = "FAILED" or "CANCELLED":
   - Update payment: `payment_status = Failed`
   - Log activity
   - Send notification to student: "Payment failed, please try again"
6. Return 200 OK to SSLCommerz

**Student Success Page:**
- Confetti animation
- "Payment Successful! 🎉"
- Receipt Number: RCP-DKA-2025-00456
- Amount Paid: ৳ 79,375
- Payment Method: Visa Card ending in 1234
- Transaction ID: SSL123XYZ789
- "Download Receipt" button
- "View Invoice" button
- "Return to Dashboard" button

**Student Failure Page:**
- "Payment Failed"
- Reason: {gateway error message}
- "Try Again" button (back to payment method selection)
- "Contact Support" button

### 5.4 Payment Gateway Transaction Log

**gateway_transactions** Table (Audit Log)

**Schema:**
- `id`, `agency_id`, `payment_gateway_id`
- `invoice_id`, `payment_id` (nullable initially, linked after payment created)
- `transaction_reference` (unique ID from gateway)
- `amount`, `currency`, `gateway_fee`
- `status` (initiated, pending, success, failed, cancelled, refunded)
- `request_payload` (JSON - what we sent to gateway)
- `response_payload` (JSON - what gateway returned)
- `webhook_payload` (JSON - webhook data received)
- `error_message` (if failed)
- `created_at`, `updated_at`

**Purpose:**
- Full audit trail of all gateway interactions
- Debugging failed payments
- Reconciliation with gateway settlement reports
- Security monitoring

**Admin View: Payment Gateway Transactions**

**Page:** Financials → Payment Gateways → {Gateway} → Transactions

**List View:**
- Filters: Status, Date Range, Amount Range
- Table: Transaction Ref, Invoice, Amount, Status, Gateway, Date, Actions
- Actions: View Details, Retry (if failed), Refund

**Transaction Detail:**
- Shows full request/response payloads (formatted JSON)
- Timeline of status changes
- Link to payment record (if created)
- Link to invoice

---

## 6. MULTI-CURRENCY SYSTEM

### 6.1 Currency Management

**currencies** Table (Preloaded with major currencies)

**Schema:**
- `id`, `currency_code` (ISO 4217: BDT, USD, GBP, EUR, CAD, AUD)
- `currency_name` (Bangladeshi Taka, US Dollar, etc.)
- `currency_symbol` (৳, $, £, €)
- `decimal_places` (2 for most, 0 for BDT if preferred)
- `is_active`, `is_base_currency` (only one can be base - BDT for BD agencies)
- `created_at`, `updated_at`

**Supported Currencies (Seeded):**
- BDT: Bangladeshi Taka ৳
- USD: US Dollar $
- GBP: British Pound £
- EUR: Euro €
- CAD: Canadian Dollar CA$
- AUD: Australian Dollar A$
- NZD: New Zealand Dollar NZ$
- INR: Indian Rupee ₹
- MYR: Malaysian Ringgit RM

### 6.2 Exchange Rate Management

**exchange_rates** Table

**Schema:**
- `id`, `agency_id`
- `from_currency_code`, `to_currency_code`
- `rate` (conversion rate: 1 USD = 110 BDT, so rate = 110)
- `effective_date` (when this rate is effective from)
- `source` (Manual, API, Bank)
- `is_active`
- `created_at`, `updated_at`

**Exchange Rate Configuration:**

**Page:** Settings → Finance → Exchange Rates

**View:**
- Matrix table showing all currency pairs
- Example:

|  | BDT | USD | GBP | EUR | CAD | AUD |
|---|-----|-----|-----|-----|-----|-----|
| **BDT** | 1 | 0.0091 | 0.0071 | 0.0084 | 0.0123 | 0.0137 |
| **USD** | 110 | 1 | 0.78 | 0.92 | 1.35 | 1.50 |
| **GBP** | 141 | 1.28 | 1 | 1.18 | 1.73 | 1.92 |

**Update Rates:**

**Manual Update:**
- Click on any cell
- Input modal: New Rate, Effective Date
- Save
- Historical rates preserved (for past transaction accuracy)

**API Auto-Update:**
- Toggle: "Enable Auto-Update"
- API Provider: Dropdown (Exchange Rate API, Open Exchange Rates, Custom)
- API Key: Input
- Update Frequency: Dropdown (Hourly, Daily, Weekly)
- "Fetch Now" button (manual trigger)

**API Integration (Example: exchangerate-api.io):**
- Cron job runs daily at 9 AM
- Calls: `https://api.exchangerate-api.io/v4/latest/BDT`
- Receives all exchange rates relative to BDT
- Updates `exchange_rates` table with new effective_date = today
- Notification to finance manager: "Exchange rates updated"

**Bank Rate Import:**
- Some agencies use their bank's official rates
- "Import from File" button
- Upload CSV with: From, To, Rate, Date
- System parses and creates exchange rate records

### 6.3 Multi-Currency in Invoices & Payments

**Invoicing in Foreign Currency:**

**Use Case:** Student paying university tuition in USD, agency invoicing for the service fee portion in USD.

**Invoice Creation:**
- Currency: Dropdown (BDT, USD, GBP, etc.)
- If foreign currency selected:
  - Line items entered in that currency
  - Exchange rate auto-fetched (from exchange_rates table)
  - Display: "Total: $1,200 (approx ৳ 1,32,000 at rate 110)"
  - Both amounts stored: `total_amount = 1200`, `currency = USD`, `total_in_base_currency = 132000`

**Payment in Foreign Currency:**
- Student pays $1,200 via PayPal
- Payment recorded in USD
- Exchange rate on payment date used
- If different from invoice rate: Exchange gain/loss calculated and recorded

**Exchange Gain/Loss Tracking:**

**exchange_adjustments** Table
- `id`, `agency_id`, `invoice_id`, `payment_id`
- `invoice_amount_base`, `payment_amount_base`, `difference`
- `gain_or_loss` (Gain / Loss)
- `created_at`

**Example:**
- Invoice: $1,200 at rate 110 = ৳ 1,32,000
- Payment received: $1,200 at rate 112 (rate increased) = ৳ 1,34,400
- Exchange Gain: ৳ 2,400
- Recorded in income as "Foreign Exchange Gain"

**Multi-Currency Reporting:**
- Reports can be generated in any currency
- Dropdown: "View report in: BDT / USD / GBP"
- All amounts converted using latest exchange rate
- Note displayed: "Converted at rate X on date Y"

## Financial Management - Part B (Expenses, Commissions, Reporting & Reconciliation)

---

## 7. EXPENSE MANAGEMENT

### 7.1 Expense Entity Structure

**expenses** Table

**Core Fields:**
- `id`, `agency_id`, `branch_id`
- `expense_number` (auto-generated: EXP-DKA-2025-00089)
- `expense_category_id` (FK to expense_categories)
- `expense_type` (Operational, Staff, Marketing, Travel, Office Supplies, Professional Fees, Other)

**Expense Details:**
- `vendor_id` (nullable FK to vendors table)
- `vendor_name` (denormalized, can be free text if no vendor record)
- `description` (rich text - what was purchased/paid for)
- `expense_date` (when expense incurred)
- `amount`, `currency`
- `exchange_rate` (if foreign currency)
- `amount_in_base_currency`
- `tax_amount`, `tax_percentage` (if VAT applicable)

**Payment Information:**
- `payment_method` (Cash, Bank Transfer, Card, Cheque, bKash, Nagad, Due/Payable)
- `payment_status` (Pending, Paid, Partially Paid, Overdue)
- `paid_date`, `payment_reference`
- `paid_from_account_id` (FK to accounts - which account was debited)

**Approval Workflow:**
- `approval_status` (Draft, Pending Approval, Approved, Rejected, Cancelled)
- `submitted_by_user_id`, `submitted_at`
- `approved_by_user_id`, `approved_at`
- `rejection_reason` (if rejected)
- `requires_approval` (boolean - based on amount threshold)

**Categorization:**
- `is_billable` (boolean - can this be billed to a client? e.g., courier cost for student documents)
- `billable_to_student_id` (nullable FK if billable)
- `invoice_id` (nullable FK - if billed, which invoice)
- `project_id` (nullable FK - if expense for specific project)
- `is_recurring` (boolean)
- `recurrence_pattern` (JSON - for recurring expenses like rent)

**Attachments:**
- `receipt_document_id` (FK to documents - scanned receipt/invoice)
- `has_receipt` (boolean flag)

**Accounting:**
- `account_id` (FK to accounts - expense account: Rent, Utilities, etc.)
- `is_posted` (boolean - posted to accounting, immutable after)

**Metadata:**
- `notes` (internal notes)
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

### 7.2 Expense Categories

**expense_categories** Table

**Schema:**
- `id`, `agency_id`
- `category_name` (Rent, Utilities, Salaries, Marketing, Travel, etc.)
- `category_code` (RENT, UTIL, SAL, MRKT, TRVL)
- `parent_category_id` (nullable FK - hierarchical categories)
- `account_id` (FK to chart of accounts - default account for this category)
- `requires_approval` (boolean - expenses in this category need approval)
- `approval_threshold` (amount above which approval needed, e.g., > ৳ 10,000)
- `is_active`, `created_at`, `updated_at`

**Predefined Categories (Seeded for Bangladesh Consultancy):**

**1. Office & Rent (5200 series)**
- Office Rent
- Security Deposit
- Office Maintenance
- Cleaning Services

**2. Utilities (5300 series)**
- Electricity
- Water
- Internet & Telephone
- Gas

**3. Salaries & Benefits (5000 series)**
- Monthly Salaries (links to payroll, covered in HRM)
- Bonuses
- Overtime
- Staff Welfare

**4. Marketing & Advertising (5400 series)**
- Facebook Ads
- Google Ads
- Print Media (Newspapers, Magazines)
- Outdoor Advertising (Billboards, Banners)
- Event Sponsorships
- Education Fair Booth
- Promotional Materials (Brochures, Flyers)
- Website Maintenance
- SEO/SEM Services

**5. Travel & Conveyance (5600 series)**
- Staff Transportation
- Fuel
- Vehicle Maintenance
- Parking
- Client Visit Travel
- Conference/Training Travel
- International Travel (university visits)

**6. Office Supplies (5500 series)**
- Stationery
- Printing & Photocopying
- Furniture
- Equipment (Computers, Printers)
- Software Subscriptions (non-Meridian)

**7. Professional Fees (5700 series)**
- Legal Fees
- Accounting/Audit Fees
- Consultancy Fees
- Visa Fees (for staff business travel)
- Trademark/Registration Fees

**8. Communication (5300 series)**
- Mobile Bills
- Courier & Postal
- SMS Credits (for student communication)

**9. Banking & Finance (5800 series)**
- Bank Charges
- Payment Gateway Fees
- Loan Interest
- Exchange Loss

**10. Miscellaneous (6000 series)**
- Repairs & Maintenance
- Insurance (Office, Employee)
- Tea/Coffee/Refreshments
- Staff Training
- Recruitment Costs
- Depreciation (auto-calculated)

### 7.3 Expense Creation & Submission

**Access Points:**
1. Main navigation → Expenses → "Add Expense"
2. Quick add widget (for frequent small expenses)
3. From mobile app (staff can submit on-the-go)

**Expense Submission Form:**

**Step 1: Expense Details**

**Basic Information:**
- Expense Date: Date picker (defaults to today, can backdate)
- Expense Category: Dropdown (hierarchical, searchable)
  - Shows: Category Name with icon
  - If category has subcategories: Expandable tree
- Description: Rich text area (required)
  - Placeholder: "e.g., Facebook Ads campaign for January, targeting Dhaka students"
- Amount: Number input (required)
- Currency: Dropdown (defaults to BDT)
- VAT/Tax: Checkbox "VAT applicable" (if checked, auto-calculates 15%)
  - Editable percentage input

**Vendor Information:**
- Vendor: Autocomplete dropdown (searches existing vendors)
  - If vendor not found: "Add New Vendor" inline button
    - Quick add: Vendor Name, Phone, Email (minimal)
  - Or free text if one-time vendor

**Payment Details:**
- Payment Method: Dropdown (Cash, Bank Transfer, Card, bKash, Nagad, Cheque, On Credit/Due)
- If "Cash": Select cash account (Petty Cash, Cash on Hand)
- If "Bank Transfer": Select bank account, add reference number
- If "bKash/Nagad": Add transaction ID
- If "Cheque": Cheque number, bank, date
- If "On Credit/Due": Payment due date (creates payable)
- Payment Status: Auto-set based on method
  - Cash/Transfer/bKash/Nagad: Paid
  - On Credit: Pending
- Payment Date: Date picker (if paid)

**Step 2: Categorization & Assignment**

**Expense Assignment:**
- Branch: Dropdown (defaults to user's branch, Agency Owner can select any)
- Project: Dropdown (if expense related to specific project)
- Is Billable: Checkbox (can this be charged to a student?)
  - If Yes: Select Student (dropdown), Will be added to invoice (checkbox)

**Approval Requirement:**
- If expense amount > category threshold:
  - Display: "This expense requires approval from {Role}"
  - Approver: Auto-selected based on hierarchy (user's manager or Finance Manager)
  - Cannot be posted until approved

**Step 3: Attachments**

**Receipt Upload:**
- Drag-and-drop zone: "Upload receipt/invoice"
- Multi-file supported (front and back of receipt, multiple receipts)
- File types: PDF, JPG, PNG
- For each file: Auto-tagged as "Receipt - {Expense Category} - {Date}"

**Step 4: Review & Submit**

**Summary Panel:**
- Expense Category: {Category Name}
- Amount: ৳ X + VAT ৳ Y = Total ৳ Z
- Paid via: {Method}
- Receipt: Attached ✓ or Missing ⚠️
- Requires Approval: Yes/No

**Actions:**
- Save as Draft (can edit later)
- Submit for Approval (if requires approval)
- Post Expense (if no approval required or user has authority)

**On Submit:**

1. **Expense Record Created:**
   - Status: Draft / Pending Approval / Approved (based on rules)
   - Expense number assigned

2. **If Requires Approval:**
   - Notification to approver: "Expense approval needed: EXP-DKA-2025-00089 for ৳ X by {User}"
   - Email with expense details and receipt attachment
   - In-app notification with quick approve/reject actions

3. **If Auto-Approved or No Approval Required:**
   - Status: Approved
   - If payment method = Paid: Accounting entry created
     - Debit: Expense Account (e.g., 5400 Marketing Expense)
     - Credit: Cash/Bank Account

4. **Activity Logged:**
   - "Expense submitted: {Category} - ৳ X"
   - On user's activity log
   - On branch expense timeline

5. **User Redirected:**
   - To expense detail page
   - Success message: "Expense submitted successfully!" or "Expense pending approval"

### 7.4 Expense Approval Workflow

**Approval Rules (Configurable):**

**Settings → Finance → Expense Approval Rules**

**Configuration:**
- Approval Matrix:
  - Amount Range: ৳ 0 - 5,000 → Auto-Approved (no approval needed)
  - Amount Range: ৳ 5,001 - 50,000 → Requires Manager Approval
  - Amount Range: ৳ 50,001 - 2,00,000 → Requires Finance Manager Approval
  - Amount Range: > ৳ 2,00,000 → Requires Branch Manager + Agency Owner Approval (multi-level)
- Category-specific rules:
  - Marketing expenses > ৳ 10,000 → Requires Marketing Manager approval
  - Salaries/Bonuses → Always requires HR Manager + Branch Manager
- Role-based exemptions:
  - Branch Manager: Auto-approved up to ৳ 1,00,000
  - Agency Owner: Auto-approved (all amounts)

**Approval Interface:**

**Page:** `/expenses/approvals` (Finance Manager/Branch Manager view)

**Pending Approvals Dashboard:**
- Count badge: "12 Pending Approvals"
- List view (table):

| Expense # | Date | Category | Description | Amount | Submitted By | Branch | Receipt | Actions |
|-----------|------|----------|-------------|--------|--------------|--------|---------|---------|
| EXP-DKA-2025-00089 | 18 Jan | Marketing | Facebook Ads Jan | ৳ 45,000 | Sadia Islam | Dhaka | ✓ | Approve / Reject / View |

**Quick Actions (from list):**
- Approve: Click "Approve" button
  - Inline approval (no modal for quick processing)
  - Expense status → Approved
  - Submitted user notified
  - Accounting entry posted
- Reject: Opens rejection modal
  - Rejection Reason: Dropdown (Insufficient Documentation, Exceeds Budget, Unauthorized, Duplicate, Other)
  - Comments: Text area (required)
  - Submit Rejection
  - Expense status → Rejected
  - Submitted user notified with reason
  - Can be resubmitted after corrections

**Detailed View & Approval:**
- Click "View" or expense number → Opens expense detail page
- Shows all expense information, attached receipts (inline preview)
- Approval panel:
  - Approver notes: Text area (optional)
  - "Approve" button (green, prominent)
  - "Reject" button (red)
  - "Request More Info" button (sends notification to submitter)

**Multi-Level Approval:**
- If expense requires multiple approvals:
  - Approval status shows: "Approved by Finance Manager, pending Branch Manager approval"
  - Each approver sees in their queue
  - Sequential approval (Finance → Branch Manager → Owner) or Parallel (any can approve, needs all)

**Bulk Approval:**
- Select multiple expenses (checkboxes)
- "Approve Selected" button
- Confirmation: "Approve {X} expenses totaling ৳ {Y}?"
- All approved in batch

### 7.5 Expense Detail View

**Page:** `/expenses/{id}`

**Header:**
- Expense Number: EXP-DKA-2025-00089
- Status Badges: Approval Status (Approved, Pending, Rejected), Payment Status (Paid, Pending)
- Amount: ৳ 45,000 (large, prominent)
- Category Badge

**Actions Bar:**
- Edit (if status = Draft or Rejected)
- Submit for Approval (if Draft)
- Approve/Reject (if pending and user is approver)
- Mark as Paid (if payment status = Pending)
- Attach Receipt (if missing)
- Convert to Invoice (if billable)
- Delete (if Draft)
- Duplicate (create similar expense)
- View PDF (printable expense report)

**Main Content (Two Columns):**

**Left Column: Expense Information**

**Details Card:**
- Expense Date: 18 Jan 2025
- Category: Marketing → Digital Marketing → Facebook Ads
- Description: {Rich text display}
- Branch: Dhaka
- Project: (if linked) "Q1 Marketing Campaign" (link)
- Billable: Yes → Billed to Student {Name} via Invoice INV-XXX (link)

**Financial Breakdown:**
- Subtotal: ৳ 45,000
- VAT (15%): ৳ 6,750
- Total: ৳ 51,750

**Vendor Information:**
- Vendor: Facebook Ads (Meta Platforms)
- Vendor Contact: (if in system)

**Payment Details:**
- Payment Method: bKash
- Transaction ID: BKJ123XYZ
- Paid From: bKash Business Account
- Payment Date: 18 Jan 2025
- Payment Status: Paid

**Accounting:**
- Expense Account: 5410 - Digital Marketing
- Debit: ৳ 51,750
- Credit Account: 1200 - bKash Business Account
- Posted: Yes (on 18 Jan 2025)

**Attachments:**
- Receipt 1: facebook-invoice-jan2025.pdf (Download, Preview)
- Receipt 2: bkash-screenshot.jpg (Download, Preview)
- "Add Attachment" button

**Right Column: Approval & Activity**

**Approval Workflow Card:**
- Submitted by: Sadia Islam (Marketing Manager) on 18 Jan 10:30 AM
- Approver: Fahim Ahmed (Finance Manager)
- Approval Status: Approved
- Approved on: 18 Jan 3:45 PM
- Approver Notes: "Verified against campaign budget. Approved."

**Timeline:**
- Expense created by Sadia Islam
- Receipt uploaded
- Submitted for approval
- Approved by Fahim Ahmed
- Payment recorded
- Expense posted to accounting
- (If billable) Added to invoice INV-XXX

**Related Transactions:**
- Invoice: INV-DKA-2025-00234 (if billable and invoiced)
- Project: Q1 Marketing Campaign (if linked)

### 7.6 Expense List & Reporting

**Page:** `/expenses`

**Filters:**
- Date Range: This Month (default), Last Month, Last Quarter, This Year, Custom
- Approval Status: All, Pending, Approved, Rejected
- Payment Status: All, Paid, Pending
- Category: Multi-select (with hierarchy)
- Branch: Multi-select
- Submitted By: User selector
- Amount Range: Min-Max
- Has Receipt: Yes/No
- Is Billable: Yes/No

**Summary Cards (Top):**
- Total Expenses (This Month): ৳ X,XXX,XXX
- Pending Approval: ৳ Y,YYY,YYY ({count} expenses)
- Unpaid Expenses: ৳ Z,ZZZ,ZZZ
- Top Category: {Category Name} (৳ A,AAA,AAA)

**List View (Table):**

| Expense # | Date | Category | Description | Vendor | Amount | Status | Payment | Submitted By | Receipt | Actions |
|-----------|------|----------|-------------|--------|--------|--------|---------|--------------|---------|---------|
| EXP-DKA-2025-00089 | 18 Jan | Marketing | Facebook Ads | Meta | ৳ 51,750 | Approved | Paid | Sadia | ✓ | View/Edit |

**Sortable Columns:** Date, Amount, Category, Status
**Exportable:** Excel, CSV, PDF

**Grouped View:**
- Group by: Category, Branch, Month, Vendor
- Shows subtotals per group

**Chart View:**
- Expense Trend: Line chart (monthly expenses over last 12 months)
- Category Breakdown: Pie chart (% of total expenses by category)
- Branch Comparison: Bar chart (expenses per branch)

### 7.7 Recurring Expenses

**Use Case:** Monthly rent, annual license fees, quarterly taxes, utility bills.

**recurring_expenses** Table

**Schema:**
- Similar to recurring_invoices (Response 6-A)
- `id`, `agency_id`, `branch_id`, `expense_category_id`
- `expense_template_name` (e.g., "Monthly Office Rent - Dhaka")
- `vendor_id`, `description`, `amount`, `currency`
- `recurrence_pattern` (monthly, quarterly, annually)
- `start_date`, `end_date`, `next_expense_date`
- `auto_approve` (boolean - if true, auto-approves generated expenses)
- `auto_pay` (boolean - if true, marks as paid automatically - for auto-debits)
- `payment_method`, `paid_from_account_id`
- `is_active`, `created_at`, `updated_at`

**Setup Interface:**

**Page:** Expenses → "Set Up Recurring Expense"

**Form:**
1. Expense Details: Category, Vendor, Description, Amount
2. Recurrence: Frequency (Monthly, Quarterly, Annually), Start Date, End After
3. Automation:
   - Auto-Approve: Checkbox (if enabled, bypasses approval workflow)
   - Auto-Mark as Paid: Checkbox (if payment auto-debited from bank, like rent)
   - Payment Method & Account
4. Notifications: Notify {User} when expense auto-created

**Auto-Generation:**
- Daily cron job
- Generates expense record on `next_expense_date`
- If auto_approve: Status = Approved
- If auto_pay: Payment Status = Paid, accounting entry posted
- Else: Status = Pending Approval
- Notification sent to Finance Manager

**Management:**
- Page: Expenses → Recurring Expenses
- List of active recurring expenses
- Actions: Pause, Edit, Cancel, Generate Now

---

## 8. COMMISSION CALCULATION ENGINE

### 8.1 Commission Philosophy (Pod-Based Revenue Sharing)

**Core Principle:** Revenue from each successful student enrollment is shared among the stewardship pod members based on pre-defined split percentages.

**Commission Eligibility Criteria:**
1. Student must reach "Commission Eligible" milestone (configurable):
   - Default: Visa Approved + Full Payment Received
   - Alternative: Student Traveled (more conservative)
   - Alternative: University Enrollment Confirmed
2. Commission calculated on "Commission Base Amount" (configurable):
   - Option A: Total Service Fee Paid by Student
   - Option B: Total Service Fee - Expenses
   - Option C: Fixed amount per successful visa
   - Option D: University Partnership Commission (if applicable)

**Commission Distribution:** Based on stewardship pod roles and contribution.

### 8.2 Commission Structure Configuration

**Settings → Finance → Commission Settings**

**Global Commission Settings:**

**1. Eligibility Milestone:**
- Trigger Event: Dropdown (Visa Approved, Student Traveled, Full Payment Received, Custom Workflow)
- Additional Conditions: Checkboxes
  - Full service fee paid: Required/Not Required
  - No refund issued: Required
  - Student status: Must be "Alumni" or "Active"

**2. Commission Base Calculation:**
- Base Amount: Radio buttons
  - Total Service Fee Received (from student)
  - Service Fee - Direct Costs (deduct application fees paid to universities, courier costs, etc.)
  - Flat Rate per Successful Visa (e.g., ৳ 10,000 per visa regardless of service fee)
- Include University Commission: Checkbox (add university partnership commission to base)

**3. Default Pod Split Percentages:**

**Template: "Standard Study Abroad - Full Service"**

| Role | Default % | Adjustable | Min % | Max % |
|------|-----------|------------|-------|-------|
| Primary Counselor | 40% | Yes | 30% | 60% |
| Tele-Counselor (Lead Source) | 10% | Yes | 5% | 20% |
| Application Manager | 25% | Yes | 15% | 35% |
| Document Officer | 5% | Yes | 0% | 15% |
| Branch Manager | 15% | No | 15% | 15% |
| Agency Owner | 5% | No | 5% | 5% |
| **Total** | **100%** | - | - | - |

**Multiple Templates:**
- Create different templates for different service types:
  - "Visa Only Service" (different split, no application manager)
  - "IELTS Preparation" (flat fee to instructor)
  - "Migration Service" (higher split to legal specialist)

**4. Payment Terms:**
- Commission Payment Frequency: Dropdown (Monthly, Quarterly, On Student Departure, On Demand)
- Payment Method: Salary Addition / Separate Payout / Bank Transfer
- Minimum Payout Threshold: ৳ X (if commission < threshold, rolls over to next period)

**5. Deductions & Adjustments:**
- Withholding for Refund Risk: % (hold X% of commission for 90 days in case of refund)
- Early Withdrawal Penalty: If student withdraws before visa, commission clawback % applied

### 8.3 Commission Records & Tracking

**commissions** Table

**Schema:**
- `id`, `agency_id`, `branch_id`, `student_id`, `invoice_id` (nullable)
- `commission_code` (unique: COM-STD-DKA-2025-0123-001)
- `commission_type` (Service Fee, University Partnership, Referral Bonus, Other)
- `commission_base_amount` (amount on which commission calculated)
- `total_commission_amount` (sum of all pod member commissions)
- `currency`, `exchange_rate`, `amount_in_base_currency`

**Eligibility & Status:**
- `eligibility_event` (what triggered commission: Visa Approved, Student Traveled, etc.)
- `eligibility_date` (when student became eligible)
- `commission_status` (Pending, Calculated, Approved, Paid, Cancelled, Clawed Back)
- `approved_by_user_id`, `approved_at`
- `paid_date`, `payment_reference`

**Metadata:**
- `created_at`, `updated_at`, `deleted_at`
- `notes` (internal notes about special adjustments)

**commission_splits** Table (Breakdown per Pod Member)

**Schema:**
- `id`, `commission_id` (FK)
- `user_id` (FK - pod member receiving commission)
- `stewardship_role` (role in pod: Primary Counselor, Application Manager, etc.)
- `split_percentage` (e.g., 40.00)
- `commission_amount` (calculated: base × percentage)
- `adjustment_amount` (manual adjustment, positive or negative)
- `final_amount` (commission_amount + adjustment_amount)
- `withholding_amount` (if withholding policy applies)
- `payable_amount` (final_amount - withholding_amount)
- `payment_status` (Pending, Paid, On Hold, Cancelled)
- `paid_date`, `paid_via` (Salary Addition, Bank Transfer, Cash)
- `payment_reference`
- `notes`
- `created_at`, `updated_at`

### 8.4 Commission Calculation Workflow

**Trigger:** Student status changes to "Commission Eligible" (via workflow or manual)

**Automatic Commission Calculation:**

**Step 1: Detect Eligibility**
- Workflow monitors student status changes
- When student reaches "Visa Approved" status:
  - Check conditions:
    - Is full payment received? (if required)
    - Is student status = Alumni or Active?
    - Has refund been issued? (disqualifies if yes)
  - If all conditions met: Trigger commission calculation

**Step 2: Calculate Commission Base**
- Retrieve student's total service fee: ৳ 1,50,000
- If setting = "Deduct Direct Costs":
  - Query expenses marked as billable to this student
  - Total costs: ৳ 10,000 (application fees, courier)
  - Commission Base: ৳ 1,50,000 - ৳ 10,000 = ৳ 1,40,000
- Else: Commission Base = ৳ 1,50,000

**Step 3: Identify Stewardship Pod**
- Query active stewardships for student where `is_active = true`
- Pod members:
  - Sadia Islam: Primary Counselor
  - Rahim Ahmed: Tele-Counselor (sourced lead)
  - Fahim Khan: Application Manager
  - Tasnia Sultana: Branch Manager

**Step 4: Apply Split Template**
- Retrieve commission template: "Standard Study Abroad - Full Service"
- Map pod roles to template percentages:
  - Sadia (Primary Counselor): 40% → ৳ 56,000
  - Rahim (Tele-Counselor): 10% → ৳ 14,000
  - Fahim (Application Manager): 25% → ৳ 35,000
  - Tasnia (Branch Manager): 15% → ৳ 21,000
  - Agency Owner (auto-added): 5% → ৳ 7,000
  - Document Officer role not filled: 5% → Redistributed to Primary Counselor or pool

**Redistribution Logic (if pod incomplete):**
- Option A: Unused % goes to Agency Owner (default)
- Option B: Redistributed proportionally among existing pod members
- Configurable in settings

**Step 5: Create Commission Records**
- Create commission master record:
  - Commission Base: ৳ 1,40,000
  - Total Commission: ৳ 1,33,000 (95%, 5% unfilled)
  - Status: Calculated
- Create commission_splits for each member:
  - 4 splits (Sadia, Rahim, Fahim, Tasnia) + 1 for Owner
  - Each with calculated amounts
  - Payment Status: Pending

**Step 6: Apply Withholding (if configured):**
- If setting = "Withhold 20% for 90 days":
  - Each split's withholding_amount = commission_amount × 20%
  - Payable_amount = commission_amount × 80%
  - Withholding released after 90 days if no refund

**Step 7: Notifications**
- Email to all pod members: "Commission Eligible: {Student Name} - Your Share: ৳ X"
- Email to Finance Manager: "New commission calculated: COM-XXX for approval"
- In-app notifications with link to commission detail

**Step 8: Approval (if required):**
- If commission amount > threshold (e.g., > ৳ 50,000 total): Requires approval
- Finance Manager or Branch Manager reviews
- Approval interface shows:
  - Student details, service details, payment history
  - Commission breakdown with all splits
  - Actions: Approve, Adjust, Reject
- On approval: Status → Approved, ready for payment

### 8.5 Commission Adjustment & Exceptions

**Use Cases:**
- Pod member went above and beyond: Give bonus
- Pod member underperformed: Reduce share
- Dispute resolution: Adjust splits after mediation
- Partial credit: Member left mid-process, credit partial work

**Commission Adjustment Interface:**

**From Commission Detail → "Adjust Splits" button**

**Adjustment Modal:**
- Shows current splits in table
- Each row:
  - User Name, Role, Original %, Original Amount
  - Adjustment Type: Dropdown (Bonus, Penalty, Reallocation, Override)
  - Adjustment %: Input (positive or negative)
  - Adjusted Amount: Auto-calculated
  - Reason: Text area (required)
- Total commission amount: Remains same (unless override)
- Save Adjustments

**On Save:**
- `adjustment_amount` updated in commission_splits
- `final_amount` recalculated
- Activity logged: "Commission adjusted by {User}: {Reason}"
- Affected users notified: "Your commission for {Student} has been adjusted to ৳ X. Reason: {Reason}"

**Override Total Commission:**
- Checkbox: "Override Total Commission Amount"
- Input: New total (can be higher or lower than calculated)
- Reason: Required
- Use case: Special deal, agency owner discretion, dispute settlement

### 8.6 Commission Payment Processing

**Payment Methods:**

**Option 1: Include in Monthly Salary (Default)**
- Commission amounts accumulate in user's "Commission Payable" account
- During payroll processing (HRM), commissions added to salary
- Shown as separate line item in payslip: "Commission: ৳ X"

**Option 2: Separate Payout**
- Finance Manager initiates commission payout (monthly, quarterly)
- Batch payment process
- Each user receives bank transfer for total commissions

**Option 3: On-Demand**
- User requests commission withdrawal from their dashboard
- If amount > minimum threshold: Processed within 7 days
- Payment via bank transfer or bKash

**Commission Payout Workflow:**

**Page:** Finance → Commissions → "Process Payouts"

**Filters:**
- Status: Approved (default)
- Payment Status: Pending
- Date Range: Eligible before {Date}
- Users: Multi-select (or All)
- Branch: Multi-select

**Payout Summary:**
- Total Payable: ৳ X,XXX,XXX
- Number of Recipients: 45 staff
- Breakdown by branch, by user (expandable)

**Action: "Generate Payout Batch"**

**Payout Batch Creation:**
- Batch Name: Auto-generated "Commission Payout - Jan 2025"
- Batch Date: Today
- Payment Method: Dropdown (Bank Transfer, bKash, Cash, Add to Salary)
- List of users with amounts
- Option to exclude individuals (uncheck)
- "Process Payout" button

**On Process:**
1. For each user:
   - Create payment record (in payments table or separate commission_payments)
   - Update commission_splits: `payment_status = Paid`, `paid_date = today`
   - If bank transfer: Generate transfer file (CSV for bank upload)
   - If bKash: Queue bKash payout API calls (if integrated)
   - If salary: Flag for inclusion in next payroll

2. Accounting entries:
   - Debit: Commission Expense (5100)
   - Credit: Bank Account / bKash Account / Salaries Payable

3. Notifications:
   - Email to each user: "Commission paid: ৳ X transferred to your account {Account #}"
   - Receipt/statement showing all commissions paid in this batch

4. Batch record created:
   - `commission_payout_batches` table
   - Batch ID, date, total amount, payment method, processed by, status

**Commission Payment History:**
- User profile → Earnings → Commission History
- Shows all commissions earned:
  - Date Eligible, Student Name, Service Type, Amount, Paid Date, Status
- Filter: Last 30 days, Last Quarter, Last Year, All Time
- Export to Excel

### 8.7 Commission Reporting & Analytics

**Individual User View (Dashboard Widget):**

**"My Commission Summary"**
- This Month Earned: ৳ X (pending approval)
- This Month Paid: ৳ Y
- Total Pending: ৳ Z
- Next Payout Date: 1 Feb 2025
- Link: "View Details"

**Detailed Commission Report (User):**
- List of all students for whom user earned commission
- Each entry:
  - Student Name, Service, Visa Approval Date
  - Commission Status, User's Share, Payment Status
  - Actions: View Student, View Commission Detail

**Manager/Owner View:**

**Page:** Reports → Commission Reports

**Report Types:**

**1. Commission Summary by Period:**
- Date Range selector
- Metrics:
  - Total Commissions Paid: ৳ X,XXX,XXX
  - Total Commissions Pending: ৳ Y,YYY,YYY
  - Number of Eligible Students: 150
  - Average Commission per Student: ৳ Z,ZZZ
- Breakdown table:
  - By User: Name, Total Earned, Total Paid, Pending, Avg per Student
  - By Branch: Branch, Total, Paid, Pending
  - By Service Type: Service, Total, Count

**2. Top Earners Report:**
- Leaderboard (gamification):
  - Rank, User Name, Total Commissions (This Month/Quarter/Year)
  - Visual: Bar chart
- Filterable by branch, service type, time period

**3. Commission Efficiency Report:**
- Shows conversion rate and commission efficiency:
  - User, Leads Handled, Students Enrolled, Visa Approved, Commission Earned, Commission per Lead
- Helps identify high performers

**4. Commission Aging Report:**
- Shows pending commissions by age:
  - Pending 0-30 days: ৳ X ({count} commissions)
  - Pending 31-60 days: ৳ Y
  - Pending 61-90 days: ৳ Z
  - Pending > 90 days: ৳ A (requires attention)
- Drill-down to see individual commissions

**5. Withholding Report:**
- Shows withheld commissions and release dates:
  - User, Student, Amount Withheld, Release Date, Status
- Automated release on due date (if no refund)

**Export Options:** Excel, CSV, PDF

---

## 9. BANK RECONCILIATION

### 9.1 Reconciliation Purpose & Workflow

**Purpose:** Match internal payment/expense records with actual bank/bKash/Nagad account statements to ensure accuracy and detect discrepancies.

**Frequency:** Monthly (minimum), Weekly (recommended), Daily (for high-volume agencies)

### 9.2 Bank Reconciliation Interface

**Page:** Finance → Bank Reconciliation

**Account Selection:**
- Dropdown: Select Account to Reconcile
  - Lists all accounts: Bank Accounts, bKash, Nagad, Cash Accounts
- Date Range: Month selector (default: Last month, can select custom range)

**Reconciliation Dashboard:**

**Account Summary:**
- Account: Standard Chartered Bank - BDT Account (Acc# XXXX1234)
- Period: 1 Jan 2025 - 31 Jan 2025
- Opening Balance (from last reconciliation): ৳ 5,00,000
- Closing Balance (from statement): ৳ 7,50,000
- Expected Closing Balance (from system): ৳ 7,45,000
- **Difference: ৳ 5,000** (highlighted red if non-zero)

**Reconciliation Method:**

**Option 1: Manual Matching (Default)**

**Two-Panel Layout:**

**Left Panel: System Transactions (from Meridian)**
- List of all payments & expenses from this account in date range
- Columns: Date, Type (Payment/Expense), Reference (Invoice/Expense #), Description, Debit, Credit, Reconciled (Checkbox)
- Status: Reconciled ✓ (green) / Unreconciled (gray)

**Right Panel: Bank Statement Entries (Imported or Manual)**
- Import Statement: Button (Upload CSV/Excel from bank)
  - Template: Date, Description, Debit, Credit, Balance
  - Map columns interface
- Or manually enter: Add row, input data
- Columns: Date, Description, Debit, Credit, Matched (icon)

**Matching Process:**
1. Finance Manager reviews both lists side-by-side
2. For each bank entry, finds corresponding system transaction
3. Clicks checkbox on system transaction to mark as reconciled
4. Or drag bank entry to system transaction (visual matching)
5. Matched items turn green, checkbox auto-selected
6. System transaction shows: "Matched with bank entry on {Date}"

**Auto-Matching (Smart Matching):**
- "Auto-Match" button
- System compares:
  - Date (within ±2 days tolerance)
  - Amount (exact match)
  - Description/Reference (fuzzy match)
- Suggests matches: "95% confidence: {System Transaction} ↔ {Bank Entry}"
- User reviews suggestions, confirms or rejects
- Confirmed matches marked reconciled

**Discrepancies:**
- After matching, system shows unmatched items:
  - **In System but Not in Bank:** Transactions recorded in Meridian but not in bank statement
    - Possible reasons: Check not cleared, bank processing delay, error in Meridian
    - Action: Investigate, or mark as "Bank Lag" (will appear in next period)
  - **In Bank but Not in System:** Bank transactions not recorded in Meridian
    - Possible reasons: Bank charges, interest earned, unrecorded transaction, theft/fraud
    - Action: Create adjustment entry in Meridian, investigate

**Adjustment Entries:**
- From discrepancy list, click "Create Adjustment"
- Form:
  - Type: Dropdown (Bank Charge, Interest Income, Unrecorded Payment, Error Correction, Other)
  - Amount: Pre-filled from bank entry
  - Description: Pre-filled, editable
  - Account: Expense or Income account
  - Create button
- On create:
  - Transaction created in system
  - Auto-matched with bank entry
  - Reconciliation difference reduced

**Finalize Reconciliation:**
- When difference = ৳ 0 (all matched or explained):
  - "Finalize Reconciliation" button becomes active
  - Click to finalize
  - Modal: "Mark this reconciliation as complete for {Account} for period {Date Range}?"
  - Confirmation
- On finalize:
  - `bank_reconciliations` table record created:
    - Account, Period, Opening Balance, Closing Balance, Reconciled By, Reconciled At, Status: Completed
  - All matched transactions flagged: `is_reconciled = true`
  - Closing balance becomes opening balance for next period
  - Reconciliation locked (cannot edit matched transactions without unlocking)
  - Activity logged
  - Notification to Finance Manager: "Reconciliation completed for {Account}"

**Option 2: Automatic Reconciliation (Bank API Integration)**

**For Banks with API:**
- Some banks (and bKash/Nagad) offer transaction APIs
- Settings → Integrations → Banking → Add Bank API
- Configuration:
  - Bank Name, API Credentials
  - Auto-fetch frequency: Daily
- System fetches transactions daily
- Auto-matches with system records
- Discrepancies flagged for review
- Finance Manager reviews flagged items, finalizes reconciliation

**Reconciliation Report:**
- Page: Finance → Reports → Reconciliation Reports
- List of all reconciliations: Account, Period, Status (Complete, In Progress, Pending)
- Click to view: Detailed reconciliation report (PDF exportable)
- Shows: All matched items, discrepancies, adjustments, final balance

---

## 10. PETTY CASH MANAGEMENT

### 10.1 Petty Cash System

**Purpose:** Track small, day-to-day cash expenses (tea/coffee, courier, small office supplies) without formal approval workflow.

**petty_cash_accounts** Table
- `id`, `agency_id`, `branch_id`
- `account_name` (e.g., "Dhaka Office Petty Cash")
- `account_code` (PC-DKA-001)
- `custodian_user_id` (FK - who manages this petty cash, usually receptionist or admin)
- `opening_balance`, `current_balance`
- `maximum_balance` (replenishment threshold: e.g., ৳ 10,000 max)
- `minimum_balance` (alert threshold: e.g., ৳ 1,000 min, below which alert for replenishment)
- `is_active`, `created_at`, `updated_at`

**petty_cash_transactions** Table
- `id`, `petty_cash_account_id`
- `transaction_type` (Disbursement, Replenishment)
- `amount`, `balance_after`
- `description`, `category` (Tea/Coffee, Courier, Supplies, Transport, Other)
- `receipt_available` (boolean), `receipt_document_id` (FK)
- `approved_by_user_id` (nullable - if large amount, requires approval)
- `transaction_date`, `recorded_by_user_id`
- `notes`, `created_at`, `updated_at`

### 10.2 Petty Cash Interface

**Page:** Finance → Petty Cash → {Account}

**Dashboard:**
- Account Name: Dhaka Office Petty Cash
- Custodian: Tasnia Sultana
- Current Balance: ৳ 3,250
- Opening Balance: ৳ 10,000
- Total Disbursed (This Month): ৳ 6,750
- Status: Active (green) / Low Balance (yellow if < min) / Critical (red)

**Record Disbursement:**
- Quick-add form (always visible at top):
  - Amount: Input
  - Category: Dropdown
  - Description: Text input
  - Receipt: Upload (optional)
  - "Record" button
- On record:
  - Transaction created
  - Current balance reduced
  - Activity logged
  - If balance < minimum: Alert to custodian & Finance Manager "Petty cash low, replenish soon"

**Transaction List:**
- Table: Date, Description, Category, Amount, Balance After, Receipt, Recorded By
- Filter: Date Range, Category

**Replenishment:**
- "Replenish Petty Cash" button
- Modal:
  - Replenishment Amount: Input (defaults to max - current)
  - Replenished From Account: Dropdown (Main Cash Account, Bank)
  - Payment Method: Cash withdrawal from bank / Transfer from main cash register
  - Approved By: User selector (usually Branch Manager)
  - Receipt/Withdrawal Slip: Upload
  - "Replenish" button
- On replenish:
  - Petty cash balance increased
  - Expense created (or transfer entry): Debit Petty Cash, Credit Source Account
  - Transaction logged
  - Custodian notified

**Petty Cash Reconciliation:**
- Periodically (weekly/monthly), custodian physically counts cash
- "Reconcile Petty Cash" button
- Form:
  - Physical Count: Input actual cash on hand
  - System Balance: Display (from records)
  - Difference: Auto-calculated
  - If difference ≠ 0:
    - Explanation: Text area (cash over/short reason)
    - Adjustment: Create adjustment entry (Cash Over/Short account)
  - "Complete Reconciliation" button
- Reconciliation logged, Finance Manager notified if discrepancy > threshold

---