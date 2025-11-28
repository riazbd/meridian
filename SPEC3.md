## 7. NOTIFICATION SYSTEM

### 7.1 Notification Architecture

**notifications** Table

**Schema:**
- `id`, `user_id` (FK - recipient)
- `notification_type` (System, Lead Assignment, Task Due, Payment Received, Leave Request, Document Uploaded, etc.)
- `notification_title` (e.g., "New Lead Assigned")
- `notification_message` (e.g., "You've been assigned lead LD-00345 - Rahim Ahmed")
- `notification_priority` (Low, Normal, High, Urgent)
- `related_entity_type` (Lead, Student, Task, Invoice, etc.)
- `related_entity_id` (ID of related entity)
- `action_url` (deep link to relevant page, e.g., /leads/345)
- `is_read` (boolean), `read_at`
- `delivery_channels` (JSON array - ["in_app", "email", "sms"])
- `delivered_at`, `created_at`

**Indexes:**
- Composite on (`user_id`, `is_read`, `created_at`)
- Index on `notification_type`

### 7.2 Notification Delivery Channels

**1. In-App Notifications:**
- Bell icon in top navigation bar
- Badge count of unread notifications
- Click bell → Dropdown showing recent notifications (last 10)
  - Each notification:
    - Icon (based on type)
    - Title + message (truncated)
    - Time (relative: "2 min ago", "1 hour ago")
    - Unread: Bold, blue background
    - Read: Normal text, white background
    - Click → Marks as read, navigates to action_url
- "View All Notifications" link → Full notifications page

**Full Notifications Page:**
- List of all notifications (paginated)
- Filters: All, Unread, By Type
- Bulk actions: Mark all as read, Delete all read
- Each notification expandable (full message, action button)

**2. Email Notifications:**
- For important notifications (configurable per type)
- Template: Professional email with notification details
- Subject: Notification title
- Body: Message + "View in Meridian" button (links to action_url)
- Frequency: Immediate or Digest (daily summary, configurable)

**3. SMS Notifications:**
- For urgent notifications only (configurable)
- Example: "Urgent: Invoice INV-00123 overdue by 15 days. Action required."
- Opt-in per user (SMS can be expensive)

### 7.3 Notification Preferences

**Page:** User Profile → Settings → Notifications

**Preference Matrix:**

| Notification Type | In-App | Email | SMS | Priority |
|-------------------|--------|-------|-----|----------|
| New Lead Assigned | ✓ | ✓ | ✗ | Normal |
| Task Due Soon | ✓ | ✓ | ✗ | Normal |
| Task Overdue | ✓ | ✓ | ✓ | High |
| Payment Received | ✓ | ✓ | ✗ | Normal |
| Invoice Overdue | ✓ | ✓ | ✓ | High |
| Leave Request (Manager) | ✓ | ✓ | ✗ | Normal |
| Document Uploaded | ✓ | ✗ | ✗ | Low |
| Student Visa Approved | ✓ | ✓ | ✓ | High |
| System Announcements | ✓ | ✓ | ✗ | Normal |
| Mentions in Channels | ✓ | ✓ | ✗ | Normal |

**Checkboxes:** User toggles notification channels per type

**Email Digest:**
- Frequency: Dropdown (Immediate, Daily at 9 AM, Weekly on Monday)
- If Daily/Weekly: Batches notifications into summary email

**Do Not Disturb:**
- Quiet Hours: Time range (e.g., 10 PM - 8 AM)
  - During quiet hours: No SMS/email, only in-app (viewable when user logs in)
- Days Off: "Don't notify on weekends" checkbox

**Save Preferences Button**

### 7.4 Notification Triggers

**System-Wide Notification Events:**

**Lead Management:**
- New lead assigned to you → Notify assignee
- Lead status changed by pod member → Notify other pod members
- Lead inactive for 7 days → Notify primary curator

**Student Management:**
- Student converted → Notify all pod members
- Student status changed → Notify pod
- Student uploaded document → Notify pod
- Student on your watchlist updated → Notify you

**Tasks:**
- Task assigned to you → Notify immediately
- Task due in 24 hours → Notify assignee
- Task overdue → Notify assignee + manager (escalation)
- Task completed → Notify creator

**Finance:**
- Payment received for your student → Notify counselor
- Invoice overdue → Notify collection responsible + manager (after 7 days)
- Commission calculated → Notify recipient
- Your payslip is ready → Notify employee

**HRM:**
- Leave request submitted → Notify manager
- Leave request approved/rejected → Notify employee
- Performance review due → Notify manager and employee
- Onboarding task assigned → Notify assignee

**System:**
- New company announcement → Notify all employees
- System maintenance scheduled → Notify all users
- Integration error → Notify admin

**Custom (Workflow-Triggered):**
- Workflows can create notifications as actions
- Example: When visa approved → Notify entire pod with celebratory message

---

## 8. ACTIVITY LOGS & AUDIT TRAILS

### 8.1 Activity Logging System

**Purpose:** Track all significant actions in the system for security, compliance, and troubleshooting.

**activity_logs** Table (Expanded from Response 2)

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable)
- `log_type` (Entity Created, Entity Updated, Entity Deleted, User Login, User Logout, Permission Changed, Settings Changed, Financial Transaction, etc.)
- `entity_type` (Lead, Student, Invoice, User, etc.)
- `entity_id` (ID of affected entity)
- `action_description` (human-readable: "Sadia Islam updated Lead LD-00345")
- `causer_type` (User, System, Workflow)
- `causer_id` (user ID if user action, workflow ID if workflow, null if system)
- `properties` (JSON - detailed change log)
  - Old values, new values for updates
  - Full data snapshot for creates
- `ip_address`, `user_agent` (for security tracking)
- `created_at`

**Indexes:**
- Composite on (`entity_type`, `entity_id`, `created_at`)
- Index on `causer_id`, `created_at`
- Index on `log_type`, `created_at`

### 8.2 What Gets Logged

**Comprehensive Logging:**

**Entity Operations:**
- Create: Lead created, Student enrolled, Invoice generated
- Update: Any field change (with old/new values)
- Delete: Soft deletes logged
- Status changes: Lead status, Student status, etc.

**Security Events:**
- User login (successful and failed attempts)
- User logout
- Password changed
- Password reset requested
- 2FA enabled/disabled (if implemented)
- Permission changes (role assigned, permission granted)

**Financial Events:**
- Invoice created, updated, cancelled
- Payment recorded
- Refund issued
- Commission calculated, paid
- Salary processed

**Sensitive Operations:**
- Settings changed (especially financial settings)
- Integration added/modified
- User created, deactivated
- Document approved/rejected
- Data export (who exported what data)

**System Events:**
- Backup completed
- Workflow executed
- Scheduled job run
- Email sent (campaign or transactional)
- SMS sent

### 8.3 Audit Log Viewer

**Page:** Settings → System → Audit Logs (Admin only)

**Filters:**
- Date Range: Last 24 hours, Last 7 days, Last 30 days, Custom
- Log Type: Dropdown (multi-select)
- Entity Type: Dropdown
- User: Search/select (who performed action)
- IP Address: Input (filter by specific IP)
- Branch: Dropdown

**Log Table:**

| Timestamp | User | Action | Entity | IP Address | Details |
|-----------|------|--------|--------|------------|---------|
| 20 Jan, 10:30:45 | Sadia Islam | Updated | Lead LD-00345 | 103.15.x.x | Changed status: New → Contacted |
| 20 Jan, 10:25:12 | System | Created | Invoice INV-DKA-2025-00234 | - | Via Workflow: Student Onboarding |
| 20 Jan, 10:20:33 | Fahim Ahmed | Login | User | 103.15.x.x | Successful login from Dhaka |
| 20 Jan, 10:15:00 | Tasnia Sultana | Deleted | Task TSK-00567 | 103.15.x.x | Deleted task (reason: duplicate) |

**Click "Details" on any log:**
- Full log entry
- Old values vs. New values (for updates)
  ```json
  {
    "old": {"lead_status": "New", "last_contacted_at": null},
    "new": {"lead_status": "Contacted", "last_contacted_at": "2025-01-20 10:30:00"}
  }
  ```
- Full context: Who, what, when, where, why (if reason provided)
- Related entity link (click to view Lead/Student/etc.)

**Export Logs:**
- CSV/Excel export for compliance/audit
- Date range, filters applied

### 8.4 Entity-Specific Activity Timeline

**Embedded in Entity Detail Pages:**

**Example: Student Detail → Timeline Tab**
- Shows all activities related to this specific student
- Filtered view from activity_logs WHERE entity_type = 'Student' AND entity_id = this student
- Chronological, newest first
- Mixed with communications, comments (unified timeline as described in Response 4)

**Example Entries:**
- Student created from Visitor V-00234 by Sadia Islam (20 Jan, 10:00 AM)
- Status changed: Active → Application in Progress by Fahim Ahmed (21 Jan, 2:00 PM)
- Invoice INV-00234 generated by System via Workflow (20 Jan, 10:01 AM)
- Payment ৳50,000 received, recorded by Tasnia Sultana (22 Jan, 11:00 AM)
- Document "Passport" uploaded by Student (23 Jan, 9:00 AM)
- Document "Passport" approved by Sadia Islam (23 Jan, 10:00 AM)
- Application APP-STD-001 created for University of Toronto by Fahim Ahmed (24 Jan, 3:00 PM)

**Benefits:**
- Complete audit trail per entity
- Compliance: Know who did what, when
- Troubleshooting: Trace back errors
- Transparency: Students can see some activities in portal (filtered view)

### 8.5 Security Monitoring

**Security Dashboard:** Settings → System → Security

**Failed Login Attempts (Last 24 hours):**
- Table: Email, IP Address, Timestamp, Failure Reason
- If > 5 failed attempts from same IP: Flag as suspicious
- Option: Block IP (add to blacklist)

**Unusual Activity Alerts:**
- Login from new location: "User X logged in from New York (unusual location)"
- Multiple users logged in from same IP (possible shared account violation)
- Mass data export (> 1000 records exported)
- Permission escalation (user granted admin role)

**Active Sessions:**
- List of all currently logged-in users
- User, Login Time, IP Address, Device, Last Activity
- Action: Force Logout (revoke session)

**Data Access Log (for sensitive data):**
- Track who viewed/edited sensitive records (students with high profile, VIP clients, financial data >৳1L)
- Helps with GDPR/data protection compliance

## Reporting, Analytics & Business Intelligence

---

## 1. REPORTING & ANALYTICS FRAMEWORK

### 1.1 Analytics Philosophy

**Purpose:** Transform operational data into actionable insights for decision-making at all levels.

**Core Principles:**
- **Real-Time:** Data refreshes in near real-time (max 5-minute lag for heavy calculations)
- **Role-Based:** Each role sees relevant metrics (counselor sees their performance, owner sees everything)
- **Actionable:** Every metric should lead to a decision or action
- **Visual-First:** Charts and graphs preferred over raw numbers
- **Drill-Down:** Click any metric to see underlying details
- **Export-Ready:** All reports exportable to Excel, PDF for offline analysis

**Data Scope:**
- **Operational Metrics:** Lead conversion, student enrollment, application success rates
- **Financial Metrics:** Revenue, expenses, profit margins, commission payouts
- **Performance Metrics:** Individual/team performance, goal achievement
- **Efficiency Metrics:** Time-to-convert, processing times, bottlenecks
- **Quality Metrics:** Student satisfaction, visa success rates, service quality

### 1.2 Reporting Database Architecture

**saved_reports** Table

**Schema:**
- `id`, `agency_id`, `report_code` (RPT-001)
- `report_name` (e.g., "Monthly Revenue Summary", "Counselor Performance - Q1")
- `report_category` (Finance, Students, Leads, HR, Applications, Custom)
- `report_type` (Pre-Built, Custom, System)
- `is_system_report` (boolean - pre-built reports, cannot be deleted)

**Report Configuration:**
- `data_source` (entity type: students, leads, invoices, etc.)
- `columns` (JSON array - which fields to include)
- `filters` (JSON - filter conditions)
- `grouping` (JSON - group by fields)
- `aggregations` (JSON - sum, count, average, etc.)
- `sorting` (JSON - sort order)
- `chart_type` (Table, Line, Bar, Pie, Area, Scatter, Funnel, None)
- `chart_config` (JSON - X-axis, Y-axis, series, colors)

**Access Control:**
- `visibility` (Private - creator only, Shared - specific users, Public - all with permission)
- `shared_with_user_ids` (JSON array)
- `shared_with_roles` (JSON array - roles that can access)

**Scheduling:**
- `is_scheduled` (boolean)
- `schedule_frequency` (Daily, Weekly, Monthly, Quarterly)
- `schedule_time` (time to run)
- `schedule_recipients` (JSON array - user IDs to email report)
- `last_run_at`, `next_run_at`

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**report_snapshots** Table (Historical Data)

**Schema:**
- `id`, `saved_report_id` (FK)
- `snapshot_date`, `snapshot_data` (JSON - report results at this time)
- `created_at`
- Purpose: Compare performance over time (this month vs. last month)

---

## 2. DASHBOARD SYSTEM

### 2.1 Multi-Level Dashboard Architecture

**Dashboard Hierarchy:**

1. **Executive Dashboard** (Agency Owner)
2. **Branch Dashboard** (Branch Manager)
3. **Departmental Dashboards** (Sales, Operations, Finance, HR, Marketing)
4. **Personal Dashboard** (Individual employees)

**Each dashboard is:**
- **Customizable:** Users can add/remove widgets, rearrange layout
- **Context-Aware:** Shows data relevant to user's role and branch
- **Interactive:** Click widgets to drill down to details
- **Real-Time:** Auto-refreshes every 5 minutes (configurable)

### 2.2 Executive Dashboard (Agency Owner)

**Page:** `/dashboard` (default for Agency Owner role)

**Layout: Grid System (Draggable Widgets)**

**Row 1: Key Performance Indicators (KPIs)**

**Widget 1: Revenue Overview**
- **This Month Revenue:** ৳ 45,00,000
  - Change: +15% vs. last month (green ↑ arrow)
  - Progress bar: 75% of monthly target (৳ 60L)
- **Year-to-Date Revenue:** ৳ 3,50,00,000
  - Change: +22% vs. last year
- **Quick Breakdown:**
  - Service Fees: ৳ 38,00,000 (84%)
  - Commissions: ৳ 7,00,000 (16%)
- **Chart:** Sparkline (mini line chart) showing daily revenue trend this month
- **Actions:** View Details → Redirects to detailed revenue report

**Widget 2: Student Enrollment**
- **This Month Enrollments:** 45 students
  - Change: +8 students vs. last month
  - Progress: 90% of target (50 students)
- **Year-to-Date:** 380 students
- **Breakdown by Country:**
  - USA: 18 (40%)
  - UK: 12 (27%)
  - Canada: 10 (22%)
  - Australia: 5 (11%)
- **Chart:** Horizontal bar chart (country distribution)
- **Actions:** View Students, View Funnel

**Widget 3: Cash Flow**
- **Cash In (This Month):** ৳ 52,00,000
  - Payments received: ৳ 48,00,000
  - Other income: ৳ 4,00,000
- **Cash Out (This Month):** ৳ 38,00,000
  - Salaries: ৳ 20,00,000
  - Commissions: ৳ 8,00,000
  - Operating Expenses: ৳ 10,00,000
- **Net Cash Flow:** +৳ 14,00,000 (green, positive)
- **Chart:** Stacked bar chart (cash in vs. cash out)
- **Actions:** View Cash Flow Report

