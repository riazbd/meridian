## 11. FINANCIAL REPORTING & ANALYTICS

### 11.1 Dashboard Financial Widgets

**For Agency Owner:**
- Total Revenue (This Month / YTD): ৳ X,XXX,XXX with % change vs last period
- Total Expenses (This Month / YTD): ৳ Y,YYY,YYY
- Net Profit (This Month / YTD): ৳ Z,ZZZ,ZZZ with profit margin %
- Outstanding Receivables: ৳ A,AAA,AAA (aging: current, 30+, 60+, 90+ days)
- Commission Payable: ৳ B,BBB,BBB

**Charts:**
- Revenue Trend: Line chart (last 12 months)
- Expense Breakdown: Pie chart (top 5 categories)
- Cash Flow: Bar chart (inflow vs outflow monthly)

**For Branch Manager:**
- Same as above, filtered to branch

**For Finance Manager:**
- Pending Approvals: Invoices, Expenses, Commissions (count badges, clickable)
- Bank Balances: List of all accounts with current balances
- Overdue Invoices: Count & amount
- Unreconciled Transactions: Count

### 11.2 Pre-Built Financial Reports

**Page:** Reports → Financial Reports

**Report Categories:**

**A. Revenue Reports**

**1. Revenue Summary Report**
- Date Range: Selector
- Grouping: By Branch / By Service Type / By Counselor / By Country / By Intake
- Metrics:
  - Total Revenue
  - Number of Students
  - Average Revenue per Student
  - Revenue by Payment Method
- Visualization: Bar charts, pie charts
- Export: Excel, PDF

**2. Invoice Aging Report**
- Shows all unpaid invoices grouped by age:
  - Current (not yet due): ৳ X
  - 1-30 days overdue: ৳ Y
  - 31-60 days overdue: ৳ Z
  - 61-90 days overdue: ৳ A
  - 90+ days overdue: ৳ B (bad debt risk)
- Drill-down to individual invoices
- Actions: Send bulk reminders, escalate to collections

**3. Payment Collection Report**
- Date Range: Selector
- Grouping: By Payment Method, By User (who collected), By Branch
- Shows:
  - Total Collected
  - Collection breakdown
  - Trend analysis (collection rate over time)

**4. Revenue Recognition Report** (Advanced)
- For accrual accounting
- Shows:
  - Revenue Earned (services delivered) vs Revenue Received (cash collected)
  - Deferred Revenue (cash received but service not yet delivered)
  - Accrued Revenue (service delivered but not yet invoiced/paid)

**B. Expense Reports**

**1. Expense Summary Report**
- Date Range, Grouping (Category, Branch, User, Vendor)
- Metrics:
  - Total Expenses
  - Breakdown by category
  - Budget vs Actual (if budgets set)
  - Top vendors by spend

**2. Budget Variance Report**
- Compare actual expenses vs budgeted amounts
- Show variance (over/under budget)
- Alert if any category > 10% over budget

**3. Vendor Spend Report**
- Total spend per vendor
- Payment history
- Outstanding payables

**C. Profitability Reports**

**1. Profit & Loss (P&L) Statement**
- Standard accounting P&L
- Structure:
  ```
  INCOME
    Service Revenue - Study Abroad        ৳ 50,00,000
    Service Revenue - Visa Consultation   ৳ 10,00,000
    Commission Revenue                    ৳ 5,00,000
    Other Income                          ৳ 1,00,000
    ----------------------------------------
    TOTAL INCOME                          ৳ 66,00,000
  
  EXPENSES
    Salaries & Benefits                   ৳ 20,00,000
    Commissions                           ৳ 8,00,000
    Rent                                  ৳ 3,00,000
    Marketing                             ৳ 5,00,000
    Utilities                             ৳ 1,00,000
    Office Supplies                       ৳ 50,000
    Professional Fees                     ৳ 1,00,000
    Banking & Finance Charges             ৳ 50,000
    Other Expenses                        ৳ 2,00,000
    ----------------------------------------
    TOTAL EXPENSES                        ৳ 41,00,000
  
  NET PROFIT                              ৳ 25,00,000
  Profit Margin                           37.88%
  ```
- Date Range: Monthly, Quarterly, Yearly, Custom
- Comparison: This Period vs Last Period, vs Same Period Last Year
- Branch-wise P&L (side-by-side columns)

**2. Cash Flow Statement**
- Categorized:
  - Operating Activities: Revenue collection, expense payments
  - Investing Activities: Asset purchases (equipment, furniture)
  - Financing Activities: Loans, owner withdrawals/contributions
- Net Cash Flow
- Opening Cash Balance + Net Cash Flow = Closing Cash Balance

**3. Branch Profitability Report**
- Each branch as separate P&L
- Shows which branches are profitable
- Contribution margin analysis

**D. Commission Reports**
- Already detailed in Section 8.7

**E. Tax/VAT Reports**

**1. VAT Summary Report**
- Period: Selector
- Shows:
  - Total Revenue Subject to VAT: ৳ X
  - VAT Collected (15%): ৳ Y
  - VAT Paid on Expenses: ৳ Z
  - Net VAT Payable: ৳ Y - Z
- Detailed transaction list (invoice-wise)
- Export format: Compatible with Bangladesh VAT filing requirements

**2. Tax Deducted at Source (TDS) Report** (if applicable)
- Shows TDS deducted from vendor payments (if agency required to deduct)
- Vendor-wise summary
- Export for government filing

**F. Account Balances & Ledgers**

**1. Trial Balance**
- Lists all accounts with debit and credit balances
- Ensures books balance (total debits = total credits)
- As of date: Selector

**2. General Ledger**
- Account-wise transaction detail
- Select account, date range
- Shows: Date, Transaction Type, Reference, Debit, Credit, Running Balance

**3. Account Statement**
- Similar to ledger but formatted like bank statement
- For any account: Cash, Bank, Receivables, Payables

### 11.3 Custom Report Builder

**Page:** Reports → Custom Report Builder

**Interface:**

**Step 1: Select Data Source**
- Entity: Dropdown (Invoices, Payments, Expenses, Students, Commissions, etc.)

**Step 2: Select Columns**
- Multi-select checklist: All available fields for selected entity
- Example for Invoices: Invoice #, Date, Student Name, Amount, Status, Branch, etc.
- Drag-and-drop to reorder columns

**Step 3: Apply Filters**
- Add filter rules (similar to list view filters)
- Example: Status = Paid AND Date Range = Last Quarter AND Branch = Dhaka

**Step 4: Grouping & Aggregation**
- Group by: Select field (e.g., Branch, Month)
- Aggregate functions: Sum, Average, Count, Min, Max
- Example: Sum of Amount, Grouped by Branch

**Step 5: Sorting**
- Sort by: Field selector
- Order: Ascending / Descending

**Step 6: Visualization (Optional)**
- Chart Type: Bar, Line, Pie, Table
- X-axis, Y-axis selectors
- Preview chart

**Step 7: Save & Schedule**
- Report Name: Input
- Save as: Private (only me) / Shared (with team/branch/agency)
- Schedule: None / Daily / Weekly / Monthly
  - If scheduled: Email to (multi-select users), format (PDF/Excel)
- Save Report

**Saved Reports:**
- Library of saved custom reports
- Click to run instantly
- Edit, duplicate, delete options

---

## 12. REVENUE RECOGNITION

### 12.1 Recognition Methods

**Settings → Finance → Revenue Recognition**

**Method Selection:**

**Option 1: Cash Basis (Simplest)**
- Revenue recognized when payment received
- No deferred/accrued revenue tracking
- Suitable for small agencies, simpler taxes in Bangladesh

**Option 2: Accrual Basis (Standard)**
- Revenue recognized when service delivered or invoice issued
- Tracks receivables, payables accurately
- Required for larger agencies, better financial picture

**Option 3: Milestone-Based (Advanced)**
- Revenue recognized at service delivery milestones:
  - 30% on enrollment (student onboarded)
  - 40% on university offer received
  - 30% on visa approval
- Each milestone triggers revenue recognition entry
- Most accurate for consultancy services

**Implementation (Milestone-Based Example):**

**Service Milestone Configuration:**
- Service: "Study Abroad - Full Service" (৳ 1,50,000)
- Milestones:
  - Enrollment: 30% (৳ 45,000)
  - University Offer: 40% (৳ 60,000)
  - Visa Approval: 30% (৳ 45,000)

**Accounting Entries:**

**When Invoice Issued (before service delivery):**
- Debit: Accounts Receivable ৳ 1,50,000
- Credit: Deferred Revenue ৳ 1,50,000

**When Payment Received (before service delivery):**
- Debit: Bank Account ৳ 50,000
- Credit: Accounts Receivable ৳ 50,000
- (Deferred Revenue unchanged until service milestone)

**When Student Enrolled (Milestone 1 - 30%):**
- Debit: Deferred Revenue ৳ 45,000
- Credit: Service Revenue ৳ 45,000
- (Now ৳ 45,000 is "earned" revenue, rest still deferred)

**When Offer Received (Milestone 2 - 40%):**
- Debit: Deferred Revenue ৳ 60,000
- Credit: Service Revenue ৳ 60,000

**When Visa Approved (Milestone 3 - 30%):**
- Debit: Deferred Revenue ৳ 45,000
- Credit: Service Revenue ৳ 45,000
- (Full revenue now recognized)

**Automatic Triggers:**
- When student status changes (via workflow):
  - Status → "Active": Trigger Milestone 1
  - Application stage → "Offer Received": Trigger Milestone 2
  - Status → "Visa Approved": Trigger Milestone 3
- Each trigger creates revenue recognition entry
- Finance Manager can review and approve (if approval required)

**Deferred Revenue Report:**
- Shows all invoices with unearned (deferred) revenue
- Useful for financial forecasting: "We have ৳ X,XXX,XXX in pipeline to be recognized"

---

## 13. TAX & VAT MANAGEMENT

### 13.1 Bangladesh VAT Context

**Current Rate:** 15% VAT on services (as of 2025, verify with local regulations)

**VAT Settings:**

**Page:** Settings → Finance → Tax/VAT

