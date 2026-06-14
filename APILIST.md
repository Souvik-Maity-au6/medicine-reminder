## Step 4: API List

**App:** Medicine Reminder + Family Health Log
**Pattern:** Mobile App → Vercel API Bridge → Supabase
**Auth:** Firebase ID token in API request header

---

# 1. API Base Structure

Recommended API base:

```txt
/api/mobile/*
/api/admin/*
/api/public/*
```

Request auth header:

```txt
Authorization: Bearer <firebase_id_token>
```

Admin auth can use Supabase Auth or separate admin JWT.

---

# 2. Public APIs

These APIs do not require user login.

## App Settings

### Get public app settings

```http
GET /api/public/app-settings
```

Returns:

```json
{
  "maintenanceMode": false,
  "forceUpdate": false,
  "minimumAndroidVersion": "1.0.0",
  "minimumIosVersion": "1.0.0",
  "termsUrl": "...",
  "privacyUrl": "...",
  "supportContact": "...",
  "safetyDisclaimer": "..."
}
```

Used for:

* App init
* Force update
* Maintenance mode
* Terms/privacy
* Safety disclaimer

---

# 3. Auth/Profile APIs

## Create or sync profile after Firebase login

```http
POST /api/mobile/auth/sync-profile
```

Body:

```json
{
  "mobileNumber": "+919999999999",
  "fullName": "Souvik Maity",
  "email": null,
  "preferredLanguage": "en"
}
```

Purpose:

* Verify Firebase token
* Create profile if new
* Update last login
* Return user profile

---

## Get my profile

```http
GET /api/mobile/profile/me
```

---

## Update my profile

```http
PATCH /api/mobile/profile/me
```

Body:

```json
{
  "fullName": "Souvik Maity",
  "email": "test@example.com",
  "preferredLanguage": "bn"
}
```

---

# 4. Patient Profile APIs

## Get my accessible patient profiles

```http
GET /api/mobile/patients
```

Returns:

* Self profile
* Family patient profiles owned by user
* Patient profiles shared with user

---

## Create patient profile

```http
POST /api/mobile/patients
```

Body:

```json
{
  "fullName": "Father",
  "relationship": "father",
  "mobileNumber": "+919999999998",
  "dateOfBirth": "1965-01-10",
  "gender": "male",
  "bloodGroup": "B+",
  "knownConditions": "Diabetes, BP",
  "allergies": "None",
  "familyAlertsEnabled": true,
  "emergencyContact": {
    "contactName": "Souvik",
    "relationship": "son",
    "mobileNumber": "+919999999999",
    "alternateNumber": null
  }
}
```

---

## Get patient details

```http
GET /api/mobile/patients/:patientId
```

---

## Update patient profile

```http
PATCH /api/mobile/patients/:patientId
```

Only owner can update.

---

## Archive patient profile

```http
PATCH /api/mobile/patients/:patientId/archive
```

Soft delete/archive only.

---

## Toggle family alerts for patient

```http
PATCH /api/mobile/patients/:patientId/family-alerts
```

Body:

```json
{
  "enabled": true
}
```

---

# 5. Family Sharing APIs

## Get family access list

```http
GET /api/mobile/patients/:patientId/family-members
```

---

## Add family member by mobile number

```http
POST /api/mobile/patients/:patientId/family-members
```

Body:

```json
{
  "mobileNumber": "+919999999997",
  "name": "Brother",
  "relationship": "son"
}
```

MVP default permissions:

```json
{
  "canView": true,
  "canReceiveAlerts": true,
  "canMarkDose": true,
  "canEditMedicine": false
}
```

---

## Remove family member

```http
PATCH /api/mobile/patients/:patientId/family-members/:memberId/remove
```

---

## Accept pending family link

If user logs in with an invited mobile number:

```http
POST /api/mobile/family/accept-invites
```

This links pending invites to the logged-in profile.

---

# 6. Medicine APIs

## Get medicines for patient

