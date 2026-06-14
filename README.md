## Step 1: Final MVP Feature List

**App:** Medicine Reminder + Family Health Log
**MVP positioning:** A simple family medicine safety app for elderly parents, chronic patients, and households.

---

# 1. Product Positioning

The app should be positioned as:

> **A family medicine reminder and health log app that helps users track medicines, expiry dates, missed doses, symptoms, and basic health records for themselves and their family members.**

Main value:

* Avoid missed medicines
* Help family members monitor elderly parents
* Track medicine expiry and low stock
* Keep basic health logs for doctor visits
* Work offline for daily medicine reminders

---

# 2. Target Users

## Primary users

1. **Family members managing elderly parents**

   * Example: son/daughter managing father’s BP and sugar medicines.

2. **General family medicine tracker**

   * One account can manage self, parents, spouse, and children.

## Secondary users

3. **Chronic patients**

   * Diabetes, BP, thyroid, heart patients.

4. **Caregivers**

   * Later, caregiver role can be improved, but MVP supports basic family member access.

---

# 3. User Account Model

## Account structure

One user account can have:

* Self profile
* Multiple family patient profiles

Example:

```text
Souvik's Account
 ├── Self
 ├── Father
 ├── Mother
 └── Child
```

## Login

MVP login should be:

* Mobile number login
* Firebase OTP authentication
* No role selection during login

After login, user can:

* Add self medicine
* Add family patient profile
* Manage medicines for family members

---

# 4. Family Sharing Features

## Family profile creation

MVP supports:

* Manual family profile creation
* Optional mobile number linking

Example:

A son creates a patient profile for his father. Later, if the father installs the app and logs in with the same mobile number, the app can link him to the existing patient profile.

## Roles

MVP roles:

### Owner

The person who created/manages the patient profile.

Owner can:

* Add/edit medicines
* Delete/archive patient profile
* Manage family access
* View reports
* Upload prescriptions
* Enable/disable alerts

### Family Member

Family member can:

* View medicines
* View health logs
* View reports
* View prescriptions
* Receive missed-dose alerts
* Mark medicine as taken/skipped

Family member **cannot** edit medicine schedules in MVP.

---

# 5. Medicine Management Features

## Add medicine

MVP medicine entry methods:

1. Manual entry
2. Expiry OCR scanner

Barcode scanning and prescription OCR are not core MVP features.

## Medicine fields

Each medicine should have:

* Patient profile
* Medicine name
* Medicine type: tablet, capsule, syrup, injection, drops, other
* Strength: example, 500mg, 10mg, 5ml
* Dosage instruction
* Before food / after food / with food / no instruction
* Start date
* Duration type:

  * Ongoing
  * Fixed course
* Number of days, for fixed course
* End date, calculated or manually selected
* Quantity available
* Low-stock threshold
* Expiry date
* Notes
* Active/inactive status

## Duration rules

The app should support:

### Ongoing medicine

Example:

> BP tablet daily, no end date.

### Fixed course medicine

Example:

> Antibiotic for 5 days.

For fixed course, user can enter:

* Number of days
  or
* End date

---

# 6. Medicine Schedule Features

MVP schedule types:

1. Multiple fixed times per day

   * Example: 8 AM, 2 PM, 9 PM

2. Weekly/custom days

   * Example: Monday, Wednesday, Friday

3. Daily recurring schedule

   * Example: every day at 9 AM

Not required in MVP:

* Every X hours
* Complex cycle schedules
* Doctor-prescription-based auto scheduling

---

# 7. Reminder Features

## Patient reminder

Medicine reminders should use **local notifications**, so they work even without internet.

Reminder actions:

* Mark as taken
* Mark as skipped
* Snooze

## Snooze

MVP can use fixed snooze options:

* 10 minutes
* 15 minutes
* 30 minutes

## Missed dose logic

If a medicine is not marked as taken/skipped within **30 minutes**, it becomes missed.

Then:

* Patient sees missed status
* Family members receive push alert, if family alerts are enabled for that patient

Example alert:

> Father missed Metformin 500mg at 8:00 AM.

---

# 8. Family Alert Features

Family alerts are enabled **per patient profile**.

Example:

```text
Patient: Father
Family Alerts: Enabled
Family Members: Son, Daughter
```

If Father misses medicine:

* Son gets alert
* Daughter gets alert

MVP alert types:

* Missed dose alert
* Expiry alert
* Low-stock/refill alert

---

# 9. Stock and Refill Features

MVP should support basic stock tracking.

## Quantity tracking

User can enter:

* Current quantity
* Low-stock threshold

Example:

```text
Medicine: Telma 40
Quantity: 8 tablets left
Low-stock alert: 5 tablets
```

## Refill reminder

Refill reminders should use:

1. Low quantity threshold
2. Estimated days remaining

Example:

If medicine is taken 2 times daily and 6 tablets are left:

> Estimated stock left: 3 days.

Alert example:

> Telma 40 may run out in 3 days. Please refill soon.

---

# 10. Expiry Tracking Features

MVP expiry tracking:

* One expiry date per medicine
* Manual expiry entry
* OCR scan for expiry date
* User must confirm scanned result

Important UX:

> Detected expiry: 08/2026. Please confirm before saving.

Expiry alerts:

* 30 days before expiry
* 7 days before expiry
* On expiry day

Alert example:

> Dolo 650 expires in 7 days. Please check before using.

---

# 11. OCR Scanner Features

MVP OCR scanner should focus mainly on:

* Expiry date detection

Not required for MVP:

* Full medicine name detection
* Prescription reading
* Automatic dosage detection

Reason:

