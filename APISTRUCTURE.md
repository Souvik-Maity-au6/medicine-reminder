## Step 7: API Implementation Plan

**App:** Medicine Reminder + Family Health Log
**Backend:** Vercel API Bridge + Express + Supabase
**Auth:** Firebase OTP token verification
**Goal:** One clean backend API that mobile/admin can use safely.

---

# 1. Recommended API Architecture

Use a single Vercel serverless entry point:

```txt
api/index.ts
```

Inside it, run Express and split routes into modules.

```txt
Mobile App
  ↓ Firebase ID Token
Vercel API Bridge
  ↓ Verify Firebase Token
Supabase Service Role
  ↓
Postgres + Storage
```

Mobile should not directly access Supabase tables.

---

# 2. Recommended Folder Structure

```txt
api-bridge/
├── api/
│   └── index.ts
│
├── src/
│   ├── app.ts
│   ├── config/
│   │   ├── env.ts
│   │   ├── firebase.ts
│   │   └── supabase.ts
│   │
│   ├── middleware/
│   │   ├── auth.middleware.ts
│   │   ├── admin-auth.middleware.ts
│   │   ├── error.middleware.ts
│   │   ├── validate.middleware.ts
│   │   └── request-context.middleware.ts
│   │
│   ├── routes/
│   │   ├── public.routes.ts
│   │   ├── mobile/
│   │   │   ├── auth.routes.ts
│   │   │   ├── profile.routes.ts
│   │   │   ├── patients.routes.ts
│   │   │   ├── family.routes.ts
│   │   │   ├── medicines.routes.ts
│   │   │   ├── doses.routes.ts
│   │   │   ├── health-logs.routes.ts
│   │   │   ├── prescriptions.routes.ts
│   │   │   ├── reports.routes.ts
│   │   │   ├── alerts.routes.ts
│   │   │   ├── device-tokens.routes.ts
│   │   │   ├── sync.routes.ts
│   │   │   ├── support.routes.ts
│   │   │   └── data-requests.routes.ts
│   │   │
│   │   ├── admin/
│   │   │   ├── dashboard.routes.ts
│   │   │   ├── users.routes.ts
│   │   │   ├── patients.routes.ts
│   │   │   ├── medicines.routes.ts
│   │   │   ├── support.routes.ts
│   │   │   ├── data-requests.routes.ts
│   │   │   └── app-settings.routes.ts
│   │   │
│   │   └── cron/
│   │       ├── doses-cron.routes.ts
│   │       └── alerts-cron.routes.ts
│   │
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── validators/
│   ├── utils/
│   │   ├── api-response.ts
│   │   ├── app-error.ts
│   │   ├── date-utils.ts
│   │   ├── dose-generator.ts
│   │   └── permissions.ts
│   │
│   └── types/
│       ├── express.d.ts
│       └── common.ts
│
├── package.json
├── tsconfig.json
└── vercel.json
```

---

# 3. Main API Entry

## `api/index.ts`

```ts
import app from '../src/app';

export default app;
```

---

# 4. Express App Setup

## `src/app.ts`

