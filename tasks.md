# tasks.md — Smart Campus Resource Management System (SCRMS)
> Generated from SCRMS PRD v1.0 | Tech Stack: HTML · CSS · JavaScript · Firebase · Firestore
> Branch convention: `feature/task-NNN` | Commit format: `feat(module): description`

---

## Legend
- **Priority:** P0 = launch blocker · P1 = core feature · P2 = enhanced · P3 = stretch
- **Effort:** S = <2h · M = 2–4h · L = 4–8h · XL = 8h+
- **Status:** [ ] = not started · [x] = complete · [~] = in progress

---

## Phase 0 — Project Setup

### Task #001 — Firebase Project Initialisation
**Priority:** P0 | **Effort:** S | **Depends on:** None
**Module:** Infrastructure

**Description:** Create and configure the Firebase project with all required services enabled.

**Acceptance Criteria:**
- Firebase project created at console.firebase.google.com
- Firestore database created in production mode (region: asia-south1)
- Firebase Authentication enabled with providers: Email/Password, Phone, Google
- Firebase Storage bucket created
- Firebase Hosting configured
- `.env` file created with all Firebase config keys (never committed to Git)
- `firebase.js` initialisation file created and exported

**Commit message:** `chore(infra): initialise firebase project and config`

---

### Task #002 — Project Folder Structure
**Priority:** P0 | **Effort:** S | **Depends on:** #001
**Module:** Infrastructure

**Description:** Set up the complete folder structure for the frontend project.

**Acceptance Criteria:**
- Folders created: `/pages`, `/components`, `/styles`, `/scripts`, `/assets`, `/utils`
- `index.html` entry point created
- `firebase.js` in `/scripts/firebase.js`
- `/styles/variables.css` with CSS custom properties for theme tokens
- `/styles/global.css` with base resets and typography
- `README.md` present at root (generated separately)

**Commit message:** `chore(structure): scaffold project folder layout`

---

### Task #003 — Firestore Security Rules
**Priority:** P0 | **Effort:** M | **Depends on:** #001
**Module:** Infrastructure

**Description:** Write and deploy Firestore security rules enforcing role-based access control.

**Acceptance Criteria:**
- Students can only read/write their own booking documents
- Faculty can read all bookings in their department; write approvals
- Admin has read/write on all collections
- All unauthenticated requests denied
- Rules deployed via `firebase deploy --only firestore:rules`
- Rules tested with Firebase Emulator Suite

**Commit message:** `chore(security): deploy firestore role-based security rules`

---

### Task #004 — Firestore Collections Schema
**Priority:** P0 | **Effort:** M | **Depends on:** #001
**Module:** Database

**Description:** Define and document all Firestore collection structures. Create seed data for development.

**Collections to create:**
- `users` — uid, name, email, phone, role, department, preferences, createdAt
- `resources` — id, type, name, capacity, equipment[], status, location{building, floor, room}, department, timetableBlocks[]
- `bookings` — id, resourceId, userId, startTime, endTime, purpose, attendeeCount, status, qrCode, approvedBy, createdAt
- `waitlist` — id, resourceId, userId, slotStart, slotEnd, position, notifiedAt, confirmedAt
- `notifications` — id, userId, type, message, read, createdAt, channels[]
- `maintenance` — id, resourceId, startTime, endTime, reason, team, status, createdAt
- `equipment` — id, name, type, quantityTotal, quantityAvailable, condition, assignable

**Acceptance Criteria:**
- Seed script creates 5 sample resources per category (classroom, lab, hall, equipment)
- Seed data covers all status values (Available, Occupied, Reserved, Maintenance)
- Collection structure documented in `requirements.md`

**Commit message:** `feat(db): define firestore schema and seed development data`

---

## Phase 1 — Authentication

### Task #005 — Login Page UI
**Priority:** P0 | **Effort:** M | **Depends on:** #002
**Module:** Auth

**Description:** Build the login page with all three sign-in method tabs.

**Acceptance Criteria:**
- Three tabs: Email/Password · Phone OTP · Google
- Email tab: email input, password input, show/hide toggle, Submit button
- Phone tab: phone number input with country code selector (+91 default), Send OTP button, OTP input field (appears after send), Verify button
- Google tab: single "Continue with Google" button
- "Forgot Password?" link below email form
- Responsive: works on 320px–1280px+ viewports
- Loading spinner shown during auth operations
- Error messages displayed inline (not alerts)

