# SehatPlus — Doctor Appointments & Medicine Reminders

> **Concept project (UI/UX portfolio piece).** SehatPlus is a fictional company.
> All doctors, clinics, prices, tokens and patients in this prototype are invented
> for design purposes. This is not a real client product, makes no medical claims,
> and does not book real appointments.

A mobile-first, single-file interactive prototype of a health app for families in
India: find a trusted doctor nearby, book a clinic or video visit in under a
minute, and keep the whole family's medicine schedule on track with gentle
reminders.

**Open it:** just open `index.html` in any browser. No build step, no internet,
no dependencies — one HTML file with inline CSS, inline SVG icons and vanilla
JavaScript.

---

## The problem

Booking a doctor in most Indian cities still runs on phone calls, word of mouth
and waiting-room guesswork:

- **No visibility:** patients don't know a doctor's fee, languages spoken, or
  whether a slot is actually free until they call or show up.
- **Token anxiety:** walk-in queues mean arriving early and waiting without
  knowing your turn.
- **Forgotten doses:** in multi-generational households, one person often
  manages medicines for parents, spouse and children — doses get missed,
  especially after meals and at night.
- **Language & trust barriers:** first-time app users (including older family
  members) need large tap targets, plain language and familiar cues, not dense
  medical dashboards.

## Research assumptions

This is a concept piece, so the design is built on stated assumptions rather
than claimed user research:

1. The primary user is a 25–45-year-old in a Tier-1/Tier-2 city booking care
   for themselves **and** family members on one phone.
2. Trust signals matter more than features: upfront fees, ratings with review
   counts, years of experience, and languages spoken (Marathi/Hindi/English in
   this Pune-flavoured demo) should be visible *before* booking.
3. "Pay at clinic" beats forced prepayment for first-time users; the price is
   confirmed, but no card is demanded upfront.
4. Medicine adherence is a household job — reminders are labelled by person
   ("For Mother", "For Father"), not just by drug name.
5. Most usage is one-handed, on mid-range Android phones, often in bright
   daylight — so contrast, 44px+ tap targets and a light, warm background.

## User flow

```
Home ──► Doctors ──► search / specialty chips ──► Book visit
 │                                                  │
 │                                          booking sheet:
 │                                          visit type → day → time slot
 │                                                  │
 │                                          confirm modal (summary + fee)
 │                                                  │
 │                                          success (booking ID + token)
 │                                                  ▼
 └────────────── Appointments (view / reschedule / cancel)

Reminders ──► tap circle to mark dose taken ──► progress ring updates
          └─► add reminder (medicine, dose, time, for whom)
```

**Booking in 4 taps:** Book → pick day → pick time → Confirm. Booked slots are
shown struck-through rather than hidden, so users learn the clinic's rhythm.
The confirm step repeats doctor, time, place and fee in plain language before
anything is committed, and cancellation is free up to 2 hours before — stated
upfront to reduce booking fear.

## Screens

| Screen | What it does |
| --- | --- |
| **Home** | Greeting, health-check banner, next appointment with token, "find care by need" specialty grid, today's medicines preview, doctors near you |
| **Doctors** | Live search (name / specialty / clinic), specialty filter chips, doctor cards with rating, languages, fee and availability, friendly empty state with one-tap reset |
| **Appointments** | Upcoming visits with date, visit type, token number and booking ID; reschedule and cancel (with confirmation modal); badge count on the tab bar |
| **Reminders** | Daily progress ring, dose list with taken toggles, add-reminder form with validation |
| **Booking sheet** | Visit type (clinic/video), 7-day date picker generated from today, time-slot grid with taken slots disabled |
| **Confirm / Success modals** | Full summary before confirming; success state with booking ID and token, deep-linking to Appointments |

On desktop, the prototype sits in a phone frame beside a short case-study
panel with the colour system. On mobile it fills the screen like a real app.

## Design decisions

- **Warm, not clinical.** A warm cream background (`#FFFBF1`) with deep teal
  keeps the product feeling like care, not a hospital corridor or a bank.
  This deliberately separates it from dark, data-dense fintech dashboards.
