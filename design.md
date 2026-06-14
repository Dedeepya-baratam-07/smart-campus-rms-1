# design.md — Smart Campus Resource Management System (SCRMS)
> UI/UX Specification | Version 1.0 | Stack: HTML · CSS · Vanilla JS

---

## 1. Design Principles

| Principle | Description |
|---|---|
| Clarity first | Every screen has one primary action. No cluttered menus. |
| Role-aware | UI adapts to show only what the logged-in role can do |
| Real-time by default | Status badges, counts, and calendars always reflect live data |
| Mobile-first | All layouts designed for 320px, enhanced for larger screens |
| Accessible | WCAG 2.1 AA minimum; high contrast mode for AAA |

---

## 2. Colour System

### 2.1 Design Tokens (CSS Custom Properties)

```css
/* variables.css */

/* === LIGHT THEME (default) === */
:root {
  /* Brand */
  --color-primary:        #1A3C6E;   /* deep blue — headers, primary CTAs */
  --color-primary-mid:    #3B6CB7;   /* medium blue — links, accents */
  --color-primary-light:  #E8F0FC;   /* light blue — backgrounds, highlights */

  /* Surfaces */
  --color-bg-page:        #F3F6FB;
  --color-bg-card:        #FFFFFF;
  --color-bg-sidebar:     #1A3C6E;

  /* Text */
  --color-text-primary:   #111827;
  --color-text-secondary: #6B7280;
  --color-text-on-dark:   #FFFFFF;
  --color-text-muted:     #9CA3AF;

  /* Status colours */
  --color-available:      #16A34A;   /* green */
  --color-available-bg:   #DCFCE7;
  --color-occupied:       #DC2626;   /* red */
  --color-occupied-bg:    #FEE2E2;
  --color-reserved:       #D97706;   /* amber */
  --color-reserved-bg:    #FEF3C7;
  --color-maintenance:    #6B7280;   /* grey */
  --color-maintenance-bg: #F3F4F6;
  --color-pending:        #7C3AED;   /* purple */
  --color-pending-bg:     #EDE9FE;

  /* Borders */
  --color-border:         #E5E7EB;
  --color-border-focus:   #3B6CB7;

  /* Shadows */
  --shadow-card:          0 1px 3px rgba(0,0,0,0.08);
  --shadow-dropdown:      0 4px 16px rgba(0,0,0,0.12);

  /* Spacing */
  --radius-sm:  4px;
  --radius-md:  8px;
  --radius-lg:  12px;
  --radius-xl:  16px;

  /* Typography */
  --font-sans:  'Inter', 'Segoe UI', sans-serif;
  --font-size-xs:   12px;
  --font-size-sm:   14px;
  --font-size-base: 16px;
  --font-size-lg:   18px;
  --font-size-xl:   22px;
  --font-size-2xl:  28px;
}

/* === DARK THEME === */
[data-theme="dark"] {
  --color-bg-page:        #0F172A;
  --color-bg-card:        #1E293B;
  --color-bg-sidebar:     #0F172A;
  --color-text-primary:   #F1F5F9;
  --color-text-secondary: #94A3B8;
  --color-border:         #334155;
  --color-primary-light:  #1E3A5F;
}

/* === SEPIA THEME === */
[data-theme="sepia"] {
  --color-bg-page:        #F5F0E8;
  --color-bg-card:        #FDF8F0;
  --color-text-primary:   #3B2F1E;
  --color-text-secondary: #7A6652;
  --color-border:         #D4C4A8;
}
```

---

## 3. Typography

| Level | Size | Weight | Usage |
|---|---|---|---|
| Page title | 28px | 700 | Dashboard headings, page H1 |
| Section title | 22px | 600 | Card headings, section H2 |
| Subtitle | 18px | 600 | Table headers, form labels |
| Body | 16px | 400 | Paragraph text, descriptions |
| Small | 14px | 400 | Timestamps, helper text, captions |
| Micro | 12px | 500 | Badges, tags, status labels |

**Font:** Inter (Google Fonts). Fallback: Segoe UI, system-ui, sans-serif.

---

## 4. Component Library

### 4.1 Status Badge
```html
<span class="badge badge--available">Available</span>
<span class="badge badge--occupied">Occupied</span>
<span class="badge badge--reserved">Reserved</span>
<span class="badge badge--maintenance">Maintenance</span>
<span class="badge badge--pending">Pending</span>
```
Style: `border-radius: 999px; padding: 2px 10px; font-size: 12px; font-weight: 500;`