**Commit message:** `feat(auth): build login page with email, phone, google tabs`

---

### Task #006 — Firebase Auth Integration
**Priority:** P0 | **Effort:** M | **Depends on:** #005, #001
**Module:** Auth

**Description:** Connect login page to Firebase Auth for all three providers.

**Acceptance Criteria:**
- Email/password login calls `signInWithEmailAndPassword`
- Phone OTP calls `signInWithPhoneNumber`, renders `RecaptchaVerifier`, handles `confirm(otp)`
- Google calls `signInWithPopup` with `GoogleAuthProvider`
- On success: user document created/updated in Firestore `users` collection
- Role is read from Firestore user document and stored in `localStorage` for session
- Failed auth shows specific error messages (wrong password, invalid OTP, etc.)
- Auth state persisted via `setPersistence(browserLocalPersistence)`

**Commit message:** `feat(auth): integrate firebase auth for all three login providers`

---

### Task #007 — Registration Page
**Priority:** P0 | **Effort:** M | **Depends on:** #006
**Module:** Auth

**Description:** New user registration form (Email/Password flow only; Google auto-registers).

**Acceptance Criteria:**
- Fields: Full Name, Email, Password, Confirm Password, Phone Number, Department (dropdown), Role (Student/Faculty — Admin created only by existing Admin)
- Password strength indicator (Weak / Fair / Strong)
- Phone number verified via OTP before form submission
- On submit: Firebase Auth account created + Firestore `users` document created
- Redirect to appropriate dashboard based on role
- Form validates all fields client-side before submission

**Commit message:** `feat(auth): build registration page with otp phone verification`

---

### Task #008 — Forgot Password & Reset Flow
**Priority:** P1 | **Effort:** S | **Depends on:** #006
**Module:** Auth

**Description:** Implement forgot password via email and OTP-based reset.

**Acceptance Criteria:**
- "Forgot Password" page with email input
- Calls `sendPasswordResetEmail` from Firebase Auth
- Success state: confirmation message shown, no sensitive info revealed
- OTP reset: user receives OTP on phone, enters it, then sets new password
- New password must meet strength requirements (min 8 chars, 1 number, 1 special char)

**Commit message:** `feat(auth): implement forgot password and otp reset flow`

---

### Task #009 — Session Management & Protected Routes
**Priority:** P0 | **Effort:** M | **Depends on:** #006
**Module:** Auth

**Description:** Implement route guards so unauthenticated users cannot access dashboards.

**Acceptance Criteria:**
- `authGuard()` utility checks Firebase auth state before rendering any protected page
- Unauthenticated access redirects to `/login`
- Role-based guards: student cannot access admin routes, faculty cannot access admin-only routes
- Auto-logout after 30 minutes of inactivity (configurable via admin settings)
- Session expiry shows a "Session expired, please log in again" message

**Commit message:** `feat(auth): implement route guards and session management`

---

## Phase 2 — Core Resource & Availability Features

### Task #010 — Resource Listing Page
**Priority:** P0 | **Effort:** L | **Depends on:** #004, #009
**Module:** Resources

**Description:** Main page showing all campus resources with filters and real-time status.

**Acceptance Criteria:**
- Grid/list toggle view
- Filter bar: Resource Type | Department | Capacity (min) | Equipment (multi-select) | Status
- Each resource card shows: name, type badge, capacity, status badge (colour-coded), location, thumbnail
- Status badges: green = Available, red = Occupied, yellow = Reserved, grey = Maintenance
- Firestore real-time listener updates status without page refresh
- Skeleton loader shown during initial data fetch
- Empty state when no results match filters

**Commit message:** `feat(resources): build resource listing page with realtime status`

---

### Task #011 — Resource Detail Page
**Priority:** P1 | **Effort:** M | **Depends on:** #010
**Module:** Resources

**Description:** Individual resource page with full details and availability calendar.

**Acceptance Criteria:**
- Resource photo, name, type, location (building + floor + room), capacity, equipment list
- Live status badge
- Weekly calendar grid showing booked/available/maintenance slots
- Colour coding: green = free, red = booked, grey = maintenance/unavailable
- "Book Now" button pre-fills booking form with this resource
- Booked slots shown without revealing booker identity to students
- Admin sees full booking details in each slot