**Configuration:**
- VAT Applicable: Yes/No toggle
- Default VAT Rate: 15% (editable)
- VAT Registration Number: Input (agency's VAT registration)
- VAT Calculation Method: 
  - Inclusive (amount includes VAT, VAT backed out): Amount / 1.15
  - Exclusive (VAT added on top, default): Amount × 1.15
- Exempted Services: Multi-select (if any services VAT-exempt)
- Exempted Customers: (if government clients, NGOs, etc. VAT-exempt)

**VAT on Invoices:**
- When creating invoice, VAT auto-applied to line items (unless exempted)
- Invoice clearly shows: Subtotal, VAT @ 15%, Total
- VAT amount stored separately for reporting

**VAT on Expenses:**
- When recording expense, if vendor charged VAT (input VAT):
  - VAT amount captured
  - Can be offset against output VAT (VAT collected from students)

### 13.2 VAT Reporting

**VAT Return Report:**

**Page:** Reports → Tax/VAT → VAT Return

**Period:** Select Month/Quarter

**Report Structure:**
```
VAT RETURN FOR JANUARY 2025

OUTPUT VAT (VAT Collected from Customers):
  Total Taxable Revenue:               ৳ 50,00,000
  VAT @ 15%:                           ৳  7,50,000

INPUT VAT (VAT Paid on Expenses):
  Marketing Expenses (VAT paid):       ৳    30,000
  Office Supplies (VAT paid):          ৳    10,000
  Professional Fees (VAT paid):        ৳    15,000
  Total Input VAT:                     ৳    55,000

NET VAT PAYABLE TO GOVERNMENT:         ৳  6,95,000
```

**Detailed Transaction List:**
- Shows all invoices and expenses with VAT amounts
- Exportable to Excel (for submission to Bangladesh NBR - National Board of Revenue)

**Payment of VAT:**
- Record VAT payment as expense:
  - Category: Tax Payable - VAT
  - Amount: ৳ 6,95,000
  - Payment to: Government/NBR
  - Payment Method: Bank challan
  - Attach: Challan copy

**VAT Ledger:**
- Running ledger of VAT liability:
  - Credit: VAT collected (increases liability)
  - Debit: VAT paid on expenses (reduces liability)
  - Debit: VAT payment to government (reduces liability)
  - Balance: Current VAT payable

---

## 14. FINANCIAL YEAR MANAGEMENT

### 14.1 Financial Year Setup

**Settings → Finance → Financial Year**

**Configuration:**
- Financial Year Start Month: Dropdown (July - common in Bangladesh government fiscal year / January - calendar year)
- Current Financial Year: 2024-2025 (if July start) or 2025 (if Jan start)
- Financial Year End Date: Auto-calculated (30 June 2025 or 31 Dec 2025)

**Year-End Closing:**

**Process:** Finance → Year-End Close

**Pre-Closing Checklist:**
- All invoices for the year issued and recorded: ✓
- All payments reconciled: ✓
- All expenses recorded and approved: ✓
- Bank reconciliations completed: ✓
- Commission calculations finalized: ✓
- Deferred revenue accounted: ✓
- Fixed asset depreciation calculated: ✓
- Financial reports reviewed: ✓

**Close Financial Year Button:**
- Confirmation modal: "This will close FY 2024-2025 and create opening balances for FY 2025-2026. This action cannot be undone. Continue?"
- On confirm:
  1. All revenue and expense accounts zeroed out (closed to Retained Earnings)
  2. Net profit/loss for year transferred to Retained Earnings or Owner's Equity
  3. Asset, Liability, Equity accounts carry forward (opening balances for new year)
  4. New financial year created: 2025-2026
  5. Closed year marked read-only (no new transactions can be posted, only view/report)
  6. Notification to all finance team and Agency Owner
  7. Year-end reports auto-generated and archived (P&L, Balance Sheet, Cash Flow for the closed year)

**Accessing Closed Years:**
- Reports can still be run for closed years
- Filter: Financial Year dropdown (2024-2025, 2023-2024, etc.)
- Data preserved indefinitely (never deleted)

---

## 15. ACCOUNTING INTEGRATION FRAMEWORK

### 15.1 Integration Philosophy

**Goal:** Export financial data to external accounting software (Tally, QuickBooks, Wave, etc.) for advanced accounting, tax filing, and audit.

**Why Not Full Accounting in Meridian?**
- Meridian focuses on operational finance (invoicing, payments, expenses)
- Full double-entry bookkeeping, complex journal entries, audit trails are handled by specialized accounting software
- Bangladesh agencies often use Tally (very popular), so export to Tally format is essential

### 15.2 Export Formats

**Page:** Settings → Integrations → Accounting Software

**Supported Exports:**

**1. Tally Export (XML/CSV)**
- Map Meridian accounts to Tally ledgers
- Configuration:
  - Tally Installation: Select version (Tally Prime, Tally ERP 9)
  - Mapping:
    - Meridian Account "Service Revenue - Study Abroad" → Tally Ledger "Service Income"
    - Meridian Account "Cash on Hand" → Tally Ledger "Cash"
  - Date Range: Select period to export
  - Export Transactions: Invoices, Payments, Expenses, Journal Entries
  - "Generate Tally XML" button
- Output: XML file formatted for Tally import
- User downloads file, imports into Tally

**2. QuickBooks Export (IIF/CSV)**
- Similar mapping interface
- Export to IIF (Intuit Interchange Format) for QuickBooks Desktop
- Or CSV for QuickBooks Online import

**3. Generic CSV Export**
- For any accounting software accepting CSV
- Columns: Date, Account, Debit, Credit, Description, Reference
- User can customize column mapping

**4. Excel Export (Detailed Ledger)**
- All transactions exported to Excel with full details
- Accountant can manually enter into any system

### 15.3 API-Based Integration (Advanced, Future)

**For agencies with API-capable accounting software:**
- Two-way sync: Invoices, payments from Meridian → Accounting Software
- Chart of accounts synced from Accounting Software → Meridian
- Real-time or scheduled sync (daily, weekly)
- Requires custom development per software

---

## Human Resource Management - Part A (Employee Lifecycle, Attendance & Leave)

---

## 1. HRM MODULE OVERVIEW

### 1.1 HRM Philosophy for Bangladeshi Consultancy

**Unique HR Characteristics:**

1. **High-Touch Service Industry:** Performance tied to relationship-building, not just metrics
2. **Commission-Heavy Compensation:** Base salary + performance commissions + bonuses
3. **Flexible Work Culture:** Counselors often work evenings/weekends to meet students
4. **Bangladesh Labor Law Compliance:** 
   - 8-hour workday, 48-hour workweek standard
   - Festival bonuses (Eid, Puja) mandatory
   - Provident fund contributions required
   - Maternity leave (16 weeks), paternity leave (10 days)
   - Annual leave, casual leave, sick leave entitlements
5. **Multi-Branch Coordination:** Staff may work across branches or remotely
6. **Skill-Based Deployment:** Counselors specialized by country (USA, UK, Canada, Australia)

### 1.2 HRM Scope

**What the HRM Module Manages:**

✅ **Recruitment & Onboarding:**
- Job postings, applicant tracking
- Interview scheduling, candidate evaluation
- Offer letters, employment contracts
- Onboarding checklists, orientation

✅ **Employee Records:**
- Personal information, documents (NID, certificates, etc.)
- Job history, promotions, transfers
- Skills, certifications, training records
- Emergency contacts, beneficiaries

✅ **Attendance & Time Tracking:**
- Manual punch in/out
- Biometric device integration (import data)
- Shift management, roster scheduling
- Overtime tracking, late/early departure tracking

✅ **Leave Management:**
- Leave types (annual, casual, sick, maternity, etc.)
- Leave balance tracking, accrual rules
- Leave request and approval workflow
- Leave calendar visualization

✅ **Payroll:**
- Salary structure (basic, allowances, deductions)
- Monthly payroll processing
- Commission integration (from Finance module)
- Payslip generation, bank transfer file generation
- Provident fund, tax deductions

✅ **Performance Management:**
- Goal setting, KPI tracking
- Performance review cycles (quarterly, annual)
- 360-degree feedback
- Performance improvement plans

✅ **Training & Development:**
- Training programs, enrollment
- Skill development tracking
- Certification management

✅ **Employee Self-Service (Staff Portal):**
- View payslips, attendance, leave balance
- Apply for leave, update personal info
- View company announcements
- Access HR policies

✅ **HR Analytics & Reporting:**
- Headcount reports, turnover analysis
- Attendance reports, leave utilization
- Payroll summaries, cost analysis
- Performance analytics

**What It Doesn't Do:**
- Replace specialized HRIS for 500+ employees (Meridian optimized for 10-150 employees)
- Complex union negotiations or labor law litigation tracking (outsource to legal)

---

## 2. EMPLOYEE LIFECYCLE MANAGEMENT

### 2.1 Recruitment & Applicant Tracking

**Purpose:** Streamline hiring from job posting to offer acceptance.

**job_postings** Table

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - if agency-wide role)
- `job_title` (e.g., "Senior Study Abroad Counselor - USA")
- `department_id` (FK to departments: Sales, Operations, Marketing, etc.)
- `position_type` (Full-Time, Part-Time, Contractual, Intern)
- `number_of_positions` (1, 2, etc.)
- `job_description` (rich text - responsibilities, requirements)
- `required_qualifications` (rich text)
- `preferred_qualifications` (rich text)
- `salary_range_min`, `salary_range_max`, `currency` (optional, can hide publicly)
- `experience_required_years` (0-2, 2-5, 5+)
- `employment_type` (Permanent, Contract, Temporary)
- `posting_status` (Draft, Open, Closed, On Hold, Filled)
- `posted_date`, `application_deadline`
- `is_published_on_website` (boolean - show on careers page)
- `is_published_on_bdjobs` (boolean - Bangladesh's top job portal)
- `external_posting_url` (if posted on BdJobs, LinkedIn, etc.)
- `hiring_manager_user_id` (FK to users)
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**job_applications** Table

**Schema:**
- `id`, `job_posting_id` (FK)
- `applicant_name`, `applicant_email`, `applicant_phone`
- `resume_document_id` (FK to documents)
- `cover_letter_document_id` (nullable)
- `current_company`, `current_designation`, `total_experience_years`
- `expected_salary`, `notice_period_days`
- `source` (Website, BdJobs, LinkedIn, Referral, Walk-in, Other)
- `referrer_employee_id` (nullable FK to users - if referred by current employee)
- `application_status` (New, Screening, Shortlisted, Interview Scheduled, Interviewed, Offered, Rejected, Hired, Withdrawn)
- `applied_date`, `last_updated_status_date`
- `rejection_reason` (if rejected)
- `notes` (internal HR notes)
- `rating` (1-5 stars, assigned by hiring manager after review)
- `created_at`, `updated_at`, `deleted_at`

**interview_schedules** Table

**Schema:**
- `id`, `job_application_id` (FK)
- `interview_round` (1, 2, 3 - Screening, Technical, Final)
- `interview_type` (Phone, Video, In-Person)
- `interview_datetime`, `duration_minutes` (default 60)
- `interview_location` (office address or video link)
- `interviewer_user_ids` (JSON array - multiple interviewers)
- `interview_status` (Scheduled, Completed, Cancelled, No Show, Rescheduled)
- `feedback` (rich text - interviewer notes after interview)
- `rating` (1-5)
- `recommendation` (Proceed, Reject, On Hold)
- `created_at`, `updated_at`

### 2.2 Job Posting Creation

**Page:** HRM → Recruitment → "Post New Job"

**Form:**

**Step 1: Job Details**

**Basic Information:**
- Job Title: Input (required)
- Department: Dropdown (Sales, Counseling, Operations, Marketing, Finance, HR, IT, Admin)
- Branch: Dropdown (Dhaka, Chittagong, All Branches, Remote)
- Position Type: Dropdown (Full-Time, Part-Time, Contractual, Intern)
- Number of Positions: Number input (default 1)
- Reporting To: User selector (immediate supervisor)
- Employment Type: Permanent / Contract / Temporary

**Job Description:**
- Rich text editor
- Template option: "Load Template" (pre-defined job description templates)
  - Template: "Counselor - Study Abroad"
  - Template: "Tele-Counselor"
  - Template: "Application Manager"
  - Template: "Marketing Executive"
- Sections:
  - Role Overview
  - Key Responsibilities (bullet points)
  - Day-to-Day Activities

**Qualifications:**
- Required Qualifications: Rich text (education, experience, skills)
- Preferred Qualifications: Rich text
- Experience Required: Dropdown (0-1 years, 1-2 years, 2-5 years, 5+ years, Not Required)

**Step 2: Compensation & Benefits**

**Salary Information:**
- Display Salary Range on Posting: Yes/No toggle
- If Yes:
  - Salary Range (Min): Number input
  - Salary Range (Max): Number input
  - Currency: BDT (default)
  - Display As: Dropdown (Per Month, Per Year, Negotiable)
- Benefits Description: Rich text (mention festival bonuses, commission structure, provident fund, insurance, etc.)

**Step 3: Publication Settings**

**Posting Timeline:**
- Posting Start Date: Date picker (defaults to today)
- Application Deadline: Date picker (optional)
- Auto-close posting after deadline: Checkbox (default checked)

**Publication Channels:**
- Publish on Company Website (Careers Page): Checkbox
- Publish on BdJobs.com: Checkbox (would require BdJobs API integration or manual posting with link)
  - If checked: "After posting, We'll need to manually post on BdJobs and paste the link here"
  - External URL: Input (link to BdJobs posting)
- Publish on LinkedIn: Checkbox
- Internal Posting Only: Checkbox (only show to current employees, for internal transfers/promotions)

**Application Collection:**
- Application Method: Email (applications sent to recruitment@agency.com) / Online Form (integrated form on website) / Both
- Application Form Fields: Customizable (Name, Email, Phone required; add custom fields like "Why do you want to work with us?")

**Step 4: Hiring Team**

**Assign Hiring Manager:** User selector (default: HR Manager)

**Interview Panel:** Multi-select users
- These users will receive notifications for new applications
- Can review applications and schedule interviews

**Step 5: Review & Post**

- Preview job posting (shows exactly how it appears on website)
- Actions:
  - Save as Draft (can edit later)
  - Post Job (publishes immediately)

**On Posting:**
1. Job posting created, status = Open
2. If "Publish on Website": Job appears on `https://agency.com/careers`
3. Application form (if enabled) goes live
4. Hiring manager and panel notified: "New job posted: {Job Title}"
5. If employee referral program active: Internal announcement "We're hiring! Refer someone and earn ৳ X"

### 2.3 Application Management

**Page:** HRM → Recruitment → Applications

**View Options:**
- **By Job Posting:** Grouped view (expandable job postings, applications nested)
- **All Applications:** Flat list (filterable)
- **Kanban Board:** Columns by status (New, Screening, Shortlisted, Interview, Offered, Hired)

**Filters:**
- Job Posting: Dropdown
- Status: Multi-select
- Application Date Range
- Rating: 1-5 stars
- Source: Website, BdJobs, Referral, etc.
- Experience Range

**Application List Table:**

| Applicant | Applied For | Applied On | Source | Experience | Expected Salary | Rating | Status | Actions |
|-----------|-------------|------------|--------|------------|-----------------|--------|--------|---------|
| Rahim Ahmed | Sr. Counselor - USA | 20 Jan | BdJobs | 5 years | ৳ 50,000 | ⭐⭐⭐⭐ | Shortlisted | View / Schedule Interview / Reject |

**Kanban View:**
- Drag-and-drop applications between status columns
- Visual workflow management
- Quick status updates

### 2.4 Application Detail View

**Page:** `/hrm/applications/{id}`

**Header:**
- Applicant Name + Photo (if uploaded)
- Applied for: {Job Title}
- Application Date
- Status Badge (color-coded)
- Rating: ⭐⭐⭐⭐ (editable, click to rate)

**Actions Bar:**
- Download Resume
- Download Cover Letter
- Schedule Interview
- Send Email (opens email composer with applicant email)
- Move to Status (dropdown: Shortlisted, Rejected, etc.)
- Convert to Employee (if status = Offered and accepted)

**Main Content (Two Columns):**

**Left Column: Applicant Information**

**Personal Details:**
- Full Name
- Email, Phone
- Current Location
- LinkedIn Profile (if provided)

**Professional Background:**
- Current Company: {Name}
- Current Designation: {Title}
- Total Experience: X years
- Relevant Experience: (parsed from resume or manually entered)
- Notice Period: 30 days
- Expected Salary: ৳ 50,000/month

**Education:**
- Degree, Institution, Graduation Year (parsed from resume or entered)

**Skills:**
- List of skills (tags: Counseling, USA Visa, Communication, Sales, etc.)

**Documents:**
- Resume: [Download] [Preview]
- Cover Letter: [Download] [Preview]
- Additional Documents: (if applicant uploaded certificates, etc.)

**Application Source:**
- Source: BdJobs
- Referred By: (if employee referral) Employee Name (link to employee profile)
  - "Referral Bonus Eligible: ৳ 5,000 (if hired and completes probation)"

**Right Column: Hiring Workflow**

**Application Timeline:**
- Application received: 20 Jan 2025 10:30 AM
- Moved to Screening: 21 Jan by HR Manager
- Shortlisted: 22 Jan by Hiring Manager
- Interview scheduled: 25 Jan for 28 Jan 2:00 PM
- Interview completed: 28 Jan, Rating: 4/5, Recommended: Yes
- Offer extended: 30 Jan
- Offer accepted: 2 Feb
- Converted to Employee: 5 Feb (Joining Date: 15 Feb)

**Interview History:**
- List of all interview rounds
- Each interview:
  - Round: 1 (Screening Call)
  - Date/Time: 28 Jan 2025, 2:00 PM
  - Interviewer: Sadia Islam (HR Manager)
  - Type: Phone
  - Status: Completed
  - Feedback: "Strong communication skills, 5 years exp with USA students, good cultural fit. Recommend proceeding to final round."
  - Rating: 4/5
  - Recommendation: Proceed
  - "View Full Feedback" link

**Internal Notes:**
- Comment section (similar to student timeline)
- HR team can add notes: "@Fahim please review this candidate's resume, strong background"
- @mentions notify relevant users

**Actions:**

**Schedule Interview Button:**
- Opens modal:
  - Interview Round: Dropdown (Round 1 - Screening, Round 2 - Technical, Round 3 - Final)
  - Interview Type: Phone / Video / In-Person
  - Date & Time: Date-time picker
  - Duration: Dropdown (30 min, 60 min, 90 min)
  - Interviewers: Multi-select users
  - Location/Link: Input (office address or Zoom/Google Meet link)
  - Send Interview Invite Email to Candidate: Checkbox (checked)
  - Email Template: Dropdown (pre-defined templates)
  - "Schedule Interview" button
- On schedule:
  - Interview record created
  - Calendar event created for interviewers
  - Email sent to candidate with details
  - Notification to interviewers

**Reject Application Button:**
- Opens modal:
  - Rejection Reason: Dropdown (Not Qualified, Overqualified, Position Filled, Compensation Mismatch, Failed Interview, Other)
  - Personalized Message: Text area (optional, included in rejection email)
  - Send Rejection Email: Checkbox (checked)
  - Email Template: Dropdown
  - "Confirm Rejection" button
- On reject:
  - Application status = Rejected
  - Rejection email sent to applicant (professional, polite)
  - Application moves to "Rejected" column in Kanban
  - Timeline updated

**Offer Letter Generation:**
- After final interview success, hiring manager clicks "Generate Offer Letter"
- Offer Letter Form:
  - Position: Auto-filled
  - Joining Date: Date picker
  - Probation Period: Dropdown (3 months, 6 months, None)
  - Salary Components:
    - Basic Salary: Input
    - House Rent Allowance: Input (or auto-calculate: 50% of basic - Bangladesh standard)
    - Medical Allowance: Input (or auto-calculate: 10% of basic)
    - Conveyance Allowance: Input
    - Total Gross Salary: Auto-calculated
  - Benefits:
    - Festival Bonuses: Checkbox (2 bonuses per year as per Bangladesh labor law)
    - Provident Fund: Checkbox (company contributes X%)
    - Health Insurance: Checkbox
    - Other Benefits: Text area
  - Employment Type: Permanent / Contract (duration input)
  - Work Location: Branch selector
  - Reporting To: User selector
  - Terms & Conditions: Rich text (pre-filled from template, editable)
  - "Preview Offer Letter" button → Shows PDF preview
  - "Generate & Send" button
- On Generate:
  - Offer letter PDF created (professional template with company letterhead)
  - Email sent to applicant with PDF attachment
  - Subject: "Job Offer - {Position} at {Agency Name}"
  - Body: "Congratulations! We're pleased to offer you the position of..."
  - Application status = Offered
  - Timeline updated
  - Hiring manager notified

**Offer Acceptance Tracking:**
- Offer letter email includes: "Please reply to this email with your acceptance by {deadline}"
- HR Manager manually updates:
  - From application detail, "Mark Offer as Accepted" button
  - Input: Acceptance Date
  - Or "Mark Offer as Declined" button
    - Input: Decline Reason (optional feedback from candidate)
- If accepted: Status = Hired, ready to convert to employee

### 2.5 Converting Applicant to Employee

**Trigger:** Application status = Hired, HR Manager clicks "Convert to Employee"

**Employee Creation Wizard (Pre-filled from Application):**

**Step 1: Personal Information**
- Pre-filled: Name, Email, Phone, DOB (if collected)
- Additional fields (if not in application):
  - Date of Birth: Date picker
  - Gender: Dropdown
  - Marital Status: Dropdown
  - Blood Group: Dropdown
  - National ID (NID) Number: Input
  - Passport Number: Input (optional)
  - Present Address: Text area
  - Permanent Address: Text area
  - Emergency Contact Name: Input
  - Emergency Contact Phone: Input
  - Emergency Contact Relationship: Input

**Step 2: Employment Details**
- Pre-filled from offer letter: Position, Branch, Joining Date, Salary, Reporting To
- Additional:
  - Employee Code: Auto-generated (EMP-DKA-0045) or manual override
  - Department: Dropdown
  - Designation: Input (job title, e.g., "Senior Counselor - USA Specialization")
  - Employment Type: Full-Time / Part-Time / Contractual
  - Employment Status: Active (default on creation)
  - Probation Period: 3 months (from offer letter)
  - Confirmation Date: Auto-calculated (joining date + probation period)
  - Work Shift: Dropdown (General 9-6, Morning 8-5, Flexible, etc.)

**Step 3: Compensation**
- Salary Structure (from offer letter, editable):
  - Basic Salary: ৳ X
  - House Rent Allowance (HRA): ৳ Y
  - Medical Allowance: ৳ Z
  - Conveyance Allowance: ৳ A
  - Other Allowances: (add rows, custom)
  - **Gross Salary: ৳ Total**
- Deductions (optional, can be set during payroll):
  - Provident Fund Contribution: % (employee's contribution)
  - Tax: TDS (Tax Deducted at Source) - auto-calculated based on Bangladesh tax slabs
- Payment Details:
  - Bank Name: Input
  - Bank Account Number: Input
  - Bank Branch: Input
  - Payment Method: Bank Transfer / Cash / bKash

**Step 4: Access & Permissions**
- Role: Dropdown (Counselor, Tele-Counselor, Application Manager, etc.) - determines system permissions
- Can Login to System: Checkbox (checked by default)
- Temporary Password: Auto-generated or custom input
- Send Welcome Email with Credentials: Checkbox (checked)

**Step 5: Documents to Collect**
- Checklist (auto-populated from onboarding template):
  - [ ] Resume (already attached from application)
  - [ ] NID Copy (front & back)
  - [ ] Educational Certificates
  - [ ] Experience Letters
  - [ ] Passport Size Photos (2 copies)
  - [ ] Bank Account Details (copy of cheque/statement)
  - [ ] Signed Offer Letter
  - [ ] Signed Employment Contract
  - Custom: Add more items

**Step 6: Onboarding Workflow**
- Assign Onboarding Buddy: User selector (a senior employee to mentor new hire)
- Apply Onboarding Checklist Template: Dropdown
  - Template: "Employee Onboarding - General"
  - Creates tasks:
    - HR: Collect all documents by {Joining Date}
    - HR: Create email account by {Joining Date - 1 day}
    - IT: Setup workstation, laptop by {Joining Date}
    - HR: Conduct orientation on {Joining Date} 10:00 AM
    - Manager: Assign initial tasks/goals by {Week 1}
    - HR: Schedule 1-month probation review on {Joining Date + 30 days}
    - HR: Schedule 3-month confirmation review on {Confirmation Date}

**Step 7: Review & Create**
- Summary of all entered information
- "Create Employee" button

**On Creation:**
1. **Employee Record Created:**
   - User record in `users` table with all details
   - Employee code assigned
   - Status: Active, Employment Status: Active

2. **Linked to Application:**
   - `job_application.hired_employee_id` = new employee ID
   - Application status = Hired (Converted)

3. **Onboarding Tasks Created:**
   - Project created: "Onboarding - {Employee Name}"
   - All checklist tasks created and assigned
   - Due dates calculated relative to joining date

4. **System Access Created:**
   - Login credentials generated
   - Email/password set
   - Forced password change on first login

5. **Welcome Email Sent:**
   - Template: "Welcome to {Agency Name}!"
   - Includes: Login credentials, Joining date, First-day instructions, Documents checklist, Point of contact
   - Attachments: Employee handbook, Policies PDF

6. **Notifications:**
   - HR Manager: "New employee added: {Name}, Joining: {Date}"
   - Reporting Manager: "New team member joining: {Name}, Please prepare onboarding plan"
   - IT Team: "New employee setup required for {Name}"
   - Onboarding Buddy: "You've been assigned as buddy for {Name}"

7. **Referral Bonus (if applicable):**
   - If employee was referred by current staff:
     - Referral bonus record created (pending probation completion)
     - Notification to referrer: "Your referral {Name} has joined! Bonus of ৳ X will be processed after 3-month probation."

8. **User Redirected:**
   - To new employee's profile page
   - Success message: "Employee created successfully! Onboarding tasks assigned."

### 2.6 Onboarding Management

**Page:** HRM → Onboarding

**Active Onboarding Projects:**
- List view: Employee Name, Joining Date, Days Since Joined, Onboarding Progress (%), Status
- Filter: Joining This Week, This Month, Probation Period, All

**Onboarding Detail (Employee Profile → Onboarding Tab):**

**Progress Overview:**
- Circular progress indicator: 60% Complete
- Tasks: 9/15 Completed
- Documents: 7/10 Submitted
- Days to Confirmation: 45 days

**Onboarding Checklist (Task List):**
- Each task: Checkbox, Title, Assigned To, Due Date, Status
- Tasks grouped by category: Pre-Joining, Day 1, Week 1, Month 1, Probation End
- Completed tasks: Strikethrough, collapsed

**Documents Checklist:**
- List of required documents
- Status: Submitted ✓ / Pending / Approved / Rejected
- Upload interface (HR can upload on behalf of employee, or employee uploads via portal)

**Probation Reviews:**
- 1-Month Review: Scheduled for {Date}, assigned to {Manager}
- 3-Month Review (Confirmation): Scheduled for {Date}
- Click to conduct review (opens review form - covered in Performance Management)

**First Week Timeline:**
- Day 1: Orientation, Office tour, IT setup, Meet team
- Day 2: Product/Service training, Shadow senior counselor
- Day 3: System training (Meridian Unison walkthrough)
- Day 4: Mock counseling session, Role-play
- Day 5: Assigned first real leads (supervised)

**Buddy/Mentor:**
- Assigned Buddy: {Name} (link to profile)
- Contact: Email, Phone
- Buddy's checklist:
  - [ ] Welcome on Day 1
  - [ ] Lunch on Day 1
  - [ ] Daily check-ins Week 1
  - [ ] Weekly check-ins Month 1

**Onboarding Survey (Auto-triggered after 1 month):**
- Link sent to new employee
- Questions:
  - How would you rate your onboarding experience? (1-5)
  - What went well?
  - What could be improved?
  - Do you have the tools/resources you need?
  - Do you feel welcomed and supported?
- Responses visible to HR Manager
- Helps improve onboarding process

---

## 3. ATTENDANCE MANAGEMENT

### 3.1 Attendance Philosophy & Methods

**Attendance Tracking Methods Supported:**

1. **Manual Punch (Web-based):** Employee logs into Meridian, clicks "Punch In" / "Punch Out" from dashboard
2. **Manual Entry by Admin:** Receptionist/HR enters attendance for employees (for those without system access)
3. **Biometric Device Import:** Agency has biometric fingerprint/RFID device, data exported and imported to Meridian
4. **Mobile Punch (Future):** Via mobile app with GPS location tracking (for remote/field staff)

**Attendance Rules (Configurable):**
- Standard work hours: 9:00 AM - 6:00 PM (8 hours + 1-hour lunch break)
- Grace period for late arrival: 15 minutes (arrive by 9:15 AM = on time)
- Half-day threshold: < 4 hours worked = half-day absence
- Overtime eligibility: Work > 8 hours = overtime (for non-exempt employees)
- Weekend: Friday (optional Saturday), some agencies Saturday-Sunday

### 3.2 Attendance Data Structure

**attendance_records** Table

**Schema:**
- `id`, `agency_id`, `branch_id`, `user_id` (FK - employee)
- `attendance_date` (date of attendance)
- `shift_id` (nullable FK to shifts - if employee has assigned shift)

**Punch Times:**
- `punch_in_time` (datetime)
- `punch_out_time` (nullable datetime - null if not yet punched out)
- `punch_in_method` (Web, Mobile, Biometric, Manual Entry, Admin Override)
- `punch_out_method`
- `punch_in_location` (nullable - GPS coordinates if mobile punch)
- `punch_out_location`
- `punch_in_ip_address`, `punch_out_ip_address` (for security audit)

**Calculated Fields:**
- `total_work_hours` (calculated: punch_out - punch_in - break_duration)
- `break_duration_minutes` (default 60, can be adjusted)
- `overtime_hours` (if total_work_hours > standard_hours)
- `late_arrival_minutes` (if punch_in > shift_start + grace_period)
- `early_departure_minutes` (if punch_out < shift_end)

**Status:**
- `attendance_status` (Present, Absent, Half Day, Late, On Leave, Holiday, Week Off)
- `is_overtime_approved` (boolean - if overtime worked, needs manager approval)
- `overtime_approved_by_user_id`, `overtime_approved_at`

**Overrides & Adjustments:**
- `is_manual_override` (boolean - if admin manually edited)
- `override_reason` (text)
- `override_by_user_id`, `override_at`

**Leave Integration:**
- `leave_id` (nullable FK to leave_requests - if employee on leave this day)

**Notes:**
- `notes` (internal HR notes, e.g., "Punch in forgot, manually added")

**Metadata:**
- `created_at`, `updated_at`

**Indexes:**
- Composite index on (`user_id`, `attendance_date`) - unique constraint, one attendance record per employee per day
- Index on `attendance_date` for date-range queries
- Index on `branch_id` for branch-wise reports

### 3.3 Manual Punch (Employee Self-Service)

**Location:** Employee Dashboard (logged-in staff user)

**Attendance Widget (Prominent on Dashboard):**

**Display:**
- Current Date: "Monday, 20 January 2025"
- Current Time: "09:05 AM" (live clock)
- Shift: "General Shift (9:00 AM - 6:00 PM)"
- Today's Status: 
  - If not punched in: "Not Punched In" (red/gray)
  - If punched in: "Punched In at 09:05 AM" (green) + "Working for 2h 30m" (live counter)
  - If punched out: "Punched Out at 6:15 PM" (blue) + "Total Work: 8h 10m"

**Action Button:**
- If not punched in: **"Punch In"** button (large, green, prominent)
- If punched in: **"Punch Out"** button (large, red)
- If already punched out today: Button disabled, "Day Complete" message

**Punch In Flow:**
1. Employee clicks "Punch In" button
2. Confirmation modal (optional, can be disabled for speed):
   - "Punch In at {Current Time}?"
   - Current location: (if browser geolocation enabled, show address)
   - Checkbox: "I'm at office location" (optional verification)
   - "Confirm" button
3. On confirm:
   - Attendance record created: `attendance_date = today`, `punch_in_time = now`, `punch_in_method = Web`
   - If geolocation captured: `punch_in_location` stored
   - Widget updates: "Punched In at 09:05 AM ✓"
   - Work hour counter starts (live, updates every minute)
   - Success notification: "Punched in successfully!"
   - Optional: Play subtle sound/animation

**Late Punch In Alert:**
- If current time > shift start + grace period (e.g., 9:16 AM)
- Warning message on punch in modal: "⚠️ You're punching in late by 16 minutes. This will be recorded."
- Still allows punch in (doesn't block)
- `late_arrival_minutes = 16` recorded

**Punch Out Flow:**
1. Employee clicks "Punch Out" button
2. Confirmation modal:
   - "Punch Out at {Current Time}?"
   - Total work duration calculated: "You worked for 8 hours 10 minutes today"
   - If overtime: "You worked 10 minutes overtime. Request overtime approval?" (checkbox)
   - "Confirm" button
3. On confirm:
   - `punch_out_time = now` updated
   - `total_work_hours` calculated
   - If overtime and approval requested: `is_overtime_approved = null` (pending), notification to manager
   - Widget updates: "Punched Out at 6:15 PM ✓"
   - Success notification: "Have a great evening!"

**Forgot to Punch In/Out:**
- Employee realizes they forgot to punch in/out earlier in the day
- Widget shows: "Forgot to punch in/out? Request correction"
- Click "Request Correction"
- Modal:
  - Type: Dropdown (Forgot to Punch In, Forgot to Punch Out, Both)
  - Actual Punch In Time: Time picker (employee enters approximate time)
  - Actual Punch Out Time: Time picker
  - Reason: Text area (required)
  - "Submit Request" button
- On submit:
  - Attendance correction request created (similar to leave request workflow)
  - Notification to HR Manager or Reporting Manager
  - Manager reviews (can see punch history, IP logs for verification)
  - Manager approves or rejects:
    - If approved: Attendance record created/updated with corrected times, `is_manual_override = true`, `override_reason = "Employee forgot, approved by manager"`
    - If rejected: Employee notified, marked as absent for that day

**Weekly Attendance Summary (Widget):**
- Shows current week (Mon-Fri or Sat-Thu based on agency settings)
- Visual calendar:
  ```
  Mon: ✓ Present (8h 15m)
  Tue: ✓ Present (8h 5m)
  Wed: ✓ Present (7h 45m) - Left Early
  Thu: ⚠️ Late (9h 20m) - Late by 25 min, OT 1h 20m
  Fri: 🏖️ On Leave (Casual Leave)
  ```
- Click on any day → Opens attendance detail for that day

### 3.4 Manual Attendance Entry (HR/Admin)

**Page:** HRM → Attendance → Manual Entry

**Use Case:** For employees without system access (support staff, cleaners, drivers, or for bulk entry)

**Bulk Entry Interface:**

**Date Selector:** Date picker (select date for attendance entry)

**Employee List (Table):**

| Employee | Shift | Status | Punch In | Punch Out | Work Hours | Notes | Actions |
|----------|-------|--------|----------|-----------|------------|-------|---------|
| Rahim Ahmed | 9-6 | Dropdown | Time picker | Time picker | Auto-calc | Input | Save |
| Sadia Islam | 9-6 | Dropdown | Time picker | Time picker | Auto-calc | Input | Save |

**Status Dropdown (per employee):**
- Present
- Absent
- Half Day
- On Leave (links to leave record if exists)
- Holiday
- Week Off

**If Status = Present:**
- Punch In/Out time pickers become editable (required)
- Work hours auto-calculate
- Can manually adjust if needed

**If Status = Absent/Half Day:**
- Punch times not required
- Optional: Absence reason note

**Save Button (per row or bulk save all):**
- Creates/updates attendance records
- `punch_in_method = Manual Entry`, `override_by_user_id = HR Manager ID`

**Import from Excel:**
- "Import Attendance" button
- Upload Excel/CSV file
- Template: Employee Code, Date, Punch In, Punch Out, Status
- System validates and imports
- Shows preview before final import
- Useful for bulk entry at end of month

### 3.5 Biometric Device Integration

**Page:** HRM → Attendance → Biometric Import

**Setup (One-time):**
- Settings → Integrations → Biometric Devices
- Device Type: Dropdown (ZKTeco, Realtime, Virdi, Generic)
- Connection Method: 
  - **File Import (Recommended):** Manually export data from device software, upload to Meridian
  - **API Integration (Advanced):** If device supports API, configure endpoint and credentials
- Employee Mapping:
  - Each employee has biometric device ID (e.g., employee enrolled in device with ID 001, 002, etc.)
  - Map: Biometric ID → Meridian Employee Code
  - Page: HRM → Employees → {Employee} → Edit → Biometric ID field

**Import Workflow (File-Based):**

**Step 1: Export from Biometric Device**
- HR Manager uses device software (e.g., ZKTeco Attendance Management Software)
- Selects date range, exports to Excel/CSV
- File format example:
  ```
  Device ID | Employee ID | Date       | Time     | Punch Type
  001       | 001         | 2025-01-20 | 08:55:00 | IN
  001       | 001         | 2025-01-20 | 18:10:00 | OUT
  002       | 002         | 2025-01-20 | 09:05:00 | IN
  002       | 002         | 2025-01-20 | 18:00:00 | OUT
  ```

**Step 2: Upload to Meridian**
- Navigate to HRM → Attendance → Biometric Import
- "Upload Biometric Data" button
- Upload file
- Map columns:
  - System Column → File Column
  - Employee ID → "Employee ID"
  - Date → "Date"
  - Punch In Time → "Time (where Punch Type = IN)"
  - Punch Out Time → "Time (where Punch Type = OUT)"
- "Preview Import" button

**Step 3: Preview & Validate**
- Shows table of parsed data:
  - Employee Name (matched from Biometric ID), Date, Punch In, Punch Out, Calculated Hours
  - Validation errors highlighted:
    - "Employee ID 999 not found in system" (red row)
    - "Duplicate punch in for Rahim Ahmed on 20 Jan" (yellow row)
    - "Punch out before punch in for Sadia Islam" (red row)
- Options:
  - "Skip Errors" (import only valid rows)
  - "Fix Errors" (edit inline before import)
  - "Cancel Import"

**Step 4: Import**
- Click "Import Attendance Data"
- System processes:
  - Creates attendance records for each employee/date
  - Calculates work hours
  - Marks attendance status (Present, Late, etc.)
  - Flags overtime if applicable
- Shows summary: "150 records imported successfully, 5 errors skipped"
- Detailed log downloadable (shows which records imported, which failed)

**Post-Import:**
- Attendance records now visible in attendance reports
- Employees see their attendance in dashboard
- Any discrepancies (late arrivals, early departures) flagged for review

**Conflict Resolution:**
- If employee already has manual punch for a day, and biometric data imported:
  - System detects conflict
  - Options (configurable in settings):
    - Biometric takes precedence (overwrites manual)
    - Manual takes precedence (ignores biometric)
    - Create duplicate and flag for HR review (safest)

### 3.6 Attendance Reports & Monitoring

**Page:** HRM → Attendance → Reports

**Daily Attendance Report:**
- Date: Selector (defaults to today)
- Branch: Dropdown (All, Dhaka, Chittagong)
- Department: Dropdown (All, Sales, Operations, etc.)
- Status: All / Present / Absent / Late / On Leave

**Report Table:**

| Employee | Department | Shift | Punch In | Punch Out | Work Hours | Status | Late By | Overtime | Actions |
|----------|------------|-------|----------|-----------|------------|--------|---------|----------|---------|
| Rahim Ahmed | Sales | 9-6 | 08:55 AM | 06:10 PM | 8h 15m | Present | - | 15 min | View |
| Sadia Islam | Operations | 9-6 | 09:20 AM | 06:05 PM | 7h 45m | Late | 20 min | - | View |
| Fahim Khan | Sales | 9-6 | - | - | - | Absent | - | - | Mark Present |

**Summary Cards (Top):**
- Total Employees: 45
- Present: 40 (88.9%) - green
- Absent: 3 (6.7%) - red
- On Leave: 2 (4.4%) - blue
- Late Arrivals: 5 (11.1%) - yellow

**Export:** Excel, PDF

**Monthly Attendance Report:**
- Date Range: Month selector (January 2025)
- Employee: All or specific employee
- Shows calendar grid:
  - Rows: Employees
  - Columns: Days of month (1-31)
  - Cells: P (Present), A (Absent), L (Leave), H (Holiday), W (Week Off), HD (Half Day)
  - Color-coded
  - Hoverable: Shows punch times, work hours

**Summary Columns (Right side of grid):**
- Total Days: 26 (working days in month)
- Present: 23
- Absent: 1
- Leave: 2
- Late Count: 5
- Total Work Hours: 184h
- Average Work Hours/Day: 8.0h

**Attendance Shortage Alert:**
- If employee present days < required days (e.g., < 80% attendance):
  - Row highlighted red
  - Alert icon
  - Manager notified: "Rahim Ahmed attendance below threshold (75%)"

**Export:** Excel (attendance sheet for payroll), PDF

**Late Arrival Report:**
- Shows all late arrivals in selected period
- Sortable by employee, frequency, total late minutes
- Identifies chronic late-comers
- Action: Send warning, deduct from leave balance (configurable policy)

**Overtime Report:**
- Lists all overtime worked
- Columns: Employee, Date, Overtime Hours, Approved (Yes/No), Paid (Yes/No)
- Filter: Approved, Pending Approval, Rejected
- Action: Bulk approve, approve individually
- Export for payroll processing

**Absenteeism Report:**
- Employees with high absence rate
- Trend analysis (monthly absence count)
- Helps identify attendance issues early

---

## 4. LEAVE MANAGEMENT

### 4.1 Leave Types & Policies (Bangladesh Context)

**Standard Leave Types (Predefined, Configurable):**

**leave_types** Table

**Schema:**
- `id`, `agency_id`
- `leave_type_name` (e.g., Annual Leave, Casual Leave, Sick Leave, Maternity Leave)
- `leave_type_code` (AL, CL, SL, ML, PL, etc.)
- `leave_category` (Paid, Unpaid, Half-Pay)
- `is_active`

**Accrual Settings:**
- `accrual_method` (Fixed Annual Quota, Monthly Accrual, Unlimited, No Accrual)
- `annual_quota` (number - e.g., 14 days for Annual Leave as per Bangladesh labor law)
- `monthly_accrual_rate` (number - e.g., 1.17 days per month for 14 days annual)
- `accrual_starts_from` (Joining Date, Confirmation Date, Financial Year Start)
- `max_balance` (max days that can be accumulated, e.g., 42 days - 3 years of annual leave)
- `carry_forward_allowed` (boolean - can unused leave carry to next year?)
- `carry_forward_max_days` (e.g., max 7 days can carry forward)
- `encashment_allowed` (boolean - can employee cash out unused leave on exit?)

**Eligibility:**
- `applicable_to_roles` (JSON - which roles get this leave: all, or specific)
- `applicable_to_gender` (All, Male, Female - e.g., Maternity Leave only for Female)
- `minimum_service_months` (e.g., Annual Leave only after 6 months service)

**Request Rules:**
- `requires_approval` (boolean - most leaves require manager approval)
- `approval_hierarchy` (Reporting Manager, HR Manager, Branch Manager, Multi-level)
- `min_notice_days` (e.g., Annual Leave requires 7 days advance notice)
- `max_consecutive_days` (e.g., max 10 consecutive days annual leave at once)
- `max_applications_per_year` (e.g., casual leave max 10 applications per year, even if quota is 10 days)
- `requires_document` (boolean - e.g., Sick Leave > 3 days requires medical certificate)

**Calendar Settings:**
- `exclude_weekends` (boolean - if applying for 5 days Mon-Fri, weekends in between not counted)
- `exclude_holidays` (boolean - if applying over a public holiday, holiday not counted against quota)
- `half_day_allowed` (boolean - can employee take half-day leave of this type?)

**Metadata:**
- `description`, `created_at`, `updated_at`

**Predefined Leave Types for Bangladeshi Consultancy:**

**1. Annual Leave (Earned Leave) - AL**
- Category: Paid
- Quota: 14 days per year (as per Bangladesh Labour Act for agencies with 5+ employees, 1 day per 18 days worked)
  - Agency can set higher (e.g., 18 days, 21 days)
- Accrual: Monthly (1.17 days per month)
- Carry Forward: Yes, max 42 days (3 years accumulation)
- Encashment: Yes (on resignation/termination)
- Requires Approval: Yes (Manager)
- Min Notice: 7 days advance
- Max Consecutive: 15 days (to ensure coverage)

**2. Casual Leave - CL**
- Category: Paid
- Quota: 10 days per year (common in Bangladesh, not legally mandated but industry practice)
- Accrual: Fixed annual quota on Jan 1 (or fiscal year start)
- Carry Forward: No (use it or lose it)
- Encashment: No
- Requires Approval: Yes (Manager)
- Min Notice: 1 day (short notice allowed)
- Max Consecutive: 3 days at once

**3. Sick Leave - SL**
- Category: Paid
- Quota: 14 days per year (as per Bangladesh Labour Act)
- Accrual: Fixed annual
- Carry Forward: No
- Requires Document: Yes, if > 2 consecutive days (medical certificate required)
- Requires Approval: Yes, but can be applied retroactively (after returning from sick leave)
- Min Notice: 0 days (can apply on same day or after recovery)

**4. Maternity Leave - ML**
- Category: Paid
- Quota: 16 weeks (112 days - as per Bangladesh Labour Act 2006, amended 2018)
  - 8 weeks before expected delivery date
  - 8 weeks after delivery
- Applicable To: Female employees
- Minimum Service: 6 months continuous service
- Requires Document: Yes (medical certificate confirming pregnancy, expected delivery date)
- Requires Approval: Yes (HR Manager)
- Frequency: As needed (typically once per pregnancy)
- Note: Agency can offer more (some offer 6 months)

**5. Paternity Leave - PL**
- Category: Paid
- Quota: 10 working days (not legally mandated in Bangladesh, but progressive agencies offer)
- Applicable To: Male employees
- Requires Document: Yes (birth certificate of child)
- Requires Approval: Yes
- Frequency: Per child birth

**6. Unpaid Leave - UL**
- Category: Unpaid
- Quota: Unlimited (at management discretion)
- Use Case: When all other leave exhausted, or for personal reasons (extended travel, family emergency, etc.)
- Requires Approval: Yes (Manager + HR Manager)
- Min Notice: 14 days
- Note: Unpaid leave > 30 days may affect benefits, provident fund

**7. Compensatory Off - CO**
- Category: Paid (compensatory)
- Quota: Earned by working on holidays/weekends
- Accrual: Dynamic (when employee works on off-day, earns 1 CO)
- Carry Forward: Yes, max 10 days
- Expiry: Must be used within 3 months of earning
- Requires Approval: Yes
- Use Case: Counselor worked on Friday (weekly off) during education fair, earns 1 CO to take off on a weekday

**8. Festival Leave**
- Category: Paid (not deducted from quota, additional)
- Quota: Typically 2-3 days for major festivals (Eid-ul-Fitr, Eid-ul-Adha, Durga Puja, Christmas)
- Accrual: Granted by agency, not accrued
- Applicable: Based on religion (Muslim employees get Eid, Hindu employees get Durga Puja, etc.) or all employees get all festivals (inclusive policy)
- Requires Approval: No (automatic, company holiday)
- Note: This is often handled as "Public Holidays" not individual leave

**Leave Type Configuration Page:**

**Page:** Settings → HRM → Leave Types

**List View:**
- Table: Leave Type, Code, Category (Paid/Unpaid), Quota, Carry Forward, Status (Active/Inactive)
- Actions: Edit, Deactivate, View Usage Report

**Add/Edit Leave Type:**
- Form with all fields mentioned above
- User-friendly interface with tooltips explaining each setting
- Preview: "Based on these settings, an employee joining on 1 Jan 2025 will have X.X days of Annual Leave available by 31 Dec 2025"

---

## 4.2 Leave Balance & Accrual Tracking

**leave_balances** Table

**Schema:**
- `id`, `user_id` (FK - employee), `leave_type_id` (FK)
- `financial_year` (2024-2025, 2025-2026, etc.)
- `opening_balance` (carried forward from previous year)
- `accrued_balance` (total accrued this year)
- `used_balance` (total used this year)
- `pending_balance` (total pending approval requests)
- `available_balance` (accrued - used - pending)
- `encashed_balance` (if any leave encashed)
- `expired_balance` (if carry-forward limit exceeded, expired days)
- `last_accrual_date`, `next_accrual_date` (for monthly accrual types)
- `created_at`, `updated_at`

**Accrual Calculation Logic:**

**For Fixed Annual Quota (e.g., Casual Leave - 10 days):**
- On financial year start (or joining date if mid-year):
  - If employee joined before year start: `accrued_balance = 10 days`
  - If employee joined mid-year: Pro-rated
    - Joined 1 July, FY starts 1 Jan: `accrued_balance = 10 × 6/12 = 5 days`
- No monthly accrual, just one-time grant

**For Monthly Accrual (e.g., Annual Leave - 14 days per year):**
- Accrual rate: 14 / 12 = 1.17 days per month
- Cron job runs on 1st of every month:
  - For each active employee:
    - Add 1.17 days to Annual Leave `accrued_balance`
    - Update `last_accrual_date = today`
    - If `accrued_balance > max_balance (42 days)`: Cap at 42, log `expired_balance`
- Pro-rated for first month:
  - Employee joins on 15th: Accrual for that month = 1.17 × 0.5 = 0.58 days

**For Compensatory Off (Earned Dynamically):**
- No automatic accrual
- When employee works on holiday/weekend and admin approves:
  - "Grant Compensatory Off" action from attendance record
  - `accrued_balance` increased by 1 (or number of days worked)
  - Activity logged: "1 CO earned for working on 19 Jan 2025 (Friday)"

**Carry Forward Logic (Year-End):**
- Cron job runs on financial year end date (e.g., 30 June):
  - For each employee, for each leave type where `carry_forward_allowed = true`:
    - Calculate unused: `available_balance` (accrued - used)
    - If unused > `carry_forward_max_days`: 
      - Carry forward: `carry_forward_max_days`
      - Expire: unused - carry_forward_max_days
      - Log: "7 days Annual Leave carried forward to FY 2025-26, 3 days expired"
    - Else: Carry forward all unused
    - New year record created:
      - `opening_balance = carried forward amount`
      - `accrued_balance = 0` (will accrue throughout year)
  - For leave types where `carry_forward_allowed = false`:
    - Unused balance lost
    - Log: "5 days Casual Leave expired (not carried forward)"
  - Notification to employees: "Your leave balances have been updated for FY 2025-26. You carried forward X days of Annual Leave."

**Encashment on Exit:**
- When employee resigns/terminates:
  - HR Manager navigates to Employee → Exit Process
  - Shows leave balances
  - For leave types where `encashment_allowed = true`:
    - Calculate encashment amount:
      - Annual Leave unused: 10 days
      - Daily salary: Gross Salary / 30 = ৳ 50,000 / 30 = ৳ 1,667
      - Encashment: 10 × ৳ 1,667 = ৳ 16,670
    - Add to final settlement
    - Leave balance record updated: `encashed_balance = 10`, `available_balance = 0`

**Leave Balance Display (Employee View):**

**Employee Dashboard Widget: "My Leave Balance"**

```
📅 Leave Balances (FY 2024-25)

Annual Leave:     12.5 / 14 days    [Progress Bar 89%]    [Apply]
Casual Leave:      3 / 10 days      [Progress Bar 30%]    [Apply]
Sick Leave:       14 / 14 days      [Progress Bar 100%]   [Apply]
Compensatory Off:  2 / - days       [No limit]            [Apply]

Total Leave Used This Year: 11.5 days
Pending Requests: 2 days (awaiting approval)

[View Leave History] [Apply for Leave]
```

**Detailed Leave Balance Page:**

**Page:** Employee Portal → My Leave → Balances

**Table:**

| Leave Type | Opening Balance | Accrued | Used | Pending | Available | Expires On |
|------------|-----------------|---------|------|---------|-----------|------------|
| Annual Leave | 7.0 | 14.0 | 8.5 | 0 | 12.5 | 30 Jun 2026 (can carry 14 days) |
| Casual Leave | 0 | 10.0 | 7.0 | 0 | 3.0 | 31 Dec 2025 (no carry forward) |
| Sick Leave | 0 | 14.0 | 0 | 2.0 | 12.0 | 31 Dec 2025 (no carry forward) |
| Comp Off | 0 | 2.0 | 0 | 0 | 2.0 | 20 Apr 2025 (expires 3 months after earning) |

**Accrual History:**
- Expandable section showing monthly accrual log
- Example:
  - 1 Jan 2025: +1.17 days Annual Leave (monthly accrual)
  - 1 Feb 2025: +1.17 days Annual Leave
  - 15 Feb 2025: +1 day Compensatory Off (worked on 14 Feb holiday)

---

## Human Resource Management - Part B (Leave Workflow, Payroll, Performance & Exit)

---

## 4.3 Leave Request & Approval Workflow

### 4.3.1 Leave Request Submission

**leave_requests** Table

**Schema:**
- `id`, `agency_id`, `branch_id`, `user_id` (FK - employee requesting leave)
- `leave_type_id` (FK)
- `request_code` (auto-generated: LR-DKA-2025-00234)

**Leave Period:**
- `start_date`, `end_date`
- `start_day_type` (Full Day, First Half, Second Half)
- `end_day_type` (Full Day, First Half, Second Half)
- `total_days` (calculated, considering half-days, weekends, holidays)
- `working_days_count` (actual days deducted from balance)

**Request Details:**
- `reason` (text - why leave needed)
- `contact_number_during_leave` (optional)
- `emergency_contact` (optional)
- `address_during_leave` (optional - for extended leaves)
- `work_handover_notes` (text - who will cover responsibilities)
- `handover_to_user_id` (nullable FK - colleague covering work)

**Attachments:**
- `supporting_document_id` (nullable FK to documents - medical certificate, flight tickets, etc.)

**Approval Workflow:**
- `approval_status` (Pending, Approved, Rejected, Cancelled, Withdrawn)
- `submitted_at`, `approved_at`, `rejected_at`
- `approved_by_user_id` (FK - approving manager)
- `rejection_reason` (text)
- `approver_comments` (text)

**Multi-Level Approval (if configured):**
- `approval_level` (1, 2, 3 - for sequential approvals)
- `current_approval_level` (tracks which level currently pending)

**Status After Approval:**
- `is_active` (boolean - is leave currently happening? true if today is between start_date and end_date)
- `actual_start_date`, `actual_end_date` (in case employee returns early or extends)
- `early_return_date` (if employee returned before planned end_date)
- `extension_days` (if leave extended beyond original end_date)

**Integration:**
- `attendance_marked` (boolean - has attendance been marked for leave days?)
- `balance_deducted` (boolean - has leave been deducted from balance?)

**Metadata:**
- `notes` (internal HR notes)
- `created_at`, `updated_at`, `deleted_at`

### 4.3.2 Leave Application Form (Employee)

**Access:** Employee Dashboard → "Apply for Leave" button or Widget → [Apply]

**Leave Application Form (Modal or Full Page):**

**Step 1: Leave Type Selection**

- Leave Type: Dropdown (shows only applicable leave types)
  - Each option shows: 
    - Leave Type Name
    - Available Balance (e.g., "Annual Leave - 12.5 days available")
    - Icon indicating paid/unpaid
  - If balance = 0: Option disabled with tooltip "No balance available"

**Step 2: Leave Period**

**Date Selection:**
- Start Date: Date picker
  - Min date: Today (or +X days based on min_notice_days setting)
    - If Annual Leave requires 7 days notice: Min date = Today + 7 days
    - If Casual Leave requires 1 day notice: Min date = Tomorrow
    - If Sick Leave (retroactive allowed): Min date = 30 days ago (can apply for past dates)
  - Calendar visualization shows:
    - Weekends (grayed out)
    - Public holidays (highlighted)
    - Already approved leaves (for this employee, marked)
    - Team members on leave (small indicator dots)

- End Date: Date picker
  - Min date: Same as start date (can apply for 1 day)
  - Max date: Based on max_consecutive_days (if 10 days max, end date ≤ start + 10)

**Day Type (for Start & End):**
- Radio buttons: Full Day / First Half (9 AM - 1 PM) / Second Half (2 PM - 6 PM)
- Useful for: Medical appointments, personal errands

**Total Days Calculation (Live Preview):**
- As user selects dates, system calculates:
  - Calendar Days: 5 (if Mon-Fri selected)
  - Weekends Excluded: 0 (if no weekend in between)
  - Holidays Excluded: 1 (if a public holiday falls in between)
  - Half-Day Adjustment: -0.5 (if second half selected)
  - **Total Leave Days: 3.5 days**
  - Visual: "You are applying for 3.5 working days of leave from Monday, 20 Jan to Friday, 24 Jan 2025"

**Balance Check:**
- Display: "Your Available Annual Leave: 12.5 days"
- If total_days > available_balance:
  - Warning: "⚠️ You don't have sufficient balance. You're requesting 5 days but have only 3 days available."
  - Options:
    - "Apply anyway (will go negative, subject to approval)"
    - "Switch to Unpaid Leave for excess days" (auto-suggests: 3 days Annual + 2 days Unpaid)
    - "Reduce leave duration"

**Step 3: Leave Details**

**Reason for Leave:**
- Text area (required for most leave types)
- Placeholder: "e.g., Family function, Medical treatment, Personal matter"
- Character limit: 500

**Contact Details During Leave:**
- Phone Number: Input (defaults to employee's phone, editable)
- Address During Leave: Text input (optional, useful for long leaves)
- Emergency Contact: Name + Phone (optional)

**Work Handover:**
- I have completed/planned handover of my responsibilities: Checkbox (optional but recommended)
- Handover To: User selector (colleague who will handle work)
  - Dropdown shows: Team members, same department
- Handover Notes: Text area (what needs to be covered, pending tasks, important deadlines)
  - Example: "Please follow up with Rahim Ahmed (STD-DKA-2025-0089) regarding his visa interview on 22nd. His counseling session is scheduled for 23rd, kindly reschedule or assign to someone else."

**Supporting Documents:**
- Upload Document: File upload (if leave type requires_document or employee wants to attach)
  - Use cases:
    - Sick Leave > 2 days: Medical certificate (required)
    - Maternity Leave: Doctor's note with expected delivery date (required)
    - Paternity Leave: Birth certificate (required)
    - Annual Leave for visa application: Flight tickets, visa appointment letter (optional but helpful)
- Multiple files supported

**Step 4: Review & Submit**

**Summary Panel:**
- Leave Type: Annual Leave
- Period: 20 Jan 2025 - 24 Jan 2025 (3.5 working days)
- Reason: Family wedding in Chittagong
- Handover To: Fahim Ahmed
- Supporting Document: Attached ✓
- Available Balance Before: 12.5 days
- **Balance After: 9.0 days**

**Automatic Approver:**
- System determines approver based on approval hierarchy:
  - Default: Reporting Manager (user's reports_to_user_id)
  - If Reporting Manager on leave: Escalates to Branch Manager
  - If leave > 10 days: May require multi-level (Manager + HR Manager)
- Display: "This request will be sent to: {Approver Name} ({Role})"

**Actions:**
- "Submit Request" button (primary, green)
- "Save as Draft" button (can complete later)
- "Cancel" button

**On Submit:**

1. **Leave Request Created:**
   - Status: Pending
   - `submitted_at = now`

2. **Balance Temporarily Reserved:**
   - `leave_balances.pending_balance` increased by 3.5 days
   - `available_balance` decreased by 3.5 (so employee can't double-apply)

3. **Notifications Sent:**
   - **To Approver (Manager):**
     - Email: "Leave Request Pending Approval: {Employee Name} - {Leave Type} - {Dates}"
     - In-app notification with quick approve/reject actions
     - SMS (optional): "Leave approval needed for {Employee}"
   - **To Handover Person (Fahim Ahmed):**
     - Email: "{Employee} will be on leave from {Dates}. You're assigned to cover. Details: {Handover Notes}"
     - In-app notification
   - **To Employee:**
     - Confirmation: "Your leave request has been submitted successfully. You'll be notified once it's reviewed."

4. **Team Calendar Updated:**
   - Leave shows as "Pending" on team calendar (transparent/dotted to indicate not yet approved)

5. **Workflow Trigger (if configured):**
   - If leave during critical period (e.g., peak admission season): Send alert to Branch Manager
   - If multiple team members on leave same dates: Alert "3 counselors on leave 20-24 Jan, coverage may be thin"

6. **User Redirected:**
   - To leave request detail page or back to dashboard
   - Success message: "Leave request submitted! Request ID: LR-DKA-2025-00234"

### 4.3.3 Leave Approval Interface (Manager)

**Access:** Manager Dashboard → "Pending Approvals" widget or HRM → Leave → Approvals

**Pending Leave Requests Dashboard:**

**Summary Cards:**
- Pending Approvals: 5 requests
- Approved This Month: 12
- Rejected This Month: 1
- Team on Leave Today: 2 employees

**List View (Table):**

| Employee | Leave Type | Period | Days | Reason | Applied On | Handover To | Actions |
|----------|------------|--------|------|--------|------------|-------------|---------|
| Rahim Ahmed | Annual Leave | 20-24 Jan | 3.5 | Family wedding | 15 Jan | Fahim Ahmed | View / Approve / Reject |
| Sadia Islam | Sick Leave | 17-18 Jan | 2 | Fever | 16 Jan | - | View / Approve / Reject |

**Filters:**
- Status: Pending (default), All, Approved, Rejected
- Leave Type: All, Annual, Casual, Sick, etc.
- Department: All, Sales, Operations, etc.
- Date Range: Applied in last 7 days, Last month, Custom

**Quick Actions (from list):**

**Approve (Quick):**
- Click "Approve" button
- Inline approval (instant, no modal for routine approvals)
- Or if manager wants to add comment:
  - Small popover: "Approver Comments (optional)" + "Confirm Approve" button
- On approve:
  - `approval_status = Approved`
  - `approved_by = manager_user_id`
  - `approved_at = now`
  - `pending_balance` moved to `used_balance`
  - Attendance records auto-created for leave days (status = On Leave, `leave_id` linked)
  - Employee notified: "Your leave request has been approved ✓"
  - Handover person notified: "Leave confirmed: Please cover for {Employee} on {Dates}"
  - Team calendar updated (leave now solid/confirmed)

**Reject:**
- Click "Reject" button
- Rejection modal (required fields):
  - Rejection Reason: Dropdown
    - Insufficient staffing during this period
    - Critical project/deadline conflict
    - Insufficient notice period
    - Leave balance exhausted (if applicable)
    - Other (free text)
  - Explanation: Text area (required, will be sent to employee)
    - Placeholder: "Please explain the reason professionally so employee understands"
  - Suggest Alternative Dates: Checkbox (opens date picker if checked)
  - "Confirm Rejection" button
- On reject:
  - `approval_status = Rejected`
  - `rejection_reason` and `approver_comments` saved
  - `pending_balance` released (returned to available)
  - Employee notified: Email + In-app
    - "Your leave request has been declined. Reason: {Reason}. {Manager Comment}"
    - If alternative dates suggested: "Your manager suggests: {Dates}. You may reapply."
  - Activity logged

**View Details:**
- Click "View" or employee name
- Opens detailed leave request page

### 4.3.4 Leave Request Detail View

**Page:** `/hrm/leave-requests/{id}`

**Header:**
- Request Code: LR-DKA-2025-00234
- Status Badge: Pending / Approved / Rejected (color-coded)
- Employee: {Name} + Avatar (clickable to profile)
- Leave Type Badge

**Actions Bar (context-dependent):**

**If Pending & User is Approver:**
- Approve button (green)
- Reject button (red)
- Request More Info button (sends notification to employee asking for clarification)

**If Pending & User is Employee:**
- Withdraw Request button (cancels request, balance released)
- Edit Request button (only if within certain time after submission, e.g., 1 hour)

**If Approved & User is Employee:**
- Cancel Approved Leave button (with reason, may require manager re-approval)
- Request Extension button (extend end date)
- Report Early Return button (if returning before planned end)

**Main Content (Two Columns):**

**Left Column: Leave Details**

**Leave Information Card:**
- Leave Type: Annual Leave (14 days available)
- Start Date: Monday, 20 Jan 2025 (Full Day)
- End Date: Friday, 24 Jan 2025 (Second Half)
- Total Duration: 3.5 working days
- Calendar Days: 5 days
- Excluded: 1 public holiday (22 Jan - Martyrs' Day), 0 weekends
- Applied On: 15 Jan 2025, 10:30 AM

**Reason:**
- Display full reason text
- Expandable if long

**Contact Information:**
- Phone: 01712345678
- Address During Leave: Chittagong, Bangladesh
- Emergency Contact: Father - 01898765432

**Work Handover:**
- Handover To: Fahim Ahmed (link to profile)
- Handover Notes: {Full notes displayed}
- "Notify Handover Person" button (resend notification if needed)

**Supporting Documents:**
- Medical Certificate.pdf [Download] [Preview]

**Impact Analysis (Automatic):**
- Visual indicator of team availability:
  - "⚠️ 2 other counselors on leave during this period: Sadia (20-21 Jan), Tasnia (23-25 Jan)"
  - "Team coverage: 7/10 counselors available (70%)"
  - Helps manager make informed decision

**Right Column: Approval & Activity**

**Approval Workflow Card:**

**If Pending:**
- Submitted By: Rahim Ahmed
- Submitted On: 15 Jan 2025, 10:30 AM
- Pending With: Fahim Khan (Branch Manager)
- Notification Sent: Yes (15 Jan, 10:31 AM)
- Reminder Sent: Yes (16 Jan, 10:00 AM - auto-reminder after 24h)

**If Approved:**
- Submitted By: Rahim Ahmed on 15 Jan
- Approved By: Fahim Khan (Branch Manager) on 16 Jan, 11:45 AM
- Approver Comments: "Approved. Please ensure all pending student applications are handed over to Sadia."
- Approval Duration: 1 day 1 hour (from submission to approval)

**If Rejected:**
- Rejected By: Fahim Khan on 16 Jan
- Rejection Reason: Insufficient staffing during this period
- Manager Comments: "Hi Rahim, we have 3 counselors already on leave during this week and admission season is at peak. Can you please reschedule to the following week (27-31 Jan)? Thanks for understanding."
- Suggested Dates: 27-31 Jan 2025

**Timeline:**
- Leave request created
- Submitted for approval
- Notification sent to approver
- Reminder sent to approver (if pending > 24h)
- Approved by {User} (or Rejected)
- Attendance marked for leave days
- Balance deducted
- (If applicable) Leave started (on start_date)
- (If applicable) Leave ended (on end_date)
- (If applicable) Employee returned early
- (If applicable) Leave cancelled

**Related Information:**
- Employee's Leave History: "View all leaves" link
- Employee's Current Balance: Display all leave balances
- Team Calendar: "View team availability" link

**Comments/Discussion:**
- Internal comments section (similar to student timeline)
- Manager and employee can discuss if clarification needed
- @mention supported

### 4.3.5 Leave Modifications

**Leave Cancellation (Post-Approval):**

**Scenario:** Employee's leave approved for 20-24 Jan, but on 18 Jan, emergency at office, employee needs to cancel.

**Process:**
1. Employee navigates to approved leave request
2. Clicks "Cancel Leave" button
3. Cancellation modal:
   - Reason for Cancellation: Text area (required)
   - Notify Manager: Checkbox (checked)
   - "Confirm Cancellation" button
4. On confirm:
   - Leave status: Approved → Cancelled
   - Balance restored (3.5 days returned to available)
   - Attendance records for leave days deleted (if leave hasn't started yet)
   - Notifications: Manager, Handover person, HR
   - Manager may need to approve cancellation (configurable): If required, status = Cancellation Pending Approval

**Leave Extension:**

**Scenario:** Employee on leave 20-24 Jan, on 23rd realizes needs to extend till 25th.

**Process:**
1. Employee (while on leave, via mobile or portal) clicks "Request Extension"
2. Extension form:
   - New End Date: Date picker (only dates after current end date)
   - Extension Days: Auto-calculated
   - Reason: Text area
   - Supporting Document: Upload (if applicable, e.g., extended medical treatment)
3. Submit
4. Extension request sent to manager for approval (treated as mini leave request)
5. If approved:
   - Original leave `end_date` updated
   - `extension_days` recorded
   - Additional attendance records created
   - Balance deducted for extension days
6. If rejected:
   - Employee expected back on original end date

**Early Return:**

**Scenario:** Leave approved till 24th, employee returns on 23rd.

**Process:**
1. Employee clicks "Report Early Return"
2. Form:
   - Actual Return Date: 23 Jan (before planned 24th)
   - Reason: Optional ("Finished work early", "Family plan changed")
3. Submit
4. System updates:
   - `actual_end_date = 23 Jan` (instead of 24th)
   - `early_return_date = 23 Jan`
   - Unused leave days (0.5 day) credited back to balance
   - Attendance for 24th not marked as leave (employee can punch in normally)
5. Notifications to manager and HR

---

## 4.4 Leave Calendar & Team Availability

### 4.4.1 Team Leave Calendar

**Page:** HRM → Leave → Team Calendar

**View Modes:**
- Month View (default): Calendar grid showing all team members' leaves
- List View: Chronological list of upcoming leaves
- Timeline View: Gantt-style timeline showing overlapping leaves

**Month View Visualization:**

**Calendar Grid:**
- Days as columns (1-31)
- Rows can be:
  - Option A: One row per employee (vertically scrollable)
  - Option B: Each day shows count of employees on leave (click to expand)

**Visual Indicators:**
- Color-coded by leave type:
  - Annual Leave: Blue
  - Casual Leave: Green
  - Sick Leave: Orange
  - Maternity: Pink
  - Unpaid: Gray
- Pending leaves: Dotted/transparent overlay
- Approved leaves: Solid color block
- Public holidays: Highlighted background (all rows)
- Weekends: Gray background

**Hover Interaction:**
- Hover over leave block: Tooltip shows
  - Employee Name
  - Leave Type
  - Duration
  - Status (Approved/Pending)
  - Click for details

**Filters (Sidebar):**
- Branch: Multi-select (Dhaka, Chittagong, All)
- Department: Multi-select
- Team/Pod: Select specific team (e.g., "USA Counseling Team")
- Leave Type: Multi-select
- Status: Approved only / Include Pending / All
- Employee: Search/select specific employee

**Summary Panel (Top):**
- Selected Period: January 2025
- Total Employees: 45
- On Leave Today: 3 employees (6.7%)
- On Leave This Week: 7 employees
- Pending Approvals: 5 requests
- Peak Leave Days: 22-24 Jan (8 employees) ⚠️ Coverage Alert

**Coverage Alert System:**
- If > X% of department on leave on same day (e.g., >30%):
  - Visual alert on those days (red border on date cell)
  - "⚠️ Coverage Alert: 5/10 counselors on leave on 23 Jan"
- Helps managers plan approvals to ensure sufficient staffing

**Export Options:**
- Export Calendar to PDF (printable monthly leave calendar)
- Export to Excel (list of all leaves with details)
- Sync to Google Calendar (iCal feed for personal calendar apps)

### 4.4.2 Public Holidays Management

**Page:** Settings → HRM → Public Holidays

**Purpose:** Define national and optional holidays for the agency.

**Public Holidays List (Year Selector: 2025):**

**Predefined Bangladesh Holidays (Seeded, Editable):**

| Date | Holiday Name | Type | Optional | Branches |
|------|-------------|------|----------|----------|
| 21 Feb | International Mother Language Day | National | No | All |
| 17 Mar | Birthday of Sheikh Mujibur Rahman | National | No | All |
| 26 Mar | Independence Day | National | No | All |
| 14 Apr | Pohela Boishakh (Bengali New Year) | National | No | All |
| 1 May | May Day | National | No | All |
| 16 Dec | Victory Day | National | No | All |
| TBD | Eid-ul-Fitr | Religious (Lunar) | No | All |
| TBD | Eid-ul-Adha | Religious (Lunar) | No | All |
| TBD | Durga Puja | Religious | Yes (Hindu employees) | All |
| 25 Dec | Christmas | Religious | Yes (Christian employees) | All |

**Adding Public Holiday:**
- "Add Holiday" button
- Form:
  - Holiday Name: Input
  - Date: Date picker (or recurring rule for lunar calendar holidays)
  - Type: National / Religious / Regional / Company-Specific
  - Is Optional: Checkbox (if yes, only applicable employees get off)
    - Applicable To: Role/Religion/Department selector
  - Applicable Branches: All or select specific
  - Description: Text area
- Save

**Lunar Calendar Holidays (Eid, etc.):**
- Date changes every year (lunar calendar)
- HR Manager updates actual dates when announced by government
- System sends reminder: "Please update Eid-ul-Fitr 2025 dates (expected late March)"

**Holiday Impact:**
- Holidays auto-excluded from leave calculations
- Attendance not required on holidays (attendance_status = Holiday)
- If employee works on holiday: Eligible for Compensatory Off (configurable)

---

## 5. PAYROLL MANAGEMENT

### 5.1 Salary Structure & Components

**Purpose:** Define how employee compensation is structured, following Bangladesh practices.

**salary_structures** Table

**Schema:**
- `id`, `user_id` (FK - employee)
- `effective_from_date` (when this structure became active)
- `effective_to_date` (nullable - when it ended, for historical tracking)
- `is_active` (boolean - current active structure)

**Earnings Components:**
- `basic_salary` (base salary, typically 40-50% of gross in Bangladesh)
- `house_rent_allowance` (HRA - typically 50% of basic, can be up to 60%)
- `medical_allowance` (typically 10% of basic or fixed amount)
- `conveyance_allowance` (transport, typically 5-10% of basic)
- `special_allowance` (catchall for other benefits)
- `performance_bonus` (monthly performance incentive, variable)
- `commission` (integrated from commission module, variable)
- `overtime_pay` (calculated from overtime hours, variable)
- `other_earnings` (JSON - custom earning components)
- `gross_salary` (sum of all earnings)

**Deductions:**
- `provident_fund_employee` (employee's contribution, typically 8-10% of basic)
- `provident_fund_employer` (employer's contribution, typically matches employee, not deducted but tracked)
- `tax_deduction` (TDS - Tax Deducted at Source, based on Bangladesh tax slabs)
- `loan_deduction` (if employee has loan from company)
- `advance_deduction` (salary advance recovery)
- `absent_deduction` (deduction for absent days, if applicable)
- `late_deduction` (penalty for late arrivals, if policy exists)
- `other_deductions` (JSON - custom deduction components)
- `total_deductions` (sum)

**Net Calculation:**
- `net_salary` (gross_salary - total_deductions)

**Payment Details:**
- `payment_mode` (Bank Transfer, Cash, bKash, Cheque)
- `bank_name`, `bank_account_number`, `bank_branch` (for bank transfer)
- `bkash_number` (if paid via bKash)

**Metadata:**
- `created_at`, `updated_at`

### 5.2 Salary Structure Configuration

**Page:** HRM → Employees → {Employee} → Salary tab

**Salary Structure Form:**

**Earnings Breakdown:**

**Basic Salary:**
- Amount: ৳ 30,000 (input field)
- Description: "Base salary component"

**Allowances (Auto-calculated or Manual):**
- House Rent Allowance (HRA):
  - Calculation Method: Dropdown (% of Basic, Fixed Amount)
  - If % of Basic: Percentage input (50%) → Auto-calculates: ৳ 15,000
  - If Fixed: Amount input
- Medical Allowance:
  - Calculation: % of Basic (10%) → ৳ 3,000
  - Or Fixed: ৳ 3,000
- Conveyance Allowance:
  - Calculation: % of Basic (10%) → ৳ 3,000
  - Or Fixed: ৳ 3,000
- Special Allowance:
  - Fixed Amount: ৳ 2,000 (for role-specific allowances)

**Variable Components:**
- Commission Eligible: Checkbox (Yes for counselors, application managers)
  - If Yes: "Commission calculated based on Finance module settings"
- Overtime Eligible: Checkbox (Yes for hourly workers, No for managers)
  - If Yes: Overtime Rate: Dropdown (1.5x hourly, 2x hourly, Fixed per hour)
- Performance Bonus Eligible: Checkbox
  - If Yes: Max Monthly Bonus: ৳ 10,000

**Gross Salary:**
- Auto-calculated: Basic + HRA + Medical + Conveyance + Special = ৳ 53,000
- Display: "Gross Monthly Salary: ৳ 53,000"

**Deductions:**

**Provident Fund:**
- Employee Contribution: Dropdown (%, Fixed, None)
  - If %: 10% of Basic → ৳ 3,000 per month
- Employer Contribution (Matching): Checkbox
  - If checked: Employer contributes ৳ 3,000 (not deducted from employee, but company expense)
- Provident Fund Account: (tracked separately, accumulated over time)

**Tax (TDS):**
- Tax Calculation Method: Auto (based on Bangladesh tax slabs) / Manual Override
- If Auto: "Estimated Monthly Tax: ৳ 450 (based on annual income ৳ 6,36,000)"
  - Bangladesh Tax Slabs 2024-25 (for reference, system uses latest):
    - First ৳ 3,00,000: 0% (tax-free)
    - Next ৳ 1,00,000 (3L-4L): 5%
    - Next ৳ 3,00,000 (4L-7L): 10%
    - Next ৳ 4,00,000 (7L-11L): 15%
    - Next ৳ 5,00,000 (11L-16L): 20%
    - Above ৳ 16,00,000: 25%
  - Calculation: Annual Gross ৳ 6,36,000
    - Tax-free: ৳ 3,00,000 → ৳ 0
    - Next ৳ 1,00,000 @ 5% → ৳ 5,000
    - Next ৳ 2,36,000 @ 10% → ৳ 23,600
    - Annual Tax: ৳ 28,600
    - Monthly TDS: ৳ 28,600 / 12 = ৳ 2,383 (rounded)
- If Manual: Input field (for special cases, investment rebate adjustments)

**Other Deductions:**
- Loan Installment: ৳ 5,000 per month (if employee has active loan)
- Advance Salary Recovery: (if advance taken)
- Late/Absence Penalty: (if applicable, calculated during payroll)

**Total Deductions:**
- Auto-calculated: ৳ 3,000 (PF) + ৳ 2,383 (Tax) + ৳ 5,000 (Loan) = ৳ 10,383

**Net Salary:**
- **Gross ৳ 53,000 - Deductions ৳ 10,383 = Net ৳ 42,617**
- Display prominently in large font

**Effective Date:**
- Effective From: Date picker (when this structure starts)
- "Save Salary Structure" button

**On Save:**
- Previous structure (if exists): `effective_to_date` set to day before new effective date, `is_active = false`
- New structure: `is_active = true`
- Activity logged: "Salary structure updated for {Employee}"
- Used for payroll calculation from effective date onwards

**Salary Revision History:**
- Shows all past salary structures with effective dates
- Useful for tracking increments, promotions
- Example:
  - 1 Jan 2024 - 31 Dec 2024: Basic ৳ 25,000, Gross ৳ 45,000
  - 1 Jan 2025 - Present: Basic ৳ 30,000, Gross ৳ 53,000
  - Increment: 20% (displayed)

### 5.3 Payroll Processing

**payroll_runs** Table (Monthly Payroll Batch)

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - can be agency-wide or per branch)
- `payroll_month` (e.g., '2025-01' for January 2025)
- `payroll_period_start`, `payroll_period_end` (1 Jan - 31 Jan)
- `payroll_status` (Draft, Processing, Approved, Paid, Closed)
- `total_employees` (count)
- `total_gross_amount`, `total_deductions`, `total_net_amount`
- `processed_by_user_id`, `processed_at`
- `approved_by_user_id`, `approved_at`
- `payment_date` (when salary transferred)
- `notes`, `created_at`, `updated_at`

**payroll_items** Table (Individual Employee Payslips)

**Schema:**
- `id`, `payroll_run_id` (FK), `user_id` (FK - employee)
- `employee_code`, `employee_name` (denormalized for frozen snapshot)
- `designation`, `department`, `bank_account_number` (denormalized)

**Attendance & Leave Data (for calculation):**
- `total_working_days` (in month)
- `days_present`, `days_absent`, `days_on_leave`, `days_holiday`, `days_weekend`
- `late_count`, `total_late_minutes`
- `overtime_hours`, `overtime_amount`

**Earnings (from salary structure + variable components):**
- `basic_salary`, `hra`, `medical_allowance`, `conveyance_allowance`, `special_allowance`
- `commission_amount` (fetched from commission module)
- `performance_bonus`, `overtime_pay`
- `festival_bonus` (if applicable, Eid bonus, etc.)
- `arrears` (if any pending salary from previous months)
- `other_earnings` (JSON)
- `gross_salary` (total earnings)

**Deductions:**
- `provident_fund_employee`, `provident_fund_employer`
- `tax_deduction`, `loan_deduction`, `advance_deduction`
- `absent_deduction` (days_absent × per_day_salary)
- `late_penalty` (if policy exists)
- `other_deductions` (JSON)
- `total_deductions`

**Net Calculation:**
- `net_salary` (gross - deductions)
- `net_payable` (net_salary - any adjustments)

**Payment:**
- `payment_status` (Pending, Paid, On Hold, Failed)
- `payment_mode`, `payment_reference`, `paid_date`

**Payslip:**
- `payslip_pdf_path` (generated PDF file path)
- `payslip_sent_at` (when emailed to employee)

**Metadata:**
- `notes` (internal notes, adjustments explanation)
- `created_at`, `updated_at`

### 5.4 Payroll Processing Workflow

**Page:** HRM → Payroll → Process Payroll

**Monthly Payroll Cycle (Typical: Process on last week of month, pay on 1st of next month):**

**Step 1: Initiate Payroll Run**

**Form:**
- Payroll Month: Dropdown (January 2025, February 2025, etc.)
- Branch: All Branches / Select Specific (if processing per branch)
- Employees: All Active Employees / Select Specific (if processing ad-hoc for some)
- Payment Date: Date picker (when salary will be transferred, e.g., 1 Feb 2025)

**"Generate Payroll" Button**

**On Generate (Background Process):**

1. **Fetch Eligible Employees:**
   - Query all users where `employment_status = Active` (or `Resigned` with `last_working_date` in this month)
   - For selected branch(es)

2. **For Each Employee, Calculate:**

   **A. Attendance Data:**
   - Query `attendance_records` for month
   - Calculate:
     - `total_working_days` = Working days in month (exclude weekends, public holidays)
       - Jan 2025: 31 days - 9 Fridays - 2 holidays = 20 working days (example)
     - `days_present` = Count of Present + Late attendance records
     - `days_absent` = Count of Absent records (where no leave)
     - `days_on_leave` = Count of On Leave (approved leaves)
     - `days_holiday` = Count of holidays
     - `late_count` = Count of late arrivals
     - `overtime_hours` = Sum of approved overtime

   **B. Leave Deductions (if policy exists):**
   - Absent Days: days_absent
   - Unpaid Leave Days: (if employee took unpaid leave)
   - Per Day Salary: basic_salary / total_working_days
   - Absent Deduction: days_absent × per_day_salary
   - (Paid leaves don't affect salary)

   **C. Earnings:**
   - Fetch `salary_structure` where `is_active = true`
   - Basic Salary: From structure
   - Allowances: From structure (HRA, Medical, Conveyance, etc.)
   - Commission: Query `commission_splits` where `payment_status = Approved` and `paid_date IS NULL` for this employee
     - Sum `payable_amount`
     - Mark these commissions as `paid_via = Salary`, `paid_date = payroll_payment_date` (after payroll approved)
   - Overtime Pay: `overtime_hours × overtime_rate`
   - Performance Bonus: Manual entry or from performance module
   - Festival Bonus: (if applicable this month, e.g., Eid month)
     - Bangladesh: 2 festival bonuses per year (1 month basic salary each as per labor law for companies with 50+ employees)
     - Calculate: basic_salary (if Eid month)
   - Gross Salary: Sum of all earnings

   **D. Deductions:**
   - Provident Fund: `basic_salary × employee_pf_percentage`
   - Tax (TDS): Monthly tax amount from salary structure (or recalculated based on YTD income)
   - Loan Deduction: Query `employee_loans` where `is_active = true`, fetch monthly installment
   - Advance Recovery: Query `salary_advances` pending recovery
   - Absent Deduction: Calculated above
   - Late Penalty: (if policy: X BDT per late arrival × late_count)
   - Total Deductions: Sum

   **E. Net Salary:**
   - `gross_salary - total_deductions = net_salary`

3. **Create Payroll Item Record:**
   - All calculated data stored in `payroll_items` table

4. **After All Employees Processed:**
   - `payroll_run` record created
   - `total_employees`, `total_gross_amount`, `total_net_amount` calculated
   - Status: Draft

5. **User Redirected:**
   - To payroll review page
   - Processing summary: "Payroll generated for 45 employees. Total Payable: ৳ 25,00,000"

**Step 2: Review & Adjust Payroll**

**Page:** HRM → Payroll → Payroll Run {Month}

**Summary Panel:**
- Payroll Month: January 2025
- Payment Date: 1 February 2025
- Total Employees: 45
- Total Gross: ৳ 30,00,000
- Total Deductions: ৳ 5,00,000
- **Total Net Payable: ৳ 25,00,000**
- Status: Draft

**Payroll Items Table:**

| Employee | Designation | Days Present | Gross | Deductions | Net | Status | Actions |
|----------|-------------|--------------|-------|------------|-----|--------|---------|
| Rahim Ahmed | Sr. Counselor | 18/20 | ৳ 55,000 | ৳ 10,500 | ৳ 44,500 | ✓ | View / Edit |
| Sadia Islam | Counselor | 20/20 | ৳ 48,000 | ৳ 8,200 | ৳ 39,800 | ✓ | View / Edit |
| Fahim Khan | Manager | 19/20 | ৳ 75,000 | ৳ 15,300 | ৳ 59,700 | ⚠️ On Hold | View / Edit |

**Status Indicators:**
- ✓ Ready for Payment (green)
- ⚠️ On Hold (yellow) - requires review (e.g., employee resigned mid-month, attendance discrepancy)
- ❌ Error (red) - data issue (e.g., missing bank account)

**Actions:**

**View Payslip (from table):**
- Click "View" → Opens detailed payslip (PDF preview or HTML)

**Edit Payroll Item:**
- Click "Edit" → Opens edit modal
- Allows manual adjustments:
  - Add/Edit Bonus: ৳ 5,000 (with reason: "Exceptional performance")
  - Add Deduction: ৳ 1,000 (with reason: "Phone bill recovery")
  - Hold Payment: Checkbox "Put on hold" (with reason)
  - Adjust Days: If attendance data incorrect
- "Save Adjustments" button
- Adjustment logged in payroll item notes

**Bulk Actions:**
- Select multiple employees (checkboxes)
- "Add Bonus to Selected" (e.g., give ৳ 2,000 festival bonus to all)
- "Export Selected" (Excel)

**Export Options:**
- Export Payroll Summary (Excel with all details)
- Export Bank Transfer File (CSV formatted for bank salary upload)
  - Format: Account Number, Employee Name, Amount
  - Used for bulk salary transfer

**Validate Payroll:**
- "Validate Payroll" button
- System checks:
  - All employees have bank account details (if payment_mode = Bank Transfer)
  - No items on hold or error (or acknowledge)
  - Total payable matches available funds (optional budget check)
- Shows validation report
- If errors: Highlights issues, prevents proceeding

**Step 3: Approve Payroll**

**Approval Required:** Branch Manager or Agency Owner approves before payment processing

**"Submit for Approval" Button:**
- Changes status: Draft → Pending Approval
- Notification to approver (typically Agency Owner or Finance Manager)

**Approver Review:**
- Approver navigates to HRM → Payroll → Pending Approvals
- Reviews summary, can drill down to individual payslips
- Actions: Approve / Reject / Request Revision

**Approve:**
- Status: Approved
- Locked (no further edits allowed without unlocking)
- Ready for payment processing

**Reject:**
- Status back to Draft
- HR Manager notified with rejection reason
- Can make corrections and resubmit

**Step 4: Process Payment**

**After Approval:**

**Payment Processing Options:**

**Option A: Bank Transfer (Bulk):**
1. Click "Generate Bank Transfer File"
2. System generates CSV file with format required by bank:
   ```
   Account Number, Employee Name, Amount
   1234567890, Rahim Ahmed, 44500
   9876543210, Sadia Islam, 39800
   ...
   ```
3. HR/Finance uploads this file to bank's salary processing portal
4. Bank processes on payment date
5. HR confirms payment in Meridian:
   - "Mark as Paid" button
   - Upload bank transaction confirmation file (optional)
   - Payment Reference: Input (transaction ID from bank)
   - Paid Date: Date picker (defaults to payment_date)
6. On confirm:
   - All payroll items: `payment_status = Paid`, `paid_date = selected_date`
   - Payroll run: `payroll_status = Paid`
   - Accounting entry created:
     - Debit: Salary Expense ৳ 25,00,000
     - Credit: Bank Account ৳ 25,00,000
   - Commission records linked to this payroll marked as paid

**Option B: Individual Payments (Cash, bKash, etc.):**
1. For each employee (or select multiple):
   - "Record Payment" button
   - Modal: Payment Mode (Cash, bKash, Cheque), Payment Reference, Date
   - Save
2. Each payment marked individually
3. Useful for: Employees paid differently (some cash, some bank)

**Option C: Integration with Payment Gateway:**
- If bKash Business API integrated:
  - "Pay via bKash" button
  - System sends bulk payout API request to bKash
  - bKash transfers to employees' bKash numbers
  - Webhook confirms payment
  - Auto-marked as paid

**Step 5: Generate & Distribute Payslips**

**After Payment:**

**Generate Payslips:**
- "Generate All Payslips" button
- System creates PDF for each employee
- Template: Professional payslip with company letterhead

**Payslip Content (Bangladesh Standard Format):**

```
[Company Logo]                    MERIDIAN CONSULTANCY
                                  Dhaka, Bangladesh
                                  TIN: XXXXXXXXXXXX

==================================================================
                            SALARY SLIP
                         JANUARY 2025
==================================================================

Employee Details:
Name: Rahim Ahmed                    Employee Code: EMP-DKA-0042
Designation: Senior Counselor        Department: Sales
Bank Account: 1234567890             Payment Date: 1 Feb 2025

Attendance Summary:
Total Working Days: 20               Days Present: 18
Days Absent: 0                       Days on Leave: 2 (Annual Leave)
Late Arrivals: 3                     Overtime Hours: 5

------------------------------------------------------------------
EARNINGS                                              AMOUNT (BDT)
------------------------------------------------------------------
Basic Salary                                             30,000.00
House Rent Allowance (50% of Basic)                      15,000.00
Medical Allowance                                         3,000.00
Conveyance Allowance                                      3,000.00
Special Allowance                                         2,000.00
Commission (Student: STD-XXX, STD-YYY)                    5,000.00
Performance Bonus                                         2,000.00
Overtime Pay (5 hours @ 150/hr)                             750.00
------------------------------------------------------------------
GROSS SALARY                                             60,750.00
------------------------------------------------------------------

DEDUCTIONS                                            AMOUNT (BDT)
------------------------------------------------------------------
Provident Fund (10% of Basic)                             3,000.00
Tax Deducted at Source (TDS)                              2,500.00
Loan Installment                                          5,000.00
Absent Deduction (0 days)                                     0.00
Late Penalty (3 × 100)                                      300.00
------------------------------------------------------------------
TOTAL DEDUCTIONS                                         10,800.00
------------------------------------------------------------------

NET SALARY                                               49,950.00
==================================================================
Amount in Words: Forty Nine Thousand Nine Hundred Fifty Taka Only

Employer's Contribution:
Provident Fund (Employer)                                 3,000.00

------------------------------------------------------------------
This is a system-generated payslip. For queries, contact HR.

Generated on: 1 Feb 2025
```

**Distribution:**
- "Send All Payslips" button
- Email sent to each employee with PDF attached
- Subject: "Salary Slip - January 2025"
- Body: "Dear {Name}, Please find attached your salary slip for January 2025. Net Amount Credited: ৳ 49,950. Regards, HR Team"
- `payslip_sent_at` timestamp recorded

**Employee Access:**
- Employees can also download payslips from Employee Portal → My Payslips
- All historical payslips available

**Step 6: Close Payroll**

**Final Step:**
- After all payments processed and payslips sent
- "Close Payroll" button
- Status: Closed
- Payroll run archived (read-only, for historical reference)
- Provident fund balances updated (employee + employer contributions)
- Tax YTD balances updated for each employee (for annual tax calculation)
- Commission records marked as paid
- Loan installments deducted from loan balances

---

## 5.5 Provident Fund Management

**employee_provident_fund** Table

**Schema:**
- `id`, `user_id` (FK - employee)
- `financial_year`
- `opening_balance` (carried from previous year)
- `employee_contributions_ytd` (year-to-date employee contributions)
- `employer_contributions_ytd` (year-to-date employer contributions)
- `interest_earned` (if PF earns interest, calculated annually)
- `withdrawals` (if employee withdrew, rare)
- `closing_balance` (opening + employee + employer + interest - withdrawals)
- `created_at`, `updated_at`

**provident_fund_transactions** Table

**Schema:**
- `id`, `user_id`, `transaction_date`, `transaction_type` (Contribution, Interest, Withdrawal)
- `employee_contribution`, `employer_contribution`, `interest_amount`, `withdrawal_amount`
- `balance_after`, `payroll_run_id` (nullable FK - linked to payroll if contribution)
- `notes`, `created_at`

**Monthly Updates:**
- Each payroll run creates PF transaction
- Employee contribution deducted from salary
- Employer contribution (company expense, not deducted from employee)
- Both credited to employee's PF account

**Annual Interest Calculation:**
- At financial year end, system calculates interest (if applicable)
- Bangladesh: PF typically earns ~10% annual interest (varies)
- Calculation: Average balance × interest rate
- Interest credited to PF account

**PF Statement (Employee View):**
- Employee Portal → My Provident Fund
- Shows:
  - Opening Balance: ৳ 50,000
  - Contributions This Year:
    - Employee: ৳ 36,000 (12 months × ৳ 3,000)
    - Employer: ৳ 36,000
  - Interest Earned: ৳ 5,000
  - Closing Balance: ৳ 1,27,000
- Transaction history (monthly contributions)
- Downloadable statement (PDF)

**PF Withdrawal (On Resignation):**
- When employee resigns and completes exit process:
  - Final settlement includes PF balance
  - HR generates "PF Settlement Request"
  - Approved by management
  - Amount transferred to employee (minus any tax, if applicable)
  - PF account closed

---

## 5.6 Festival Bonus Management

**Bangladesh Context:** 
- Companies typically give 2 festival bonuses per year (Eid-ul-Fitr, Eid-ul-Adha)
- Amount: Usually 1 month's basic salary per bonus (legally mandated for companies with 50+ workers, but good practice for all)

**Implementation:**

**Settings → HRM → Festival Bonuses**

**Configuration:**
- Festival 1:
  - Name: Eid-ul-Fitr Bonus
  - Calculation: 1 × Basic Salary
  - Payable Month: Variable (lunar calendar, HR sets each year)
  - Eligible Employees: All (or based on service duration, e.g., completed 6 months)
  - Pro-rated for new joiners: Yes (if joined mid-year, pro-rated)
- Festival 2:
  - Name: Eid-ul-Adha Bonus
  - Calculation: 1 × Basic Salary
  - Payable Month: Variable
  - Eligibility: Same

**Processing:**
- When processing payroll for bonus month (e.g., April for Eid-ul-Fitr):
  - System auto-adds bonus to earnings
  - Or HR manually adds via "Add Festival Bonus to Payroll" button
  - All eligible employees get bonus in that month's salary
  - Bonus shown separately in payslip

**Pro-ration Example:**
- Employee joined 1 Jan 2025
- Eid-ul-Fitr in April 2025 (4 months service)
- Bonus: Basic Salary × 4/12 = 33% of one month basic
- Fair distribution for new employees

---

## Human Resource Management - Part B (Continued)

---

## 6. PERFORMANCE MANAGEMENT

### 6.1 Performance Management Philosophy

**Purpose:** Structured approach to evaluate, develop, and reward employee performance in a consultancy context.

**Key Principles:**
- **Goal-Oriented:** Employees have clear, measurable goals aligned with business objectives
- **Continuous Feedback:** Not just annual reviews, but ongoing check-ins
- **Pod-Based Evaluation:** Recognizes collaborative work (stewardship contributions)
- **Development-Focused:** Identifies growth opportunities, not just criticism
- **Fair & Transparent:** Criteria known upfront, objective measurement where possible

**Performance Cycle:**
- **Quarterly Reviews:** Lightweight check-ins, goal progress review (for probationers and junior staff)
- **Bi-Annual Reviews:** Mid-year performance review (all staff)
- **Annual Reviews:** Comprehensive performance evaluation (salary increment, promotion decisions)
- **Probation Reviews:** 1-month and 3-month reviews for new employees

### 6.2 Goal Setting & KPIs

**goals** Table

**Schema:**
- `id`, `agency_id`, `user_id` (FK - employee whose goal this is)
- `goal_title` (e.g., "Enroll 15 students for Fall 2025 intake")
- `goal_description` (rich text - detailed objective)
- `goal_category` (Revenue, Student Satisfaction, Process Improvement, Skill Development, Team Collaboration)
- `goal_type` (Individual, Team, Company-wide)

**Measurement:**
- `measurement_type` (Quantitative - number, Qualitative - subjective assessment)
- `target_metric` (if quantitative: target number, e.g., 15 students)
- `current_value` (progress tracking, e.g., 8 students enrolled so far)
- `unit` (students, applications, revenue BDT, hours, etc.)
- `success_criteria` (text - how success is defined if qualitative)

**Timeline:**
- `start_date`, `end_date` (goal period)
- `review_frequency` (Monthly, Quarterly, At End Date)
- `last_reviewed_date`, `next_review_date`

**Status:**
- `goal_status` (Not Started, In Progress, On Track, At Risk, Achieved, Not Achieved, Cancelled)
- `completion_percentage` (0-100%, auto-calculated for quantitative, manual for qualitative)

**Ownership:**
- `created_by_user_id` (manager who set goal or employee if self-set)
- `assigned_by_user_id` (manager)
- `is_collaborative` (boolean - if goal shared by multiple employees, e.g., team goal)
- `collaborator_user_ids` (JSON array if collaborative)

**Weight & Priority:**
- `weight_percentage` (how much this goal contributes to overall performance, e.g., 30%)
- `priority` (High, Medium, Low)

**Alignment:**
- `parent_goal_id` (nullable FK - links to higher-level goal, e.g., individual goal → team goal → company goal)
- `okr_key_result` (if using OKR framework, this is a Key Result under an Objective)

**Metadata:**
- `notes`, `created_at`, `updated_at`, `deleted_at`

**goal_updates** Table (Progress Tracking)

**Schema:**
- `id`, `goal_id` (FK)
- `update_date`, `updated_by_user_id`
- `previous_value`, `new_value` (progress update)
- `completion_percentage`, `status_change` (if status changed)
- `update_notes` (what was done, challenges, next steps)
- `created_at`

### 6.3 Goal Setting Workflow

**Timing:** Beginning of quarter/year, or at employee joining/probation start

**Page:** HRM → Performance → Goals

**Creating a Goal (Manager assigns to Employee):**

**Form:**

**Goal Details:**
- Employee: Dropdown (select employee)
- Goal Title: Input (concise, action-oriented)
  - Example: "Achieve 90% student visa success rate"
- Goal Description: Rich text
  - Template prompts:
    - What: Clear description of objective
    - Why: Alignment with business goals
    - How: Suggested approach or resources
- Category: Dropdown (Revenue, Student Satisfaction, Process Improvement, Skill Development, Team)
- Priority: High / Medium / Low

**Measurement:**
- Is this goal measurable with numbers? Yes / No
- If Yes:
  - Target Metric: Number input (e.g., 15)
  - Unit: Dropdown or input (students, applications, %, hours, BDT)
  - Current Value: 0 (default, will update as progress)
  - Success Criteria: ≥ Target (default) or custom (e.g., "Between 10-15 students")
- If No (Qualitative):
  - Success Criteria: Rich text (describe how achievement will be assessed)
    - Example: "Receive positive feedback from at least 10 students, no complaints, maintain professionalism in all interactions"

**Timeline:**
- Start Date: Date picker
- End Date: Date picker (defaults to end of quarter/year)
- Review Frequency: Monthly / Quarterly / At End Date

**Weight:**
- Weight in Overall Performance: Slider or input (0-100%)
  - Guidance: "All goals for this employee should total 100%"
  - System shows: "Current total weight for {Employee}: 70% (30% remaining)"

**Alignment (Optional):**
- Link to Higher-Level Goal: Dropdown (shows team/company goals)
  - Example: Individual goal "Enroll 15 students" → Team goal "Enroll 150 students" → Company goal "Achieve ৳ 2 Crore revenue"
- Visual: Goal hierarchy tree

**Collaborative Goal:**
- Is this a team goal? Checkbox
- If yes: Select team members (multi-select)
  - All selected employees share this goal

**Actions:**
- Save & Assign (sends to employee)
- Save as Draft (can assign later)

**On Assign:**
- Goal created, status = Not Started
- Notification to employee: "New goal assigned: {Goal Title}. Review and acknowledge."
- Employee receives email with goal details
- Employee must acknowledge (optional workflow):
  - Employee views goal, clicks "Acknowledge" button
  - Can add comments: "I understand this goal and will work towards it"
  - Manager notified of acknowledgment

**Employee Self-Setting Goals (Bottom-Up):**
- Employee can propose their own goals
- Navigate to My Goals → "Propose New Goal"
- Fill same form
- Submit for Manager Approval
- Manager reviews, approves/rejects/modifies
- If approved: Goal becomes active

### 6.4 Goal Tracking & Updates

**Employee View: My Goals**

**Page:** Employee Portal → My Goals

**Dashboard:**
- Summary Cards:
  - Total Goals: 5
  - On Track: 3 (green)
  - At Risk: 1 (yellow)
  - Achieved: 1 (green checkmark)
- Overall Progress: 68% (weighted average of all goals)

**Goal List:**

Each goal card shows:
- Goal Title
- Progress Bar: 8/15 students (53%)
- Status Badge: In Progress / On Track
- Due Date: 31 Mar 2025 (15 days remaining)
- Weight: 30% of overall performance
- Last Updated: 5 days ago
- "Update Progress" button

**Update Progress (Employee Action):**
- Click "Update Progress" on goal
- Modal:
  - Current Value: Input (e.g., increase from 8 to 10 students)
  - Completion %: Auto-calculated or manual input (if qualitative)
  - Status: Dropdown (In Progress, On Track, At Risk, Achieved)
    - If "At Risk": Reason/Challenges: Text area (required)
      - Example: "2 students visa rejected, finding replacements difficult this month"
  - Update Notes: Rich text
    - What I accomplished since last update
    - Challenges faced
    - Next steps
  - Evidence/Attachments: Upload (e.g., screenshot of student enrollments, commission report)
  - "Submit Update" button

**On Submit:**
- `goal_updates` record created
- `current_value` updated
- `completion_percentage` recalculated
- `last_reviewed_date = today`
- If status changed to "At Risk": Manager notified for support
- If status = "Achieved": Manager notified for acknowledgment
- Activity logged

**Manager Review of Updates:**
- Manager receives notification: "{Employee} updated goal: {Title}"
- Manager views update in Goals dashboard
- Can comment on update: "Great progress! Keep it up." or "Let's discuss the challenges in our 1-on-1"
- Can adjust goal if needed (e.g., increase/decrease target based on changing circumstances)

**Automated Progress Tracking (for System-Linked Goals):**

Some goals can be auto-tracked:
- Goal: "Enroll 15 students for Fall 2025"
- System integration: Query students table
  - Count students where `primary_counselor_id = employee_id` AND `intake = Fall 2025` AND `student_status = Active or Visa Approved`
  - Auto-update `current_value` daily (cron job)
  - Employee sees real-time progress without manual updates

**Other Auto-Trackable Goals:**
- "Process 50 applications" → Count applications stewarded
- "Achieve ৳ 5L in commission" → Sum from commission module
- "Maintain 95% attendance" → Calculate from attendance records
- "Complete 3 training courses" → Count from training enrollments

**Goal Detail View:**

**Page:** `/hrm/goals/{id}`

**Displays:**
- Full goal information
- Progress chart (line chart showing value over time)
- Timeline of all updates (chronological)
- Comments/discussion between employee and manager
- Linked higher-level goal (if any)
- Related achievements (students enrolled, applications processed, etc.)

### 6.5 Performance Review Cycles

**performance_reviews** Table

**Schema:**
- `id`, `agency_id`, `user_id` (FK - employee being reviewed)
- `review_cycle_id` (FK to review_cycles table - batch of reviews)
- `review_type` (Probation - 1 Month, Probation - 3 Month, Quarterly, Mid-Year, Annual)
- `review_period_start`, `review_period_end` (period being evaluated)
- `review_code` (auto-generated: PR-DKA-2025-Q1-0042)

**Participants:**
- `reviewer_user_id` (FK - primary reviewer, usually reporting manager)
- `secondary_reviewers` (JSON array - if multiple reviewers, e.g., 360-degree)
- `self_review_completed` (boolean - has employee completed self-assessment?)
- `manager_review_completed` (boolean)

**Review Sections (Scores):**
- `job_knowledge_score` (1-5 rating)
- `quality_of_work_score` (1-5)
- `productivity_score` (1-5)
- `communication_score` (1-5)
- `teamwork_collaboration_score` (1-5)
- `initiative_proactiveness_score` (1-5)
- `attendance_punctuality_score` (1-5)
- `goal_achievement_score` (1-5, based on goals)
- `overall_rating` (1-5 or calculated average)

**Qualitative Feedback:**
- `strengths` (rich text - what employee does well)
- `areas_for_improvement` (rich text - constructive feedback)
- `achievements_this_period` (rich text - notable accomplishments)
- `training_development_needs` (rich text - skills to develop)
- `career_aspirations` (rich text - employee's career goals, from self-review)
- `manager_recommendations` (rich text - promotion, increment, training, PIP, etc.)

**Action Items:**
- `action_items` (JSON array of follow-up actions)
  - Example: [{action: "Enroll in Advanced Excel training", owner: "HR", due_date: "30 Apr 2025"}]

**Review Status:**
- `review_status` (Not Started, Employee Self-Review Pending, Manager Review Pending, Completed, Acknowledged)
- `self_review_submitted_at`, `manager_review_submitted_at`
- `review_meeting_date` (date of face-to-face review discussion)
- `employee_acknowledged_at` (employee signs off on review)
- `employee_comments` (employee can add comments/rebuttals)

**Outcomes:**
- `increment_recommended` (boolean), `increment_percentage` (if applicable)
- `promotion_recommended` (boolean), `promoted_to_designation` (if applicable)
- `bonus_recommended` (boolean), `bonus_amount`
- `performance_improvement_plan_required` (boolean - if underperforming)

**Metadata:**
- `notes`, `created_at`, `updated_at`

### 6.6 Performance Review Workflow

**review_cycles** Table (Batch Management)

**Schema:**
- `id`, `agency_id`, `cycle_name` (e.g., "Q1 2025 Performance Review", "Annual Review 2024-25")
- `review_type` (Quarterly, Mid-Year, Annual), `financial_year`
- `review_period_start`, `review_period_end`
- `self_review_deadline`, `manager_review_deadline`
- `cycle_status` (Planning, Active, Completed, Closed)
- `eligible_employees` (JSON array or all active employees)
- `created_by_user_id`, `created_at`, `updated_at`

**Initiating a Review Cycle (HR Manager):**

**Page:** HRM → Performance → Review Cycles → "Launch New Cycle"

**Form:**
- Cycle Name: Input (e.g., "Annual Performance Review 2024-25")
- Review Type: Dropdown (Quarterly, Mid-Year, Annual, Probation)
- Review Period: Date range (1 Jan 2024 - 31 Dec 2024)
- Eligible Employees: 
  - All Active Employees (default)
  - Filter by: Branch, Department, Role, Employment Type
  - Exclude: Probationers, New joiners < 3 months (configurable)
- Deadlines:
  - Self-Review Deadline: Date picker (e.g., 15 Jan 2025)
  - Manager Review Deadline: Date picker (e.g., 31 Jan 2025)
  - Review Meeting Completion: Date picker (e.g., 15 Feb 2025)
- Review Template: Dropdown (select evaluation criteria template)
  - Template: "Standard Annual Review" (all sections)
  - Template: "Probation Review - 3 Month" (simplified)
  - Template: "Quarterly Check-in" (lightweight)
- Auto-Link Goals: Checkbox (automatically pull goals from review period for evaluation)
- "Launch Review Cycle" button

**On Launch:**
1. Review cycle created, status = Active
2. For each eligible employee:
   - `performance_reviews` record created
   - Status: Employee Self-Review Pending
   - Goals from review period linked
3. Notifications sent:
   - **To All Employees:** "Performance review cycle started. Please complete your self-review by {deadline}."
   - **To All Managers:** "Performance review cycle started. {X} of your direct reports require review. Self-reviews due by {deadline}, your reviews due by {deadline}."
4. Email reminders scheduled (7 days before deadline, 1 day before deadline)

**Employee Self-Review:**

**Access:** Employee Portal → My Performance → Current Review

**Self-Review Form:**

**Section 1: Goal Achievement**
- Lists all goals for review period
- For each goal:
  - Goal Title, Target, Achieved Value
  - Self-Assessment: Dropdown (Exceeded, Met, Partially Met, Not Met)
  - Comments: Text area (explain achievement or challenges)
  - Evidence: Attachments

**Section 2: Self-Rating**
- For each competency:
  - Job Knowledge & Skills: Rating (1-5 stars)
    - 1 = Needs Significant Improvement
    - 2 = Needs Improvement
    - 3 = Meets Expectations
    - 4 = Exceeds Expectations
    - 5 = Far Exceeds Expectations
  - Quality of Work: Rating (1-5)
  - Productivity: Rating (1-5)
  - Communication: Rating (1-5)
  - Teamwork & Collaboration: Rating (1-5)
  - Initiative & Proactiveness: Rating (1-5)
  - Attendance & Punctuality: Rating (1-5)
- Each rating has comment box: "Why did you rate yourself this way? Examples?"

**Section 3: Accomplishments**
- Major Achievements This Period: Rich text
  - Prompt: "What are you most proud of? What impact did you make?"
  - Example: "Successfully enrolled 18 students (target was 15), achieving 120% of goal. Maintained 95% visa success rate. Received 5-star feedback from 12 students."

**Section 4: Challenges & Support Needed**
- Challenges Faced: Rich text
- Support/Resources Needed: Rich text
  - Example: "Need training on new Canadian visa regulations. Would benefit from shadowing senior counselor for complex cases."

**Section 5: Development & Career**
- Skills I Want to Develop: Text area
- Training/Courses Interested In: Text area
- Career Aspirations: Text area
  - Short-term (1 year): "Become team lead for USA counseling"
  - Long-term (3-5 years): "Branch Manager or specialized in immigration law"

**Section 6: Feedback for Management**
- What's working well in the company/team?: Text area
- What could be improved?: Text area
- Any other comments: Text area

**Actions:**
- Save Draft (can complete later)
- Submit Self-Review

**On Submit:**
- Self-review locked (can't edit)
- `self_review_completed = true`, `self_review_submitted_at = now`
- Manager notified: "{Employee} has completed self-review. Please proceed with your review."
- Review status: Manager Review Pending

**Manager Review:**

**Access:** HRM → Performance → My Reviews / Pending Reviews

**Manager Review Interface:**

**Split-Screen View:**
- Left: Employee's self-review (read-only)
- Right: Manager's review form

**Manager Review Form:**

**Section 1: Goal Evaluation**
- Lists same goals
- Manager Assessment for each:
  - Dropdown: Exceeded, Met, Partially Met, Not Met
  - Manager Comments: Text area (provide context, feedback)
  - Can override employee's self-assessment with justification

**Section 2: Manager Rating**
- Same competencies as self-review
- Manager rates independently (1-5)
- Comment box for each (required if rating differs significantly from self-rating, e.g., >1 point difference)

**Section 3: Qualitative Feedback**
- Key Strengths: Rich text
  - Prompt: "What does this employee do exceptionally well?"
- Areas for Improvement: Rich text
  - Prompt: "What specific behaviors/skills should they focus on developing? Be constructive."
- Notable Achievements: Rich text
- Collaboration Score (Unique to Meridian):
  - System calculates: "This employee was part of {X} stewardship pods, received positive feedback from {Y} pod members"
  - Manager comments on teamwork

**Section 4: Development Plan**
- Training Recommendations: Text area
  - Suggested courses, certifications, workshops
- Development Actions: Add multiple action items
  - Action: Input, Owner: Dropdown (Employee, Manager, HR), Due Date: Picker
  - Examples:
    - "Complete online course on Canadian immigration" - Owner: Employee - Due: 30 Apr
    - "Shadow senior counselor for 2 weeks" - Owner: Manager (arrange) - Due: 15 Mar
    - "Attend leadership workshop" - Owner: HR (organize) - Due: 30 Jun

**Section 5: Career Discussion**
- Employee's Career Aspirations: Display (from self-review)
- Manager's Assessment of Career Readiness: Text area
  - Is employee ready for promotion? If not, what's needed?
- Career Path Recommendation: Text area

**Section 6: Performance Outcome**
- Overall Performance Rating: Dropdown or calculated average (1-5)
  - 1: Unsatisfactory (may lead to PIP or termination)
  - 2: Needs Improvement
  - 3: Meets Expectations (solid performer)
  - 4: Exceeds Expectations (high performer)
  - 5: Outstanding (top 10% performer)
- Recommendations:
  - Salary Increment: Checkbox
    - If yes: Percentage: Input (e.g., 10%, 15%, 20%)
    - Effective Date: Date picker
  - Promotion: Checkbox
    - If yes: New Designation: Input
    - New Salary: Input
    - Effective Date: Date picker
  - Performance Bonus: Checkbox
    - If yes: Amount: Input
  - Performance Improvement Plan (PIP): Checkbox (if overall rating ≤ 2)
    - If yes: PIP template auto-loads (90-day improvement plan)
  - No Change / Status Quo: Radio (if solid performance, no increment due to budget)

**Actions:**
- Save Draft
- Submit Review

**On Submit:**
- Manager review locked
- `manager_review_completed = true`, `manager_review_submitted_at = now`
- Review status: Completed (awaiting review meeting)
- Notification to employee: "Your performance review is ready. Your manager will schedule a meeting to discuss."
- Notification to HR: "Review completed for {Employee} by {Manager}"

**Review Meeting (Face-to-Face Discussion):**

**Manager schedules 1-on-1 meeting:**
- Duration: 45-60 minutes
- Private, confidential setting

**Meeting Agenda:**
1. Manager shares review (employee sees manager's ratings and feedback)
2. Discuss strengths, achievements
3. Discuss areas for improvement (constructive)
4. Compare self-review vs. manager review (discuss any significant gaps)
5. Discuss development plan and action items
6. Discuss career aspirations and path
7. Announce increment/promotion/bonus (if applicable)
8. Employee can ask questions, provide additional context
9. Employee can add comments/rebuttals (if they disagree with aspects of review)

**After Meeting:**
- Manager marks review as "Meeting Completed" in system
- `review_meeting_date = date_of_meeting`
- Employee receives copy of review (PDF)
- Employee must acknowledge:
  - "I have reviewed and discussed my performance evaluation"
  - Employee Signature (digital): Checkbox "I acknowledge"
  - Employee Comments (optional): Text area (if they want to add anything)
  - "Submit Acknowledgment" button
- On acknowledge:
  - `review_status = Acknowledged`, `employee_acknowledged_at = now`
  - Review finalized
  - If increment/promotion recommended: HR processes (updates salary structure, designation)
  - If PIP required: PIP process initiated
  - Review archived for historical record

**360-Degree Feedback (Advanced, Optional):**

For senior roles (managers, team leads):
- Multi-rater feedback
- Feedback solicited from:
  - Reporting Manager (as usual)
  - Peers (3-5 colleagues)
  - Direct Reports (if manager)
  - Self
- Aggregated feedback (anonymous peer feedback)
- More comprehensive view of performance
- Configuration:
  - Manager selects reviewers when setting up review
  - Reviewers receive notification, fill simplified feedback form
  - Manager sees aggregated feedback (not individual peer names for objectivity)

### 6.7 Performance Improvement Plan (PIP)

**performance_improvement_plans** Table

**Schema:**
- `id`, `agency_id`, `user_id` (FK - employee on PIP)
- `performance_review_id` (FK - linked review that triggered PIP)
- `pip_code` (PIP-DKA-2025-0001)
- `start_date`, `end_date` (typically 90 days)
- `triggered_reason` (Unsatisfactory Performance, Behavioral Issues, Attendance Issues, etc.)
- `areas_of_concern` (rich text - specific performance gaps)
- `improvement_expectations` (rich text - clear, measurable expectations)
- `support_provided` (rich text - training, mentoring, resources)
- `review_checkpoints` (JSON - dates for check-ins, e.g., Day 30, Day 60, Day 90)
- `pip_status` (Active, Successfully Completed, Not Improved - Termination, Cancelled)
- `manager_user_id`, `hr_user_id`
- `final_outcome`, `outcome_date`
- `created_at`, `updated_at`

**pip_checkpoints** Table

**Schema:**
- `id`, `pip_id`, `checkpoint_date`, `checkpoint_number` (1, 2, 3)
- `manager_assessment` (rich text - progress evaluation)
- `employee_response` (rich text)
- `status` (On Track, Needs More Effort, Not Improving)
- `conducted_by_user_id`, `conducted_at`

**PIP Workflow:**

**Initiation (from Performance Review):**
1. If review rating ≤ 2 and manager checks "PIP Required"
2. HR Manager receives notification
3. HR creates PIP record
4. PIP Meeting scheduled (employee, manager, HR present)

**PIP Meeting:**
- Explain performance concerns (specific examples)
- Outline improvement expectations (SMART goals)
- Define support: Training, mentoring, resources
- Set check-in dates (30, 60, 90 days)
- Employee signs PIP acknowledgment (serious, formal)
- Timeline: 90 days to improve or face termination

**PIP Document (Generated):**
- Employee details
- Period: {Start Date} - {End Date} (90 days)
- Areas of Concern:
  - Example: "Consistently missing enrollment targets (achieved 60% of goal for 2 consecutive quarters)"
  - Example: "Poor communication with students (3 complaints received about unresponsiveness)"
- Expected Improvements:
  - "Achieve at least 90% of enrollment target in next 90 days"
  - "Respond to all student queries within 24 hours"
  - "Receive zero complaints"
- Support Provided:
  - "Weekly 1-on-1 coaching with senior counselor"
  - "Enrollment in communication skills workshop"
  - "Reduced target (from 15 to 10 students) to allow focus on quality"
- Check-in Schedule: Day 30 (30 Mar), Day 60 (29 Apr), Day 90 (29 May)
- Consequences: "Failure to demonstrate improvement may result in employment termination"

**Check-in Process:**
- On checkpoint date, manager and employee meet
- Manager evaluates progress, documents in system
- If improving: Encouragement, continue
- If not improving: Final warning, discuss next steps
- At Day 90:
  - If improved: PIP successfully completed, employee back to normal status
  - If not improved: Termination proceedings begin

---

## 7. TRAINING & DEVELOPMENT

### 7.1 Training Management

**training_programs** Table

**Schema:**
- `id`, `agency_id`, `program_name` (e.g., "Canadian Immigration Regulations - 2025 Update")
- `program_category` (Technical Skills, Soft Skills, Compliance, Product Knowledge, Leadership)
- `description` (rich text)
- `training_provider` (Internal, External Vendor, Online Platform)
- `instructor_name` (if internal), `instructor_user_id` (if staff)
- `duration_hours`, `mode` (In-Person, Online, Hybrid)
- `max_participants`, `cost_per_participant`
- `training_materials_path` (uploaded files: PDFs, videos)
- `is_mandatory` (boolean - required for specific roles)
- `applicable_roles` (JSON - if mandatory, which roles)
- `is_active`, `created_at`, `updated_at`

**training_sessions** Table (Scheduled Instances)

**Schema:**
- `id`, `training_program_id` (FK)
- `session_code` (TS-2025-001)
- `session_date`, `session_time`, `duration_hours`
- `location` (office address, room number, or online link)
- `instructor_user_id`, `max_participants`, `enrolled_count`
- `session_status` (Scheduled, Ongoing, Completed, Cancelled)
- `created_at`, `updated_at`

**training_enrollments** Table

**Schema:**
- `id`, `training_session_id`, `user_id` (FK - enrolled employee)
- `enrollment_date`, `enrollment_status` (Enrolled, Waitlisted, Attended, Completed, No Show, Cancelled)
- `attendance_marked` (boolean), `attended_date`
- `completion_status` (Not Started, In Progress, Completed)
- `assessment_score` (if training has test/quiz)
- `certificate_issued` (boolean), `certificate_path`
- `feedback_rating` (1-5 stars, employee rates training)
- `feedback_comments` (text)
- `created_at`, `updated_at`

### 7.2 Training Workflow

**Creating Training Program (HR Manager/Training Coordinator):**

**Page:** HRM → Training → Programs → "Add Program"

**Form:**
- Program Name, Category, Description
- Provider: Internal / External (if external, vendor details)
- Duration, Mode, Max Participants
- Cost: (tracked for budget)
- Mandatory: If yes, select applicable roles
- Upload Materials: Slides, handouts, videos
- Save

**Scheduling Session:**
- From program detail, "Schedule Session" button
- Date, Time, Location/Link, Instructor, Max Participants
- Save → Session created, status = Scheduled

**Employee Enrollment:**

**Method 1: Self-Enrollment (if not mandatory):**
- Employee portal → Training → Available Programs
- Browse catalog, click "Enroll" on desired program
- Select session date (if multiple sessions)
- Submit enrollment request
- If max participants not reached: Enrolled
- If full: Waitlisted (auto-enrolled if someone cancels)

**Method 2: Manager/HR Assigns:**
- Manager selects employee(s), assigns training
- Notification: "You've been enrolled in {Training}"

**Method 3: Automatic (if mandatory):**
- New employee joins with role "Counselor"
- Mandatory trainings for Counselor role auto-assigned
- HR notified to schedule

**Attendance Tracking:**
- On session date, instructor/HR marks attendance
- Page: Training → Sessions → {Session} → Attendance
- List of enrolled employees with checkboxes
- Mark as Attended / No Show
- Save attendance

**Completion & Certification:**
- After training, if assessment required:
  - Quiz/test administered (can be in-system or external)
  - Score recorded
- If passed (or no assessment):
  - Enrollment status = Completed
  - Certificate auto-generated (PDF with template)
  - Employee can download from portal
- Training completion tracked in employee profile

**Training Effectiveness:**
- Post-training survey (auto-sent after completion)
- Questions:
  - How would you rate the training? (1-5)
  - What did you learn?
  - How will you apply this?
  - Suggestions for improvement?
- Feedback aggregated for training quality improvement

### 7.3 Employee Training Record

**Employee Profile → Training Tab:**

**Displays:**
- Training Completed: List with dates, certificates
- Training In Progress: Current enrollments
- Training Recommended: From performance reviews
- Mandatory Training Pending: Alerts if overdue

**Training History Table:**

| Program | Date Completed | Duration | Score | Certificate |
|---------|----------------|----------|-------|-------------|
| Canadian Immigration - 2025 | 15 Jan 2025 | 8 hours | 85% | [Download] |
| Communication Skills | 10 Dec 2024 | 4 hours | N/A | [Download] |
| Product Knowledge - Meridian | 1 Nov 2024 | 2 hours | 100% | [Download] |

---

## 8. EMPLOYEE SELF-SERVICE PORTAL

### 8.1 Employee Portal Overview

**Access:** Separate URL or section: `/portal/employee` (distinct from student portal)

**After Login (Staff user credentials):**
- Redirects to Employee Dashboard (if role is not administrative)

**Portal Features:**

### 8.2 Employee Dashboard

**Widgets (Customizable):**

**1. Attendance Summary:**
- This Month: 18/20 days present
- Late Arrivals: 2
- Today's Status: Punched In at 9:05 AM (working for 3h 25m)
- Punch In/Out buttons

**2. Leave Balance:**
- Annual Leave: 12.5/14 days
- Casual Leave: 3/10 days
- Sick Leave: 14/14 days
- "Apply for Leave" button

**3. My Goals:**
- Active Goals: 4
- On Track: 3
- At Risk: 1
- Overall Progress: 68%

**4. Upcoming Events:**
- Review Meeting: 25 Jan, 2:00 PM with Manager
- Training: Canadian Immigration - 28 Jan
- Company Holiday: 21 Feb (Language Martyrs' Day)

**5. Recent Payslips:**
- January 2025: ৳ 49,950 [View] [Download]
- December 2024: ৳ 48,500 [View] [Download]

**6. Notifications:**
- Leave request approved
- New goal assigned
- Payslip available for January
- Training enrollment confirmation

**7. My Team (if Manager):**
- Direct Reports: 5
- Pending Approvals: 2 leave requests, 1 attendance correction
- Team on Leave Today: 1 employee

### 8.3 Portal Navigation Menu

**My Profile:**
- Personal Information (view/edit limited fields)
- Employment Details (view only)
- Documents (view, upload if requested)
- Change Password

**Attendance:**
- Punch In/Out
- My Attendance (calendar view, monthly report)
- Request Correction

**Leave:**
- My Leave Balance
- Apply for Leave
- My Leave Requests (pending, approved, history)
- Team Calendar (view team availability)

**Performance:**
- My Goals (view, update progress)
- Performance Reviews (view past reviews, complete current self-review)
- Training & Development
  - My Training (completed, in-progress)
  - Available Programs (browse, enroll)
  - Certificates

**Payroll:**
- My Payslips (downloadable PDFs for all months)
- Salary Structure (view current structure)
- Provident Fund Statement
- Tax (YTD tax deducted, Form 16 equivalent - Bangladesh tax certificate)

**My Tasks:**
- Tasks assigned to me (from task module, if employee has tasks)
- Onboarding tasks (if new employee)

**Company:**
- Announcements (company-wide announcements, broadcast from HRM)
- Policies (employee handbook, HR policies, downloadable PDFs)
- Directory (employee directory, search colleagues, contact info)
- Org Chart (visual organizational structure)

**Help & Support:**
- FAQs
- Submit HR Query (ticketing system or email to HR)
- System Guide

### 8.4 Key Portal Functions

**Update Personal Information:**
- Can edit: Phone, Present Address, Emergency Contact
- Cannot edit: Name, DOB, NID, Bank Account (must request HR)
- Upload photo
- Submit changes → HR approves → Profile updated

**View Payslips:**
- List of all payslips since joining
- Click to view/download PDF
- No ability to edit (read-only)
- Confidential (only own payslips visible)

**Provident Fund Statement:**
- Opening balance, monthly contributions (employee + employer), interest, current balance
- Downloadable PDF statement
- Historical view (year-wise)

**Tax Statement:**
- YTD tax deducted (for filing annual tax return)
- Downloadable certificate (employer provides, required for tax filing in Bangladesh)

**Team Directory:**
- Search by name, department, branch
- View colleague profiles: Name, designation, department, email, phone, office extension
- Direct actions: Send email, call (if system integrated with VOIP)

**Submit HR Query:**
- Form: Subject, Category (Payroll, Leave, Benefits, Other), Description
- Submit → Creates ticket for HR Manager
- HR responds via email or in-system message
- Tracking: "My Queries" shows status (Open, In Progress, Resolved)

---

## 9. HR REPORTS & ANALYTICS

### 9.1 HR Dashboard (HR Manager/Agency Owner)

**Page:** HRM → Dashboard

**Summary Cards:**
- Total Employees: 45 (↑ 3 this month)
- Active: 43
- On Probation: 2
- On Leave Today: 4
- Resigned This Month: 1

**Charts:**

**1. Headcount Trend:**
- Line chart: Total employees over last 12 months
- Shows growth/decline trend

**2. Department Distribution:**
- Pie chart: Employees by department
- Sales: 15, Operations: 10, Marketing: 5, Finance: 3, HR: 2, IT: 2, Admin: 8

**3. Attendance Overview:**
- This month average attendance: 92%
- Late arrivals: 25 (across all employees)
- Absenteeism rate: 3.5%

**4. Leave Utilization:**
- Bar chart: Leave types usage
- Annual Leave: 65% utilized, Casual Leave: 80%, Sick Leave: 30%

**5. Performance Distribution:**
- Last review cycle ratings:
  - Outstanding (5): 5 employees (11%)
  - Exceeds Expectations (4): 15 (33%)
  - Meets Expectations (3): 20 (44%)
  - Needs Improvement (2): 4 (9%)
  - Unsatisfactory (1): 1 (2%)

**6. Training Completion:**
- Mandatory trainings: 95% completed
- Average training hours per employee: 18 hours/year

**Alerts & Notifications:**
- 3 probation reviews due this week
- 5 performance reviews pending manager submission
- 2 employees on PIP (check-ins due)
- 8 leave requests pending approval
- 1 employee attendance < 75% this month

### 9.2 Pre-Built HR Reports

**Page:** HRM → Reports

**Report Categories:**

**A. Employee Reports**

**1. Employee Master List:**
- Filters: Branch, Department, Status, Employment Type
- Columns: Employee Code, Name, Designation, Department, Branch, Joining Date, Status
- Export: Excel, PDF

**2. New Hires Report:**
- Date Range selector
- Lists all employees joined in period
- Metrics: Total hires, by department, by branch
- Average time to hire (from job posting to joining)

**3. Resignation/Turnover Report:**
- Date Range
- Lists all employees who left
- Resignation reasons (if captured)
- Turnover rate: (Resignations / Total Employees) × 100
- Department-wise turnover
- Identifies high-turnover departments

**4. Employee Demographics:**
- Age distribution, Gender distribution
- Education levels, Experience levels
- Helps with diversity analytics

**5. Probation Status Report:**
- Employees currently on probation
- Probation end date approaching (alerts)
- Overdue probation reviews

**B. Attendance Reports**

**1. Monthly Attendance Sheet:**
- Calendar grid (covered earlier)
- Export-friendly for payroll processing

**2. Attendance Summary:**
- Date Range, Branch, Department
- Per employee: Total days, Present, Absent, Leave, Late count, Overtime hours
- Summary: Average attendance %, late arrival %, absenteeism %

**3. Late Arrival Report:**
- Chronic late-comers (>5 lates per month)
- Trend analysis

**4. Overtime Report:**
- Total overtime hours by employee
- Cost calculation (overtime pay)
- Department-wise overtime

**C. Leave Reports**

**1. Leave Utilization Report:**
- By leave type: How much used vs. available
- Identifies leave hoarding (high unused balances)
- Helps plan coverage

**2. Leave Trend Report:**
- Monthly leave applications over time
- Peak leave months (helps with planning)

**3. Leave Balance Report:**
- All employees' current leave balances
- Export for reference

**D. Payroll Reports**

**1. Monthly Payroll Summary:**
- Total gross, total deductions, total net for month
- By branch, by department
- Comparison with previous month

**2. Payroll Register:**
- Detailed breakdown per employee
- All components (basic, allowances, deductions)
- Export for accounting

**3. Provident Fund Report:**
- Total PF contributions (employee + employer)
- By employee, YTD, financial year
- For PF filing

**4. Tax Report (TDS):**
- Total tax deducted
- By employee
- For tax filing/remittance to government

**E. Performance Reports**

**1. Performance Review Summary:**
- Last review cycle: Average rating, distribution
- By department, by manager
- Identifies high/low performers

**2. Goal Achievement Report:**
- All goals, achievement %
- Identifies top achievers
- Goals at risk (alerts)

**3. Training Effectiveness Report:**
- Training programs, attendance, completion rate
- Feedback ratings
- ROI on training (if measurable)

**F. Recruitment Reports**

**1. Recruitment Pipeline:**
- Active job postings, applications received, shortlisted, interviewed, offered, hired
- Conversion rates at each stage
- Average time to hire

**2. Source Effectiveness:**
- Applications by source (BdJobs, LinkedIn, Website, Referral)
- Hire rate by source
- Identifies best recruitment channels

**3. Offer Acceptance Rate:**
- Offers made vs. accepted
- Rejection reasons

### 9.3 Custom HR Report Builder

**Similar to financial custom report builder:**
- Select entity: Employees, Attendance, Leave, Performance, Payroll
- Select fields, filters, grouping
- Save as custom report
- Schedule email delivery

---

## 10. EMPLOYEE EXIT MANAGEMENT

### 10.1 Exit Process Overview

**Resignation/Termination Workflow:**

**employee_exits** Table

**Schema:**
- `id`, `user_id` (FK - exiting employee)
- `exit_type` (Resignation, Termination, Retirement, End of Contract, Absconding)
- `resignation_date` (date resignation submitted)
- `notice_period_days` (standard notice period from contract, e.g., 30 days)
- `last_working_date` (actual last day)
- `notice_buyout` (boolean - did employee/company buy out notice period?)
- `resignation_reason` (dropdown: Better Opportunity, Higher Salary, Personal Reasons, Relocation, Further Studies, Health Reasons, Retirement, Other)
- `resignation_reason_details` (rich text)
- `exit_interview_conducted` (boolean), `exit_interview_date`
- `exit_interview_feedback` (rich text - confidential)
- `exit_checklist_completed` (boolean)
- `full_and_final_settlement_amount`, `settlement_date`, `settlement_paid` (boolean)
- `rehire_eligible` (boolean - would company rehire this person?)
- `exit_status` (Notice Period, Exit Processing, Completed)
- `processed_by_user_id` (HR Manager)
- `created_at`, `updated_at`

### 10.2 Resignation Submission

**Employee Initiates Resignation:**

**Method 1: Via Portal**
- Employee Portal → My Profile → "Submit Resignation"
- Form:
  - Resignation Date: Today (auto-filled)
  - Intended Last Working Date: Date picker (calculated: today + notice period, e.g., 30 days)
  - Reason: Dropdown + Details text area
  - Upload Resignation Letter: PDF/DOC
  - "Submit Resignation" button

**Method 2: Physical Letter**
- Employee submits physical resignation letter to HR
- HR Manager manually enters in system (HRM → Employees → {Employee} → "Record Resignation")

**On Submission:**
1. Exit record created, status = Notice Period
2. Employee's `employment_status` changed to "Resigned"
3. `last_working_date` calculated and stored
4. Notifications:
   - To Reporting Manager: "{Employee} has resigned. Last working date: {Date}. Please plan handover."
   - To HR Manager: "Resignation submitted by {Employee}"
   - To IT/Admin: "Prepare for exit processing"
5. Exit checklist auto-created (project with tasks)

**Manager Actions:**
- Manager acknowledges resignation
- Can initiate counter-offer (if company wants to retain):
  - "Make Counter Offer" button
  - Modal: Proposed increment, promotion, other benefits
  - If employee accepts: Resignation withdrawn, exit record cancelled
  - If employee declines: Proceed with exit

### 10.3 Exit Checklist

**Automatically created project: "Exit Process - {Employee Name}"**

**Tasks (assigned to various teams):**

**HR Tasks:**
- [ ] Conduct exit interview (due: 5 days before LWD)
- [ ] Collect resignation letter (original)
- [ ] Calculate final settlement (due: 3 days before LWD)
- [ ] Process final payroll (including pro-rated salary, leave encashment)
- [ ] Issue experience letter (after LWD)
- [ ] Issue relieving letter (after LWD)
- [ ] Update employee status to Inactive

**Manager Tasks:**
- [ ] Plan knowledge transfer/handover (due: 10 days before LWD)
- [ ] Identify replacement/reassign responsibilities
- [ ] Collect all work-in-progress reports
- [ ] Transfer stewarded students to other counselors

**IT Tasks:**
- [ ] Revoke system access (on LWD)
- [ ] Disable email account (after 7 days for email forwarding)
- [ ] Collect laptop/equipment (on LWD)

**Admin/Finance Tasks:**
- [ ] Collect ID card, access card, keys (on LWD)
- [ ] Collect company assets (mobile, SIM, etc.)
- [ ] Clear pending dues (loans, advances)
- [ ] Process final settlement payment

**Employee Tasks:**
- [ ] Complete handover documentation
- [ ] Return all company property
- [ ] Provide forwarding address and contact for future correspondence

**Checklist Completion:**
- Each task marked as done
- Cannot process final settlement until all tasks complete
- On full completion: Exit status = Exit Processing

### 10.4 Exit Interview

**Purpose:** Understand why employee is leaving, gather feedback to improve retention.

**Conducted By:** HR Manager (confidential, honest feedback encouraged)

**Timing:** 3-7 days before last working date

**Exit Interview Form (in system or face-to-face, then entered):**

**Questions:**
1. What is your primary reason for leaving?
2. What did you like most about working here?
3. What did you like least?
4. How would you rate your relationship with your manager? (1-5)
5. Did you feel valued and recognized for your contributions?
6. Were you satisfied with your compensation and benefits?
7. What could the company have done to retain you?
8. Would you recommend this company to others? (1-10, NPS-style)
9. Any suggestions for improving the work environment?
10. Where are you going next? (optional, for tracking)

**HR Notes:**
- Confidential observations
- Patterns identified (if multiple exits for similar reasons)

**Actionable Insights:**
- If multiple exits due to "low salary": Management alerted to review compensation
- If multiple exits due to "poor management": Manager flagged for review/training
- If "Better opportunity": Acceptable, less concerning
- If "Toxic culture" or "Harassment": Immediate investigation

### 10.5 Full & Final Settlement

**Calculation (Auto-generated by system):**

**Page:** HRM → Employees → {Exiting Employee} → Exit → "Calculate Settlement"

**Settlement Components:**

**A. Dues to Employee:**

1. **Salary for Last Month (Pro-rated):**
   - Worked days: 15 days (if last working date is 15th)
   - Per day salary: Gross Salary / Total days in month
   - Amount: ৳ 25,000

2. **Leave Encashment:**
   - Unused Annual Leave: 10 days
   - Per day rate: Basic Salary / 30 (standard formula)
   - Encashment: 10 × (৳ 30,000 / 30) = ৳ 10,000

3. **Provident Fund (PF) Settlement:**
   - Employee's PF balance: ৳ 80,000
   - Employer's PF contribution: ৳ 80,000
   - Total PF: ৳ 1,60,000
   - (Transferred to employee's bank or PF account as per law)

4. **Notice Pay (if company waives notice period):**
   - If company asks employee to leave before notice period end:
   - Notice pay: Remaining days × per day salary

5. **Pending Reimbursements:**
   - Any approved expenses not yet paid: ৳ 2,000

6. **Bonus/Commission (if due):**
   - Pro-rated performance bonus: ৳ 5,000

**B. Deductions from Employee:**

1. **Short Notice (if employee didn't serve full notice):**
   - Notice period: 30 days
   - Served: 20 days
   - Short by: 10 days
   - Deduction: 10 × per day salary = ৳ 10,000

2. **Pending Loan Recovery:**
   - Outstanding loan: ৳ 15,000

3. **Salary Advance Not Recovered:**
   - Amount: ৳ 5,000

4. **Unreturned Assets:**
   - Laptop not returned: ৳ 50,000 (deducted until returned)

**C. Net Settlement:**
- Total Dues: ৳ 2,82,000
- Total Deductions: ৳ 80,000
- **Net Payable: ৳ 2,02,000**

**Settlement Document (PDF):**
- Professional format
- All components detailed
- Employee signature (acknowledgment that this is final)

**Payment:**
- Via bank transfer or cheque
- Payment reference recorded
- Settlement status: Paid
- Settlement date: Date of payment
- Employee receives copy of settlement statement

### 10.6 Post-Exit

**On Last Working Date:**
1. Employee's `employment_status = Inactive`
2. `last_working_date` confirmed
3. System access revoked (login disabled)
4. Email account set to forward to manager for 7 days, then disabled
5. Removed from all stewardship pods (students reassigned)
6. Attendance tracking stopped

**After Exit:**
1. Experience Letter Issued:
   - Template: Company letterhead
   - Content: "{Employee} worked with us from {Joining Date} to {Last Working Date} as {Designation}. During this tenure, they worked on {brief description}. We wish them success in future endeavors."
   - Signed by HR Manager/Branch Manager
   - Provided on request (usually within 7 days of LWD)

2. Relieving Letter Issued:
   - Confirms employee is relieved of duties
   - No pending dues
   - Useful for joining new company

3. Tax Documents:
   - Form 16 equivalent (tax deduction certificate for the year)
   - Provided by January of next year for tax filing

**Rehire Eligibility:**
- HR Manager marks: Rehire Eligible - Yes/No
- If Yes: Employee data retained, can be considered for future openings
- If No: Flagged (reason noted internally)

**Exit Analysis (Periodic):**
- HR runs exit reports quarterly
- Identifies trends: High turnover departments, common exit reasons
- Presents to management with recommendations (increase salaries, improve management, better work-life balance, etc.)

## Integration Hub, Workflow Automation & Communication Suite

---

## 1. INTEGRATION HUB ARCHITECTURE

### 1.1 Integration Philosophy

**Core Principle:** Enable the agency to connect Meridian Unison with any external service without developer intervention, using a visual, GUI-only configuration interface.

**Supported Integration Types:**

1. **Inbound Webhooks:** Receive data from external systems (Facebook Lead Ads, contact forms, Zapier, etc.)
2. **Outbound Webhooks:** Send data to external systems when events occur in Meridian
3. **API Integrations:** Two-way communication with external services (SMS providers, email services, payment gateways - already covered in Response 6-A)
4. **File-Based Imports:** Manual or scheduled imports (CSV, Excel for leads, attendance, etc.)

### 1.2 Integration Database Schema

**integrations** Table (Master Registry)

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - can be agency-wide)
- `integration_code` (unique: INT-FBADS-001, INT-SMTP-001)
- `integration_name` (e.g., "Facebook Lead Ads - Dhaka Campaign", "BulkSMSBD Gateway")
- `integration_type` (Webhook - Inbound, Webhook - Outbound, API, Email, SMS, Payment, Social Media, File Import)
- `integration_category` (Lead Capture, Communication, Payment, Marketing, Other)
- `provider` (facebook, google, zapier, custom, smtp, sms_provider, etc.)

**Status & Configuration:**
- `is_active` (boolean - enable/disable integration)
- `is_test_mode` (boolean - sandbox mode for testing)
- `configuration` (JSON - stores all settings, API keys, field mappings)
- `authentication_type` (None, API Key, OAuth, Basic Auth, Token)
- `authentication_credentials` (JSON encrypted - API keys, tokens, secrets)

**Webhook-Specific:**
- `webhook_url` (auto-generated unique URL: `https://agency.meridian.com/webhooks/inbound/{unique_token}`)
- `webhook_secret` (for signature verification)
- `webhook_events` (JSON array - which events trigger this webhook)

**Rate Limiting & Security:**
- `rate_limit_per_minute` (max requests per minute, default 60)
- `rate_limit_per_hour` (max requests per hour, default 1000)
- `ip_whitelist` (JSON array - restrict to specific IPs if needed)

**Logging:**
- `last_sync_at` (last successful data exchange)
- `last_error_at`, `last_error_message`
- `total_requests_count`, `total_success_count`, `total_error_count`

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**integration_logs** Table (Activity Audit)

**Schema:**
- `id`, `integration_id` (FK)
- `log_type` (Request Received, Response Sent, Data Processed, Error)
- `direction` (Inbound, Outbound)
- `request_payload` (JSON - full request data)
- `response_payload` (JSON - response sent)
- `processed_data` (JSON - transformed data after mapping)
- `status` (Success, Failed, Partial Success)
- `error_message` (if failed)
- `processing_time_ms` (performance tracking)
- `ip_address`, `user_agent`
- `created_entity_type` (Lead, Student, Payment, etc. - if data created)
- `created_entity_id` (ID of created record)
- `created_at`

**Indexes:**
- Index on `integration_id`, `created_at` for log queries
- Index on `status` for error monitoring

---

## 2. WEBHOOK RECEIVER SYSTEM

### 2.1 Inbound Webhook Architecture

**Purpose:** Receive data from external systems in real-time and automatically create/update records in Meridian.

**Webhook Endpoint Pattern:**
```
POST https://agency.meridian.com/webhooks/inbound/{integration_token}
```

**Security Layers:**
1. **Unique Token:** Each integration has a unique, unguessable token (32-char random string)
2. **Signature Verification:** Validates request came from legitimate source
3. **IP Whitelisting:** Optional restriction to known IPs
4. **Rate Limiting:** Prevents abuse (max 60 requests/min per integration)

### 2.2 Facebook Lead Ads Integration (Detailed Example)

**Use Case:** Automatically capture leads from Facebook Lead Ads campaigns and create Lead records in Meridian in real-time.

**Setup Workflow:**

**Page:** Settings → Integrations → Add Integration → Select "Facebook Lead Ads"

**Step 1: Basic Configuration**

**Form Fields:**
- Integration Name: Input (e.g., "Facebook Lead Ads - Dhaka Spring Campaign")
- Branch: Dropdown (Dhaka, Chittagong, All)
- Default Lead Source: Auto-set to "Facebook Lead Ads"
- Campaign Identifier: Input (optional, for tracking, e.g., "SPRING2025-DKA")

**Step 2: Facebook Connection**

**Option A: Via Facebook Business Integration (Recommended)**
- "Connect to Facebook" button
- OAuth flow:
  1. Redirects to Facebook login
  2. User authorizes Meridian app to access Lead Ads
  3. Facebook returns access token
  4. System stores encrypted token
  5. Fetches list of Facebook Pages and Lead Forms
- Select Facebook Page: Dropdown (shows pages user manages)
- Select Lead Form: Dropdown (shows active lead forms on selected page)
- Preview: Shows sample lead data from selected form

**Option B: Manual Webhook Setup (for advanced users or unsupported regions)**
- Webhook URL (Generated): Display read-only URL
  ```
  https://agency.meridian.com/webhooks/inbound/fb_abc123xyz789def456ghi
  ```
- Instructions:
  - "Copy this URL"
  - "Go to Facebook Business Manager → Lead Ads → Webhooks"
  - "Paste URL and subscribe to 'leadgen' events"
  - "Set Verify Token to: {auto-generated token, displayed}"
- Verification: "Test Webhook" button (sends test payload)

**Step 3: Field Mapping (Visual Mapper)**

**Purpose:** Map Facebook Lead Ad fields to Meridian Lead fields.

**Interface: Two-Column Drag-and-Drop Mapper**

**Left Column: Facebook Fields (Source)**
- Lists all fields from selected lead form
- Auto-detected from Facebook API or sample data
- Example fields:
  - `full_name`
  - `email`
  - `phone_number`
  - `country` (if asked in form)
  - `city`
  - `degree` (custom field in FB form)
  - `interested_program` (custom)
  - `preferred_country` (custom)

**Right Column: Meridian Fields (Destination)**
- Lists all fields in `leads` table
- Standard fields:
  - `first_name`
  - `last_name`
  - `email`
  - `phone`
  - `whatsapp_number`
  - `city`
  - `country`
  - `highest_education`
  - `interested_countries` (JSON array)
  - `interested_intake`
  - `interested_course_level`
  - Custom fields (if any created by agency)

**Mapping Interaction:**

**Simple 1:1 Mapping:**
- Drag Facebook field to Meridian field
- Or use dropdowns: For each Meridian field, select corresponding Facebook field
- Example:
  - Facebook `email` → Meridian `email`
  - Facebook `phone_number` → Meridian `phone`

**Name Splitting (Common Scenario):**
- Facebook has `full_name`: "Rahim Ahmed Khan"
- Meridian has `first_name` and `last_name` (separate fields)
- Mapping option: "Split full_name"
  - Algorithm: 
    - First word → `first_name` ("Rahim")
    - Remaining → `last_name` ("Ahmed Khan")
  - Or: First + Second → first_name, Rest → last_name
  - Configurable split logic

**Conditional Mapping:**
- Facebook field: `interested_program` (values: "USA", "UK", "Canada", "Australia")
- Meridian field: `interested_countries` (JSON array)
- Mapping: `interested_program` → `interested_countries`
  - Transformation: Wrap in array: ["USA"]
- Or: Multiple Facebook fields → Single Meridian field
  - Facebook: `country_choice_1`, `country_choice_2`, `country_choice_3`
  - Meridian: `interested_countries`
  - Mapping: Combine into array: ["USA", "UK", "Canada"]

**Default Values (for unmapped fields):**
- Meridian requires `lead_source`: Not in Facebook data
- Set default: "Facebook Lead Ads" (auto-filled)
- Meridian `branch_id`: Set to selected branch from Step 1

**Data Transformation Rules:**
- Phone formatting: Facebook may return +8801712345678, Meridian stores 01712345678
  - Transformation: "Remove country code if Bangladesh (+880)"
- Email lowercase: Force email to lowercase
- Trim whitespace: Remove leading/trailing spaces

**Validation Rules:**
- Required fields: Email OR Phone (at least one must be present)
- If missing: Log error, send alert, discard or flag for manual review

**Mapping Preview:**
- "Preview Mapping" button
- Uses sample lead from Facebook (or test data)
- Shows:
  - Facebook Data (JSON)
  - Mapped Meridian Data (JSON)
  - Highlighting: Green = mapped successfully, Red = validation error, Yellow = using default
- Allows testing before going live

**Step 4: Lead Assignment**

**Auto-Assignment Rules:**
- Assign to Pod: Dropdown
  - Default Intake Pod (from branch settings)
  - Specific Pod (select users)
  - Round Robin (distribute among selected users)
- Notification: 
  - Notify pod members: Checkbox (checked)
  - Send SMS alert: Checkbox (for high-value campaigns)

**Step 5: Auto-Responder (Optional)**

**Send Immediate Reply to Lead:**
- Enable Auto-Reply: Checkbox
- If enabled:
  - Reply Method: Email / SMS / Both
  - Email Template: Dropdown (select pre-defined template)
    - Template: "Thank you for your interest! We'll contact you within 24 hours."
  - SMS Template: Dropdown
    - Template: "Thanks for contacting {Agency}! Our counselor will call you soon."
  - Reply Delay: Immediate / 5 minutes / 30 minutes (to seem more human)

**Step 6: Testing & Activation**

**Test Integration:**
- "Send Test Lead" button
- System simulates Facebook webhook with test payload
- Shows processing in real-time:
  - Webhook received ✓
  - Data mapped ✓
  - Lead created: LD-00345 (link to view)
  - Pod assigned ✓
  - Notification sent ✓
- If errors: Shows error message with fix suggestions

**Activate:**
- Toggle: "Activate Integration" (green switch)
- Once activated:
  - Webhook is live
  - Real leads from Facebook will be captured
- Status indicator: Active (green), Inactive (gray), Error (red)

**Save Integration**

**On Save:**
1. Integration record created with all configuration
2. Webhook URL generated (if not already)
3. If Facebook OAuth: Subscription created via Facebook Graph API
4. Integration listed in Integrations dashboard
5. Activity logged: "Facebook Lead Ads integration created by {User}"

### 2.3 Webhook Request Processing (Technical Flow)

**When Webhook Endpoint Receives Request:**

```
POST /webhooks/inbound/fb_abc123xyz789def456ghi
Headers:
  X-Hub-Signature: sha256=abc123...
  Content-Type: application/json
Body:
  {
    "object": "page",
    "entry": [{
      "id": "123456789",
      "time": 1674123456,
      "changes": [{
        "value": {
          "form_id": "987654321",
          "leadgen_id": "lead_123abc",
          "created_time": 1674123456,
          "page_id": "123456789",
          "adgroup_id": "456789123"
        },
        "field": "leadgen"
      }]
    }]
  }
```

**Processing Steps:**

**Step 1: Security Validation**
- Extract `integration_token` from URL (fb_abc123xyz789def456ghi)
- Look up integration in database
- If not found: Return 404 Not Found
- If `is_active = false`: Return 403 Forbidden, log "Integration disabled"
- Verify signature (X-Hub-Signature):
  - Compute HMAC-SHA256 of request body using `webhook_secret`
  - Compare with provided signature
  - If mismatch: Return 401 Unauthorized, log "Invalid signature"
- Check rate limit:
  - Query integration_logs for this integration in last 1 minute
  - If count > `rate_limit_per_minute`: Return 429 Too Many Requests
- Check IP whitelist (if configured):
  - If request IP not in whitelist: Return 403 Forbidden

**Step 2: Parse Payload**
- Extract `leadgen_id` from payload
- Check duplicate (to prevent re-processing):
  - Query integration_logs: WHERE `integration_id` AND `request_payload` contains `leadgen_id`
  - If exists: Return 200 OK "Already processed" (idempotent)
- For Facebook: Make API call to fetch full lead data
  ```
  GET https://graph.facebook.com/v12.0/{leadgen_id}
    ?access_token={stored_access_token}
  Response:
    {
      "id": "lead_123abc",
      "created_time": "2025-01-20T10:30:00+0000",
      "field_data": [
        {"name": "full_name", "values": ["Rahim Ahmed Khan"]},
        {"name": "email", "values": ["rahim@email.com"]},
        {"name": "phone_number", "values": ["+8801712345678"]},
        {"name": "interested_program", "values": ["USA"]}
      ]
    }
  ```

**Step 3: Data Transformation (Apply Field Mapping)**
- Retrieve `configuration.field_mapping` from integration record
- For each Meridian field in mapping:
  - Find corresponding Facebook field
  - Apply transformation rules:
    - Name splitting: "Rahim Ahmed Khan" → first_name: "Rahim", last_name: "Ahmed Khan"
    - Phone formatting: "+8801712345678" → "01712345678"
    - Array wrapping: "USA" → ["USA"]
  - Apply default values for unmapped fields:
    - `lead_source` = "Facebook Lead Ads"
    - `branch_id` = configured branch
    - `source_details` = {campaign_id, ad_id, form_id} (JSON)
- Validate required fields:
  - `first_name` and `last_name`: Present ✓
  - `email` OR `phone`: Present ✓ (email: rahim@email.com)
- Build Lead data object:
  ```json
  {
    "first_name": "Rahim",
    "last_name": "Ahmed Khan",
    "email": "rahim@email.com",
    "phone": "01712345678",
    "whatsapp_number": "01712345678",
    "interested_countries": ["USA"],
    "lead_source": "Facebook Lead Ads",
    "source_details": {
      "facebook_lead_id": "lead_123abc",
      "form_id": "987654321",
      "campaign_id": "456789123"
    },
    "branch_id": 1,
    "lead_status": "New"
  }
  ```

**Step 4: Duplicate Detection**
- Check if lead already exists:
  - Query leads WHERE `email` = "rahim@email.com" OR `phone` = "01712345678"
  - If found:
    - **Option A (Default):** Skip creation, update existing lead with new source_details, log "Duplicate lead, updated existing LD-00123"
    - **Option B (Configurable):** Create new lead anyway (user preference)
    - **Option C:** Merge/append to existing lead notes

**Step 5: Create Lead**
- If not duplicate (or config allows):
  - Create lead record in `leads` table
  - `lead_code` auto-generated: LD-00345
  - All mapped fields saved
  - `created_at` = now

**Step 6: Assign Stewardship**
- Based on assignment rules:
  - If "Default Intake Pod": Query pod members, create stewardships
  - If "Round Robin": 
    - Query last assignment from this integration
    - Assign to next user in rotation
    - Create stewardship with role "Primary Curator"
  - For each steward: Create `stewardships` record

**Step 7: Trigger Workflows**
- Event: "Lead Created from Facebook Lead Ads"
- Query active workflows with this trigger
- Execute actions (covered in Section 3: Workflow Automation)
  - Example: Send auto-reply email
  - Example: Send SMS to lead
  - Example: Notify pod members

**Step 8: Send Notifications**
- If "Notify pod members" enabled:
  - Email to each pod member: "New lead assigned: Rahim Ahmed Khan from Facebook campaign"
  - In-app notification
  - If "SMS alert" enabled: SMS to primary curator

**Step 9: Auto-Responder**
- If auto-reply enabled:
  - Queue email job: Send template email to rahim@email.com
  - Queue SMS job: Send template SMS to 01712345678
  - Log in communications table

**Step 10: Logging**
- Create `integration_logs` record:
  - `integration_id` = current integration
  - `log_type` = "Data Processed"
  - `direction` = "Inbound"
  - `request_payload` = full Facebook payload (JSON)
  - `processed_data` = mapped Lead data (JSON)
  - `status` = "Success"
  - `created_entity_type` = "Lead"
  - `created_entity_id` = 345 (LD-00345)
  - `processing_time_ms` = 450ms
  - `created_at` = now
- Update integration record:
  - `last_sync_at` = now
  - `total_requests_count` += 1
  - `total_success_count` += 1

**Step 11: Return Response**
- HTTP 200 OK
- Body: `{"status": "success", "lead_id": "LD-00345", "message": "Lead created successfully"}`
- Facebook/external system receives confirmation

**Error Handling:**
- If any step fails:
  - Log error in integration_logs with `status = Failed`, `error_message`
  - Update integration: `last_error_at` = now, `last_error_message`, `total_error_count` += 1
  - Send alert to admin: "Facebook integration error: {error}"
  - Return HTTP 500 or appropriate error code (but still 200 to prevent Facebook retries if already logged)

**Performance:**
- Target: Process webhook in < 500ms
- Queue heavy tasks (email sending, SMS) as background jobs
- Return response immediately after creating lead

---

## 2.4 Generic Webhook Integration (Custom Sources)

**Use Case:** Integrate with any webhook-enabled service (Zapier, custom website forms, other CRMs, etc.)

**Setup: Settings → Integrations → Add Integration → "Custom Webhook"**

**Configuration:**

**Step 1: Basic Info**
- Integration Name: "Zapier Lead Integration"
- Entity to Create: Dropdown (Lead, Student - direct, Task, etc.)

**Step 2: Webhook URL Generation**
- System auto-generates unique URL: `https://agency.meridian.com/webhooks/inbound/custom_xyz789abc123`
- Display with copy button
- Instructions: "Configure your external system to POST data to this URL"

**Step 3: Request Format**
- Expected Content-Type: JSON (default) / Form URL-Encoded / XML
- Sample request structure: User provides or system shows template
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "01712345678",
    "country_interest": "Canada",
    "message": "I want to study MBA"
  }
  ```

**Step 4: Field Mapping (Same Visual Mapper)**
- Left: External fields (user defines or auto-detected from sample)
  - User can manually add field names: `name`, `email`, `phone`, `country_interest`, `message`
- Right: Meridian fields
- Drag to map
- Transformation options:
  - Split name: `name` → `first_name` + `last_name`
  - Text to array: `country_interest` = "Canada" → `interested_countries` = ["Canada"]
  - Default values, validations

**Step 5: Authentication (Optional)**
- Require Authentication: Checkbox
- If yes:
  - Auth Type: API Key / Basic Auth / Token
  - If API Key: 
    - Expected Header: Input (e.g., "X-API-Key")
    - Valid Key Value: Input (e.g., "secret_key_abc123")
    - Webhook will reject requests without matching key
  - If Basic Auth: Username, Password
  - If Token: Expected token value

**Step 6: Test & Activate**
- "Send Test Request" button
- User can POST test data via curl or tool
- System shows received payload, mapped data, created entity
- Activate integration

**Usage:**
- External system sends POST to webhook URL
- Meridian processes same as Facebook (security, mapping, entity creation, notifications)

---

## 2.5 Outbound Webhooks (Event Broadcasting)

**Purpose:** Send data from Meridian to external systems when specific events occur.

**Use Case:** When a student's visa is approved, send data to external CRM, accounting software, or trigger Zapier workflow.

**Setup: Settings → Integrations → Add Integration → "Outbound Webhook"**

**Configuration:**

**Step 1: Trigger Event**
- Select Event: Dropdown
  - Lead Created
  - Lead Status Changed
  - Visitor Checked In
  - Student Converted
  - Student Status Changed to "Visa Approved"
  - Invoice Paid
  - Payment Received
  - Application Submitted
  - Commission Calculated
  - Employee Joined
  - (100+ events available)

**Step 2: Destination**
- Webhook URL: Input (external system's endpoint, e.g., https://external-crm.com/webhooks/student)
- HTTP Method: POST (default) / PUT / PATCH
- Content-Type: JSON / XML / Form URL-Encoded
- Custom Headers (optional):
  - Add header: Key-Value pairs
  - Example: "Authorization: Bearer token_abc123", "X-Custom-Header: value"

**Step 3: Payload Configuration**
- Payload Template: JSON editor with variable insertion
- Variables available: All fields of triggered entity
- Example for "Student Visa Approved" event:
  ```json
  {
    "event": "student_visa_approved",
    "timestamp": "{{now}}",
    "student": {
      "id": "{{student.student_code}}",
      "name": "{{student.first_name}} {{student.last_name}}",
      "email": "{{student.email}}",
      "phone": "{{student.phone}}",
      "destination_country": "{{student.destination_country}}",
      "visa_approved_date": "{{student.status_changed_at}}",
      "counselor": "{{student.primary_counselor.name}}"
    },
    "agency": {
      "name": "{{agency.name}}",
      "branch": "{{student.branch.name}}"
    }
  }
  ```
- Variable insertion: Dropdown or autocomplete (start typing `{{` and suggestions appear)

**Step 4: Conditions (Optional)**
- Send webhook only if: Add conditions
  - Example: Only if `student.destination_country = "USA"`
  - Example: Only if `invoice.amount > 50000`
- Condition builder: Field, Operator (=, !=, >, <, contains, in), Value

**Step 5: Retry Logic**
- Retry on Failure: Checkbox (checked by default)
- Max Retries: 3 (default), configurable 0-5
- Retry Delay: Exponential backoff (1 min, 5 min, 15 min)
- Failure Action: 
  - Log and Alert Admin (default)
  - Mark Entity with Flag (e.g., flag student record "Webhook failed")

**Step 6: Test**
- "Send Test Webhook" button
- Select a sample entity (e.g., pick a student)
- System sends test payload to configured URL
- Shows response from external system
- Logs test request

**Step 7: Activate**

**When Event Occurs:**
1. System detects event (e.g., student status changed to "Visa Approved")
2. Query active outbound webhooks for this event type
3. For each webhook:
   - Check conditions (if any)
   - Build payload using template and entity data
   - Queue webhook job (background, non-blocking)
4. Worker processes job:
   - HTTP POST to configured URL with payload
   - Headers, authentication included
   - Timeout: 30 seconds
   - If success (HTTP 200-299): Log success
   - If failure: Retry based on config, log error, alert if max retries exceeded

---

## 2.6 Integration Dashboard & Monitoring

**Page:** Settings → Integrations

**List View:**

| Integration | Type | Status | Last Sync | Success Rate | Actions |
|-------------|------|--------|-----------|--------------|---------|
| Facebook Lead Ads - Dhaka | Inbound Webhook | Active ✓ | 2 min ago | 98% (245/250) | View / Edit / Logs / Deactivate |
| BulkSMSBD Gateway | SMS API | Active ✓ | 5 min ago | 100% (1230/1230) | View / Edit / Test |
| Student Visa Approved → Zapier | Outbound Webhook | Active ✓ | 1 hour ago | 95% (19/20) | View / Edit / Logs |
| Custom Website Form | Inbound Webhook | Error ⚠️ | 3 days ago | 60% (12/20) | View / Fix / Logs |

**Status Indicators:**
- Active ✓ (green): Working normally
- Error ⚠️ (red): Recent errors, needs attention
- Inactive (gray): Disabled
- Test Mode (yellow): In testing, not processing real data

**Quick Actions:**
- Test: Send test request
- View Logs: Last 100 requests
- Edit: Modify configuration
- Deactivate/Activate: Toggle
- Delete: Remove integration (confirmation)

**Integration Detail Page:**

**Summary Cards:**
- Total Requests (This Month): 1,245
- Successful: 1,220 (98%)
- Failed: 25 (2%)
- Avg Response Time: 320ms
- Last Error: 2 days ago

**Charts:**
- Request Volume: Line chart (last 30 days)
- Success/Failure Rate: Pie chart
- Response Time Trend: Line chart

**Recent Logs (Last 20):**

| Time | Type | Status | Entity Created | Processing Time | Actions |
|------|------|--------|----------------|-----------------|---------|
| 2 min ago | Inbound | Success ✓ | Lead LD-00456 | 280ms | View Details |
| 5 min ago | Inbound | Success ✓ | Lead LD-00455 | 310ms | View Details |
| 10 min ago | Inbound | Failed ✗ | - | 150ms | View Error |

**Log Detail (Click "View Details"):**
- Request timestamp
- Request payload (JSON formatted)
- Mapped data
- Validation results
- Created entity (link to Lead/Student/etc.)
- Response sent
- Processing steps with timing
- Error stack (if failed)

**Export Logs:**
- Date range selector
- Export to CSV (for analysis)

**Error Alerts:**
- If error rate > 10% in last hour: Email alert to admin
- If integration inactive > 24 hours: Weekly reminder
- Dashboard shows "Integrations Needing Attention" widget

---

## 3. WORKFLOW AUTOMATION ENGINE (THE "BETTER THAN ZAPIER")

### 3.1 Workflow Philosophy

**Purpose:** Automate repetitive tasks and business processes without code, using a visual builder.

**Capabilities:**
- Trigger workflows based on events in Meridian
- Execute multiple actions in sequence
- Conditional logic (if/then/else)
- Delays (wait X hours/days before action)
- Loops (for each item in list, do action)
- Integration with all Meridian modules (leads, students, finance, HRM, etc.)

**Comparison to Zapier:**
- Zapier: External service, costs per task, limited to integrations
- Meridian Workflows: Built-in, unlimited, deep integration with all data

### 3.2 Workflow Database Schema

**workflows** Table

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - can be agency-wide)
- `workflow_code` (WF-001, WF-002)
- `workflow_name` (e.g., "Student Onboarding Automation", "Lead Nurture Sequence", "Payment Follow-up")
- `workflow_description` (rich text - what this workflow does)
- `workflow_category` (Lead Management, Student Management, Finance, HRM, Marketing, Operations)

**Trigger Configuration:**
- `trigger_type` (Event-Based, Scheduled, Manual)
- `trigger_event` (if event-based: Lead Created, Student Converted, Invoice Overdue, etc.)
- `trigger_schedule` (if scheduled: cron expression, e.g., "0 9 * * *" = daily at 9 AM)
- `trigger_conditions` (JSON - conditions to check before running, e.g., only if lead_source = "Facebook")

**Workflow Definition:**
- `workflow_steps` (JSON array - ordered list of steps/actions)
  - Each step: {type, config, order}
- `is_active` (boolean)
- `is_template` (boolean - if this is a reusable template)

**Execution Settings:**
- `run_once_per_entity` (boolean - prevent duplicate runs on same entity)
- `max_executions_per_day` (limit, e.g., max 1000 executions/day to prevent runaway)
- `execution_mode` (Immediate, Queued - background job)

**Statistics:**
- `total_executions`, `successful_executions`, `failed_executions`
- `last_executed_at`, `last_error_at`, `last_error_message`

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**workflow_executions** Table (Execution History)

**Schema:**
- `id`, `workflow_id` (FK)
- `execution_code` (WF-001-EXE-12345)
- `trigger_entity_type` (Lead, Student, Invoice, etc.)
- `trigger_entity_id` (ID of triggering entity)
- `execution_status` (Running, Completed, Failed, Cancelled)
- `started_at`, `completed_at`, `duration_seconds`
- `steps_executed` (JSON array - each step's result)
  - Each step: {step_number, action, status, output, error}
- `error_step_number` (if failed, which step)
- `error_message`
- `created_at`

### 3.3 Workflow Builder Interface

**Page:** Settings → Automation → Workflows → "Create Workflow"

**Builder Layout: Visual Canvas (Like Zapier/n8n)**

**Left Sidebar: Components Palette**

**Triggers (Start Point):**
- 📋 Lead Created
- 📋 Lead Status Changed
- 👥 Visitor Checked In
- 🎓 Student Converted
- 🎓 Student Status Changed
- 💰 Invoice Created
- 💰 Payment Received
- 💰 Invoice Overdue
- 📄 Application Stage Changed
- 📄 Document Uploaded
- 📄 Document Approved
- ✅ Task Completed
- 👤 Employee Joined
- 🗓️ Scheduled (Time-based)
- ✋ Manual Trigger
- (50+ trigger types)

**Actions (What to Do):**
- ✉️ Send Email
- 📱 Send SMS
- 📝 Create Task
- 📝 Create Project
- 👥 Assign to Pod (Add steward)
- 🔄 Change Status
- 🔄 Change Stage (Kanban)
- 💰 Create Invoice
- 💰 Record Payment
- 📄 Create Document Request
- 📢 Post Internal Notification
- 📢 Post to Broadcast Channel
- 🎨 Apply Tag
- 🔗 Call Webhook (external)
- ⏰ Wait/Delay
- 🔀 Conditional Branch (If/Then/Else)
- 🔁 Loop (For Each)
- 🧮 Calculate Value
- 📊 Update Field
- (100+ action types)

**Center Canvas: Workflow Designer**
- Drag-and-drop interface
- Nodes connected by arrows (flow direction)
- Zoom in/out, pan
- Grid snap for alignment

**Right Sidebar: Step Configuration**
- When node selected, shows configuration form
- Context-aware fields based on step type

### 3.4 Building a Workflow (Example: Student Onboarding Automation)

**Use Case:** When a visitor converts to student, automatically:
1. Generate onboarding fee invoice
2. Create document checklist project
3. Assign stewardship pod
4. Send welcome email to student
5. Send notification to counselor
6. Add student to pre-departure preparation segment (for future campaigns)

**Step-by-Step Build:**

**Step 1: Add Trigger**
- Click "Add Trigger" on canvas
- Select "Student Converted" from palette
- Trigger node appears on canvas
- Configuration (right sidebar):
  - Trigger Event: Visitor Converted to Student ✓
  - Conditions (optional):
    - Add condition: "Only run if destination_country = USA" (checkbox with dropdown)
    - Or: "Run for all students" (default)
  - Description: "Triggers when visitor becomes student"
- Save trigger config

**Step 2: Add Action - Generate Invoice**
- Click "+" on trigger node or drag "Create Invoice" action from palette
- Invoice node appears, connected to trigger
- Configuration:
  - Invoice Type: Service Fee - Onboarding
  - Bill To: {{student}} (variable from trigger)
  - Line Items:
    - Add Item:
      - Description: "Onboarding Fee - {{student.destination_country}}"
      - Amount: Insert variable or fixed
        - Fixed: ৳ 50,000
        - Or: "Use service catalog price for 'Onboarding - {{student.destination_country}}'"
      - Quantity: 1
      - Tax: Apply VAT 15% (checkbox)
  - Payment Terms: Net 7 (Due in 7 days)
  - Auto-send Email: Checkbox (checked)
  - Assign to Pod: 
    - Option: "Same as student's pod" (auto-selects student's counselors)
    - Or: Specific users (select)
- Variable insertion: Click field, dropdown shows available variables:
  - {{student.first_name}}, {{student.last_name}}, {{student.email}}, {{student.destination_country}}, etc.
  - {{trigger_date}}, {{current_user}}, {{agency.name}}, etc.
- Save action config

**Step 3: Add Action - Create Document Checklist Project**
- Drag "Create Project" action
- Connect previous action → this action (automatic sequence)
- Configuration:
  - Project Type: Student Onboarding
  - Project Name: "Document Collection - {{student.first_name}} {{student.last_name}}"
  - Associate with: {{student}} (links project to student)
  - Apply Template: Dropdown "Document Checklist - {{student.destination_country}}"
    - If USA selected: Loads "USA Document Checklist" template with 15 tasks
  - Assign to Pod:
    - Application Manager (from student pod)
    - Primary Counselor (from student pod)
  - Due Date: Calculated field
    - "{{student.enrollment_date}} + 14 days" (complete checklist within 2 weeks)
- Save

**Step 4: Add Action - Assign Stewardship Pod**
- Drag "Assign to Pod" action
- Configuration:
  - Entity: {{student}} (already in student context)
  - Add Stewards:
    - User: Select from dropdown or variable
      - Option 1: Select specific user (e.g., "Sadia Islam - Application Manager")
      - Option 2: "Use role": Application Manager (system finds user with this role in student's branch)
    - Role: "Application Manager"
    - Add another:
      - User: Finance Manager (role-based)
      - Role: "Finance Contact"
  - Notify New Stewards: Checkbox (checked)
- Save

**Step 5: Add Action - Send Welcome Email**
- Drag "Send Email" action
- Configuration:
  - Send To: 
    - {{student.email}}
    - Or multiple: {{student.email}}, {{student.emergency_contact_email}}
  - From: {{agency.email}} or specific (e.g., "welcome@agency.com")
  - Subject: "Welcome to {{agency.name}} - Your Study Abroad Journey Begins!"
  - Email Template: Dropdown (select pre-designed template)
    - Template: "Student Welcome Email"
    - Preview button (shows rendered template with sample data)
  - Or: Custom Email (rich text editor)
    - Insert variables: {{student.first_name}}, {{student.student_code}}, {{agency.name}}
    - Insert buttons: "View Student Portal" (auto-generates link)
  - Attachments:
    - Option: "Attach invoice generated in step 2" (reference previous step)
    - Upload static files: "Student Handbook.pdf", "Welcome Guide.pdf"
  - Send Time: Immediate (default) / Delay (wait X hours)
- Save

**Step 6: Add Action - Send SMS to Student**
- Drag "Send SMS" action
- Configuration:
  - Send To: {{student.phone}} or {{student.whatsapp_number}}
  - SMS Template: Dropdown
    - Template: "Welcome SMS"
    - Preview: "Hi {{student.first_name}}, welcome to {{agency.name}}! Your student code is {{student.student_code}}. Portal: {{portal_link}}"
  - Or: Custom message (160 chars max per SMS, shows character count)
  - Send Time: Immediate
- Save

**Step 7: Add Action - Notify Counselor**
- Drag "Post Internal Notification" action
- Configuration:
  - Notify: 
    - {{student.primary_counselor}} (variable from student's pod)
    - Or: All student pod members
  - Notification Type: In-App / Email / Both
  - Message: "New student enrolled: {{student.first_name}} {{student.last_name}} ({{student.student_code}}). Onboarding tasks assigned."
  - Link To: {{student}} (clicking notification opens student detail)
  - Priority: Normal / High
- Save

**Step 8: Add Action - Add to Segment**
- Drag "Add to Segment" action (for future marketing campaigns)
- Configuration:
  - Segment: Dropdown "Pre-Departure Preparation - {{student.destination_country}}"
    - Segments are groups for email/SMS campaigns (covered in Section 4)
  - Entity: {{student}}
- Save

**Step 9: Conditional Logic (Optional Advanced)**
- If want to add different actions based on conditions:
  - Drag "Conditional Branch" action after a step
  - Configuration:
    - Condition: {{student.destination_country}} = "USA"
    - If True: Connect to "Send USA-specific resources email"
    - If False: Connect to "Send general resources email"
  - Creates branching flow (visual fork in canvas)

**Step 10: Review & Test**
- Canvas now shows complete flow:
  ```
  [Trigger: Student Converted]
          ↓
  [Create Invoice]
          ↓
  [Create Document Project]
          ↓
  [Assign Pod]
          ↓
  [Send Welcome Email]
          ↓
  [Send SMS]
          ↓
  [Notify Counselor]
          ↓
  [Add to Segment]
  ```
- Click "Test Workflow" button
  - Select a test student (recently converted) or use sample data
  - Click "Run Test"
  - System simulates workflow execution (dry run mode, no actual emails sent but shows "would send")
  - Shows step-by-step results:
    - Step 1: Invoice created ✓ (INV-TEST-001)
    - Step 2: Project created ✓ (PRJ-TEST-001)
    - Step 3: Pod assigned ✓ (2 stewards added)
    - Step 4: Email would be sent to rahim@email.com ✓
    - Step 5: SMS would be sent to 01712345678 ✓
    - Step 6: Notification posted ✓
    - Step 7: Added to segment "Pre-Departure - USA" ✓
  - If errors: Shows which step failed and why
  - Fix errors, re-test

**Step 11: Save & Activate**
- Workflow Name: "Student Onboarding Automation"
- Description: "Automates onboarding tasks when visitor converts to student"
- Category: Student Management
- Active: Toggle ON
- Save Workflow

**On Save:**
- Workflow stored in database with all steps (JSON)
- Status: Active
- Workflow ID: WF-001
- Listed in workflows dashboard

**When Trigger Fires (Real Scenario):**
- Counselor converts visitor to student
- System detects "Student Converted" event
- Queries active workflows with this trigger
- Finds WF-001
- Checks conditions: Passes (or runs for all)
- Queues workflow execution (background job to prevent blocking)
- Worker processes workflow:
  - Step 1: Creates invoice → Success
  - Step 2: Creates project → Success
  - Step 3: Assigns pod → Success
  - Step 4: Sends email → Queued (email job)
  - Step 5: Sends SMS → Queued (SMS job)
  - Step 6: Posts notification → Success
  - Step 7: Adds to segment → Success
- Total time: < 2 seconds
- Execution logged in `workflow_executions`
- If any step fails: Error logged, admin alerted, execution stops (or continues based on config)

---

### 3.5 Pre-Built Workflow Templates

**To accelerate adoption, Meridian includes ready-made templates:**

**Templates Library: Settings → Automation → Templates**

**Template 1: Lead Nurture Sequence**
- Trigger: Lead Created from any source
- Actions:
  1. Send immediate auto-reply email ("Thanks for contacting us")
  2. Wait 1 day
  3. Send follow-up email ("Did you receive our information?")
  4. Wait 3 days
  5. If lead status still "New": Send SMS reminder
  6. Wait 7 days
  7. If no response: Change status to "Needs Follow-up" and notify tele-counselor

**Template 2: Appointment Reminder**
- Trigger: Appointment Scheduled (Visitor created)
- Actions:
  1. Wait until 24 hours before appointment
  2. Send email reminder to visitor
  3. Send SMS reminder
  4. Wait until 1 hour before appointment
  5. Send final SMS: "Your appointment is in 1 hour"

**Template 3: Invoice Overdue Follow-up**
- Trigger: Invoice Overdue (scheduled workflow runs daily)
- Conditions: Invoice due_date < today AND amount_due > 0
- Actions:
  1. If overdue by 1 day: Send polite reminder email
  2. If overdue by 7 days: Send urgent email + SMS + add Branch Manager to invoice stewardship
  3. If overdue by 15 days: Mark invoice as "Critical Overdue", create task for Finance Manager

**Template 4: Visa Approval Celebration**
- Trigger: Student Status changed to "Visa Approved"
- Actions:
  1. Send congratulations email to student with confetti animation
  2. Post celebratory message to #wins internal channel
  3. Send notification to entire pod
  4. Create task for Finance team: "Claim commission from {{student.university}}"
  5. Add student to "Pre-Departure Briefing" segment
  6. Trigger outbound webhook to external CRM (if configured)

**Template 5: Employee Onboarding (HR)**
- Trigger: Employee Created
- Actions:
  1. Create onboarding project with checklist
  2. Assign IT team to setup tasks
  3. Send welcome email to new employee
  4. Notify HR Manager and Reporting Manager
  5. Wait until 1 day before joining
  6. Send "First Day" reminder email with instructions

**Using Templates:**
- Click "Use Template" on any template
- System creates a copy (can customize before activating)
- Edit as needed (change emails, timings, etc.)
- Activate

---

### 3.6 Workflow Management

**Workflows List Page:**

| Workflow | Trigger | Status | Executions (This Month) | Success Rate | Actions |
|----------|---------|--------|-------------------------|--------------|---------|
| Student Onboarding Automation | Student Converted | Active ✓ | 45 | 100% | View / Edit / Logs / Deactivate |
| Lead Nurture Sequence | Lead Created | Active ✓ | 1,234 | 98% | View / Edit / Logs |
| Invoice Overdue Follow-up | Scheduled Daily | Active ✓ | 876 | 95% | View / Edit / Logs |
| Appointment Reminder | Appointment Scheduled | Inactive | 0 | - | View / Edit / Activate |

**Workflow Detail Page:**

**Summary:**
- Workflow Name, Description
- Trigger type and configuration
- Total Executions: 1,234
- Success Rate: 98%
- Avg Execution Time: 1.2 seconds
- Last Executed: 5 minutes ago

**Visual Flow Display:**
- Read-only view of workflow canvas
- Shows all steps connected

**Recent Executions (Last 20):**

| Time | Triggered By | Entity | Status | Duration | Actions |
|------|--------------|--------|--------|----------|---------|
| 5 min ago | Student Converted | Student STD-DKA-2025-0089 | Completed ✓ | 1.1s | View Log |
| 15 min ago | Student Converted | Student STD-DKA-2025-0088 | Completed ✓ | 1.3s | View Log |
| 1 hour ago | Student Converted | Student STD-DKA-2025-0087 | Failed ✗ | 0.8s | View Error |

**Execution Log Detail:**
- Execution ID: WF-001-EXE-12345
- Triggered at: 20 Jan 2025, 10:30:45
- Entity: Student STD-DKA-2025-0089 (link)
- Steps executed:
  - Step 1 - Create Invoice: ✓ Success (0.3s) - Created INV-DKA-2025-00234
  - Step 2 - Create Project: ✓ Success (0.2s) - Created PRJ-2025-045
  - Step 3 - Assign Pod: ✓ Success (0.1s) - Added 2 stewards
  - Step 4 - Send Email: ✓ Success (0.3s) - Email queued to rahim@email.com
  - Step 5 - Send SMS: ✓ Success (0.2s) - SMS queued to 01712345678
  - Step 6 - Notify Counselor: ✓ Success (0.1s) - Notification posted
  - Step 7 - Add to Segment: ✓ Success (0.1s) - Added to segment ID 5
- Total Duration: 1.3s
- Status: Completed Successfully

**Error Log (if failed):**
- Step Failed: Step 4 - Send Email
- Error: SMTP connection timeout
- Error Details: Could not connect to smtp.gmail.com:587
- Action Taken: Workflow stopped, admin alerted
- Retry: Manual retry button available

**Analytics:**
- Chart: Executions over time (last 30 days)
- Chart: Success vs. Failure rate
- Most common errors

## Communication Suite, Configuration & System Management

---

## 4. BROADCAST & COMMUNICATION SUITE

### 4.1 Communication Suite Overview

**Purpose:** Eliminate dependence on Mailchimp, SendGrid, Twilio, etc. by providing built-in email and SMS campaign management.

**Capabilities:**
- Email campaigns with drag-and-drop builder
- SMS campaigns with template management
- Smart segmentation (dynamic recipient lists)
- Campaign scheduling and automation
- Analytics (open rates, click rates, conversions)
- Internal communication channels (team chat alternative)

### 4.2 Email Campaign System

**campaigns** Table

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - can be agency-wide)
- `campaign_code` (CAMP-EMAIL-001, CAMP-SMS-001)
- `campaign_name` (e.g., "Fall 2025 Intake Promotion", "Payment Reminder - January")
- `campaign_type` (Email, SMS, Combined)
- `campaign_category` (Marketing, Transactional, Announcement, Reminder)

**Target Audience:**
- `recipient_type` (Students, Alumni, Leads, Employees, Custom Segment)
- `segment_id` (nullable FK to segments table)
- `recipient_count` (calculated - how many will receive)
- `manual_recipients` (JSON array - if manually selected specific contacts)

**Email Configuration:**
- `subject_line` (email subject)
- `preview_text` (email preheader)
- `from_name` (e.g., "Meridian Consultancy" or "Sadia Islam")
- `from_email` (e.g., "info@agency.com" or user's email)
- `reply_to_email` (where replies go)
- `email_template_id` (nullable FK to templates)
- `email_content` (HTML content)

**SMS Configuration:**
- `sms_content` (plain text, max 160 chars per segment)
- `sms_sender_id` (sender name shown on SMS, e.g., "MERIDIAN")
- `character_count`, `sms_segments` (calculated - how many SMS parts)

**Scheduling:**
- `send_type` (Immediate, Scheduled, Drip - automated sequence)
- `scheduled_send_at` (datetime if scheduled)
- `timezone` (for scheduled sends)

**Status & Tracking:**
- `campaign_status` (Draft, Scheduled, Sending, Sent, Paused, Cancelled, Failed)
- `sending_started_at`, `sending_completed_at`
- `total_sent`, `total_delivered`, `total_failed`
- `total_opened` (email only), `total_clicked` (email only)
- `total_bounced`, `total_unsubscribed`

**Analytics:**
- `open_rate` (percentage), `click_rate`, `conversion_rate`
- `revenue_generated` (if campaign tracked conversions)

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**campaign_recipients** Table (Who Received)

**Schema:**
- `id`, `campaign_id` (FK)
- `recipient_type` (Student, Lead, Alumni, Employee)
- `recipient_id` (ID of entity)
- `recipient_email` or `recipient_phone` (denormalized for snapshot)
- `sent_at`, `delivered_at`, `opened_at`, `clicked_at`, `bounced_at`, `unsubscribed_at`
- `status` (Pending, Sent, Delivered, Opened, Clicked, Bounced, Failed, Unsubscribed)
- `bounce_reason`, `error_message` (if failed)
- `unique_open_count`, `unique_click_count` (tracks multiple opens/clicks)
- `created_at`

**Indexes:**
- Composite on (`campaign_id`, `recipient_id`, `recipient_type`)
- Index on `status` for analytics
- Index on `opened_at`, `clicked_at` for reports

### 4.3 Segmentation System

**Purpose:** Create dynamic, auto-updating lists of recipients based on criteria.

**segments** Table

**Schema:**
- `id`, `agency_id`, `segment_name` (e.g., "USA Applicants - Fall 2025", "Payment Overdue Students")
- `segment_type` (Static - manual selection, Dynamic - criteria-based, Smart - ML-based future)
- `segment_category` (Students, Leads, Alumni, Employees, Mixed)
- `description` (rich text)

**Segment Criteria (for Dynamic Segments):**
- `criteria_rules` (JSON - filter conditions)
  - Example for "USA Applicants - Fall 2025":
    ```json
    {
      "entity_type": "Student",
      "conditions": [
        {"field": "destination_country", "operator": "equals", "value": "USA"},
        {"field": "intake", "operator": "equals", "value": "Fall 2025"},
        {"field": "student_status", "operator": "in", "value": ["Active", "Application in Progress"]}
      ],
      "logic": "AND"
    }
    ```
  - Supports complex logic: AND/OR groups, nested conditions

**Static Segment:**
- `member_count` (for static segments, manually updated)
- Members stored in separate table

**Auto-Update:**
- `auto_update` (boolean - for dynamic segments, recalculate on each use)
- `last_calculated_at`, `cached_member_count`

**Metadata:**
- `is_active`, `created_by_user_id`, `created_at`, `updated_at`

**segment_members** Table (for Static Segments)

**Schema:**
- `id`, `segment_id` (FK)
- `member_type` (Student, Lead, Alumni, Employee)
- `member_id` (entity ID)
- `added_at`, `added_by_user_id`
- `removed_at` (nullable - if removed from segment)

### 4.4 Creating an Email Campaign

**Page:** Marketing → Campaigns → "Create Email Campaign"

**Step 1: Campaign Basics**

**Form:**
- Campaign Name: Input (internal name, e.g., "Fall 2025 Intake Promotion - USA")
- Campaign Category: Dropdown (Marketing, Transactional, Announcement)
- Description: Text area (internal notes)

**Step 2: Select Recipients**

**Audience Builder:**

**Option A: Select Segment (Recommended)**
- Use Existing Segment: Dropdown
  - Shows all active segments
  - Preview: "USA Applicants - Fall 2025 (348 members)"
  - Click to select
- Or: Create New Segment (inline)
  - Opens segment builder (covered in 4.5)

**Option B: Build Custom Audience (Ad-hoc)**
- Entity Type: Dropdown (Students, Leads, Alumni)
- Add Filters:
  - Filter builder (similar to list filters throughout app)
  - Example filters for Students:
    - Destination Country: Multi-select (USA, UK, Canada)
    - Intake: Fall 2025
    - Student Status: Active, Application in Progress
    - Branch: Dhaka
    - Enrollment Date: Last 30 days
  - Logic: AND/OR toggle
- Preview Count: Live updating "348 students match these criteria"
- Save as Segment: Checkbox (save for future use)

**Option C: Manual Selection**
- Select Individuals: Search and select specific students/leads
- Upload CSV: Upload list of email addresses
- Use case: One-off campaign to specific people

**Recipient Preview:**
- Shows first 10 recipients with names, emails
- "View All Recipients" button (paginated list)
- Export recipient list (CSV)

**Step 3: Email Design**

**From Details:**
- From Name: Input (defaults to agency name, can personalize: "{{user.first_name}} from {{agency.name}}")
- From Email: Dropdown (verified sending emails: info@agency.com, admissions@agency.com)
  - Note: Must verify email domain first (SPF/DKIM setup instructions provided)
- Reply-To Email: Input (defaults to from email)

**Subject Line:**
- Input field (max 100 chars recommended)
- Insert Variables: Dropdown button
  - {{recipient.first_name}}, {{recipient.last_name}}, {{recipient.destination_country}}, etc.
  - Example: "{{recipient.first_name}}, your USA study dream starts here!"
- Preview: Shows sample with variables replaced
- Emoji Picker: Add emojis to subject (optional)
- Character count indicator

**Preview Text (Preheader):**
- Input (text shown in inbox preview, 100 chars)
- Example: "Apply now for Fall 2025 intake. Scholarships available!"

**Email Content Builder:**

**Option A: Use Template**
- Select Template: Dropdown (pre-designed email templates)
  - Templates:
    - "Promotional - Fall Intake"
    - "Reminder - Payment Due"
    - "Announcement - New Services"
    - "Welcome - New Student"
  - Preview thumbnail
- On select: Template loads in editor (customizable)

**Option B: Drag-and-Drop Builder**
- Visual email builder (like Mailchimp, Beefree)
- Left Palette: Content Blocks
  - Text Block
  - Image Block
  - Button (CTA)
  - Divider
  - Spacer
  - Video Embed
  - Social Media Icons
  - Footer (Unsubscribe link, Address)
- Drag blocks into canvas
- Each block configurable:
  - Text: Rich text editor, font, size, color, alignment
  - Image: Upload, alt text, link, alignment
  - Button: Text, link, background color, border, alignment
  - Styling: Padding, margin, background color per block

**Option C: HTML Editor (Advanced)**
- Code editor for full HTML control
- Syntax highlighting
- Preview pane (split view)

**Variable Insertion in Content:**
- Place cursor in text, click "Insert Variable"
- Dropdown: {{recipient.first_name}}, {{recipient.destination_country}}, {{agency.name}}, {{portal_link}}, etc.
- Example usage: "Hi {{recipient.first_name}}, ready to study in {{recipient.destination_country}}?"

**Dynamic Content Blocks (Advanced):**
- Show different content based on recipient data
- Example: If recipient.destination_country = "USA" → Show USA-specific content
- If recipient.destination_country = "UK" → Show UK-specific content
- Block-level conditional logic

**Unsubscribe Link (Mandatory):**
- Auto-inserted in footer (required for compliance)
- Link: {{unsubscribe_link}}
- Text: "Unsubscribe from these emails"

**Preview Email:**
- "Send Test Email" button
  - Enter email address (own email)
  - System sends real email using actual SMTP
  - Check inbox, verify rendering, links, variables
- "Preview for Different Recipients" button
  - Select sample recipients from list
  - Shows how email looks with their data

**Mobile Preview:**
- Toggle: Desktop / Mobile view
- Responsive design preview

**Step 4: Scheduling & Send Options**

**Send Timing:**
- Send Immediately: Radio (as soon as campaign created)
- Schedule for Later: Radio
  - Date Picker: Select date
  - Time Picker: Select time
  - Timezone: Dropdown (agency timezone default)
  - Schedule button

**Send Optimization (Optional):**
- Send Time Optimization: Checkbox
  - "Send at the best time for each recipient" (based on past open history - advanced feature, can skip for MVP)
- Throttle Sending: Checkbox
  - Max emails per hour: Input (to avoid triggering spam filters, e.g., 500/hour)
  - Useful for large campaigns (10,000+ recipients)

**Tracking:**
- Track Opens: Checkbox (checked - inserts tracking pixel)
- Track Clicks: Checkbox (checked - wraps links with tracking redirects)
- Conversion Tracking: Checkbox
  - Conversion Goal: Dropdown (Lead Created, Student Enrolled, Payment Made, Portal Login)
  - Tracks if recipient takes action after clicking email

**Step 5: Review & Send**

**Campaign Summary:**
- Campaign Name: Fall 2025 Intake Promotion - USA
- Recipients: 348 students
- Segment: USA Applicants - Fall 2025
- Subject: "{{recipient.first_name}}, your USA study dream starts here!"
- Send Type: Scheduled for 25 Jan 2025, 10:00 AM BDT
- Tracking: Opens ✓, Clicks ✓, Conversions ✓

**Preview Checklist:**
- ✓ Subject line set
- ✓ From email verified
- ✓ Email content complete
- ✓ Unsubscribe link present
- ✓ Test email sent and verified
- ✓ Recipients confirmed (348)

**Actions:**
- Save as Draft (can edit later)
- Schedule Campaign (if scheduled send)
- Send Now (if immediate)

**Confirmation Modal:**
- "You're about to send this campaign to 348 recipients. This cannot be undone. Continue?"
- Buttons: Cancel, Confirm Send

**On Send/Schedule:**
1. Campaign status = Sending (if immediate) or Scheduled
2. If immediate:
   - Background job queued
   - Processes recipients in batches (100 at a time)
   - For each recipient:
     - Renders email with personalized variables
     - Sends via configured SMTP
     - Tracks delivery status
     - Logs in campaign_recipients
   - Updates campaign statistics in real-time
3. If scheduled:
   - Cron job at scheduled time triggers send process above
4. User redirected to campaign detail page
5. Success message: "Campaign scheduled for 25 Jan, 10:00 AM" or "Campaign sending started!"

### 4.5 Segment Builder (Detailed)

**Page:** Marketing → Segments → "Create Segment"

**Segment Builder Interface:**

**Step 1: Basic Info**
- Segment Name: Input (e.g., "High-Value Leads - UK")
- Description: Text area
- Segment Type: Static / Dynamic
  - Static: Manually add/remove members
  - Dynamic: Auto-updates based on criteria

**Step 2: Criteria (for Dynamic Segments)**

**Visual Query Builder:**

**Entity Selection:**
- Base Entity: Dropdown (Students, Leads, Alumni, Employees)

**Condition Builder:**
- Add Condition: Button
- Each condition has:
  - Field: Dropdown (all fields of selected entity)
    - For Students: destination_country, intake, student_status, enrollment_date, total_paid, etc.
  - Operator: Dropdown (context-aware based on field type)
    - Text fields: equals, not equals, contains, starts with, ends with, is empty, is not empty
    - Number fields: equals, not equals, >, <, >=, <=, between
    - Date fields: equals, before, after, between, is in last X days, is in next X days
    - Array fields (JSON): contains, not contains
    - Boolean: is true, is false
  - Value: Input (context-aware)
    - Text input for text fields
    - Number input for numbers
    - Date picker for dates
    - Dropdown for predefined options (e.g., country dropdown)
    - Checkbox for boolean
  - Remove Condition: Button (X icon)

**Example Conditions:**
- destination_country equals "UK"
- intake equals "Fall 2025"
- student_status is in ["Active", "Application in Progress"]
- enrollment_date is in last 30 days
- total_paid < 50000

**Condition Groups:**
- Add Condition Group: Button (for complex AND/OR logic)
- Visual grouping with indentation
- Logic operator per group: AND / OR toggle
- Example:
  ```
  (destination_country = "UK" AND intake = "Fall 2025")
  OR
  (destination_country = "USA" AND intake = "Spring 2025")
  ```

**Live Preview:**
- As conditions added, "Matching Records: 348" updates in real-time
- "Preview Members" button: Shows first 20 matching entities

**Step 3: Save Segment**
- Auto-Update: Checkbox (for dynamic segments)
  - If checked: Segment recalculated every time used in campaign
  - If unchecked: Snapshot taken now, static thereafter
- Save button

**On Save:**
- Segment created
- If dynamic + auto-update: Criteria saved, count calculated on-demand
- If static or snapshot: Members cached in segment_members table
- Listed in segments library

**Using Segment in Campaign:**
- When creating campaign, select this segment
- System runs query (if dynamic) or fetches members (if static)
- Recipients populated

**Pre-Built Segments (Seeded):**
- All Active Students
- Students Enrolled This Month
- Payment Overdue Students (total_due > 0 AND invoice overdue)
- Leads Not Contacted (lead_status = "New" AND created > 7 days ago)
- Alumni (student_status = "Alumni")
- High-Value Students (total_paid > 1,00,000)

### 4.6 SMS Campaign System

**Similar to Email Campaigns, with SMS-specific features:**

**Page:** Marketing → Campaigns → "Create SMS Campaign"

**Step 1-2: Same as Email (Name, Recipients)**

**Step 3: SMS Content**

**SMS Composer:**
- Message: Text area (plain text only)
- Character Counter: Live count (160 chars per SMS segment)
  - 1 segment: 160 chars
  - 2 segments: 306 chars (overhead for concatenation)
  - Shows: "Your message will be sent as 2 SMS (costs 2 credits per recipient)"
- Variable Insertion: Same as email
  - {{recipient.first_name}}, {{recipient.phone}}, {{agency.name}}, etc.
  - Example: "Hi {{recipient.first_name}}, your payment of ৳{{invoice.amount_due}} is due on {{invoice.due_date}}. Pay now: {{payment_link}}"
- Link Shortening: Auto-shortens long URLs to save characters
  - Original: https://agency.meridian.com/portal/invoices/INV-00123
  - Shortened: https://mrdn.co/p/abc123 (trackable)

**Sender ID:**
- Sender Name: Input (6-11 alpha chars, e.g., "MERIDIAN")
  - Note: Requires registration with SMS provider (instructions provided)
- Or: Sender Number: Dropdown (if using long code/short code)

**Preview SMS:**
- Shows how SMS will appear on phone screen
- Test SMS: Send to own number

**Step 4: Scheduling**
- Same as email (Immediate, Scheduled)
- Throttling: Max SMS per minute (to avoid telecom blocks)

**Step 5: Review & Send**
- Recipients: 348
- Message: "Hi {{recipient.first_name}}, apply for Fall 2025..."
- SMS Segments: 1 per recipient
- Total SMS to Send: 348
- Estimated Cost: ৳ 1,740 (if ৳5 per SMS - calculated from SMS provider pricing in settings)
- Send Now / Schedule

**On Send:**
- Similar to email
- Queues SMS jobs
- Sends via configured SMS provider (BulkSMSBD, etc.)
- Tracks delivery status (delivered, failed, bounced)
- Updates campaign analytics

### 4.7 Campaign Analytics Dashboard

**Page:** Marketing → Campaigns → {Campaign} → Analytics

**Summary Cards:**
- Total Sent: 348
- Delivered: 345 (99.1%)
- Opened: 178 (51.6%) - Email only
- Clicked: 45 (13.0%) - Email only
- Bounced: 3 (0.9%)
- Unsubscribed: 2 (0.6%)
- Conversions: 8 (2.3%) - If tracking enabled

**Charts:**

**1. Delivery Funnel:**
- Visual funnel chart:
  - Sent: 348
  - Delivered: 345
  - Opened: 178
  - Clicked: 45
  - Converted: 8

**2. Opens Over Time:**
- Line chart showing opens by hour/day after send
- Shows peak open times (helps optimize future send times)

**3. Click Heatmap:**
- Email rendered with click overlay
- Each link shows: Click count, Click rate
- Identifies most engaging content

**4. Geographic Distribution (if tracking):**
- Map showing where recipients opened (by IP geolocation)
- Bangladesh: 320 opens, India: 5, USA: 2

**5. Device Breakdown:**
- Pie chart: Desktop 45%, Mobile 50%, Tablet 5%
- Helps optimize design for device

**Recipient Details Table:**

| Recipient | Email/Phone | Sent | Delivered | Opened | Clicked | Converted | Actions |
|-----------|-------------|------|-----------|--------|---------|-----------|---------|
| Rahim Ahmed | rahim@email.com | ✓ | ✓ | ✓ (2 times) | ✓ (1 link) | ✓ | View Activity |
| Sadia Islam | sadia@email.com | ✓ | ✓ | ✗ | ✗ | ✗ | Resend |
| Fahim Khan | fahim@email.com | ✓ | Bounced | - | - | ✗ | Update Email |

**Filters:**
- Status: All, Opened, Clicked, Bounced, Unsubscribed
- Export: CSV with all recipient-level data

**Individual Recipient Activity:**
- Click "View Activity" on recipient
- Timeline:
  - Email sent: 25 Jan, 10:05 AM
  - Email delivered: 25 Jan, 10:06 AM
  - Email opened: 25 Jan, 11:30 AM (Device: iPhone, Location: Dhaka)
  - Email opened again: 25 Jan, 3:45 PM
  - Link clicked: "Apply Now" button, 25 Jan, 3:46 PM
  - Conversion: Student enrolled, 26 Jan, 10:00 AM (if tracked)

**Export Analytics:**
- Download full report (PDF/Excel)
- Includes all metrics, charts, recipient list

**A/B Testing (Future Enhancement - Optional for MVP):**
- Create variant campaigns (different subject lines, content)
- System sends to split audiences
- Tracks which variant performs better
- Auto-sends winning variant to remaining audience

### 4.8 Email/SMS Templates Library

**Purpose:** Reusable templates for common communications.

**templates** Table

**Schema:**
- `id`, `agency_id`, `template_name`, `template_type` (Email, SMS)
- `template_category` (Marketing, Transactional, Reminder, Welcome, Notification)
- `subject_line` (email only), `content` (HTML for email, plain text for SMS)
- `variables_used` (JSON array - which variables this template uses)
- `preview_image_path` (screenshot of template for email)
- `is_active`, `created_by_user_id`, `created_at`, `updated_at`

**Template Management Page:** Marketing → Templates

**Pre-Built Templates (Seeded):**

**Email Templates:**
1. **Welcome - New Student**
   - Subject: "Welcome to {{agency.name}}, {{recipient.first_name}}!"
   - Content: Welcome message, next steps, portal login, contact info
2. **Reminder - Payment Due**
   - Subject: "Payment Reminder: Invoice {{invoice.invoice_number}} Due in 3 Days"
   - Content: Invoice details, payment link, payment methods
3. **Promotional - Fall Intake**
   - Subject: "Apply Now for Fall 2025 - Limited Seats!"
   - Content: Promotional design, CTA buttons, benefits, testimonials
4. **Announcement - New Service**
   - Subject: "Exciting News: We Now Offer {{service.name}}!"
   - Content: Service details, benefits, book appointment CTA
5. **Follow-Up - Lead Nurture**
   - Subject: "Still Interested in Studying Abroad, {{recipient.first_name}}?"
   - Content: Gentle follow-up, resources, contact CTA

**SMS Templates:**
1. **Welcome SMS:** "Hi {{recipient.first_name}}, welcome to {{agency.name}}! Your student code: {{student.student_code}}. Portal: {{portal_link}}"
2. **Payment Reminder:** "Payment due: ৳{{invoice.amount_due}} by {{invoice.due_date}}. Pay: {{payment_link}}"
3. **Appointment Reminder:** "Reminder: Your appointment is tomorrow at {{appointment.time}}. Location: {{branch.address}}"
4. **Visa Approved:** "Congratulations {{recipient.first_name}}! Your visa is APPROVED! 🎉 Next steps: {{portal_link}}"

**Creating Custom Template:**
- Click "Create Template"
- Template Name, Category, Type (Email/SMS)
- Design (email builder or text editor for SMS)
- Insert variables
- Save
- Template available in campaigns

### 4.9 Unsubscribe Management

**Purpose:** Allow recipients to opt-out of marketing emails (legal requirement).

**unsubscribes** Table

**Schema:**
- `id`, `agency_id`, `email` or `phone`, `unsubscribe_type` (Email, SMS, All)
- `entity_type` (Student, Lead, Alumni), `entity_id` (if known)
- `unsubscribed_at`, `unsubscribe_reason` (optional - from form)
- `ip_address` (of unsubscribe action)

**Unsubscribe Flow:**
- Every campaign email includes {{unsubscribe_link}}
- Link format: `https://agency.meridian.com/unsubscribe/{encrypted_token}`
- User clicks link → Lands on unsubscribe page
- Unsubscribe Page:
  - "You're about to unsubscribe {{email}} from {{agency.name}} emails."
  - Reason (optional): Dropdown (Too many emails, Not relevant, Other)
  - Checkbox: "Unsubscribe from all emails" or "Unsubscribe from marketing only (still receive transactional)"
  - "Confirm Unsubscribe" button
- On confirm:
  - Unsubscribe record created
  - Email added to global unsubscribe list
  - Confirmation: "You've been unsubscribed. You won't receive marketing emails."
- Future campaigns: System checks unsubscribe list before sending, skips unsubscribed emails

**Transactional Emails (Exempt from Unsubscribe):**
- Certain emails cannot be opted out (legal/operational):
  - Invoice notifications
  - Payment receipts
  - Appointment confirmations
  - Password reset emails
  - System alerts
- These bypass unsubscribe list

**Re-subscribe Option:**
- Unsubscribed users can re-subscribe via portal settings
- Or: Send email to support requesting re-subscription

**Unsubscribe Report:**
- Marketing → Reports → Unsubscribes
- Lists all unsubscribed contacts
- Filter by date, reason
- Insights: Spike in unsubscribes after specific campaign (helps identify problematic content)

---

## 5. INTERNAL COMMUNICATION CHANNELS

### 5.1 Internal Channels Overview

**Purpose:** Replace Slack/WhatsApp for internal team communication within Meridian.

**Benefits:**
- Keep communication context-aware (linked to students, leads, etc.)
- Searchable, archivable
- No need for external chat apps
- Integrated with notifications

**channels** Table

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - agency-wide or branch-specific)
- `channel_name` (e.g., "#general", "#dhaka-branch", "#wins", "#urgent")
- `channel_type` (Public - all can see, Private - invite only, Direct Message)
- `channel_description` (purpose of channel)
- `created_by_user_id`, `is_archived`
- `created_at`, `updated_at`

**channel_members** Table

**Schema:**
- `id`, `channel_id` (FK), `user_id` (FK)
- `role` (Admin, Member)
- `joined_at`, `last_read_at` (for unread count)
- `muted` (boolean - user can mute notifications from channel)

**channel_messages** Table

**Schema:**
- `id`, `channel_id` (FK), `user_id` (FK - sender)
- `message_content` (text, supports markdown)
- `parent_message_id` (nullable - for threaded replies)
- `mentions` (JSON array - user IDs mentioned with @)
- `attachments` (JSON array - file paths)
- `is_edited`, `edited_at`
- `is_deleted`, `deleted_at`
- `created_at`

### 5.2 Channel Interface

**Access:** Main Navigation → Channels (or icon in top bar)

**Channel Sidebar (Left):**

**Channel List:**
- **Public Channels:**
  - # general (unread: 5 - badge)
  - # dhaka-branch
  - # wins 🎉
  - # urgent
  - # marketing-team
  - # counselors
- **Private Channels:**
  - 🔒 management
  - 🔒 hr-confidential
- **Direct Messages:**
  - Sadia Islam (online - green dot)
  - Fahim Ahmed (away - yellow dot)
  - Rahim Khan (offline - gray dot)

**Actions:**
- "+" button to create new channel or start DM
- Search channels

**Main Chat Area (Center):**

**Channel Header:**
- Channel Name: # general
- Channel Description: "General company discussions"
- Members: 45 (click to view list)
- Actions: Pin important messages, Channel settings, Invite members

**Message Thread:**
- Chronological list of messages (newest at bottom, scrollable)
- Each message:
  - User avatar
  - User name + timestamp
  - Message content (markdown rendered: **bold**, *italic*, `code`, [links](url))
  - Reactions: Emoji reactions (👍 ❤️ 😂 - hover to add)
  - Actions: Reply in thread, Edit (if own), Delete (if own)

**Example Messages:**
```
Sadia Islam - 10:30 AM
Great news! @Rahim Ahmed just got a visa approval for his student Kamal! 🎉

👍 5  ❤️ 3  🎉 8

  Rahim Ahmed - 10:32 AM (in thread)
  Thanks Sadia! It was a team effort. @Fahim thanks for helping with the SOP!

  Fahim Ahmed - 10:35 AM
  Congrats team! 🚀


Tasnia Sultana - 11:00 AM
Reminder: Monthly meeting at 3 PM today. Agenda: Q1 targets review.

📌 (pinned message icon)


System - 11:30 AM
New lead assigned: LD-00567 - Maria Ahmed (from Facebook) → @Counseling Team
[View Lead](link)
```

**Message Composer (Bottom):**
- Text input: "Message #general"
- Supports:
  - @mentions: Type @ and autocomplete shows team members
  - Emoji picker
  - Attach files: Paperclip icon (upload documents, images)
  - Markdown formatting toolbar
  - Send button (or Enter to send, Shift+Enter for new line)

**Threaded Replies:**
- Click "Reply" on message → Opens thread sidebar (right)
- Conversation focused on that message
- Keeps main channel clean

**Notifications:**
- When mentioned (@): In-app notification + optional email/SMS
- When DM received: Immediate notification
- Channel activity: Badge count on unread channels
- User can customize notification preferences per channel

### 5.3 Creating Channels

**Create Channel Button:**
- Modal: "Create New Channel"
- Form:
  - Channel Name: Input (auto-adds # prefix)
  - Description: Text area
  - Type: Public (anyone can join) / Private (invite only)
  - Branch-Specific: Checkbox (if checked, only branch members see it)
  - Initial Members: Multi-select (for private channels)
- Create button

**On Create:**
- Channel created
- Creator added as admin
- If public: Appears in everyone's channel list
- If private: Only invited members see it
- Announcement posted in #general (if public): "New channel created: #marketing-team"

**Pre-Created Channels (Seeded):**
- #general: Company-wide discussions
- #wins: Celebrate successes (visa approvals, enrollments)
- #urgent: Time-sensitive matters
- #random: Off-topic, fun
- Per branch: #dhaka-branch, #chittagong-branch
- Per department: #sales-team, #operations-team, #hr-team

### 5.4 Direct Messages (DMs)

**Starting a DM:**
- Click user name anywhere in system (profile, mention, team list)
- "Send Message" button
- Or: Channels sidebar → "+" → "Direct Message" → Select user

**DM Interface:**
- Same as channel, but just two participants
- Supports: Text, files, links
- Searchable

**Group DMs:**
- Create DM with multiple users (up to 10)
- Quick ad-hoc discussion without creating formal channel

---

## 6. SYSTEM CONFIGURATION & SETTINGS

### 6.1 Settings Architecture

**Organization: Settings → [Category]**

**Categories:**

1. **General**
   - Agency Information
   - Branch Management
   - Business Hours
   - Localization (Language, Timezone, Currency, Date Format)

2. **Users & Permissions**
   - Roles & Permissions Management
   - User Defaults
   - Session Settings

3. **Finance**
   - Chart of Accounts
   - Tax/VAT Settings
   - Revenue Recognition
   - Payment Gateways (covered in Response 6-A)
   - Exchange Rates

4. **HRM**
   - Leave Types
   - Holidays
   - Attendance Settings
   - Payroll Settings
   - Performance Review Cycles

5. **Lead & Student Management**
   - Lead Sources
   - Student Stages
   - Custom Fields
   - Default Stewardship Pods

6. **Integrations**
   - Webhooks (Inbound/Outbound)
   - Social Media (Facebook, LinkedIn)
   - Email (SMTP)
   - SMS Providers
   - Payment Gateways
   - Biometric Devices

7. **Communication**
   - Email Templates
   - SMS Templates
   - Notification Preferences
   - Signature Settings

8. **Automation**
   - Workflows
   - Scheduled Tasks

9. **System**
   - Audit Logs
   - Backups
   - System Health
   - API Access (for future)

### 6.2 Agency Information Settings

**Page:** Settings → General → Agency Information

**Form:**
- Agency Name: Input (e.g., "Meridian Study Abroad Consultancy")
- Short Name: Input (e.g., "Meridian")
- Tagline: Input (e.g., "Your Gateway to Global Education")
- Logo: Upload (used in emails, invoices, letterheads)
  - Recommended: PNG, 200x200px min
  - Preview: Shows how logo appears in various places
- Primary Color: Color picker (brand color, used in portal, emails)
- Secondary Color: Color picker

**Contact Information:**
- Primary Email: Input (info@agency.com)
- Primary Phone: Input (+880 1700-000000)
- Website: Input (https://agency.com)
- Address: Text area (used in invoices, contracts)

**Tax & Legal:**
- Tax Identification Number (TIN): Input
- VAT Registration Number: Input
- Business License Number: Input
- Incorporation Date: Date picker

**Save Changes Button**

### 6.3 Branch Management

**Page:** Settings → General → Branches

**Branch List:**

| Branch | Code | Location | Manager | Employees | Status | Actions |
|--------|------|----------|---------|-----------|--------|---------|
| Dhaka Office | DKA | Dhaka | Tasnia Sultana | 25 | Active | Edit / Deactivate |
| Chittagong Office | CTG | Chittagong | Fahim Ahmed | 15 | Active | Edit / Deactivate |
| Sylhet Office | SYL | Sylhet | - | 5 | Inactive | Edit / Activate |

**Add Branch Button:**
- Modal: "Add New Branch"
- Form:
  - Branch Name: Input (e.g., "Dhaka Office")
  - Branch Code: Input (3-letter code, e.g., "DKA" - used in employee codes, student codes)
  - Location: City, Country
  - Address: Full address
  - Phone, Email
  - Opening Hours: Time pickers (e.g., 9:00 AM - 6:00 PM)
  - Working Days: Checkboxes (Sat, Sun, Mon, Tue, Wed, Thu, Fri)
  - Manager: User dropdown
  - Is Headquarter: Checkbox (one branch should be HQ)
- Save

**On Save:**
- Branch created
- Available in dropdowns throughout system (lead assignment, employee assignment, etc.)

### 6.4 Localization Settings

**Page:** Settings → General → Localization

**Language:**
- Default Language: Dropdown (English, বাংলা - Bengali)
  - Affects: System UI, emails, reports
  - Users can override in personal preferences
- Supported Languages: Multi-select (enable/disable languages)

**Timezone:**
- Agency Timezone: Dropdown (Asia/Dhaka - GMT+6)
  - Used for: Scheduled campaigns, reports, timestamps
  - Users can have personal timezone preference

**Currency:**
- Base Currency: BDT (Bangladeshi Taka)
- Currency Format: 
  - Symbol Position: Before / After amount
  - Decimal Separator: . or ,
  - Thousands Separator: , or . or space
  - Preview: ৳ 1,50,000.00

**Date & Time Format:**
- Date Format: Dropdown
  - DD/MM/YYYY (Bangladesh standard)
  - MM/DD/YYYY (USA)
  - YYYY-MM-DD (ISO)
  - Preview: 20/01/2025
- Time Format: 12-hour (9:30 AM) / 24-hour (09:30)

**Number Format:**
- Decimal Places: 2 (default for money)

**Fiscal Year:**
- Start Month: July (Bangladesh government fiscal year) or January (calendar year)
- Current Fiscal Year: 2024-2025

### 6.5 Custom Fields

**Purpose:** Allow agencies to add custom fields to core entities without coding.

**Page:** Settings → Lead & Student Management → Custom Fields

**Custom Field List:**

| Entity | Field Name | Field Type | Required | Active | Actions |
|--------|------------|------------|----------|--------|---------|
| Lead | IELTS Target Score | Number | No | Yes | Edit / Delete |
| Student | Passport Expiry Date | Date | Yes | Yes | Edit |
| Student | Reference Source Details | Text | No | Yes | Edit |

**Add Custom Field Button:**
- Modal: "Add Custom Field"
- Form:
  - Entity Type: Dropdown (Lead, Student, Application, Employee)
  - Field Name: Input (e.g., "IELTS Target Score")
  - Field Label: Input (displayed to users, e.g., "What IELTS score are you targeting?")
  - Field Type: Dropdown
    - Text (single line)
    - Text Area (multi-line)
    - Number
    - Date
    - Dropdown (select one)
    - Checkbox (multi-select)
    - File Upload
  - If Dropdown/Checkbox: Options
    - Add option: Input (e.g., "6.0", "6.5", "7.0", "7.5", "8.0+")
  - Is Required: Checkbox
  - Display Order: Number (where to show in form)
  - Is Searchable: Checkbox (include in search indexes)
- Save

**On Save:**
- Custom field created in `custom_fields` table
- Immediately available in entity forms
- When creating/editing Lead/Student: Custom fields appear in form
- Data stored in `custom_field_values` table (flexible JSON storage)

**Usage:**
- Lead form: Shows "IELTS Target Score" field (number input)
- Student profile: Shows custom fields in "Additional Information" tab
- Reports: Can filter/export by custom fields
- Workflows: Can use custom fields in conditions

---