```ts
import express from 'express';
import cors from 'cors';

import publicRoutes from './routes/public.routes';

import mobileAuthRoutes from './routes/mobile/auth.routes';
import mobileProfileRoutes from './routes/mobile/profile.routes';
import mobilePatientsRoutes from './routes/mobile/patients.routes';
import mobileFamilyRoutes from './routes/mobile/family.routes';
import mobileMedicinesRoutes from './routes/mobile/medicines.routes';
import mobileDosesRoutes from './routes/mobile/doses.routes';
import mobileHealthLogsRoutes from './routes/mobile/health-logs.routes';
import mobilePrescriptionsRoutes from './routes/mobile/prescriptions.routes';
import mobileReportsRoutes from './routes/mobile/reports.routes';
import mobileAlertsRoutes from './routes/mobile/alerts.routes';
import mobileDeviceTokensRoutes from './routes/mobile/device-tokens.routes';
import mobileSyncRoutes from './routes/mobile/sync.routes';
import mobileSupportRoutes from './routes/mobile/support.routes';
import mobileDataRequestsRoutes from './routes/mobile/data-requests.routes';

import adminDashboardRoutes from './routes/admin/dashboard.routes';
import adminUsersRoutes from './routes/admin/users.routes';
import adminPatientsRoutes from './routes/admin/patients.routes';
import adminMedicinesRoutes from './routes/admin/medicines.routes';
import adminSupportRoutes from './routes/admin/support.routes';
import adminDataRequestsRoutes from './routes/admin/data-requests.routes';
import adminAppSettingsRoutes from './routes/admin/app-settings.routes';

import cronDoseRoutes from './routes/cron/doses-cron.routes';
import cronAlertRoutes from './routes/cron/alerts-cron.routes';

import { authMiddleware } from './middleware/auth.middleware';
import { adminAuthMiddleware } from './middleware/admin-auth.middleware';
import { errorMiddleware } from './middleware/error.middleware';

const app = express();

app.use(cors());
app.use(express.json({ limit: '2mb' }));

app.get('/api/health', (_req, res) => {
  res.json({
    success: true,
    message: 'Medicine Reminder API is running',
  });
});

app.use('/api/public', publicRoutes);

// Mobile protected routes
app.use('/api/mobile/auth', authMiddleware, mobileAuthRoutes);
app.use('/api/mobile/profile', authMiddleware, mobileProfileRoutes);
app.use('/api/mobile/patients', authMiddleware, mobilePatientsRoutes);
app.use('/api/mobile/family', authMiddleware, mobileFamilyRoutes);
app.use('/api/mobile/medicines', authMiddleware, mobileMedicinesRoutes);
app.use('/api/mobile/doses', authMiddleware, mobileDosesRoutes);
app.use('/api/mobile/health-logs', authMiddleware, mobileHealthLogsRoutes);
app.use('/api/mobile/prescriptions', authMiddleware, mobilePrescriptionsRoutes);
app.use('/api/mobile/reports', authMiddleware, mobileReportsRoutes);
app.use('/api/mobile/alerts', authMiddleware, mobileAlertsRoutes);
app.use('/api/mobile/device-tokens', authMiddleware, mobileDeviceTokensRoutes);
app.use('/api/mobile/sync', authMiddleware, mobileSyncRoutes);
app.use('/api/mobile/support-tickets', authMiddleware, mobileSupportRoutes);
app.use('/api/mobile/data-requests', authMiddleware, mobileDataRequestsRoutes);

// Admin protected routes
app.use('/api/admin/dashboard', adminAuthMiddleware, adminDashboardRoutes);
app.use('/api/admin/users', adminAuthMiddleware, adminUsersRoutes);
app.use('/api/admin/patients', adminAuthMiddleware, adminPatientsRoutes);
app.use('/api/admin/medicines', adminAuthMiddleware, adminMedicinesRoutes);
app.use('/api/admin/support-tickets', adminAuthMiddleware, adminSupportRoutes);
app.use('/api/admin/data-requests', adminAuthMiddleware, adminDataRequestsRoutes);
app.use('/api/admin/app-settings', adminAuthMiddleware, adminAppSettingsRoutes);

// Cron protected routes
app.use('/api/cron/doses', cronDoseRoutes);
app.use('/api/cron/alerts', cronAlertRoutes);

app.use(errorMiddleware);

export default app;
```

---

# 5. Environment Variables

## `.env`

```env
NODE_ENV=development

SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=

FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=
FIREBASE_PRIVATE_KEY=

CRON_SECRET=

ADMIN_JWT_SECRET=

CORS_ORIGIN=*
```

## Important

For `FIREBASE_PRIVATE_KEY`, handle newline replacement:

```ts
privateKey: process.env.FIREBASE_PRIVATE_KEY?.replace(/\\n/g, '\n')
```

---

# 6. Supabase Client

## `src/config/supabase.ts`

```ts
import { createClient } from '@supabase/supabase-js';
import { env } from './env';

export const supabaseAdmin = createClient(
  env.SUPABASE_URL,
  env.SUPABASE_SERVICE_ROLE_KEY,
  {
    auth: {
      persistSession: false,
      autoRefreshToken: false,
    },
  }
);
```

---

# 7. Firebase Admin Setup

## `src/config/firebase.ts`

```ts
import admin from 'firebase-admin';
import { env } from './env';

if (!admin.apps.length) {
  admin.initializeApp({
    credential: admin.credential.cert({
      projectId: env.FIREBASE_PROJECT_ID,
      clientEmail: env.FIREBASE_CLIENT_EMAIL,
      privateKey: env.FIREBASE_PRIVATE_KEY.replace(/\\n/g, '\n'),
    }),
  });
}

export const firebaseAdmin = admin;
```

---

# 8. Environment Validation

## `src/config/env.ts`

```ts
function required(name: string): string {
  const value = process.env[name];

  if (!value) {
    throw new Error(`Missing environment variable: ${name}`);
  }

  return value;
}

export const env = {
  NODE_ENV: process.env.NODE_ENV || 'development',

  SUPABASE_URL: required('SUPABASE_URL'),
  SUPABASE_SERVICE_ROLE_KEY: required('SUPABASE_SERVICE_ROLE_KEY'),

  FIREBASE_PROJECT_ID: required('FIREBASE_PROJECT_ID'),
  FIREBASE_CLIENT_EMAIL: required('FIREBASE_CLIENT_EMAIL'),
  FIREBASE_PRIVATE_KEY: required('FIREBASE_PRIVATE_KEY'),

  CRON_SECRET: required('CRON_SECRET'),

  ADMIN_JWT_SECRET: required('ADMIN_JWT_SECRET'),

  CORS_ORIGIN: process.env.CORS_ORIGIN || '*',
};
```

