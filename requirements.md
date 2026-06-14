# requirements.md — Smart Campus Resource Management System (SCRMS)
> Technical & Functional Requirements | Version 1.0

---

## 1. Functional Requirements

### FR-01 Authentication
| ID | Requirement |
|---|---|
| FR-01-01 | System shall support login via Email + Password using Firebase Auth |
| FR-01-02 | System shall support login via Phone Number + OTP (Firebase Phone Auth) |
| FR-01-03 | System shall support login via Google OAuth 2.0 |
| FR-01-04 | System shall send a password reset email when requested |
| FR-01-05 | System shall allow OTP-based password reset via registered phone |
| FR-01-06 | System shall allow users to change email after re-authentication |
| FR-01-07 | System shall allow users to change phone after OTP verification on new number |
| FR-01-08 | System shall allow users to view and revoke active sessions |
| FR-01-09 | System shall auto-logout users after 30 minutes of inactivity |
| FR-01-10 | System shall restrict page access based on user role (Student / Faculty / Admin) |

### FR-02 Resource Management
| ID | Requirement |
|---|---|
| FR-02-01 | System shall display all campus resources with real-time status |
| FR-02-02 | System shall support four resource types: Classroom, Laboratory, Seminar Hall, Equipment |
| FR-02-03 | System shall display resource status as: Available / Occupied / Reserved / Maintenance / Unavailable |
| FR-02-04 | System shall update resource status within 2 seconds of a state change |
| FR-02-05 | System shall allow filtering resources by: type, department, capacity, equipment, status |
| FR-02-06 | System shall allow Admin to add, edit, and delete resources |
| FR-02-07 | System shall prevent deletion of resources with active or upcoming bookings |
| FR-02-08 | System shall display a weekly availability calendar for each resource |

### FR-03 Booking Management
| ID | Requirement |
|---|---|
| FR-03-01 | System shall allow Students and Faculty to create booking requests |
| FR-03-02 | System shall require: resource, date, start time, end time, purpose, attendee count |
| FR-03-03 | System shall enforce a 10-minute buffer between consecutive bookings |
| FR-03-04 | System shall detect and prevent: double bookings, timetable conflicts, equipment conflicts |
| FR-03-05 | System shall use Firestore transactions to prevent race conditions on booking creation |
| FR-03-06 | System shall route student bookings through Faculty/Admin approval |
| FR-03-07 | System shall allow Faculty to directly book without approval (default; configurable) |
| FR-03-08 | System shall require a mandatory rejection reason when a booking is rejected |
| FR-03-09 | System shall allow modification of bookings up to 1 hour before start time |
| FR-03-10 | System shall allow cancellation up to 30 minutes before start time |
| FR-03-11 | System shall alert Admin on cancellations made within 30 minutes of start time |
| FR-03-12 | System shall support recurring bookings (daily/weekly) for Faculty and Admin |

### FR-04 QR Verification
| ID | Requirement |
|---|---|
| FR-04-01 | System shall generate a unique, signed QR code on booking approval |
| FR-04-02 | System shall embed the QR code in the approval email and booking detail page |
| FR-04-03 | System shall allow Admin/Faculty to scan QR codes to mark bookings as Completed |
| FR-04-04 | System shall mark booking as "No Show" and free the resource if QR not scanned within 15 minutes of start time |
| FR-04-05 | QR codes shall be single-use and expire after booking end time |

### FR-05 Waitlist
| ID | Requirement |
|---|---|
| FR-05-01 | System shall offer a waitlist option when a requested slot is unavailable |
| FR-05-02 | System shall maintain waitlist in FIFO order per resource per time slot |
| FR-05-03 | System shall auto-notify the first waitlisted user when a booking is cancelled |
| FR-05-04 | System shall give the notified user 30 minutes to confirm the auto-allocated slot |
| FR-05-05 | System shall skip to the next user if confirmation is not received in time |
| FR-05-06 | System shall skip waitlist allocation if the slot start time has already passed |
| FR-05-07 | Users shall be able to leave the waitlist at any time |

### FR-06 Smart Features
| ID | Requirement |
|---|---|
| FR-06-01 | System shall provide a room recommendation engine taking: attendee count, equipment, department, time slot, type |
| FR-06-02 | Recommendation engine shall score rooms on: capacity match (40%), equipment match (35%), department proximity (25%) |
| FR-06-03 | System shall return top 3 recommendations with match score percentages |
| FR-06-04 | System shall suggest up to 3 alternate resources when requested slot is unavailable |
| FR-06-05 | Alternate suggestions shall filter by: ±10 seat capacity, same equipment, same resource type |

