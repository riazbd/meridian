**Upload Document Interface:**

**Click "Upload Document" button:**

**Modal: Upload Document**

**Step 1: Select Document Type**
- Dropdown: Document Category
  - Personal Documents (Passport, NID, Photos)
  - Academic Documents (Transcripts, Degrees, Certificates)
  - Financial Documents (Bank Statements, Sponsorship Letters)
  - Application Documents (SOP, LOR, Resume)
  - Visa Documents (Medical, Police Clearance, etc.)
- Dropdown: Specific Document Type (filtered based on category)
  - If "Personal Documents" selected → Shows: Passport Bio Page, Full Passport, NID, Photos
- **Or:** "This is a new document not in the list" (free text input for document name)

**Step 2: Upload File**
- **Drag-and-drop zone:** "Drag your file here or click to browse"
- **File requirements displayed:**
  - Accepted formats: PDF, JPG, JPEG, PNG
  - Max file size: 10 MB
  - Recommended: Scan at 300 DPI for clarity
- **Preview:** After selecting file, shows thumbnail/preview
- **Multiple files:** Can upload front and back (e.g., passport pages 1-32)

**Step 3: Add Details (Optional)**
- Description/Notes: Text area (e.g., "This is the updated bank statement as requested")
- Version: "This is a new version of..." (if replacing rejected document)

**Step 4: Upload**
- "Upload Document" button
- Progress bar (for large files)
- On success:
  - "Document uploaded successfully! ✓"
  - "Team will review it shortly. Team will be notified once approved."
  - Auto-close modal, document appears in list with "Pending Review" status

**Notifications:**
- When document approved: Email + In-app notification "Your {Document Name} has been approved ✓"
- When document rejected: Email + In-app notification "Your {Document Name} needs revision. View feedback"

---

### 2.5 Payments Section

**URL:** `portal.agency.com/payments`

**Page Layout:**

**Header:**
- Page Title: "Payments & Invoices"

**Financial Summary (Top Cards):**

**Card 1: Total Service Fee**
- Amount: ৳ 1,50,000
- Visual breakdown (horizontal bar):
  - Paid: ৳ 50,000 (33%, green)
  - Outstanding: ৳ 1,00,000 (67%, orange)
- Text: "You've paid ৳ 50,000 (33%)"

**Card 2: Next Payment Due**
- Installment 2: ৳ 50,000
- Due Date: 25 Jan 2025 (5 days remaining - countdown)
- "Pay Now" button (prominent, green)

**Card 3: Payment History**
- Total Payments Made: 1
- Last Payment: ৳ 50,000 on 19 Jan 2025
- "View All" link

---

**Section 1: Invoices**

**Invoice List (Table):**

| Invoice # | Date Issued | Description | Amount | Paid | Due | Status | Actions |
|-----------|-------------|-------------|--------|------|-----|--------|---------|
| INV-DKA-2025-00234 | 15 Jan 2025 | Onboarding Fee + Services | ৳ 1,50,000 | ৳ 50,000 | ৳ 1,00,000 | Partially Paid | [View] [Pay Now] |

**Click "View" on Invoice:**

**Invoice Detail Page (or Modal):**
- Full invoice rendered (same as staff sees, but read-only)
- Shows: Line items, taxes, totals
- Payment history on this invoice:
  - 19 Jan 2025: ৳ 50,000 paid via bKash (Receipt: RCP-00456)
- Outstanding: ৳ 1,00,000
- "Pay Now" button
- "Download Invoice PDF" button
- "Email Invoice to Me" button

---

**Section 2: Payment History**

**Payment List (Table):**

| Receipt # | Date | Amount | Method | Invoice | Actions |
|-----------|------|--------|--------|---------|---------|
| RCP-DKA-2025-00456 | 19 Jan 2025 | ৳ 50,000 | bKash | INV-DKA-2025-00234 | [View Receipt] [Download PDF] |

**Click "View Receipt":**

**Receipt Display:**
- Professional receipt format
- Shows: Payment date, amount, method, invoice reference
- Agency contact info, student info
- "Download PDF" and "Email to Me" options

---

**Section 3: Make a Payment**

**Click "Pay Now" on invoice or next payment card:**

**Payment Page:** `portal.agency.com/invoices/{id}/pay`

**Payment Summary:**
- Invoice: INV-DKA-2025-00234
- Total Amount Due: ৳ 1,00,000
- You're paying: ৳ 50,000 (editable, can pay partial or full)
  - Input field (allows student to pay any amount ≤ due amount)
  - Or: Quick buttons "Pay Full Amount" "Pay Half" "Pay Minimum (if applicable)"

**Select Payment Method (Radio Buttons with Icons):**

**Option 1: bKash**
- Icon: bKash logo
- "Pay with bKash" (most popular in Bangladesh)
- Fee: ৳ 20 (or "No fee" if agency absorbs)
- Total: ৳ 50,020

**Option 2: Credit/Debit Card**
- Icon: Visa, MasterCard logos
- "Pay with Card (via SSLCommerz)"
- Fee: 2% (৳ 1,000)
- Total: ৳ 51,000

**Option 3: Bank Transfer**
- Icon: Bank icon
- "Manual Bank Transfer"
- Instructions: "Transfer to our bank account and upload proof"
- No online fee
- Action: "View Bank Details" (shows account info) + "Upload Payment Proof"

**Option 4: Pay at Office**
- Icon: Office building
- "Pay in Person"
- "Visit our office to pay via cash or card"
- Office address and hours displayed

**Selected: bKash (Example Flow):**

**Proceed to Pay:**
- "Complete Payment" button

**On Click:**
1. System creates pending payment record
2. Initiates bKash Payment Gateway API call
3. Redirects to bKash checkout page (or embedded iframe)
4. Student enters bKash PIN, confirms
5. bKash processes payment
6. Redirects back to portal with payment status

**Success Page:**
- ✓ "Payment Successful! 🎉"
- Receipt Number: RCP-DKA-2025-00457
- Amount Paid: ৳ 50,000
- Payment Method: bKash
- Transaction ID: BKJ123XYZ789
- "Download Receipt" button
- "View Invoice" button
- "Back to Dashboard" button
- Auto-redirect to dashboard after 5 seconds

**Failure Page:**
- ✗ "Payment Failed"
- Reason: {Gateway error message or "Transaction declined"}
- "Try Again" button
- "Contact Support" button (email, phone displayed)

**Payment Confirmation Email:**
- Sent immediately after successful payment
- Subject: "Payment Received - Receipt RCP-DKA-2025-00457"
- Body: Thank you message, payment details, receipt PDF attached

---

### 2.6 Application Status (University Applications)

**URL:** `portal.agency.com/applications`

**Page Layout:**

**Header:**
- Page Title: "My University Applications"
- Subtext: "Track your applications and offers"

**Application Cards (One per University):**

**Application Card 1:**

```
┌─────────────────────────────────────────────────────┐
│ [University Logo]  University of Toronto           │
│ 🇨🇦 Toronto, Canada                                 │
│                                                     │
│ Course: Master of Computer Science                 │
│ Intake: Fall 2025                                  │
│ Application ID: APP-STD-DKA-2025-0089-01           │
│                                                     │
│ Status: 🟢 Offer Received (Conditional)            │
│                                                     │
│ Progress:                                           │
│ ✓ Application Submitted (20 Jan 2025)              │
│ ✓ Acknowledged by University (22 Jan 2025)         │
│ ✓ Under Review (25 Jan 2025)                       │
│ ✓ Offer Received (5 Feb 2025)                      │
│ 🔵 Conditions to Meet (Current)                    │
│                                                     │
│ Conditions:                                         │
│ 1. Submit final IELTS 6.5 overall by 1 Mar 2025   │
│ 2. Submit final transcripts by 15 Mar 2025        │
│                                                     │
│ Offer Expiry: 15 Mar 2025 (38 days remaining)     │
│                                                     │
│ [View Offer Letter] [Accept Offer] [Decline]      │
└─────────────────────────────────────────────────────┘
```

**Status Badges:**
- 🟡 Draft (not yet submitted)
- 🔵 Submitted (waiting for university)
- 🟠 Under Review (university reviewing)
- 🟢 Offer Received (success!)
- 🔴 Rejected (unsuccessful)
- ⚫ Withdrawn (student withdrew)

**Application Detail (Click card or "View Details"):**

**Application Detail Page:**

**University Information:**
- Logo, name, location
- Course details
- Tuition fee: CAD $45,000/year
- Scholarship: Merit Scholarship CAD $10,000 (if applicable)

**Application Timeline:**
- Visual timeline of application progress
- Each milestone with date and status

**Documents Submitted:**
- List of documents submitted for this application
- View/download each

**Communications:**
- Emails exchanged with university (logged by staff)
- Updates from application manager

**Offer Details (if offer received):**
- Offer Type: Conditional / Unconditional
- Conditions (if conditional)
- Acceptance deadline
- Next steps
- **Actions:**
  - Accept Offer (button) → Confirmation modal → Notifies staff
  - Decline Offer (button) → Reason modal → Notifies staff
  - Download Offer Letter (PDF)

**If Rejected:**
- Rejection reason (if known)
- "Don't worry, we're working on your other applications" (encouraging message)
- Link to counselor chat

---

### 2.7 Messages (Communication with Pod)

**URL:** `portal.agency.com/messages`

**Page Layout:**

**Layout:** Chat-style interface (similar to WhatsApp/Messenger)

**Left Sidebar (Conversations - Desktop) or Top (Mobile):**
- **Conversation 1:** "My Success Team" (group chat with entire pod)
  - Avatars of pod members (stacked)
  - Last message preview: "Sadia: Your SOP draft is ready..."
  - Timestamp: 2 hours ago
  - Unread badge: 1 (if unread messages)
- **Conversation 2:** "Sadia Islam" (1-on-1 with primary counselor)
  - Avatar
  - Last message: "Hi Rahim, how are you?"
  - Timestamp: Yesterday

**Main Chat Area (Right - Desktop, Full Screen - Mobile):**

**Active Conversation: "My Success Team"**

**Header:**
- Group name: "My Success Team"
- Members: Sadia Islam, Fahim Ahmed, Tasnia Sultana
- "View Members" link (shows full pod details)

**Chat Messages (Scrollable):**

```
[System Message - Gray, Centered]
20 Jan 2025
You joined this conversation

[Staff Message - Left-aligned, White bubble]
Sadia Islam                              10:30 AM
Hi Rahim! I've reviewed your documents. 
Everything looks good! 👍

[Student Message - Right-aligned, Blue bubble]
You                                      10:35 AM
Thank you! When will we submit the 
application?

[Staff Message]
Sadia Islam                              10:40 AM
We're finalizing your SOP. We'll submit 
by 25th Jan. We'll share the SOP draft 
with you today for your approval.

[File Attachment]
Sadia Islam                              3:45 PM
📄 SOP_Draft_Rahim_Ahmed.pdf (125 KB)
Please review and let me know if any 
changes needed.
[Download]

[Student Message]
You                                      4:15 PM
I've reviewed it. Looks perfect! 
No changes needed. 😊

[Staff Message]
Fahim Ahmed                              Next Day, 9:00 AM
Great! I'm proceeding with the application 
submission to University of Toronto.
```

**Message Input (Bottom):**
- Text area: "Type your message..."
- Emoji picker button
- Attach file button (paperclip icon)
- Send button (or Enter to send)

**Features:**
- Real-time (WebSocket or polling) - messages appear instantly
- Read receipts: "Seen by Sadia, Fahim" (subtle, below message)
- Typing indicator: "Sadia is typing..." (live)
- File sharing (documents, images up to 10 MB)
- Emoji support 😊🎉✈️

**Notifications:**
- New message: Browser notification (if enabled) + in-app badge
- Email notification (if student offline for >1 hour and has unread messages)

**Mobile Optimization:**
- Tapping conversation opens full-screen chat
- Back button returns to conversation list
- Optimized for one-thumb use

---

### 2.8 Resources & Help Center

**URL:** `portal.agency.com/resources`

**Page Layout:**

**Header:**
- Page Title: "Resources & Guides"
- Subtext: "Everything you need for a successful journey"

**Search Bar:**
- "Search for guides, FAQs, videos..."
- Auto-complete suggestions

**Resource Categories (Cards or Tabs):**

**Category 1: Country-Specific Guides**
- 🇺🇸 USA Study Guide (PDF, 25 pages)
  - Visa requirements, cost of living, popular universities, student life
- 🇬🇧 UK Study Guide
- 🇨🇦 Canada Study Guide
- 🇦🇺 Australia Study Guide

**Category 2: Document Templates**
- SOP Template (Word doc)
- Resume Template (Word doc)
- Sponsorship Letter Sample (PDF)
- LOR Request Email Template

**Category 3: Video Tutorials**
- "How to Fill Out DS-160 (USA Visa Application)" (YouTube embed or hosted video)
- "Preparing for Your Visa Interview - Tips & Tricks"
- "Packing Checklist for Study Abroad"
- "Student Testimonial: Rahim's Journey to Canada"

**Category 4: FAQs**
- Accordion-style expandable questions:
  - Q: How long does the visa process take?
    - A: Typically 4-8 weeks after application submission...
  - Q: Can I work while studying?
    - A: Yes, most countries allow 20 hours/week...
  - Q: What if my visa is rejected?
    - A: Don't worry! We'll analyze the rejection reason and reapply...

**Category 5: Important Links**
- University Portal Login (links to applied universities)
- Visa Application Status Tracker (government websites)
- Embassy Contact Information
- Scholarship Databases

**Category 6: Forms & Checklists**
- Pre-Departure Checklist (PDF, printable)
- Document Checklist (interactive, can tick off items)
- Post-Arrival Checklist

**Download All:**
- "Download Complete Resource Pack" (ZIP file with all PDFs, templates)

---

### 2.9 Profile & Settings

**URL:** `portal.agency.com/profile`

**Page Layout:**

**Tabs:**

**Tab 1: Personal Information**

**Profile Photo:**
- Large circular photo
- "Change Photo" button (upload new photo)

**Editable Fields:**
- First Name, Last Name (read-only - must contact agency to change)
- Email (editable, requires verification if changed)
- Phone, WhatsApp Number (editable)
- Current Address, Permanent Address
- Emergency Contact Name, Phone, Relationship

**"Save Changes" button**

**Tab 2: Academic Background**

**Read-Only (Display Only):**
- Highest Education: Bachelor's in Computer Science
- Institution: Dhaka University
- Graduation Year: 2023
- GPA: 3.5/4.0
- English Test: IELTS 7.0 (taken 15 Dec 2024)

**Note:** "To update academic information, please contact your counselor"

**Tab 3: Travel Information**

**Passport Details:**
- Passport Number: (editable)
- Issue Date, Expiry Date
- Issuing Country: Bangladesh

**Visa Information (Auto-populated from Application):**
- Destination Country: Canada
- Visa Type: Student Visa (Study Permit)
- Visa Status: In Progress
- Application Date, Expected Decision Date

**Tab 4: Account Settings**

**Security:**
- Change Password:
  - Current Password: Input
  - New Password: Input (strength meter)
  - Confirm Password: Input
  - "Update Password" button
- Email Notifications:
  - Checkboxes:
    - ✓ Document approval/rejection
    - ✓ Payment reminders
    - ✓ Application updates
    - ✓ New messages from team
    - ✓ General announcements
  - Email Frequency: Immediate / Daily Digest / Weekly Digest

**Preferences:**
- Language: Dropdown (English, বাংলা)
- Timezone: Asia/Dhaka (auto-detected)
- Date Format: DD/MM/YYYY

**Privacy:**
- "Download My Data" button (GDPR-style data export)
- "Delete My Account" link (opens confirmation, requires reason, notifies agency)

**Tab 5: Family/Sponsor Contacts**

**Listed Contacts:**
1. Father - Kamal Ahmed (Primary Contact)
   - Phone: +880 1712-345678
   - Email: kamal@email.com
2. Mother - Sultana Begum (Emergency Contact)
   - Phone: +880 1898-765432

**Note:** "To update family contact information, please contact your counselor"

---

### 2.10 Notifications Center

**URL:** `portal.agency.com/notifications`

**Page Layout:**

**Header:**
- Page Title: "Notifications"
- "Mark All as Read" button

**Notification List (Chronological):**

**Unread (Bold, Blue Background):**
```
🔔 Document Approved
Your Passport (Bio Page) has been approved by Sadia Islam
2 hours ago
[View Document]
```

**Read (Normal):**
```
💰 Payment Received
Your payment of ৳ 50,000 has been received. Thank you!
Yesterday, 3:45 PM
[View Receipt]
```

```
📄 Document Requested
Your team requested: Bank Statement (6 months)
2 days ago
[Upload Now]
```

```
💬 New Message
Sadia Islam sent you a message
3 days ago
[View Message]
```

**Load More** (pagination)

**Notification Settings:**
- Link: "Manage notification preferences" (goes to Profile → Account Settings → Notifications)

---

## 3. ALUMNI-SPECIFIC FEATURES

**When Student Status Changes to "Alumni":**

**Portal Changes:**
- Navigation adds: "Alumni Network" menu item
- Dashboard changes: Journey progress shows "✓ Completed"
- New widgets appear

### 3.1 Alumni Dashboard Additions

**New Card: Alumni Community**
- "Welcome to the Meridian Alumni Network! 🎓"
- "Connect with {X} alumni worldwide"
- "Join the conversation" button (links to Alumni Network)

**New Card: Refer & Earn**
- "Know someone who wants to study abroad?"
- "Your unique referral link: portal.agency.com/apply?ref=RAHIM2025"
- "Copy Link" button
- "Referrals Made: 2 | Conversions: 1 | Rewards Earned: ৳ 5,000"

**New Card: Share Your Story**
- "Help future students with your success story"
- "Submit Testimonial" button

### 3.2 Alumni Network (Community Forum)

**URL:** `portal.agency.com/alumni/network`

**Layout:** Forum-style