**Commit message:** `feat(resources): build resource detail page with availability calendar`

---

### Task #012 — Real-Time Availability Engine
**Priority:** P0 | **Effort:** L | **Depends on:** #004
**Module:** Resources

**Description:** Implement Firestore real-time listeners for live resource availability across all views.

**Acceptance Criteria:**
- `subscribeToResourceStatus(resourceId, callback)` utility function
- Status computed from active bookings overlapping current time
- If a booking's start time passes without QR check-in, status auto-reverts after 15 minutes
- Timetable blocks create read-only "Reserved" status entries
- Status changes propagate to all open clients within 2 seconds
- Unsubscribe called on page unmount to prevent memory leaks

**Commit message:** `feat(availability): implement realtime firestore status listeners`

---

### Task #013 — Timetable Integration (Admin Upload)
**Priority:** P1 | **Effort:** L | **Depends on:** #004
**Module:** Admin

**Description:** Allow admin to upload semester timetable and auto-block rooms.

**Acceptance Criteria:**
- CSV upload format: `room_id, day_of_week, start_time, end_time, subject, faculty`
- Parser validates CSV before import
- Valid rows create recurring timetable blocks in each resource's `timetableBlocks[]` array
- Timetable blocks appear as "Reserved — Class" in availability calendar (not bookable)
- Admin can view, edit, and delete individual timetable entries
- Conflicts between timetable and existing manual bookings highlighted in a conflict report

**Commit message:** `feat(timetable): implement csv upload and auto room blocking`

---

## Phase 3 — Booking System

### Task #014 — Booking Form
**Priority:** P0 | **Effort:** L | **Depends on:** #011, #012
**Module:** Bookings

**Description:** Multi-step booking creation form.

**Acceptance Criteria:**
- Step 1: Select resource (pre-filled if coming from detail page)
- Step 2: Choose date, start time, end time (time picker in 30-min intervals)
- Step 3: Fill purpose (max 100 chars), attendee count, equipment add-ons, notes
- Conflict detection runs on time selection — shows error if slot unavailable
- Recurrence options (one-time / daily / weekly) for Faculty and Admin only
- Summary screen before final submit
- Submit creates booking document in Firestore with status = "Pending"
- Confirmation screen with booking reference number

**Commit message:** `feat(bookings): build multi-step booking creation form`

---

### Task #015 — Conflict Detection Engine
**Priority:** P0 | **Effort:** L | **Depends on:** #004, #014
**Module:** Bookings

**Description:** Prevent double bookings, timetable conflicts, and equipment conflicts.

**Acceptance Criteria:**
- `checkConflict(resourceId, startTime, endTime)` queries Firestore for overlapping bookings
- Returns: `{ hasConflict: bool, reason: string, conflictingSlot: object }`
- Checks: approved/pending bookings, timetable blocks, maintenance windows
- Equipment conflict check: `checkEquipmentConflict(equipmentId, quantity, startTime, endTime)`
- Buffer time enforced: rejects if new booking < 10 minutes after previous booking ends
- Conflict check runs client-side on time selection AND server-side (Cloud Function) on submit
- Race condition handled: Firestore transaction used on booking creation

**Commit message:** `feat(bookings): implement conflict detection with firestore transactions`

---

### Task #016 — Booking Approval Workflow
**Priority:** P0 | **Effort:** M | **Depends on:** #015
**Module:** Bookings

**Description:** Faculty and Admin approval/rejection flow for pending bookings.

**Acceptance Criteria:**
- Pending bookings queue shown in Faculty and Admin dashboards
- Each queue item shows: requester name, resource, date/time, purpose, attendee count
- Approve action: status → "Approved", QR code generated, approval notification sent
- Reject action: requires rejection reason (mandatory text field), status → "Rejected", notification sent
- Bulk approve/reject for Admin
- Faculty can only approve/reject bookings from their own department
- Approved bookings immediately block the slot in the availability calendar

**Commit message:** `feat(bookings): implement approval and rejection workflow`

---

### Task #017 — Booking Modification & Cancellation
**Priority:** P1 | **Effort:** M | **Depends on:** #016
**Module:** Bookings