### FR-07 Timetable Integration
| ID | Requirement |
|---|---|
| FR-07-01 | Admin shall be able to upload semester timetable as CSV |
| FR-07-02 | Timetable entries shall auto-block rooms as "Reserved — Class" |
| FR-07-03 | Timetable blocks shall not be bookable by any user |
| FR-07-04 | System shall detect conflicts between timetable blocks and existing bookings |
| FR-07-05 | Admin shall be able to view, edit, and delete individual timetable entries |

### FR-08 Notifications
| ID | Requirement |
|---|---|
| FR-08-01 | System shall send in-app notifications for all booking lifecycle events |
| FR-08-02 | System shall send email notifications via SendGrid for: approved, rejected, reminder (30 min before), cancelled |
| FR-08-03 | System shall send SMS notifications via Twilio for: approved, rejected, waitlist available, reminder |
| FR-08-04 | System shall send booking reminders 30 minutes before start time |
| FR-08-05 | Users shall be able to configure per-channel notification preferences |
| FR-08-06 | SMS shall only be sent to users with a verified phone number |

### FR-09 Maintenance
| ID | Requirement |
|---|---|
| FR-09-01 | Admin shall be able to set any resource to: Under Maintenance / Unavailable / Reserved for Event |
| FR-09-02 | Maintenance entries shall require: resource, start datetime, end datetime, reason, team |
| FR-09-03 | System shall check for conflicting bookings before saving a maintenance entry |
| FR-09-04 | Conflicting bookings shall be auto-rejected with user notification on maintenance confirmation |
| FR-09-05 | Resources under active maintenance shall not appear in booking search results |
| FR-09-06 | System shall support recurring maintenance schedules |

### FR-10 Analytics
| ID | Requirement |
|---|---|
| FR-10-01 | System shall display: most used rooms, peak usage hours, department usage, booking trends |
| FR-10-02 | System shall compute and display: utilisation rate, no-show rate, cancellation rate |
| FR-10-03 | Analytics data shall support date range filters: 30 / 90 / 180 days |
| FR-10-04 | Admin shall be able to export analytics data as CSV |
| FR-10-05 | Analytics shall be computed via daily Cloud Function snapshots (not raw query on demand) |

---

## 2. Non-Functional Requirements

### NFR-01 Performance
| ID | Requirement |
|---|---|
| NFR-01-01 | Initial page load shall be under 3 seconds on a 4G connection |
| NFR-01-02 | Firestore reads shall respond within 500ms under normal load |
| NFR-01-03 | Real-time status updates shall propagate to all open clients within 2 seconds |
| NFR-01-04 | Lighthouse Performance score shall be ≥ 85 |

### NFR-02 Scalability
| ID | Requirement |
|---|---|
| NFR-02-01 | System shall support up to 10,000 concurrent users (Firebase horizontal scaling) |
| NFR-02-02 | Firestore queries shall use indexed fields to prevent full collection scans |
| NFR-02-03 | Analytics queries shall read from pre-aggregated snapshot documents, not raw bookings |

### NFR-03 Security
| ID | Requirement |
|---|---|
| NFR-03-01 | All data in transit shall be encrypted via HTTPS/TLS (Firebase Hosting enforces this) |
| NFR-03-02 | Firestore Security Rules shall enforce role-based access; no unauthenticated reads permitted |
| NFR-03-03 | Booking creation shall use Firestore transactions to prevent race conditions |
| NFR-03-04 | QR codes shall be cryptographically signed to prevent forgery |
| NFR-03-05 | Firebase API keys shall never be committed to the Git repository |
| NFR-03-06 | Sensitive operations (email/phone change) shall require re-authentication |

### NFR-04 Availability
| ID | Requirement |
|---|---|
| NFR-04-01 | System shall target 99.9% uptime (aligned with Firebase SLA) |
| NFR-04-02 | Firestore offline persistence shall be enabled for read operations |
| NFR-04-03 | Queued writes shall sync automatically when connectivity is restored |

### NFR-05 Accessibility
| ID | Requirement |
|---|---|
| NFR-05-01 | System shall meet WCAG 2.1 Level AA minimum |
| NFR-05-02 | High contrast mode shall target WCAG 2.1 Level AAA contrast ratios |
| NFR-05-03 | All interactive elements shall be keyboard navigable |
| NFR-05-04 | Lighthouse Accessibility score shall be ≥ 90 |

### NFR-06 Browser & Device Support
| ID | Requirement |
|---|---|
| NFR-06-01 | Supported browsers: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+ |
| NFR-06-02 | Supported mobile: iOS Safari 14+, Chrome on Android 10+ |
| NFR-06-03 | Minimum supported viewport: 320px width |
| NFR-06-04 | PWA: installable on mobile via "Add to Home Screen" |