### 4.2 Resource Card
```
┌──────────────────────────────────┐
│ [Resource Photo / Icon]          │
│                                  │
│ Room 101             [Available] │
│ 📍 Block A, Floor 2              │
│ 👥 Capacity: 45                  │
│ 🖥 Projector  📋 Whiteboard      │
│                                  │
│       [ View Details ]           │
└──────────────────────────────────┘
```
- Card width: min 260px, grows in grid
- Photo: 16:9 ratio, `object-fit: cover`; fallback = room type icon on `--color-primary-light` bg
- Status badge: top-right corner, overlaid on photo

### 4.3 Booking Status Timeline
```
[Submitted] → [Pending] → [Approved] → [Completed]
                    ↓
               [Rejected]
[Cancelled]                    [No Show]
```
Visual: horizontal stepper with filled dots for completed steps, outlined for future.

### 4.4 Availability Calendar Grid
- 7-column weekly grid (Mon–Sun)
- 30-minute row intervals, 7:00 AM – 10:00 PM
- Colour blocks per status (see Status colours)
- Hover tooltip: booking purpose + time (admin sees full detail)
- Click on free slot: opens booking form pre-filled with that slot

### 4.5 Notification Item
```
┌───────────────────────────────────────┐
│  🟢  Booking Approved                 │
│      Room 101 · Today, 2:30 PM        │
│      Your booking has been approved.  │
│                              2 min ago│
└───────────────────────────────────────┘
```
- Unread: left border `4px solid var(--color-primary-mid)`, bg slightly tinted
- Read: no border, bg `--color-bg-card`

### 4.6 Form Elements
- Input height: 44px (meets mobile tap target)
- Label: above input, `font-size: 14px; font-weight: 500; color: --color-text-secondary`
- Focus ring: `2px solid var(--color-border-focus)`, no default outline
- Error state: `border-color: var(--color-occupied)` + error message below in red
- Helper text: below input, `font-size: 12px; color: --color-text-muted`

### 4.7 Buttons

| Variant | Usage | Style |
|---|---|---|
| Primary | Main CTA, submit | bg `--color-primary`, white text |
| Secondary | Cancel, back | border `--color-border`, transparent bg |
| Danger | Delete, reject | bg `--color-occupied`, white text |
| Ghost | Inline actions | text only, hover bg `--color-primary-light` |

All buttons: `height: 44px; border-radius: var(--radius-md); font-weight: 500`

---

## 5. Page Layouts

### 5.1 Global Layout Structure
```
┌─────────────────────────────────────────────────┐
│                  TOP NAVBAR                      │
│  [Logo]  [Nav Links...]         [Bell] [Avatar]  │
├───────────┬─────────────────────────────────────┤
│           │                                     │
│  SIDEBAR  │         MAIN CONTENT AREA           │
│  (240px)  │                                     │
│           │                                     │
│  Nav      │                                     │
│  items    │                                     │
│  by role  │                                     │
│           │                                     │
└───────────┴─────────────────────────────────────┘
```
- Sidebar: collapses to icon-only on tablet (768px), hidden on mobile (bottom nav instead)
- Main content max-width: 1200px, centred
- Page padding: 24px desktop, 16px mobile

### 5.2 Sidebar Navigation — by Role

**Student**
- 🏠 Dashboard
- 🔍 Browse Resources
- 📅 My Bookings
- ⏳ Waitlist
- 🔔 Notifications
- ⚙️ Settings

**Faculty** (adds to Student nav)
- ✅ Approvals
- 🏛️ Department Calendar

**Admin** (full nav)
- 🏠 Dashboard
- 🔍 Resources
- 📅 All Bookings
- 👥 Users
- 🛠️ Maintenance
- 📊 Analytics
- ⚙️ Settings

### 5.3 Student Dashboard Layout
```
┌─────────────────────────────────────────────┐
│  Good morning, Ravi 👋            [Quick Book]│
├──────────────┬──────────────────────────────┤
│ UPCOMING     │ NOTIFICATIONS                │
│ BOOKINGS     │                              │
│ (next 7 days)│ • Booking approved — Room 101│
│              │ • Reminder: Lab in 30 min    │
├──────────────┴──────────────────────────────┤
│ BOOKING HISTORY                    [Filter] │
│ ─────────────────────────────────────────── │
│ Room 205 · 14 Jun · 2–4 PM    [Completed] ↗ │
│ AI Lab   · 12 Jun · 10–12 PM  [Cancelled] ↗ │
├─────────────────────────────────────────────┤
│ WAITLIST                                    │
│ Auditorium · 20 Jun · 3–5 PM  Position: #2 │
└─────────────────────────────────────────────┘
```

