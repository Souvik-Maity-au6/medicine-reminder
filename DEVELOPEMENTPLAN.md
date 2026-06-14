## Step 5: Development Roadmap

**App:** Medicine Reminder + Family Health Log
**Goal:** Build MVP in a clean phased way without overloading the first release.

---

# 1. Recommended Development Strategy

Build the MVP in this order:

```text
Foundation
→ Auth + Patient Profiles
→ Medicine Management
→ Local Reminders
→ Dose Logs
→ Offline Sync
→ Family Sharing
→ Health Logs
→ Reports
→ Prescription Upload
→ Admin Panel
→ Testing + Release
```

The first working version should focus on this loop:

```text
Login
→ Add patient
→ Add medicine
→ Get reminder
→ Mark taken/skipped/snooze
→ View report
```

Family alerts, OCR, prescription upload, and admin can come after the core medicine reminder flow is stable.

---

# 2. Phase 0 — Project Setup

## Objective

Prepare the project foundation.

## Tasks

### Mobile app

* Create React Native app
* Setup Android package name
* Setup folder structure
* Setup navigation
* Setup theme
* Setup i18n
* Setup Firebase
* Setup environment files
* Setup API client
* Setup SQLite local database
* Setup local storage/session handling

### API bridge

* Create Vercel API bridge
* Setup Express single API entry
* Setup Supabase server client
* Setup Firebase Admin token verification
* Setup route grouping
* Setup common middleware
* Setup error handler
* Setup request validation

### Admin app

* Create React admin app
* Setup routing
* Setup layout/sidebar
* Setup login placeholder
* Setup API client

## Output

By the end of this phase:

* Mobile app launches
* API health check works
* Firebase config ready
* Supabase connection works
* Admin app opens

---

# 3. Phase 1 — Database + Auth

## Objective

Create the base database and login flow.

## Database tables

Build:

* `profiles`
* `patient_profiles`
* `patient_family_members`
* `emergency_contacts`
* `app_settings`

## APIs

Build:

```text
GET /api/public/app-settings
POST /api/mobile/auth/sync-profile
GET /api/mobile/profile/me
PATCH /api/mobile/profile/me
```

## Mobile screens

Build:

* Splash
* Login
* OTP Verification
* Create Profile
* Safety Disclaimer

## Important logic

* Firebase OTP login
* Verify Firebase token in backend
* Create profile in Supabase
* Store session locally
* Load app settings on startup
* Show maintenance/force update handling

## Output

User can log in and reach the app home.

---

# 4. Phase 2 — Patient Profiles

## Objective

Allow user to manage self and family patient profiles.

## APIs

Build:

```text
GET /api/mobile/patients
POST /api/mobile/patients
GET /api/mobile/patients/:patientId
PATCH /api/mobile/patients/:patientId
PATCH /api/mobile/patients/:patientId/archive
PATCH /api/mobile/patients/:patientId/family-alerts
```

## Mobile screens

Build:

* Family tab
* Patient profiles list
* Add patient profile
* Patient profile details
* Emergency contact section

## Features

* Create self profile
* Add father/mother/spouse/child profile
* Add emergency contact
* Toggle family alerts
* Archive patient profile

## Output

User can create and manage family patient profiles.

---

# 5. Phase 3 — Medicine Management

## Objective

Allow owner to add and manage medicines.

## Database tables

Build:

* `medicines`
* `medicine_schedule_times`
* `medicine_schedule_days`

## APIs

Build:

```text
GET /api/mobile/patients/:patientId/medicines
POST /api/mobile/patients/:patientId/medicines
GET /api/mobile/medicines/:medicineId
PATCH /api/mobile/medicines/:medicineId
PATCH /api/mobile/medicines/:medicineId/pause
PATCH /api/mobile/medicines/:medicineId/resume
PATCH /api/mobile/medicines/:medicineId/archive
PATCH /api/mobile/medicines/:medicineId/expiry
POST /api/mobile/medicines/:medicineId/stock
```

## Mobile screens

Build:

* Medicines tab
* Medicines list
* Add medicine basic details
* Schedule setup
* Stock & expiry
* Medicine safety confirmation
* Medicine details
* Edit medicine

## Features

* Manual medicine entry
* Ongoing/fixed course
* Number of days support
* Multiple times per day
* Custom days
* Quantity available
* Low-stock threshold
* Expiry date manual entry
* Pause/resume/archive medicine

## Output

User can add full medicine schedules for any patient.

---

# 6. Phase 4 — Dose Logs + Local Reminders

## Objective

Generate daily dose logs and trigger local reminders.

## Database tables

Build:

