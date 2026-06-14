## Step 6: Database Migration SQL

**App:** Medicine Reminder + Family Health Log
**Database:** Supabase Postgres

Use this as your first main migration file:

```txt
supabase/migrations/001_initial_schema.sql
```

---

# 1. Enable Extensions

```sql
create extension if not exists "pgcrypto";
```

---

# 2. Updated At Trigger Function

```sql
create or replace function public.set_updated_at()
returns trigger
language plpgsql
as $$
begin
  new.updated_at = now();
  return new;
end;
$$;
```

---

# 3. Enum Types

```sql
do $$ begin
  create type public.profile_status as enum (
    'active',
    'disabled',
    'deleted'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.patient_status as enum (
    'active',
    'archived'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.family_member_role as enum (
    'owner',
    'member'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.family_member_status as enum (
    'active',
    'removed',
    'pending'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.medicine_type as enum (
    'tablet',
    'capsule',
    'syrup',
    'injection',
    'drops',
    'cream',
    'other'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.food_instruction as enum (
    'before_food',
    'after_food',
    'with_food',
    'no_instruction'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.duration_type as enum (
    'ongoing',
    'fixed_course'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.repeat_type as enum (
    'daily',
    'custom_days'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.medicine_status as enum (
    'active',
    'paused',
    'archived'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.dose_status as enum (
    'pending',
    'taken',
    'taken_late',
    'skipped',
    'missed',
    'snoozed'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.health_log_type as enum (
    'symptom',
    'bp',
    'sugar',
    'fever'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.symptom_severity as enum (
    'mild',
    'moderate',
    'severe'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.sugar_log_type as enum (
    'fasting',
    'pp',
    'random'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.alert_type as enum (
    'missed_dose',
    'expiry_30_days',
    'expiry_7_days',
    'expired_today',
    'low_stock',
    'refill_due'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.alert_status as enum (
    'pending',
    'sent',
    'read',
    'dismissed',
    'failed'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.support_ticket_status as enum (
    'open',
    'in_progress',
    'resolved',
    'closed'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.data_request_type as enum (
    'export_data',
    'delete_account'
  );
exception when duplicate_object then null;
end $$;

do $$ begin
  create type public.data_request_status as enum (
    'pending',
    'processing',
    'completed',
    'rejected'
  );
exception when duplicate_object then null;
end $$;
```

---

# 4. Profiles

```sql
create table if not exists public.profiles (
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

drop trigger if exists trg_profiles_updated_at on public.profiles;

create trigger trg_profiles_updated_at
before update on public.profiles
for each row
execute function public.set_updated_at();
```

---

# 5. Patient Profiles

```sql
create table if not exists public.patient_profiles (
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

drop trigger if exists trg_patient_profiles_updated_at on public.patient_profiles;

create trigger trg_patient_profiles_updated_at
before update on public.patient_profiles
for each row
execute function public.set_updated_at();
```

---

# 6. Patient Family Members

```sql
create table if not exists public.patient_family_members (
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
  updated_at timestamptz not null default now(),

  constraint patient_family_member_target_check
    check (
      profile_id is not null
      or invited_mobile_number is not null
    )
);

drop trigger if exists trg_patient_family_members_updated_at on public.patient_family_members;

create trigger trg_patient_family_members_updated_at
before update on public.patient_family_members
for each row
execute function public.set_updated_at();
```

---

# 7. Emergency Contacts

```sql
create table if not exists public.emergency_contacts (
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

drop trigger if exists trg_emergency_contacts_updated_at on public.emergency_contacts;

create trigger trg_emergency_contacts_updated_at
before update on public.emergency_contacts
for each row
execute function public.set_updated_at();
```

---

# 8. Medicines

```sql
create table if not exists public.medicines (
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
    ),

  constraint medicines_number_of_days_check
    check (
      number_of_days is null
      or number_of_days > 0
    ),

  constraint medicines_quantity_check
    check (
      quantity_available is null
      or quantity_available >= 0
    ),

  constraint medicines_low_stock_check
    check (
      low_stock_threshold is null
      or low_stock_threshold >= 0
    )
);

drop trigger if exists trg_medicines_updated_at on public.medicines;

create trigger trg_medicines_updated_at
before update on public.medicines
for each row
execute function public.set_updated_at();
```

---

# 9. Medicine Schedule Times