**Widget 4: Outstanding Receivables**
- **Total Due:** ৳ 25,00,000
- **Breakdown by Age:**
  - Current (0-30 days): ৳ 15,00,000 (60%)
  - 31-60 days: ৳ 6,00,000 (24%)
  - 61-90 days: ৳ 3,00,000 (12%)
  - 90+ days: ৳ 1,00,000 (4%) - Red alert
- **Chart:** Aging donut chart
- **Actions:** View Overdue Invoices, Send Reminders

**Row 2: Operational Metrics**

**Widget 5: Lead Pipeline**
- **Total Active Leads:** 1,234
- **Funnel Visualization:**
  - New: 456 (37%)
  - Contacted: 298 (24%)
  - Qualified: 234 (19%)
  - Appointment Scheduled: 156 (13%)
  - Converted: 90 (7%)
- **Conversion Rate:** 7.3% (lead to student)
- **Avg. Time to Convert:** 21 days
- **Chart:** Funnel chart (visual funnel with dropoffs)
- **Actions:** View Pipeline, View Stuck Leads

**Widget 6: Application Success Rate**
- **Applications This Month:** 120
- **Status Breakdown:**
  - Offers Received: 78 (65%)
  - Pending: 30 (25%)
  - Rejected: 12 (10%)
- **Visa Success Rate:** 92% (of offers accepted)
- **Top Universities (by applications):**
  1. University of Toronto: 15 applications
  2. University of Manchester: 12
  3. Arizona State University: 10
- **Chart:** Success rate trend (last 6 months)
- **Actions:** View Applications, View Rejections Analysis

**Widget 7: Team Performance**
- **Top Performers (This Month):**
  1. Sadia Islam: 12 enrollments, ৳ 8,50,000 revenue
  2. Fahim Ahmed: 10 enrollments, ৳ 7,20,000 revenue
  3. Rahim Khan: 8 enrollments, ৳ 6,00,000 revenue
- **Commission Pending:** ৳ 15,00,000 (to be paid)
- **Average Enrollments per Counselor:** 5.2
- **Chart:** Leaderboard bar chart
- **Actions:** View Full Performance Report, Pay Commissions

**Widget 8: HR Snapshot**
- **Total Employees:** 45 (Active: 43, On Leave: 2)
- **This Month:**
  - New Hires: 3
  - Resignations: 1
  - On Probation: 2
- **Attendance:** 94% (this month average)
- **Pending Approvals:**
  - Leave Requests: 5
  - Performance Reviews: 3
- **Actions:** View HR Dashboard, Approve Requests

**Row 3: Branch Comparison & Geographic Performance**

**Widget 9: Branch Performance Comparison**
- **Table:**
  | Branch | Students | Revenue | Profit | Efficiency |
  |--------|----------|---------|--------|------------|
  | Dhaka | 25 | ৳ 25L | ৳ 10L | 92% |
  | Chittagong | 15 | ৳ 18L | ৳ 8L | 88% |
  | Sylhet | 5 | ৳ 7L | ৳ 2L | 75% |
  | **Total** | **45** | **৳ 50L** | **৳ 20L** | **88%** |
- **Chart:** Multi-series bar chart (students, revenue, profit by branch)
- **Actions:** View Branch Detail

**Widget 10: Geographic Student Distribution**
- **Map Visualization:** Bangladesh map with pins showing student concentration
  - Dhaka: 850 students
  - Chittagong: 420 students
  - Sylhet: 180 students
  - Other: 150 students
- **Destination Countries (This Year):**
  - USA: 450 students (28%)
  - UK: 380 students (24%)
  - Canada: 320 students (20%)
  - Australia: 280 students (18%)
  - Others: 170 students (10%)
- **Chart:** World map with heatmap (destination countries)
- **Actions:** View Geographic Report

**Row 4: Alerts & Action Items**

**Widget 11: Critical Alerts**
- **Financial Alerts:**
  - 🔴 12 invoices overdue > 30 days (Total: ৳ 3,50,000) → Action Required
  - 🟡 5 students with payment plans due this week
- **Operational Alerts:**
  - 🔴 8 applications pending submission (deadline < 7 days)
  - 🟡 15 documents pending approval > 3 days
- **HR Alerts:**
  - 🟡 5 leave requests pending approval
  - 🟡 2 probation reviews overdue
- **System Alerts:**
  - 🟢 All systems operational
  - 🟡 Email integration: 95% delivery rate (5% bounced - investigate)
- **Actions:** View All Alerts, Dismiss

**Widget 12: Upcoming Events & Milestones**
- **This Week:**
  - Mon: Monthly P&L review meeting
  - Wed: 15 visa interviews scheduled
  - Fri: Payroll processing day
- **This Month:**
  - Spring intake deadline: 15 Feb (20 days away)
  - Quarterly performance reviews due
  - Annual general meeting: 25 Jan
- **Actions:** View Calendar

**Row 5: Trends & Analytics**

**Widget 13: Revenue Trend (Last 12 Months)**
- **Line Chart:** Monthly revenue over last 12 months
  - Shows seasonality (peaks in May, Oct - intake seasons)
  - Trend line showing growth trajectory
- **Annotations:** Mark significant events (new branch opened, peak admission period)
- **Compare:** Toggle to overlay last year's data
- **Actions:** View Detailed Revenue Report, Export Data

**Widget 14: Student Acquisition Cost (SAC) & Lifetime Value (LTV)**
- **SAC (This Quarter):** ৳ 8,500 per student
  - Calculation: Total Marketing Spend / Students Enrolled
  - Trend: Down 12% from last quarter (good - more efficient)
- **LTV (Average):** ৳ 1,35,000 per student
  - Calculation: Avg. service fee paid
- **LTV:SAC Ratio:** 15.9:1 (healthy ratio, industry standard 3:1+)
- **Chart:** Dual-axis chart (SAC and LTV over time)
- **Actions:** View Marketing ROI Report

**Widget 15: Customer Satisfaction**
- **NPS (Net Promoter Score):** 68 (based on post-visa surveys)
  - Promoters: 72%
  - Passives: 20%
  - Detractors: 8%
- **Recent Testimonials:** Scrolling ticker of 5-star reviews
- **Complaint Resolution:** 95% resolved within 48 hours
- **Chart:** NPS trend over quarters
- **Actions:** View All Feedback, View Complaints

**Dashboard Customization:**
- **Edit Dashboard** button (top-right)
- Drag-and-drop to rearrange widgets
- "Add Widget" button → Opens widget library
- "Remove Widget" button on each widget
- Save layout → Persisted per user

**Auto-Refresh:**
- Data refreshes every 5 minutes (configurable: 1 min, 5 min, 15 min, Manual)
- Last updated timestamp shown
- Manual refresh button

**Export Dashboard:**
- "Export Dashboard" → Generates PDF snapshot of current dashboard (all widgets as images)
- Scheduled email delivery: "Email me this dashboard every Monday at 9 AM"

---

### 2.3 Branch Dashboard (Branch Manager)

**Page:** `/dashboard` (default for Branch Manager role)

**Similar structure to Executive Dashboard, but scoped to branch:**

**Key Differences:**

**Widget: Branch Overview (Replaces Executive KPIs)**
- **Branch Name:** Dhaka Office
- **This Month Performance:**
  - Students Enrolled: 25 (Target: 30, 83% achieved)
  - Revenue: ৳ 25,00,000 (Target: ৳ 28L, 89% achieved)
  - Active Leads: 456
  - Active Students: 380
- **Team Strength:** 25 employees (22 active, 2 on leave, 1 resigned this month)

**Widget: Team Workload**
- **Counselor Utilization:**
  - Sadia Islam: 18 active students (90% capacity)
  - Fahim Ahmed: 15 active students (75% capacity)
  - Rahim Khan: 20 active students (100% capacity - at capacity)
- **Visual:** Horizontal bar chart per counselor (capacity utilization)
- **Alert:** "Rahim Khan at 100% capacity. Consider load balancing."
- **Actions:** Reassign Students, Hire New Counselor

**Widget: Daily Operations**
- **Today's Schedule:**
  - Appointments: 8 (5 completed, 3 upcoming)
  - Visitors Checked In: 5
  - Currently Waiting: 1 (waiting 12 minutes)
- **Follow-ups Due Today:** 23 leads
- **Tasks Due Today:** 15 (12 completed, 3 pending)
- **Actions:** View Schedule, View Tasks

**Widget: Branch Financial Health**
- **This Month P&L (Branch):**
  - Revenue: ৳ 25,00,000
  - Direct Costs: ৳ 5,00,000 (application fees, courier, etc.)
  - Gross Profit: ৳ 20,00,000 (80% margin)
  - Operating Expenses: ৳ 12,00,000 (salaries, rent, utilities)
  - Net Profit: ৳ 8,00,000 (32% net margin)
- **Chart:** Waterfall chart (revenue to net profit breakdown)
- **Actions:** View Detailed P&L

**Widget: Quality Metrics**
- **Visa Success Rate (This Quarter):** 94%
- **Student Satisfaction:** 4.6/5 (from post-service surveys)
- **Avg. Processing Time:** 
  - Lead to Visitor: 5 days
  - Visitor to Student: 1 day (same-day conversion common)
  - Document Collection: 12 days (target: 14 days)
  - Application Submission: 35 days (target: 30 days - slightly behind)
- **Actions:** View Quality Report, Identify Bottlenecks

**No branch comparison widget (only relevant for multi-branch owners)**

---

### 2.4 Personal Dashboard (Individual Employee)

**Page:** `/dashboard` (default for Counselor, Tele-Counselor, etc.)

**Personalized View:**

**Row 1: My Performance (This Month)**

**Widget: My Enrollments**
- **Students Enrolled:** 8
  - Target: 10 (80% achieved)
  - Ranking: #3 in team
- **Revenue Generated:** ৳ 6,00,000
- **Commission Earned:** ৳ 48,000 (pending)
- **Chart:** Daily enrollments this month (bar chart)

**Widget: My Pipeline**
- **My Active Leads:** 45
- **My Active Students:** 18 (capacity: 20, 90% utilized)
- **My Applications:** 25 (15 pending, 10 offers received)
- **Conversion Rate:** 18% (lead to student - personal rate)

**Row 2: My Tasks & Schedule**

**Widget: My Tasks**
- **Due Today:** 5 tasks
  - Follow up with Lead LD-00234 (High Priority)
  - Review SOP for Student STD-DKA-2025-0089
  - Submit application to University of Toronto
  - Collect final documents from 2 students
  - Attend team meeting at 3 PM
- **Overdue:** 2 tasks (highlighted red)
- **Upcoming This Week:** 12 tasks
- **Actions:** View All Tasks, Mark Complete

**Widget: My Schedule**
- **Today's Appointments:**
  - 10:00 AM: Rahim Ahmed (Lead consultation)
  - 2:00 PM: Sadia Khan (Student check-in - document review)
  - 4:00 PM: Team meeting
- **Tomorrow:** 3 appointments
- **Actions:** View Calendar, Add Appointment

**Row 3: My Stewardships**

**Widget: Students Needing Attention**
- **Action Required:**
  - 3 students with payment overdue
  - 5 students with document approvals pending
  - 2 students with application deadlines < 7 days
  - 1 student visa interview tomorrow (needs prep call)
- **Sorted by urgency**
- **Actions:** View Student, Take Action

**Widget: My Goals & Progress**
- **Active Goals:**
  - Enroll 10 students for Fall 2025: 8/10 (80% - On Track)
  - Achieve ৳ 8L revenue: ৳ 6L/8L (75% - On Track)
  - Maintain 95% visa success rate: 96% (Achieved ✓)
  - Complete Advanced USA Visa Training: 70% (In Progress)
- **Overall Goal Achievement:** 81%
- **Chart:** Progress bars per goal
- **Actions:** Update Progress, View Performance Review

**Row 4: Team & Communication**

**Widget: Team Activity**
- **Recent Pod Activity:**
  - Fahim Ahmed approved document for your student STD-0089
  - Tasnia Sultana recorded payment for your student STD-0078
  - System: New lead LD-00567 assigned to your pod
- **Team Wins (This Week):**
  - 5 visa approvals in your team 🎉
  - Team exceeded target by 10%
- **Actions:** View Team Dashboard

**Widget: Notifications & Messages**
- **Unread Notifications:** 8
  - New lead assigned
  - Task due soon
  - Payment received for your student
  - Document uploaded by student
- **Unread Messages:** 3 (from internal channels)
- **Actions:** View All Notifications, View Messages

**Dashboard Customization:**
- Employees can customize their personal dashboard
- Add/remove widgets relevant to their role
- Cannot access widgets with data they don't have permission to see

---

## 3. PRE-BUILT REPORTS

### 3.1 Report Categories & Library

**Page:** Reports → [Category]

**Report Library Organization:**

**Categories:**
1. **Executive Reports** (Agency Owner only)
2. **Financial Reports** (Finance Manager, Branch Manager, Owner)
3. **Student Reports** (All staff with student access)
4. **Lead Reports** (Sales team, Managers)
5. **Application Reports** (Application Managers, Counselors)
6. **HR Reports** (HR Manager, Branch Manager, Owner)
7. **Commission Reports** (Counselors, Finance, Managers)
8. **Marketing Reports** (Marketing Manager, Owner)

**Each category contains 10-20 pre-built reports**

---

### 3.2 Executive Reports (Sample - 10 Key Reports)

**Report 1: Executive Summary Dashboard (Monthly)**

**Description:** Comprehensive monthly performance overview for Agency Owner board presentation.

**Sections:**
1. **Financial Performance:**
   - Revenue: Actual vs. Target vs. Last Month vs. Last Year
   - Expenses: Breakdown by category
   - Profit: Gross and Net
   - Cash Flow: Inflow, Outflow, Net
   - Outstanding Receivables: Aging analysis

2. **Operational Performance:**
   - Students Enrolled: By country, by branch, trend
   - Lead Generation: Sources, conversion rates
   - Application Success: Offers, rejections, visa approvals
   - Employee Productivity: Enrollments per counselor, revenue per employee

3. **Strategic Metrics:**
   - Market Share: Growth in key student source areas
   - Customer Acquisition Cost
   - Customer Lifetime Value
   - Net Promoter Score

4. **Key Highlights & Lowlights:**
   - Wins: Top achievements this month
   - Concerns: Issues requiring attention

**Format:** Multi-page PDF (8-10 pages) with charts, tables, executive commentary
**Frequency:** Generated automatically on 1st of each month, emailed to Owner
**Export:** PDF, PowerPoint (for presentations)

---

**Report 2: P&L Statement (Profit & Loss)**

**Description:** Standard accounting P&L statement.

**Structure:**
```
PROFIT & LOSS STATEMENT
Period: January 2025 | Branch: All Branches | Currency: BDT

REVENUE
  Service Revenue - Study Abroad            45,00,000
  Service Revenue - Visa Consultation        8,00,000
  Service Revenue - IELTS Preparation        3,00,000
  Commission Revenue                         7,00,000
  Other Income                               1,00,000
  ------------------------------------------------
  TOTAL REVENUE                             64,00,000

COST OF REVENUE
  University Application Fees                3,00,000
  Courier & Documentation Costs              1,00,000
  ------------------------------------------------
  TOTAL COST OF REVENUE                      4,00,000

GROSS PROFIT                                60,00,000
Gross Margin                                   93.8%

OPERATING EXPENSES
  Salaries & Wages                          20,00,000
  Employee Commissions                       8,00,000
  Rent                                       3,00,000
  Utilities                                  1,00,000
  Marketing Expenses                         5,00,000
  Office Supplies                              50,000
  Professional Fees                          1,00,000
  Bank Charges                                 50,000
  Depreciation                               1,00,000
  Other Expenses                             2,00,000
  ------------------------------------------------
  TOTAL OPERATING EXPENSES                  42,00,000

OPERATING PROFIT                            18,00,000
Operating Margin                               28.1%

OTHER INCOME/EXPENSES
  Interest Income                               20,000
  Interest Expense                             (30,000)
  ------------------------------------------------
  NET OTHER                                    (10,000)

NET PROFIT BEFORE TAX                       17,90,000
Income Tax                                  (2,50,000)

NET PROFIT                                  15,40,000
Net Margin                                     24.1%
```