**Categories:**
- 🇺🇸 USA Alumni
- 🇬🇧 UK Alumni
- 🇨🇦 Canada Alumni
- 🇦🇺 Australia Alumni
- 💼 Career & Jobs
- 🏠 Accommodation Tips
- 🍔 Life & Culture

**Thread Example (USA Alumni):**
- Thread: "Best bank for students in New York?"
  - Posted by: Rahim Ahmed (Class of 2025)
  - Replies: 12
  - Last activity: 2 hours ago

**Click Thread:**
- First post + all replies (threaded discussion)
- "Reply" button (alumni can post)
- Moderated by agency staff (can delete inappropriate posts)

**Create New Thread:**
- "New Discussion" button
- Title, Category, Body (rich text)
- Post (requires approval if first post, then auto-approved)

### 3.3 Referral System (Alumni)

**URL:** `portal.agency.com/alumni/referrals`

**Referral Dashboard:**

**Your Referral Link:**
- Unique URL: `https://agency.com/apply?ref=RAHIM2025`
- QR Code (for sharing on social media)
- "Copy Link" button
- "Share on Facebook" button
- "Share on WhatsApp" button

**Referral Stats:**
- Total Referrals: 3 (people who clicked your link)
- Leads Created: 2 (people who submitted form)
- Students Enrolled: 1 (successful conversions)
- Rewards Earned: ৳ 5,000
- Pending Rewards: ৳ 5,000 (for leads in process)

**Referral List:**
| Name | Status | Referred On | Reward Status |
|------|--------|-------------|---------------|
| Karim Rahman | Enrolled (Student) | 10 Jan 2025 | ✓ Paid (৳ 5,000) |
| Sadia Khan | Lead (Qualified) | 15 Jan 2025 | Pending Enrollment |
| Fahim Ahmed | Lead (New) | 18 Jan 2025 | Pending Qualification |

**Reward Program Details:**
- "How It Works" section (explains reward structure)
- "Terms & Conditions" link

### 3.4 Testimonial Submission

**URL:** `portal.agency.com/alumni/submit-testimonial`

**Form:**
- Your Name: Pre-filled (Rahim Ahmed)
- University: Pre-filled (University of Toronto)
- Course: Pre-filled (Master of Computer Science)
- Graduation Year: Dropdown (2025, 2026, 2027...)
- Your Current Status: Dropdown (Studying, Graduated, Employed, Further Studies)
- Your Experience: Rich text editor (500-2000 characters)
  - Prompt: "Share your journey with Meridian. How did we help you achieve your dreams?"
- Rating: 5 stars (required)
- Upload Photo: (optional - recent photo for website)
- Consent: Checkbox "I authorize Meridian to use my testimonial and photo on their website and marketing materials"
- "Submit Testimonial" button

**On Submit:**
- "Thank you for sharing your story! 🎉"
- "Your testimonial is under review. We'll notify you once it's published."
- Email to marketing team for review

**My Testimonials:**
- Link to view submitted testimonials and their approval status

---

## 4. MOBILE RESPONSIVENESS STRATEGY

### 4.1 Mobile-First Design Principles

**Target Devices:**
- **Primary:** Smartphones (320px - 414px width)
  - Most Bangladeshi students use Android mid-range devices
- **Secondary:** Tablets (768px - 1024px)
- **Desktop:** 1280px and above

**Design Approach:**
- Design for mobile first, progressively enhance for larger screens
- Touch-friendly targets (min 44px × 44px for buttons)
- Readable text without zoom (min 16px font size)
- Minimal horizontal scrolling
- Fast load times (optimize images, lazy load)

### 4.2 Responsive Breakpoints (Tailwind CSS)

**Breakpoints:**
- `sm`: 640px (large phones, landscape)
- `md`: 768px (tablets, portrait)
- `lg`: 1024px (tablets landscape, small laptops)
- `xl`: 1280px (desktops)
- `2xl`: 1536px (large desktops)

**Layout Transformations:**

**Dashboard:**
- Mobile: Single column, stacked cards, full-width
- Tablet: 2-column grid for smaller cards
- Desktop: 3-column grid + sidebar

**Navigation:**
- Mobile: Hamburger menu (drawer/slide-out)
- Tablet: Horizontal tabs (collapsible)
- Desktop: Full horizontal navigation + persistent sidebar

**Tables:**
- Mobile: Convert to card-based view (each row becomes a card)
  - Example: Invoice table on mobile shows invoice cards with key info
- Tablet/Desktop: Traditional table

**Forms:**
- Mobile: Single column, full-width inputs
- Desktop: 2-column where appropriate (First Name | Last Name side-by-side)

### 4.3 Mobile-Specific Optimizations

**Performance:**
- Lazy load images (only load when scrolling into view)
- Compress images (WebP format, 80% quality)
- Minimize JavaScript (Livewire reduces JS payload)
- Service Worker for offline functionality (optional PWA features)
  - Cache static assets
  - Offline fallback page

**Touch Interactions:**
- Swipe gestures:
  - Swipe right on conversation in Messages → Delete
  - Swipe down on timeline → Refresh
- Pull-to-refresh on dashboard (native-like experience)
- Long-press on document → Context menu (Download, Share, Delete)

**Mobile-Specific UI:**
- Floating Action Button (FAB): On pages where primary action is common
  - Documents page: FAB with "+" icon → Upload Document
  - Messages: FAB → New Message
- Bottom navigation (alternative to hamburger):
  - Dashboard | Journey | Documents | Messages | More
  - Always visible, thumb-friendly
- Sticky headers: Page titles stick to top when scrolling

**Native Features:**
- `tel:` links for phone numbers (tap to call)
- `mailto:` links for emails
- `whatsapp:` links for WhatsApp
- Camera access for document upload (capture photo directly vs. file picker)

### 4.4 Progressive Web App (PWA) Features

**Optional Enhancement (Post-MVP):**

**Installability:**
- "Add to Home Screen" prompt (after 3+ visits)
- Standalone app experience (no browser chrome when launched from home screen)
- Custom splash screen (agency logo, brand colors)

**Offline Support:**
- Service worker caches key pages
- Offline dashboard shows: "You're offline. Some features unavailable."
- Queue uploads: Document uploads queue when offline, auto-sync when back online

**Push Notifications:**
- Browser push notifications (with permission)
- "New message from Sadia" notification even when app closed
- Requires HTTPS and user opt-in

**App-Like Gestures:**
- Smooth page transitions (CSS transforms)
- Haptic feedback on button clicks (mobile vibration API)

---

## 5. LOCALIZATION & BANGLA LANGUAGE SUPPORT

### 5.1 Internationalization Architecture

**Laravel Localization:**
- Language files: `resources/lang/en/` and `resources/lang/bn/`
- Each module has its own translation file:
  - `auth.php` (login, passwords)
  - `dashboard.php` (dashboard strings)
  - `students.php` (student module strings)
  - `validation.php` (form validation messages)
  - etc.

**Translation Function Usage:**
- In Blade: `{{ __('dashboard.welcome', ['name' => $user->first_name]) }}`
  - English: "Welcome back, Rahim!"
  - Bangla: "স্বাগতম, রহিম!"
- Pluralization support: `trans_choice('students.count', $count)`
  - English: "1 student" or "5 students"
  - Bangla: "১ জন শিক্ষার্থী" or "৫ জন শিক্ষার্থী"

**Locale Detection:**
- Default: English
- User preference: Stored in user profile or session
- Language switcher: Available on all pages (top-right)

### 5.2 Bangla Language Implementation

**Translation Coverage:**
- **100% Coverage for Student Portal:** All UI elements, buttons, labels, messages
- **100% Coverage for Staff Dashboard:** All modules, settings, reports
- **Partial for System Messages:** Error messages, validation messages fully translated

**Translation Files Structure:**

**Example: `resources/lang/bn/dashboard.php`**
```php
return [
    'welcome' => 'স্বাগতম, :name!',
    'your_journey' => 'আপনার যাত্রা',
    'action_required' => 'প্রয়োজনীয় পদক্ষেপ',
    'upload_document' => 'ডকুমেন্ট আপলোড করুন',
    'make_payment' => 'পেমেন্ট করুন',
    'view_timeline' => 'সম্পূর্ণ টাইমলাইন দেখুন',
    // ... hundreds more
];
```

**Professional Translation:**
- Not Google Translate - hire native Bengali translator
- Use formal/respectful language (আপনি not তুমি)
- Localize date formats: "২০ জানুয়ারি ২০২৫"
- Localize number formats: "৫০,০০০" (Bangla numerals optional, use English numerals for clarity)

### 5.3 Language Switcher UI

**Location:** Top-right corner (all pages)

**Design:**
- Flags: 🇬🇧 English | 🇧🇩 বাংলা
- Or: Dropdown: EN | বাং
- Click switches language immediately (page reloads with new locale)
- Preference saved in:
  - Logged-in users: Database (user preference)
  - Guests: Cookie/Session

**URL Strategy:**
- Option A: Query parameter: `?lang=bn`
- Option B: Subdomain: `en.agency.com`, `bn.agency.com`
- Option C: Path prefix: `agency.com/en/dashboard`, `agency.com/bn/dashboard`
- **Recommended:** Option C (SEO-friendly, clean)

### 5.4 Localization Challenges & Solutions

**Challenge 1: Mixed Content (English + Bangla)**
- Example: Student name "Rahim Ahmed" in Bangla interface
- Solution: Keep names, codes, numbers in original language/format
- Bangla UI: "শিক্ষার্থী: Rahim Ahmed (STD-DKA-2025-0089)"

**Challenge 2: Date & Time Formats**
- English: "20 January 2025, 10:30 AM"
- Bangla: "২০ জানুয়ারি ২০২৫, সকাল ১০:৩০"
- Use Carbon with locale: `Carbon::parse($date)->locale('bn')->translatedFormat('d F Y')`

**Challenge 3: Currency**
- Always show: "৳ 50,000" (symbol + English numerals for clarity)
- In Bangla context: "৳ ৫০,০০০" (Bangla numerals - optional, confusing for some users)
- **Decision:** Use English numerals universally for financial clarity

**Challenge 4: Document Names**
- Many documents have English-only names: "Passport", "SOP", "LOR"
- Solution: Translate common ones, keep acronyms
  - English: "Statement of Purpose (SOP)"
  - Bangla: "উদ্দেশ্য বিবৃতি (SOP)"

**Challenge 5: Right-to-Left (RTL)**
- Bangla is LTR (left-to-right), so no RTL complexity (unlike Arabic/Hebrew)

### 5.5 Content Localization Beyond UI

**Email Templates:**
- Separate templates for each language
- Subject lines translated
- Email body translated
- Signature includes language-appropriate contact info

**SMS Templates:**
- Bangla SMS (Unicode support)
- Example: "আপনার পেমেন্ট ৳ ৫০,০০০ গৃহীত হয়েছে। ধন্যবাদ! - Meridian"

**PDF Reports (Invoices, Receipts):**
- Dual-language invoices (English + Bangla side-by-side) - optional
- Or: Generate in user's preferred language

**Help Documentation:**
- FAQs fully translated
- Video tutorials with Bangla subtitles
- User guides in both languages

---

# MERIDIAN UNISON - COMPLETE PRODUCT SPECIFICATION
## Response 10-B of 10 (FINAL): Technology Stack, Implementation & Launch Strategy

---

## 6. TECHNOLOGY STACK SUMMARY & JUSTIFICATION

### 6.1 Complete Technology Stack

**Backend Framework:**
- **Laravel 11+**
  - **Why:** Mature, battle-tested PHP framework with exceptional ecosystem
  - **Benefits:** 
    - Built-in authentication, authorization, queue management
    - Eloquent ORM for elegant database interactions
    - Event-driven architecture support
    - Robust job queue system for background processing
    - Extensive package ecosystem (reduces custom development)
    - Active community (Bangladesh has strong Laravel developer pool)
  - **Version:** 11.x (LTS - Long Term Support for stability)

**Database:**
- **MySQL 8+**
  - **Why:** Industry standard, reliable, well-understood
  - **Benefits:**
    - ACID compliance (data integrity critical for financial records)
    - JSON column support (flexible for custom fields, configurations)
    - Full-text search capabilities
    - Excellent performance with proper indexing
    - Easy backup/restore procedures
    - Free and open-source
  - **Alternative Considered:** PostgreSQL (more features, but MySQL simpler for this use case)

