## Step 9: Admin Panel Structure

**App:** Medicine Reminder + Family Health Log
**Admin:** React + Vite + Supabase/API Bridge + Vercel
**Purpose:** Support, monitoring, app settings, and user/data request management.

---

# 1. Admin Panel Goal

The admin panel should not become a heavy medical-management system in MVP.

Its main purpose is:

```text
Monitor users
View patient/medicine data for support
Manage support tickets
Handle export/delete requests
Control app settings
Monitor app usage
```

Admin should **not** give medical advice or edit user medicine schedules in MVP.

---

# 2. Recommended Tech Stack

```text
React + Vite
TypeScript
React Router
TanStack Query
React Hook Form
Zod
Tailwind CSS or simple CSS modules
API Bridge for backend calls
```

Recommended:

```bash
yarn add react-router-dom @tanstack/react-query react-hook-form zod @hookform/resolvers
```

For UI, you can use:

```text
Option A: Tailwind + custom components
Option B: shadcn/ui
Option C: Material UI
```

My recommendation: **Tailwind + simple custom components**, because this admin is mostly tables/forms.

---

# 3. Root Folder Structure

```text
medicine-reminder-admin/
├── src/
├── public/
├── .env
├── index.html
├── package.json
├── vite.config.ts
└── tsconfig.json
```

---

# 4. Main `src` Structure

```text
src/
├── app/
├── assets/
├── components/
├── config/
├── constants/
├── features/
├── hooks/
├── layouts/
├── routes/
├── services/
├── store/
├── theme/
├── types/
└── utils/
```

---

# 5. App Layer

```text
src/app/
├── App.tsx
├── AppProviders.tsx
└── ErrorBoundary.tsx
```

## `AppProviders.tsx`

Wrap:

```text
React Query Provider
Router
Auth Provider / Store
Toast Provider
Theme Provider, optional
```

---

# 6. Routing Structure

```text
src/routes/
├── AppRoutes.tsx
├── ProtectedRoute.tsx
├── PublicRoute.tsx
└── routePaths.ts
```

## Main route paths

```text
/login

/admin/dashboard
/admin/users
/admin/users/:userId

/admin/patients
/admin/patients/:patientId

/admin/medicines
/admin/medicines/:medicineId

/admin/reports

/admin/support-tickets
/admin/support-tickets/:ticketId

/admin/data-requests
/admin/data-requests/:requestId

/admin/app-settings
/admin/audit-logs
```

---

# 7. Layout Structure

```text
src/layouts/
├── AdminLayout.tsx
├── AuthLayout.tsx
├── Sidebar.tsx
├── Topbar.tsx
└── PageContainer.tsx
```

## Admin layout

```text
Sidebar left
Topbar top
Page content center
```

## Sidebar groups

```text
Overview
 └── Dashboard

User Management
 ├── Users
 └── Patient Profiles

Medicine Monitoring
 ├── Medicines
 └── Reports

Support
 ├── Support Tickets
 └── Data Requests

System
 ├── App Settings
 └── Audit Logs
```

---

# 8. Feature Modules

```text
src/features/
├── auth/
├── dashboard/
├── users/
├── patients/
├── medicines/
├── reports/
├── supportTickets/
├── dataRequests/
├── appSettings/
└── auditLogs/
```

Each feature should follow:

```text
feature/
├── pages/
├── components/
├── services/
├── hooks/
├── schemas/
└── types.ts
```

---

# 9. Auth Feature

```text
src/features/auth/
├── pages/
│   └── LoginPage.tsx
├── components/
│   └── LoginForm.tsx
├── services/
│   └── authService.ts
├── hooks/
│   └── useAdminAuth.ts
└── types.ts
```

## MVP auth options

### Option A — Simple admin key login

Admin enters email/password or admin key, then app stores admin token.

### Option B — Supabase Auth

Use Supabase Auth for admin login and check `admin_users`.

### Option C — Custom backend login

Use API bridge login and JWT.

**Recommended for MVP:** **Option B — Supabase Auth + `admin_users` table**

Reason: more production-friendly than admin key.

---

# 10. Dashboard Feature

```text
src/features/dashboard/
├── pages/
│   └── DashboardPage.tsx
├── components/
│   ├── StatCard.tsx
│   ├── RecentSupportTickets.tsx
│   ├── PendingDataRequests.tsx
│   └── UsageSummaryCard.tsx
├── services/
│   └── dashboardService.ts
└── hooks/
    └── useDashboardSummary.ts
```

## Dashboard cards

Show:

