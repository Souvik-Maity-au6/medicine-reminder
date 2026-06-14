## Step 2: User Flow Screens

**App:** Medicine Reminder + Family Health Log

We will divide this into:

1. Mobile app user flows
2. Main screen list
3. Admin panel flows
4. MVP navigation structure

---

# 1. Mobile App Main Navigation

## Bottom Tabs

MVP bottom tabs:

```text
Home / Medicines / Family / Reports / Menu
```

### Tab purpose

| Tab       | Purpose                                             |
| --------- | --------------------------------------------------- |
| Home      | Today’s medicines, pending doses, missed doses      |
| Medicines | All medicines, add medicine, expiry scanner, stock  |
| Family    | Self + family patient profiles, family access       |
| Reports   | Patient-wise medicine and health reports            |
| Menu      | Settings, language, prescriptions, support, account |

---

# 2. Auth & Onboarding Flow

## Flow

```text
Splash
  ↓
App Init Check
  ↓
Login / Continue with Mobile Number
  ↓
OTP Verification
  ↓
Create Basic Profile
  ↓
Safety Disclaimer
  ↓
Home
```

## Screens

### 1. Splash Screen

Purpose:

* Show app logo
* Initialize auth
* Check internet
* Load saved session
* Load local database

---

### 2. Login Screen

Fields:

* Mobile number
* Continue button

No role selection.

---

### 3. OTP Verification Screen

Fields:

* OTP input
* Resend OTP
* Change mobile number

---

### 4. Create Profile Screen

Fields:

* Full name
* Date of birth, optional
* Gender, optional
* Email, optional

---

### 5. Safety Disclaimer Screen

Show:

> This app is only for medicine reminders and health logging. It does not provide medical advice, diagnosis, or treatment. Always follow your doctor’s prescription and consult a qualified medical professional for health decisions.

Action:

* Accept & Continue

---

# 3. First-Time User Flow

After onboarding, user should not see an empty app.

## First-time home state

```text
Home
  ↓
No medicines added yet
  ↓
Primary CTA: Add Medicine
Secondary CTA: Add Family Member
```

Recommended first-time message:

> Start by adding your first medicine reminder for yourself or a family member.

Actions:

* Add Medicine
* Add Patient / Family Member

---

# 4. Patient Profile Flow

## Flow

```text
Family Tab
  ↓
Patient Profiles List
  ↓
Add Patient Profile
  ↓
Enter Details
  ↓
Emergency Contact
  ↓
Save Profile
```

## Screens

### 1. Family Tab / Patient List

Shows:

* Self profile
* Family patient profiles
* Family alert status
* Number of active medicines
* Add Patient button

Example:

```text
Self
2 active medicines

Father
5 active medicines
Family alerts enabled

Mother
3 active medicines
Family alerts disabled
```

---

### 2. Add Patient Profile Screen

Fields:

* Full name
* Relationship: self, father, mother, spouse, child, other
* Mobile number, optional
* Date of birth, optional
* Gender, optional
* Blood group, optional
* Known conditions, optional
* Allergies, optional

---

### 3. Emergency Contact Screen

Fields:

* Contact name
* Relationship
* Mobile number
* Alternate number, optional

This can be part of Add Patient Profile or a separate step.

Recommended for MVP:

> Keep emergency contact inside Add Patient Profile as an optional section.

---

### 4. Patient Profile Details Screen

Shows:

* Basic profile info
* Emergency contact
* Active medicines
* Health logs shortcut
* Reports shortcut
* Prescriptions shortcut
* Family alert toggle
* Archive profile option

---

# 5. Family Sharing Flow

## Flow

```text
Patient Profile Details
  ↓
Manage Family Access
  ↓
Add Family Member by Mobile Number
  ↓
Set Access
  ↓
Invite / Save
```

## Screens

### 1. Manage Family Access Screen

Shows:

* Existing family members
* Their mobile number
* Access type
* Add family member button

---

### 2. Add Family Member Screen

Fields:

* Mobile number
* Name, optional
* Relationship, optional

MVP access:

* Can view
* Can receive alerts
* Can mark taken/skipped

No medicine edit permission in MVP.

---

# 6. Medicine Add Flow