```sql
create table if not exists public.medicine_schedule_times (
  id uuid primary key default gen_random_uuid(),

  medicine_id uuid not null references public.medicines(id) on delete cascade,

  reminder_time time not null,
  dose_label text null,

  dosage_instruction text null,

  is_active boolean not null default true,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),

  unique (medicine_id, reminder_time)
);

drop trigger if exists trg_medicine_schedule_times_updated_at on public.medicine_schedule_times;

create trigger trg_medicine_schedule_times_updated_at
before update on public.medicine_schedule_times
for each row
execute function public.set_updated_at();
```

---

# 10. Medicine Schedule Days

```sql
create table if not exists public.medicine_schedule_days (
  id uuid primary key default gen_random_uuid(),

  medicine_id uuid not null references public.medicines(id) on delete cascade,

  day_of_week integer not null,

  created_at timestamptz not null default now(),

  constraint valid_day_of_week check (day_of_week between 0 and 6),

  unique (medicine_id, day_of_week)
);
```

Day mapping:

```txt
0 = Sunday
1 = Monday
2 = Tuesday
3 = Wednesday
4 = Thursday
5 = Friday
6 = Saturday
```

---

# 11. Medicine Dose Logs

```sql
create table if not exists public.medicine_dose_logs (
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

drop trigger if exists trg_medicine_dose_logs_updated_at on public.medicine_dose_logs;

create trigger trg_medicine_dose_logs_updated_at
before update on public.medicine_dose_logs
for each row
execute function public.set_updated_at();
```

---

# 12. Medicine Stock Logs