---

## 3. Firestore Data Model

### Collection: `users`
```
users/{uid}
  ├── name          : string
  ├── email         : string
  ├── phone         : string | null
  ├── role          : "student" | "faculty" | "admin"
  ├── department    : string
  ├── preferences   : {
  │     theme       : "light" | "dark" | "sepia"
  │     fontSize    : "sm" | "md" | "lg" | "xl"
  │     highContrast: boolean
  │     notifications: {
  │       email     : boolean
  │       sms       : boolean
  │       inApp     : boolean
  │     }
  │   }
  └── createdAt     : timestamp
```

### Collection: `resources`
```
resources/{resourceId}
  ├── type          : "classroom" | "lab" | "hall" | "equipment"
  ├── name          : string
  ├── capacity      : number
  ├── equipment     : string[]          // e.g. ["projector", "whiteboard"]
  ├── status        : "available" | "occupied" | "reserved" | "maintenance" | "unavailable"
  ├── location      : { building: string, floor: number, room: string }
  ├── department    : string
  ├── photoUrl      : string | null
  ├── timetableBlocks: [{
  │     dayOfWeek   : 0-6               // 0=Sun
  │     startTime   : "HH:MM"
  │     endTime     : "HH:MM"
  │     subject     : string
  │     faculty     : string
  │   }]
  └── createdAt     : timestamp
```

### Collection: `bookings`
```
bookings/{bookingId}
  ├── resourceId    : string
  ├── userId        : string
  ├── startTime     : timestamp
  ├── endTime       : timestamp
  ├── purpose       : string
  ├── attendeeCount : number
  ├── equipment     : string[]          // additional equipment requested
  ├── notes         : string | null
  ├── status        : "draft"|"pending"|"approved"|"rejected"|"cancelled"|"completed"|"no_show"|"waitlisted"
  ├── recurrence    : null | { type: "daily"|"weekly", endDate: timestamp }
  ├── qrCode        : { url: string, hash: string } | null
  ├── approvedBy    : string | null     // uid of approver
  ├── approvedAt    : timestamp | null
  ├── rejectionReason: string | null
  ├── cancelledAt   : timestamp | null
  ├── checkedInAt   : timestamp | null
  └── createdAt     : timestamp
```

### Collection: `waitlist`
```
waitlist/{waitlistId}
  ├── resourceId    : string
  ├── userId        : string
  ├── slotStart     : timestamp
  ├── slotEnd       : timestamp
  ├── position      : number            // 1-indexed queue position
  ├── notifiedAt    : timestamp | null
  ├── confirmedAt   : timestamp | null
  ├── expiresAt     : timestamp | null  // 30 min after notifiedAt
  └── createdAt     : timestamp
```

### Collection: `notifications`
```
notifications/{notificationId}
  ├── userId        : string
  ├── type          : "booking_approved"|"booking_rejected"|"booking_reminder"|
  │                   "booking_cancelled"|"waitlist_available"|"maintenance_alert"|
  │                   "late_cancellation"|"no_show"
  ├── title         : string
  ├── message       : string
  ├── relatedId     : string | null     // bookingId or resourceId
  ├── read          : boolean
  ├── channels      : ("inApp"|"email"|"sms")[]
  └── createdAt     : timestamp
```

### Collection: `maintenance`
```
maintenance/{maintenanceId}
  ├── resourceId    : string
  ├── startTime     : timestamp
  ├── endTime       : timestamp
  ├── reason        : string
  ├── team          : string
  ├── status        : "scheduled" | "in_progress" | "completed" | "cancelled"
  ├── recurrence    : null | { type: "weekly"|"monthly", endDate: timestamp }
  └── createdAt     : timestamp
```

### Collection: `analytics`
```
analytics/{YYYY-MM-DD}
  ├── date              : string
  ├── totalBookings     : number
  ├── completedBookings : number
  ├── noShows           : number
  ├── cancellations     : number
  ├── byResource        : { [resourceId]: { count: number, utilRate: number } }
  ├── byDepartment      : { [dept]: number }
  ├── byHour            : { [0-23]: number }
  ├── byDayOfWeek       : { [0-6]: number }
  └── waitlistCount     : number
```

---

## 4. Firebase Cloud Functions