---

# 9. Standard API Response Format

Use consistent responses everywhere.

## Success

```json
{
  "success": true,
  "data": {},
  "message": "Success"
}
```

## Error

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request data"
  }
}
```

## `src/utils/api-response.ts`

```ts
import { Response } from 'express';

export function successResponse<T>(
  res: Response,
  data: T,
  message = 'Success',
  statusCode = 200
) {
  return res.status(statusCode).json({
    success: true,
    message,
    data,
  });
}

export function errorResponse(
  res: Response,
  code: string,
  message: string,
  statusCode = 400
) {
  return res.status(statusCode).json({
    success: false,
    error: {
      code,
      message,
    },
  });
}
```

---

# 10. App Error Utility

## `src/utils/app-error.ts`

```ts
export class AppError extends Error {
  statusCode: number;
  code: string;

  constructor(message: string, statusCode = 400, code = 'APP_ERROR') {
    super(message);

    this.statusCode = statusCode;
    this.code = code;
  }
}
```

---

# 11. Error Middleware

## `src/middleware/error.middleware.ts`

```ts
import { NextFunction, Request, Response } from 'express';
import { AppError } from '../utils/app-error';

export function errorMiddleware(
  error: Error,
  _req: Request,
  res: Response,
  _next: NextFunction
) {
  console.error(error);

  if (error instanceof AppError) {
    return res.status(error.statusCode).json({
      success: false,
      error: {
        code: error.code,
        message: error.message,
      },
    });
  }

  return res.status(500).json({
    success: false,
    error: {
      code: 'INTERNAL_SERVER_ERROR',
      message: 'Something went wrong',
    },
  });
}
```

---

# 12. Firebase Auth Middleware

## Type extension

`src/types/express.d.ts`

```ts
import { DecodedIdToken } from 'firebase-admin/auth';

declare global {
  namespace Express {
    interface Request {
      firebaseUser?: DecodedIdToken;
      profileId?: string;
    }
  }
}

export {};
```

## `src/middleware/auth.middleware.ts`

```ts
import { NextFunction, Request, Response } from 'express';
import { firebaseAdmin } from '../config/firebase';
import { supabaseAdmin } from '../config/supabase';
import { AppError } from '../utils/app-error';

export async function authMiddleware(
  req: Request,
  _res: Response,
  next: NextFunction
) {
  try {
    const authHeader = req.headers.authorization;

    if (!authHeader?.startsWith('Bearer ')) {
      throw new AppError('Missing authorization token', 401, 'UNAUTHORIZED');
    }

    const token = authHeader.replace('Bearer ', '').trim();

    const decoded = await firebaseAdmin.auth().verifyIdToken(token);

    req.firebaseUser = decoded;

    const { data: profile, error } = await supabaseAdmin
      .from('profiles')
      .select('id, status')
      .eq('firebase_uid', decoded.uid)
      .maybeSingle();

    if (error) {
      throw error;
    }

    if (profile?.status === 'disabled' || profile?.status === 'deleted') {
      throw new AppError('Account is not active', 403, 'ACCOUNT_DISABLED');
    }

    req.profileId = profile?.id;

    next();
  } catch (error) {
    next(error);
  }
}
```

### Important

For `/auth/sync-profile`, `req.profileId` can be empty because a new user may not exist yet. That route should create the profile.

---

# 13. Admin Auth Middleware

For MVP, use simple JWT or Supabase Auth admin check.

Recommended for your current style:

```txt
Admin logs in → gets admin token → API validates token → checks admin_users table
```

For early MVP, even a protected admin key can be used internally, but for production use proper auth.

## Simple admin middleware concept

```ts
import { NextFunction, Request, Response } from 'express';
import { AppError } from '../utils/app-error';
import { env } from '../config/env';

export async function adminAuthMiddleware(
  req: Request,
  _res: Response,
  next: NextFunction
) {
  try {
    const adminKey = req.headers['x-admin-key'];

    if (!adminKey || adminKey !== env.ADMIN_JWT_SECRET) {
      throw new AppError('Unauthorized admin request', 401, 'ADMIN_UNAUTHORIZED');
    }

    next();
  } catch (error) {
    next(error);
  }
}
```

Later replace this with proper admin login.

---

# 14. Validation Middleware with Zod

## Install

```bash
yarn add zod
```

## `src/middleware/validate.middleware.ts`

```ts
import { NextFunction, Request, Response } from 'express';
import { ZodSchema } from 'zod';
import { AppError } from '../utils/app-error';