```sql
create table if not exists public.medicine_stock_logs (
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

---

# 13. Alerts

```sql
create table if not exists public.alerts (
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

drop trigger if exists trg_alerts_updated_at on public.alerts;

create trigger trg_alerts_updated_at
before update on public.alerts
for each row
execute function public.set_updated_at();
```

---

# 14. Device Tokens

```sql
create table if not exists public.device_tokens (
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

drop trigger if exists trg_device_tokens_updated_at on public.device_tokens;

create trigger trg_device_tokens_updated_at
before update on public.device_tokens
for each row
execute function public.set_updated_at();
```

---

# 15. Notification Logs

```sql
create table if not exists public.notification_logs (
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

# 16. Health Logs

```sql
create table if not exists public.health_logs (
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
  updated_at timestamptz not null default now(),

  constraint health_logs_symptom_check
    check (
      log_type <> 'symptom'
      or symptom_name is not null
    ),

  constraint health_logs_bp_check
    check (
      log_type <> 'bp'
      or (systolic is not null and diastolic is not null)
    ),

  constraint health_logs_sugar_check
    check (
      log_type <> 'sugar'
      or sugar_value is not null
    ),

  constraint health_logs_fever_check
    check (
      log_type <> 'fever'
      or temperature is not null
    )
);

drop trigger if exists trg_health_logs_updated_at on public.health_logs;

create trigger trg_health_logs_updated_at
before update on public.health_logs
for each row
execute function public.set_updated_at();
```

---

# 17. Prescriptions

```sql
create table if not exists public.prescriptions (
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

drop trigger if exists trg_prescriptions_updated_at on public.prescriptions;

create trigger trg_prescriptions_updated_at
before update on public.prescriptions
for each row
execute function public.set_updated_at();
```

---

# 18. Support Tickets

```sql
create table if not exists public.support_tickets (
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

drop trigger if exists trg_support_tickets_updated_at on public.support_tickets;

create trigger trg_support_tickets_updated_at
before update on public.support_tickets
for each row
execute function public.set_updated_at();
```

---

# 19. Data Requests

```sql
create table if not exists public.data_requests (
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

drop trigger if exists trg_data_requests_updated_at on public.data_requests;

create trigger trg_data_requests_updated_at
before update on public.data_requests
for each row
execute function public.set_updated_at();
```

---

# 20. Admin Users

```sql
create table if not exists public.admin_users (
  id uuid primary key default gen_random_uuid(),

  email text not null unique,
  full_name text not null,

  role text not null default 'admin',

  is_active boolean not null default true,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

alter table public.data_requests
drop constraint if exists data_requests_processed_by_admin_id_fkey;

alter table public.data_requests
add constraint data_requests_processed_by_admin_id_fkey
foreign key (processed_by_admin_id)
references public.admin_users(id)
on delete set null;

drop trigger if exists trg_admin_users_updated_at on public.admin_users;

create trigger trg_admin_users_updated_at
before update on public.admin_users
for each row
execute function public.set_updated_at();
```

---

# 21. App Settings

```sql
create table if not exists public.app_settings (
  id uuid primary key default gen_random_uuid(),

  setting_key text not null unique,
  setting_value jsonb not null,

  is_public boolean not null default false,

  updated_by_admin_id uuid null references public.admin_users(id) on delete set null,

  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

drop trigger if exists trg_app_settings_updated_at on public.app_settings;

create trigger trg_app_settings_updated_at
before update on public.app_settings
for each row
execute function public.set_updated_at();
```

---

# 22. Admin Audit Logs

```sql
create table if not exists public.admin_audit_logs (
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

# 23. Sync Events

```sql
create table if not exists public.sync_events (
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

# 24. Indexes

```sql
create index if not exists idx_profiles_mobile_number
on public.profiles(mobile_number);

create index if not exists idx_profiles_firebase_uid
on public.profiles(firebase_uid);

create index if not exists idx_patient_profiles_owner
on public.patient_profiles(owner_profile_id);

create index if not exists idx_patient_profiles_mobile
on public.patient_profiles(mobile_number);

create index if not exists idx_patient_profiles_linked_profile
on public.patient_profiles(linked_profile_id);

create index if not exists idx_patient_profiles_status
on public.patient_profiles(status);

create index if not exists idx_patient_family_members_patient
on public.patient_family_members(patient_profile_id);

create index if not exists idx_patient_family_members_profile
on public.patient_family_members(profile_id);

create index if not exists idx_patient_family_members_invited_mobile
on public.patient_family_members(invited_mobile_number);

create index if not exists idx_patient_family_members_status
on public.patient_family_members(status);

create index if not exists idx_emergency_contacts_patient
on public.emergency_contacts(patient_profile_id);

create index if not exists idx_medicines_patient
on public.medicines(patient_profile_id);

create index if not exists idx_medicines_owner
on public.medicines(owner_profile_id);

create index if not exists idx_medicines_status
on public.medicines(status);

create index if not exists idx_medicines_expiry
on public.medicines(expiry_date);

create index if not exists idx_medicines_patient_status
on public.medicines(patient_profile_id, status);

create index if not exists idx_medicine_schedule_times_medicine
on public.medicine_schedule_times(medicine_id);

create index if not exists idx_medicine_schedule_days_medicine
on public.medicine_schedule_days(medicine_id);

create index if not exists idx_medicine_dose_logs_patient_date
on public.medicine_dose_logs(patient_profile_id, dose_date);

create index if not exists idx_medicine_dose_logs_medicine_date
on public.medicine_dose_logs(medicine_id, dose_date);

create index if not exists idx_medicine_dose_logs_status
on public.medicine_dose_logs(status);

create index if not exists idx_medicine_dose_logs_scheduled_at
on public.medicine_dose_logs(scheduled_at);

create index if not exists idx_medicine_dose_logs_client_event
on public.medicine_dose_logs(client_event_id);

create index if not exists idx_medicine_stock_logs_medicine
on public.medicine_stock_logs(medicine_id);

create index if not exists idx_medicine_stock_logs_patient
on public.medicine_stock_logs(patient_profile_id);

create index if not exists idx_alerts_patient
on public.alerts(patient_profile_id);

create index if not exists idx_alerts_medicine
on public.alerts(medicine_id);

create index if not exists idx_alerts_status_scheduled
on public.alerts(status, scheduled_for);

create index if not exists idx_device_tokens_profile
on public.device_tokens(profile_id);

create index if not exists idx_device_tokens_fcm
on public.device_tokens(fcm_token);

create index if not exists idx_notification_logs_profile
on public.notification_logs(profile_id);

create index if not exists idx_notification_logs_alert
on public.notification_logs(alert_id);

create index if not exists idx_health_logs_patient_date
on public.health_logs(patient_profile_id, log_date);

create index if not exists idx_health_logs_type
on public.health_logs(log_type);

create index if not exists idx_health_logs_client_event
on public.health_logs(client_event_id);

create index if not exists idx_prescriptions_patient
on public.prescriptions(patient_profile_id);

create index if not exists idx_support_tickets_profile
on public.support_tickets(profile_id);

create index if not exists idx_support_tickets_status
on public.support_tickets(status);

create index if not exists idx_data_requests_profile
on public.data_requests(profile_id);

create index if not exists idx_data_requests_status
on public.data_requests(status);

create index if not exists idx_app_settings_key
on public.app_settings(setting_key);

create index if not exists idx_sync_events_profile
on public.sync_events(profile_id);

create index if not exists idx_sync_events_status
on public.sync_events(sync_status);
```

---

# 25. Seed Default App Settings

```sql
insert into public.app_settings (setting_key, setting_value, is_public)
values
(
  'maintenance_mode',
  '{"enabled": false, "message": ""}'::jsonb,
  true
),
(
  'force_update',
  '{"enabled": false, "minimum_android_version": "1.0.0", "minimum_ios_version": "1.0.0", "message": ""}'::jsonb,
  true
),
(
  'support_contact',
  '{"email": "", "phone": "", "whatsapp": ""}'::jsonb,
  true
),
(
  'safety_disclaimer',
  '{"en": "This app is only for medicine reminders and health logging. It does not provide medical advice, diagnosis, or treatment. Always follow your doctor’s prescription and consult a qualified medical professional for health decisions.", "bn": "এই অ্যাপটি শুধুমাত্র ওষুধের রিমাইন্ডার এবং স্বাস্থ্য লগ রাখার জন্য। এটি চিকিৎসা পরামর্শ, রোগ নির্ণয় বা চিকিৎসা প্রদান করে না। স্বাস্থ্য সংক্রান্ত সিদ্ধান্তের জন্য সবসময় আপনার ডাক্তারের প্রেসক্রিপশন অনুসরণ করুন এবং যোগ্য চিকিৎসকের পরামর্শ নিন।"}'::jsonb,
  true
),
(
  'terms_conditions',
  '{"en": "", "bn": ""}'::jsonb,
  true
),
(
  'privacy_policy',
  '{"en": "", "bn": ""}'::jsonb,
  true
)
on conflict (setting_key)
do nothing;
```

---

# 26. Storage Bucket SQL

For MVP, only `prescriptions` is mandatory.

```sql
insert into storage.buckets (
  id,
  name,
  public,
  file_size_limit,
  allowed_mime_types
)
values (
  'prescriptions',
  'prescriptions',
  false,
  5242880,
  array[
    'image/jpeg',
    'image/png',
    'image/webp',
    'application/pdf'
  ]
)
on conflict (id) do nothing;
```

5 MB limit is enough for MVP prescription images/PDFs.

---

# 27. Basic RLS Enablement

Since the mobile app will access data through your **Vercel API bridge using service role**, you can keep Supabase RLS strict. Enable RLS first:

```sql
alter table public.profiles enable row level security;
alter table public.patient_profiles enable row level security;
alter table public.patient_family_members enable row level security;
alter table public.emergency_contacts enable row level security;
alter table public.medicines enable row level security;
alter table public.medicine_schedule_times enable row level security;
alter table public.medicine_schedule_days enable row level security;
alter table public.medicine_dose_logs enable row level security;
alter table public.medicine_stock_logs enable row level security;
alter table public.alerts enable row level security;
alter table public.device_tokens enable row level security;
alter table public.notification_logs enable row level security;
alter table public.health_logs enable row level security;
alter table public.prescriptions enable row level security;
alter table public.support_tickets enable row level security;
alter table public.data_requests enable row level security;
alter table public.admin_users enable row level security;
alter table public.app_settings enable row level security;
alter table public.admin_audit_logs enable row level security;
alter table public.sync_events enable row level security;
```

For public app settings, allow read where `is_public = true`:

```sql
drop policy if exists "Public can read public app settings" on public.app_settings;

create policy "Public can read public app settings"
on public.app_settings
for select
to anon, authenticated
using (is_public = true);
```

For all private app data, use the API bridge service role and do not expose direct client access initially.

---

# 28. Storage Policy Direction

Because prescription files are private health-related files, do **not** make the bucket public.

If uploads are handled through API bridge signed URLs, the backend should validate access before creating upload URLs.

Recommended MVP pattern:

```txt
Mobile requests signed upload URL
↓
API validates patient access
↓
API creates signed upload URL/path
↓
Mobile uploads file
↓
API saves metadata in prescriptions table
```

So for MVP, avoid direct public storage access.

---

# 29. Important Notes Before Running

### 1. This schema assumes API bridge access

Your mobile app should not directly query Supabase tables.

Recommended:

```txt
React Native App
→ Firebase OTP
→ Send Firebase ID token to Vercel API
→ API verifies token
→ API uses Supabase service role safely
```

### 2. RLS is enabled but minimal policies are defined

That is okay because your service role bypasses RLS. Later, if you want direct Supabase client access, we can add detailed RLS policies.

### 3. Prescription bucket is private

This is correct because prescription images are sensitive.

### 4. Dose generation should be backend-controlled

Do not rely only on the mobile app to create future doses. Use API + cron job also.

---