| Function | Trigger | Action |
|---|---|---|
| `onBookingApproved` | Firestore: booking status → "approved" | Generate QR code, send approval email + SMS |
| `onBookingRejected` | Firestore: booking status → "rejected" | Send rejection email + SMS |
| `onBookingCancelled` | Firestore: booking status → "cancelled" | Trigger waitlist check; send notifications |
| `noShowCheck` | Cloud Scheduler: every 5 minutes | Query bookings past start time with no check-in; mark No Show; free resource |
| `bookingReminder` | Cloud Scheduler: every 5 minutes | Query bookings starting in 30 min; send reminder notifications |
| `dailyAnalyticsSnapshot` | Cloud Scheduler: 11:59 PM daily | Aggregate today's bookings into `analytics/{date}` |
| `waitlistAllocate` | Callable / triggered by `onBookingCancelled` | Find next waitlisted user; notify; set 30-min expiry |
| `waitlistExpiry` | Cloud Scheduler: every 5 minutes | Check expired waitlist confirmations; move to next user |

---

## 5. API Contracts (Callable Cloud Functions)

### `checkConflict`
```javascript
// Request
{ resourceId: string, startTime: ISO8601, endTime: ISO8601, excludeBookingId?: string }

// Response
{
  hasConflict: boolean,
  reason?: "double_booking" | "timetable_block" | "maintenance" | "buffer_time",
  conflictingSlot?: { startTime: string, endTime: string }
}
```

### `recommendRooms`
```javascript
// Request
{ attendeeCount: number, equipment: string[], department: string, startTime: ISO8601, endTime: ISO8601, type: string }

// Response
{
  recommendations: [{
    resourceId: string,
    name: string,
    scorePercent: number,
    capacity: number,
    equipment: string[],
    location: object
  }]
}
```

### `scanQR`
```javascript
// Request (Admin/Faculty only)
{ qrHash: string }

// Response
{ success: boolean, bookingId?: string, error?: string }
```

---

## 6. Environment Variables

```bash
# .env (never commit — add to .gitignore)

# Firebase Config
FIREBASE_API_KEY=
FIREBASE_AUTH_DOMAIN=
FIREBASE_PROJECT_ID=
FIREBASE_STORAGE_BUCKET=
FIREBASE_MESSAGING_SENDER_ID=
FIREBASE_APP_ID=

# Cloud Function Environment (set via firebase functions:config:set)
SENDGRID_API_KEY=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=
QR_SIGNING_SECRET=
```

---

## 7. Firestore Indexes Required

```
Collection: bookings
  Composite: [resourceId ASC, startTime ASC, status ASC]
  Composite: [userId ASC, createdAt DESC]
  Composite: [status ASC, startTime ASC]

Collection: waitlist
  Composite: [resourceId ASC, slotStart ASC, position ASC]

Collection: notifications
  Composite: [userId ASC, read ASC, createdAt DESC]

Collection: maintenance
  Composite: [resourceId ASC, startTime ASC]
```

---

## 8. Third-Party Integrations

| Service | Purpose | Free Tier |
|---|---|---|
| Firebase Auth | Authentication | 10,000 phone auth/month |
| Firestore | Database + real-time | 1 GiB storage, 50K reads/day |
| Firebase Storage | QR images, resource photos | 5 GB storage |
| Firebase Hosting | Frontend deployment | 10 GB storage, 360 MB/day transfer |
| Firebase Cloud Functions | Server-side logic | 2M invocations/month |
| SendGrid | Transactional email | 100 emails/day free |
| Twilio | SMS notifications | Pay-per-use (~₹0.50/SMS India) |
| Chart.js | Analytics visualisation | Free, MIT license |
| QRCode.js | QR code generation | Free, MIT license |

---

## 9. Phased Delivery Plan

### Phase 1 — MVP (Tasks #001–#018, #026–#028, #031–#032, #039)
**Target:** Core booking system end-to-end
- Auth (all 3 providers)
- Resource listing + detail + real-time availability
- Booking creation with conflict detection
- Approval workflow
- QR verification
- Student, Faculty, Admin dashboards
- Resource + User management
- Firebase deploy

### Phase 2 — Full Feature (Remaining P1 tasks)
**Target:** Smart features + notifications + analytics
- Waitlist system
- Room recommendation + smart alternates
- Timetable integration
- In-app + email + SMS notifications
- Analytics dashboard

### Phase 3 — Polish (P2 tasks)
**Target:** Production-quality UX
- Landing page (Stitch MCP)
- Dev21 animations
- PWA + offline support
- Theme system + accessibility controls

---

## 10. Success Metrics (KPIs)

| Metric | Target |
|---|---|
| Booking conflict rate | < 2% of all submissions |
| Average approval turnaround | < 4 hours |
| No-show rate | < 10% of approved bookings |
| Resource utilisation rate | > 60% across all resources |
| Lighthouse Performance | ≥ 85 |
| Lighthouse Accessibility | ≥ 90 |
| User satisfaction (survey) | ≥ 4.0 / 5.0 |