**Description:** Allow users to modify or cancel approved bookings within policy windows.

**Acceptance Criteria:**
- Modify allowed up to 1 hour before start time; shows re-validation against conflict engine
- Cancel allowed up to 30 minutes before start time
- Late cancellation (< 30 min) permitted but generates admin alert notification
- Admin can cancel any booking at any time with mandatory reason
- Cancelled bookings release the slot and trigger waitlist allocation check
- Modification creates new booking document version; old version archived

**Commit message:** `feat(bookings): implement modification and cancellation with policy enforcement`

---

### Task #018 — QR Code Generation & Verification
**Priority:** P1 | **Effort:** M | **Depends on:** #016
**Module:** Bookings

**Description:** Generate unique QR codes on approval and implement check-in scanning.

**Acceptance Criteria:**
- QR code generated using `qrcode.js` library on booking approval
- QR encodes: bookingId, resourceId, userId, startTime (signed/hashed to prevent forgery)
- QR stored in Firebase Storage; URL saved to booking document
- QR displayed in booking detail page and included in approval email
- Admin/Faculty QR scanner page (uses device camera via `getUserMedia`)
- On scan: booking status → "Completed"; timestamp recorded
- If QR not scanned within 15 minutes of start time: Cloud Function sets status → "No Show", resource freed

**Commit message:** `feat(bookings): implement qr code generation and checkin verification`

---

## Phase 4 — Waitlist System

### Task #019 — Waitlist Join & Queue Management
**Priority:** P1 | **Effort:** M | **Depends on:** #015
**Module:** Waitlist

**Description:** Allow users to join a waitlist when a resource slot is unavailable.

**Acceptance Criteria:**
- When conflict detected on booking form, "Join Waitlist" option appears
- Joining creates document in `waitlist` collection with auto-incremented position
- FIFO order maintained per resource per time slot
- User can view their waitlist position in their dashboard
- User can leave the waitlist at any time (deletes document, reorders queue)
- Admin can view and manage waitlist for any resource

**Commit message:** `feat(waitlist): implement join waitlist and queue management`

---

### Task #020 — Waitlist Auto-Allocation
**Priority:** P1 | **Effort:** M | **Depends on:** #019, #017
**Module:** Waitlist

**Description:** Auto-allocate freed slots to the next waitlisted user when a booking is cancelled.

**Acceptance Criteria:**
- Cloud Function triggers on booking cancellation
- Queries waitlist for the freed resourceId + time slot
- First user in queue receives notification with 30-minute confirmation window
- If not confirmed in 30 minutes: slot offered to next user, and so on
- If slot start time has already passed: waitlist skipped, resource marked Available
- Confirmation creates an approved booking for the waitlisted user

**Commit message:** `feat(waitlist): implement auto allocation on booking cancellation`

---

## Phase 5 — Smart Features

### Task #021 — Room Recommendation Engine
**Priority:** P1 | **Effort:** L | **Depends on:** #004, #012
**Module:** Smart

**Description:** Suggest the best-matched rooms based on user requirements.

**Acceptance Criteria:**
- Input form: attendee count, required equipment (multi-select), department, date/time, resource type
- `recommendRooms(params)` function queries available resources and scores each
- Scoring: capacity match (40%) + equipment match (35%) + same department proximity (25%)
- Returns top 3 results with match score percentage
- Each result card shows: room name, score, capacity, equipment list, one-click Book button
- Results update in real-time if availability changes while user is on the page

**Commit message:** `feat(smart): implement room recommendation engine with scoring`

---

### Task #022 — Smart Alternate Suggestions
**Priority:** P1 | **Effort:** M | **Depends on:** #021
**Module:** Smart

**Description:** Auto-suggest alternatives when the exact requested resource is unavailable.

**Acceptance Criteria:**
- Triggered when conflict detected on booking form
- `findAlternatives(resourceId, startTime, endTime)` finds similar available resources
- Filters: capacity within ±10 seats, same or overlapping equipment, same resource type
- Returns closest available time slot for the exact resource if no alternatives exist
- Shown inline in the booking form — no separate navigation required
- Maximum 3 alternatives displayed

**Commit message:** `feat(smart): implement alternate resource suggestions on conflict`

---