export function validateBody(schema: ZodSchema) {
  return (req: Request, _res: Response, next: NextFunction) => {
    const result = schema.safeParse(req.body);

    if (!result.success) {
      return next(
        new AppError(
          result.error.issues[0]?.message || 'Invalid request body',
          400,
          'VALIDATION_ERROR'
        )
      );
    }

    req.body = result.data;
    next();
  };
}
```

---

# 15. Permission Utility

## `src/utils/permissions.ts`

```ts
import { supabaseAdmin } from '../config/supabase';
import { AppError } from './app-error';

export async function assertCanViewPatient(
  profileId: string,
  patientId: string
) {
  const { data: patient, error } = await supabaseAdmin
    .from('patient_profiles')
    .select('id, owner_profile_id, linked_profile_id, status')
    .eq('id', patientId)
    .maybeSingle();

  if (error) throw error;

  if (!patient || patient.status === 'archived') {
    throw new AppError('Patient not found', 404, 'PATIENT_NOT_FOUND');
  }

  if (
    patient.owner_profile_id === profileId ||
    patient.linked_profile_id === profileId
  ) {
    return patient;
  }

  const { data: member, error: memberError } = await supabaseAdmin
    .from('patient_family_members')
    .select('id, can_view, can_mark_dose, can_edit_medicine')
    .eq('patient_profile_id', patientId)
    .eq('profile_id', profileId)
    .eq('status', 'active')
    .maybeSingle();

  if (memberError) throw memberError;

  if (!member?.can_view) {
    throw new AppError('No access to patient profile', 403, 'NO_PATIENT_ACCESS');
  }

  return patient;
}

export async function assertCanEditMedicine(
  profileId: string,
  patientId: string
) {
  const patient = await assertCanViewPatient(profileId, patientId);

  if (patient.owner_profile_id !== profileId) {
    throw new AppError(
      'Only owner can edit medicines',
      403,
      'MEDICINE_EDIT_NOT_ALLOWED'
    );
  }

  return patient;
}

export async function assertCanMarkDose(
  profileId: string,
  patientId: string
) {
  const patient = await assertCanViewPatient(profileId, patientId);

  if (
    patient.owner_profile_id === profileId ||
    patient.linked_profile_id === profileId
  ) {
    return patient;
  }

  const { data: member, error } = await supabaseAdmin
    .from('patient_family_members')
    .select('id, can_mark_dose')
    .eq('patient_profile_id', patientId)
    .eq('profile_id', profileId)
    .eq('status', 'active')
    .maybeSingle();

  if (error) throw error;

  if (!member?.can_mark_dose) {
    throw new AppError('Cannot mark dose', 403, 'DOSE_MARK_NOT_ALLOWED');
  }

  return patient;
}
```

---

# 16. Route Implementation Pattern

Use:

```txt
Route → Controller → Service → Repository/Supabase
```

For small modules, route can directly call service. Avoid too much over-engineering early.

Example:

```txt
patients.routes.ts
patients.controller.ts
patients.service.ts
patients.validator.ts
```

---

# 17. Auth Sync Implementation

## Route

```ts
import { Router } from 'express';
import { syncProfile } from '../../controllers/mobile/auth.controller';
import { validateBody } from '../../middleware/validate.middleware';
import { syncProfileSchema } from '../../validators/mobile/auth.validator';

const router = Router();

router.post('/sync-profile', validateBody(syncProfileSchema), syncProfile);

export default router;
```

## Validator

```ts
import { z } from 'zod';

export const syncProfileSchema = z.object({
  mobileNumber: z.string().min(10),
  fullName: z.string().min(2).optional(),
  email: z.string().email().optional().nullable(),
  preferredLanguage: z.enum(['en', 'bn']).optional(),
});
```

## Controller

```ts
import { Request, Response, NextFunction } from 'express';
import { successResponse } from '../../utils/api-response';
import { syncProfileService } from '../../services/mobile/auth.service';

export async function syncProfile(
  req: Request,
  res: Response,
  next: NextFunction
) {
  try {
    const profile = await syncProfileService({
      firebaseUser: req.firebaseUser!,
      body: req.body,
    });

    return successResponse(res, profile, 'Profile synced successfully');
  } catch (error) {
    next(error);
  }
}
```

## Service

```ts
import { DecodedIdToken } from 'firebase-admin/auth';
import { supabaseAdmin } from '../../config/supabase';

type SyncProfileInput = {
  firebaseUser: DecodedIdToken;
  body: {
    mobileNumber: string;
    fullName?: string;
    email?: string | null;
    preferredLanguage?: 'en' | 'bn';
  };
};