- **Rounded and friendly.** 24px card radii, pill buttons and soft shadows
  lower the intimidation factor for first-time and older users.
- **Fees before commitment.** Every doctor card and the confirm modal show the
  consultation fee; "pay at clinic" is stated explicitly.
- **Family-first reminders.** Each reminder names who it's for, and the daily
  progress ring turns adherence into a small, satisfying win ("All doses
  done — shabash!").
- **Local flavour, respectfully.** "Namaste" greeting, token numbers (how
  Indian clinics actually run), SMS/WhatsApp confirmation copy, and language
  tags on doctor cards.
- **No dead ends.** Empty search results, zero appointments and zero reminders
  all explain themselves and offer the next action.

## Design system

### Colours

| Token | Hex | Use |
| --- | --- | --- |
| Deep Teal | `#0F766E` | Primary actions, active states |
| Teal 800 / 900 | `#0A4F47` / `#073B36` | Headings, hero gradient, toasts |
| Teal 600 | `#0D9488` | Accents, focus rings |
| Mint | `#E6F7F0` / `#D1FAE5` | Chips, token banner, success |
| Warm Cream | `#FFFBF1` | App background |
| Cream 2 | `#FFF3D9` | Soft fills, gradients |
| Marigold | `#F59E0B` | Medicine / reminder accents, ratings |
| Coral | `#F97316` | Notification dot, tab badge |
| Green | `#16A34A` | Taken doses, availability, progress |
| Ink / Muted | `#17302C` / `#6B7F7A` | Body text / secondary text |
| Line | `#E7EDE6` | Card borders, dividers |

### Typography

System font stack (`-apple-system, "Segoe UI", Roboto, …`) — zero web-font
downloads, native feel on every phone, and fast on low-end devices.
Scale: 27px greeting → 26px screen titles → 18px section heads → 15–16px card
titles → 13–14px body → 11–12px uppercase labels with letter-spacing.

### Components

- **Cards:** white, 1px line border, 24px radius, soft teal-tinted shadow
- **Buttons:** pill-shaped; primary teal with shadow, ghost (outlined),
  danger (soft rose) for destructive actions; scale-down press feedback
- **Chips:** specialty filters; filled deep-teal when active
- **Avatars:** initials on saturated colour tiles (no stock photos, no
  fake doctor portraits)
- **Bottom navigation:** 4 tabs with inline SVG icons, active indicator bar,
  live appointment-count badge
- **Bottom sheet:** booking flow slides up inside the phone frame with a grab
  handle; modals for confirm / success / cancel; toast for lightweight feedback
- **Progress ring:** SVG stroke-dashoffset driven by doses taken

### Accessibility notes

Semantic landmarks and labels (`aria-label`, `aria-pressed` on dose toggles,
dialog roles on sheet/modals), visible focus rings, `Esc` closes overlays,
backdrop tap dismisses, `prefers-reduced-motion` respected, and colour is
never the only signal (taken doses also get a check + strikethrough; booked
slots are struck through and disabled).

## Tech notes

- Single `index.html` — **no external dependencies**: no CDN, fonts, images or
  frameworks. CSS and vanilla JS are inline; icons are inline SVG.
- State lives in one JS object; screens re-render from it (doctors, filters,
  appointments, reminders, booking selection).
- Dates in the booking sheet are generated from the visitor's real "today"
  (next 7 days), and the status-bar clock shows the real time.
- All data is fictional and hard-coded; nothing is sent anywhere.

## What I'd do next (if this were real)

1. Hindi/Marathi language toggle with full string localisation.
2. Family profiles with per-person appointment and prescription history.
3. Prescription upload + pharmacy refill reminders tied to dose completion.
4. Usability testing with older users on low-end Android devices, especially
   tap-target size and the booking sheet.
5. Real availability, payments and clinic-side token queue integration.

---

*Designed and built as a portfolio concept by Mohit Panchariya.*