## Phase 6 — Notifications

### Task #023 — In-App Notification System
**Priority:** P1 | **Effort:** M | **Depends on:** #004, #006
**Module:** Notifications

**Description:** Real-time in-app notification centre.

**Acceptance Criteria:**
- Bell icon in header with unread count badge
- Notification panel slides in from right on click
- Each notification: icon, message, timestamp, read/unread state
- Click on notification marks as read and navigates to relevant page
- Firestore real-time listener updates count badge without page refresh
- "Mark all as read" button
- Notifications older than 30 days auto-archived

**Commit message:** `feat(notifications): implement realtime in-app notification centre`

---

### Task #024 — Email Notifications (Firebase + SendGrid)
**Priority:** P1 | **Effort:** M | **Depends on:** #023
**Module:** Notifications

**Description:** Send transactional emails via SendGrid triggered by Cloud Functions.

**Acceptance Criteria:**
- Cloud Function triggers on: booking submitted, approved, rejected, cancelled, reminder (30 min before)
- Email templates for each event (HTML, mobile-responsive)
- Booking approval email includes QR code image
- Reminder email includes room location and booking details
- Unsubscribe link in all emails (CAN-SPAM compliant)
- Failed email delivery logged to Firestore for retry

**Commit message:** `feat(notifications): implement email notifications via sendgrid cloud functions`

---

### Task #025 — SMS Notifications (Twilio)
**Priority:** P2 | **Effort:** M | **Depends on:** #024
**Module:** Notifications

**Description:** Send SMS alerts for key events to verified phone numbers.

**Acceptance Criteria:**
- Twilio integration via Cloud Function
- SMS sent on: booking approved, rejected, waitlist slot available, 30-min reminder
- Only sent to users with verified phone numbers
- User can opt out of SMS from notification settings
- SMS message under 160 characters per segment
- Fallback: if SMS fails, in-app notification always created

**Commit message:** `feat(notifications): implement sms alerts via twilio`

---

## Phase 7 — Dashboards

### Task #026 — Student Dashboard
**Priority:** P0 | **Effort:** M | **Depends on:** #016, #023
**Module:** Dashboards

**Description:** Student-facing dashboard with upcoming bookings, history, and waitlist.

**Acceptance Criteria:**
- "Upcoming Bookings" widget: next 7 days, sorted by date, with status badge
- "Quick Book" shortcut button → opens recommendation engine
- "Booking History" table: filterable by status, date range; paginated (10/page)
- "Waitlist" section: active waitlist entries with queue position
- Notification summary: last 5 unread notifications
- All data loads with skeleton placeholders before Firestore data arrives

**Commit message:** `feat(dashboard): build student dashboard with bookings and waitlist`

---

### Task #027 — Faculty Dashboard
**Priority:** P0 | **Effort:** M | **Depends on:** #016, #026
**Module:** Dashboards

**Description:** Faculty dashboard with approval queue and department overview.

**Acceptance Criteria:**
- "Pending Approvals" queue: sorted oldest first; Approve/Reject inline with comment field
- Department booking calendar (weekly view): all approved bookings in faculty's department
- "Resource Usage" summary: top 3 most-booked resources in department this month
- Quick action: one-click approve/reject without leaving dashboard
- Badge count on "Pending Approvals" header

**Commit message:** `feat(dashboard): build faculty dashboard with approval queue`

---

### Task #028 — Admin Dashboard
**Priority:** P0 | **Effort:** L | **Depends on:** #027
**Module:** Dashboards

**Description:** Admin command centre with live occupancy, analytics summary, and management shortcuts.

**Acceptance Criteria:**
- Live occupancy map: grid of all resources with colour-coded status (updates in real-time)
- Stats row: Active Bookings today | Pending Approvals | Resources Under Maintenance | No-Shows this week
- Maintenance schedule timeline (next 7 days)
- Quick links: Add Resource · Manage Users · View Full Analytics · Schedule Maintenance
- Recent activity feed: last 10 system events
- System health indicator: Firebase connection status

**Commit message:** `feat(dashboard): build admin command centre dashboard`

---

## Phase 8 — Analytics

### Task #029 — Analytics Engine (Data Aggregation)
**Priority:** P1 | **Effort:** L | **Depends on:** #004
**Module:** Analytics