**Features:**
- Compare columns: This Month | Last Month | This Month Last Year | YTD
- Drill-down: Click any line item to see transaction details
- Branch filter: View for specific branch or consolidated
- Export: Excel, PDF

**Frequency:** Monthly (auto-generated on month end)

---

**Report 3: Cash Flow Statement**

**Description:** Track cash movements (operating, investing, financing activities).

**Structure:** Standard cash flow format (indirect method)
- Operating Activities: Cash from students, cash to suppliers/employees
- Investing Activities: Equipment purchases, disposals
- Financing Activities: Loans, owner withdrawals

**Key Metrics:**
- Net Cash Flow: +৳ 12,00,000 this month
- Cash Balance: Opening ৳ 25,00,000 → Closing ৳ 37,00,000
- Runway: 8.8 months (at current burn rate)

---

**Report 4: Branch Profitability Comparison**

**Description:** Side-by-side comparison of all branches' financial performance.

**Table:**
| Metric | Dhaka | Chittagong | Sylhet | Total |
|--------|-------|------------|--------|-------|
| Revenue | ৳ 35L | ৳ 22L | ৳ 7L | ৳ 64L |
| Direct Costs | ৳ 3L | ৳ 1.5L | ৳ 0.5L | ৳ 5L |
| Gross Profit | ৳ 32L | ৳ 20.5L | ৳ 6.5L | ৳ 59L |
| Operating Exp. | ৳ 18L | ৳ 12L | ৳ 5L | ৳ 35L |
| Net Profit | ৳ 14L | ৳ 8.5L | ৳ 1.5L | ৳ 24L |
| Net Margin | 40% | 38.6% | 21.4% | 37.5% |
| Students Enrolled | 25 | 15 | 5 | 45 |
| Avg Revenue/Student | ৳ 1,40,000 | ৳ 1,47,000 | ৳ 1,40,000 | ৳ 1,42,000 |
| Employees | 15 | 10 | 5 | 30 |
| Revenue/Employee | ৳ 2,33,000 | ৳ 2,20,000 | ৳ 1,40,000 | ৳ 2,13,000 |

**Charts:**
- Clustered column chart: Revenue, Profit by branch
- Pie chart: Revenue contribution by branch

**Insights:**
- Dhaka is most profitable in absolute terms
- Chittagong has highest avg revenue per student
- Sylhet has lowest efficiency (revenue per employee)
- Recommendation: Investigate Sylhet's lower margin, consider staffing optimization

---

**Report 5: Student Acquisition Funnel Analysis**

**Description:** Visualize and analyze the entire student acquisition journey.

**Funnel Stages with Data:**
```
Prospects (Website Visitors)        10,000
         ↓ (15% conversion)
Leads (Captured Contacts)           1,500
         ↓ (40% contacted)
Contacted Leads                        600
         ↓ (50% qualified)
Qualified Leads                        300
         ↓ (60% appointment)
Visitors (Appointments)                180
         ↓ (50% conversion)
Students Enrolled                       90
         ↓ (92% visa success)
Visa Approved                           83
```

**Conversion Rates:**
- Prospect to Lead: 15%
- Lead to Contacted: 40% (60% not contacted - ACTION NEEDED)
- Contacted to Qualified: 50%
- Qualified to Appointment: 60%
- Appointment to Student: 50%
- **Overall: Prospect to Student: 0.9%**
- **Lead to Student: 6%**

**Benchmark Comparison:**
- Industry average Lead to Student: 8-10%
- Analysis: Below industry average, bottleneck at "contacted" stage

**Recommendations:**
- Improve lead contact rate (automate initial outreach)
- Improve appointment show-up rate (send reminders)

**Chart:** Visual funnel with dropoff percentages

---

**Report 6: Revenue by Service Type**

**Description:** Breakdown of revenue sources.

**Table:**
| Service Type | Revenue | % of Total | Students | Avg Fee |
|--------------|---------|------------|----------|---------|
| Study Abroad - USA | ৳ 18L | 28% | 18 | ৳ 1,00,000 |
| Study Abroad - UK | ৳ 15L | 23% | 15 | ৳ 1,00,000 |
| Study Abroad - Canada | ৳ 12L | 19% | 12 | ৳ 1,00,000 |
| Study Abroad - Australia | ৳ 8L | 13% | 8 | ৳ 1,00,000 |
| Visitor Visa | ৳ 5L | 8% | 25 | ৳ 20,000 |
| IELTS Preparation | ৳ 3L | 5% | 30 | ৳ 10,000 |
| Migration Services | ৳ 2L | 3% | 2 | ৳ 1,00,000 |
| Commission (University) | ৳ 7L | 11% | - | - |
| **Total** | **৳ 64L** | **100%** | **110** | **-** |

**Chart:** Pie chart of revenue distribution

**Insights:**
- Study abroad services: 83% of revenue
- USA is top destination (28% of revenue)
- Commission revenue is significant (11%) - strengthen university partnerships
- IELTS prep has low avg fee but high volume (30 students) - upsell opportunity

---

**Report 7: Top Performers (Counselors/Branches)**

**Description:** Leaderboard of top performers across various metrics.

**Top 10 Counselors by Revenue (This Month):**
| Rank | Counselor | Branch | Students | Revenue | Commission | Conversion Rate |
|------|-----------|--------|----------|---------|------------|-----------------|
| 1 | Sadia Islam | Dhaka | 12 | ৳ 12L | ৳ 96,000 | 25% |
| 2 | Fahim Ahmed | Dhaka | 10 | ৳ 10L | ৳ 80,000 | 22% |
| 3 | Rahim Khan | Chittagong | 8 | ৳ 8.5L | ৳ 68,000 | 18% |
| ... | ... | ... | ... | ... | ... | ... |

**Top 5 Counselors by Conversion Rate:**
| Rank | Counselor | Leads Handled | Students Enrolled | Conversion Rate |
|------|-----------|---------------|-------------------|-----------------|
| 1 | Tasnia Sultana | 45 | 15 | 33% |
| 2 | Sadia Islam | 48 | 12 | 25% |
| ... | ... | ... | ... | ... |

**Top Branch by Net Profit Margin:**
| Rank | Branch | Revenue | Net Profit | Margin |
|------|--------|---------|------------|--------|
| 1 | Dhaka | ৳ 35L | ৳ 14L | 40% |

**Charts:**
- Bar chart: Revenue by counselor
- Medal icons for top 3

**Use:** Recognition, performance incentives, identify best practices to replicate

---

**Report 8: Geographic Expansion Analysis**

**Description:** Student source and destination geographic analysis for expansion planning.

**Student Source Cities (Bangladesh):**
| City | Students | % of Total | Revenue | Avg Fee |
|------|----------|------------|---------|---------|
| Dhaka | 850 | 53% | ৳ 850L | ৳ 1L |
| Chittagong | 420 | 26% | ৳ 420L | ৳ 1L |
| Sylhet | 180 | 11% | ৳ 180L | ৳ 1L |
| Rajshahi | 80 | 5% | ৳ 80L | ৳ 1L |
| Khulna | 70 | 4% | ৳ 70L | ৳ 1L |
| Others | 20 | 1% | ৳ 20L | ৳ 1L |

**Insights:**
- 53% from Dhaka (saturated market)
- Rajshahi and Khulna combined 9% (untapped potential)
- **Recommendation:** Consider opening satellite office in Rajshahi

**Destination Countries (Student Preferences):**
| Country | Students (YTD) | Growth vs. Last Year | Avg Processing Time | Visa Success Rate |
|---------|----------------|----------------------|---------------------|-------------------|
| USA | 450 | +15% | 65 days | 88% |
| UK | 380 | +22% | 45 days | 95% |
| Canada | 320 | +30% | 55 days | 92% |
| Australia | 280 | -5% | 40 days | 97% |
| Germany | 50 | +100% | 60 days | 90% |

**Insights:**
- Canada fastest growing (+30% YoY)
- Australia declining (-5%) - investigate why
- Germany emerging market (small but doubled)
- **Recommendation:** Develop Canada specialization, investigate Australia decline

**Map Visualization:** Heatmap of student sources (darker = more students)

---

**Report 9: Customer Lifetime Value (LTV) Analysis**

**Description:** Understand long-term value of students and optimize acquisition strategies.

**Cohort Analysis (Students Enrolled in 2024):**
| Cohort Month | Students | Avg Initial Fee | Avg Add-on Services | Avg Referrals | Total LTV |
|--------------|----------|-----------------|---------------------|---------------|-----------|
| Jan 2024 | 38 | ৳ 1,20,000 | ৳ 15,000 | 0.5 | ৳ 1,42,500 |
| Feb 2024 | 42 | ৳ 1,25,000 | ৳ 18,000 | 0.7 | ৳ 1,51,750 |
| ... | ... | ... | ... | ... | ... |
| **2024 Average** | **450** | **৳ 1,22,000** | **৳ 16,000** | **0.6** | **৳ 1,46,000** |

**LTV Components:**
- Initial Service Fee: ৳ 1,22,000 (84%)
- Add-on Services: ৳ 16,000 (11%) - Visa extensions, additional applications, IELTS prep
- Referral Value: ৳ 8,000 (5%) - 0.6 referrals × ৳ 1,22,000 × 10% attribution

**Customer Acquisition Cost (CAC):** ৳ 8,500
**LTV:CAC Ratio:** 17.2:1 (excellent - target is 3:1+)
**Payback Period:** 0.7 months (very fast)

**Insights:**
- High LTV justifies aggressive customer acquisition spend
- Referrals contribute 5% to LTV - strengthen referral program
- Add-on services contribute 11% - upsell opportunity

---

**Report 10: Predictive Revenue Forecast (Next 3 Months)**

**Description:** Data-driven forecast of expected revenue based on current pipeline.

**Methodology:**
- Uses historical conversion rates at each funnel stage
- Applies to current pipeline (leads, visitors, applications in progress)
- Accounts for seasonality (intake cycles)

**Forecast:**
| Month | Predicted Students | Predicted Revenue | Confidence |
|-------|-------------------|-------------------|------------|
| February 2025 | 48 | ৳ 55L | High (85%) |
| March 2025 | 52 | ৳ 62L | Medium (70%) |
| April 2025 | 45 | ৳ 52L | Low (60%) |
| **Q1 Total** | **145** | **৳ 1.69Cr** | **Medium (72%)** |

**Pipeline Strength:**
- Strong: 380 qualified leads (enough for 48-52 enrollments)
- Appointments Scheduled: 180 (conversion rate 50% = 90 students over 3 months)
- Applications in Progress: 250 (90% success = 225 offers = revenue in next 2-3 months)

**Seasonality Adjustment:**
- Feb-Mar: High season (Spring intake applications)
- April: Slowdown expected (post-intake dip)

**Scenario Analysis:**
- **Best Case (+20%):** ৳ 2.03Cr (if conversion rates improve)
- **Base Case:** ৳ 1.69Cr (current trends continue)
- **Worst Case (-20%):** ৳ 1.35Cr (if market softens)

**Chart:** Line chart with confidence intervals (shaded area)

**Use:** Cash flow planning, hiring decisions, inventory management

---

### 3.3 Student Reports (Sample - 5 Key Reports)

**Report 1: Student Master List**

**Description:** Comprehensive list of all students with key details.

**Columns (Customizable):**
- Student Code, Name, Email, Phone
- Branch, Destination Country, Intake
- Enrollment Date, Student Status, Current Stage
- Service Fee, Amount Paid, Amount Due
- Primary Counselor, Application Manager
- Visa Status, Visa Approval Date
- University, Course

**Filters:**
- Date Range (enrollment date)
- Branch, Destination Country, Intake, Status, Stage
- Counselor, Application Manager
- Payment Status (Paid, Partially Paid, Overdue)

**Actions:**
- Export: Excel, CSV, PDF
- Send Email: Bulk email to filtered students
- Bulk Update: Change stage, assign pod (for selected students)

**Total Records:** Shows total students matching filters (e.g., 1,250 students)

---

**Report 2: Student Visa Success Rate Analysis**

**Description:** Detailed breakdown of visa outcomes.

**Overall Metrics:**
- Total Applications (This Year): 1,200
- Visa Approved: 1,104 (92%)
- Visa Rejected: 72 (6%)
- Pending/In Process: 24 (2%)

**By Country:**
| Country | Applications | Approved | Rejected | Success Rate | Avg Processing Time |
|---------|--------------|----------|----------|--------------|---------------------|
| Australia | 280 | 272 | 8 | 97.1% | 40 days |
| UK | 380 | 361 | 19 | 95.0% | 45 days |
| Canada | 320 | 294 | 26 | 91.9% | 55 days |
| USA | 220 | 177 | 43 | 80.5% | 65 days |

**Insights:**
- USA has lowest success rate (80.5%) - investigate common rejection reasons
- Australia has highest success rate (97.1%) and fastest processing
- UK and Canada performing well (>90%)

**Rejection Reason Analysis (for USA):**
| Reason | Count | % of Rejections |
|--------|-------|-----------------|
| Financial Insufficiency | 18 | 42% |
| Incomplete Documentation | 12 | 28% |
| Intent to Immigrate (Section 214b) | 8 | 19% |
| Academic Qualification Issues | 5 | 12% |

**Actionable Insight:** 42% of USA rejections due to financial insufficiency - improve financial counseling and documentation for USA applicants

**By Counselor:**
| Counselor | Applications | Visa Success Rate |
|-----------|--------------|-------------------|
| Sadia Islam | 120 | 95% |
| Fahim Ahmed | 100 | 93% |
| Rahim Khan | 80 | 88% |

**Identify:** Rahim Khan has lower success rate - provide additional training or pair with senior counselor

---

**Report 3: Student Revenue Recognition Report**

**Description:** Track when revenue should be recognized based on milestones (for accrual accounting).

**Structure (Milestone-Based Recognition):**
| Student Code | Name | Total Fee | Recognized to Date | Pending Recognition | Next Milestone | Expected Recognition Date |
|--------------|------|-----------|-------------------|---------------------|----------------|---------------------------|
| STD-DKA-2025-0089 | Rahim Ahmed | ৳ 1,50,000 | ৳ 45,000 (30%) | ৳ 1,05,000 | Offer Received (40%) | 15 Feb 2025 (Est.) |
| STD-DKA-2025-0088 | Sadia Khan | ৳ 1,20,000 | ৳ 1,20,000 (100%) | ৳ 0 | - | Fully Recognized |

**Milestones (Configured in Settings):**
- Enrollment: 30% recognized
- University Offer: 40% recognized
- Visa Approval: 30% recognized

**Summary:**
- Total Revenue (Contracts): ৳ 1.5Cr (from all active students)
- Recognized to Date: ৳ 90L (60%)
- Deferred Revenue: ৳ 60L (40%) - liability on balance sheet
- Expected Recognition This Month: ৳ 25L (from pending milestones)

**Use:** Accurate financial reporting, GAAP compliance

---

**Report 4: Student Retention & Dropout Analysis**

**Description:** Identify students who withdrew and analyze reasons.

**Summary:**
- Total Students Enrolled (This Year): 1,200
- Active/Completed: 1,150 (95.8%)
- Withdrawn/Dropped Out: 50 (4.2%)