```text
Total users
Total patient profiles
Active medicines
Missed doses today
Open support tickets
Pending data requests
```

Optional later:

```text
Daily active users
Medicine added this week
Health logs created this week
Push notification failures
```

---

# 11. Users Feature

```text
src/features/users/
├── pages/
│   ├── UsersListPage.tsx
│   └── UserDetailsPage.tsx
├── components/
│   ├── UsersTable.tsx
│   ├── UserStatusBadge.tsx
│   ├── UserProfileCard.tsx
│   └── UserPatientProfilesTable.tsx
├── services/
│   └── userService.ts
├── hooks/
│   ├── useUsers.ts
│   └── useUserDetails.ts
└── types.ts
```

## Users list columns

```text
Name
Mobile number
Email
Preferred language
Patient profiles count
Status
Created date
Last login
Actions
```

## User details page

Show:

```text
Basic profile
Patient profiles owned
Shared patient profiles
Device tokens
Support tickets
Data requests
```

## Admin actions

For MVP:

```text
View user
Disable user, optional
Enable user, optional
```

Do not delete users directly from the list. Use data request workflow.

---

# 12. Patient Profiles Feature

```text
src/features/patients/
├── pages/
│   ├── PatientsListPage.tsx
│   └── PatientDetailsPage.tsx
├── components/
│   ├── PatientsTable.tsx
│   ├── PatientStatusBadge.tsx
│   ├── PatientSummaryCard.tsx
│   ├── PatientMedicinesTable.tsx
│   ├── PatientFamilyMembersTable.tsx
│   └── PatientHealthLogsPreview.tsx
├── services/
│   └── patientService.ts
├── hooks/
│   ├── usePatients.ts
│   └── usePatientDetails.ts
└── types.ts
```

## Patient list columns

```text
Patient name
Relationship
Owner name
Owner mobile
Family members count
Active medicines count
Family alerts enabled
Status
Created date
Actions
```

## Patient details page

Show:

```text
Basic patient info
Owner info
Emergency contact
Family members
Active medicines
Recent dose logs
Recent health logs
Prescriptions metadata
```

Admin should view this mostly for support/debugging.

---

# 13. Medicines Feature

```text
src/features/medicines/
├── pages/
│   ├── MedicinesListPage.tsx
│   └── MedicineDetailsPage.tsx
├── components/
│   ├── MedicinesTable.tsx
│   ├── MedicineStatusBadge.tsx
│   ├── ExpiryStatusBadge.tsx
│   ├── StockStatusBadge.tsx
│   ├── MedicineScheduleSummary.tsx
│   └── RecentDoseLogsTable.tsx
├── services/
│   └── medicineService.ts
├── hooks/
│   ├── useMedicines.ts
│   └── useMedicineDetails.ts
└── types.ts
```

## Medicines list columns

```text
Medicine name
Patient name
Owner mobile
Status
Schedule summary
Quantity left
Low-stock threshold
Expiry date
Expiry status
Created date
Actions
```

## Filters

```text
Search by medicine name
Search by owner mobile
Status: active/paused/archived
Expiry: expiring soon/expired
Stock: low stock
```

## Admin action

For MVP:

```text
View only
```

Avoid admin editing medicine schedules to reduce medical responsibility risk.

---

# 14. Reports Feature

```text
src/features/reports/
├── pages/
│   └── ReportsOverviewPage.tsx
├── components/
│   ├── DateRangeFilter.tsx
│   ├── UsageMetricCard.tsx
│   ├── MedicineUsageSummary.tsx
│   ├── DoseStatusSummary.tsx
│   └── HealthLogsSummary.tsx
├── services/
│   └── reportService.ts
├── hooks/
│   └── useAdminReports.ts
└── types.ts
```

## Admin report metrics

```text
New users
New patient profiles
Medicines added
Dose logs generated
Taken doses
Missed doses
Skipped doses
Health logs added
Prescription uploads
Support tickets
```

This is usage monitoring, not patient medical reporting.

---

# 15. Support Tickets Feature

```text
src/features/supportTickets/
├── pages/
│   ├── SupportTicketsListPage.tsx
│   └── SupportTicketDetailsPage.tsx
├── components/
│   ├── SupportTicketsTable.tsx
│   ├── SupportTicketStatusBadge.tsx
│   ├── SupportTicketMessageCard.tsx
│   └── SupportTicketStatusForm.tsx
├── services/
│   └── supportTicketService.ts
├── hooks/
│   ├── useSupportTickets.ts
│   └── useSupportTicketDetails.ts
├── schemas/
│   └── supportTicketSchema.ts
└── types.ts
```