```http
GET /api/mobile/patients/:patientId/medicines
```

Query options:

```txt
?status=active
?status=paused
?status=archived
?filter=low_stock
?filter=expiring_soon
```

---

## Create medicine

```http
POST /api/mobile/patients/:patientId/medicines
```

Body:

```json
{
  "medicineName": "Metformin",
  "medicineType": "tablet",
  "strength": "500mg",
  "dosageInstruction": "1 tablet",
  "foodInstruction": "after_food",
  "durationType": "fixed_course",
  "startDate": "2026-06-14",
  "numberOfDays": 5,
  "endDate": "2026-06-18",
  "repeatType": "daily",
  "scheduleTimes": [
    {
      "reminderTime": "08:00",
      "doseLabel": "Morning"
    },
    {
      "reminderTime": "20:00",
      "doseLabel": "Night"
    }
  ],
  "scheduleDays": [],
  "quantityAvailable": 10,
  "lowStockThreshold": 4,
  "expiryDate": "2026-12-31",
  "expirySource": "manual",
  "notes": "After food"
}
```

After medicine creation, backend should generate dose logs for today + next 7 days.

---

## Get medicine details

```http
GET /api/mobile/medicines/:medicineId
```

---

## Update medicine

```http
PATCH /api/mobile/medicines/:medicineId
```

Only owner can update.

---

## Pause medicine

```http
PATCH /api/mobile/medicines/:medicineId/pause
```

---

## Resume medicine

```http
PATCH /api/mobile/medicines/:medicineId/resume
```

---

## Archive medicine

```http
PATCH /api/mobile/medicines/:medicineId/archive
```

---

## Update medicine stock

```http
POST /api/mobile/medicines/:medicineId/stock
```

Body:

```json
{
  "changeQuantity": 20,
  "reason": "refill_added",
  "note": "Bought new strip"
}
```

---

## Update expiry date

```http
PATCH /api/mobile/medicines/:medicineId/expiry
```

Body:

```json
{
  "expiryDate": "2026-12-31",
  "expirySource": "ocr",
  "expiryConfirmed": true
}
```

---

# 7. OCR / Scanner APIs

For MVP, OCR can be done on-device using ML Kit. But if you want backend OCR later:

## Upload image for expiry OCR

```http
POST /api/mobile/ocr/expiry
```

Request:

```txt
multipart/form-data
```

Fields:

```txt
image
```

Response:

```json
{
  "detectedText": "EXP 08/2026",
  "detectedExpiry": "2026-08-31",
  "confidence": 0.82
}
```

For MVP recommendation:

```txt
Do OCR locally on mobile, then send only confirmed expiry date to backend.
```

---

# 8. Dose Reminder APIs

## Get today’s doses

```http
GET /api/mobile/doses/today
```

Optional query:

```txt
?patientId=<patient_id>
?date=2026-06-14
```

Returns:

```json
{
  "date": "2026-06-14",
  "patients": [
    {
      "patientId": "...",
      "patientName": "Father",
      "summary": {
        "total": 5,
        "taken": 3,
        "missed": 1,
        "pending": 1
      },
      "doses": []
    }
  ]
}
```

---

## Get dose logs by date range

```http
GET /api/mobile/patients/:patientId/dose-logs
```

Query:

```txt
?from=2026-06-01&to=2026-06-14
```

---

## Mark dose as taken

```http
PATCH /api/mobile/doses/:doseLogId/taken
```

Body:

```json
{
  "actionAt": "2026-06-14T08:05:00+05:30",
  "clientEventId": "mobile-uuid-001",
  "sourceDeviceId": "device-123"
}
```

---

## Mark dose as skipped

```http
PATCH /api/mobile/doses/:doseLogId/skipped
```

Body:

```json
{
  "actionAt": "2026-06-14T08:05:00+05:30",
  "skipReason": "Doctor asked to stop today",
  "clientEventId": "mobile-uuid-002",
  "sourceDeviceId": "device-123"
}
```