### 5.4 Resource Listing Page Layout
```
┌─────────────────────────────────────────────┐
│  Campus Resources              [+ Book Room] │
├─────────────────────────────────────────────┤
│ [Classroom] [Lab] [Hall] [Equipment]  [All]  │  ← Type tabs
├─────────────────────────────────────────────┤
│ [Dept ▾] [Capacity: min ___] [Equipment ▾]  │  ← Filters
├─────────────────────────────────────────────┤
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐   │
│  │Card  │  │Card  │  │Card  │  │Card  │   │  ← 4-col grid
│  └──────┘  └──────┘  └──────┘  └──────┘   │
│  ┌──────┐  ┌──────┐  ...                   │
└─────────────────────────────────────────────┘
```
Grid: `repeat(auto-fill, minmax(260px, 1fr))`, gap 20px

### 5.5 Booking Form Layout (Multi-step)
```
Step 1 of 3: Select Resource & Time
─────────────────────────────────────
[Resource]   ________________________
[Date]       [  Date Picker  ]
[Start Time] [10:00 AM ▾]
[End Time]   [11:30 AM ▾]

⚠️ Conflict detected for this slot.
   Suggested alternatives:
   → Room 203 (Available) [Select]
   → Lab 2    (Available) [Select]

                   [Back]  [Next →]
```

### 5.6 Admin Analytics Layout
```
┌─────────────────────────────────────────────┐
│ Analytics           [30d ▾] [Export CSV]    │
├────────────┬────────────┬────────────┬──────┤
│ Bookings   │ Util. Rate │ No-Shows   │ Wait │
│   342      │   74%      │   12%      │  28  │
├────────────┴────────────┴────────────┴──────┤
│ Most Used Rooms          │ Peak Hours        │
│ [Horizontal Bar Chart]   │ [Heatmap Grid]   │
├──────────────────────────┴──────────────────┤
│ Booking Trends (line chart — 30d)           │
├─────────────────────────────────────────────┤
│ Department Usage (donut chart)              │
└─────────────────────────────────────────────┘
```

---

## 6. Responsive Breakpoints

| Breakpoint | Width | Layout changes |
|---|---|---|
| Mobile S | 320px | Single column; bottom nav replaces sidebar; stacked cards |
| Mobile L | 425px | Single column; slightly wider cards |
| Tablet | 768px | 2-col grid; sidebar collapses to icon strip |
| Laptop | 1024px | 3-col grid; sidebar expanded |
| Desktop | 1280px+ | 4-col grid; max-width container centred |

---

## 7. Accessibility Spec

- All interactive elements reachable via Tab key; focus ring always visible
- ARIA roles: `role="main"`, `role="navigation"`, `role="alert"` for notifications
- Status badges include `aria-label` (e.g., `aria-label="Status: Available"`)
- Error messages linked to inputs via `aria-describedby`
- Images have `alt` text; decorative icons have `aria-hidden="true"`
- Calendar grid: each cell labelled with date + time for screen readers
- Minimum colour contrast ratio: 4.5:1 (AA); 7:1 in high contrast mode

---

## 8. Loading States

| Component | Loading State |
|---|---|
| Resource grid | Skeleton cards (grey shimmer boxes matching card shape) |
| Booking history table | Skeleton rows (3 rows of grey bars) |
| Dashboard stats | Skeleton stat cards |
| Notification panel | Skeleton notification items |
| Calendar grid | Grey block overlay with spinner |

Skeleton animation: `@keyframes shimmer` left-to-right gradient sweep, 1.5s infinite.

---

## 9. Empty States

| Screen | Empty state message | Action |
|---|---|---|
| My Bookings | "No bookings yet. Ready to book a room?" | [Browse Resources] |
| Notifications | "You're all caught up!" | — |
| Waitlist | "You're not on any waitlists." | — |
| Pending Approvals (Faculty) | "No pending requests. 🎉" | — |
| Search results | "No resources match your filters." | [Clear Filters] |

---

## 10. Micro-interaction Notes (Dev21)

- **ScrollReveal:** Feature cards, stat cards — slide up 20px, fade in, 0.4s ease, staggered 0.1s
- **AnimatedCounter:** Stats on admin dashboard and landing page — count up over 1.5s on viewport entry
- **RippleButton:** All primary CTA buttons — ripple on click, 600ms duration
- **Sticky nav:** After 80px scroll, navbar background shifts from transparent → white/dark with backdrop blur
- **Notification badge:** Pulse animation (scale 1→1.2→1) for 2s when new notification arrives
- **Status badge change:** Fade transition (0.3s) when status updates in real-time