* `medicine_dose_logs`
* `medicine_stock_logs`

## APIs

Build:

```text
GET /api/mobile/doses/today
GET /api/mobile/patients/:patientId/dose-logs
PATCH /api/mobile/doses/:doseLogId/taken
PATCH /api/mobile/doses/:doseLogId/skipped
PATCH /api/mobile/doses/:doseLogId/snooze
POST /api/mobile/doses/generate-upcoming
```

## Mobile screens/components

Build:

* Home tab
* Today’s medicine list
* Dose card
* Taken button
* Skip button
* Snooze bottom sheet
* Missed dose details

## Features

* Generate dose logs for today + next 7 days
* Schedule local notifications
* Mark dose as taken
* Mark dose as skipped
* Snooze dose
* Mark dose as missed after 30 minutes
* Reduce stock when medicine is marked taken

## Important implementation note

Local notifications should be generated from SQLite/local schedule so reminders work even without internet.

## Output

The core app loop works:

```text
Add medicine → Get reminder → Taken/skipped/snooze → Dose history
```

This is the first major MVP milestone.

---

# 7. Phase 5 — Offline-first SQLite Sync

## Objective

Make daily medicine usage work offline.

## Local SQLite tables

Create local versions of:

* `profiles`
* `patient_profiles`
* `medicines`
* `medicine_schedule_times`
* `medicine_schedule_days`
* `medicine_dose_logs`
* `health_logs`
* `sync_queue`

## APIs

Build:

```text
GET /api/mobile/sync/pull
POST /api/mobile/sync/push
```

## Features

Offline support for:

* View today’s medicines
* Receive reminders
* Mark taken/skipped
* Snooze
* Add health logs later

## Sync logic

```text
Online:
  Pull latest data
  Save to SQLite

Offline:
  Save action locally
  Add to sync_queue

Back online:
  Push queued events
  Pull latest server state
```

## Conflict rule

Use:

```text
Last update wins
```

But store:

* updated_by
* updated_at
* source_device_id
* client_event_id

## Output

User can use daily medicine reminders even when internet is unavailable.

---

# 8. Phase 6 — Family Sharing + Family Alerts

## Objective

Allow family members to view and act on patient medicine reminders.

## APIs

Build:

```text
GET /api/mobile/patients/:patientId/family-members
POST /api/mobile/patients/:patientId/family-members
PATCH /api/mobile/patients/:patientId/family-members/:memberId/remove
POST /api/mobile/family/accept-invites
POST /api/mobile/device-tokens
POST /api/mobile/device-tokens/deactivate
```

## Database tables

Build:

* `device_tokens`
* `alerts`
* `notification_logs`

## Mobile screens

Build:

* Manage Family Access
* Add Family Member
* Notification settings
* Alerts list, optional

## Features

* Add family member by mobile number
* Link invited mobile number after login
* Family member can view shared patient
* Family member can mark taken/skipped
* Register FCM token
* Send missed-dose push alert after 30 minutes

## Output

Family safety loop works:

```text
Patient misses medicine
→ Dose becomes missed
→ Family members receive alert
```

---

# 9. Phase 7 — Expiry Scanner + Expiry Alerts

## Objective

Add expiry safety features.

## APIs

Already covered:

```text
PATCH /api/mobile/medicines/:medicineId/expiry
```

Optional later:

```text
POST /api/mobile/ocr/expiry
```

## Mobile screens

Build:

* Expiry scanner
* OCR result confirmation
* Manual expiry correction

## Features

* OCR expiry scan using ML Kit
* Detect expiry text
* Show confirmation screen
* Save confirmed expiry date
* Expiry alerts:

  * 30 days before
  * 7 days before
  * On expiry day

## Important rule

Never save OCR result directly.

Always use:

```text
Scan → Detect → Confirm/Edit → Save
```

## Output

User can scan expiry and receive expiry warnings.

---

# 10. Phase 8 — Health Logs

## Objective

Allow patient-wise health logging.

## Database table

Build:

* `health_logs`

## APIs

Build:

```text
GET /api/mobile/patients/:patientId/health-logs
POST /api/mobile/patients/:patientId/health-logs
PATCH /api/mobile/health-logs/:logId
DELETE /api/mobile/health-logs/:logId
```

## Mobile screens

Build:

* Health logs screen
* Add health log type
* Add symptom log
* Add BP log
* Add sugar log
* Add fever log

## Features

* Symptom log
* BP log
* Sugar log
* Fever log
* Date filter
* Patient-wise timeline

## Offline support

Health logs should support offline creation.

## Output

User can maintain health history for doctor visits.

---

# 11. Phase 9 — Reports