export async function syncProfileService(input: SyncProfileInput) {
  const { firebaseUser, body } = input;

  const { data: existing, error: existingError } = await supabaseAdmin
    .from('profiles')
    .select('*')
    .eq('firebase_uid', firebaseUser.uid)
    .maybeSingle();

  if (existingError) {
    throw existingError;
  }

  if (existing) {
    const { data, error } = await supabaseAdmin
      .from('profiles')
      .update({
        last_login_at: new Date().toISOString(),
        preferred_language: body.preferredLanguage || existing.preferred_language,
      })
      .eq('id', existing.id)
      .select('*')
      .single();

    if (error) throw error;

    return data;
  }

  const phoneNumber = firebaseUser.phone_number || body.mobileNumber;

  const { data, error } = await supabaseAdmin
    .from('profiles')
    .insert({
      firebase_uid: firebaseUser.uid,
      mobile_number: phoneNumber,
      full_name: body.fullName || 'User',
      email: body.email || null,
      preferred_language: body.preferredLanguage || 'en',
      last_login_at: new Date().toISOString(),
    })
    .select('*')
    .single();

  if (error) throw error;

  // Link pending family invites after new profile creation.
  await supabaseAdmin
    .from('patient_family_members')
    .update({
      profile_id: data.id,
      status: 'active',
      joined_at: new Date().toISOString(),
    })
    .eq('invited_mobile_number', phoneNumber)
    .eq('status', 'pending');

  // Link patient profile if same mobile number exists.
  await supabaseAdmin
    .from('patient_profiles')
    .update({
      linked_profile_id: data.id,
    })
    .eq('mobile_number', phoneNumber)
    .is('linked_profile_id', null);

  return data;
}
```

---

# 18. Patient APIs Implementation Notes

## Required permission

* Get patients: owner/shared/linked
* Create patient: logged-in user
* Update patient: owner only
* Archive patient: owner only
* Toggle alerts: owner only

## Get accessible patients query

```ts
export async function getAccessiblePatients(profileId: string) {
  const { data: ownedPatients, error: ownedError } = await supabaseAdmin
    .from('patient_profiles')
    .select('*')
    .eq('owner_profile_id', profileId)
    .eq('status', 'active');

  if (ownedError) throw ownedError;

  const { data: sharedRows, error: sharedError } = await supabaseAdmin
    .from('patient_family_members')
    .select('patient_profile_id, patient_profiles(*)')
    .eq('profile_id', profileId)
    .eq('status', 'active');

  if (sharedError) throw sharedError;

  const { data: linkedPatients, error: linkedError } = await supabaseAdmin
    .from('patient_profiles')
    .select('*')
    .eq('linked_profile_id', profileId)
    .eq('status', 'active');

  if (linkedError) throw linkedError;

  const sharedPatients =
    sharedRows?.map((row: any) => row.patient_profiles).filter(Boolean) || [];

  const all = [...(ownedPatients || []), ...sharedPatients, ...(linkedPatients || [])];

  const unique = Array.from(new Map(all.map((p) => [p.id, p])).values());

  return unique;
}
```

---

# 19. Medicine Create Implementation Logic

When medicine is created:

1. Validate patient access
2. Confirm logged-in user is owner
3. Insert medicine
4. Insert schedule times
5. Insert schedule days if custom days
6. Generate dose logs for today + next 7 days
7. Return medicine details

## Important

Use transaction-like behavior if possible. Supabase JS does not have normal multi-query transactions unless using RPC. For safer production, create a Postgres function for complex medicine creation later.

For MVP, service-level sequence is okay, but handle rollback if needed.

---

# 20. Dose Generation Utility

## `src/utils/dose-generator.ts`

```ts
type Medicine = {
  id: string;
  patient_profile_id: string;
  start_date: string;
  end_date: string | null;
  repeat_type: 'daily' | 'custom_days';
};

type ScheduleTime = {
  id: string;
  reminder_time: string;
};

type ScheduleDay = {
  day_of_week: number;
};

export function shouldCreateDoseForDate(
  medicine: Medicine,
  date: Date,
  scheduleDays: ScheduleDay[]
) {
  const dateOnly = date.toISOString().slice(0, 10);

  if (dateOnly < medicine.start_date) return false;

  if (medicine.end_date && dateOnly > medicine.end_date) return false;

  if (medicine.repeat_type === 'daily') return true;

  const day = date.getDay();

  return scheduleDays.some((item) => item.day_of_week === day);
}