## Support ticket list columns

```text
Subject
User
Mobile number
Status
Created date
Resolved date
Actions
```

## Statuses

```text
Open
In Progress
Resolved
Closed
```

## Admin can

```text
View ticket
Add admin note
Change status
Mark resolved
```

---

# 16. Data Requests Feature

```text
src/features/dataRequests/
├── pages/
│   ├── DataRequestsListPage.tsx
│   └── DataRequestDetailsPage.tsx
├── components/
│   ├── DataRequestsTable.tsx
│   ├── DataRequestStatusBadge.tsx
│   └── DataRequestActionForm.tsx
├── services/
│   └── dataRequestService.ts
├── hooks/
│   ├── useDataRequests.ts
│   └── useDataRequestDetails.ts
├── schemas/
│   └── dataRequestSchema.ts
└── types.ts
```

## Data request types

```text
Export Data
Delete Account
```

## Statuses

```text
Pending
Processing
Completed
Rejected
```

## Admin can

```text
View request
Add admin note
Mark processing
Mark completed
Reject request with reason
```

For delete account requests, final implementation should soft-delete or anonymize carefully.

---

# 17. App Settings Feature

```text
src/features/appSettings/
├── pages/
│   └── AppSettingsPage.tsx
├── components/
│   ├── MaintenanceModeForm.tsx
│   ├── ForceUpdateForm.tsx
│   ├── SupportContactForm.tsx
│   ├── SafetyDisclaimerForm.tsx
│   ├── TermsPolicyForm.tsx
│   └── SettingsCard.tsx
├── services/
│   └── appSettingsService.ts
├── hooks/
│   └── useAppSettings.ts
├── schemas/
│   └── appSettingsSchema.ts
└── types.ts
```

## Admin-manageable settings

```text
Maintenance mode
Force update
Minimum Android version
Minimum iOS version
Support contact
Safety disclaimer
Terms and conditions
Privacy policy
```

## Settings data format

These are stored in `app_settings.setting_value` as JSON.

Example:

```json
{
  "enabled": true,
  "message": "App is under maintenance. Please try again later."
}
```

---

# 18. Audit Logs Feature

```text
src/features/auditLogs/
├── pages/
│   └── AuditLogsPage.tsx
├── components/
│   └── AuditLogsTable.tsx
├── services/
│   └── auditLogService.ts
├── hooks/
│   └── useAuditLogs.ts
└── types.ts
```

## Audit log columns

```text
Admin
Action
Entity type
Entity ID
Created date
IP address
```

MVP can show audit logs later, but keep the table ready.

---

# 19. Shared Components

```text
src/components/
├── base/
│   ├── Button.tsx
│   ├── Input.tsx
│   ├── Textarea.tsx
│   ├── Select.tsx
│   ├── Badge.tsx
│   ├── Card.tsx
│   ├── Modal.tsx
│   ├── ConfirmDialog.tsx
│   ├── Spinner.tsx
│   └── EmptyState.tsx
│
├── table/
│   ├── DataTable.tsx
│   ├── TablePagination.tsx
│   ├── TableSearch.tsx
│   └── TableFilters.tsx
│
├── feedback/
│   ├── Toast.tsx
│   └── ErrorState.tsx
│
└── layout/
    ├── PageHeader.tsx
    ├── StatCard.tsx
    └── SectionCard.tsx
```

---

# 20. Services Layer

```text
src/services/
├── apiClient.ts
├── adminAuthClient.ts
├── endpoints.ts
└── queryClient.ts
```

## `apiClient.ts`

Responsibilities:

```text
Base URL
Attach admin token
Handle standard response
Handle errors
Logout on 401
```

Example response expected:

```json
{
  "success": true,
  "data": {}
}
```

---

# 21. Config

```text
src/config/
├── env.ts
└── appConfig.ts
```

## `.env`

```env
VITE_API_BASE_URL=https://your-api.vercel.app
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

If using Supabase Auth for admin login, admin app needs anon key. It should still call your API for protected admin data.

---

# 22. Store

Use Zustand or React Context.

```text
src/store/
├── authStore.ts
└── uiStore.ts
```

## `authStore`

Stores:

```text
Admin session
Admin user
Token
Login state
```

## `uiStore`

Stores:

```text
Sidebar collapsed
Theme mode
Toast state, optional
```

---

# 23. Types

```text
src/types/
├── api.ts
├── user.ts
├── patient.ts
├── medicine.ts
├── supportTicket.ts
├── dataRequest.ts
├── appSettings.ts
└── common.ts
```

---

# 24. Utils

```text
src/utils/
├── dateUtils.ts
├── formatUtils.ts
├── statusUtils.ts
├── validationUtils.ts
└── errorUtils.ts
```

---

# 25. Admin Sidebar Menu

Recommended menu:

```text
Dashboard