## Flow

```text
Medicines Tab / Home CTA
  ↓
Select Patient
  ↓
Medicine Basic Details
  ↓
Schedule Setup
  ↓
Stock & Expiry
  ↓
Safety Confirmation
  ↓
Save Medicine
```

## Screens

### 1. Select Patient Screen

Shown if user has multiple patient profiles.

If only one profile exists, skip this screen.

---

### 2. Medicine Basic Details Screen

Fields:

* Medicine name
* Medicine type

  * Tablet
  * Capsule
  * Syrup
  * Injection
  * Drops
  * Other
* Strength

  * Example: 500mg
* Dosage instruction

  * Example: 1 tablet
* Food instruction

  * Before food
  * After food
  * With food
  * No instruction
* Notes, optional

---

### 3. Schedule Setup Screen

Fields:

* Duration type:

  * Ongoing
  * Fixed course
* Start date
* Number of days, for fixed course
* End date, optional/manual
* Repeat days:

  * Daily
  * Custom days
* Reminder times:

  * Add time
  * Multiple times allowed

Example:

```text
Duration: Fixed course
Start date: 14 Jun 2026
Number of days: 5
Repeat: Daily
Times: 8:00 AM, 8:00 PM
```

---

### 4. Stock & Expiry Screen

Fields:

* Quantity available
* Low-stock threshold
* Expiry date
* Scan expiry using OCR button

Actions:

* Scan expiry
* Manual expiry entry
* Confirm expiry

---

### 5. Medicine Safety Confirmation Screen

Show disclaimer:

> Please confirm this medicine schedule matches your doctor’s prescription. This app does not provide medical advice.

Action:

* Confirm & Save

---

# 7. Expiry OCR Flow

## Flow

```text
Scan Expiry
  ↓
Camera Opens
  ↓
OCR Detects Text
  ↓
Detected Expiry Preview
  ↓
User Confirms / Edits
  ↓
Save Expiry Date
```

## Screens

### 1. Expiry Scanner Screen

Camera screen with:

* Instruction: “Place the expiry date inside the frame”
* Flash toggle
* Capture button
* Manual entry fallback

---

### 2. OCR Result Confirmation Screen

Shows:

```text
Detected expiry: 08/2026
```

Actions:

* Confirm
* Edit manually
* Retake photo

Important: Never save OCR result without user confirmation.

---

# 8. Today’s Medicine Flow

## Home Screen

Home should show today’s medicine schedule first.

Sections:

1. Patient selector
2. Today’s progress
3. Pending medicines
4. Taken medicines
5. Missed medicines
6. Low-stock/expiry alerts

Example:

```text
Father
Today: 3 of 5 doses taken

Pending
8:00 PM - Telma 40 - 1 tablet after food

Missed
8:00 AM - Metformin 500mg

Alerts
Dolo 650 expires in 7 days
```

---

## Dose Action Flow

```text
Home
  ↓
Medicine Reminder Card
  ↓
Taken / Skip / Snooze
  ↓
Update Local DB
  ↓
Sync to Server
  ↓
Update Family Members
```

## Dose Card Actions

Each reminder card should have:

* Taken
* Skip
* Snooze

Snooze options:

* 10 minutes
* 15 minutes
* 30 minutes

---

# 9. Missed Dose Flow

## Logic

If dose is not marked taken/skipped within 30 minutes:

```text
Reminder Time + 30 minutes
  ↓
Mark as missed
  ↓
If family alerts enabled
  ↓
Send Firebase push to family members
```

## Family alert example

```text
Father missed Metformin 500mg at 8:00 AM.
```

## After missed dose

User/family can still mark:

* Taken late
* Skip

For MVP, this can be stored as:

* Taken with actual time
* Original dose status updated from missed to taken_late

---

# 10. Medicines Tab Flow

## Medicines List Screen

Shows all medicines for selected patient.

Filters:

* Active
* Inactive
* Expiring soon
* Low stock

Medicine card shows:

* Name
* Dosage
* Schedule summary
* Quantity left
* Expiry date
* Active/inactive status

Actions:

* Add medicine
* Scan expiry
* Edit medicine
* Pause medicine
* Archive medicine