**Dropout Reasons:**
| Reason | Count | % |
|--------|-------|---|
| Financial Constraints | 18 | 36% |
| Changed Mind / Lost Interest | 12 | 24% |
| Visa Rejected (After Multiple Attempts) | 8 | 16% |
| Switched to Competitor | 7 | 14% |
| Family Issues | 5 | 10% |

**Dropout Timing:**
| Stage at Dropout | Count | Avg Refund Issued |
|------------------|-------|-------------------|
| Document Collection | 15 | ৳ 80,000 |
| University Application | 20 | ৳ 50,000 |
| Post-Offer, Pre-Visa | 10 | ৳ 20,000 |
| Post-Visa Rejection | 5 | ৳ 10,000 |

**Financial Impact:**
- Potential Revenue Lost: ৳ 60L (50 students × ৳ 1.2L avg)
- Refunds Issued: ৳ 28L
- Net Revenue Lost: ৳ 32L

**Insights:**
- 36% dropout due to financial constraints - offer payment plans or financial aid info earlier
- 14% switched to competitor - improve service differentiation and retention

**Retention Strategies:**
- Identify at-risk students early (e.g., payment delays, communication drop-off)
- Proactive counseling and support
- Flexible payment options

---

**Report 5: Student Satisfaction Survey Results**

**Description:** Post-service survey feedback analysis.

**Survey Response Rate:**
- Surveys Sent (to Alumni): 500
- Responses Received: 300 (60% response rate)

**Net Promoter Score (NPS):** 68
- Promoters (9-10): 216 (72%)
- Passives (7-8): 60 (20%)
- Detractors (0-6): 24 (8%)
- Calculation: (72% - 8%) = 64 NPS (Note: Typo above, should be 64, not 68, or recalculate)

**Satisfaction Ratings (1-5 scale):**
| Aspect | Avg Rating |
|--------|------------|
| Overall Service Quality | 4.6/5 |
| Counselor Expertise | 4.7/5 |
| Communication & Responsiveness | 4.5/5 |
| Application Process Support | 4.6/5 |
| Visa Preparation | 4.4/5 |
| Value for Money | 4.3/5 |

**Common Positive Feedback (Top Themes):**
1. "Excellent counselor support, always available" (82 mentions)
2. "Fast visa approval, smooth process" (67 mentions)
3. "Detailed guidance on documents" (54 mentions)

**Common Negative Feedback (Top Themes):**
1. "High service fees compared to competitors" (15 mentions)
2. "Slow response sometimes via email" (12 mentions)
3. "Lack of follow-up after visa approval" (8 mentions)

**Actionable Insights:**
- Strength: Counselor support is highly rated - maintain and promote
- Concern: Price sensitivity - justify value or introduce budget tiers
- Improvement: Email response time - set SLA (24-hour response guarantee)
- Opportunity: Post-visa follow-up - create alumni engagement program

---

### 3.4 Financial Reports (Already covered extensively in Response 6-B)

**Quick Reference:**
- P&L Statement
- Cash Flow Statement
- Invoice Aging Report
- Revenue by Service Type
- Expense Summary Report
- Commission Reports
- Tax/VAT Reports
- Bank Reconciliation Reports

(Details in Response 6-B, Section 11)

---

### 3.5 HR Reports (Already covered in Response 7-B)

**Quick Reference:**
- Employee Master List
- Attendance Reports (Monthly, Late Arrivals, Overtime)
- Leave Utilization Report
- Payroll Summary
- Provident Fund Reports
- Performance Review Reports
- Turnover/Resignation Analysis
- Recruitment Pipeline Report

(Details in Response 7-B, Section 9)

---

## 4. CUSTOM REPORT BUILDER

### 4.1 Report Builder Interface

**Page:** Reports → Custom Reports → "Build New Report"

**Builder Layout: Step-by-Step Wizard**

**Step 1: Select Data Source**

**Choose Entity:**
- Radio buttons with icons:
  - 📋 Leads
  - 👥 Visitors
  - 🎓 Students
  - 📄 Applications
  - 💰 Invoices
  - 💵 Payments
  - 💼 Expenses
  - 👤 Employees
  - 📧 Communications
  - ✅ Tasks