---

## Snooze dose

```http
PATCH /api/mobile/doses/:doseLogId/snooze
```

Body:

```json
{
  "snoozedUntil": "2026-06-14T08:30:00+05:30",
  "clientEventId": "mobile-uuid-003",
  "sourceDeviceId": "device-123"
}
```

---

## Mark missed doses

This can be called by backend scheduler or app sync.

```http
POST /api/mobile/doses/mark-missed
```

Body:

```json
{
  "patientId": "optional",
  "now": "2026-06-14T08:31:00+05:30"
}
```

Backend logic:

```txt
scheduled_at + 30 minutes < now
and status = pending
```

Then:

* Mark as missed
* Create missed dose alert
* Send Firebase push to family members if enabled

---

## Generate upcoming dose logs

```http
POST /api/mobile/doses/generate-upcoming
```

Body:

```json
{
  "days": 7
}
```

This can run:

* After medicine creation
* After medicine update
* During app sync
* Via cron job

---

# 9. Health Log APIs

## Get health logs

```http
GET /api/mobile/patients/:patientId/health-logs
```

Query:

```txt
?type=bp
?from=2026-06-01&to=2026-06-14
```

---

## Create health log

```http
POST /api/mobile/patients/:patientId/health-logs
```

Body examples:

### Symptom

```json
{
  "logType": "symptom",
  "loggedAt": "2026-06-14T09:00:00+05:30",
  "symptomName": "Headache",
  "symptomSeverity": "moderate",
  "notes": "Since morning",
  "clientEventId": "mobile-log-001",
  "sourceDeviceId": "device-123"
}
```

### BP

```json
{
  "logType": "bp",
  "loggedAt": "2026-06-14T09:00:00+05:30",
  "systolic": 120,
  "diastolic": 80,
  "pulse": 72,
  "notes": "Normal",
  "clientEventId": "mobile-log-002",
  "sourceDeviceId": "device-123"
}
```

### Sugar

```json
{
  "logType": "sugar",
  "loggedAt": "2026-06-14T09:00:00+05:30",
  "sugarValue": 110,
  "sugarLogType": "fasting",
  "notes": null,
  "clientEventId": "mobile-log-003",
  "sourceDeviceId": "device-123"
}
```

### Fever

```json
{
  "logType": "fever",
  "loggedAt": "2026-06-14T09:00:00+05:30",
  "temperature": 99.2,
  "temperatureUnit": "fahrenheit",
  "notes": "Mild fever",
  "clientEventId": "mobile-log-004",
  "sourceDeviceId": "device-123"
}
```

---

## Update health log

```http
PATCH /api/mobile/health-logs/:logId
```

---

## Delete/archive health log

```http
DELETE /api/mobile/health-logs/:logId
```

For MVP, this can soft delete later. Initial version can hard delete only if acceptable, but soft delete is better.

---

# 10. Prescription APIs

## Get prescriptions for patient

```http
GET /api/mobile/patients/:patientId/prescriptions
```

---

## Get signed upload URL

```http
POST /api/mobile/prescriptions/upload-url
```

Body:

```json
{
  "patientId": "patient-uuid",
  "fileName": "prescription.jpg",
  "mimeType": "image/jpeg"
}
```

Response:

```json
{
  "uploadUrl": "...",
  "filePath": "patient_profiles/{patientId}/prescriptions/prescription.jpg"
}
```

---

## Save prescription metadata

```http
POST /api/mobile/patients/:patientId/prescriptions
```

Body:

```json
{
  "filePath": "patient_profiles/{patientId}/prescriptions/prescription.jpg",
  "fileUrl": "https://...",
  "fileMimeType": "image/jpeg",
  "doctorName": "Dr. Sen",
  "visitDate": "2026-06-14",
  "notes": "Follow-up after 15 days"
}
```

---

## Delete prescription

```http
DELETE /api/mobile/prescriptions/:prescriptionId
```

---

# 11. Reports APIs

