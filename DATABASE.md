## Step 3: Database Schema

**App:** Medicine Reminder + Family Health Log
**Database:** Supabase Postgres
**Auth:** Firebase OTP, verified by API bridge
**Mobile access:** Mobile should not directly write to Supabase. Mobile → Vercel API Bridge → Supabase.

---

# 1. Schema Design Approach

We will design the database for:

1. One user account managing multiple patient profiles
2. Family sharing with simple permissions
3. Medicine schedules and recurring reminders
4. Offline-first dose logging
5. Expiry and low-stock alerts
6. Health logs
7. Prescription uploads
8. Reports
9. Admin panel
10. Data export/delete requests

---

# 2. Core Tables List

## User & Family

1. `profiles`
2. `patient_profiles`
3. `patient_family_members`
4. `emergency_contacts`

## Medicines & Reminders

5. `medicines`
6. `medicine_schedule_times`
7. `medicine_schedule_days`
8. `medicine_dose_logs`
9. `medicine_stock_logs`

## Alerts & Notifications

10. `alerts`
11. `device_tokens`
12. `notification_logs`

## Health Logs

13. `health_logs`

## Prescriptions

14. `prescriptions`

## Support, Feedback & Requests

15. `support_tickets`
16. `data_requests`

## App/Admin

17. `admin_users`
18. `app_settings`
19. `admin_audit_logs`
20. `sync_events`

---

# 3. Enum Types

```sql
create type public.profile_status as enum (
  'active',
  'disabled',
  'deleted'
);

create type public.patient_status as enum (
  'active',
  'archived'
);

create type public.family_member_role as enum (
  'owner',
  'member'
);

create type public.family_member_status as enum (
  'active',
  'removed',
  'pending'
);

create type public.medicine_type as enum (
  'tablet',
  'capsule',
  'syrup',
  'injection',
  'drops',
  'cream',
  'other'
);

create type public.food_instruction as enum (
  'before_food',
  'after_food',
  'with_food',
  'no_instruction'
);

create type public.duration_type as enum (
  'ongoing',
  'fixed_course'
);

create type public.repeat_type as enum (
  'daily',
  'custom_days'
);

create type public.medicine_status as enum (
  'active',
  'paused',
  'archived'
);

create type public.dose_status as enum (
  'pending',
  'taken',
  'taken_late',
  'skipped',
  'missed',
  'snoozed'
);

create type public.health_log_type as enum (
  'symptom',
  'bp',
  'sugar',
  'fever'
);

create type public.symptom_severity as enum (
  'mild',
  'moderate',
  'severe'
);

create type public.sugar_log_type as enum (
  'fasting',
  'pp',
  'random'
);

create type public.alert_type as enum (
  'missed_dose',
  'expiry_30_days',
  'expiry_7_days',
  'expired_today',
  'low_stock',
  'refill_due'
);

create type public.alert_status as enum (
  'pending',
  'sent',
  'read',
  'dismissed',
  'failed'
);

create type public.support_ticket_status as enum (
  'open',
  'in_progress',
  'resolved',
  'closed'
);

create type public.data_request_type as enum (
  'export_data',
  'delete_account'
);

create type public.data_request_status as enum (
  'pending',
  'processing',
  'completed',
  'rejected'
);
```

---

# 4. User Profile Tables

## 4.1 `profiles`

Stores actual app users who log in with Firebase OTP.