**Join Related Data (Advanced):**
- Checkbox: "Include related data"
- If Students selected: Options to join:
  - ✓ Applications (student's applications)
  - ✓ Invoices (student's invoices)
  - ✓ Payments (student's payments)
  - ✓ Communications (emails/SMS to student)
  - ✓ Pod Members (stewardship data)
- Allows cross-entity reporting (e.g., "Students with their payment history")

**Step 2: Select Columns**

**Available Fields Panel (Left):**
- All fields of selected entity, organized by category
- For Students:
  - **Basic Info:** Student Code, First Name, Last Name, Email, Phone
  - **Academic:** Highest Education, Institution, GPA, English Test Score
  - **Application Info:** Destination Country, Intake, Course Level, University
  - **Dates:** Enrollment Date, Expected Departure, Actual Departure
  - **Financial:** Total Service Fee, Amount Paid, Amount Due, Payment Status
  - **Status:** Student Status, Current Stage
  - **Stewardship:** Primary Counselor, Application Manager, Pod Members
  - If joined Applications: Application Status, University Name, Offer Received, etc.

**Selected Columns Panel (Right):**
- Drag fields from left to right
- Reorder by dragging
- Column settings (click gear icon):
  - Display Name: Rename column header
  - Format: For dates (DD/MM/YYYY), numbers (currency, percentage)
  - Aggregate: For numeric fields (Sum, Average, Count, Min, Max)
  - Conditional Formatting: Color-code based on value (e.g., Amount Due > 0 = Red)

**Quick Templates:**
- "Select All" button
- "Select Commonly Used Fields" (pre-selects top 10 fields)
- "Load from Template" (import column selection from saved report)

**Step 3: Apply Filters**

**Filter Builder (Visual Query Builder - same as Segment Builder):**

**Add Condition:**
- Field: Dropdown (all fields)
- Operator: Context-aware (equals, contains, >, <, between, is null, is not null, etc.)
- Value: Input (text, number, date picker, dropdown for predefined values)

**Example Filters:**
- Destination Country equals "USA"
- AND Intake equals "Fall 2025"
- AND Student Status in ["Active", "Application in Progress"]
- AND Enrollment Date is between 1 Jan 2025 and 31 Jan 2025

**Condition Groups:**
- Add Group button (for complex AND/OR logic)
- Example:
  ```
  (Destination Country = "USA" AND Intake = "Fall 2025")
  OR
  (Destination Country = "UK" AND Intake = "Spring 2026")
  ```

**Dynamic Filters (Parameters):**
- Checkbox: "Make this filter dynamic"
- When running report, user prompted to enter value
- Use case: Create one report template, filter by different countries each time

**Step 4: Group & Aggregate**

**Group By:**
- Select fields to group by (e.g., Destination Country, Intake, Branch)
- Creates summary rows

**Example:**
- Group By: Destination Country
- Result: One row per country with aggregated data

**Aggregations:**
- For each numeric column, select aggregation:
  - Count (count of students)
  - Sum (total service fee)
  - Average (avg payment)
  - Min, Max
- Example: Group by Country, Sum of Total Service Fee, Count of Students

**Result Preview:**
| Destination Country | Student Count | Total Revenue |
|---------------------|---------------|---------------|
| USA | 18 | ৳ 21,60,000 |
| UK | 15 | ৳ 18,00,000 |
| Canada | 12 | ৳ 14,40,000 |
| **Total** | **45** | **৳ 54,00,000** |

**Step 5: Sort & Limit**

**Sort Order:**
- Add Sort Rule: Select column, Order (Ascending/Descending)
- Multiple sort levels (primary, secondary, tertiary)
- Example: Sort by Destination Country (A-Z), then by Enrollment Date (newest first)

**Limit Results:**
- Top N Results: Input (e.g., Top 10 Students by Revenue)
- Or: No limit (show all matching records)

**Step 6: Visualization (Optional)**

**Add Chart:**
- Chart Type: Dropdown
  - Table Only (no chart)
  - Bar Chart
  - Column Chart
  - Line Chart
  - Pie Chart
  - Donut Chart
  - Area Chart
  - Stacked Bar
  - Grouped Bar

**Chart Configuration (if chart selected):**
- X-Axis: Select field (e.g., Destination Country)
- Y-Axis: Select metric (e.g., Student Count, Total Revenue)
- Series: (for multi-series charts) Select field (e.g., Intake - shows Fall 2025 vs Spring 2026 side-by-side)
- Colors: Palette selector or custom colors
- Labels: Show data labels on chart (Yes/No)
- Legend: Position (Top, Bottom, Left, Right, None)

**Preview Chart:**
- Real-time preview updates as configuration changes
- Shows sample data

**Step 7: Review & Save**

**Report Summary:**
- Data Source: Students (with Invoices)
- Filters: Destination Country = USA, Enrollment Date = January 2025
- Columns: 8 selected
- Grouping: By Destination Country
- Chart: Bar chart (Student Count by Country)
- Estimated Rows: 45 (based on current data)

**Report Settings:**
- Report Name: Input (e.g., "USA Students - January 2025")
- Description: Text area
- Category: Dropdown (Student Reports, Financial, Custom)
- Visibility: Private / Shared with Roles / Public
  - If Shared: Select roles (Branch Manager, Counselor, etc.)
- Schedule: Checkbox "Run automatically"
  - If checked:
    - Frequency: Daily, Weekly, Monthly
    - Day & Time: Selectors
    - Email To: Multi-select users
    - Format: PDF, Excel, Both

**Actions:**
- Save & Run Now: Saves report and executes immediately
- Save as Draft: Saves for later editing
- Cancel

**On Save & Run:**
1. Report configuration saved in `saved_reports` table
2. Query executed against database
3. Results rendered (table + chart if configured)
4. "Report Generated Successfully" message
5. Redirected to report results page

---

### 4.2 Running & Viewing Custom Reports

**Page:** Reports → Custom Reports → {Report Name}

**Report Display:**

**Header:**
- Report Name
- Last Run: 5 minutes ago
- Actions:
  - Refresh (re-run report with latest data)
  - Edit (modify report configuration)
  - Export (Excel, PDF, CSV)
  - Schedule (set up automated runs)
  - Share (send link to colleagues)
  - Duplicate (create copy to modify)
  - Delete

**Filters Panel (if dynamic filters configured):**
- Prompt inputs for dynamic filter values
- Example: "Select Destination Country: [Dropdown]"
- "Apply Filters" button → Re-runs report

**Results Table:**
- Displays data in table format
- Pagination: 50 rows per page (configurable: 25, 50, 100, All)
- Sortable columns: Click header to sort
- Search: Quick search box (filters visible rows)
- Export: Button to export current view

**Chart (if configured):**
- Rendered above or beside table
- Interactive: Hover for tooltips, click legend to toggle series
- Full-screen mode: Expand chart to full screen

**Summary Row (if aggregations):**
- Totals row at bottom (or top) of table
- Shows: Total Count, Sum, Average as configured

**Drill-Down (Advanced Feature):**
- Click any row to see underlying records
- Example: In grouped report showing "USA: 18 students", click to see list of those 18 students
- Opens modal or new page with detail view

**Schedule Management:**
- "Schedule This Report" button
- Configure frequency, recipients, format
- View scheduled reports: Reports → Scheduled → Shows all scheduled reports with next run time

## System Configuration, Monitoring & Administration

---

## 5. DATA IMPORT/EXPORT SYSTEMS

### 5.1 Bulk Data Import Architecture

**Purpose:** Enable agencies to migrate existing data from spreadsheets, legacy systems, or perform bulk operations without manual entry.

**import_jobs** Table

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable)
- `import_code` (IMP-LEADS-2025-001)
- `import_type` (Leads, Students, Employees, Invoices, Attendance, Universities, Courses)
- `import_method` (CSV Upload, Excel Upload, API, Manual Entry)
- `file_path` (uploaded file location)
- `original_filename`

**Import Configuration:**
- `column_mapping` (JSON - maps file columns to system fields)
- `import_options` (JSON - skip duplicates, update existing, validation rules)
- `validation_rules` (JSON - required fields, format checks)

**Processing Status:**
- `status` (Pending, Validating, Processing, Completed, Failed, Partially Completed)
- `total_rows`, `processed_rows`, `successful_rows`, `failed_rows`
- `started_at`, `completed_at`, `processing_time_seconds`

**Results:**
- `success_log` (JSON array - successfully imported records with IDs)
- `error_log` (JSON array - failed rows with error reasons)
- `error_file_path` (CSV of failed rows for user to fix and re-upload)

**Metadata:**
- `imported_by_user_id`, `created_at`, `updated_at`

### 5.2 Lead Import Workflow

**Page:** Leads → Import Leads

**Step 1: Download Template**

**Template Options:**
- "Download CSV Template" button
- "Download Excel Template" button

**Template Structure (CSV/Excel):**
```
first_name*, last_name*, email*, phone*, whatsapp_number, city, country, highest_education, interested_countries, interested_intake, interested_course_level, interested_field, lead_source, notes

(* = Required fields)

Example Row:
Rahim,Ahmed,rahim@email.com,01712345678,01712345678,Dhaka,Bangladesh,Bachelor's,"USA,Canada",Fall 2025,Master's,Computer Science,Education Fair,Met at Dhaka University fair
```

**Template includes:**
- Header row with field names
- Sample data rows (2-3 examples)
- Instructions sheet (in Excel): Field descriptions, valid values, format requirements
- Validation sheet (in Excel): Dropdown lists for countries, education levels, etc.

**Step 2: Prepare Your Data**

**Instructions Displayed:**
1. Fill the template with your lead data
2. Required fields must be filled (marked with *)
3. Use exact values for dropdowns (e.g., "USA" not "United States")
4. For multi-value fields (interested_countries), use comma-separated: "USA,UK,Canada"
5. Date format: DD/MM/YYYY
6. Phone format: 01712345678 (without country code for Bangladesh)
7. Save as CSV or keep as Excel (.xlsx)

**Common Pitfalls Warning:**
- ⚠️ Don't use special characters in names (é, ñ, etc.) - may cause encoding issues
- ⚠️ Ensure email format is valid (contains @)
- ⚠️ Phone numbers should be 11 digits for Bangladesh

**Step 3: Upload File**

**Upload Interface:**
- Drag-and-drop zone: "Drag your CSV/Excel file here or click to browse"
- File size limit: 10 MB (approx. 50,000 rows)
- Supported formats: .csv, .xlsx, .xls
- Progress bar during upload

**After Upload:**
- File validated (format check, size check)
- Preview: First 10 rows displayed in table
- Row count: "Your file contains 1,234 rows"

**Step 4: Map Columns (if not using template)**

**If file doesn't match template exactly:**

**Visual Column Mapper:**
- Left column: File columns (auto-detected from first row)
  - Column 1: "Full Name"
  - Column 2: "Email Address"
  - Column 3: "Mobile"
  - Column 4: "Country Preference"
  - Column 5: "Notes"

- Right column: System fields
  - Dropdowns to map:
    - "Full Name" → Map to: Dropdown (first_name + last_name split, first_name only, last_name only, ignore)
    - "Email Address" → Map to: email
    - "Mobile" → Map to: phone
    - "Country Preference" → Map to: interested_countries
    - "Notes" → Map to: notes

**Special Mapping Options:**
- **Name Splitting:** 
  - "Full Name" column contains "Rahim Ahmed"
  - Option: "Split into first_name and last_name"
  - Preview: first_name = "Rahim", last_name = "Ahmed"
- **Array Conversion:**
  - "Country Preference" = "USA, UK"
  - Option: "Convert to array (split by comma)"
  - Result: interested_countries = ["USA", "UK"]
- **Default Values:**
  - If file missing a required field (e.g., lead_source)
  - Set default: lead_source = "Import" or specific value

**Preview Mapped Data:**
- Shows how first 5 rows will be imported after mapping
- Highlights errors (missing required fields, invalid formats)

**Step 5: Configure Import Options**

**Duplicate Handling:**
- Radio buttons:
  - **Skip Duplicates:** If email/phone exists, skip this row (default)
  - **Update Existing:** If email/phone exists, update existing lead with new data
  - **Create Anyway:** Import as new lead even if duplicate (not recommended)

**Duplicate Detection Method:**
- Checkbox: Match by Email
- Checkbox: Match by Phone
- (Either or both can be selected)

**Validation Options:**
- **Strict Mode:** Reject entire import if any row fails validation (recommended for first-time imports)
- **Lenient Mode:** Import valid rows, skip invalid ones (generates error report)

**Assignment:**
- Assign imported leads to: Dropdown
  - Default Intake Pod (from branch settings)
  - Specific User (select)
  - Round Robin (distribute among selected users)
  - Don't Assign (manual assignment later)
- Branch: Dropdown (if multi-branch agency, which branch do these leads belong to?)
- Lead Source: Dropdown (Education Fair, Import, Other) or "Use value from file"

**Notification:**
- Checkbox: "Notify assigned users" (send email notification about new leads)

**Step 6: Validate & Preview**

**Click "Validate Import" button:**

**Validation Process (runs in background, shows progress bar):**
1. Check required fields present
2. Validate email formats (regex check)
3. Validate phone formats
4. Check for duplicates (if skip duplicates selected)
5. Validate dropdown values (country codes, education levels)
6. Check data types (dates are valid dates, etc.)

**Validation Results:**
- ✅ **Valid Rows:** 1,180 (95.6%)
- ❌ **Invalid Rows:** 54 (4.4%)
- **Ready to Import:** 1,180 rows

**Error Summary Table:**
| Row # | Error | Field | Value | Suggested Fix |
|-------|-------|-------|-------|---------------|
| 23 | Invalid email format | email | "rahim.email.com" | Add @ symbol |
| 45 | Missing required field | phone | - | Provide phone number |
| 67 | Invalid country | interested_countries | "United States" | Use "USA" |
| 89 | Duplicate detected | email | "sadia@email.com" | Will be skipped |

**Actions:**
- "Download Error Report" → CSV with only failed rows for fixing
- "Proceed with Valid Rows" → Import 1,180 valid rows, skip 54 invalid
- "Cancel Import" → Fix errors and re-upload

**Step 7: Import Execution**

**Click "Start Import" button:**

**Processing:**
- Background job queued (large imports don't block UI)
- Progress indicator: "Importing... 234 / 1,180 rows (20%)"
- Real-time updates via WebSocket or polling
- Estimated time remaining: "~3 minutes"

**During Import (for each row):**
1. Create lead record
2. Apply column mapping
3. Set default values (branch, lead_source, status = "New")
4. Create stewardship (if assignment configured)
5. Log in success_log or error_log
6. Increment counters

**After Completion:**
- Status: Completed
- Summary:
  - Total Rows: 1,180
  - Successfully Imported: 1,175 (99.6%)
  - Failed: 5 (0.4%) - due to database errors (unexpected issues)
- Success notification: "Import completed! 1,175 leads imported successfully."
- Email sent to importer with detailed report

**Import Results Page:**
- Success: List of created lead IDs (LD-00345, LD-00346, ...)
  - Click to view lead
- Errors: List of failed rows with reasons
  - "Row 567: Database error - duplicate email constraint"
- Actions:
  - "View Imported Leads" → Filtered lead list (created_at = today, created_by = import job)
  - "Download Full Report" → Excel with all results
  - "Import More Leads" → Start new import

**Step 8: Post-Import Actions**

**Automatic Triggers (if workflows configured):**
- "Lead Created" event fires for each imported lead
- Workflows execute (e.g., send welcome email, assign to pod, create tasks)
- Can be disabled: Checkbox during import "Skip workflow triggers for this import" (for bulk migrations)

**Audit Trail:**
- All imported leads tagged: source_details = {import_job_id: IMP-LEADS-2025-001}
- Activity log: "Lead imported from file 'education_fair_contacts.csv' by User X"

### 5.3 Student Import Workflow

**Similar to Lead Import, with Student-specific fields:**

**Template Fields:**
- Personal: first_name*, last_name*, email*, phone, date_of_birth, gender, nid_or_passport_number
- Academic: highest_education, institution_name, graduation_year, gpa, english_test_type, english_test_score
- Application: destination_country*, intake_season*, intake_year*, course_level, preferred_field
- Service: service_type, enrollment_date*, total_service_fee*
- Financial: payment_status, amount_paid, amount_due
- Stewardship: primary_counselor_email (system looks up user by email and assigns)

**Additional Validation:**
- Enrollment date cannot be in future
- Total service fee > 0
- Amount paid ≤ Total service fee
- If primary_counselor_email provided, user must exist in system

**Post-Import:**
- Student codes auto-generated (STD-DKA-2025-0001, STD-DKA-2025-0002, ...)
- Student portal accounts auto-created (if email provided)
- Activation emails sent (optional, can be disabled for bulk imports)

### 5.4 Employee Import Workflow

**Use Case:** Migrate employee data from previous HR system or Excel.

**Template Fields:**
- Personal: first_name*, last_name*, email*, phone, date_of_birth, gender, nid_number
- Employment: branch_code*, role*, designation*, joining_date*, employment_status*
- Salary: basic_salary, hra, medical_allowance, conveyance_allowance
- Bank: bank_name, bank_account_number, bank_branch

**Special Handling:**
- Employee codes auto-generated based on branch
- Roles validated (must match existing role slugs: counselor, tele_counselor, etc.)
- Salary structures created automatically
- No auto-login creation (for security) - admin must activate accounts manually
- No welcome email sent (to avoid confusion during bulk migration)

**Post-Import Actions:**
- Admin reviews imported employees
- Activates accounts individually: "Send Welcome Email & Credentials"

### 5.5 Attendance Import (from Biometric Devices)

**(Already covered in Response 7-A, Section 3.5 - Biometric Device Integration)**

**Quick Summary:**
- Export attendance data from biometric device (CSV)
- Upload to Meridian
- Map columns: Employee ID, Date, Punch In Time, Punch Out Time
- Validate and import
- Attendance records created, linked to employees

### 5.6 University & Course Import

**Use Case:** Bulk populate university database.

**Template Fields:**
- University: name*, country*, city*, website, ranking_qs, is_partner, commission_rate
- Course: course_name*, course_level*, field_of_study, duration_years, tuition_fee, intake_seasons

**Special Feature:**
- Nested import: One Excel file, two sheets
  - Sheet 1: Universities
  - Sheet 2: Courses (with university_name column to link)
- System matches courses to universities by name
- Creates relationships automatically

### 5.7 Data Export System

**Purpose:** Extract data for analysis, reporting, archiving, or migration.

**Export Options (Available throughout the system):**

**1. Quick Export (from List Views):**
- Every list view (Leads, Students, Invoices, etc.) has "Export" button
- Dropdown: Export Current View (visible rows) / Export All (matching filters)
- Format: CSV, Excel, PDF
- Applies current filters and sorting
- Columns: All visible columns or select specific

**Example (Student List):**
- Applied filters: Branch = Dhaka, Status = Active, Enrollment Date = Jan 2025
- Click Export → Excel
- File generated: students_dhaka_active_jan2025.xlsx
- Contains: All filtered students with all visible columns
- Download starts automatically

**2. Advanced Export (Custom Selection):**
- "Advanced Export" button → Opens modal
- **Select Columns:** Checkboxes for all available fields (including hidden ones)
  - Nested checkboxes: "Select All Personal Info", "Select All Financial Fields"
- **Format Options:**
  - Include headers: Yes/No
  - Date format: DD/MM/YYYY, MM/DD/YYYY, YYYY-MM-DD
  - Number format: 1,50,000 or 150,000 or 150000
- **Export Settings:**
  - Max rows: Input (prevent accidental export of 100,000 rows crashing Excel)
  - Include audit info: Checkbox (created_by, created_at, updated_at)
- **Generate Export**

**3. Scheduled Exports (Automation):**
- Settings → Data Management → Scheduled Exports
- Create scheduled export:
  - Entity: Students
  - Filters: Active students only
  - Columns: All or specific
  - Schedule: Daily at 11 PM, Weekly on Sunday, Monthly on 1st
  - Format: CSV
  - Delivery: Email to finance@agency.com, Upload to FTP (optional)
- Use case: Daily export of active students for backup, weekly export for external accountant

**4. Bulk Export (All Data - Full Backup):**
- Settings → Data Management → Full Data Export
- "Export Entire Database" button
- **Confirmation warning:** "This will export ALL data from your account. This may take several minutes for large datasets."
- Export includes:
  - All leads, students, employees, invoices, payments, expenses (all primary entities)
  - Relationships preserved (stewardships, comments, documents metadata)
  - Configuration data (settings, custom fields, workflows)
- Format: 
  - Multiple CSV files in ZIP (one CSV per table)
  - Or: Single Excel file with multiple sheets
  - Or: JSON dump (for technical users/migration)
- Excludes: 
  - Uploaded files (too large) - separate download option
  - System logs (too large) - separate download
- Use case: Annual backup, migration to another system, compliance audit

**Export Security:**
- All exports logged in audit trail
- Sensitive data exports require additional authentication (re-enter password)
- Exports > 10,000 rows require manager approval (configurable)
- Exported files auto-deleted from server after 7 days (user must download)

---

## 6. SYSTEM HEALTH & MONITORING

### 6.1 System Health Dashboard

**Page:** Settings → System → Health Dashboard (Admin only)

**Purpose:** Real-time overview of system performance, resource usage, and potential issues.

**Layout: Monitoring Cards**

**Card 1: System Status**
- **Overall Health:** 🟢 Healthy / 🟡 Warning / 🔴 Critical
  - Calculated from: Uptime, error rate, response time, queue health
- **Uptime:** 99.8% (Last 30 days)
  - Current uptime: 15 days, 4 hours (since last restart)
- **Last Incident:** 10 Jan 2025 - Database connection timeout (resolved in 5 min)
- **Current Version:** Meridian Unison v1.2.5
- **Last Updated:** 15 Jan 2025

**Card 2: Performance Metrics**
- **Avg Response Time:** 285ms (target: < 500ms)
  - Trend: 📈 +15ms vs. last week (investigate if continues)
- **Peak Response Time (Last 24h):** 1,250ms (at 10:30 AM - likely heavy report generation)
- **Slowest Endpoints (Last 24h):**
  1. /reports/executive-summary: 2.3s avg
  2. /students/export: 1.8s avg
  3. /dashboard (Agency Owner): 850ms avg
- **Action:** Click endpoint to see detailed performance breakdown

**Card 3: Database Health**
- **Database Size:** 2.4 GB (of 50 GB allocated)
  - Growth rate: +150 MB/month
  - Projected full in: 26 months
- **Query Performance:**
  - Avg query time: 45ms
  - Slow queries (>1s): 12 queries (last 24h)
  - "View Slow Queries" link → Shows query text, execution time, frequency
- **Connections:**
  - Active: 8 / 100 (healthy)
  - Peak (Last 24h): 35
- **Indexes:** All tables indexed ✓
- **Optimization Status:** Last optimized 3 days ago
  - "Run Optimization Now" button (OPTIMIZE TABLE command)

**Card 4: Queue Health**
- **Job Queue Status:** 🟢 Healthy
- **Pending Jobs:** 23
  - Email Queue: 15 jobs
  - SMS Queue: 5 jobs
  - Report Generation: 2 jobs
  - Workflow Execution: 1 job
- **Processing Rate:** 45 jobs/minute
- **Failed Jobs (Last 24h):** 3
  - Email send failed (SMTP timeout): 2
  - SMS send failed (provider error): 1
  - "Retry Failed Jobs" button
- **Average Wait Time:** 8 seconds (time from queued to processing)

**Card 5: Storage Usage**
- **Total Storage Used:** 12.5 GB (of 100 GB allocated)
  - Documents: 10.2 GB (82%)
  - Database: 2.4 GB (19%)
  - Backups: 8.5 GB (separate allocation)
  - System Files: 1.5 GB
- **Breakdown by Type:**
  - Student Documents: 7.8 GB
  - Employee Documents: 1.2 GB
  - Invoice PDFs: 0.8 GB
  - Email Attachments: 0.4 GB
- **Storage Trend:** +500 MB/month
- **Projected Full In:** 14 months
- **Action:** "Cleanup Old Files" (archive/delete files >2 years old)

**Card 6: Error Monitoring**
- **Error Rate (Last 24h):** 0.15% (38 errors / 25,000 requests)
  - Target: < 0.5% (healthy)
- **Error Breakdown:**
  - 5xx Server Errors: 12 (0.05%)
  - 4xx Client Errors: 26 (0.10%)
- **Top Errors:**
  1. 500 Internal Server Error (8 occurrences) - "SMTP connection timeout"
  2. 404 Not Found (15 occurrences) - "Deleted resource access attempts"
  3. 403 Forbidden (10 occurrences) - "Unauthorized access attempts"
- **Action:** "View Error Logs" → Detailed error log viewer

**Card 7: Integration Health**
- **Active Integrations:** 8
- **Integration Status:**
  - ✅ Facebook Lead Ads: Healthy (last sync 5 min ago, 245/250 successful)
  - ✅ BulkSMSBD: Healthy (delivery rate 98%)
  - ✅ SSLCommerz Payment: Healthy (100% uptime)
  - ⚠️ SMTP Email: Warning (5% bounce rate - investigate)
  - ✅ Custom Webhook (Website Form): Healthy
- **Failed Requests (Last 24h):**
  - Facebook API: 5 (rate limit exceeded - normal)
  - SMTP: 12 (bounced emails)
- **Action:** Click integration to see detailed logs

**Card 8: User Activity**
- **Active Users (Right Now):** 15 users online
  - Agency Owner: 1
  - Branch Managers: 2
  - Counselors: 8
  - Other Staff: 4
- **Peak Concurrent Users (Last 24h):** 28 (at 10:30 AM)
- **Total Sessions (Last 24h):** 245
- **Avg Session Duration:** 2h 15m
- **Most Active Users (Today):**
  1. Sadia Islam - 4h 30m
  2. Fahim Ahmed - 3h 45m
  3. Rahim Khan - 3h 20m

**Card 9: Security Alerts**
- **Failed Login Attempts (Last 24h):** 8
  - 5 from same IP (103.15.x.x) - possible brute force attempt
  - "Block IP" button
- **Suspicious Activity:** None detected ✓
- **Last Security Scan:** 18 Jan 2025, 2:00 AM
  - Vulnerabilities: 0 critical, 0 high, 2 medium (patch available)
  - "View Security Report"

**Card 10: Scheduled Tasks Status**
- **Cron Jobs (Last 24h):**
  - ✅ Daily Backup: Completed at 2:00 AM (duration: 8 min)
  - ✅ Email Campaigns: 5 campaigns sent (1,245 emails)
  - ✅ Attendance Accrual: Completed at 12:01 AM
  - ✅ Invoice Overdue Check: Completed at 9:00 AM (flagged 12 invoices)
  - ✅ Leave Balance Update: Completed at 11:59 PM
  - ⚠️ External API Sync: Failed at 6:00 AM (retry successful at 6:15 AM)
- **Next Scheduled Tasks:**
  - Daily Backup: Today, 2:00 AM
  - Payroll Reminder: 25 Jan, 9:00 AM
  - Monthly Report Generation: 1 Feb, 12:00 AM

**Refresh Rate:**
- Auto-refreshes every 60 seconds
- "Pause Auto-Refresh" toggle
- "Refresh Now" button (manual refresh)

**Alerts & Notifications:**
- Critical issues trigger immediate email/SMS to admin
- Daily health summary email (if any warnings/errors)
- Weekly health report (comprehensive)

---

### 6.2 Application Performance Monitoring (APM)

**Page:** Settings → System → Performance

**Purpose:** Identify slow pages, optimize database queries, improve user experience.

**Section 1: Endpoint Performance**

**Table: Slowest Endpoints (Last 24 hours)**
| Endpoint | Avg Response Time | 95th Percentile | Max Time | Request Count | Slow Requests (>1s) |
|----------|-------------------|-----------------|----------|---------------|---------------------|
| POST /reports/custom/generate | 2,350ms | 4,200ms | 8,500ms | 45 | 35 (78%) |
| GET /students/export | 1,850ms | 3,100ms | 5,200ms | 23 | 18 (78%) |
| GET /dashboard (Owner) | 850ms | 1,200ms | 1,800ms | 120 | 8 (7%) |
| POST /invoices/bulk-send | 720ms | 1,050ms | 1,500ms | 15 | 3 (20%) |
| GET /leads (list) | 320ms | 450ms | 680ms | 1,234 | 0 (0%) |

**Actions:**
- Click endpoint → Drill-down analysis
  - Query breakdown (database time, PHP execution time, external API time)
  - Sample slow request details
  - Recommendations (add index, cache result, optimize query)

**Section 2: Database Query Performance**

**Table: Slowest Queries**
| Query | Avg Execution Time | Executions | Total Time | Optimization Needed |
|-------|-------------------|------------|------------|---------------------|
| SELECT * FROM students WHERE... (full table scan) | 850ms | 45 | 38.25s | ⚠️ Add index on `destination_country` |
| Complex JOIN (students + applications + invoices) | 620ms | 120 | 74.4s | ⚠️ Consider denormalization |
| Aggregation query (SUM revenue by branch) | 340ms | 200 | 68s | ✓ Already optimized |

**Recommendations:**
- System auto-suggests indexes to create
- "Apply Recommended Indexes" button (runs ALTER TABLE ADD INDEX)
- Warning: "Index creation may lock table for 1-2 minutes on large tables. Schedule during off-hours."

**Section 3: Memory Usage**
- **PHP Memory Usage:** 128 MB / 512 MB allocated (25%)
- **Peak Memory:** 256 MB (during large export)
- **Memory Leaks Detected:** None ✓

**Section 4: Cache Performance**
- **Cache Hit Rate:** 87% (good, target > 80%)
- **Cache Size:** 45 MB
- **Most Cached Items:**
  - Settings: 5 MB
  - Dropdown data (countries, roles): 2 MB
  - User permissions: 8 MB
  - Report results: 30 MB
- **Actions:**
  - "Clear All Cache" button
  - "Clear Specific Cache" (settings, views, routes, config)

---

### 6.3 Error Tracking & Debugging

**Page:** Settings → System → Error Logs

**Error Log Viewer:**

**Filters:**
- Date Range: Last 24 hours, Last 7 days, Last 30 days, Custom
- Log Level: All, Emergency, Alert, Critical, Error, Warning, Notice, Info, Debug
- Module: All, Authentication, Lead Management, Finance, HRM, Integrations, etc.
- User: All or specific user (errors during their session)
- Search: Keyword search in error message

**Error List Table:**
| Timestamp | Level | Message | User | URL | IP | Actions |
|-----------|-------|---------|------|-----|----|----|
| 20 Jan, 10:45:23 | Error | SMTP connection timeout after 30s | Sadia Islam | /campaigns/send | 103.15.x.x | View Details |
| 20 Jan, 09:30:12 | Warning | Slow query detected (>1s): SELECT FROM students... | System | /reports/generate | - | View Query |
| 20 Jan, 08:15:45 | Error | Payment gateway returned error: Invalid API key | - | /invoices/123/pay | 103.24.x.x | View Stack |

**Error Detail View (click "View Details"):**
- **Error Information:**
  - Error ID: ERR-2025-01-20-00345
  - Level: Error
  - Message: "SMTP connection timeout after 30 seconds"
  - Exception Class: Swift_TransportException
  - File: /vendor/swiftmailer/lib/classes/Swift/Transport/StreamBuffer.php:269
- **Context:**
  - User: Sadia Islam (Counselor, Dhaka Branch)
  - URL: https://agency.meridian.com/campaigns/send
  - Request Method: POST
  - IP Address: 103.15.12.45 (Dhaka, Bangladesh)
  - Browser: Chrome 120.0.0.0 / Windows 10
  - Timestamp: 20 Jan 2025, 10:45:23 AM
- **Request Data:**
  - POST parameters: {campaign_id: 25, recipients: [...]}
  - Session data: {user_id: 12, branch_id: 1}
- **Stack Trace:**
  - Full stack trace with file paths, line numbers
  - Click to expand each frame
  - Highlighting user code vs. vendor code
- **Similar Errors:**
  - "5 similar errors in last 24 hours"
  - Link to filtered view
- **Actions:**
  - Mark as Resolved (hides from active errors)
  - Ignore Future Occurrences (suppresses this error type)
  - Create Bug Report (if integrated with issue tracker)
  - Copy Error Details (for support ticket)

**Error Statistics:**
- Chart: Errors over time (last 7 days)
- Top 5 Most Frequent Errors
- Error Rate by Hour (identify peak error times)

---

## 7. BACKUP & RECOVERY SYSTEM

### 7.1 Automated Backup Configuration

**Page:** Settings → System → Backups

**Backup Strategy (3-2-1 Rule):**
- **3** copies of data (original + 2 backups)
- **2** different media types (local disk + cloud storage)
- **1** off-site backup (cloud)

**Backup Schedule Configuration:**

**Daily Backups:**
- **Frequency:** Every day at 2:00 AM (configurable time)
- **What's Backed Up:**
  - Database (full MySQL dump)
  - Uploaded files (documents, images, PDFs)
  - Configuration files (.env, custom configs)
  - Logs (last 7 days only, to save space)
- **Retention:** Keep last 7 daily backups (rolling)
- **Storage Location:**
  - Local: `/storage/backups/daily/`
  - Cloud: Uploaded to configured cloud storage (AWS S3, Google Cloud Storage, Dropbox, or local FTP)

**Weekly Backups:**
- **Frequency:** Every Sunday at 3:00 AM
- **What's Backed Up:** Same as daily
- **Retention:** Keep last 4 weekly backups (1 month)
- **Storage:** Local + Cloud

**Monthly Backups:**
- **Frequency:** 1st of every month at 4:00 AM
- **What's Backed Up:** Same as daily
- **Retention:** Keep last 12 monthly backups (1 year)
- **Storage:** Cloud only (to save local space)
- **Compression:** Higher compression for long-term storage

**Backup Configuration Form:**
- **Enable Automated Backups:** Toggle (On/Off)
- **Backup Time:** Time picker (select low-traffic time, typically 2-4 AM)
- **What to Include:**
  - Checkboxes: Database ✓, Files ✓, Logs ✓, Configuration ✓
- **Retention Policy:**
  - Daily: Dropdown (Keep last 7, 14, 30 days)
  - Weekly: Dropdown (Keep last 4, 8, 12 weeks)
  - Monthly: Dropdown (Keep last 12, 24, 36 months)
- **Cloud Storage Settings:**
  - Provider: Dropdown (AWS S3, Google Cloud Storage, Dropbox Business, FTP/SFTP, None)
  - If AWS S3:
    - Access Key ID: Input
    - Secret Access Key: Password input
    - Bucket Name: Input
    - Region: Dropdown
    - "Test Connection" button
  - If FTP/SFTP:
    - Host, Port, Username, Password
    - Directory Path
    - "Test Connection"
- **Notification:**
  - Email on Backup Completion: Checkbox ✓
  - Email on Backup Failure: Checkbox ✓ (critical)
  - Notification Email: Input (admin@agency.com)
- **Save Settings**

**Backup Monitoring:**
- Last Backup: 20 Jan 2025, 2:05 AM (Successful ✓)
- Duration: 8 minutes 23 seconds
- Size: 2.8 GB (compressed)
- Next Backup: 21 Jan 2025, 2:00 AM
- Backup History (Last 30 backups):
  - Table: Date, Type (Daily/Weekly/Monthly), Status, Size, Duration, Location, Actions

### 7.2 Manual Backup (On-Demand)

**Use Case:** Before major system update, data migration, or testing.

**Manual Backup Button:**
- "Create Backup Now" button (prominent, top-right)
- Confirmation: "This will create a full backup of your system. Continue?"
- Progress indicator: "Creating backup... 35% (Database exported, compressing files...)"
- Estimated time: 5-10 minutes (depending on data size)

**On Completion:**
- Success message: "Backup created successfully!"
- Backup details:
  - Backup ID: BKP-MANUAL-2025-01-20-001
  - Created: 20 Jan 2025, 11:45 AM
  - Size: 2.9 GB
  - Storage: Local + Cloud ✓
- Actions:
  - Download Backup (downloads ZIP file to local computer)
  - Delete Backup (if needed to free space)

### 7.3 Backup List & Management

**Page:** Settings → System → Backups → Backup History

**Backup List Table:**
| Backup ID | Date & Time | Type | Status | Size | Location | Actions |
|-----------|-------------|------|--------|------|----------|---------|
| BKP-DAILY-2025-01-20 | 20 Jan, 2:05 AM | Daily | Completed ✓ | 2.8 GB | Local + Cloud | Download / Restore / Delete |
| BKP-MANUAL-2025-01-19 | 19 Jan, 3:45 PM | Manual | Completed ✓ | 2.7 GB | Local + Cloud | Download / Restore / Delete |
| BKP-WEEKLY-2025-01-19 | 19 Jan, 3:00 AM | Weekly | Completed ✓ | 2.9 GB | Cloud Only | Download / Restore / Delete |
| BKP-DAILY-2025-01-18 | 18 Jan, 2:04 AM | Daily | Failed ✗ | - | - | View Error Log |

**Filters:**
- Type: All, Daily, Weekly, Monthly, Manual
- Status: All, Completed, Failed, In Progress
- Date Range: Last 7 days, Last 30 days, Last 90 days, All Time

**Storage Summary:**
- Total Backup Storage Used: 18.5 GB (Local: 8.5 GB, Cloud: 18.5 GB)
- Oldest Backup: 12 months ago (Monthly backup, Jan 2024)
- Quota: 50 GB / 100 GB allocated (18.5% used)

**Actions:**
- "Delete Old Backups" button (opens modal to select backups to delete, with warnings)
- "Cleanup Backups" (auto-deletes backups older than retention policy, frees space)

### 7.4 Restore Procedures

**Restore from Backup:**

**WARNING: CRITICAL OPERATION**
- Restoring a backup will **overwrite current data**
- All data created after the backup date will be **lost**
- This action **cannot be undone**
- Recommended: Create manual backup of current state before restore

**Restore Workflow:**

**Step 1: Select Backup**
- From Backup List, click "Restore" button on desired backup
- Confirmation modal: "⚠️ WARNING: You are about to restore from backup..."
- Display backup details:
  - Backup Date: 19 Jan 2025, 3:45 PM
  - Current Date: 20 Jan 2025, 11:00 AM
  - Data Loss Window: Last 19 hours 15 minutes
  - "I understand the risks" checkbox (required to proceed)

**Step 2: Restore Options**
- **Full Restore:** Everything (Database + Files)
- **Database Only:** Restore database, keep current files
- **Files Only:** Restore files, keep current database
- **Selective Restore (Advanced):**
  - Choose specific tables to restore (e.g., only restore `leads` table if corruption detected)
  - Choose specific file directories

**Step 3: Pre-Restore Backup**
- Checkbox: "Create backup of current state before restore" (strongly recommended, checked by default)
- If checked: System creates BKP-PREREST-2025-01-20-001 before proceeding

**Step 4: Confirmation**
- Final confirmation: "Type 'RESTORE' to confirm"
- Input field (must type exactly "RESTORE")
- "Restore Now" button (red, prominent)

**Step 5: Restore Execution**
- **Maintenance Mode Activated:** Site placed in maintenance mode (users see "System under maintenance" page)
- Progress indicator:
  1. Creating pre-restore backup... ✓ (2 min)
  2. Downloading backup from cloud... ✓ (3 min)
  3. Extracting backup archive... ✓ (1 min)
  4. Restoring database... 45% (truncating tables, importing data)
  5. Restoring files... (copying files to storage)
  6. Verifying data integrity... ✓
  7. Clearing cache... ✓
  8. Reactivating system... ✓
- Estimated time: 10-20 minutes (depending on backup size)

**Step 6: Post-Restore**
- **Success Message:** "Restore completed successfully!"
- **Verification:**
  - Database records count: Before: 12,345 students, After: 12,280 students (65 records from last 19 hours lost, as expected)
  - Files count: Before: 5,678 files, After: 5,650 files
- **Maintenance Mode Deactivated:** Site back online
- **Notifications:**
  - Email to all admins: "System restored from backup. Backup date: 19 Jan. Data after this date was lost."
  - In-app notification to all users: "System was restored from a backup. If you created data in the last 19 hours, it may be missing. Contact admin if you notice issues."
- **Audit Log:** Restore operation logged with details (who, when, which backup, what was lost)

**Post-Restore Checklist (Manual):**
- Verify critical data (recent students, invoices, payments)
- Check integrations (may need to re-authenticate APIs if tokens stored in DB)
- Test key workflows (create lead, convert to student, etc.)
- Inform staff about data loss window, ask them to re-enter any critical data from last 19 hours

---

### 7.5 Disaster Recovery Plan (DRP)

**Purpose:** Documented procedure for catastrophic failures.

**Page:** Settings → System → Disaster Recovery Plan (Read-Only Documentation)

**Disaster Scenarios:**

**Scenario 1: Database Corruption**
- **Symptoms:** Errors on all pages, "Table doesn't exist", query failures
- **Recovery Steps:**
  1. Activate maintenance mode
  2. Restore database from latest backup (Database Only restore)
  3. Verify data integrity
  4. Deactivate maintenance mode
  5. Monitor for 24 hours
- **Expected Downtime:** 15-30 minutes
- **Data Loss:** Minimal (since last backup, typically < 24 hours)

**Scenario 2: Server Failure / Hardware Issue**
- **Symptoms:** Site completely unreachable, 504 Gateway Timeout
- **Recovery Steps:**
  1. Spin up new server (cloud provider or backup server)
  2. Install fresh Meridian Unison
  3. Restore latest backup (Full Restore)
  4. Update DNS to point to new server
  5. Test thoroughly
- **Expected Downtime:** 1-4 hours (depending on DNS propagation)
- **Data Loss:** Since last backup (up to 24 hours if daily backups)

**Scenario 3: Ransomware / Security Breach**
- **Symptoms:** Data encrypted, ransom demand, unauthorized access detected
- **Recovery Steps:**
  1. Immediately disconnect server from network (prevent spread)
  2. Notify cyber security team / law enforcement
  3. DO NOT pay ransom
  4. Assess breach extent (which data compromised?)
  5. Provision clean server
  6. Restore from backup (oldest clean backup before infection)
  7. Change all passwords, API keys, secrets
  8. Notify affected users (students, employees) per data breach laws
  9. Implement additional security measures
- **Expected Downtime:** 4-24 hours
- **Data Loss:** Potentially significant (may need to restore from old backup)

**Scenario 4: Accidental Data Deletion**
- **Symptoms:** User reports "All my students disappeared", mass deletion
- **Recovery Steps:**
  1. Identify affected data (which table/records)
  2. Check if soft-deleted (can be restored without backup)
  3. If hard-deleted: Selective restore from backup (restore only affected table)
  4. Verify restored data doesn't conflict with current data
  5. Merge if necessary
- **Expected Downtime:** None (or minimal maintenance mode)
- **Data Loss:** None if backup recent

**Emergency Contacts:**
- **System Admin:** +880 1700-000000 (available 24/7)
- **Hosting Provider Support:** support@hostingprovider.com
- **Database Admin:** dba@agency.com
- **Cyber Security Consultant:** security@consultant.com

**Backup Contact Information:**
- Keep this DRP document offline (printed copy in secure location)
- In case of total system loss, this document guides recovery

---

## 8. ADDITIONAL SYSTEM CONFIGURATION

### 8.1 Email Configuration (SMTP Settings)

**Page:** Settings → Communication → Email Settings

**SMTP Configuration:**

**Email Provider:**
- Provider: Dropdown (Gmail, Outlook, SendGrid, Mailgun, Amazon SES, Custom SMTP)
- If Gmail selected (simplified config):
  - Gmail Address: Input (e.g., info@agency.com)
  - App Password: Password input (not regular password, Google App Password)
  - "Test Connection" button
- If Custom SMTP:
  - **SMTP Settings:**
    - Host: Input (e.g., mail.agency.com, smtp.gmail.com)
    - Port: Input (25, 465 for SSL, 587 for TLS)
    - Encryption: Dropdown (None, SSL, TLS) - Recommended: TLS
    - Username: Input (SMTP username, often same as email)
    - Password: Password input
  - **From Address:**
    - From Email: Input (info@agency.com)
    - From Name: Input (Meridian Consultancy)
  - **Test Email:**
    - Send test email to: Input (admin@agency.com)
    - "Send Test Email" button
    - Success: "Test email sent successfully! Check your inbox."
    - Failure: "Connection failed: {error message}"

**Email Sending Limits:**
- Max Emails per Hour: Input (default 500, to avoid being flagged as spam)
- Max Emails per Campaign: Input (default 5000, splits into batches if exceeded)
- Throttle: Checkbox "Throttle sending" (pause X seconds between each email to avoid spam filters)
  - Pause duration: Input (default 2 seconds)

**Email Tracking:**
- Track Email Opens: Checkbox ✓ (inserts tracking pixel)
- Track Link Clicks: Checkbox ✓ (wraps links with tracking URLs)
- Note: Tracking may not work if recipient's email client blocks images

**Bounce Handling:**
- Bounce Email Address: Input (bounces@agency.com - dedicated mailbox for bounce notifications)
- System periodically checks this mailbox, marks bounced emails
- Auto-suppress: Checkbox "Automatically suppress hard bounces" (don't send to bounced emails again)

**Email Queue:**
- Queue Driver: Dropdown (Database - default, Redis - faster for high volume)
- Max Attempts: Input (if email fails, retry X times, default 3)
- Retry Delay: Input (wait X minutes between retries, default 5)

**Save Settings**

---

### 8.2 SMS Provider Configuration

**Page:** Settings → Communication → SMS Settings

**SMS Provider Selection:**
- Provider: Dropdown (BulkSMSBD, SSL Wireless, Grameenphone MVAS, Nagad, Custom API)
- If BulkSMSBD (popular in Bangladesh):
  - **API Credentials:**
    - API Key: Password input
    - API URL: Auto-filled (https://api.bulksmsbd.com/api/v1/send)
  - **Sender ID:**
    - Sender ID: Input (e.g., "MERIDIAN" - 11 characters max, alphanumeric)
    - Note: Sender ID must be pre-registered with provider
    - "Register New Sender ID" link (opens provider's website)
  - **Pricing:**
    - Cost per SMS: Input (e.g., ৳ 0.25 - for tracking)
    - Masking charge: Input (if applicable)
  - **Balance:**
    - "Check Balance" button → Queries provider API → "Current Balance: ৳ 5,000 (20,000 SMS remaining)"
  - **Test SMS:**
    - Send test to: Input (+880 1700-000000)
    - Message: "This is a test SMS from Meridian Unison"
    - "Send Test SMS" button
    - Success: "SMS sent! Check your phone."

**SMS Sending Limits:**
- Max SMS per Hour: Input (default 500)
- Max SMS per Campaign: Input (default 2000)

**SMS Templates:**
- View SMS Templates → Redirects to Marketing → Templates (SMS)

**Character Set:**
- Use Unicode: Checkbox (allows Bangla text, but costs more - each SMS 70 chars instead of 160)

**Delivery Reports:**
- Enable Delivery Reports: Checkbox (track if SMS was delivered)
- Webhook URL for Delivery Reports: Display (auto-generated)
  - Instructions: "Add this webhook to your SMS provider's settings to receive delivery notifications"

**Save Settings**

---

### 8.3 Storage Configuration

**Page:** Settings → System → Storage Settings

**File Storage Driver:**
- Storage Location: Dropdown
  - Local Server (default)
  - Amazon S3 (cloud)
  - Google Cloud Storage
  - DigitalOcean Spaces
  - FTP/SFTP

**If Local Server:**
- Storage Path: `/storage/app/` (read-only, for info)
- Total Allocated: 100 GB
- Currently Used: 12.5 GB (12.5%)
- Available: 87.5 GB

**If Amazon S3:**
- Access Key ID: Input
- Secret Access Key: Password input
- Bucket Name: Input
- Region: Dropdown (ap-south-1 Mumbai, us-east-1, etc.)
- Public Access: Checkbox "Make files publicly accessible" (not recommended for documents)
- "Test Connection" button

**File Upload Limits:**
- Max File Size per Upload: Dropdown (5 MB, 10 MB, 25 MB, 50 MB, 100 MB)
  - Note: Large files may timeout on slow connections
- Allowed File Types:
  - Documents: PDF, DOC, DOCX, XLS, XLSX ✓
  - Images: JPG, JPEG, PNG, GIF ✓
  - Archives: ZIP, RAR ✓
  - Custom: Add custom MIME types (advanced)
  - Blocked: EXE, BAT, SH (security risk)

**File Organization:**
- Directory Structure: Auto-organized by year/month/entity
  - Example: `/storage/documents/2025/01/students/STD-DKA-2025-0089/passport.pdf`

**File Cleanup:**
- Auto-delete temporary files: Checkbox ✓ (files in `/temp/` older than 24 hours)
- Auto-archive old documents: Checkbox (move documents >2 years old to archive storage - cheaper tier)

**Save Settings**

---

### 8.4 Security Settings

**Page:** Settings → System → Security

**Password Policy:**
- Minimum Length: Input (default 8)
- Require Uppercase: Checkbox ✓
- Require Lowercase: Checkbox ✓
- Require Number: Checkbox ✓
- Require Special Character: Checkbox ✓
- Password Expiry: Checkbox "Force password change every X days"
  - Days: Input (default 90)
- Password History: Checkbox "Prevent reuse of last X passwords"
  - Count: Input (default 3)

**Session Security:**
- Session Lifetime: Input (minutes, default 120 - 2 hours idle timeout)
- Concurrent Sessions: Dropdown (Allow unlimited, Allow 1 per user, Allow 3 per user)
- Force Logout After Business Hours: Checkbox (auto-logout all users at 11 PM)

**IP Security:**
- IP Whitelisting: Checkbox "Restrict access to specific IPs"
  - If checked: Text area (one IP or range per line)
    - Example: 103.15.12.0/24 (office network)
  - Warning: "If you lock yourself out, contact server admin to disable via command line"
- Failed Login Protection:
  - Max Attempts: Input (default 5 attempts per IP in 15 minutes)
  - Lockout Duration: Input (minutes, default 30)
  - Notification: Checkbox "Email admin on repeated failed attempts"

**Two-Factor Authentication (2FA):**
- Enable 2FA: Checkbox (allows users to enable 2FA, doesn't force it)
- Force 2FA for Roles: Multi-select (Agency Owner, Finance Manager - force 2FA for sensitive roles)
- 2FA Method: TOTP (Google Authenticator, Authy)

**Data Encryption:**
- Encrypt Sensitive Fields: Checkbox ✓ (passwords, API keys, bank account numbers auto-encrypted)
- Encryption Key Rotation: "Last rotated 90 days ago" | "Rotate Now" button (advanced, requires maintenance mode)

**Audit Log Retention:**
- Keep Audit Logs for: Dropdown (30 days, 90 days, 1 year, 3 years, Forever)
- Export Logs Before Deletion: Checkbox ✓

**Save Settings**

---

### 8.5 Maintenance Mode

**Page:** Settings → System → Maintenance Mode

**Purpose:** Temporarily disable site access for maintenance, updates, or troubleshooting.

**Maintenance Mode Controls:**

**Status:** Currently: 🟢 Online / 🔴 In Maintenance

**Activate Maintenance Mode:**
- "Enable Maintenance Mode" button
- Modal: "Activate Maintenance Mode"
  - Reason: Text area (e.g., "System update in progress", "Database maintenance")
  - Estimated Duration: Input (e.g., "30 minutes")
  - Message to Users: Rich text editor (customize maintenance page message)
    - Default: "We're currently performing scheduled maintenance. We'll be back shortly. Thank you for your patience."
  - Allowed IPs (Admins can still access): Text area
    - Auto-populated with current IP
    - Add additional IPs (e.g., developer IPs)
  - Retry After: Input (seconds, HTTP Retry-After header, default 1800 = 30 min)
  - "Activate" button

**When Activated:**
- All non-whitelisted IPs see maintenance page (HTTP 503 status code)
- Maintenance page displays:
  - Agency logo
  - "We'll be back soon!"
  - Custom message
  - Estimated time: "We expect to be back online by 11:30 AM"
  - Contact: "For urgent matters, email admin@agency.com"
- Whitelisted IPs: Site works normally + yellow banner at top "⚠️ Site in Maintenance Mode (not visible to users)"

**Deactivate:**
- "Disable Maintenance Mode" button
- Confirmation: "Site will be accessible to all users. Continue?"
- Deactivated → Site back online

**Scheduled Maintenance:**
- "Schedule Maintenance" button
- Select Date & Time to auto-activate
- Select Date & Time to auto-deactivate
- Advance notification: Checkbox "Notify all users 24 hours before scheduled maintenance"

---

## 9. SYSTEM LOGS & DEBUGGING

### 9.1 Application Logs

**Page:** Settings → System → Application Logs

**Log Viewer:**

**Filters:**
- Date Range: Today, Yesterday, Last 7 days, Last 30 days, Custom
- Log Level: All, Emergency, Alert, Critical, Error, Warning, Notice, Info, Debug
- Module: All, Authentication, Database, Integrations, Email, SMS, Queue, etc.
- Search: Keyword search in log messages

**Log Table:**
| Timestamp | Level | Module | Message | Context | Actions |
|-----------|-------|--------|---------|---------|---------|
| 20 Jan, 10:45:23 | ERROR | Email | SMTP connection timeout | {"campaign_id": 25} | View |
| 20 Jan, 10:30:15 | WARNING | Database | Slow query detected: 1.2s | {"query": "SELECT..."} | View |
| 20 Jan, 10:15:08 | INFO | Authentication | User login successful | {"user_id": 12} | View |
| 20 Jan, 10:00:00 | INFO | Queue | Job processed: SendCampaignEmail | {"job_id": 5678} | View |

**Log Detail:**
- Full log entry with JSON-formatted context
- Stack trace (if error)
- Related logs (same request ID, same user session)

**Actions:**
- Download Logs (filtered view as text file)
- Clear Old Logs (delete logs older than X days)
- Email Logs (send filtered logs to admin)

**Log Rotation:**
- Automatic: Logs auto-archived daily
- Retention: Last 30 days kept in database, older archived to files
- Archive location: `/storage/logs/archive/2025/01/`

---

### 9.2 Debug Mode

**Settings → System → Debug Mode**

**⚠️ WARNING: Only enable in development/staging. NEVER in production with real user data.**

**Debug Mode Toggle:**
- Status: Currently Disabled (safe)
- "Enable Debug Mode" button
  - Confirmation: "This will expose sensitive error details. Only enable for troubleshooting. Continue?"
  - If enabled:
    - All errors show detailed stack traces on screen
    - Database queries logged with execution time
    - Var dumps and debug statements shown
    - Performance profiler enabled (shows memory usage, execution time per page)
  - Auto-disables after 1 hour (safety timeout) or manual disable

**When Enabled:**
- Yellow banner on all pages: "⚠️ DEBUG MODE ACTIVE - Disable before going live"
- Bottom debug bar (like Laravel Debugbar):
  - Request info (route, controller, action)
  - Database queries (count, total time, query list)
  - Memory usage
  - Execution time
  - Session data
  - Route parameters

---

## 10. PERFORMANCE OPTIMIZATION

### 10.1 Caching Strategy

**Page:** Settings → System → Cache Management

**Cache Types:**

**1. Application Cache:**
- **What's Cached:** Settings, dropdown data, permissions, roles
- **Driver:** File (default), Redis (recommended for high traffic)
- **TTL (Time To Live):** 24 hours (auto-refreshes)
- **Actions:**
  - Clear Application Cache: Button (forces reload from database)
  - Warm Cache: Button (pre-loads common data)

**2. View Cache:**
- **What's Cached:** Compiled Blade templates
- **Cleared On:** Code deployment, template changes
- **Actions:** Clear View Cache

**3. Route Cache:**
- **What's Cached:** Compiled route definitions (speeds up routing)
- **Cleared On:** Route changes
- **Actions:** Cache Routes, Clear Route Cache

**4. Config Cache:**
- **What's Cached:** Configuration files (faster config access)
- **Actions:** Cache Config, Clear Config Cache

**5. Query Result Cache:**
- **What's Cached:** Expensive database queries (reports, dashboards)
- **TTL:** 5 minutes (frequent data changes)
- **Selective:** Only specific queries marked as cacheable
- **Actions:** Clear Query Cache

**Cache Statistics:**
- Hit Rate: 87% (good)
- Total Size: 45 MB
- Items Cached: 12,345
- Evictions (Last 24h): 234 (items removed to make space)

**Clear All Caches:**
- "Clear All Caches" button (nuclear option, clears everything)
- Use after major updates, when strange behavior occurs

---

### 10.2 Database Optimization

**Page:** Settings → System → Database Optimization

**Optimization Actions:**

**1. Analyze Tables:**
- "Analyze All Tables" button
- Runs ANALYZE TABLE on all tables
- Updates table statistics for query optimizer
- Recommended: Monthly

**2. Optimize Tables:**
- "Optimize All Tables" button
- Runs OPTIMIZE TABLE (reclaims unused space, defrags)
- **Warning:** Locks tables during optimization (5-10 min downtime for large databases)
- Recommended: During off-hours, quarterly

**3. Rebuild Indexes:**
- "Rebuild Indexes" button
- Drops and recreates all indexes (fixes index corruption)
- **Warning:** Locks tables (10-20 min)
- Recommended: Only if database errors occur

**4. Update Statistics:**
- Auto-runs weekly
- Ensures query optimizer has latest data distribution info

**Database Health:**
- Table Fragmentation: 
  - students: 12% (acceptable, <20% is fine)
  - invoices: 5%
  - communications: 25% (⚠️ consider optimizing)
- Index Usage:
  - Unused indexes: 3 (can be dropped to save space, improve insert performance)
  - Missing indexes: 0 ✓

**Slow Query Log:**
- Enable Slow Query Logging: Checkbox
- Threshold: Input (log queries slower than X seconds, default 1s)
- View Slow Queries → Links to Performance Monitoring page

---

### 10.3 Asset Optimization

**Page:** Settings → System → Asset Optimization

**Frontend Performance:**

**1. CSS/JS Minification:**
- Status: Enabled ✓ (production mode)
- Minifies CSS and JavaScript (removes whitespace, comments)
- Reduces file size by ~30%

**2. Asset Versioning:**
- Status: Enabled ✓
- Appends version hash to assets (e.g., app.css?v=abc123)
- Forces browser cache refresh when files change

**3. Image Optimization:**
- Auto-optimize uploaded images: Checkbox ✓
- Compression Quality: Slider (50% - 100%, default 85%)
- Max Image Dimensions: 
  - Width: 2000px
  - Height: 2000px
  - (Larger images auto-resized on upload)
- Format: Auto-convert PNG to JPG (if no transparency, smaller size)

**4. Lazy Loading:**
- Enable lazy loading for images: Checkbox ✓ (images load as user scrolls, speeds up page load)

**5. CDN Configuration (Optional):**
- Use CDN for Assets: Checkbox
- CDN URL: Input (e.g., https://cdn.agency.com)
- Static assets served from CDN (faster, reduces server load)

## Student/Alumni Portal, Mobile Strategy & Localization

---

## 1. STUDENT/ALUMNI PORTAL ARCHITECTURE

### 1.1 Portal Philosophy & Design Principles

**Purpose:** Provide students and alumni with a secure, self-service interface to track their journey, communicate with their pod, and access resources.

**Core Principles:**
- **Transparency:** Students see exactly where they are in the process, what's needed next
- **Self-Service:** Students can complete many tasks without contacting staff (upload documents, view invoices, make payments)
- **Mobile-First:** Most students access from smartphones (Bangladeshi context - high mobile usage)
- **Simplicity:** Not overwhelming, progressively disclose advanced features
- **Trustworthy:** Professional design builds confidence in the agency

**Access Model:**
- **URL:** Separate subdomain or path
  - Option A: `portal.agency.com` (subdomain - recommended for branding)
  - Option B: `agency.com/student-portal` (path-based)
- **Authentication:** Separate from staff login (different guard in Laravel)
- **Responsive:** Works perfectly on mobile (320px width minimum), tablet, desktop

### 1.2 Portal User Authentication

**Student Account Creation:**

**Automatic (During Conversion):**
- When Visitor converts to Student, system auto-creates portal account
- Credentials:
  - Username: Email address or Student Code (student choice)
  - Password: Auto-generated secure password (emailed to student)
  - Activation token: UUID, expires in 7 days

**Activation Flow:**
1. Student receives email: "Welcome to Meridian! Activate Your Student Portal"
2. Email contains:
   - Student Code: STD-DKA-2025-0089
   - Temporary password: (shown once, or activation link)
   - Portal URL: https://portal.agency.com
   - Instructions: "Click below to activate your account"
3. Student clicks activation link
4. Lands on activation page (public, no login required, signed URL)
   - Pre-filled: Email (read-only)
   - Input: New Password (strength meter shown)
   - Input: Confirm Password
   - Checkbox: "I agree to Terms of Service and Privacy Policy" (required)
   - "Activate Account" button
5. On activation:
   - Password set (hashed, secured)
   - `portal_activated_at = now`
   - Auto-login, redirected to portal dashboard
   - Welcome modal: "Welcome {First Name}! Here's a quick tour..." (optional guided tour)

**Login Page:** `portal.agency.com/login`

**Design:** Clean, welcoming, branded

**Login Form:**
- Logo (agency logo, larger)
- Tagline: "Track Your Study Abroad Journey"
- **Login Credentials:**
  - Email or Student Code: Input (flexible)
  - Password: Password input
  - "Remember Me" checkbox
  - "Login" button (primary, prominent)
- **Links:**
  - "Forgot Password?" (triggers reset flow)
  - "Haven't activated yet?" (resend activation email)
  - "Need help? Contact us" (link to agency contact page)
- **Language Selector:** Flags (🇬🇧 English | 🇧🇩 বাংলা)

**Forgot Password Flow:**
1. Click "Forgot Password"
2. Modal or page: Enter email or student code
3. Submit → Email sent with reset link (expires 1 hour)
4. Student clicks link → Reset password page
5. Enter new password (twice)
6. Submit → Password reset, auto-login, redirected to dashboard

**Security:**
- Rate limiting: Max 5 login attempts per IP in 15 minutes
- Captcha after 3 failed attempts (prevent brute force)
- Email alert to student after password change (security notification)

---

## 2. STUDENT PORTAL - DETAILED UI/UX

### 2.1 Portal Dashboard (Student Home)

**URL:** `portal.agency.com/dashboard`

**Layout:** Single-column, card-based (mobile-friendly)

**Welcome Header:**
- Greeting: "Welcome back, Rahim!" (uses first name)
- Subtext: "You're on track for Fall 2025 intake to USA 🇺🇸"
- Profile photo (small, circular, top-right) with dropdown menu

**Dashboard Cards (Stacked Vertically on Mobile, 2-column on Desktop):**

---

**Card 1: Journey Progress (Most Prominent)**

**Visual:** Stepper/Progress indicator

```
✓ Enrolled → ✓ Documents Collected → 🔵 University Application (Current) → ○ Visa Application → ○ Departure
```

**Current Stage:** University Application (highlighted, blue)

**Progress Bar:** 45% Complete

**What's Next:**
- "Your counselor is preparing your application to University of Toronto"
- "Expected submission: 25 Jan 2025"

**Action Button:** "View Full Timeline" (links to Timeline page)

---

**Card 2: Action Items (Urgent Tasks)**

**Header:** "Action Required" (red badge if urgent items exist)

**List:**
1. ⚠️ **Upload Missing Document:** Bank Statement (6 months)
   - Due: 22 Jan 2025 (2 days remaining - orange text)
   - "Upload Now" button
2. ⚠️ **Payment Due:** Installment 2 - ৳ 50,000
   - Due: 25 Jan 2025 (5 days remaining)
   - "Pay Now" button
3. ℹ️ **Review SOP Draft:** Your counselor shared a draft for review
   - "View Document" button

**If No Action Items:**
- ✓ "All caught up! No pending actions." (green checkmark)

---

**Card 3: Your Counseling Team (Stewardship Pod)**

**Header:** "Your Success Team"

**Pod Members (Horizontal Scrollable on Mobile):**

**Primary Counselor:**
- Large circular photo
- Name: Sadia Islam
- Role: "Your Primary Counselor"
- Badge: "Primary" (gold star icon)
- Icons: 
  - 📧 Email button (opens email client: sadia@agency.com)
  - 📞 Call button (tel: link for mobile, or shows number)
  - 💬 WhatsApp button (opens WhatsApp chat)

**Application Manager:**
- Medium photo
- Name: Fahim Ahmed
- Role: "Application Specialist"
- Icons: Email, Phone

**Finance Contact:**
- Medium photo
- Name: Tasnia Sultana
- Role: "Finance Team"
- Icons: Email, Phone

**Description:**
- "Your dedicated team is here to guide you every step of the way."

---

**Card 4: Financial Summary**

**Header:** "Your Finances"

**Summary:**
- Total Service Fee: ৳ 1,50,000
- Paid: ৳ 50,000 (green)
- Outstanding: ৳ 1,00,000 (orange or red if overdue)

**Progress Bar:** 33% paid (visual bar)

**Next Payment:**
- "Installment 2: ৳ 50,000 due on 25 Jan"
- "Pay Now" button (prominent)

**Link:** "View All Invoices & Payments"

---

**Card 5: Recent Activity (Timeline Preview)**

**Header:** "Recent Updates"

**Last 3-5 Activities:**
1. **20 Jan, 10:30 AM:** Sadia Islam approved your Passport document ✓
2. **19 Jan, 3:45 PM:** Payment received: ৳ 50,000 💰
3. **18 Jan, 2:00 PM:** New document request: Bank Statement (6 months) 📄
4. **17 Jan, 11:00 AM:** Your pod posted an update: "Working on your SOP draft" 💬

**Link:** "View Full Timeline"

---

**Card 6: Quick Actions (Shortcut Buttons)**

**Grid of Icon Buttons (4 columns on desktop, 2 on mobile):**
- 📄 Upload Document
- 💰 Make Payment
- 💬 Message Team
- 📊 View Application Status
- 📚 Resource Library
- 👤 Update Profile
- 🔔 Notifications (badge if unread)
- ❓ Help & Support

---

**Card 7: Announcements & News**

**Header:** "Important Updates"

**Announcements (from staff):**
1. 📢 **New Visa Rule for USA Students:** Important changes effective Feb 2025. [Read More]
2. 🎉 **Pre-Departure Session:** Scheduled for 15 Feb. Register now! [Register]
3. ℹ️ **Office Closure:** Office will be closed on 21 Feb (Martyrs' Day).

---

### 2.2 Portal Navigation (Top Menu)

**Mobile:** Hamburger menu (☰) → Slide-out drawer
**Desktop:** Horizontal navigation bar

**Menu Items:**
1. 🏠 **Dashboard** (home)
2. 📊 **My Journey** (timeline, stages, application status)
3. 📄 **Documents** (upload, view, track approval status)
4. 💰 **Payments** (invoices, payment history, make payment)
5. 🎓 **Application** (university applications, status, documents)
6. 💬 **Messages** (communicate with pod, view conversations)
7. 📚 **Resources** (guides, templates, FAQs, videos)
8. 👤 **Profile** (personal info, settings, password change)
9. 🔔 **Notifications** (badge with unread count)

**Top-Right:**
- Language selector: 🇬🇧 EN | 🇧🇩 বাং
- Profile photo (small) with dropdown:
  - View Profile
  - Account Settings
  - Help & Support
  - Logout

---

### 2.3 My Journey (Timeline & Progress Tracking)

**URL:** `portal.agency.com/journey`

**Page Layout:**

**Header:**
- Page Title: "My Study Abroad Journey"
- Subtext: "Track every step from enrollment to departure"

**Visual Timeline (Vertical on Mobile, Horizontal on Desktop):**

**Stage Indicators:**
```
1. ✓ Enrolled (Completed)
   └─ 15 Jan 2025
   
2. ✓ Document Collection (Completed)
   └─ 22 Jan 2025
   
3. 🔵 University Application (In Progress)
   └─ Started: 23 Jan 2025
   └─ Expected Completion: 15 Feb 2025
   
4. ○ Visa Application (Upcoming)
   └─ Expected Start: 20 Feb 2025
   
5. ○ Pre-Departure (Upcoming)
   
6. ○ Travel & Arrival (Upcoming)
```

**Stage Details (Expandable Sections):**

**Click "University Application" stage:**

**Expanded View:**
- **Status:** In Progress
- **Started:** 23 Jan 2025
- **Progress:** 60% (visual progress bar)
- **What's Happening:**
  - ✓ Universities shortlisted (3 universities)
  - ✓ SOP drafted and approved by you
  - 🔵 Application forms being filled (in progress)
  - ○ LORs being requested from professors (pending)
  - ○ Application submission (pending)
- **Documents Submitted for This Stage:**
  - ✓ Passport
  - ✓ Academic Transcripts
  - ✓ English Test Scorecard (IELTS 7.0)
  - ⚠️ Bank Statement (pending - requested)
- **Your Application Manager:** Fahim Ahmed
  - "Fahim is working on your applications. Expected submission in 3 weeks."
  - "Message Fahim" button
- **Action Required:**
  - "Upload Bank Statement by 25 Jan" (with upload button)

**Timeline Feed (Below Stages):**

**Chronological, Scrollable List (All Activities):**

**Filters (Top):**
- All | Documents | Payments | Communications | Updates

**Timeline Items:**

**Item 1 (Most Recent):**
```
[Document Icon]
20 Jan 2025, 10:30 AM

Document Approved ✓
Sadia Islam approved your Passport (Bio Page)

[View Document]
```

**Item 2:**
```
[Payment Icon]
19 Jan 2025, 3:45 PM

Payment Received 💰
Your payment of ৳ 50,000 has been received.

Receipt: RCP-DKA-2025-00456
[Download Receipt]
```

**Item 3:**
```
[Message Icon]
18 Jan 2025, 2:15 PM

Update from Your Team 💬
Sadia Islam: "Hi Rahim, we're working on your SOP. We'll share a draft with you by tomorrow for your review. Keep your documents ready!"

[Reply]
```

**Item 4:**
```
[Document Icon]
18 Jan 2025, 11:00 AM

Document Requested 📄
Your team requested: Bank Statement (Last 6 months)
Due: 25 Jan 2025

[Upload Now]
```

**Load More:** Button at bottom (pagination)

---

### 2.4 Documents Section

**URL:** `portal.agency.com/documents`

**Page Layout:**

**Header:**
- Page Title: "My Documents"
- "Upload Document" button (primary, top-right)

**Document Summary Cards (Top):**
- **Total Uploaded:** 12 documents
- **Approved:** 8 ✓ (green)
- **Pending Review:** 3 ⏳ (orange)
- **Rejected:** 1 ✗ (red, needs re-upload)

**Document Categories (Tabs or Accordion):**

**Tab 1: Required Documents (Default)**

**Checklist View:**

| Document Name | Status | Uploaded On | Actions |
|--------------|--------|-------------|---------|
| Passport (Bio Page) | ✓ Approved | 18 Jan 2025 | [View] [Download] |
| Academic Transcripts (Bachelor's) | ✓ Approved | 18 Jan 2025 | [View] [Download] |
| IELTS Scorecard | ✓ Approved | 19 Jan 2025 | [View] [Download] |
| Bank Statement (6 months) | ⏳ Pending Review | 20 Jan 2025 | [View] [Download] |
| Passport Size Photos | ⏳ Pending Review | 20 Jan 2025 | [View] [Download] |
| Statement of Purpose (SOP) | ✓ Approved | 17 Jan 2025 | [View] [Download] |
| Letter of Recommendation 1 | ⏳ Pending Review | 19 Jan 2025 | [View] [Download] |
| Financial Sponsorship Letter | ✗ Rejected | 16 Jan 2025 | [View Feedback] [Re-upload] |
| Police Clearance Certificate | 🔴 Not Uploaded | - | [Upload Now] |
| Medical Certificate | 🔴 Not Uploaded | - | [Upload Now] |

**Status Icons & Colors:**
- ✓ Green: Approved (ready to use)
- ⏳ Orange: Pending Review (waiting for staff approval)
- ✗ Red: Rejected (needs correction and re-upload)
- 🔴 Red: Not Uploaded (urgent if due date near)

**For Rejected Document:**

**Click "View Feedback":**

**Modal: Rejection Details**
- **Document:** Financial Sponsorship Letter
- **Uploaded:** 16 Jan 2025
- **Reviewed by:** Sadia Islam on 17 Jan 2025
- **Status:** Rejected ✗
- **Reason:** Document quality is poor (blurry, unreadable signature)
- **Feedback:** "Please re-scan the document in higher resolution. Ensure the signature is clearly visible. Also, the date should be within the last 3 months."
- **Actions:**
  - "Re-upload Document" button
  - "Contact Counselor" (if student has questions)

**Tab 2: All Documents**
- Shows all documents uploaded, including extras not on checklist
- Sortable by date, status, category

**Tab 3: Application Documents**
- Documents specific to university applications
- Grouped by university (if applying to multiple)

**Tab 4: Visa Documents**
- Documents for visa application
- Appears only when student reaches visa stage

---