## Get patient report summary

```http
GET /api/mobile/patients/:patientId/reports/summary
```

Query:

```txt
?from=2026-06-01&to=2026-06-14
```

Returns:

```json
{
  "patient": {
    "id": "...",
    "name": "Father"
  },
  "medicineAdherence": {
    "totalDoses": 40,
    "taken": 34,
    "takenLate": 2,
    "missed": 3,
    "skipped": 1
  },
  "medicineWiseSummary": [],
  "healthLogsSummary": {
    "symptomsCount": 5,
    "bpLogsCount": 8,
    "sugarLogsCount": 10,
    "feverLogsCount": 1
  }
}
```

---

## Get medicine adherence report

```http
GET /api/mobile/patients/:patientId/reports/medicine-adherence
```

Query:

```txt
?from=2026-06-01&to=2026-06-14
```

---

## Get health report

```http
GET /api/mobile/patients/:patientId/reports/health
```

Query:

```txt
?from=2026-06-01&to=2026-06-14
```

---

## Export PDF report

Later/premium:

```http
POST /api/mobile/patients/:patientId/reports/export-pdf
```

For MVP:

```txt
Return 403 or coming_soon.
```

---

# 12. Alert APIs

## Get alerts

```http
GET /api/mobile/alerts
```

Query:

```txt
?patientId=<patient_id>
?status=pending
```

---

## Mark alert as read

```http
PATCH /api/mobile/alerts/:alertId/read
```

---

## Dismiss alert

```http
PATCH /api/mobile/alerts/:alertId/dismiss
```

---

# 13. Device Token APIs

## Register device token

```http
POST /api/mobile/device-tokens
```

Body:

```json
{
  "fcmToken": "firebase-token",
  "deviceId": "device-123",
  "platform": "android",
  "appVersion": "1.0.0"
}
```

---

## Remove/deactivate device token

```http
DELETE /api/mobile/device-tokens/:deviceTokenId
```

Or simpler:

```http
POST /api/mobile/device-tokens/deactivate
```

Body:

```json
{
  "fcmToken": "firebase-token"
}
```

---

# 14. Offline Sync APIs

## Pull latest sync data

```http
GET /api/mobile/sync/pull
```

Query:

```txt
?since=2026-06-14T00:00:00+05:30
```

Returns:

```json
{
  "serverTime": "2026-06-14T12:00:00+05:30",
  "patients": [],
  "medicines": [],
  "scheduleTimes": [],
  "scheduleDays": [],
  "doseLogs": [],
  "healthLogs": [],
  "prescriptions": [],
  "alerts": []
}
```

---

## Push offline events

```http
POST /api/mobile/sync/push
```

Body:

```json
{
  "deviceId": "device-123",
  "events": [
    {
      "clientEventId": "event-001",
      "entityType": "dose_log",
      "entityId": "dose-log-id",
      "action": "mark_taken",
      "payload": {
        "actionAt": "2026-06-14T08:05:00+05:30"
      }
    },
    {
      "clientEventId": "event-002",
      "entityType": "health_log",
      "action": "create",
      "payload": {
        "patientId": "patient-id",
        "logType": "bp",
        "systolic": 120,
        "diastolic": 80,
        "loggedAt": "2026-06-14T09:00:00+05:30"
      }
    }
  ]
}
```

Response:

```json
{
  "processed": [
    {
      "clientEventId": "event-001",
      "status": "success"
    }
  ],
  "failed": []
}
```

Conflict rule:

```txt
Last update wins.
```

But API should store:

* `updated_by`
* `updated_at`
* `source_device_id`

---

# 15. Support & Feedback APIs

## Create support ticket

```http
POST /api/mobile/support-tickets
```

Body:

```json
{
  "subject": "Reminder not ringing",
  "message": "My father's 8 AM reminder did not come today."
}
```

---

## Get my support tickets

```http
GET /api/mobile/support-tickets
```

---

## Get support ticket details