```sql
create table public.profiles (
  id uuid primary key default gen_random_uuid(),

  firebase_uid text not null unique,
  mobile_number text not null unique,

  full_name text not null,
  email text null,
  date_of_birth date null,
  gender text null,

  preferred_language text not null default 'en',
  status public.profile_status not null default 'active',

  last_login_at timestamptz null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

### Notes

* `firebase_uid` comes from Firebase Auth.
* `mobile_number` helps link invited family members later.
* One profile can manage many patient profiles.

---

# 5. Patient & Family Tables

## 5.1 `patient_profiles`

A patient can be self, father, mother, spouse, child, etc.

```sql
create table public.patient_profiles (
  id uuid primary key default gen_random_uuid(),

  owner_profile_id uuid not null references public.profiles(id) on delete cascade,

  full_name text not null,
  relationship text not null,
  mobile_number text null,

  date_of_birth date null,
  gender text null,
  blood_group text null,

  known_conditions text null,
  allergies text null,

  family_alerts_enabled boolean not null default false,

  linked_profile_id uuid null references public.profiles(id) on delete set null,

  status public.patient_status not null default 'active',

  archived_at timestamptz null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

### Important logic

If father later installs the app with the same mobile number, the backend can link:

```text
patient_profiles.mobile_number = profiles.mobile_number
```

Then set:

```sql
linked_profile_id = profile.id
```

---

## 5.2 `patient_family_members`

Controls family sharing.

```sql
create table public.patient_family_members (
  id uuid primary key default gen_random_uuid(),

  patient_profile_id uuid not null references public.patient_profiles(id) on delete cascade,

  profile_id uuid null references public.profiles(id) on delete cascade,

  invited_mobile_number text null,
  invited_name text null,
  relationship text null,

  role public.family_member_role not null default 'member',
  status public.family_member_status not null default 'pending',

  can_view boolean not null default true,
  can_receive_alerts boolean not null default true,
  can_mark_dose boolean not null default true,
  can_edit_medicine boolean not null default false,

  invited_by_profile_id uuid not null references public.profiles(id) on delete cascade,

  joined_at timestamptz null,
  removed_at timestamptz null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

### MVP permission rule

For MVP:

```text
Owner: can edit medicine
Member: view + alerts + mark taken/skipped
```

---

## 5.3 `emergency_contacts`

Emergency contact per patient.

```sql
create table public.emergency_contacts (
  id uuid primary key default gen_random_uuid(),

  patient_profile_id uuid not null references public.patient_profiles(id) on delete cascade,

  contact_name text not null,
  relationship text not null,
  mobile_number text not null,
  alternate_number text null,

  is_primary boolean not null default true,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

---

# 6. Medicine Tables

## 6.1 `medicines`

Stores main medicine details.

```sql
create table public.medicines (
  id uuid primary key default gen_random_uuid(),

  patient_profile_id uuid not null references public.patient_profiles(id) on delete cascade,
  owner_profile_id uuid not null references public.profiles(id) on delete cascade,

  medicine_name text not null,
  medicine_type public.medicine_type not null default 'tablet',

  strength text null,
  dosage_instruction text not null,

  food_instruction public.food_instruction not null default 'no_instruction',

  duration_type public.duration_type not null default 'ongoing',
  start_date date not null,
  end_date date null,
  number_of_days integer null,

  repeat_type public.repeat_type not null default 'daily',

  quantity_available numeric(10,2) null,
  low_stock_threshold numeric(10,2) null,

  expiry_date date null,
  expiry_source text null default 'manual',
  expiry_confirmed boolean not null default true,

  notes text null,

  status public.medicine_status not null default 'active',

  created_by_profile_id uuid not null references public.profiles(id) on delete cascade,
  updated_by_profile_id uuid null references public.profiles(id) on delete set null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),

  constraint medicines_fixed_course_check
    check (
      duration_type = 'ongoing'
      or end_date is not null
      or number_of_days is not null
    )
);
```

### Examples

Ongoing BP medicine:

```text
duration_type = ongoing
end_date = null
number_of_days = null
```

Antibiotic for 5 days:

```text
duration_type = fixed_course
number_of_days = 5
end_date = calculated
```

---

## 6.2 `medicine_schedule_times`

Stores reminder times.

```sql
create table public.medicine_schedule_times (
  id uuid primary key default gen_random_uuid(),

  medicine_id uuid not null references public.medicines(id) on delete cascade,

  reminder_time time not null,
  dose_label text null,

  dosage_instruction text null,

  is_active boolean not null default true,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

### Example

```text
Medicine: Metformin 500
Times:
- 08:00
- 20:00
```

---

## 6.3 `medicine_schedule_days`

Used only when `repeat_type = custom_days`.

```sql
create table public.medicine_schedule_days (
  id uuid primary key default gen_random_uuid(),

  medicine_id uuid not null references public.medicines(id) on delete cascade,

  day_of_week integer not null,

  created_at timestamptz not null default now(),

  constraint valid_day_of_week check (day_of_week between 0 and 6)
);
```

### Day mapping

```text
0 = Sunday
1 = Monday
2 = Tuesday
3 = Wednesday
4 = Thursday
5 = Friday
6 = Saturday
```

---

# 7. Dose Log Tables

## 7.1 `medicine_dose_logs`

This is one of the most important tables.

It stores each reminder instance and the user action.

```sql
create table public.medicine_dose_logs (
  id uuid primary key default gen_random_uuid(),

  medicine_id uuid not null references public.medicines(id) on delete cascade,
  patient_profile_id uuid not null references public.patient_profiles(id) on delete cascade,

  schedule_time_id uuid null references public.medicine_schedule_times(id) on delete set null,

  dose_date date not null,
  scheduled_time time not null,
  scheduled_at timestamptz not null,

  status public.dose_status not null default 'pending',

  action_at timestamptz null,
  snoozed_until timestamptz null,

  marked_by_profile_id uuid null references public.profiles(id) on delete set null,

  skip_reason text null,

  is_synced boolean not null default true,
  client_event_id text null,

  source_device_id text null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),

  unique (medicine_id, dose_date, scheduled_time)
);
```

### Why this table matters

This table powers:

* Today’s medicine list
* Taken/skipped/missed history
* Family alerts
* Reports
* Offline sync

---

## 7.2 `medicine_stock_logs`

Tracks quantity changes.

```sql
create table public.medicine_stock_logs (
  id uuid primary key default gen_random_uuid(),

  medicine_id uuid not null references public.medicines(id) on delete cascade,
  patient_profile_id uuid not null references public.patient_profiles(id) on delete cascade,

  change_quantity numeric(10,2) not null,
  quantity_after numeric(10,2) null,

  reason text not null,
  note text null,

  related_dose_log_id uuid null references public.medicine_dose_logs(id) on delete set null,

  created_by_profile_id uuid null references public.profiles(id) on delete set null,

  created_at timestamptz not null default now()
);
```

### Example reasons

```text
initial_stock
dose_taken
manual_adjustment
refill_added
```

---

# 8. Alerts & Notifications

## 8.1 `alerts`

Stores alert records before/after sending.

```sql
create table public.alerts (
  id uuid primary key default gen_random_uuid(),

  patient_profile_id uuid not null references public.patient_profiles(id) on delete cascade,
  medicine_id uuid null references public.medicines(id) on delete cascade,
  dose_log_id uuid null references public.medicine_dose_logs(id) on delete cascade,

  alert_type public.alert_type not null,
  title text not null,
  message text not null,

  scheduled_for timestamptz null,
  sent_at timestamptz null,
  read_at timestamptz null,

  status public.alert_status not null default 'pending',

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

---

## 8.2 `device_tokens`

For Firebase push notifications.

```sql
create table public.device_tokens (
  id uuid primary key default gen_random_uuid(),

  profile_id uuid not null references public.profiles(id) on delete cascade,

  fcm_token text not null unique,
  device_id text null,
  platform text not null,

  app_version text null,

  is_active boolean not null default true,

  last_seen_at timestamptz null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

---

## 8.3 `notification_logs`

Tracks push notifications.

```sql
create table public.notification_logs (
  id uuid primary key default gen_random_uuid(),

  profile_id uuid null references public.profiles(id) on delete set null,
  patient_profile_id uuid null references public.patient_profiles(id) on delete cascade,
  alert_id uuid null references public.alerts(id) on delete set null,

  title text not null,
  body text not null,

  notification_type text not null,
  delivery_status text not null default 'pending',

  fcm_message_id text null,
  error_message text null,

  sent_at timestamptz null,
  created_at timestamptz not null default now()
);
```

---

# 9. Health Logs

## 9.1 `health_logs`

Single flexible table for symptom, BP, sugar, fever.

```sql
create table public.health_logs (
  id uuid primary key default gen_random_uuid(),

  patient_profile_id uuid not null references public.patient_profiles(id) on delete cascade,

  log_type public.health_log_type not null,

  log_date date not null,
  log_time time not null,
  logged_at timestamptz not null,

  -- symptom fields
  symptom_name text null,
  symptom_severity public.symptom_severity null,

  -- bp fields
  systolic integer null,
  diastolic integer null,
  pulse integer null,

  -- sugar fields
  sugar_value numeric(10,2) null,
  sugar_log_type public.sugar_log_type null,

  -- fever fields
  temperature numeric(5,2) null,
  temperature_unit text null default 'celsius',

  notes text null,

  created_by_profile_id uuid not null references public.profiles(id) on delete cascade,

  is_synced boolean not null default true,
  client_event_id text null,
  source_device_id text null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

### Why single table?

For MVP, a single table is simpler for:

* Reports
* Timeline view
* Offline sync
* Admin overview

Later, if needed, BP/sugar can be moved into separate tables.

---

# 10. Prescriptions

## 10.1 `prescriptions`

Stores uploaded prescription metadata.

```sql
create table public.prescriptions (
  id uuid primary key default gen_random_uuid(),

  patient_profile_id uuid not null references public.patient_profiles(id) on delete cascade,

  file_url text not null,
  file_path text not null,
  file_mime_type text null,

  doctor_name text null,
  visit_date date null,
  notes text null,

  uploaded_by_profile_id uuid not null references public.profiles(id) on delete cascade,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

### Storage bucket

Recommended bucket:

```text
prescriptions
```

Path format:

```text
patient_profiles/{patient_profile_id}/prescriptions/{file_name}
```

---

# 11. Support, Feedback & Data Requests

## 11.1 `support_tickets`

```sql
create table public.support_tickets (
  id uuid primary key default gen_random_uuid(),

  profile_id uuid not null references public.profiles(id) on delete cascade,

  subject text not null,
  message text not null,

  status public.support_ticket_status not null default 'open',

  admin_note text null,
  resolved_at timestamptz null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

---

## 11.2 `data_requests`

For export/delete account requests.

```sql
create table public.data_requests (
  id uuid primary key default gen_random_uuid(),

  profile_id uuid not null references public.profiles(id) on delete cascade,

  request_type public.data_request_type not null,
  status public.data_request_status not null default 'pending',

  request_note text null,
  admin_note text null,

  processed_by_admin_id uuid null,
  processed_at timestamptz null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

---

# 12. Admin Tables

## 12.1 `admin_users`

```sql
create table public.admin_users (
  id uuid primary key default gen_random_uuid(),

  email text not null unique,
  full_name text not null,

  role text not null default 'admin',

  is_active boolean not null default true,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

---

## 12.2 `app_settings`

```sql
create table public.app_settings (
  id uuid primary key default gen_random_uuid(),

  setting_key text not null unique,
  setting_value jsonb not null,

  is_public boolean not null default false,

  updated_by_admin_id uuid null references public.admin_users(id) on delete set null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
```

### Example settings

```text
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

## 12.3 `admin_audit_logs`

```sql
create table public.admin_audit_logs (
  id uuid primary key default gen_random_uuid(),

  admin_user_id uuid null references public.admin_users(id) on delete set null,

  action text not null,
  entity_type text not null,
  entity_id uuid null,

  old_data jsonb null,
  new_data jsonb null,

  ip_address text null,
  user_agent text null,

  created_at timestamptz not null default now()
);
```

---

# 13. Sync Table

## 13.1 `sync_events`

Useful for offline sync debugging.

```sql
create table public.sync_events (
  id uuid primary key default gen_random_uuid(),

  profile_id uuid not null references public.profiles(id) on delete cascade,

  client_event_id text not null,
  entity_type text not null,
  entity_id uuid null,

  action text not null,
  payload jsonb not null,

  sync_status text not null default 'pending',
  error_message text null,

  source_device_id text null,

  created_at timestamptz not null default now(),
  processed_at timestamptz null,

  unique (profile_id, client_event_id)
);
```

---

# 14. Important Indexes

```sql
create index idx_patient_profiles_owner
on public.patient_profiles(owner_profile_id);

create index idx_patient_profiles_mobile
on public.patient_profiles(mobile_number);

create index idx_patient_family_members_patient
on public.patient_family_members(patient_profile_id);

create index idx_patient_family_members_profile
on public.patient_family_members(profile_id);

create index idx_medicines_patient
on public.medicines(patient_profile_id);

create index idx_medicines_owner
on public.medicines(owner_profile_id);

create index idx_medicines_status
on public.medicines(status);

create index idx_medicines_expiry
on public.medicines(expiry_date);

create index idx_medicine_schedule_times_medicine
on public.medicine_schedule_times(medicine_id);

create index idx_medicine_schedule_days_medicine
on public.medicine_schedule_days(medicine_id);

create index idx_medicine_dose_logs_patient_date
on public.medicine_dose_logs(patient_profile_id, dose_date);

create index idx_medicine_dose_logs_medicine_date
on public.medicine_dose_logs(medicine_id, dose_date);

create index idx_medicine_dose_logs_status
on public.medicine_dose_logs(status);

create index idx_medicine_dose_logs_scheduled_at
on public.medicine_dose_logs(scheduled_at);

create index idx_health_logs_patient_date
on public.health_logs(patient_profile_id, log_date);

create index idx_prescriptions_patient
on public.prescriptions(patient_profile_id);

create index idx_alerts_patient
on public.alerts(patient_profile_id);

create index idx_alerts_status_scheduled
on public.alerts(status, scheduled_for);

create index idx_device_tokens_profile
on public.device_tokens(profile_id);

create index idx_notification_logs_profile
on public.notification_logs(profile_id);

create index idx_data_requests_status
on public.data_requests(status);
```

---

# 15. Recommended Storage Buckets

## Bucket 1: `prescriptions`

For prescription images.

```text
prescriptions/patient_profiles/{patient_profile_id}/{file_name}
```

## Bucket 2: `profile-images`

For user/patient profile images, if added later.

```text
profile-images/profiles/{profile_id}/{file_name}
profile-images/patient_profiles/{patient_profile_id}/{file_name}
```

## Bucket 3: `support-attachments`

For support screenshots later.

```text
support-attachments/support_tickets/{ticket_id}/{file_name}
```

For MVP, only `prescriptions` is mandatory.

---

# 16. Access Rules Concept

Since mobile uses API bridge, the safest pattern is:

```text
Mobile App
  ↓ Firebase token
Vercel API Bridge
  ↓ service role / controlled queries
Supabase
```

So Supabase RLS can be stricter.

## Basic access rules

A user can access a patient profile if:

1. They are the owner
   or
2. They are an active family member
   or
3. Their profile is linked to that patient profile

Pseudo logic:

```sql
patient_profiles.owner_profile_id = current_profile_id
or exists (
  select 1
  from patient_family_members
  where patient_family_members.patient_profile_id = patient_profiles.id
  and patient_family_members.profile_id = current_profile_id
  and patient_family_members.status = 'active'
)
or patient_profiles.linked_profile_id = current_profile_id
```

---

# 17. Important Business Rules

## Medicine edit permission

Only owner can add/edit medicine in MVP.

```text
owner_profile_id can add/edit medicine
family member cannot edit medicine
```

## Dose marking permission

Owner and active family member can mark dose as taken/skipped.

```text
owner/member can mark dose
```

## Family alerts

Family alert is sent only if:

```text
patient_profiles.family_alerts_enabled = true
and patient_family_members.can_receive_alerts = true
and patient_family_members.status = active
```

## Missed dose

A dose becomes missed when:

```text
scheduled_at + 30 minutes < now()
and status = pending
```

## Expiry alerts

Generate alerts:

```text
expiry_date - 30 days
expiry_date - 7 days
expiry_date
```

## Low-stock alert

Generate alert when:

```text
quantity_available <= low_stock_threshold
```

## Refill alert

Estimate days remaining:

```text
quantity_available / daily_dose_count
```

Then alert when stock is low or days remaining is low.

---

# 18. Dose Log Generation Strategy

For MVP, use a rolling generation system.

## Recommended approach

Generate dose logs for the next 7 days.

Example:

```text
Every day, backend job or app sync generates upcoming dose logs for active medicines.
```

For each active medicine:

* Check start date
* Check end date if fixed course
* Check repeat type
* Check schedule times
* Create dose logs

This makes reports and missed-dose alerts easier.

## Why not generate all future logs?

Because ongoing medicines may continue forever.

So generate only:

```text
Today + next 7 days
```

---

# 19. Offline Sync Strategy

Mobile SQLite should keep local copies of:

1. Patient profiles
2. Medicines
3. Schedule times
4. Schedule days
5. Dose logs
6. Health logs
7. Prescriptions metadata

Offline actions should create local queue items.

## Local queue examples

```text
mark_dose_taken
mark_dose_skipped
snooze_dose
create_health_log
```

When online:

```text
Send queued actions to API
API validates permission
API writes to Supabase
API returns latest state
Mobile updates SQLite
```

---

# 20. Suggested Table Relationship Overview

```text
profiles
  ├── patient_profiles.owner_profile_id
  ├── patient_family_members.profile_id
  ├── medicines.owner_profile_id
  ├── medicine_dose_logs.marked_by_profile_id
  ├── health_logs.created_by_profile_id
  ├── prescriptions.uploaded_by_profile_id
  └── device_tokens.profile_id

patient_profiles
  ├── emergency_contacts
  ├── patient_family_members
  ├── medicines
  ├── medicine_dose_logs
  ├── health_logs
  ├── prescriptions
  └── alerts

medicines
  ├── medicine_schedule_times
  ├── medicine_schedule_days
  ├── medicine_dose_logs
  ├── medicine_stock_logs
  └── alerts
```

---

# 21. MVP Table Priority

Build tables in this order:

## Phase 1: Core Auth & Patients

1. `profiles`
2. `patient_profiles`
3. `patient_family_members`
4. `emergency_contacts`

## Phase 2: Medicine & Reminders

5. `medicines`
6. `medicine_schedule_times`
7. `medicine_schedule_days`
8. `medicine_dose_logs`
9. `medicine_stock_logs`

## Phase 3: Health & Prescriptions

10. `health_logs`
11. `prescriptions`

## Phase 4: Notifications

12. `device_tokens`
13. `alerts`
14. `notification_logs`

## Phase 5: Admin & Requests

15. `admin_users`
16. `app_settings`
17. `support_tickets`
18. `data_requests`
19. `admin_audit_logs`

## Phase 6: Sync Debugging

20. `sync_events`

---

# 22. Final MVP Schema Summary

The most important tables for the first working version are:

```text
profiles
patient_profiles
patient_family_members
medicines
medicine_schedule_times
medicine_schedule_days
medicine_dose_logs
health_logs
device_tokens
alerts
```

With these tables, you can build the main MVP loop:

```text
Login
  ↓
Create patient profile
  ↓
Add medicine
  ↓
Create schedule
  ↓
Generate dose logs
  ↓
Send reminders
  ↓
Mark taken/skipped/snooze
  ↓
Send missed-dose family alert
  ↓
Show reports
```