## Objective

Show useful patient-wise reports.

## APIs

Build:

```text
GET /api/mobile/patients/:patientId/reports/summary
GET /api/mobile/patients/:patientId/reports/medicine-adherence
GET /api/mobile/patients/:patientId/reports/health
```

## Mobile screens

Build:

* Reports tab
* Report filter
* Patient report details

## Report sections

### Medicine adherence

Show:

* Total doses
* Taken
* Taken late
* Missed
* Skipped
* Medicine-wise summary

### Health logs

Show:

* Symptoms timeline
* BP logs
* Sugar logs
* Fever logs

## PDF export

Show disabled/coming soon:

```text
Export PDF — Coming soon / Premium
```

## Output

User can view basic reports per patient.

---

# 12. Phase 10 — Prescription Upload

## Objective

Allow users to store prescription photos.

## Database table

Build:

* `prescriptions`

## APIs

Build:

```text
GET /api/mobile/patients/:patientId/prescriptions
POST /api/mobile/prescriptions/upload-url
POST /api/mobile/patients/:patientId/prescriptions
DELETE /api/mobile/prescriptions/:prescriptionId
```

## Mobile screens

Build:

* Prescriptions list
* Upload prescription

## Features

* Upload/take prescription photo
* Add doctor name
* Add visit date
* Add notes
* View prescriptions per patient

## Storage bucket

Use:

```text
prescriptions
```

Path:

```text
patient_profiles/{patient_profile_id}/prescriptions/{file_name}
```

## Output

User can store prescription images patient-wise.

---

# 13. Phase 11 — Support, Data Requests & Settings

## Objective

Complete important production-support features.

## APIs

Build:

```text
POST /api/mobile/support-tickets
GET /api/mobile/support-tickets
GET /api/mobile/support-tickets/:ticketId

POST /api/mobile/data-requests/export
POST /api/mobile/data-requests/delete-account
GET /api/mobile/data-requests
```

## Mobile screens

Build:

* Support / Feedback
* Data Export Request
* Delete Account Request
* Privacy Policy
* Terms & Conditions
* Safety Disclaimer
* Language Settings
* Notification Settings

## Features

* User can submit support ticket
* User can request data export
* User can request account deletion
* User can change English/Bengali language
* User can control notifications

## Output

The app has basic production readiness and compliance flow.

---

# 14. Phase 12 — Admin Panel MVP

## Objective

Build admin panel for support and monitoring.

## Admin modules

Build:

1. Dashboard
2. Users
3. Patient Profiles
4. Medicines Overview
5. Reports Overview
6. Support Tickets
7. Data Requests
8. App Settings

## APIs

Build:

```text
GET /api/admin/dashboard/summary

GET /api/admin/users
GET /api/admin/users/:profileId
PATCH /api/admin/users/:profileId/status

GET /api/admin/patients
GET /api/admin/patients/:patientId

GET /api/admin/medicines
GET /api/admin/medicines/:medicineId

GET /api/admin/reports/usage

GET /api/admin/support-tickets
GET /api/admin/support-tickets/:ticketId
PATCH /api/admin/support-tickets/:ticketId/status

GET /api/admin/data-requests
GET /api/admin/data-requests/:requestId
PATCH /api/admin/data-requests/:requestId/status

GET /api/admin/app-settings
PATCH /api/admin/app-settings/:settingKey
```

## Admin app settings

Admin can manage:

* Terms
* Privacy policy
* Safety disclaimer
* Support contact
* Maintenance mode
* Force update
* Minimum Android version
* Minimum iOS version

## Output

Admin can monitor app usage, support users, manage app settings, and handle delete/export requests.

---

# 15. Phase 13 — Cron Jobs / Background Tasks

## Objective

Automate reminder-related backend jobs.

## Cron APIs

Build:

```text
POST /api/cron/doses/generate-upcoming
POST /api/cron/doses/mark-missed
POST /api/cron/alerts/send
POST /api/cron/alerts/expiry
POST /api/cron/alerts/refill
```

## Jobs

### Generate upcoming dose logs

Run daily.

```text
Generate dose logs for today + next 7 days.
```

### Mark missed doses

Run every 10–15 minutes.

```text
If pending dose is older than 30 minutes, mark as missed.
```

### Send alerts

Run every 10–15 minutes.

```text
Send pending alerts through Firebase push.
```

### Expiry alerts

Run daily.

```text
Create alerts for medicines expiring in 30 days, 7 days, or today.
```

### Refill alerts

Run daily.

```text
Check quantity and estimated days remaining.
```

## Output

Missed-dose, expiry, and refill alerts work automatically.