```http
GET /api/mobile/support-tickets/:ticketId
```

---

# 16. Data Request APIs

## Create data export request

```http
POST /api/mobile/data-requests/export
```

Body:

```json
{
  "requestNote": "Need my data for backup"
}
```

---

## Create delete account request

```http
POST /api/mobile/data-requests/delete-account
```

Body:

```json
{
  "requestNote": "I want to delete my account"
}
```

---

## Get my data requests

```http
GET /api/mobile/data-requests
```

---

# 17. Admin APIs

Admin APIs should be protected with admin auth.

---

## Admin Dashboard

```http
GET /api/admin/dashboard/summary
```

Returns:

```json
{
  "totalUsers": 120,
  "totalPatients": 200,
  "activeMedicines": 800,
  "missedDosesToday": 25,
  "openSupportTickets": 4,
  "pendingDataRequests": 2
}
```

---

## Admin Users

```http
GET /api/admin/users
```

Query:

```txt
?search=mobile/name
?page=1&limit=20
```

```http
GET /api/admin/users/:profileId
```

```http
PATCH /api/admin/users/:profileId/status
```

Body:

```json
{
  "status": "disabled"
}
```

---

## Admin Patient Profiles

```http
GET /api/admin/patients
```

```http
GET /api/admin/patients/:patientId
```

---

## Admin Medicines Overview

```http
GET /api/admin/medicines
```

Query:

```txt
?search=metformin
?status=active
?expiry=soon
?stock=low
```

```http
GET /api/admin/medicines/:medicineId
```

Admin should mostly view, not edit medical data.

---

## Admin Reports Overview

```http
GET /api/admin/reports/usage
```

Possible metrics:

* Daily active users
* Medicines added
* Dose logs created
* Missed dose count
* Health logs count

---

## Admin Support Tickets

```http
GET /api/admin/support-tickets
```

```http
GET /api/admin/support-tickets/:ticketId
```

```http
PATCH /api/admin/support-tickets/:ticketId/status
```

Body:

```json
{
  "status": "resolved",
  "adminNote": "User advised to check battery optimization settings."
}
```

---

## Admin Data Requests

```http
GET /api/admin/data-requests
```

```http
GET /api/admin/data-requests/:requestId
```

```http
PATCH /api/admin/data-requests/:requestId/status
```

Body:

```json
{
  "status": "completed",
  "adminNote": "Data export sent to user."
}
```

---

## Admin App Settings

```http
GET /api/admin/app-settings
```

```http
PATCH /api/admin/app-settings/:settingKey
```

Example body:

```json
{
  "settingValue": {
    "enabled": true,
    "message": "App is under maintenance. Please try later."
  },
  "isPublic": true
}
```

Settings keys:

```txt
terms_conditions
privacy_policy
support_contact
safety_disclaimer
maintenance_mode
force_update
minimum_android_version
minimum_ios_version
```

---

# 18. Cron / Background APIs

These can be called by Vercel Cron, Supabase scheduled jobs, or a backend scheduler.

## Generate upcoming dose logs

```http
POST /api/cron/doses/generate-upcoming
```

Runs daily.

Logic:

```txt
Generate dose logs for today + next 7 days.
```

---

## Mark missed doses

```http
POST /api/cron/doses/mark-missed
```

Runs every 10–15 minutes.

Logic:

```txt
Find pending doses where scheduled_at + 30 minutes < now.
Mark missed.
Create missed dose alert.
Send family push if enabled.
```

---

## Send scheduled alerts

```http
POST /api/cron/alerts/send
```

Runs every 10–15 minutes.

---

## Generate expiry alerts

```http
POST /api/cron/alerts/expiry
```

Runs daily.

Logic:

```txt
Find medicines expiring in 30 days, 7 days, or today.
Create alerts.
Send push.
```

---

## Generate low-stock/refill alerts

```http
POST /api/cron/alerts/refill
```

Runs daily.

Logic:

```txt
Check quantity threshold and estimated days remaining.
Create low-stock/refill alerts.
Send push.
```