User Management
- Users
- Patient Profiles

Medicine Monitoring
- Medicines
- Reports

Support
- Support Tickets
- Data Requests

System
- App Settings
- Audit Logs
```

---

# 26. Admin API Mapping

## Dashboard

```text
GET /api/admin/dashboard/summary
```

## Users

```text
GET /api/admin/users
GET /api/admin/users/:profileId
PATCH /api/admin/users/:profileId/status
```

## Patients

```text
GET /api/admin/patients
GET /api/admin/patients/:patientId
```

## Medicines

```text
GET /api/admin/medicines
GET /api/admin/medicines/:medicineId
```

## Reports

```text
GET /api/admin/reports/usage
```

## Support Tickets

```text
GET /api/admin/support-tickets
GET /api/admin/support-tickets/:ticketId
PATCH /api/admin/support-tickets/:ticketId/status
```

## Data Requests

```text
GET /api/admin/data-requests
GET /api/admin/data-requests/:requestId
PATCH /api/admin/data-requests/:requestId/status
```

## App Settings

```text
GET /api/admin/app-settings
PATCH /api/admin/app-settings/:settingKey
```

---

# 27. Admin Page List

## Auth

1. Login page

## Dashboard

2. Dashboard page

## User Management

3. Users list page
4. User details page
5. Patient profiles list page
6. Patient profile details page

## Medicine Monitoring

7. Medicines list page
8. Medicine details page
9. Reports overview page

## Support

10. Support tickets list page
11. Support ticket details page
12. Data requests list page
13. Data request details page

## System

14. App settings page
15. Audit logs page

---

# 28. Recommended MVP Build Order

## Phase 1 — Admin Foundation

```text
1. Create Vite React app
2. Setup TypeScript
3. Setup router
4. Setup layout/sidebar/topbar
5. Setup API client
6. Setup React Query
7. Setup auth guard
```

---

## Phase 2 — Auth + Dashboard

```text
1. Admin login
2. Protected routes
3. Dashboard summary API integration
4. Stat cards
```

---

## Phase 3 — Users + Patients

```text
1. Users list
2. User details
3. Patient profiles list
4. Patient details
```

---

## Phase 4 — Medicines + Reports

```text
1. Medicines list
2. Medicine details
3. Reports overview
```

---

## Phase 5 — Support + Data Requests

```text
1. Support tickets list
2. Support ticket details
3. Update ticket status
4. Data requests list
5. Data request details
6. Update request status
```

---

## Phase 6 — App Settings

```text
1. Maintenance mode form
2. Force update form
3. Support contact form
4. Safety disclaimer form
5. Terms/privacy editor
```

---

## Phase 7 — Polish

```text
1. Empty states
2. Loading states
3. Error handling
4. Pagination
5. Search/filter
6. Audit logs
```

---

# 29. Admin MVP Priority

For the first admin MVP, build only these pages first:

```text
Login
Dashboard
Users list
Patient profiles list
Medicines list
Support tickets
Data requests
App settings
```

Details pages can come right after list pages.

---

# 30. Admin UX Rules

Keep admin UX simple:

```text
Do not overload tables
Use search and filters
Use clear status badges
Use read-only views for medicines
Show warning for health-related data
Avoid medical advice language
Log admin actions
```

Add disclaimer in admin medicine/patient details:

```text
This information is user-entered and is shown only for support/debugging. Admins should not provide medical advice.
```

---

# 31. Suggested Admin Theme

Use clean dashboard style:

```text
Background: #F8FAFC
Primary: #2563EB or teal
Success: #16A34A
Warning: #F59E0B
Danger: #DC2626
Text: #0F172A
Muted text: #64748B
```

For health app trust, avoid flashy colors. Use calm, readable UI.

---

# 32. Final Admin Structure Summary

```text
src/
├── app
├── layouts
├── routes
├── features
│   ├── auth
│   ├── dashboard
│   ├── users
│   ├── patients
│   ├── medicines
│   ├── reports
│   ├── supportTickets
│   ├── dataRequests
│   ├── appSettings
│   └── auditLogs
├── components
├── services
├── store
├── types
└── utils
```

This structure is enough for the MVP admin panel and can scale later for subscriptions, pharmacy partners, analytics, and PDF report management.