export function buildScheduledAt(date: Date, reminderTime: string) {
  const dateOnly = date.toISOString().slice(0, 10);

  return new Date(`${dateOnly}T${reminderTime}:00`);
}
```

## Important timezone note

Because users are India-first, store `scheduled_at` carefully. For MVP, use Asia/Kolkata timing consistently from mobile/API.

Better later:

```txt
Store patient timezone.
Generate scheduled_at using timezone-aware library.
```

Install:

```bash
yarn add date-fns date-fns-tz
```

---

# 21. Generate Upcoming Doses Service

```ts
import { supabaseAdmin } from '../../config/supabase';
import { shouldCreateDoseForDate } from '../../utils/dose-generator';

export async function generateUpcomingDosesForMedicine(
  medicineId: string,
  days = 7
) {
  const { data: medicine, error: medicineError } = await supabaseAdmin
    .from('medicines')
    .select('*')
    .eq('id', medicineId)
    .single();

  if (medicineError) throw medicineError;

  const { data: times, error: timesError } = await supabaseAdmin
    .from('medicine_schedule_times')
    .select('*')
    .eq('medicine_id', medicineId)
    .eq('is_active', true);

  if (timesError) throw timesError;

  const { data: scheduleDays, error: daysError } = await supabaseAdmin
    .from('medicine_schedule_days')
    .select('*')
    .eq('medicine_id', medicineId);

  if (daysError) throw daysError;

  const rows = [];

  for (let offset = 0; offset <= days; offset++) {
    const date = new Date();
    date.setDate(date.getDate() + offset);

    if (!shouldCreateDoseForDate(medicine, date, scheduleDays || [])) {
      continue;
    }

    const doseDate = date.toISOString().slice(0, 10);

    for (const time of times || []) {
      rows.push({
        medicine_id: medicine.id,
        patient_profile_id: medicine.patient_profile_id,
        schedule_time_id: time.id,
        dose_date: doseDate,
        scheduled_time: time.reminder_time,
        scheduled_at: `${doseDate}T${time.reminder_time}+05:30`,
        status: 'pending',
      });
    }
  }

  if (!rows.length) {
    return [];
  }

  const { data, error } = await supabaseAdmin
    .from('medicine_dose_logs')
    .upsert(rows, {
      onConflict: 'medicine_id,dose_date,scheduled_time',
      ignoreDuplicates: true,
    })
    .select('*');

  if (error) throw error;

  return data;
}
```

---

# 22. Dose Action Implementation

## Mark taken logic

When user marks taken:

1. Verify user can mark dose
2. Update dose status:

   * If already missed, set `taken_late`
   * Else `taken`
3. Set `action_at`
4. Set `marked_by_profile_id`
5. Reduce medicine stock if quantity available exists
6. Create stock log
7. Return updated dose

## Service idea

```ts
export async function markDoseTakenService({
  profileId,
  doseLogId,
  actionAt,
  clientEventId,
  sourceDeviceId,
}: {
  profileId: string;
  doseLogId: string;
  actionAt: string;
  clientEventId?: string;
  sourceDeviceId?: string;
}) {
  const { data: dose, error: doseError } = await supabaseAdmin
    .from('medicine_dose_logs')
    .select('*, medicines(*)')
    .eq('id', doseLogId)
    .single();

  if (doseError) throw doseError;

  await assertCanMarkDose(profileId, dose.patient_profile_id);

  const newStatus = dose.status === 'missed' ? 'taken_late' : 'taken';

  const { data: updatedDose, error: updateError } = await supabaseAdmin
    .from('medicine_dose_logs')
    .update({
      status: newStatus,
      action_at: actionAt,
      marked_by_profile_id: profileId,
      client_event_id: clientEventId || null,
      source_device_id: sourceDeviceId || null,
    })
    .eq('id', doseLogId)
    .select('*')
    .single();

  if (updateError) throw updateError;

  const medicine = dose.medicines;

  if (medicine?.quantity_available !== null) {
    const nextQty = Math.max(Number(medicine.quantity_available) - 1, 0);

    await supabaseAdmin
      .from('medicines')
      .update({
        quantity_available: nextQty,
        updated_by_profile_id: profileId,
      })
      .eq('id', medicine.id);

    await supabaseAdmin.from('medicine_stock_logs').insert({
      medicine_id: medicine.id,
      patient_profile_id: dose.patient_profile_id,
      change_quantity: -1,
      quantity_after: nextQty,
      reason: 'dose_taken',
      related_dose_log_id: doseLogId,
      created_by_profile_id: profileId,
    });
  }

  return updatedDose;
}
```

---

# 23. Family Alert Sending Logic

When dose is missed:

1. Find dose
2. Mark as `missed`
3. Check `patient_profiles.family_alerts_enabled`
4. Find active family members with `can_receive_alerts = true`
5. Create alert
6. Send FCM push to their device tokens
7. Store `notification_logs`

## Important

Do not send medical advice. Only send reminder status.

Example:

```txt
Father missed Metformin 500mg at 8:00 AM.
```

---

# 24. FCM Push Service

## `src/services/notification.service.ts`

```ts
import { firebaseAdmin } from '../config/firebase';
import { supabaseAdmin } from '../config/supabase';