---

# 19. Recommended API Priority

## Phase 1 — Auth + Patient

Build first:

```txt
POST /api/mobile/auth/sync-profile
GET /api/mobile/profile/me
PATCH /api/mobile/profile/me
GET /api/mobile/patients
POST /api/mobile/patients
GET /api/mobile/patients/:patientId
PATCH /api/mobile/patients/:patientId
PATCH /api/mobile/patients/:patientId/archive
```

---

## Phase 2 — Medicine + Schedule

```txt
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

---

## Phase 3 — Doses + Reminder Actions

```txt
GET /api/mobile/doses/today
GET /api/mobile/patients/:patientId/dose-logs
PATCH /api/mobile/doses/:doseLogId/taken
PATCH /api/mobile/doses/:doseLogId/skipped
PATCH /api/mobile/doses/:doseLogId/snooze
POST /api/mobile/doses/generate-upcoming
```

---

## Phase 4 — Family Sharing

```txt
GET /api/mobile/patients/:patientId/family-members
POST /api/mobile/patients/:patientId/family-members
PATCH /api/mobile/patients/:patientId/family-members/:memberId/remove
POST /api/mobile/family/accept-invites
PATCH /api/mobile/patients/:patientId/family-alerts
```

---

## Phase 5 — Health Logs + Reports

```txt
GET /api/mobile/patients/:patientId/health-logs
POST /api/mobile/patients/:patientId/health-logs
PATCH /api/mobile/health-logs/:logId
DELETE /api/mobile/health-logs/:logId

GET /api/mobile/patients/:patientId/reports/summary
GET /api/mobile/patients/:patientId/reports/medicine-adherence
GET /api/mobile/patients/:patientId/reports/health
```

---

## Phase 6 — Prescription + Storage

```txt
GET /api/mobile/patients/:patientId/prescriptions
POST /api/mobile/prescriptions/upload-url
POST /api/mobile/patients/:patientId/prescriptions
DELETE /api/mobile/prescriptions/:prescriptionId
```

---

## Phase 7 — Notifications + Sync

```txt
POST /api/mobile/device-tokens
POST /api/mobile/device-tokens/deactivate
GET /api/mobile/alerts
PATCH /api/mobile/alerts/:alertId/read
PATCH /api/mobile/alerts/:alertId/dismiss

GET /api/mobile/sync/pull
POST /api/mobile/sync/push
```

---

## Phase 8 — Admin

```txt
GET /api/admin/dashboard/summary
GET /api/admin/users
GET /api/admin/users/:profileId
GET /api/admin/patients
GET /api/admin/patients/:patientId
GET /api/admin/medicines
GET /api/admin/support-tickets
PATCH /api/admin/support-tickets/:ticketId/status
GET /api/admin/data-requests
PATCH /api/admin/data-requests/:requestId/status
GET /api/admin/app-settings
PATCH /api/admin/app-settings/:settingKey
```

---

# 20. MVP API Summary

The absolute minimum APIs needed for the first working MVP loop are:

```txt
POST /api/mobile/auth/sync-profile
GET /api/mobile/patients
POST /api/mobile/patients

GET /api/mobile/patients/:patientId/medicines
POST /api/mobile/patients/:patientId/medicines

GET /api/mobile/doses/today
PATCH /api/mobile/doses/:doseLogId/taken
PATCH /api/mobile/doses/:doseLogId/skipped
PATCH /api/mobile/doses/:doseLogId/snooze

GET /api/mobile/patients/:patientId/health-logs
POST /api/mobile/patients/:patientId/health-logs

POST /api/mobile/device-tokens
GET /api/public/app-settings
```

With these APIs, you can build:

```txt
Login
→ Create patient
→ Add medicine
→ Generate reminders
→ Show today’s doses
→ Mark taken/skipped/snooze
→ Add health logs
→ Basic app settings
```

Next step: **Step 5 — Development Roadmap**.