---

# 16. Phase 14 — Testing & QA

## Objective

Make the app reliable for health-related reminders.

## Mobile testing checklist

### Auth

* OTP login works
* Existing user login works
* Logout works
* Session persists

### Patient profiles

* Add patient
* Edit patient
* Archive patient
* Emergency contact saved

### Medicines

* Add ongoing medicine
* Add fixed-course medicine
* Add number-of-days medicine
* Add multiple times per day
* Add custom days medicine
* Pause/resume/archive medicine

### Reminders

* Local reminder appears
* Taken action works
* Skipped action works
* Snooze works
* Missed status after 30 minutes
* Family alert sent after missed dose

### Offline

* Today’s doses visible offline
* Local reminder works offline
* Taken/skipped saved offline
* Health log saved offline
* Sync works after internet returns

### OCR

* Expiry scan works
* Manual correction works
* Wrong OCR does not auto-save

### Reports

* Date filter works
* Taken/missed/skipped count correct
* Health logs shown correctly

### Prescription

* Upload works
* Image visible
* Delete works

### Notifications

* FCM token registered
* Push received
* Battery optimization note shown if needed

---

# 17. Phase 15 — Beta Release

## Objective

Release Android MVP to a small test group.

## Beta group

Start with:

* 5–10 families
* Elderly parent use cases
* Chronic medicine users
* 1–2 caregivers, if possible

## What to observe

Track:

* Are reminders reliable?
* Do users understand taken/skipped/snooze?
* Does family alert feel useful or annoying?
* Are users adding medicines correctly?
* Is OCR expiry scanner accurate enough?
* Do users want Bengali?
* Do users understand patient profiles?
* Are reports useful?

## Feedback categories

Classify feedback as:

* Bug
* UX confusion
* Missing feature
* Medical safety concern
* Notification issue
* Sync issue
* Performance issue

---

# 18. Phase 16 — MVP Launch Preparation

## Required before public release

* Privacy policy
* Terms and conditions
* Safety disclaimer
* Delete account request flow
* Support contact
* App icon
* Splash screen
* English/Bengali translations
* Crashlytics
* Analytics, optional
* Force update setting
* Maintenance mode
* Production Supabase project
* Production Firebase project
* Play Store listing

## Android release checklist

* Production package name
* Release keystore
* Firebase SHA-1/SHA-256 added
* google-services.json updated
* Proguard checked
* Crashlytics enabled
* Notification permission handled
* Battery optimization guidance
* Play Store screenshots
* App description
* Data safety form

---

# 19. Recommended MVP Build Order

This is the practical order I recommend:

```text
1. Project setup
2. Database migrations
3. API auth middleware
4. Firebase OTP login
5. Profile sync
6. Patient profile CRUD
7. Medicine CRUD
8. Dose log generation
9. Home today’s medicine screen
10. Local notifications
11. Taken/skipped/snooze
12. SQLite offline cache
13. Sync queue
14. Family sharing
15. FCM alerts
16. Expiry date + stock alerts
17. OCR expiry scanner
18. Health logs
19. Reports
20. Prescription upload
21. Support/data request/settings
22. Admin panel
23. Cron jobs
24. QA
25. Beta release
26. Production release
```

---

# 20. MVP Milestone Versions

## MVP 0.1 — Internal Working Build

Includes:

* Login
* Patient profile
* Add medicine
* Today’s doses
* Local reminders
* Taken/skipped/snooze

This is the first usable build.

---

## MVP 0.2 — Offline Build

Adds:

* SQLite local cache
* Offline dose actions
* Sync queue
* Health logs offline

---

## MVP 0.3 — Family Safety Build

Adds:

* Family member sharing
* Device tokens
* Missed-dose push alerts
* Family alert settings

---

## MVP 0.4 — Health Records Build

Adds:

* Health logs
* Reports
* Prescription upload

---

## MVP 0.5 — Safety & Admin Build

Adds:

* Admin panel
* Support tickets
* Data requests
* App settings
* Maintenance/force update

---

## MVP 1.0 — Public Beta

Includes:

* Full tested MVP
* English + Bengali
* Safety disclaimer
* Production Firebase/Supabase
* Play Store beta/internal testing

---

# 21. Out-of-Scope Until After MVP

Do not build these before MVP 1.0:

* Doctor login
* Pharmacy ordering
* WhatsApp/SMS alerts
* AI medicine suggestions
* Prescription OCR
* Auto dosage detection
* Full batch-wise stock tracking
* Complex caregiver permissions
* Subscription/payment system
* PDF export
* iOS release

These can be V1.1 or V2 features.

---