---

## Medicine Details Screen

Shows:

* Basic medicine info
* Schedule
* Stock
* Expiry
* Recent dose history
* Edit button
* Pause/resume button
* Archive button

---

# 11. Health Log Flow

Health logs are per patient.

Access points:

* Patient profile details
* Reports tab
* Menu shortcut, optional

## Flow

```text
Select Patient
  ↓
Health Logs
  ↓
Add Log
  ↓
Choose Log Type
  ↓
Enter Details
  ↓
Save
```

## Screens

### 1. Health Logs Screen

Shows:

* Symptoms
* BP
* Sugar
* Fever
* Date filter
* Add Log button

---

### 2. Add Health Log Type Screen

Options:

* Symptom
* BP
* Sugar
* Fever

---

### 3. Add Symptom Log Screen

Fields:

* Symptom name
* Severity: mild, moderate, severe
* Date/time
* Notes

---

### 4. Add BP Log Screen

Fields:

* Systolic
* Diastolic
* Pulse, optional
* Date/time
* Notes

---

### 5. Add Sugar Log Screen

Fields:

* Sugar value
* Type:

  * Fasting
  * PP
  * Random
* Date/time
* Notes

---

### 6. Add Fever Log Screen

Fields:

* Temperature
* Unit: Celsius/Fahrenheit
* Date/time
* Notes

---

# 12. Prescription Upload Flow

## Flow

```text
Menu / Patient Profile
  ↓
Prescriptions
  ↓
Upload Prescription
  ↓
Select Patient
  ↓
Add Details
  ↓
Upload Photo
  ↓
Save
```

## Screens

### 1. Prescriptions List Screen

Shows:

* Prescription image preview
* Patient name
* Doctor name, optional
* Visit date
* Notes

---

### 2. Upload Prescription Screen

Fields:

* Patient
* Doctor name, optional
* Visit date, optional
* Notes, optional
* Upload/take photo

---

# 13. Reports Flow

## Reports Tab

Flow:

```text
Reports Tab
  ↓
Select Patient
  ↓
Select Date Range
  ↓
View Report
```

## Reports Screen Sections

### 1. Medicine Adherence

Shows:

* Total doses
* Taken
* Missed
* Skipped
* Taken late
* Medicine-wise summary

---

### 2. Health Logs Summary

Shows:

* Symptoms timeline
* BP logs
* Sugar logs
* Fever logs

---

### 3. Export PDF

In MVP:

* Show disabled/premium label

Example:

```text
Export PDF
Coming soon / Premium feature
```

---

# 14. Menu Flow

## Menu Screen

Items:

* My Profile
* Prescriptions
* Language
* Notifications
* Support / Feedback
* Privacy Policy
* Terms & Conditions
* Safety Disclaimer
* Data Export Request
* Delete Account Request
* Logout

---

# 15. Settings Flow

## Language Settings

Options:

* English
* Bengali

---

## Notification Settings

Patient-wise settings:

* Medicine reminders on/off
* Family alerts on/off
* Expiry alerts on/off
* Low-stock alerts on/off

---

## Data Request Flow

Options:

* Request data export
* Request account deletion

Both create admin requests.

---

# 16. Offline Sync Flow

## Offline supported actions

When offline, user can:

* View today’s medicines
* Receive local reminders
* Mark taken/skipped
* Snooze
* Add health logs

## Sync queue flow

```text
Offline Action
  ↓
Save to SQLite
  ↓
Add to Sync Queue
  ↓
Internet Available
  ↓
Sync to API
  ↓
Update Server
  ↓
Mark Queue Item Synced
```

## Sync conflict rule

```text
Last update wins
```

But store:

* Updated by
* Updated at
* Device ID/source

---

# 17. Admin Panel User Flows

## Admin Navigation

Recommended sidebar:

```text
Dashboard
Users
Patient Profiles
Medicines
Reports
Feedback / Support
Data Requests
App Settings
```

---

## Admin Login Flow

```text
Admin Login
  ↓
Dashboard
```

Use Supabase Auth or admin auth depending on your setup.

---

## Admin Dashboard

Show:

* Total users
* Total patient profiles
* Active medicines
* Missed dose count
* Feedback count
* Delete/export requests
* App version status