OCR from Indian medicine strips may be inaccurate due to glare, small text, curved packaging, and different formats.

So the MVP should always use:

> Scan → Detect → User confirms → Save

---

# 12. Health Log Features

Health logs are per patient profile.

MVP health log types:

1. Symptoms
2. BP
3. Sugar
4. Fever

## Symptom log

Fields:

* Symptom name
* Severity: mild, moderate, severe
* Date/time
* Notes

Example:

> Headache, moderate, since morning.

## BP log

Fields:

* Systolic
* Diastolic
* Pulse, optional
* Date/time
* Notes

## Sugar log

Fields:

* Sugar value
* Type:

  * Fasting
  * PP
  * Random
* Date/time
* Notes

## Fever log

Fields:

* Temperature
* Unit: Celsius/Fahrenheit
* Date/time
* Notes

---

# 13. Prescription Upload Features

MVP supports:

* Upload prescription photo
* Link prescription to patient profile
* Add optional doctor name
* Add optional visit date
* Add optional notes

Not required in MVP:

* Prescription OCR
* Automatic medicine creation from prescription
* Doctor verification

---

# 14. Reports Features

Reports are per patient profile.

MVP report types:

## Medicine adherence report

Shows:

* Taken doses
* Missed doses
* Skipped doses
* Date range filter
* Medicine-wise summary

## Health log report

Shows:

* Symptoms timeline
* BP logs
* Sugar logs
* Fever logs
* Notes

## PDF export

Not in free MVP.

PDF export is planned as:

* Premium feature later
  or
* V1.1 feature

---

# 15. Offline-first Features

The app should work offline for daily usage.

Offline MVP should support:

* View today’s medicines
* Receive local reminders
* Mark taken/skipped
* Snooze reminders
* Add health logs offline

When internet returns:

* Sync dose logs
* Sync health logs
* Sync reminder status
* Sync family alert status if needed

## Conflict rule

Use:

> Last update wins.

But store audit info:

* Who updated
* When updated
* Device/source

Example:

If two family members mark the same dose differently, the latest update is accepted.

---

# 16. Notification Features

MVP notification system:

## Local notifications

Used for:

* Patient medicine reminders
* Snooze reminders

## Firebase push notifications

Used for:

* Family missed-dose alerts
* Expiry alerts
* Low-stock/refill alerts

---

# 17. Emergency Contact Feature

Each patient profile can have emergency contact details.

Fields:

* Contact name
* Relationship
* Mobile number
* Optional alternate number

This is useful for elderly family care.

---

# 18. Language Support

MVP should support:

* English
* Bengali

Use i18n from the beginning.

Recommended default:

* English default
* Bengali selectable from settings

---

# 19. Admin Panel MVP Features

Admin panel should be basic, not heavy.

## Admin modules

1. Users
2. Patient profiles
3. Medicines overview
4. Reports overview
5. Feedback/support
6. App settings

## App settings controlled by admin

* Terms and conditions
* Privacy policy
* Support contact
* Maintenance mode
* Force update
* Minimum app version

## Delete account request

Users can request account deletion.

Admin can:

* View delete request
* Process request
* Mark as completed

---

# 20. Data Privacy Features

Because this app handles health-related data, MVP should include:

* Privacy policy
* Terms and conditions
* Delete account request
* Data export request
* Safety disclaimer
* Family access consent/confirmation

## Soft delete

Patient profiles should not be permanently deleted immediately.

Use:

* Archive
* Soft delete

This avoids accidental loss of medicine and health history.

---

# 21. Safety Disclaimer

Show disclaimer in two places:

1. During onboarding
2. On medicine add/edit screen

Suggested text:

> This app is only for medicine reminders and health logging. It does not provide medical advice, diagnosis, or treatment. Always follow your doctor’s prescription and consult a qualified medical professional for health decisions.

---

# 22. Monetization Plan

## MVP

Fully free.

Goal:

* Validate daily usage
* Validate family sharing
* Build trust
* Collect feedback

## Premium later

Possible premium features:

* More family members
* More patient profiles
* PDF reports
* Advanced reports
* Cloud history backup
* Advanced alerts
* Priority support

## Pharmacy/refill partnership

Not part of MVP.

MVP only includes:

* Basic refill reminder

Later:

* Pharmacy affiliate links
* Refill ordering
* Coupons
* Partner pharmacies

---

# 23. Out of Scope for MVP

These should not be built in the first MVP:

* Doctor login
* Pharmacy ordering
* Prescription OCR
* Auto medicine detection from prescription
* Full batch-wise stock tracking
* Complex caregiver permission system
* Every-X-hours advanced schedule
* Medical advice or dosage suggestions
* AI diagnosis
* WhatsApp/SMS alerts
* Insurance integrations

---

# 24. Final MVP Module List

## Mobile app modules

1. Auth
2. Onboarding
3. Patient profiles
4. Family sharing
5. Medicine management
6. Medicine schedule
7. Local reminders
8. Dose logs
9. Family alerts
10. Expiry scanner
11. Stock/refill reminders
12. Health logs
13. Prescription uploads
14. Reports
15. Emergency contact
16. Settings
17. Language selection
18. Delete/export data request

## Admin modules

1. Admin login
2. Dashboard
3. Users
4. Patient profiles
5. Medicines overview
6. Reports overview
7. Feedback/support
8. Delete/export requests
9. App settings
10. Force update/maintenance settings

---

## Final MVP Summary

The MVP should focus on one strong daily-use loop:

> Add patient → Add medicine → Get reminder → Mark taken/skipped/snooze → Family gets alert if missed → Track health logs → View report.

This is the heart of the product.