**Frontend (Server-Side Rendered):**
- **Blade Templates (Laravel's templating engine)**
  - **Why:** Native to Laravel, simple, powerful
  - **Benefits:** Fast rendering, minimal learning curve, SEO-friendly

- **Laravel Livewire 3+**
  - **Why:** Build reactive, dynamic interfaces without writing JavaScript
  - **Benefits:**
    - Real-time updates (Kanban boards, live notifications)
    - Stateful components (complex forms with validation)
    - WebSocket support for real-time features
    - Dramatically reduces frontend complexity vs. React/Vue
    - Perfect for internal tools (staff dashboard)
  - **Use Cases:** Dashboard widgets, Kanban board, visitor check-in, real-time updates

- **Alpine.js 3+**
  - **Why:** Lightweight JavaScript for simple interactions
  - **Benefits:**
    - Only ~15KB (vs. React/Vue 100KB+)
    - Declarative syntax (easy to learn)
    - No build step required
    - Perfect complement to Livewire
  - **Use Cases:** Dropdowns, modals, tabs, accordions, tooltips

- **Tailwind CSS 3+**
  - **Why:** Utility-first CSS framework for rapid, consistent UI development
  - **Benefits:**
    - Highly customizable design system
    - Responsive design built-in
    - Smaller CSS bundle (PurgeCSS removes unused styles)
    - Faster development than writing custom CSS
    - Excellent documentation
  - **Customization:** Extended with custom agency brand colors, components

**UI Component Library:**
- **Tailwind UI (Heavily Customized)**
  - Pre-built, accessible components (forms, cards, modals, notifications)
  - Serves as foundation, fully customized for "Meridian Unison" brand
  - Saves months of UI development time

**Additional Key Technologies:**

**Email Handling:**
- **Laravel Mail** (native)
- **SMTP Drivers:** Supports any SMTP server (Gmail, SendGrid, Mailgun, custom)
- **Queue:** All emails sent via queue for performance

**File Storage:**
- **Laravel Filesystem** (native abstraction)
- **Local Driver:** Default for simplicity
- **Cloud Drivers:** S3, Google Cloud, DigitalOcean Spaces (configurable)

**Caching:**
- **File Cache (Default):** Simple, no extra setup
- **Redis (Recommended for Production):** 
  - In-memory cache for performance
  - Session storage
  - Queue driver for faster job processing

**Job Queue:**
- **Database Queue (Default):** Works out-of-box
- **Redis Queue (Production):** Faster, more reliable
- **Supervisor:** Process manager to keep queue workers running

**PDF Generation:**
- **DomPDF** or **Snappy (wkhtmltopdf wrapper)**
  - Generate invoices, receipts, reports, contracts
  - HTML to PDF conversion

**Excel Import/Export:**
- **Laravel Excel (PhpSpreadsheet wrapper)**
  - Import leads from CSV/Excel
  - Export reports to Excel

**Image Processing:**
- **Intervention Image**
  - Resize uploaded images
  - Generate thumbnails
  - Optimize file sizes

**Localization:**
- **Laravel Localization (native)**
- **Laravel Lang package:** Pre-translated validation messages in Bangla

**Development Tools:**
- **Laravel Telescope:** Debugging assistant (requests, queries, jobs, exceptions)
- **Laravel Debugbar:** Development toolbar (query count, execution time)
- **PHPUnit:** Automated testing framework
- **Laravel Pint:** Code formatting/linting (PSR-12 standard)

**Version Control:**
- **Git**
- **GitHub/GitLab/Bitbucket:** Repository hosting

---

### 6.2 Technology Stack Justification

**Why NOT a JavaScript SPA (React/Vue/Angular)?**

**Considered:** React + Laravel API
**Rejected Because:**
- ❌ Massive complexity overhead (API development + state management + frontend routing)
- ❌ SEO challenges (student portal needs to be indexable)
- ❌ Longer development time (2-3x slower)
- ❌ Harder to find developers in Bangladesh who excel at both backend + modern frontend
- ❌ Deployment complexity (separate frontend build/deploy)
- ❌ User experience not significantly better for internal tools

**Laravel Livewire Provides:**
- ✅ 90% of SPA benefits (reactivity, dynamic updates) with 10% of complexity
- ✅ SEO-friendly (server-rendered)
- ✅ Single codebase, single deployment
- ✅ Faster development
- ✅ Easier to maintain
- ✅ Laravel developers abundant in Bangladesh

**Why NOT Microservices?**

**Considered:** Separate services for CRM, Finance, HRM, etc.
**Rejected Because:**
- ❌ Extreme complexity for a single-agency system
- ❌ Operational overhead (managing 5+ services)
- ❌ Network latency between services
- ❌ Distributed transactions are nightmares
- ❌ No real benefit at this scale (<10,000 users)

**Monolithic Architecture Provides:**
- ✅ Simple deployment (one server, one app)
- ✅ ACID transactions across modules
- ✅ Faster performance (no network calls)
- ✅ Easier debugging
- ✅ Can always extract microservices later if needed (YAGNI principle)

**Why MySQL over PostgreSQL?**

**PostgreSQL Advantages:**
- More advanced features (full JSON querying, better indexing)
- Better for complex analytics

**MySQL Chosen Because:**
- ✅ Simpler administration
- ✅ More familiar to typical hosting providers
- ✅ Slightly faster for simple queries (this app's 90% use case)
- ✅ Excellent for 99% of this application's needs
- ✅ More Laravel developers in Bangladesh comfortable with MySQL

---

## 7. DEPLOYMENT ARCHITECTURE & INFRASTRUCTURE

### 7.1 Recommended Infrastructure (Production)

**Server Architecture: Single-Server Monolith (Initial), Scalable to Multi-Server**

**Phase 1: Single Server (Handles 1-3 branches, 50 employees, 5,000 students)**

**Server Specifications:**
- **VPS/Cloud Server:** DigitalOcean Droplet, AWS EC2, Linode, Vultr, or local Bangladeshi provider
- **CPU:** 4 vCPUs
- **RAM:** 8 GB
- **Storage:** 160 GB SSD
- **Bandwidth:** 4 TB/month
- **OS:** Ubuntu 22.04 LTS
- **Estimated Cost:** $40-60/month

**Server Stack:**
- **Web Server:** Nginx 1.24+
  - Reverse proxy, SSL termination
  - Serves static assets directly (bypasses PHP for images/CSS/JS)
  - Gzip compression enabled
- **Application Server:** PHP 8.2+ with PHP-FPM
  - OPcache enabled (compiles PHP once, serves from memory)
  - Process manager (PHP-FPM) with optimized pool settings
- **Database:** MySQL 8+ (same server initially)
  - Dedicated 2GB RAM allocation
  - Optimized my.cnf (InnoDB buffer pool, query cache)
- **Cache/Queue:** Redis 7+
  - 1GB RAM allocation
  - Handles sessions, cache, job queue
- **Process Manager:** Supervisor
  - Keeps Laravel queue workers running
  - Auto-restarts on failure
  - Manages 3-5 queue worker processes

**Storage Strategy:**
- **Application Code:** `/var/www/meridian-unison/`
- **Uploaded Files:** `/var/www/meridian-unison/storage/app/documents/`
  - Daily backup to cloud storage
- **Database:** `/var/lib/mysql/`
- **Logs:** `/var/www/meridian-unison/storage/logs/`
  - Rotated daily, compressed weekly

**Backup Storage:**
- **Cloud Storage:** AWS S3 or DigitalOcean Spaces
  - Daily database dumps (compressed, encrypted)
  - Weekly full file backups
  - Cost: ~$5-10/month for 50GB

**Domain & SSL:**
- **Domain:** `agency.meridian.com` (main app), `portal.agency.com` (student portal)
- **SSL Certificate:** Let's Encrypt (free, auto-renewed via Certbot)
- **DNS:** Cloudflare (free tier - CDN + DDoS protection + DNS management)

**Total Estimated Monthly Cost (Phase 1):**
- Server: $50
- Backup Storage: $10
- Domain: $12/year (~$1/month)
- **Total: ~$61/month**

---

**Phase 2: Scaled Architecture (10+ branches, 200+ employees, 20,000+ students)**

**Multi-Server Setup:**

**Server 1: Application Server (Web/App tier)**
- 8 vCPU, 16 GB RAM, 50 GB SSD
- Runs: Nginx + PHP-FPM + Laravel application
- Serves HTTP requests
- Cost: ~$90/month

**Server 2: Database Server**
- 4 vCPU, 16 GB RAM, 300 GB SSD
- Runs: MySQL 8+ (dedicated, optimized)
- Daily backups to S3
- Optional: Read replica for reporting queries
- Cost: ~$100/month

**Server 3: Cache/Queue Server**
- 2 vCPU, 4 GB RAM, 20 GB SSD
- Runs: Redis (cache + sessions + queue)
- Runs: Supervisor (queue workers)
- Cost: ~$25/month

**Server 4: File Storage (Optional, or use S3)**
- Object storage for documents (AWS S3, DigitalOcean Spaces)
- CDN integration (CloudFront, Cloudflare)
- Cost: ~$20/month for 200GB

**Load Balancer (If horizontal scaling needed):**
- DigitalOcean Load Balancer or AWS ALB
- Distributes traffic across multiple app servers
- Cost: ~$12/month

**Total Phase 2 Cost: ~$250-300/month**

---

### 7.2 Server Setup & Provisioning

**Automated Server Provisioning (Recommended):**

**Option 1: Laravel Forge (Easiest, Recommended for Non-DevOps Teams)**
- **What:** Server management SaaS by Laravel creators
- **Features:**
  - One-click server provisioning on any cloud provider
  - Automatic Nginx/PHP/MySQL setup
  - Zero-downtime deployments (Git integration)
  - SSL certificate management (auto-renew)
  - Scheduled tasks (Laravel cron) setup
  - Queue worker management
  - Database backups
  - Server monitoring
- **Cost:** $12/month (manages unlimited servers)
- **Perfect For:** Teams without dedicated DevOps engineer
- **Setup Time:** 10 minutes to fully deployed Laravel app

**Option 2: Manual Server Setup (Cost-Effective, More Control)**
- Use Laravel deployment scripts
- SSH into server, run provisioning script
- Install stack manually (Nginx, PHP, MySQL, Redis, Supervisor)
- Setup deployment via Git hooks or Deployer
- **Cost:** $0 (your time)
- **Setup Time:** 2-4 hours (first time), 30 min (subsequent)

**Option 3: Docker Containerization (Advanced)**
- Not recommended for initial deployment (unnecessary complexity)
- Consider if running multiple Laravel apps on same infrastructure

**Deployment Workflow (Using Laravel Forge):**
1. Push code to Git repository (GitHub)
2. Forge auto-detects push
3. Forge pulls latest code to server
4. Runs deployment script:
   - `git pull origin main`
   - `composer install --no-dev --optimize-autoloader`
   - `php artisan migrate --force`
   - `php artisan config:cache`
   - `php artisan route:cache`
   - `php artisan view:cache`
   - `php artisan queue:restart`
5. Zero-downtime deployment complete (~30 seconds)
6. Slack/email notification sent: "Deployment successful"

---

### 7.3 Database Architecture & Optimization

**Database Design Principles (Already Implemented in Schema):**
- Normalized to 3NF (third normal form) for data integrity
- Strategic denormalization for performance (e.g., student's primary_counselor_id cached)
- Polymorphic relationships for flexibility (stewardships, activities, documents)
- JSON columns only for truly dynamic data (settings, custom fields)
- Comprehensive indexing strategy

**Database Performance Optimization:**

**Indexing Strategy:**
- **Primary Keys:** Auto-indexed (InnoDB clustered index)
- **Foreign Keys:** Indexed automatically on migration
- **Composite Indexes:**
  - `stewardships`: (stewardable_type, stewardable_id, is_active)
  - `activities`: (subject_type, subject_id, created_at DESC)
  - `students`: (branch_id, student_status, enrollment_date)
- **Full-Text Indexes:**
  - `students`: (first_name, last_name, email, phone, student_code)
  - `leads`: (first_name, last_name, email, phone)
- **Avoid Over-Indexing:** Only index columns used in WHERE, JOIN, ORDER BY (indexes slow down writes)

**Query Optimization:**
- **Eager Loading:** Always load relationships in advance (prevents N+1 queries)
  ```
  // Bad: $students = Student::all(); (then $student->invoices in loop = N+1)
  // Good: $students = Student::with('invoices', 'stewardships.user')->get();
  ```
- **Select Only Needed Columns:** Don't use `SELECT *`, specify columns
- **Chunking Large Datasets:** Process 1,000 students in chunks of 100 (prevents memory exhaustion)
- **Database Query Monitoring:** Use Laravel Telescope to identify slow queries (>100ms)

**Database Maintenance:**
- **Daily:** Automated backups (mysqldump) uploaded to S3
- **Weekly:** ANALYZE TABLE (updates statistics for query optimizer)
- **Monthly:** OPTIMIZE TABLE (reclaims fragmentation, done during low-traffic hours)
- **Quarterly:** Review slow query log, add indexes as needed

**Connection Pooling:**
- MySQL `max_connections`: Set to 200 (default 151)
- Laravel database config: Connection pooling handled by PHP-FPM workers
- Each PHP-FPM worker maintains 1 persistent connection

**Backup Strategy:**
- **Frequency:** Daily at 2:00 AM (low traffic)
- **Method:** `mysqldump` with `--single-transaction` (consistent snapshot, no table locks)
- **Retention:** 7 daily, 4 weekly, 12 monthly backups
- **Storage:** Encrypted, compressed, uploaded to S3 (separate AWS account for security)
- **Restore Testing:** Monthly restore to staging server (verify backups work)

---

## 8. IMPLEMENTATION ROADMAP

### 8.1 Development Phases (Agile Sprints)

**Project Duration: 6-9 Months (Depends on team size)**

**Recommended Team:**
- 1 Product Owner (your role - requirements, acceptance)
- 2 Senior Laravel Developers (full-stack with Livewire experience)
- 1 UI/UX Designer (Tailwind CSS expertise)
- 1 QA Tester (manual testing, later automated)
- 1 DevOps/Server Admin (part-time, or use Laravel Forge)

**Sprint Structure:**
- Sprint Duration: 2 weeks
- Sprint Planning: Monday (plan sprint, estimate tasks)
- Daily Standups: 15 minutes (what done, what today, blockers)
- Sprint Review: Friday week 2 (demo to stakeholders)
- Sprint Retrospective: Friday week 2 (what went well, what to improve)

---

### 8.2 Detailed Implementation Phases

---

**PHASE 1: FOUNDATION (Sprints 1-3, Weeks 1-6)**

**Sprint 1: Core Infrastructure & Authentication**
- Server provisioning (Forge or manual)
- Laravel 11 installation, Git repository setup
- Database design finalized (all table migrations)
- Multi-tenancy architecture (Agency → Branch scoping)
- User authentication (staff + student separate guards)
- Role & permission system (seeders for default roles)
- Base UI design system (Tailwind config, color palette, typography, component library)
- **Deliverable:** Login works for staff and students, roles assigned, empty dashboard loads

**Sprint 2: User Management & Settings Core**
- Employee CRUD (create, read, update, deactivate)
- Branch management
- Agency settings (logo, contact, timezone, currency)
- Profile management (staff can edit own profile, change password)
- Password reset flow
- Email configuration (SMTP settings UI, test email feature)
- **Deliverable:** Agency owner can create branches, employees, configure settings

**Sprint 3: The Stewardship Engine & Activity Logging**
- Stewardships polymorphic table and relationships
- Stewardship pod UI component (reusable across all modules)
- Activity logging system (polymorphic activities table)
- Timeline component (reusable, displays activities + comments)
- Comment system (polymorphic comments with @mentions)
- Notification system foundation (database notifications)
- **Deliverable:** Can assign multi-person pods to a test entity, see activity timeline, post comments with @mentions

---

**PHASE 2: CLIENT LIFECYCLE CORE (Sprints 4-7, Weeks 7-14)**

**Sprint 4: Lead Management**
- Lead CRUD (all fields from spec)
- Lead list view (filters, search, sorting, pagination)
- Lead detail view (summary, tabs for details/timeline/tasks)
- Lead status workflow (New → Contacted → Qualified → Converted → Disqualified)
- Lead assignment (stewardship pod assembly)
- Lead import from CSV (basic version)
- **Deliverable:** Full lead management, can create/assign/track leads

**Sprint 5: Visitor & Appointment Management**
- Visitor entity and CRUD
- Calendar view (monthly, weekly, daily views)
- Appointment scheduling UI (from lead or direct)
- Visitor check-in interface (receptionist workflow)
- Antechamber widget (waiting visitors with live timer)
- Lead → Visitor conversion (appointment handoff)
- **Deliverable:** Can schedule appointments, check in visitors, track wait times

**Sprint 6: Student Management Core**
- Student entity (complete schema from spec)
- Student creation (from visitor or direct from lead)
- Student detail page (the "War Room" with pod header, summary cards)
- Student timeline (unified activity stream)
- Student list view (filters, search, export)
- Student stages (enrollment → document collection → application → visa → departure)
- Stage progression workflow
- **Deliverable:** Full student management, can convert visitors to students, track journey

**Sprint 7: Document Management**
- Document entity (polymorphic)
- Document types & categories
- Document upload interface (drag-drop, multiple files)
- Document approval workflow (pending → approved/rejected)
- Document version control (replace rejected documents)
- Document expiry tracking (passport expiry alerts)
- Document list views (by student, by type)
- **Deliverable:** Complete document system, students can upload, staff approve/reject

---

**PHASE 3: OPERATIONS (Sprints 8-11, Weeks 15-22)**

**Sprint 8: Application Orchestration**
- University and Course management (CRUD)
- Application entity (linked to student + university)
- Application Kanban board (Livewire component)
- Drag-drop stage progression
- Application detail view
- Application stewardship (Application Manager role)
- **Deliverable:** Can manage universities/courses, create applications, track via Kanban

**Sprint 9: Task & Project Management**
- Task entity (polymorphic - can link to student, lead, application, or standalone)
- Task CRUD, task assignment (via stewardships)
- Task list views (my tasks, team tasks, overdue)
- Project entity (groups tasks)
- Project detail page (task list, timeline, documents)
- Task templates (pre-defined checklists)
- **Deliverable:** Full task management, projects for onboarding/document checklists

**Sprint 10: Financial Core - Invoicing**
- Chart of accounts (seed default accounts)
- Invoice entity (all fields from spec)
- Invoice creation UI (line items, tax calculation)
- Invoice templates
- Invoice list view (filters, aging)
- Invoice detail view (render invoice, track payments)
- Invoice status workflow (draft → issued → sent → paid)
- **Deliverable:** Can create invoices, track payment status, view aging

**Sprint 11: Financial Core - Payments**
- Payment entity
- Payment recording UI (all payment methods: cash, bank, bKash, etc.)
- Payment allocation to invoices
- Receipt generation (PDF)
- Payment history
- Multi-currency support (exchange rates)
- **Deliverable:** Can record payments, generate receipts, track in multiple currencies

---

**PHASE 4: HUMAN RESOURCES (Sprints 12-15, Weeks 23-30)**

**Sprint 12: Attendance Management**
- Attendance entity
- Manual punch in/out (employee self-service)
- Admin manual attendance entry
- Attendance list views (daily, monthly calendar grid)
- Late arrival tracking
- Biometric import (CSV upload, field mapping)
- **Deliverable:** Full attendance tracking, import from biometric devices

**Sprint 13: Leave Management**
- Leave types configuration (all BD leave types from spec)
- Leave balance tracking (accrual calculation)
- Leave request submission (employee)
- Leave approval workflow (manager)
- Leave calendar (team availability view)
- Leave balance reports
- **Deliverable:** Complete leave system, employees can request, managers approve, balances auto-calculate

**Sprint 14: Payroll Foundation**
- Salary structure (basic, HRA, allowances, deductions)
- Salary structure assignment to employees
- Payroll run creation (monthly processing)
- Payslip generation (PDF)
- Commission integration (fetch from finance module)
- **Deliverable:** Can process monthly payroll, generate payslips

**Sprint 15: HRM Extensions**
- Recruitment module (job postings, applications, interviews)
- Onboarding/offboarding checklists
- Performance review cycles (basic goal tracking, review forms)
- Employee document vault
- Provident fund tracking
- **Deliverable:** End-to-end HRM, recruitment to exit

---

**PHASE 5: AUTOMATION & COMMUNICATION (Sprints 16-18, Weeks 31-36)**

**Sprint 16: Workflow Automation Engine**
- Workflow builder UI (drag-drop visual builder)
- Trigger system (event listeners for all defined triggers)
- Action system (send email, create task, change status, etc.)
- Workflow execution engine (queue-based)
- Workflow templates (pre-built common workflows)
- **Deliverable:** Can create "If-This-Then-That" workflows, auto-execute on triggers

**Sprint 17: Integration Hub**
- Inbound webhook receiver (unique URL generator)
- Visual field mapper (map external fields to Meridian fields)
- Facebook Lead Ads integration (OAuth, form selector, field mapper)
- Outbound webhook broadcaster (send data on events)
- Integration dashboard (monitor health, logs, errors)
- **Deliverable:** Can capture Facebook leads in real-time, send data to external systems

**Sprint 18: Broadcast & Communication Suite**
- Email campaign builder (drag-drop email designer)
- Segmentation engine (visual query builder)
- SMS campaign builder
- Campaign scheduling
- Campaign analytics (open rates, click rates)
- Email/SMS template library
- Internal channels (team chat)
- **Deliverable:** Can send email/SMS campaigns, track analytics, team chat works

---

**PHASE 6: STUDENT PORTAL (Sprints 19-21, Weeks 37-42)**

**Sprint 19: Student Portal - Core**
- Student portal authentication (separate guard)
- Student dashboard (journey progress, action items, team display)
- Student profile & settings
- Document upload (student side)
- Invoice viewing
- **Deliverable:** Students can login, see dashboard, upload documents, view invoices

**Sprint 20: Student Portal - Interaction**
- Payment processing (integrate payment gateways: bKash, SSLCommerz)
- Messaging system (chat with pod)
- Application status view (for students)
- Timeline view (student sees their journey)
- **Deliverable:** Students can pay online, message team, track applications

**Sprint 21: Alumni Features**
- Alumni network (community forum)
- Referral system (unique links, tracking)
- Testimonial submission
- Alumni-specific portal sections
- **Deliverable:** Full alumni engagement features

---

**PHASE 7: REPORTING, ADMIN & POLISH (Sprints 22-24, Weeks 43-48)**

**Sprint 22: Reporting & Analytics**
- Dashboard widgets (all dashboards: Executive, Branch, Personal)
- Pre-built reports (15+ reports from spec: P&L, Student reports, HR reports)
- Custom report builder (7-step wizard)
- Report export (Excel, PDF, CSV)
- Report scheduling (email delivery)
- **Deliverable:** All dashboards and reports functional

**Sprint 23: System Administration**
- Data import/export (bulk import for all entities)
- Backup & restore UI
- System health dashboard
- Error log viewer
- Performance monitoring
- Maintenance mode controls
- **Deliverable:** Full admin tools, can monitor system health, perform backups

**Sprint 24: Localization & Final Polish**
- Bangla translation (all UI strings, 100% coverage)
- Language switcher (all pages)
- Mobile responsive testing and fixes (all key pages)
- Performance optimization (query optimization, caching, image compression)
- Security hardening (penetration testing, input validation)
- **Deliverable:** Fully translated, mobile-optimized, production-ready system

---

**PHASE 8: TESTING & LAUNCH (Sprints 25-26, Weeks 49-52)**

**Sprint 25: User Acceptance Testing (UAT)**
- Deploy to staging server (exact replica of production)
- Real agency staff test with real-world scenarios
- Bug tracking and fixing (prioritized: critical, high, medium, low)
- Performance testing (load test with simulated 100 concurrent users)
- Data migration from existing systems (Excel, old CRM, etc.)
- User training sessions (workshops with each department)

**Sprint 26: Production Launch & Stabilization**
- Production deployment (final cutover weekend)
- Go-live announcement
- Hypercare period (2 weeks post-launch, dev team on standby for immediate fixes)
- Monitor error rates, performance metrics, user feedback
- Hot-fix rapid response (24-hour SLA for critical bugs)
- Post-launch retrospective

---

### 8.3 Parallel Workstreams (Throughout Project)

**Ongoing (Every Sprint):**
- **Documentation:** Technical docs, user manuals, help articles (1 writer, part-time)
- **Testing:** QA tester tests completed features from previous sprint
- **Design:** UI/UX designer stays 1 sprint ahead (designs screens for upcoming sprint)
- **Stakeholder Demos:** End of each sprint, demo to agency owner/key users
- **Backlog Refinement:** Mid-sprint, Product Owner refines upcoming sprint backlog

---

## 9. LAUNCH READINESS CHECKLIST

### 9.1 Pre-Launch Checklist (2 Weeks Before Go-Live)

**Technical Readiness:**

- [ ] **Production Server Provisioned**
  - [ ] Server meets specifications (8GB RAM, 4 vCPU, 160GB SSD minimum)
  - [ ] Domain configured (agency.meridian.com, portal.agency.com)
  - [ ] SSL certificates installed and auto-renewal configured
  - [ ] Firewall rules configured (only ports 22, 80, 443 open)
  - [ ] Server monitoring enabled (uptime monitor, disk space alerts)

- [ ] **Application Deployment**
  - [ ] Code deployed to production
  - [ ] Environment variables configured (.env file with production settings)
  - [ ] Database migrated (all tables created)
  - [ ] Seeders run (default roles, permissions, settings, sample data removed)
  - [ ] File storage configured (S3 or local with backup)
  - [ ] Cache cleared and optimized (`php artisan optimize`)
  - [ ] Queue workers running (Supervisor configured, 3+ workers)

- [ ] **Third-Party Integrations Configured**
  - [ ] SMTP server configured and tested (send test email successful)
  - [ ] SMS provider configured and tested (send test SMS successful)
  - [ ] Payment gateways configured in sandbox, tested, switched to live mode
  - [ ] Facebook integration tested (test lead captured successfully)
  - [ ] Backup storage (S3) configured and tested (manual backup successful)

- [ ] **Database & Performance**
  - [ ] Database indexes verified (all migrations have proper indexes)
  - [ ] Database backup scheduled (daily cron job configured)
  - [ ] Slow query logging enabled (threshold: 1 second)
  - [ ] Redis configured and connected
  - [ ] Application cache warmed (settings, routes, views cached)

- [ ] **Security Hardening**
  - [ ] Debug mode disabled (`APP_DEBUG=false`)
  - [ ] Error pages customized (friendly 404, 500 pages, no stack traces)
  - [ ] HTTPS enforced (HTTP redirects to HTTPS)
  - [ ] CSRF protection enabled (Laravel default)
  - [ ] SQL injection protection verified (use Eloquent/Query Builder, no raw queries with user input)
  - [ ] XSS protection verified (Blade auto-escapes, manual checks on rich text fields)
  - [ ] File upload validation (only allowed types, max size enforced)
  - [ ] Rate limiting configured (login: 5 attempts/15 min, API: 60 requests/min)
  - [ ] Security headers configured (X-Frame-Options, X-Content-Type-Options, etc.)

- [ ] **Testing Completed**
  - [ ] All critical user journeys tested (Lead → Student, Invoice → Payment, Leave Request → Approval)
  - [ ] Cross-browser testing (Chrome, Firefox, Safari, Edge)
  - [ ] Mobile responsive testing (iPhone, Samsung Galaxy, various screen sizes)
  - [ ] Load testing completed (100 concurrent users, acceptable response times <1s)
  - [ ] No critical or high-priority bugs remaining (medium/low bugs logged for post-launch)

**Data Readiness:**

- [ ] **Data Migration Completed**
  - [ ] Existing leads imported (CSV import, verified counts match)
  - [ ] Existing students imported (verified all critical fields populated)
  - [ ] Existing employees imported (login credentials sent)
  - [ ] Historical financial data imported (invoices, payments for current fiscal year)
  - [ ] University and course database populated (100+ universities, 500+ courses)

- [ ] **Master Data Configured**
  - [ ] Agency information (logo, contact, branding) configured
  - [ ] All branches created (address, manager, working hours)
  - [ ] All departments created
  - [ ] All roles and permissions configured and tested
  - [ ] Chart of accounts verified (all required accounts present)
  - [ ] Leave types configured (accrual rules, quotas verified)
  - [ ] Service catalog populated (all consultancy services with pricing)
  - [ ] Email templates reviewed and approved (no lorem ipsum, agency branding applied)
  - [ ] SMS templates reviewed and approved

- [ ] **User Accounts Created**
  - [ ] All employees have accounts (credentials sent via email)
  - [ ] All active students have portal accounts (activation emails sent)
  - [ ] Test accounts created for each role (for training and support)

**Operational Readiness:**

- [ ] **Training Completed**
  - [ ] Branch Managers trained (2-hour session, recorded)
  - [ ] Counselors trained (3-hour session, hands-on, recorded)
  - [ ] Tele-Counselors trained (1.5-hour session)
  - [ ] Finance team trained (2-hour session on invoicing, payments, reports)
  - [ ] HR team trained (3-hour session on attendance, leave, payroll)
  - [ ] Receptionists trained (1-hour session on visitor check-in)
  - [ ] Training materials distributed (video links, PDF quick-start guides)

- [ ] **Documentation Ready**
  - [ ] User manuals completed (one per role, PDF format)
  - [ ] Help center articles published (50+ articles covering common tasks)
  - [ ] Video tutorials recorded (15+ key workflows)
  - [ ] System administrator guide (for IT staff, backup/restore procedures)

- [ ] **Support Infrastructure**
  - [ ] Support email configured (support@agency.com, monitored)
  - [ ] Support ticket system ready (or use email + spreadsheet for MVP)
  - [ ] Support team identified (who answers questions? Business hours?)
  - [ ] Known issues list published (any non-critical bugs users should be aware of)
  - [ ] Escalation path defined (L1: Support, L2: Senior Dev, L3: Product Owner)

- [ ] **Communication Plan Executed**
  - [ ] Go-live announcement sent to all staff (1 week prior, with exact date/time)
  - [ ] Go-live announcement sent to students (explaining portal activation)
  - [ ] "What to Expect" email sent (what's changing, what stays the same)
  - [ ] Launch day schedule published (cutover plan, who does what when)

**Cutover Plan (Go-Live Weekend):**

- [ ] **Friday Evening:**
  - [ ] Final backup of old system (if replacing existing software)
  - [ ] Deploy final code version to production
  - [ ] Run final database migration
  - [ ] Smoke test (quick test of critical paths)

- [ ] **Saturday (Cutover Day):**
  - [ ] 9:00 AM: Enable maintenance mode on old system (if applicable)
  - [ ] 9:30 AM: Final data sync (export any data created Friday evening, import to Meridian)
  - [ ] 10:00 AM: Verification (spot-check 20 random students, 10 invoices, data integrity)
  - [ ] 11:00 AM: Meridian Unison goes LIVE (maintenance mode off)
  - [ ] 11:30 AM: Send "We're Live!" email to all users
  - [ ] 12:00 PM: Monitor for errors (dev team on standby)
  - [ ] Ongoing: Hot-fix any critical issues immediately

- [ ] **Sunday:**
  - [ ] Morning check: Review error logs, user feedback, performance metrics
  - [ ] Fix any issues discovered
  - [ ] Final checks before Monday business hours

- [ ] **Monday (First Business Day):**
  - [ ] Dev team on-site or on video call (hypercare mode)
  - [ ] Rapid response to any user questions or issues
  - [ ] Monitor system performance closely
  - [ ] Collect feedback

---

### 9.2 Post-Launch Monitoring (First 30 Days)

**Daily (First Week):**
- Check error logs (any 500 errors? Fix within 4 hours)
- Review user feedback (support tickets, emails, messages)
- Monitor performance (response times, slow queries)
- Check queue health (jobs processing? Any failures?)
- Verify backups ran successfully

**Weekly (First Month):**
- User satisfaction survey (1-10 rating, what's working, what's not)
- Bug triage meeting (prioritize fixes)
- Performance optimization (address slow pages)
- Training reinforcement (additional sessions for struggling users)

**30-Day Review:**
- Retrospective meeting (what went well, what didn't, lessons learned)
- Metrics review (adoption rate, feature usage, error rate)
- Roadmap refinement (prioritize Phase 2 features based on feedback)

---

## 10. POST-LAUNCH SUPPORT & MAINTENANCE PLAN

### 10.1 Support Tiers

**Tier 1: User Support (Business Hours: Sat-Thu, 9 AM - 6 PM)**
- **Who:** Dedicated support person (can be trained admin staff or junior dev)
- **Handles:**
  - "How do I...?" questions
  - Password resets
  - Basic troubleshooting (can't upload file, page not loading)
  - User training refreshers
- **Response SLA:** 2 hours for normal, 30 minutes for urgent
- **Channel:** Email (support@agency.com), in-app "Help" button

**Tier 2: Technical Support (Business Hours + On-Call)**
- **Who:** Senior developer
- **Handles:**
  - System errors (500 errors, bugs)
  - Integration issues (payment gateway failing, email not sending)
  - Data issues (report showing wrong data)
  - Performance problems (page loading slowly)
- **Response SLA:** 4 hours for high priority, 24 hours for medium
- **Escalation:** Tier 1 escalates via ticket system or Slack

**Tier 3: Critical Emergency (24/7)**
- **Who:** Lead developer or DevOps
- **Handles:**
  - System down (complete outage)
  - Data breach or security incident
  - Database corruption
  - Critical payment processing failure (students can't pay, revenue loss)
- **Response SLA:** 1 hour
- **Escalation:** Automatic alert (server monitoring triggers SMS/call to on-call dev)

### 10.2 Maintenance Windows

**Regular Maintenance:**
- **When:** Every Sunday, 2:00 AM - 4:00 AM (lowest traffic time)
- **What:**
  - Deploy minor updates and bug fixes
  - Database optimization (ANALYZE, OPTIMIZE tables)
  - Clear old logs
  - Security patches (OS, PHP, MySQL)
- **Notification:** In-app banner 48 hours prior: "Scheduled maintenance Sunday 2-4 AM. Brief downtime possible."

**Emergency Maintenance:**
- Critical security patch or data integrity issue
- Can be deployed anytime (but notify users 1 hour prior if possible)
- Post-maintenance report (what was done, why, impact)

### 10.3 Update & Enhancement Cycle

**Monthly Minor Updates (Version 1.1, 1.2, 1.3...):**
- Bug fixes from previous month
- Small UI improvements
- Performance optimizations
- New report types based on user requests
- Deployed during regular maintenance window

**Quarterly Major Updates (Version 1.5, 2.0, 2.5...):**
- New modules or major features
- Significant UI/UX improvements
- Database schema changes (migrations tested extensively)
- Require user training/documentation updates
- Deployed with extra caution (staged rollout: test on staging, then production)

**Annual Platform Updates:**
- Laravel framework upgrade (e.g., Laravel 11 → 12)
- Major architecture improvements
- Security audit and hardening
- Comprehensive regression testing

### 10.4 Continuous Improvement Process

**Feedback Collection:**
- In-app "Feedback" button (on all pages, one-click to send suggestion)
- Monthly user survey (NPS score + open feedback)
- Quarterly focus groups (30-min session with 5-6 users per role)
- Support ticket analysis (most common issues become product improvements)

**Feature Request Pipeline:**
1. **Collect:** User submits request via feedback button
2. **Log:** Request logged in product backlog (Trello/Notion board)
3. **Vote:** Other users can upvote requests (most voted = higher priority)
4. **Triage:** Product Owner reviews monthly, categorizes (quick win, major feature, not planned)
5. **Roadmap:** Top requests added to quarterly roadmap
6. **Communicate:** Requesters notified when feature shipped

**Bug Bounty (Optional, Post-Maturity):**
- After 6 months of stable operation, open limited bug bounty program
- Security researchers can report vulnerabilities
- Rewards: ৳5,000 for critical, ৳2,000 for high, ৳500 for medium severity

---

## 11. TRAINING & DOCUMENTATION STRATEGY (CONTINUED)

### 11.2 Documentation Library (Expanded)

You should maintain a structured documentation set, all versioned alongside the application (e.g., in a `/docs` repo folder and/or a knowledge base system).

**1. Meridian Unison User Manual – Counselor Edition (40–50 pages, PDF)**  
Covered previously (chapters 1–9). Key attributes:

- Role-focused: only what counselors need.
- Illustrated: screenshots of every major screen.
- Scenario-driven: “How do I handle a walk-in who wants UK but then changes to Canada?” etc.

**2. Finance Manager Manual (30–40 pages)**

Chapters:

1. Orientation to Financial Module
2. Services & Pricing Models
3. Invoice Creation & Templates
4. Recording Payments (Cash, bKash, Bank, Card)
5. Handling Refunds
6. Commission Engine (Staff commissions)
7. Partner Commissions & Payouts (Module 18)
8. Expense Management & Approvals
9. P&L, Cash Flow, and Tax/VAT Reports
10. Monthly/Yearly Closing Checklist

**3. HR Manager Manual (35–45 pages)**

Chapters:

1. Employee Lifecycle (Onboarding → Active → Exit)
2. Attendance Setups (Shifts, Biometric import)
3. Leave Policies Configuration (Bangladesh-specific)
4. Leave Request Approval & Escalation
5. Payroll Processing (Step-by-step)
6. Festival Bonus & Provident Fund
7. Performance Reviews & PIPs
8. Training Programs & Sessions
9. HR Reports & Analytics
10. Compliance Considerations (labor law basics, data retention)

**4. Branch Manager Manual (40+ pages)**

This is a “management cockpit” guide.

Chapters:

1. Using the Branch Dashboard
2. Monitoring Leads & Conversions
3. Monitoring Counselor Workloads
4. Financial Oversight (Branch P&L)
5. Approving Expenses & Discounts
6. Managing Branch HR (attendance, performance)
7. Quality Control (visa success, complaint monitoring)
8. Partner Management (if branch-specific partners)
9. Branch Reporting to HQ

**5. Student Portal User Guide (15–25 pages, bilingual EN/BN)**

Audience: Students & Parents.

Chapters:

1. Logging In & Activating Your Account
2. Dashboard Overview (Journey Progress, Actions)
3. Uploading Documents (what, how, formats)
4. Checking Application & Visa Status
5. Viewing Invoices & Making Payments (bKash, Card, Bank)
6. Messaging Your Counseling Team
7. Accessing Resources (guides, templates, videos)
8. Alumni Features (for graduates; referrals, testimonials)
9. Security & Privacy (password, suspicious activity)

Style: Extremely simple language, step-by-step with large screenshots and callouts.

**6. Partner Portal Guide (for Sub-Agents, 20–30 pages)**

Chapters:

1. Introduction to Your Role as Partner
2. Logging In to Partner Portal
3. Submitting New Referrals
4. Uploading Initial Documents
5. Tracking Referral & Student Status
6. Understanding Commission Rules
7. Viewing Wallet & Requesting Payouts
8. Avoiding Duplicate/Conflict Cases
9. Using Resources (marketing materials, training)
10. Getting Support

**7. System Administrator Handbook (Internal IT, 25–35 pages)**

Chapters:

1. Infrastructure Layout (servers, domains, SSL)
2. Deployments (CI/CD or manual)
3. Backup & Restore Procedures (Module 7.4/7.5)
4. Monitoring & Logs (system health, error logs)
5. Security Management (password policy, 2FA, IP whitelisting)
6. Upgrades (Laravel, PHP, DB migrations)
7. Performance Tuning & Caching
8. Handling Incidents (outage, data corruption, security breach)
9. User Provisioning & Role Management
10. Integration Keys (SMS, email, payment, WhatsApp)

**8. Developer Documentation (for future extension)**

Even if initially you don’t have an internal dev team, you should keep technical docs:

- ERD diagrams (entity-relationship).
- API endpoints (if any exposed).
- Coding standards (PSR-12, naming conventions).
- Module boundaries (which code belongs where).
- Event & Workflow catalog (what events exist, what they trigger).

---

### 11.3 Online Help Center & Contextual Help

Beyond static PDFs, you want an **online help hub** accessible from within Meridian Unison.

**Help Center Structure (e.g., `/help`):**

- Categories (match roles/modules):
  - Getting Started
  - Leads & Students
  - Finance
  - HR & Payroll
  - Reports
  - Student Portal
  - Partner Portal
- Each article:
  - Clear title, short paragraphs, bullet lists.
  - Screenshots, short screencast links.
  - “Related Articles” at bottom.

**Contextual Help:**

- On each major screen, include:
  - A “?” icon top-right that:
    - Opens relevant help article in a side panel (overlay).
    - Has “Show me around” quick tips (e.g., highlight buttons with short text).

**Search:**

- Keyword search bar in Help Center.
- Indexed by:
  - Article title, body, tags (e.g., “invoice”, “refund”, “VAT”).

---

### 11.4 Training & Adoption Campaign

To ensure actual adoption (and not shelfware):

- **Pilot Branch Approach:**
  - Roll out to one branch first (Dhaka HQ).
  - Collect feedback, tune flows, fix friction points.
- **Internal Champions:**
  - Assign 1–2 “Power Users” per role.
  - They get deeper training and act as first-line internal trainers.
- **Gamification:**
  - First month: scoreboard of “% of tasks done in Meridian vs WhatsApp/Excel.”
  - Recognize teams that hit high adoption (e.g., 90% of leads logged same-day).
- **Feedback Loop:**
  - Simple feedback button in UI: “Got feedback?” → send to product owner.

---

## 12. SUCCESS METRICS & KPIs

To judge if Meridian Unison is successful post-launch, define **measurable KPIs** across 4 dimensions:

1. **Adoption & Usage**
2. **Operational Efficiency**
3. **Financial Impact**
4. **Quality & Satisfaction**

### 12.1 Adoption & Usage KPIs

**Per Role:**

- **Daily Active Users (DAU) / Monthly Active Users (MAU)** by role:
  - Counselors
  - Tele-Counselors
  - Branch Managers
  - Finance
  - HR
- **% of Staff Logging In at Least 4 Days/Week:**
  - Target: > 80%.

**Usage Depth:**

- Leads:
  - % of new inquiries logged as Leads (vs. still on WhatsApp/spreadsheets).
  - Target: > 95%.
- Tasks:
  - Average tasks created per counselor per week.
  - Task completion rate > X%.

### 12.2 Operational Efficiency KPIs

**Lead Management:**

- Average Time to First Contact (from lead creation):
  - Before Unison vs. After.
  - Target: Reduce to < 2 hours for digital leads, < 24 hours for others.
- Lead to Student Conversion Rate:
  - Track by source, by counselor, by branch.
  - Target: Improve by 20–30% over 6–12 months.

**Student Journey:**

- Average days from enrollment to application submission.
- Average days from document collection start to completion.
- % of students hitting deadlines without manual chasing.

**Productivity:**

- Number of students per counselor (manageable capacity).
- Time spent on admin vs. core counseling (can be estimated by survey + task/time data).

### 12.3 Financial KPIs

- **Revenue Growth:**
  - Compare monthly and yearly revenue pre- and post-implementation.
- **AR (Accounts Receivable) Days:**
  - Average days until invoice fully paid.
  - Target: Decrease (faster collections).
- **Overdue Receivables:**
  - Total overdue amount.
  - Target: Decrease as auto-reminders + escalation kick in.

- **Commission Accuracy:**
  - Difference between calculated vs. manually audited commission totals.
  - Target: 0 discrepancies.

- **Partner Contribution (Module 18):**
  - % of enrollments coming from partners.
  - Revenue per partner.
  - Profit after partner commissions.

### 12.4 Quality & Satisfaction KPIs

**Visa Success Rate:**

- Overall and per-destination (USA, UK, Canada, Australia).
- Trend pre-/post-Unison (as processes become more consistent & error-free).

**Student Satisfaction (NPS):**

- NPS (Net Promoter Score) from student feedback:
  - “On a scale of 0–10, how likely are you to recommend us?”
  - Compute NPS = %Promoters – %Detractors.
  - Target: Maintain NPS > +50.

**Staff Satisfaction:**

- Internal survey:
  - “Does the system make your job easier?” (1–5 scale).
  - “Do you feel you have a clear view of your responsibilities?”

**Partner Happiness (if using Partner Portal):**

- Partner-retention rate.
- Time to resolve partner queries.
- Accuracy & timeliness of partner payouts.

### 12.5 System & Reliability KPIs

- Uptime:
  - Target: 99.5%+ (allowing for maintenance windows).
- Average Response Time:
  - < 500 ms for main pages under normal load.
- Error Rate:
  - < 0.5% of requests returning 5xx errors.
- Backup & Restore:
  - Ability to restore within 2–4 hours of a disaster.

All of the above should be backed by **monitoring dashboards** (e.g., system health dashboard, internal reporting module).

---

## The Public Facade: Integrated Agency CMS (Detailed Specification)

---

### 1. THE PHILOSOPHY: "THE LIVING WEBSITE"

Most agencies have a "Dead Website"—a brochure that is updated once a year and is completely disconnected from the actual business. When a student gets a visa, it takes weeks to update the "Success Stories" page. When a counselor quits, their photo remains on the "Our Team" page for months.

**The Unison CMS Vision:** We are building a **Living Website**.
Because the CMS is part of the Monolith, it breathes the same air as your Operations.
1.  **Instant Truth:** A visa approved in the Back Office is a Success Story on the Front Office in 5 minutes.
2.  **Zero Maintenance:** You don't "manage the website." You manage your business, and the website updates itself.
3.  **Conversion Intelligence:** The website doesn't just "take emails." It injects data-rich Leads directly into the correct Stewardship Pods based on what page the visitor was looking at.

---

### 2. TECHNICAL ARCHITECTURE (THE MONOLITH STRATEGY)

We do NOT build a separate WordPress site. We serve the public website from the **same Laravel 11 application**.

#### 2.1 Domain & Routing Strategy
*   **Route Grouping:**
    *   `routes/web.php`: Public-facing CMS routes (Home, About, Services, Blogs).
    *   `routes/app.php`: Authenticated CRM routes (Dashboard, Students, Finance).
*   **Domain Mapping:**
    *   `agency.com` -> Points to `PublicController`.
    *   `portal.agency.com` -> Points to `StudentPortalController`.
    *   `app.agency.com` -> Points to `StaffController`.

#### 2.2 Performance & Caching (Critical)
Since the public traffic shares the database with the CRM, we must protect the database from load.
*   **Full Page Caching:** Implementation of `spatie/laravel-responsecache`.
    *   Public pages are generated ONCE and stored as static HTML in Redis.
    *   **Cache Busting:** When an Admin updates a "Service" in the backend, the system creates an Event (`ServiceUpdated`) which automatically clears the cache for the "Services" page.
*   **Asset Optimization:** All images uploaded to the CMS are auto-converted to WebP and resized into multiple breakpoints (mobile, tablet, desktop) using `spatie/laravel-medialibrary`.

---

### 3. DATABASE SCHEMA: THE CONTENT ENGINE

#### 3.1 Core CMS Tables
**cms_pages**
*   `id`, `title`, `slug` (e.g., `study-in-canada`), `layout_template` (e.g., `landing_page`, `standard`, `full_width`)
*   `meta_title`, `meta_description`, `og_image_path` (Social Share Image)
*   `is_published`, `published_at`
*   `content_schema` (JSON: Stores the order and configuration of blocks. E.g., `[{"type": "hero", "data": {...}}, {"type": "testimonials", "data": {...}}]`)

**cms_menus**
*   `id`, `name` (e.g., "Main Header", "Footer Links")
*   `items` (JSON: Recursive structure for dropdowns)

**cms_settings** (Global design)
*   `logo_path`, `favicon_path`
*   `brand_colors` (JSON: `primary`, `secondary`, `accent`)
*   `social_links` (JSON: Facebook, YouTube, Instagram URLs)
*   `contact_info` (JSON: Phone, Map Lat/Long, Address)

#### 3.2 The "Bridge" Tables (Connecting Ops to Web)
**success_stories** (The Proof)
*   `id`, `student_id` (FK to Students Table - The Source of Truth)
*   `public_title` (e.g., "How Rahim got into Oxford with a 6.0 IELTS")
*   `visa_scan_path` (Watermarked image)
*   `university_id` (FK), `country_id` (FK)
*   `counselor_id` (FK - "Mentored by...")
*   `is_featured_on_home` (Boolean)

**public_counselor_profiles** (The Team)
*   `user_id` (FK to Users Table)
*   `public_display_name`, `public_bio` (Rich Text)
*   `specializations` (JSON: ["UK Tier 4", "USA F1"])
*   `calendly_link` (or internal appointment link)
*   `is_visible`

**events** (Seminars/Webinars)
*   `id`, `title`, `slug`, `event_date`, `location_type` (Physical/Online)
*   `venue_address`, `webinar_link`
*   `capacity`, `registered_count`
*   `banner_image_path`

---

### 4. THE "LEGO" PAGE BUILDER (ADMIN UI)

We avoid the complexity of a "drag and drop" canvas. We use a **Stackable Block System**. The Admin selects a block type, fills in the fields, and stacks them.

**The Admin Workflow:**
1.  Go to CMS > Pages > Create New.
2.  Click **"Add Content Block"**.
3.  Choose from the library of 12 Pre-Built Components:

#### The Component Library (Blade Components)
1.  **The Hero (Impact Header):**
    *   Fields: Headline, Sub-headline, Background Image, Primary CTA Button (Link + Text), Secondary CTA.
2.  **The Stats Counter:**
    *   Fields: Dynamic Logic. (e.g., "Pull Total Visa Count from DB" + "Add Manual Buffer"). Displays "1,240+ Visas Granted" with counting animation.
3.  **The Success Carousel:**
    *   Fields: Filter by Country (e.g., "Show only UK stories"), Count (e.g., "Show last 5").
    *   *Logic:* Automatically pulls data from `success_stories`.
4.  **The Service Grid:**
    *   Fields: Select Services to display from Module 3.
    *   *Logic:* Renders cards with Icon, Title, and "Learn More" link.
5.  **The Team Spotlight:**
    *   Fields: Filter by Branch or Specialization.
    *   *Logic:* Renders counselor cards with "Book Appointment" buttons.
6.  **The University Finder:**
    *   Fields: Country Filter.
    *   *Logic:* Renders a searchable table of partner universities.
7.  **The Lead Capture Form:**
    *   Fields: Form Title, Hidden "Interest" Tag.
    *   *Logic:* Renders the Module 2 Lead Form.
8.  **The Testimonial Wall:**
    *   *Logic:* Masonry layout of alumni feedback.
9.  **The Video Embed:**
    *   Fields: YouTube/Vimeo ID.
    *   *Logic:* Lazy-loaded video player (doesn't slow down page load).
10. **The FAQ Accordion:**
    *   Fields: Repeater list of Questions & Answers.
11. **The Rich Text Block:**
    *   Fields: Full HTML editor for custom privacy policies, blog posts, etc.
12. **The Map Block:**
    *   Fields: Branch Selection.
    *   *Logic:* Renders Google Map pins for selected branches.

---

### 5. DYNAMIC CONTENT ENGINES (THE KILLER FEATURES)

#### 5.1 The Success Story Factory
*   **Trigger:** In the "Student War Room" (Module 5), the Application Stage moves to "Visa Approved."
*   **Prompt:** The Counselor sees a button: **"Publish Success Story"**.
*   **The Modal:**
    1.  **Photo:** Counselor uploads the student's photo or visa scan.
    2.  **Watermark:** System *automatically* overlays the agency logo on the image.
    3.  **Data:** System pre-fills University, Course, and Country from the application data.
    4.  **Quote:** Counselor types a quick quote from the student.
    5.  **Approval:** Clicks "Submit." The Marketing Manager gets a notification to "Approve & Publish."
*   **Result:** The website homepage is updated instantly with a new, verifiable success story.

#### 5.2 The "Smart" Counselor Routing
*   **Scenario:** A visitor is reading the "Study in Canada" page.
*   **The Sidebar:** The sidebar doesn't just show random contact info. It queries the `public_counselor_profiles` table for active staff with the tag "Canada Expert."
*   **The CTA:** "Talk to a Canada Specialist Now."
*   **The Action:** Clicking the button opens a WhatsApp chat directly with *that specific counselor* or books a slot on *their* Module 4 calendar.

#### 5.3 Event & Seminar Management
*   **Creation:** Admin creates "UK Spot Assessment Day" event.
*   **The Ticket:** When a student registers on the website:
    1.  They are created as a **Lead** in CRM (Source: "Event").
    2.  System generates a **PDF Ticket** with a QR Code.
    3.  Ticket is emailed/SMS'd to the student.
*   **The Event Day:**
    *   Receptionist uses the **Meridian Mobile App** to scan QR codes at the door.
    *   **Instant Update:** Lead status changes from "Registered" to "Attended" (Visitor).
    *   **Analytics:** Dashboard shows "Registrations vs. Actual Turnout %".

---

### 6. SEO & ANALYTICS SUITE

#### 6.1 Built-in SEO Intelligence
*   **Auto-Schema:** The system automatically injects JSON-LD Schema Markup.
    *   `Organization` schema on Home.
    *   `LocalBusiness` schema on Contact.
    *   `Event` schema on Seminar pages (makes events appear in Google "Events" tab).
    *   `Product` schema on University pages (displays star ratings in search results).
*   **Sitemap Automation:** `sitemap.xml` is regenerated nightly, including all active Services, Blogs, and University pages.

#### 6.2 UTM & Source Tracking
*   **The "Sticky" Cookie:** When a user lands on the site via a Facebook Ad (`?utm_source=facebook&utm_campaign=summer_promo`), the CMS stores these variables in a cookie.
*   **The Injection:** When they finally submit a Lead Form (even 3 pages later), these UTM parameters are injected hiddenly into the `leads` table.
*   **The ROI Report:** In Module 7 (Finance), you can run a report: "Revenue generated by Facebook Summer Promo Campaign."

---

### 7. THE FRONTEND UI/UX (VISITOR EXPERIENCE)

#### 7.1 Mobile-First "Thumb Design"
*   **Sticky Bottom Bar (Mobile):** On mobile screens, a permanent bar sits at the bottom:
    *   [📞 Call Now] | [💬 WhatsApp] | [Apply Online]
*   **Speed:** We aim for a Google PageSpeed score of 95+. We use "Lazy Loading" for images and defer all non-essential JavaScript.

#### 7.2 The "Am I Eligible?" Widget
Instead of a boring "Contact Us" form, we place an interactive widget on the Hero section.
*   **Input:** "I want to study [Masters] in [Canada] with a GPA of [3.5]".
*   **Logic:**
    *   If GPA < 2.0: "It might be difficult, but let's talk."
    *   If GPA > 3.0: "You are eligible! Book a priority consultation."
*   **Psychology:** This increases conversion rates by gamifying the lead capture.

#### 7.3 Localization
*   **English/Bangla Toggle:** Top right corner.
*   **Implementation:** Uses Laravel Localization. All static text is translatable. Dynamic content (Blogs) allows for dual-language entry in the Admin panel.

---

### 8. IMPLEMENTATION ROADMAP (CMS SPECIFIC)

**Sprint 1: The Foundation**
*   Setup Public Controller and View Layouts.
*   Implement `spatie/laravel-responsecache`.
*   Build the "Block System" database structure.

**Sprint 2: The Admin Editor**
*   Build the "Page Manager" in the Admin Dashboard.
*   Create the 12 Core Blade Components (Hero, Stats, Forms, etc.).

**Sprint 3: The Data Bridges**
*   Connect `Success Stories` to the frontend.
*   Connect `Counselor Profiles` to the frontend.
*   Connect `University Data` to the frontend.

**Sprint 4: Lead Capture & Events**
*   Build the "Smart Form" logic (UTM tracking, auto-assignment).
*   Build the Event Registration and QR Code generation system.

**Sprint 5: Polish & SEO**
*   Implement Schema Markup.
*   Mobile optimization (Sticky bars).
*   Performance audit (Image optimization).

---

You’re right to keep pushing on the “missing pieces” – these are the bits that make the system truly production‑grade in Bangladesh.

Because of the size, I’ll start by fully specifying **Module 17: WhatsApp Business Engine** at the same depth as your core modules. If this matches what you want, I can then do **Module 18 (Partner Portal)** and **Module 19 (Offline/PWA)** in separate replies, equally detailed.

---

# THE ULTIMATE EXPANSION

## WHATSAPP BUSINESS ENGINE  
**The Real-Time Conversation Layer for Bangladesh**

---

## Purpose & Position in the System

In the Bangladeshi context:

- Students respond faster on WhatsApp than email/SMS.
- Counselors already use personal WhatsApp numbers, creating data leaks, compliance issues, and zero auditability.
- Critical exchanges (documents, confirmations, reminders) happen *outside* the CRM.

**WHATSAPP BUSINESS ENGINE** brings WhatsApp into Meridian Unison as a **first-class communication channel**:

- All WhatsApp conversations are attached to Leads/Students.
- Counselors reply from within Unison; messages go out via WhatsApp Cloud API.
- The Workflow Engine (Module 13) can send WhatsApp templates automatically.

This module is not a “WhatsApp clone.” It is a **CRM-integrated communication layer**.

---

## Business Requirements

1. **Agency-Level WhatsApp Accounts**
   - Support **one or more** WhatsApp Business numbers per agency.
   - Map each number to a branch or function (e.g., “Dhaka Main,” “Chittagong Support”).

2. **Automatic Mapping to Leads/Students**
   - When a new WhatsApp message arrives:
     - If `phone` matches a Student/Lead → link conversation.
     - If not → create “WhatsApp Lead” and route to intake pod.

3. **24-Hour Session Compliance (Meta Rule)**
   - Free-form messages allowed only within 24 hours of user’s last message.
   - After 24 hours, only **approved WhatsApp templates** can be used to re-open the conversation.

4. **Central Shared Inbox**
   - Staff see **all conversations they are allowed to see**, with filters.
   - Individual counselors can focus on “My Conversations.”

5. **Workflow Integration**
   - Any event (Visa Approved, Payment Due, Appointment Reminder) can trigger a WhatsApp template send.

6. **Media & Documents Integration**
   - Images/pages received via WhatsApp can be stored directly as **Student Documents** (without manual download/upload).

7. **Audit & Reporting**
   - Every WhatsApp exchange is logged as a communication event on the student/lead timeline.
   - Reports on volume, response times, and outcomes.

---

## WhatsApp API Model & Configuration

### WhatsApp Cloud API Basics (Meta)

- WhatsApp Cloud API is hosted by Meta (no local hosting).
- Components:
  - `WABA` – WhatsApp Business Account (one per agency).
  - `Phone Number ID` – unique identifier for each WhatsApp number.
  - Access Token – used for authenticated API calls.
  - Webhooks – Unison will expose an endpoint to receive inbound messages and delivery receipts.

### WhatsApp Configuration in Unison

**whatsapp_channels** (one row per WhatsApp number)

- `id`
- `agency_id`
- `branch_id` (nullable; if null, it’s agency-wide)
- `channel_name` – “Dhaka Main WhatsApp”
- `phone_number` – e.g., “+8801712345678”
- `phone_number_id` – WhatsApp Cloud API ID (string)
- `waba_id` – WhatsApp Business Account ID
- `access_token` – encrypted string in DB (rotated manually when needed)
- `webhook_verify_token` – shared secret with Meta (to validate webhook)
- `default_assignment_pod_id` – optional FK to a stewardship pod (e.g., “WhatsApp Intake Pod”)
- `is_active` – bool
- `created_at`, `updated_at`

**Admin UI (Settings → Integrations → WhatsApp)**

- “Add WhatsApp Channel” form:
  - Phone Number, Phone Number ID, WABA ID, Access Token, Verify Token.
  - Assign to Branch, Optional Default Pod.
- “Test Connection” button:
  - Sends a test message to a configured test number; reports success/failure.

---

## Data Model for Conversations & Messages

### Conversation Abstraction

**whatsapp_conversations**

- `id`
- `agency_id`, `branch_id`
- `whatsapp_channel_id` – which number handled this conversation
- `customer_phone` – standardized full phone (E.164, e.g., +8801712345678)
- `student_id` (nullable) – linked if recognized as student
- `lead_id` (nullable) – linked if recognized as lead
- `session_start_at` – timestamp of latest user-initiated message
- `session_expires_at` – `session_start_at + 24 hours`
- `unread_count` – number of inbound messages not yet read by staff
- `assigned_to_user_id` (nullable) – which counselor/staff is “owner” of handling this chat
- `last_message_at` – latest message timestamp (any direction)
- `last_direction` – inbound/outbound
- `status` – Active, Dormant, Blocked
- `created_at`, `updated_at`

**Business Rules:**

- Only one **active conversation** per `customer_phone` per `whatsapp_channel`.
- If a second conversation exists, mark old as Dormant.

### Message Storage

**whatsapp_messages**

- `id`
- `whatsapp_conversation_id`
- `wamid` – Meta’s WhatsApp Message ID (for tracking status)
- `direction` – Inbound / Outbound
- `message_type` – text, image, document, audio, template, interactive
- `body` – text body (for text messages, template body after variable substitution)
- `media_url` – URL to stored media (in Unison, **not** Meta’s URL after download)
- `media_mime_type`
- `caption` – if media message has caption
- `template_name` – if outbound and type = template
- `status` – pending, sent, delivered, read, failed
- `sent_at`, `delivered_at`, `read_at`, `failed_at`
- `error_reason` – if failed
- `created_by_user_id` (nullable – for outbound from staff; null if system/workflow)
- `created_at`, `updated_at`

**Linking to CRM Activities**

Whenever a WhatsApp message is stored:

- A corresponding record in `communications` table (already in your spec) is created:
  - `communicable_type`: Lead/Student
  - `communicable_id`: student_id or lead_id
  - `communication_type`: WhatsApp
  - `direction`, `message_body`, timestamps

---

## Inbound Webhook Handling

### Webhook Endpoint

**URL Pattern:**

`POST /webhooks/whatsapp/{channel_token}`

- {channel_token} maps to `whatsapp_channels` row.

**Security:**

- Verify `X-Hub-Signature-256` using app secret.
- Check `webhook_verify_token` during initial verification.

### Inbound Flow

**Example Payload (simplified):**

```json
{
  "object": "whatsapp_business_account",
  "entry": [{
    "changes": [{
      "value": {
        "messages": [{
          "from": "8801712345678",
          "id": "wamid.HBgM...",
          "timestamp": "1716559700",
          "type": "text",
          "text": { "body": "Hi, I want to study in Canada" }
        }],
        "metadata": {
          "phone_number_id": "1234567890",
          "display_phone_number": "+8801711223344"
        }
      }
    }]
  }]
}
```

**Processing Steps:**

1. **Identify Channel:**
   - Use `phone_number_id` → find `whatsapp_channels` record.

2. **Normalize Customer Phone:**
   - From `from = "8801712345678"` → `+8801712345678`.

3. **Find or Create Conversation:**
   - Query `whatsapp_conversations` where:
     - `whatsapp_channel_id = this`
     - `customer_phone = this`
     - `status = Active`
   - If none → create new conversation.

4. **Link to Lead/Student:**
   - Check `students` table where phone/whatsapp_number = this number.
   - If not found, check `leads`.
   - If found, set `student_id` or `lead_id` on conversation.
   - If none found:
     - Create new `lead`:
       - `lead_source = "WhatsApp"`
       - `phone = normalized_number`
     - Assign default steward pod (Lead Intake).
     - Attach lead_id to conversation.

5. **Create whatsapp_messages Row:**
   - `direction = Inbound`
   - `type = text` (or image/document as per payload)
   - `body = "Hi, I want to study in Canada"`
   - `wamid` set, `status = delivered` (since inbound)

6. **Update Conversation Metadata:**
   - `session_start_at = now`
   - `session_expires_at = now + 24h`
   - `last_message_at = now`
   - `unread_count += 1`

7. **Create Communication Log:**
   - `type = WhatsApp`, `direction = Inbound`, link to Lead/Student.

8. **Notify Staff:**
   - If `assigned_to_user_id` is set:
     - Send notification to that user.
   - Else:
     - Notify default pod responsible (e.g., WhatsApp Intake).

---

## Outbound Message Sending (Manual)

### From Student/Lead Detail Page

In the Student War Room:

- Add “Send WhatsApp” button next to “Send Email”/“Send SMS.”

**Send WhatsApp Modal:**

1. **Mode Selection:**
   - “Free Form Message” (if session window OPEN).
   - “Template Message” (always available, but required if window CLOSED).

2. **Free Form Content:**
   - Textarea (max 1000 chars).
   - Emoji support.
   - Attachment option (image/document) – triggers media upload and sending.

3. **Template Content:**
   - Dropdown: Approved templates list (fetched from `whatsapp_templates`).
   - For selected template:
     - Show preview with variables placeholders.
     - Inputs for variables (e.g., {{1}} = student.first_name, {{2}} = visa_type).
     - Pre-fill from student data where possible.

4. **Channel Selection:**
   - If multiple WhatsApp numbers configured:
     - Dropdown: “Send from Dhaka Main,” “Send from Sylhet Branch.”

5. **Send Button:**
   - On click:
     - Creates `whatsapp_messages` row with `status = pending`.
     - Queues job that:
       - Calls WhatsApp Cloud API `/messages`.
       - On success: updates `status = sent`, `sent_at`.
       - On delivery/read: webhook will update.

---

## Session Window & Template Enforcement

### Determining Window State

For each conversation:

- `now <= session_expires_at` → **Open Window**.
- `now > session_expires_at` → **Closed Window**.

**UI Behaviour:**

- **Open:**
  - Text input enabled.
  - Hint: “You can send free-form messages for the next X hours.”

- **Closed:**
  - Text input disabled (gray, with tooltip).
  - Button: “Send Template to Reopen Conversation.”

### Template Management

**whatsapp_templates Table:**

- Synced manually from Meta or via an "Import Templates" feature.
- Fields:
  - `meta_template_id`, `name`, `language`, `status`, `category`, `components`.

**Admin UI (Settings → WhatsApp → Templates):**

- List of templates (name, language, status).
- Each template:
  - Preview of header/body/footer.
  - Example: 
    - Body: "Hi {{1}}, your payment of {{2}} BDT is due on {{3}}."

**Workflow Integration:**

- In Workflow Builder (Module 13), “Send WhatsApp Template” is an Action:
  - Select Channel
  - Select Template
  - Map variables from entity:
    - {{1}} = student.first_name
    - {{2}} = invoice.total_amount
    - {{3}} = invoice.due_date

---

## Shared Inbox UI (Team Management)

**Page:** `/communications/whatsapp`

**Filters at Top:**

- Channel: All / Dhaka / Chittagong
- Assigned To: Me / Unassigned / Specific user
- Has Unread: Yes/No
- Status: Active / Dormant

**Left Pane: Conversation List Items:**

Each item shows:

- Name: If student linked → Student Name. If lead → Lead Name or “+88017…”
- Chip for entity type: Student / Lead / New
- Last message: truncated
- Badge: “2 unread”
- Timer: “3h left” (until session closes)

**Assign/Reassign Buttons:**

- From list item dropdown:
  - “Assign to Me”
  - “Assign to [User…]”
- Stewardship concept:
  - For conversation tasks, we also use stewardships (optional).

---

## Media & Document Integration

### Inbound Media Storage

When WhatsApp sends an image/document:

1. Meta sends a media `id` in the message payload.
2. Unison makes an authenticated HTTP GET to fetch the media file.
3. File saved under `/storage/whatsapp/{channel_id}/{conversation_id}/{wamid}.{ext}`.
4. `whatsapp_messages.media_url` points to local storage path.

### “Save to Student Documents” Workflow

In the chat UI, on image/document:

- Right-click (desktop) or long-press (mobile) → context menu:
  - “Save as Student Document”
- Modal:
  - If conversation has `student_id`:
    - Show dropdown: Document Type (Passport, Transcript, Bank Statement, etc.)
    - Optional note: “Uploaded via WhatsApp on 20 Jan”
  - On Save:
    - Create `documents` record:
      - `documentable_type = 'App\Models\Student'`
      - `documentable_id = student_id`
      - `file_path = media_url`
      - `document_category` as selected
      - `uploaded_by_student_id` = student_id (source)
    - Update timeline: “Document from WhatsApp saved as Bank Statement.”

---

## Reporting & Analytics

### Conversation Metrics

**Report:** Communications → WhatsApp Report

- Filters:
  - Date range
  - Branch
  - Channel
  - Counselor / Staff
- Metrics:
  - Total conversations started.
  - Avg. response time (time between inbound and first outbound reply).
  - Conversations per counselor.
  - Leads created from WhatsApp.
  - Conversion rate: WhatsApp leads → Students.

### Template Performance

- For each template:
  - How many times sent.
  - Bounce/failure rate.
  - Subsequent actions (e.g., payment made within 48h after reminder template).

---

## 17.10 Permissions & Security

**Permissions:**

- `view_whatsapp_inbox` – can view all conversations.
- `reply_whatsapp_messages` – can send replies.
- `send_whatsapp_templates` – can send template messages (higher permission).
- `configure_whatsapp_channels` – admin-only.

**Data Privacy:**

- WhatsApp messages included in communication logs (auditable).
- Deletion rules:
  - Messages cannot be edited after sent.
  - Deletion is soft-delete (retain for audit, hide in UI).

---

## PARTNER / SUB-AGENT PORTAL  
**A Complete Spec for B2B Referral Management**

---

## Purpose & Role in Meridian Unison

Large Bangladeshi consultancies rarely grow only via direct walk-ins. They rely heavily on:

- Local teachers/tuition centers in cities like Rajshahi, Khulna, Barishal.
- Smaller one-room consultancies that don’t have direct university relationships.
- Overseas alumni or “uncles” referring cousins.

These **sub-agents / partners** need:

- A simple, secure way to submit leads.
- Transparent visibility into “what happened to my student?”
- Reliable, auditable commission tracking and payouts.

Module 18 delivers a **dedicated Partner Portal** that plugs into the core Unison engine:

- Creates a B2B acquisition channel.
- Reduces manual WhatsApp/phone status updates to partners.
- Brings the partner commission layer into the same commission engine used for staff.

---

## Personas & Core Use Cases

### Personas

1. **Partner Principal (Agency Owner/Referrer)**
   - Owns a local counseling shop or coaching center.
   - Refers students to your agency.
   - Wants: visibility+trust, clear commissions.

2. **Partner Staff (Counselors working under principal)**
   - Enters leads, uploads documents on behalf of students.

3. **Internal Partner Manager (Your staff)**
   - On your side: monitors partner performance.
   - Handles disputes, approves payouts, manages commission rates.

4. **Finance Manager (Internal)**
   - Processes partner payouts (bank transfer, bKash).
   - Needs accurate, auditable commission statements.

---

## Authentication & Architecture

### Separate Guard & Entry Point

- Partner Portal is a separate front door:
  - Example: `partners.agency.com` or `agency.com/partners/login`
- Uses its own guard (e.g., `partner_web` in Laravel terms).
- UI is simpler than staff portal, tuned for semi-technical users.

### Partner Identity Model

We distinguish:

- **Partner Organization** – the business entity that gets paid.
- **Partner User** – individual staff belonging to that partner.

This allows:

- One school/agency to have multiple staff logins.
- Commission aggregated per organization.

---

## Data Model

### Partner Organizations

**partners** table

- `id`
- `agency_id` – your agency (important for multi-tenant future)
- `partner_code` – auto-generated, e.g. `PRT-DKA-001`
- `name` – “Rajshahi Student Center”
- `type` – Tuition Center, Sub-Agency, Alumni, Individual Referrer
- `trade_license_no` (optional)
- `tax_id` / TIN (if registered)
- `contact_person_name`
- `contact_email`
- `contact_phone`
- `address`
- `city`, `district`, `country` (defaults Bangladesh)
- `status` – Active, Suspended, Inactive
- `logo_path` (optional)
- `joined_date`
- `remarks` (internal notes by your Partner Manager)
- `created_at`, `updated_at`

### Partner Users

**partner_users** table

- `id`
- `partner_id` (FK to partners)
- `name`
- `email` (login ID; unique per partner, not global)
- `phone`
- `role` – Owner, Staff (for partner portal RBAC)
- `password` (hashed)
- `last_login_at`
- `is_active`
- `created_at`, `updated_at`

Portal permissions are simple:

- Partner Owner:
  - Full access to all portal sections.
- Partner Staff:
  - Limited: can add leads, upload docs, view only those they created (or all of partner’s – configurable).

### Partner Agreement & Commission Terms

**partner_agreements** table

- `id`
- `partner_id`
- `agreement_title` – e.g. “Standard UG Referral Agreement – 2025”
- `effective_from`, `effective_to` (nullable for open-ended)
- `commission_model` – Flat, Percentage, Tiered, Per Country
- `commission_currency` – BDT (primarily)
- **For Flat Model:**
  - `flat_amount_per_student`
- **For Percentage Model:**
  - `percentage_of_service_fee` – e.g., 20 (%)
- **Optional Conditions JSON (for more complex rules)**:
  - Example structure:
    ```json
    {
      "by_country": {
        "UK": {"type": "percentage", "value": 15},
        "Canada": {"type": "flat", "value": 10000}
      },
      "min_service_fee": 50000
    }
    ```
- `payout_terms` – text: “Payable after student visa approved and 50% of fee received”
- `notes` – internal (e.g., negotiated exceptions)
- `is_active`
- `created_at`, `updated_at`

### Partner-Linked Leads & Students

We must link partners to leads/students at the DB level.

Add to **leads** table:

- `partner_id` (nullable)
- `partner_user_id` (nullable)
- `partner_reference_code` – if partner has an internal ref code

Add to **students** table:

- `partner_id` (nullable)
- `partner_user_id` (nullable)
- `partner_conversion_source` – e.g., "Direct Partner Referral", "Partner Upgraded Lead"

Rules:

- If a Lead has `partner_id`, and that Lead converts to Student, the Student inherits `partner_id` and `partner_user_id`.

### Partner Commission Tracking

We leverage the existing commission engine (Module 8), but add partner-specific records.

**partner_commissions** table

- `id`
- `partner_id`
- `student_id`
- `agreement_id` (FK to partner_agreements)
- `base_amount` – underlying reference amount (e.g., service fee used for calculation)
- `calculation_model_snapshot` (JSON) – store how this commission was calculated at the moment (for audit)
- `commission_amount` – amount due to partner
- `currency`
- `status` – Pending, Approved, Locked, Paid, Cancelled, Clawed Back
- `eligible_at` – date when commission became eligible (e.g., visa approved date)
- `approved_at`
- `paid_at`
- `notes` – internal notes (e.g., partial clawback reason)
- `created_at`, `updated_at`

**partner_payouts** table

- `id`
- `partner_id`
- `payout_code` (e.g., `PO-PRT-2025-001`)
- `amount`
- `currency`
- `method` – Bank Transfer, bKash, Cash
- `destination_details` (JSON) – bank account, bKash number, etc.
- `status` – Requested, Under Review, Paid, Rejected
- `request_date`
- `processed_by_user_id`
- `processed_at`
- `notes`
- `created_at`, `updated_at`

**partner_commission_payout_items** table

- `id`
- `payout_id`
- `commission_id` (FK to partner_commissions)
- `amount_applied` – typically equals commission_amount, but supports partial

---

## Partner Onboarding & Approval

### Registration Workflow

**Public Registration Page:**

- URL: `agency.com/partners/apply`
- Fields:
  - Business Name, Type, Contact Person
  - Email, Phone, Address, City/District
  - Description (who they are, how many students they refer yearly)
  - Attachments: trade license (optional at MVP)

**Flow:**

1. Partner submits form.
2. Creates:

   - Pending `partners` record (status = Pending Review).
   - Notification to internal Partner Manager.

3. Partner Manager reviews:
   - Calls/verifies.
   - Sets commission terms (`partner_agreements` record).
4. On approval:
   - Partner status → Active.
   - Create initial `partner_user` as Owner.
   - Send “Welcome Email” with portal credentials.

**Alternative:** Internal-only creation, no public registration.

---

## Partner Portal – UX & Features

### Login & Security

- URL: `partners.agency.com/login`
- Fields: Email, Password
- Forgot Password: Sends email reset link.
- 2FA: Optional for partner owners.

Separate guard – no access to main CRM via these credentials.

### 18.5.2 Navigation Structure

Top nav or sidebar (mobile-friendly):

1. **Dashboard**
2. **My Leads**
3. **My Students**
4. **Earnings & Payouts**
5. **Resources**
6. **Profile & Settings**
7. **Support / Contact Us**

---

### Partner Dashboard

**Key Cards:**

1. **Referrals Summary (This Year)**
   - Leads Submitted: 35
   - Students Enrolled: 8
   - Visa Approved: 5
   - Conversion Rate: 22.8%

2. **Earnings Overview**
   - Total Commission Earned: ৳ 95,000
   - Paid to Date: ৳ 60,000
   - Pending Commission: ৳ 35,000
   - “Request Payout” button

3. **Recent Activity**
   - “Rahim Ahmed – Visa Approved – Commission ৳ 10,000 added (Pending)”
   - “Sadia Khan – Enrolled – Commission estimate ৳ 7,500 created”

4. **Status Summary**
   - Leads by Stage: New, Contacted, Converted, Rejected
   - Students by Stage: Application, Visa, Traveled

---

### Lead Creation (Partner Side)

**Page:** My Leads → “Add New Lead”

Form is simplified vs internal staff:

- Basic Info:
  - Name
  - Email
  - Phone (required)
  - City/District
- Academic:
  - Highest qualification
  - Approx GPA
- Interest:
  - Destination country (select)
  - Intended Intake
- Documents (optional but encouraged):
  - Passport scan
  - Transcripts
- Notes:
  - “Any special conditions / background?”

**Duplicate Check:**

Upon submit:

- System checks if any lead/student exists with same phone/email (fuzzy match).
- If match found:
  - Show message: “A record with this phone/email already exists. This lead cannot be claimed.”
  - Optionally: “Submit as potential claim” → triggers an internal review (advanced).

If no match:

- Create Lead:
  - `lead_source = "Partner"`
  - `partner_id`, `partner_user_id` set.
- Assign to internal Lead Intake Pod.
- Partner sees this lead in “My Leads” with status “Submitted”.

**Note:** Partner cannot choose internal counselor; routing handled by your internal logic.

---

### My Leads (Partner View)

**Columns:**

- Lead ID (delta-coded or masked, e.g., L-023 not full CRM ID)
- Student Name
- Email
- Phone
- Destination
- Status:
  - New, Under Review, Rejected, Converted to Student
- Last Updated
- Actions:
  - View
  - Upload/Add Document
  - Add Note (public, partner-side only)

**Lead Detail (Partner):**

- Read-only view of basic lead fields.
- Internal notes not shown.
- Partner notes section (private to partner + internal staff; not student).

Status transitions visible to partner:

- “Under Review”
- “Qualified – Will be processed”
- “Rejected – Not eligible / Duplicate / Already working with us (reason visible at high level)”
- “Converted to Student – Now in My Students”

---

### My Students (Partner View)

Once a referred lead becomes a student:

- Appears in “My Students” list.

**Columns:**

- Student Name
- Destination Country
- Intake
- Overall Status:
  - Application in Progress
  - Visa Lodged
  - Visa Approved
  - Visa Rejected
  - Completed (Traveled / Alumni)
- Commission Status:
  - Not Eligible Yet
  - Eligible (Pending Approval)
  - Approved
  - Paid
- Last Activity (relative date)

**Student Detail (Partner):**

Privacy is crucial: partner sees **only what they need**, not internal business secrets.

**Sections:**

1. **Basic Profile:**
   - Name, City, Destination, Intake.
   - Internal student code (if you want to show).

2. **Status Timeline (Sanitized):**
   - Events such as:
     - “Documents Verified”
     - “Application Submitted to Univ of Toronto”
     - “Offer Received”
     - “Visa Lodged”
     - “Visa Approved”
   - Each with date.
   - Internal notes hidden.

3. **Commission Block:**
   - Commission Model: “Flat ৳ 10,000 per enrolled student” (or calculated %)
   - Base Amount (if allowed): e.g., Service Fee = ৳ 1,50,000 (optional – you decide if partner sees this)
   - Commission Amount: ৳ 10,000
   - Current Status:
     - Not Eligible Yet
     - Eligible from 10 Mar 2025 (Visa Approved)
     - Approved by Finance on 15 Mar 2025
     - Paid in Payout #PO-PRT-2025-002 on 20 Mar 2025

4. **Communication:**
   - Optionally: “Send Message to Agency” (for questions about student).
   - This creates a ticket or sends an internal note.

---

## Commission Logic & Lifecycle

### When Commission Becomes Eligible

Configurable in Settings → Partners → Commission Rules:

Examples:

- **Model A:** Eligible when:
  - Student status = “Visa Approved”
  - AND total student payments received ≥ X% of service fee.

- **Model B:** Eligible when:
  - Student status = “Enrolled” (post 1st installment)
  - No further condition.

**Implementation:**

- On relevant events (status/financial conditions), system checks:

  - Is this student linked to a `partner_id`?
  - Is there an active `partner_agreements` record?

- If yes:

  - Compute `base_amount` (service fee or custom logic)
  - Apply commission model (flat/percentage/by country)
  - Create `partner_commissions` record with:
    - `status = Pending`
    - `eligible_at = now`
    - `commission_amount` calculated

- Finance/Partner Manager can then review and set to `Approved`.

### Integration with Main Commission Engine

You already have commission splits for staff (counselor, tele-counselor, branch manager).

Two design options:

1. **Option 1 (Simpler):** Partner Commission is a separate track.
   - Staff commissions & partner commissions are independent.
   - Partner commission is “cost” booked in finance, not part of internal revenue split.

2. **Option 2 (Integrated):** Treat partner as a special “steward.”
   - Add a role: “Partner Steward” in stewardship engine.
   - Commission splits include partner as a participant (e.g. 20% to partner).
   - More complex but unifies logic.

**Recommendation:** Start with **Option 1**. Keep partner commissions separate from staff splits for clarity.

---

## Payout Request & Processing

### Partner Wallet

In Portal: Earnings & Payouts → “Wallet”

- Shows:
  - Total Earned (Lifetime)
  - Total Paid
  - Current Available Balance (sum of all `partner_commissions` with status Approved & not yet in a Paid payout)

List of all commissions:

- Student Name, Visa Approved Date, Commission Amount, Status, Linked Payout (if any).

### Payout Request Flow

1. Partner clicks “Request Payout.”
2. Modal:
   - Amount to withdraw: default = Full available balance (or allow partial).
   - Select Payout Method: Bank / bKash.
   - Fill Bank A/C or bKash Number (if not already stored).
3. On Submit:
   - Create `partner_payouts` record with status = Requested.
   - Associate relevant `partner_commissions` via `partner_commission_payout_items`.
   - Notify Finance Manager internally.

**Finance Processing (Internal):**

- Finance → Partner Payouts List:
  - See all requests, with details.
- Click payout:
  - Verify bank/bKash details.
  - Make external payment (via bank app/bKash merchant app).
  - In Unison: Mark as `Paid`.
  - Enter transaction reference (e.g., Bank Tnx ID, bKash TrxID).
- System:
  - Updates `partner_commissions` status = Paid.
  - Sends email/SMS + portal notification to partner.

---

## Duplicate Lead & Dispute Handling

### Duplicate Prevention

When partner tries to submit lead:

- Based on phone/email, system checks:
  - Existing Lead with `lead_source` ≠ "Partner" OR existing Student.

**If match:**

- Show:

  > “We’re already working with this student directly or via another partner, so this lead cannot be registered under your account.”

- Option (advanced): “Submit Claim”:
  - Partner may claim with evidence that they referred this student first.
  - Creates a `partner_lead_disputes` record for internal resolution.

**partner_lead_disputes** table

- `id`, `partner_id`, `student_id` or `lead_id`, `dispute_reason`, `evidence_documents`, `status` (Open, Resolved – Approved/Rejected), `resolution_notes`

Partner manager reviews and either:

- Approves: Link partner → Student, generate commission.
- Rejects: Maintain current link.

### Manual Linking (Internal)

Internal staff can:

- Link an existing student/lead to a partner (if partner brought them originally but data came from another channel).
- Add reason (for audit).

---

## Permissions & Security Boundaries

**Partner User (Portal):**

Can:

- View & create leads linked to their partner.
- View referred students & high-level statuses.
- View only their own commissions & payouts.
- Upload documents for their leads/students.
- View partner-wide stats (if Owner).

Cannot:

- See other partners’ data.
- Access internal CRM, finance, or HR data.
- See internal notes, staff commissions, or exact profit margins.

**Internal Users:**

Existing role/permission system controls:

- Who can view/manage partners.
- Who can approve commissions.
- Who can trigger payouts.

---

## Reporting & Analytics (Internal View)

**Reports:**

1. **Partner Performance Report**
   - By Partner:
     - Leads Submitted
     - Students Enrolled
     - Visa Success Rate
     - Revenue Attributed
     - Commission Paid
   - Useful to see which partners are valuable vs. high-effort/low-return.

2. **Partner Commission Liability Report**
   - Total commissions accrued (by partner, by period).
   - Paid vs. Pending.
   - Helps cash flow planning.

3. **Partner Conversion Funnel**
   - For each partner:
     - Leads → Qualified → Enrolled → Visa Approved.

4. **Top Partners Leaderboard**
   - Highest revenue partners.
   - Most consistent.

---

## Resources Section (Optional but Valuable)

In Partner Portal: “Resources” tab:

- Downloadable marketing materials:
  - PDFs about countries, services.
  - Approved banners & logos (to use in their local marketing).
- Training videos:
  - “How to qualify a lead”
  - “What documents to collect”
- News updates:
  - Commission changes.
  - New university partnerships.

---

## Integration with Automation Engine (Module 13)

Examples:

1. **When Partner Submits Lead:**
   - Trigger: Partner Lead Created.
   - Actions:
     - Send partner confirmation email.
     - Notify internal intake pod.
     - If no action in 24h → notify Partner Manager.

2. **When Student Visa Approved (Partner Student):**
   - Trigger: Student Status = Visa Approved AND student.partner_id IS NOT NULL.
   - Actions:
     - Create partner_commission entry.
     - Send partner “Congratulations, commission eligible” message.
     - Add to partner “Success Stories” count.

3. **When Partner Commission Paid:**
   - Trigger: partner_payout status = Paid.
   - Actions:
     - Send confirmation email to partner with statement PDF.
     - Update internal financial records.

---

## OFFLINE & PWA RESILIENCE  
**Keeping Meridian Unison Working in Bangladeshi Conditions**

---

## Purpose & Context

In Bangladesh, operations are frequently affected by:

- Power cuts and generator switchovers.
- Fluctuating mobile data or weak Wi-Fi (especially at education fairs, hotel venues, small town branches).
- ISP glitches (packet loss, DNS failures).

Without offline resilience:

- Leads collected at fairs are lost if connectivity drops mid-form.
- Visitor check-in halts when the receptionist’s internet hiccups.
- Counselors cannot access student info during key meetings if net drops.

**Module 19** ensures Meridian Unison remains usable and safe under low or no connectivity, especially for:

- Education fairs (high lead volume, poor internet).
- Branch front desks (visitor check-in, attendance).
- Counselors on laptops in client locations or coaching centers.

This is accomplished by:

- Turning Unison into a **Progressive Web App (PWA)**.
- Implementing **offline queues** for critical information capture.
- Providing a clear UX to staff and students about offline/online status.

---

## Scope of Offline Support

We do not make the entire system fully offline. Instead, we identify **critical journeys** that must never fail:

1. Fair & Marketing:
   - Capture new Leads (including minimal details).
2. Front Desk:
   - Visitor Check-in (existing Visitors and Students).
3. Counselor:
   - Access to basic student profiles already loaded during this session.
   - Saving consultation notes offline if needed.
4. Internal:
   - Simple task creation (linked to students) while offline.

Non-critical modules (reports, heavy analytics, CMS editing, etc.) can remain online-only.

---

## Offline UX Model

### Connection State Indicators

Across all web UIs (staff app, partner portal, student portal):

- A **global connection banner** is shown at the top of the viewport.

States:

1. Online (Green):
   - Banner hidden most of the time.
   - Optional small green dot in header.

2. Offline (Red):
   - Red banner fixed at top:
     - Text: “You are offline. Changes will be saved locally and synced when connection returns.”
   - Some controls disabled (e.g., live search), but critical forms enabled with offline queue.

3. Syncing (Amber/Yellow):
   - When device comes back online and sync begins:
     - Amber banner: “Reconnecting… Syncing X pending changes…”
   - Progress indicator shows items syncing.

4. Sync Complete (Green brief flash):
   - Brief message: “All offline changes synced successfully.”
   - Then returns to normal state.

Visual priority: This banner is always visible when offline or syncing.

### Offline-Safe Components

We explicitly mark some interfaces as “Offline-Safe” in design:

1. **Quick Lead Form:**
   - Minimal fields: Name, Phone, Interested Country, Notes.
   - Designed to be used at education fairs.

2. **Visitor Check-in Form:**
   - Search by phone or partial name.
   - If student already seen in current session, can be checked in offline.
   - If new visitor: simple Visitor record queued.

3. **Basic Student Snapshot Cache:**
   - When counselor opens a student profile online, a slim summary is cached locally for offline viewing:
     - Name, phone, email, destination, current stage, next appointment date, key notes (trimmed).

4. **Consultation Notes Draft:**
   - Counselor can type notes on student’s page even if offline.
   - Notes are stored in offline queue and later posted to timeline.

---

## PWA Architecture & Components

### Web App Manifest

A **manifest file** defines:

- App Name: “Meridian Unison”
- Short Name: “Unison”
- Icons: Multiple sizes (192x192, 512x512) PNG or WebP.
- Theme Color: Primary brand color.
- Background Color: White.
- Start URL:
  - For staff: `/app/dashboard`
  - For student portal: `/portal/dashboard`
- Display Mode: `standalone` (looks like a native app when “installed” on Android/iOS home screen).

Users can:

- “Add to Home Screen” to have Unison behave like an installed app.

### Service Worker Responsibilities

A service worker is a background script (registered by the browser) that:

- Intercepts network requests.
- Decides whether to:
  - Serve from cache.
  - Go to network.
  - Store requests for later (offline queue).

Core strategies:

1. **App Shell Caching:**
   - HTML shell, CSS, JS bundles cached during first install.
   - On subsequent visits, the shell loads from cache instantly, even offline.

2. **Static Asset Caching:**
   - Logos, icons, fonts, and static images are cached with long lifetimes.
   - Cache versioning used to invalidate old assets on deploy.

3. **API Call Interception:**
   - For certain API endpoints (e.g., posting leads, visitors), service worker stores the request in a local “Outbox” when offline instead of failing.

4. **Background Sync:**
   - When connectivity returns, service worker replays queued requests in order.

### Local Storage Technology Choice

We need:

- Reliable storage larger than localStorage (5MB limit).
- Structured query-like capabilities.

Use **IndexedDB** under the hood, wrapped by a small abstraction layer. The implementation details can be done with a wrapper library, but in spec:

Local structures:

- `offline_outbox` – queue of operations to sync.
- `cached_students` – recently viewed student snapshots.
- `cached_leads` – optionally, recent lead list for fair mode.

---

## Offline Data Structures (Client-Side)

We define logical “records” stored in IndexedDB. Not code, but conceptual.

### Offline Outbox Record

Fields:

- Unique client-side ID (local operation ID).
- Entity type: `lead`, `visitor`, `consultation_note`, `task`.
- HTTP method: `POST`, `PUT`, `PATCH`.
- API endpoint path: for example: `/api/leads`, `/api/visitors/checkin`.
- Payload: JSON representing the body (fields/values).
- Created at: local timestamp.
- Last attempted at: optional.
- Attempt count: integer to avoid infinite retries.
- Status: `pending`, `in_progress`, `synced`, `failed`.

Constraints:

- Only store minimal necessary PII.
- Protect with simple obfuscation/encryption if required by policy.

### Cached Student Snapshot

Fields:

- Student ID.
- Name.
- Phone.
- Email.
- Destination country.
- Intake.
- Current stage.
- Last updated on server.
- Last synced at (local).
- Key fields only; no sensitive documents.

Stored in `cached_students` store keyed by `student_id`.

For fairness; we do not store full documents or large notes offline by default to limit exposure.

---

## Critical Offline Use Cases (Flows & UX)

### Education Fair – Lead Capture Offline

**Scenario:**

- Counselors at a fair in a hotel hall.
- Mobile hotspot shared; connection unstable.

**Workflow:**

1. Counselors open “Fair Mode” in app:
   - `/fairs/quick-leads` (internal page).
   - Shows simplified, high-contrast lead capture form optimized for tablets/phones.

2. They enter minimal data:
   - Name, phone, interested country, intake, quick note.

3. Network Event:

   - If online:
     - Form submits normally via API.
     - Lead created on server.
     - Local “lite” copy stored for quick viewing if needed.

   - If offline:
     - Service worker intercepts the POST.
     - Does not try to send over network.
     - Instead, adds an entry to `offline_outbox`:
       - type: lead
       - endpoint: `/api/leads`
       - payload: form data.
     - UI shows:
       - “Saved offline. Will sync automatically when back online.”
     - The form resets for the next visitor.

4. Back Online:

   - When connectivity returns, service worker:
     - Iterates over `offline_outbox` items with type lead and status pending.
     - Posts them to `/api/leads`.
     - On success:
       - Marks `offline_outbox` entry as `synced`.
       - Receives lead ID from server.
       - Optionally, stores mapping `local_operation_id → lead_id`.
   - Dashboard for intake team:
     - “X offline leads synced from Fair Mode.”

**Staff Feedback:**

- At the end of the fair, manager can see “Total leads captured: 180 (150 live + 30 offline synced)”.

### Reception – Visitor Check-In Offline

**Scenario:**

- Branch receptionist is checking in visitors.
- ISP goes down for 10 minutes.

**Workflow:**

1. Reception screen: “Visitor Check-in” page already open.
2. They enter visitor’s phone or name:
   - If student profile was recently viewed on this device:
     - Their snapshot is in `cached_students`.
     - Reception can see mini profile offline (last synced data).
   - For new walk-ins:
     - Minimal fields: Name, phone, purpose (e.g., “USA consultation”).

3. Submit:

   - If online:
     - Standard flow: `/api/visitors/checkin`.
     - Notifications triggered to Success Pod.

   - If offline:
     - Service worker queues a record:
       - entity type: visitor
       - endpoint: `/api/visitors/offline-checkin` (or same as normal).
     - UI:
       - Shows local check-in confirmation:
         - “Checked in (Pending Sync). Please inform counselor manually if urgent.”
       - Displays a list of “Pending Check-Ins (Offline)” on screen.

4. Once online:

   - System syncs check-ins in order.
   - For each:
     - Creates Visitor in DB.
     - Backfills waiting time if necessary based on local timestamp.
     - Sends delayed arrival notifications to pods (if still relevant).

### Counselor – Student Profile & Notes Offline

**Scenario:**

- Counselor visits a coaching center or meets student in a cafe.
- Network drops temporarily.

**Workflow:**

1. Before going offline:
   - Counselor opens student profiles while online.
   - Each profile loads details and is cached in `cached_students`.

2. When offline:
   - Counselor revisits student list:
     - Student avatars, names, and status available for cached students.
     - Clicking a cached student opens an **Offline Profile View**:
       - Label: “Offline snapshot – last updated on {date/time}”
       - Shows basic details and last known stage.

3. Consultation Notes:

   - Counselor enters text note in “Add Note” area.
   - If offline:
     - Local entry created in `offline_outbox` with type `consultation_note`, endpoint `/api/students/{id}/notes`.
   - Notes appear immediately in UI as “Pending Sync” (grayed, with icon).
   - When online:
     - Notes are synced and become normal timeline entries.

---

## Conflict Resolution Strategy

### Types of Conflicts

1. **Same Record Updated Both Locally and on Server:**
   - Example: Counselor edits a student’s phone offline, but phone changed by another staff member online.

2. **Out-of-Order Operations:**
   - Example: Offline check-in attempts to create visitor for a lead that was converted to student while offline.

### Simplified Strategy (Recommended)

For this system, to avoid complexity:

- Prefer **append-only actions** offline:
  - Create new leads.
  - Create visitors.
  - Add new notes.
  - Not editing/deleting existing critical records offline.

Where edits are unavoidable, apply:

- **Last Write Wins**:
  - Server accepts the last received update as source of truth.
  - But logs conflict in an **Audit Log** for review.

**AuditLog Example Fields:**

- Entity type, entity id.
- Local timestamp vs server timestamp.
- Original server values vs offline-updated values.
- User who performed offline action.

Partner or Manager can review these and manually correct important mismatches.

---

## Security & Privacy for Offline Data

Offline storage is on the client device, which might be:

- Shared office PC at reception.
- Counselor’s personal laptop or tablet.
- Tablet used at fairs.

To mitigate risk:

1. **Minimal Data Storage:**
   - Only store what is needed for offline operation.
   - No long-term caches for full student records or financials.
   - No storing of sensitive docs like bank statements offline.

2. **Auto-Expiration:**
   - Cached offline data has a TTL:
     - Example: `cached_students` entries older than 3 days are purged.
     - `offline_outbox` entries synced or older than 7 days are purged.

3. **Local Encryption (Optional, Advanced):**
   - For very sensitive setups, payloads in the outbox and cached data can be encrypted with a symmetric key derived from user credentials.
   - Tradeoff: Adds complexity; may be optional in first version.

4. **User Logout Behavior:**
   - On explicit logout:
     - Optionally clear all offline cache (for shared devices).
     - Or keep fair mode leads if device is dedicated.

5. **Device Trust Policy:**
   - Admin can flag which devices are “Trusted” vs “Shared”:
     - Staff marking device as “Shared Office Device”:
       - Forces offline data purge on each logout or after 2 hours idle.
     - Personal devices may retain some cache for better UX.

---

## PWA & Offline: Implementation Phases

### Phase 1 – PWA Shell & Basic Caching

- Add Web App Manifest.
- Implement Service Worker to cache:
  - CSS, JS, fonts, logos.
  - Key route templates (dashboard, lead form, visitor check-in page).
- Support “Add to Home Screen” for staff and student portal.

### Phase 2 – Offline Queue for Critical Forms

- Identify 2-3 forms:
  - Quick Lead Form (Fair Mode).
  - Visitor Check-in Form.
  - Consultation Note Form (student page).
- Implement client-side Outbox logic:
  - Intercept POSTs when offline.
  - Save payload + endpoint locally.
  - Sync on reconnect.
- Add clear UI warnings/badges for “Pending Sync” items.

### Phase 3 – Read-Only Caching for Profiles

- Implement `cached_students`:
  - Save basic snapshot when student detail is viewed.
  - Show offline snapshot when offline.
- Add “last updated” timestamp to offline views.

### Phase 4 – Optimization & Hardening

- Cover edge cases:
  - Partial uploads.
  - Large offline queue (cap size, warn if > N items).
- Performance:
  - Ensure Service Worker does not slow down normal online usage.
- Security:
  - Validate that offline queue only queues allowed endpoints.
  - Prevent abuse by limiting queued request size and count.

---

## Integration with Existing Modules

- **(Lead Management):**
  - Offline quick lead capture flows feed directly into leads table upon sync.
  - Workflow Engine can treat offline-created leads as normal once synced.

- **(Visitor & Appointment):**
  - Offline check-ins become actual visitors on sync, maintaining time consistency.

- **(Student War Room):**
  - Notes added offline appear as regular timeline comments after sync.

- **(Workflow Engine):**
  - Triggers fire only when records actually get created/updated on the server.
  - Offline actions do not “fire” workflows until they are synced (prevents duplicates).

---

## 19.10 UX Corner Cases & Failsafes

1. **User stays offline for days:**
   - Outbox grows large.
   - On reconnect, show:
     - “You have 45 unsynced actions from 3 days ago. Sync now?”
   - Allow user to:
     - Proceed with full sync.
     - Or discard older entries if deemed stale.

2. **Sync Fails for Some Items:**
   - Example: Attempt to create visitor for lead that no longer exists.
   - Mark item as failed, show in “Sync Errors” list with reason.
   - User or admin can decide whether to retry, discard, or handle manually.

3. **User thinks data was saved but device killed (browser tab closed, phone restart):**
   - Ensure outbox and draft forms are written to IndexedDB on each field blur or at fixed intervals (e.g., every 5 seconds of typing).

---

Here’s a focused refinement of how **Offline & PWA Resilience** integrates specifically with **The Public Facade (Integrated CMS)** so that:

- The public website remains fast and reliable.
- No leads are ever lost, even on bad connections.
- The same offline engine is reused intelligently across public site, student portal, and internal app.

We’ll structure this by concerns:

1. Shared PWA / Service Worker Strategy  
2. Offline-Capable Lead Capture on CMS  
3. Offline Event Registration (Seminars/Webinars)  
4. Offline UX on Public Pages (Content Consumption)  
5. UTM / Source Tracking in Offline Mode  
6. Integration with Internal Offline Engine (Shared Outbox)  
7. Security & Privacy for Public-Side Offline Data  

---

## 1. SHARED PWA / SERVICE WORKER STRATEGY

### 1.1 Domain Layout & Service Worker Scope

You have:
- `agency.com` → Public CMS (Module 16)
- `portal.agency.com` → Student Portal
- `app.agency.com` → Staff App

**Option A (Recommended):**  
- Run a **separate service worker** per subdomain:
  - `agency.com/sw.js` handles CMS pages and public forms.
  - `portal.agency.com/sw.js` handles student portal offline features.
  - `app.agency.com/sw.js` handles staff app offline features.

Rationale:
- Keeps offline caches and queues **isolated by user type**.
- Reduces cross-contamination of offline data between public and internal sides.
- Simpler security boundaries.

### 1.2 CMS Service Worker Responsibilities

For `agency.com/sw.js`:

- Cache:
  - CSS/JS bundles for CMS theme (from Tailwind, etc.).
  - Static images (logos, hero banners).
  - HTML of critical landing pages (home, top “Study in X” pages, `/apply`, `/events`).
- Manage:
  - Offline queue for **lead capture forms**.
  - Offline queue for **event registrations**.
- Provide:
  - Offline fallback page (simple message + cached content).
  - Visual state information (e.g., banner “You are offline, form will submit when online”).

No access to:
- Staff app APIs.
- Student portal data.

---

## 2. OFFLINE-CAPABLE LEAD CAPTURE ON CMS

This is the most important integration: **never lose a lead**, even if the visitor’s or agency’s internet drops mid-form.

### 2.1 Types of Public Lead Forms (CMS Blocks)

From Module 16, you have:

1. **Hero “Apply Now” Form Block**
   - Very prominent; appears on home and country pages.
   - Fields: Name, Email, Phone, Interested Country, Intake.

2. **Inline “Am I Eligible?” Widget**
   - Simple: Name, Phone, Country, GPA.
   - Used for higher conversion with fewer fields.

3. **Long Application Form (“Full Apply” Page)**
   - Multiple sections (Personal, Academic, Test Scores, etc.).
   - Often used when someone is more committed.

All of these are rendered as CMS blocks but ultimately submit to your **Core Lead Creation Endpoint** (e.g., `/public/leads`).

### 2.2 Online Submit Flow (Baseline)

When online, the CMS form:

1. Validates fields client-side (basic).
2. Submits via standard POST or AJAX to `/public/leads`.
3. Backend creates a `Lead`:
   - Sets `lead_source = "Website (CMS)"`
   - Captures `landing_page_url`, `referrer_url`, UTM params, etc.
4. Lead assignment workflows run (Curation Pod, notifications, auto-reply email/SMS).

### 2.3 Offline Submit Flow (Enhanced by Module 19)

When **offline**, we cannot POST to backend, but **we still accept the form**:

**Mechanism:**

1. **Service worker intercepts** the form submission event (or fetch/XHR).
2. Detects `navigator.onLine == false` or a network error.
3. Instead of failing and losing data:
   - Serializes the form fields and context into an **Offline Lead Record** stored in IndexedDB (`cms_offline_leads` store).
   - Shows user-friendly message:
     - “Your request has been saved. We will submit it once connection is restored. You don’t need to fill the form again.”
4. Optionally, offers:
   - “Download a copy of your submission as PDF” (for user’s peace of mind).
   - Or “Take a screenshot of this confirmation ID: L-OFF-2025-0003”.

**Offline Lead Record (Client-Side) fields:**

- Form fields: name, email, phone, interested_country, intake, etc.
- Context:
  - `landing_page_url`
  - `referrer_url` (if available)
  - `utm_source`, `utm_medium`, `utm_campaign` (from cookies/localStorage)
- Timestamp: local submit time.

### 2.4 Syncing Offline CMS Leads

When the browser regains connectivity:

1. Service worker’s **sync event** fires (Background Sync API) or `online` event is detected.
2. It looks into `cms_offline_leads` store for records with status `pending`.
3. For each record:
   - Sends POST to `/public/leads/offline-intake` (or same as normal endpoint).
   - Includes all form fields plus a `client_offline_id` (for dedupe).
4. Backend treats them as normal leads:
   - But tags them with `lead_source = "Website (Offline Sync)"`.
   - Records `submitted_at` (server time) and `client_submitted_at` (user’s local time).

After success:

- Service worker sets record to `synced`.
- Optionally removes it after some days (e.g., 7 days).

**Result:** User sees form submitted even if they were offline, and lead enters CRM as soon as connection is back.

---

## 3. OFFLINE EVENT REGISTRATION (CMS + Module 16 Events)

Your CMS has event pages for seminars/webinars (e.g., “UK Spot Assessment Day”).

### 3.1 Event Registration Form Block (CMS)

Block fields (from Module 16):

- Name, Email, Phone.
- City/District.
- Event-specific questions (e.g., “Preferred Destination”).
- Hidden:
  - `event_id`
  - `source = "Website Event"`

Backend:
- Writes to:
  - `event_registrations` table (public-side record)
  - Creates/links to `Lead` in main CRM, marking source.

### 3.2 Offline Handling

Exactly like the lead form:

- If offline:
  - Service worker stores an offline record in `cms_offline_event_registrations`.
  - Shows “Registration saved; will be completed when online.”

Upon reconnection:

- Service worker POSTs each offline registration to `/public/events/{id}/register-offline`.
- Backend:
  - Creates registration record.
  - Creates/links CRM Lead.
  - Triggers auto-response (email/SMS/WhatsApp) if configured.

**Additional Benefit:** At fairs where participants open event pages via QR code but Wi-Fi is bad, they can still “register,” and all their information syncs when their device sees internet again (e.g., later that day when on mobile data).

---

## 4. OFFLINE UX ON PUBLIC PAGES (CONTENT CONSUMPTION)

We want the CMS site to stay usable even on spotty connections, especially for:

- Students reading Study Abroad guides.
- Visitors browsing Success Stories.

### 4.1 Cached Content Strategy

Service worker for CMS:

- Pre-cache:
  - Homepage.
  - Top-level country pages:
    - `/study-in-uk`
    - `/study-in-usa`
    - `/study-in-canada`
    - `/study-in-australia`
  - Apply page: `/apply`
  - Upcoming events page: `/events`
- Dynamically cache:
  - When a user visits any detail page (e.g., `/success-stories/rahim-uk-visa`), that HTML is cached so they can re-open without network.

### 4.2 Offline Fallback Pages

If a user is offline and visits:

- A cached page:
  - Serve cached version seamlessly.

- A non-cached page:
  - Serve a custom Offline page:
    - Agency logo.
    - Text:
      - “You are currently offline. Some content may not be available.”
      - Buttons:
        - “Retry”
        - “Go to Home (Offline)” – loads cached homepage.
        - “Fill Quick Contact Form” – an offline-safe mini lead form stored for later sync.

This ensures the user always has something meaningful to do, even offline.

---

## 5. UTM / SOURCE TRACKING IN OFFLINE MODE

Marketing success depends on knowing **where the lead came from** (Facebook Ad, Google Ad, TikTok, etc.).

### 5.1 UTM Capture (Online & Offline)

On first page visit:

- JavaScript captures:
  - `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content` from URL params.
- Stores them in:
  - Cookie or `localStorage` as `utm_meta`.
- For subsequent pages/forms:
  - If URL has no UTM, but `utm_meta` exists, use that to fill hidden fields on forms.

### 5.2 Preserving UTMs in Offline Forms

When a user fills lead or event forms offline:

- Offline record in IndexedDB includes the `utm_meta` values at time of submission.
- Upon sync:
  - POST includes:
    - `utm_*` + `landing_page_url` + `referrer_url`.
- Backend:
  - Saves them in `leads.source_details` JSON.
- Reports:
  - You can run “Revenue by UTM Campaign” reports including offline-submitted leads.

**Key:** Offline does not break attribution; it preserves it.

---

## 6. INTEGRATION WITH INTERNAL OFFLINE ENGINE (SHARED LOGIC)

While CMS and internal app use separate service workers, they should **share key concepts and some code/approach**:

- Both use an **Outbox** concept:
  - CMS: `cms_offline_leads`, `cms_offline_event_registrations`.
  - Internal: `offline_outbox` for leads, visitors, notes.
- Both rely on:
  - Identifying offline operations by type, endpoint, and payload.
  - A sync orchestrator that replays them when online.

This allows:

- Reuse of core logic for:
  - IndexedDB schema design.
  - Handling sync statuses: `pending`, `synced`, `failed`.
- Central documentation for “How Offline Works,” applicable to both staff and public sides.

---

## 7. SECURITY & PRIVACY FOR PUBLIC-SIDE OFFLINE DATA

Because CMS offline data lives on the visitor’s device:

- It’s their data; less liability than storing staff-side offline data.
- But still need to be careful with volume & sensitivity.

### 7.1 Data Minimization

CMS offline records should:

- Store only the fields user typed (which they already know).
- Not store any confidential internal information.

No internal secrets or tokens are cached in these records.

### 7.2 Auto-Expiration (Public Device)

Visitors may never return or may use shared devices (cyber cafes, coaching center labs).

Implement:

- Time-to-live (TTL) for offline CMS forms:
  - After X days (e.g., 3 days):
    - Service worker auto-deletes stale `cms_offline_leads` not yet synced.
- Upfront sync attempts:
  - On next visit to site while online, attempt to sync any pending offline leads silently, then clear.

### 7.3 Cross-Origin Protection

Ensure:

- CMS service worker only controls `agency.com` scope.
- `portal.agency.com` and `app.agency.com` have their own SWs and offline data stores.
- No cross-access between:

  - Public offline data (anonymous).
  - Staff offline data (internal, potentially sensitive).

---

## 8. HOW MODULE 16 & 19 WORK TOGETHER IN PRACTICE

Concrete example:

**User Journey:**

1. Student sees a Facebook ad → clicks to `agency.com/study-in-canada?utm_source=fb&utm_campaign=summer25`.
2. Network is slow; script captures UTMs and sets cookie.
3. They read the page (cached after first load), then hit “Check Eligibility” widget.
4. While filling form, connection drops.
5. They submit anyway → form is stored offline with:
   - All fields.
   - UTM campaign.
   - Landing page URL.
6. Student closes browser.
7. Later (same day), they open `agency.com` again on 4G:
   - Service worker syncs offline forms to backend.
8. Lead appears in Unison as:
   - Source: “Website (Offline Sync)”
   - UTM_source: `fb`, utm_campaign = `summer25`.
   - Interest: Canada, Summer 2025.
9. Lead assignment logic triggers:
   - Goes to “Canada Curation Pod.”
   - Counselor gets notification, calls student that day.

**Result:**  
Network flakiness did not cause this lead to be lost. CMS and Offline-PWA layer worked together to guarantee capture and correct attribution.

---

## FINAL CONCLUSION & STRATEGIC POSITION

From the full spec, Meridian Unison is:

- Not a “CRM + some HR + some Finance.”
- It is a **Vision-Driven Business Operating System** for multi-branch student visa consultancies in Bangladesh and similar markets.