**Description:** Cloud Function that generates daily analytics snapshots for dashboard performance.

**Acceptance Criteria:**
- Scheduled Cloud Function runs daily at midnight
- Computes and stores in `analytics` collection: booking count by resource, utilisation rate, no-show rate, cancellation rate, peak hour distribution, department breakdown
- `getAnalytics(dateRange, filters)` utility reads from snapshot (not raw bookings)
- Supports date range filters: 30 / 90 / 180 days
- Supports filters: resource type, department, individual resource

**Commit message:** `feat(analytics): implement daily snapshot cloud function`

---

### Task #030 — Analytics Dashboard UI
**Priority:** P1 | **Effort:** L | **Depends on:** #029
**Module:** Analytics

**Description:** Visual analytics dashboard for Admin and Faculty using Chart.js.

**Acceptance Criteria:**
- Most used rooms: horizontal bar chart (top 10)
- Peak usage heatmap: hour of day × day of week grid
- Department usage: donut chart
- Booking trends: line chart over selected date range
- No-show rate: stat card with trend indicator (up/down vs previous period)
- Utilisation rate: per resource, shown as progress bars
- Waitlist demand: bar chart of most-waitlisted resources
- Export button: downloads current view as CSV

**Commit message:** `feat(analytics): build admin analytics dashboard with chartjs`

---

## Phase 9 — Admin Management Tools

### Task #031 — Resource Management (CRUD)
**Priority:** P0 | **Effort:** L | **Depends on:** #004, #009
**Module:** Admin

**Description:** Admin interface to create, edit, and delete campus resources.

**Acceptance Criteria:**
- Resource list with search and filters
- Add Resource form: all fields from Firestore schema, photo upload to Firebase Storage
- Edit Resource: inline form pre-filled with existing data
- Delete Resource: confirmation modal; checks for active/upcoming bookings before allowing delete
- Status override: admin can manually set any resource status with reason
- Bulk status update for multiple resources

**Commit message:** `feat(admin): build resource management crud interface`

---

### Task #032 — User Management (Admin)
**Priority:** P0 | **Effort:** M | **Depends on:** #007, #009
**Module:** Admin

**Description:** Admin interface to manage all user accounts.

**Acceptance Criteria:**
- User list: searchable by name/email, filterable by role and department
- View user profile with booking history
- Edit user: change role, department, deactivate account
- Deactivated users cannot log in; existing bookings flagged for review
- Create Admin account (only existing admin can do this)
- Export user list as CSV

**Commit message:** `feat(admin): build user management interface`

---

### Task #033 — Maintenance Module
**Priority:** P1 | **Effort:** M | **Depends on:** #031
**Module:** Admin

**Description:** Admin tool to schedule and track resource maintenance.

**Acceptance Criteria:**
- Add maintenance entry: resource, start datetime, end datetime, reason, responsible team
- Recurring maintenance: weekly/monthly schedule option
- On save: checks for conflicting approved bookings; shows conflict list before confirming
- Confirmed maintenance: conflicting bookings auto-rejected with notification to users
- Resource hidden from booking search during active maintenance
- Maintenance history log per resource

**Commit message:** `feat(admin): implement maintenance scheduling module`

---

## Phase 10 — Account Settings & Appearance

### Task #034 — Account Settings Page
**Priority:** P1 | **Effort:** M | **Depends on:** #006
**Module:** Settings

**Description:** User account settings for profile, security, and notifications.

**Acceptance Criteria:**
- Change display name
- Change email (requires re-auth + verification email to new address)
- Change phone number (requires OTP on new number)
- Change password (requires current password)
- Notification preferences: toggle per channel (in-app / email / SMS) per event type
- Active sessions list with "Revoke all other sessions" button

**Commit message:** `feat(settings): build account settings page`

---

### Task #035 — Theme System & Accessibility
**Priority:** P1 | **Effort:** M | **Depends on:** #002
**Module:** Settings / UI

**Description:** Implement theme switching and accessibility controls.

**Acceptance Criteria:**
- Three themes: Light · Dark · Sepia — toggled from settings or top nav
- Theme tokens defined as CSS custom properties in `variables.css`
- Selected theme saved to Firestore user profile (persists across devices and sessions)
- Font size controls: Small / Default / Large / Extra Large — applies `font-size` to `:root`
- High contrast mode toggle: increases border widths, adjusts colour contrast ratios to WCAG AAA
- All theme changes apply instantly without page reload