export async function sendPushToProfiles({
  profileIds,
  title,
  body,
  data,
}: {
  profileIds: string[];
  title: string;
  body: string;
  data?: Record<string, string>;
}) {
  if (!profileIds.length) return [];

  const { data: tokens, error } = await supabaseAdmin
    .from('device_tokens')
    .select('fcm_token, profile_id')
    .in('profile_id', profileIds)
    .eq('is_active', true);

  if (error) throw error;

  if (!tokens?.length) return [];

  const results = [];

  for (const token of tokens) {
    try {
      const messageId = await firebaseAdmin.messaging().send({
        token: token.fcm_token,
        notification: {
          title,
          body,
        },
        data: data || {},
      });

      results.push({
        profileId: token.profile_id,
        fcmToken: token.fcm_token,
        status: 'sent',
        messageId,
      });
    } catch (error: any) {
      results.push({
        profileId: token.profile_id,
        fcmToken: token.fcm_token,
        status: 'failed',
        error: error.message,
      });

      // Optional: deactivate invalid tokens
      if (
        error.code === 'messaging/registration-token-not-registered' ||
        error.code === 'messaging/invalid-registration-token'
      ) {
        await supabaseAdmin
          .from('device_tokens')
          .update({ is_active: false })
          .eq('fcm_token', token.fcm_token);
      }
    }
  }

  return results;
}
```

---

# 25. Offline Sync Push Logic

## Supported events in MVP

```txt
mark_dose_taken
mark_dose_skipped
snooze_dose
create_health_log
```

## Sync push flow

```txt
Mobile sends queued events
→ API checks clientEventId
→ If already processed, skip
→ Validate permission
→ Apply action
→ Store sync_events
→ Return per-event result
```

## Important rule

`client_event_id` must be unique per profile.

This prevents duplicate actions when mobile retries.

---

# 26. Health Logs Implementation

Health log create is simple:

1. Verify patient access
2. Insert health log
3. Save `client_event_id` for offline sync
4. Return log

Validation should ensure:

* Symptom requires symptom name
* BP requires systolic + diastolic
* Sugar requires sugar value
* Fever requires temperature

---

# 27. Prescription Upload Implementation

Use signed upload URL flow.

## Flow

```txt
Mobile asks API for upload URL
→ API validates patient access
→ API creates storage path
→ API creates signed upload URL
→ Mobile uploads file
→ Mobile calls save metadata API
```

## Path format

```txt
patient_profiles/{patientId}/prescriptions/{timestamp}-{fileName}
```

## API security

Before generating signed URL:

```txt
assertCanViewPatient(profileId, patientId)
```

Prefer owner-only upload, or allow family member upload. For MVP, recommended:

```txt
Owner can upload prescription.
Family member can view.
```

---

# 28. Reports Implementation

Reports should be read-only aggregation APIs.

## Medicine adherence summary query

Count from `medicine_dose_logs`:

```txt
total = all logs in date range
taken = status taken
takenLate = status taken_late
missed = status missed
skipped = status skipped
pending = status pending
```

## Health report query

Filter `health_logs` by:

```txt
patient_profile_id
from date
to date
log_type optional
```

For MVP, do aggregation in API code. Later optimize with SQL views.

---

# 29. Public App Settings API

## `GET /api/public/app-settings`

Return only `is_public = true`.

Transform settings rows into object:

```json
{
  "maintenanceMode": {
    "enabled": false,
    "message": ""
  },
  "forceUpdate": {
    "enabled": false,
    "minimumAndroidVersion": "1.0.0"
  },
  "supportContact": {},
  "safetyDisclaimer": {}
}
```

---

# 30. Cron Security

Cron endpoints should require secret header.

```txt
x-cron-secret: <CRON_SECRET>
```

## Middleware

```ts
import { NextFunction, Request, Response } from 'express';
import { env } from '../config/env';
import { AppError } from '../utils/app-error';