---

## Users Module

Admin can view:

* User name
* Mobile number
* Created date
* Patient profiles count
* Status

Actions:

* View details
* Disable user, optional later

---

## Patient Profiles Module

Admin can view:

* Patient name
* Owner user
* Family members count
* Active medicines count
* Created date
* Archived status

---

## Medicines Overview

Admin can view:

* Medicine name
* Patient
* Owner
* Schedule count
* Expiry status
* Low-stock status

This is mostly for support/debugging, not medical advice.

---

## Feedback / Support

Users can submit feedback/issues.

Admin can:

* View feedback
* Mark as open/in progress/resolved
* Add internal note

---

## Data Requests

Admin can manage:

* Data export requests
* Delete account requests

Statuses:

* Pending
* Processing
* Completed
* Rejected

---

## App Settings

Admin can manage:

* Terms
* Privacy policy
* Support contact
* Safety disclaimer
* Maintenance mode
* Force update
* Minimum Android version
* Minimum iOS version, later

---

# 18. MVP Screen List

## Auth Screens

1. Splash
2. Login
3. OTP Verification
4. Create Profile
5. Safety Disclaimer

## Main Screens

6. Home
7. Medicines
8. Family
9. Reports
10. Menu

## Patient Screens

11. Add Patient Profile
12. Patient Profile Details
13. Manage Family Access
14. Add Family Member

## Medicine Screens

15. Select Patient
16. Add Medicine Basic Details
17. Schedule Setup
18. Stock & Expiry
19. Expiry Scanner
20. OCR Result Confirmation
21. Medicine Safety Confirmation
22. Medicine Details
23. Edit Medicine

## Reminder Screens / Components

24. Dose Action Bottom Sheet
25. Snooze Bottom Sheet
26. Missed Dose Details

## Health Log Screens

27. Health Logs
28. Add Health Log Type
29. Add Symptom Log
30. Add BP Log
31. Add Sugar Log
32. Add Fever Log

## Prescription Screens

33. Prescriptions List
34. Upload Prescription

## Report Screens

35. Report Filter
36. Patient Report Details

## Settings/Menu Screens

37. My Profile
38. Language Settings
39. Notification Settings
40. Support / Feedback
41. Privacy Policy
42. Terms & Conditions
43. Data Export Request
44. Delete Account Request

---

# 19. Recommended MVP Navigation Structure

```text
RootStack
 ├── Splash
 ├── AuthStack
 │    ├── Login
 │    ├── OTPVerification
 │    ├── CreateProfile
 │    └── SafetyDisclaimer
 │
 └── MainTabs
      ├── HomeStack
      │    ├── Home
      │    ├── DoseDetails
      │    └── AddHealthLog
      │
      ├── MedicinesStack
      │    ├── MedicinesList
      │    ├── AddMedicine
      │    ├── MedicineDetails
      │    ├── EditMedicine
      │    ├── ExpiryScanner
      │    └── OCRResultConfirmation
      │
      ├── FamilyStack
      │    ├── PatientProfiles
      │    ├── AddPatientProfile
      │    ├── PatientProfileDetails
      │    ├── ManageFamilyAccess
      │    └── AddFamilyMember
      │
      ├── ReportsStack
      │    ├── ReportsHome
      │    ├── ReportFilter
      │    ├── PatientReportDetails
      │    └── HealthLogs
      │
      └── MenuStack
           ├── Menu
           ├── MyProfile
           ├── Prescriptions
           ├── UploadPrescription
           ├── LanguageSettings
           ├── NotificationSettings
           ├── SupportFeedback
           ├── PrivacyPolicy
           ├── TermsConditions
           ├── DataExportRequest
           └── DeleteAccountRequest
```

---

# 20. Main Daily User Journey

The most important MVP flow is:

```text
User logs in
  ↓
Creates self/family patient profile
  ↓
Adds medicine schedule
  ↓
Receives reminder
  ↓
Marks medicine as taken/skipped/snooze
  ↓
If missed after 30 minutes, family gets alert
  ↓
User logs symptoms/BP/sugar/fever
  ↓
Views patient report
```

This is the heart of the product.