**Commit message:** `feat(ui): implement three-theme system and accessibility controls`

---

## Phase 11 — Final Polish & Deployment

### Task #036 — Landing Page (Stitch MCP)
**Priority:** P1 | **Effort:** M | **Depends on:** All core tasks
**Module:** Frontend

**Description:** Generate and integrate a polished marketing/landing page using Stitch MCP.

**Prompt to use with Stitch:**
> "Generate a modern landing page for Smart Campus Resource Management System (SCRMS). The product is a centralized web platform for colleges to manage classrooms, labs, seminar halls and equipment with real-time availability, smart booking, and analytics. Target users: students, faculty, college administrators. Key features to highlight: real-time room availability, smart booking with conflict detection, QR check-in, analytics dashboard, waitlist system. Style: clean, professional, academic. Color scheme: deep blue (#1A3C6E) and white with light blue accents."

**Acceptance Criteria:**
- Hero section with tagline and CTA
- Features section (6 feature cards)
- How It Works section (3 steps)
- Stats section with animated counters (Dev21)
- Footer with links
- Route `/` points to landing page; `/dashboard` requires auth

**Commit message:** `feat(landing): add stitch-generated landing page`

---

### Task #037 — Dev21 Animations Integration
**Priority:** P2 | **Effort:** S | **Depends on:** #036
**Module:** Frontend

**Description:** Enhance landing page and dashboard with Dev21 UI animations.

**Acceptance Criteria:**
- Feature cards: `ScrollReveal` with 0.1s stagger delay
- Stats section: `AnimatedCounter` triggers on viewport entry
- CTA buttons: `RippleButton` variants
- Navigation: sticky header with glassmorphism effect on scroll
- Dashboard booking cards: slide-in animation on load

**Commit message:** `feat(ui): integrate dev21 scroll animations and animated counters`

---

### Task #038 — PWA & Performance
**Priority:** P2 | **Effort:** M | **Depends on:** All
**Module:** Infrastructure

**Description:** Convert to Progressive Web App with offline read support.

**Acceptance Criteria:**
- `manifest.json` with app icons, name, theme colour
- Service worker registered via Workbox
- Firestore offline persistence enabled (`enableIndexedDbPersistence`)
- Static assets cached for offline access
- Lighthouse score: Performance ≥ 85, Accessibility ≥ 90, PWA ≥ 90
- "Add to Home Screen" prompt appears after 3 visits on mobile

**Commit message:** `feat(pwa): add service worker, manifest, and offline persistence`

---

### Task #039 — Firebase Deployment
**Priority:** P0 | **Effort:** S | **Depends on:** All
**Module:** Infrastructure

**Description:** Deploy the complete application to Firebase Hosting.

**Acceptance Criteria:**
- `firebase.json` configured with hosting rewrites for SPA routing
- `.firebaserc` set to correct project ID
- `firebase deploy` deploys: Hosting + Firestore Rules + Storage Rules + Cloud Functions
- Custom domain connected (if applicable)
- HTTPS enforced (automatic with Firebase Hosting)
- Environment variables set via `firebase functions:config:set`
- Post-deploy smoke test: login, book a room, receive notification

**Commit message:** `chore(deploy): production deployment to firebase hosting`

---

## Summary

| Phase | Tasks | Priority Focus |
|---|---|---|
| 0 — Setup | #001–#004 | P0 |
| 1 — Auth | #005–#009 | P0 |
| 2 — Resources | #010–#013 | P0–P1 |
| 3 — Bookings | #014–#018 | P0–P1 |
| 4 — Waitlist | #019–#020 | P1 |
| 5 — Smart | #021–#022 | P1 |
| 6 — Notifications | #023–#025 | P1–P2 |
| 7 — Dashboards | #026–#028 | P0 |
| 8 — Analytics | #029–#030 | P1 |
| 9 — Admin Tools | #031–#033 | P0–P1 |
| 10 — Settings | #034–#035 | P1 |
| 11 — Polish & Deploy | #036–#039 | P1–P2 |

**Total tasks: 39 | Estimated total effort: ~120–160 hours**