export function cronAuthMiddleware(
  req: Request,
  _res: Response,
  next: NextFunction
) {
  const secret = req.headers['x-cron-secret'];

  if (!secret || secret !== env.CRON_SECRET) {
    return next(new AppError('Invalid cron secret', 401, 'CRON_UNAUTHORIZED'));
  }

  next();
}
```

---

# 31. Cron Job Implementation Order

## 1. Generate upcoming dose logs

```http
POST /api/cron/doses/generate-upcoming
```

Run daily.

---

## 2. Mark missed doses

```http
POST /api/cron/doses/mark-missed
```

Run every 10–15 minutes.

---

## 3. Send pending alerts

```http
POST /api/cron/alerts/send
```

Run every 10–15 minutes.

---

## 4. Generate expiry alerts

```http
POST /api/cron/alerts/expiry
```

Run daily.

---

## 5. Generate refill alerts

```http
POST /api/cron/alerts/refill
```

Run daily.

---

# 32. Vercel Configuration

## `vercel.json`

```json
{
  "version": 2,
  "functions": {
    "api/index.ts": {
      "maxDuration": 30
    }
  },
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "/api/index.ts"
    }
  ],
  "crons": [
    {
      "path": "/api/cron/doses/generate-upcoming",
      "schedule": "0 1 * * *"
    },
    {
      "path": "/api/cron/doses/mark-missed",
      "schedule": "*/15 * * * *"
    },
    {
      "path": "/api/cron/alerts/send",
      "schedule": "*/15 * * * *"
    },
    {
      "path": "/api/cron/alerts/expiry",
      "schedule": "0 2 * * *"
    },
    {
      "path": "/api/cron/alerts/refill",
      "schedule": "0 3 * * *"
    }
  ]
}
```

Note: depending on your Vercel plan and cron support, you may need to adjust. For development, call cron APIs manually.

---

# 33. Package Dependencies

```bash
yarn add express cors dotenv zod @supabase/supabase-js firebase-admin date-fns date-fns-tz
yarn add -D typescript ts-node @types/express @types/cors
```

Optional:

```bash
yarn add helmet compression
```

---

# 34. Recommended Route Build Priority

## Phase 1 — Foundation

```txt
/api/health
GET /api/public/app-settings
POST /api/mobile/auth/sync-profile
GET /api/mobile/profile/me
PATCH /api/mobile/profile/me
```

---

## Phase 2 — Patient Profiles

```txt
GET /api/mobile/patients
POST /api/mobile/patients
GET /api/mobile/patients/:patientId
PATCH /api/mobile/patients/:patientId
PATCH /api/mobile/patients/:patientId/archive
PATCH /api/mobile/patients/:patientId/family-alerts
```

---

## Phase 3 — Medicines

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

## Phase 4 — Doses

```txt
GET /api/mobile/doses/today
GET /api/mobile/patients/:patientId/dose-logs
PATCH /api/mobile/doses/:doseLogId/taken
PATCH /api/mobile/doses/:doseLogId/skipped
PATCH /api/mobile/doses/:doseLogId/snooze
POST /api/mobile/doses/generate-upcoming
```

---

## Phase 5 — Offline Sync

```txt
GET /api/mobile/sync/pull
POST /api/mobile/sync/push
```

---

## Phase 6 — Family + Notifications

```txt
GET /api/mobile/patients/:patientId/family-members
POST /api/mobile/patients/:patientId/family-members
PATCH /api/mobile/patients/:patientId/family-members/:memberId/remove
POST /api/mobile/family/accept-invites
POST /api/mobile/device-tokens
POST /api/mobile/device-tokens/deactivate
```

---

## Phase 7 — Health Logs

```txt
GET /api/mobile/patients/:patientId/health-logs
POST /api/mobile/patients/:patientId/health-logs
PATCH /api/mobile/health-logs/:logId
DELETE /api/mobile/health-logs/:logId
```

---

## Phase 8 — Reports + Prescriptions

```txt
GET /api/mobile/patients/:patientId/reports/summary
GET /api/mobile/patients/:patientId/reports/medicine-adherence
GET /api/mobile/patients/:patientId/reports/health

GET /api/mobile/patients/:patientId/prescriptions
POST /api/mobile/prescriptions/upload-url
POST /api/mobile/patients/:patientId/prescriptions
DELETE /api/mobile/prescriptions/:prescriptionId
```

---

## Phase 9 — Support + Data Requests

```txt
POST /api/mobile/support-tickets
GET /api/mobile/support-tickets
GET /api/mobile/support-tickets/:ticketId

POST /api/mobile/data-requests/export
POST /api/mobile/data-requests/delete-account
GET /api/mobile/data-requests
```

---

## Phase 10 — Admin + Cron

```txt
/api/admin/*
/api/cron/*
```

---

# 35. API Development Rule

For each API module, follow this checklist:

```txt
1. Add route file
2. Add validator
3. Add controller
4. Add service
5. Add permission check
6. Add Supabase query
7. Add standard response
8. Test with Postman/Thunder Client
9. Test invalid token
10. Test no-permission case
```

---

# 36. First Implementation Target

Your first backend milestone should be:

```txt
Health endpoint
Public app settings
Firebase auth middleware
Profile sync
Get profile
Create patient profile
Get patient profiles
```

Once this works, mobile login + first profile creation can start.

---
