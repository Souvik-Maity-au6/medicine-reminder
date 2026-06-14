## Step 8: Mobile Folder Structure

**App:** Medicine Reminder + Family Health Log
**Mobile:** React Native
**Auth:** Firebase OTP
**Offline:** SQLite
**Notifications:** Local notifications + FCM
**Languages:** English + Bengali

---

# 1. Recommended Root Structure

```txt
medicine-reminder-mobile/
├── android/
├── ios/
├── src/
├── assets/
├── .env
├── app.json
├── babel.config.js
├── index.js
├── package.json
└── tsconfig.json
```

---

# 2. Main `src` Structure

```txt
src/
├── app/
├── assets/
├── components/
├── config/
├── constants/
├── db/
├── features/
├── hooks/
├── i18n/
├── navigation/
├── notifications/
├── services/
├── store/
├── sync/
├── theme/
├── types/
└── utils/
```

---

# 3. `app/` — App Entry Layer

```txt
src/app/
├── App.tsx
├── AppInitGate.tsx
├── AppProviders.tsx
└── ErrorBoundary.tsx
```

## Purpose

This layer controls app startup.

### `App.tsx`

Main app root.

### `AppProviders.tsx`

Wraps:

* Theme provider
* Navigation container
* Store provider
* i18n provider
* Safe area provider

### `AppInitGate.tsx`

Handles:

* Load saved auth session
* Initialize SQLite
* Load app settings
* Register FCM token
* Check maintenance mode
* Check force update
* Pull sync data

### `ErrorBoundary.tsx`

Catches app-level UI errors.

---

# 4. `navigation/` — Navigation Setup

```txt
src/navigation/
├── RootNavigator.tsx
├── AuthNavigator.tsx
├── MainTabNavigator.tsx
├── HomeStackNavigator.tsx
├── MedicinesStackNavigator.tsx
├── FamilyStackNavigator.tsx
├── ReportsStackNavigator.tsx
├── MenuStackNavigator.tsx
├── navigationRef.ts
└── types.ts
```

## Navigation tree

```txt
RootNavigator
├── Splash
├── AuthNavigator
└── MainTabNavigator
```

## Main tabs

```txt
Home / Medicines / Family / Reports / Menu
```

---

# 5. `features/` — Main Feature Modules

Use feature-based folders so the app stays clean.

```txt
src/features/
├── auth/
├── onboarding/
├── home/
├── patients/
├── family/
├── medicines/
├── doses/
├── healthLogs/
├── reports/
├── prescriptions/
├── alerts/
├── settings/
├── support/
└── dataRequests/
```

Each feature can have:

```txt
featureName/
├── screens/
├── components/
├── hooks/
├── services/
├── types.ts
└── utils.ts
```

---

# 6. Auth Feature

```txt
src/features/auth/
├── screens/
│   ├── LoginScreen.tsx
│   ├── OtpVerificationScreen.tsx
│   └── CreateProfileScreen.tsx
├── components/
│   ├── PhoneInput.tsx
│   └── OtpInput.tsx
├── services/
│   └── authService.ts
├── hooks/
│   └── useAuth.ts
└── types.ts
```

## Handles

* Mobile number login
* Firebase OTP
* OTP verification
* Profile sync with backend
* Logout

---

# 7. Onboarding Feature

```txt
src/features/onboarding/
├── screens/
│   └── SafetyDisclaimerScreen.tsx
├── components/
│   └── DisclaimerCard.tsx
└── hooks/
    └── useOnboarding.ts
```

## Handles

* Safety disclaimer
* First-time onboarding completion

---

# 8. Home Feature

```txt
src/features/home/
├── screens/
│   └── HomeScreen.tsx
├── components/
│   ├── PatientSelector.tsx
│   ├── TodayProgressCard.tsx
│   ├── DoseCard.tsx
│   ├── AlertSummaryCard.tsx
│   └── EmptyHomeState.tsx
├── hooks/
│   └── useTodayDoses.ts
└── types.ts
```

## Home screen sections

* Patient selector
* Today’s progress
* Pending medicines
* Taken medicines
* Missed medicines
* Expiry/low-stock alerts

---

# 9. Patients Feature

```txt
src/features/patients/
├── screens/
│   ├── PatientProfilesScreen.tsx
│   ├── AddPatientProfileScreen.tsx
│   ├── EditPatientProfileScreen.tsx
│   └── PatientProfileDetailsScreen.tsx
├── components/
│   ├── PatientCard.tsx
│   ├── PatientForm.tsx
│   ├── EmergencyContactForm.tsx
│   └── FamilyAlertToggle.tsx
├── services/
│   └── patientService.ts
├── hooks/
│   ├── usePatients.ts
│   └── usePatientDetails.ts
└── types.ts
```

## Handles

* Self profile
* Family patient profiles
* Emergency contacts
* Family alert toggle
* Archive patient profile

---

# 10. Family Sharing Feature

```txt
src/features/family/
├── screens/
│   ├── ManageFamilyAccessScreen.tsx
│   └── AddFamilyMemberScreen.tsx
├── components/
│   ├── FamilyMemberCard.tsx
│   └── FamilyPermissionSummary.tsx
├── services/
│   └── familyService.ts
├── hooks/
│   └── useFamilyMembers.ts
└── types.ts
```

## Handles

* Add family member by mobile number
* View family members
* Remove family access
* Accept pending invites

---

# 11. Medicines Feature

```txt
src/features/medicines/
├── screens/
│   ├── MedicinesListScreen.tsx
│   ├── AddMedicineBasicScreen.tsx
│   ├── MedicineScheduleScreen.tsx
│   ├── MedicineStockExpiryScreen.tsx
│   ├── MedicineSafetyConfirmationScreen.tsx
│   ├── MedicineDetailsScreen.tsx
│   ├── EditMedicineScreen.tsx
│   ├── ExpiryScannerScreen.tsx
│   └── OcrResultConfirmationScreen.tsx
├── components/
│   ├── MedicineCard.tsx
│   ├── MedicineForm.tsx
│   ├── ScheduleTimePicker.tsx
│   ├── RepeatDaysSelector.tsx
│   ├── DurationSelector.tsx
│   ├── StockExpiryForm.tsx
│   ├── ExpiryWarningCard.tsx
│   └── LowStockCard.tsx
├── services/
│   ├── medicineService.ts
│   └── expiryOcrService.ts
├── hooks/
│   ├── useMedicines.ts
│   ├── useMedicineDetails.ts
│   └── useExpiryScanner.ts
├── utils/
│   ├── medicineFormMapper.ts
│   └── scheduleUtils.ts
└── types.ts
```

## Handles

* Manual medicine entry
* Schedule setup
* Stock and expiry
* Expiry OCR scanner
* Medicine pause/resume/archive

---

# 12. Doses Feature

```txt
src/features/doses/
├── components/
│   ├── DoseActionBottomSheet.tsx
│   ├── SnoozeBottomSheet.tsx
│   ├── MissedDoseCard.tsx
│   └── DoseStatusBadge.tsx
├── services/
│   └── doseService.ts
├── hooks/
│   ├── useDoseActions.ts
│   └── useDoseLogs.ts
├── utils/
│   ├── doseStatusUtils.ts
│   └── doseTimeUtils.ts
└── types.ts
```

## Handles

* Mark taken
* Mark skipped
* Snooze
* Taken late
* Missed status
* Dose logs

---

# 13. Health Logs Feature

```txt
src/features/healthLogs/
├── screens/
│   ├── HealthLogsScreen.tsx
│   ├── AddHealthLogTypeScreen.tsx
│   ├── AddSymptomLogScreen.tsx
│   ├── AddBpLogScreen.tsx
│   ├── AddSugarLogScreen.tsx
│   └── AddFeverLogScreen.tsx
├── components/
│   ├── HealthLogCard.tsx
│   ├── HealthLogTypeCard.tsx
│   ├── SymptomLogForm.tsx
│   ├── BpLogForm.tsx
│   ├── SugarLogForm.tsx
│   └── FeverLogForm.tsx
├── services/
│   └── healthLogService.ts
├── hooks/
│   └── useHealthLogs.ts
└── types.ts
```

## Handles

* Symptoms
* BP
* Sugar
* Fever
* Offline health log creation
* Timeline

---

# 14. Reports Feature

```txt
src/features/reports/
├── screens/
│   ├── ReportsHomeScreen.tsx
│   ├── ReportFilterScreen.tsx
│   └── PatientReportDetailsScreen.tsx
├── components/
│   ├── ReportSummaryCard.tsx
│   ├── MedicineAdherenceChart.tsx
│   ├── MedicineWiseSummaryCard.tsx
│   ├── HealthLogSummaryCard.tsx
│   └── PdfExportComingSoonCard.tsx
├── services/
│   └── reportService.ts
├── hooks/
│   └── usePatientReport.ts
└── types.ts
```

## Handles

* Patient-wise reports
* Date range filter
* Medicine adherence
* Health log summary
* PDF coming soon/premium label

---

# 15. Prescriptions Feature

```txt
src/features/prescriptions/
├── screens/
│   ├── PrescriptionsListScreen.tsx
│   └── UploadPrescriptionScreen.tsx
├── components/
│   ├── PrescriptionCard.tsx
│   └── PrescriptionUploadForm.tsx
├── services/
│   └── prescriptionService.ts
├── hooks/
│   └── usePrescriptions.ts
└── types.ts
```

## Handles

* Upload prescription image
* View prescription list
* Add doctor name
* Add visit date
* Add notes

---

# 16. Alerts Feature

```txt
src/features/alerts/
├── screens/
│   └── AlertsScreen.tsx
├── components/
│   ├── AlertCard.tsx
│   └── AlertTypeBadge.tsx
├── services/
│   └── alertService.ts
├── hooks/
│   └── useAlerts.ts
└── types.ts
```

## Handles

* Missed dose alerts
* Expiry alerts
* Low-stock/refill alerts
* Mark alert as read/dismissed

---

# 17. Settings Feature

```txt
src/features/settings/
├── screens/
│   ├── MenuScreen.tsx
│   ├── MyProfileScreen.tsx
│   ├── LanguageSettingsScreen.tsx
│   ├── NotificationSettingsScreen.tsx
│   ├── PrivacyPolicyScreen.tsx
│   ├── TermsConditionsScreen.tsx
│   └── SafetyDisclaimerDetailsScreen.tsx
├── components/
│   ├── MenuItem.tsx
│   └── SettingsSection.tsx
├── services/
│   └── settingsService.ts
└── hooks/
    └── useAppSettings.ts
```

---

# 18. Support Feature

```txt
src/features/support/
├── screens/
│   ├── SupportTicketsScreen.tsx
│   └── CreateSupportTicketScreen.tsx
├── components/
│   ├── SupportTicketCard.tsx
│   └── SupportTicketForm.tsx
├── services/
│   └── supportService.ts
└── hooks/
    └── useSupportTickets.ts
```

---

# 19. Data Requests Feature

```txt
src/features/dataRequests/
├── screens/
│   ├── DataRequestsScreen.tsx
│   ├── DataExportRequestScreen.tsx
│   └── DeleteAccountRequestScreen.tsx
├── components/
│   └── DataRequestCard.tsx
├── services/
│   └── dataRequestService.ts
└── hooks/
    └── useDataRequests.ts
```

---

# 20. Shared Components

```txt
src/components/
├── base/
│   ├── AppButton.tsx
│   ├── AppText.tsx
│   ├── AppTextInput.tsx
│   ├── AppCard.tsx
│   ├── AppModal.tsx
│   ├── AppBottomSheet.tsx
│   ├── AppDatePicker.tsx
│   ├── AppTimePicker.tsx
│   ├── AppLoader.tsx
│   ├── AppEmptyState.tsx
│   └── AppErrorState.tsx
├── layout/
│   ├── Screen.tsx
│   ├── Header.tsx
│   └── SectionHeader.tsx
├── forms/
│   ├── FormLabel.tsx
│   ├── FormErrorText.tsx
│   └── RequiredMark.tsx
└── feedback/
    ├── Toast.tsx
    └── ConfirmDialog.tsx
```

## Purpose

Reusable UI components across the whole app.

---

# 21. API Services Layer

```txt
src/services/
├── apiClient.ts
├── authTokenProvider.ts
├── appSettingsApi.ts
├── uploadClient.ts
└── endpoints.ts
```

## `apiClient.ts`

Handles:

* Base URL
* Firebase token injection
* JSON parsing
* Error handling
* Timeout
* Refresh token if needed

Example:

```ts
export async function apiRequest<T>(
  endpoint: string,
  options: RequestInit = {}
): Promise<T> {
  // get Firebase ID token
  // attach Authorization header
  // call API
  // parse standard response
}
```

---

# 22. SQLite Database Layer

```txt
src/db/
├── database.ts
├── migrations/
│   ├── 001_init.sql
│   ├── 002_sync_queue.sql
│   └── index.ts
├── repositories/
│   ├── patientLocalRepository.ts
│   ├── medicineLocalRepository.ts
│   ├── doseLocalRepository.ts
│   ├── healthLogLocalRepository.ts
│   ├── alertLocalRepository.ts
│   └── syncQueueRepository.ts
├── mappers/
│   ├── patientMapper.ts
│   ├── medicineMapper.ts
│   ├── doseMapper.ts
│   └── healthLogMapper.ts
└── types.ts
```

## Local tables

SQLite should store:

* profiles
* patient_profiles
* medicines
* medicine_schedule_times
* medicine_schedule_days
* medicine_dose_logs
* health_logs
* alerts
* sync_queue

---

# 23. Sync Layer

```txt
src/sync/
├── syncManager.ts
├── syncQueue.ts
├── syncPull.ts
├── syncPush.ts
├── syncTypes.ts
├── conflictResolver.ts
└── networkListener.ts
```

## Handles

* Pull latest server data
* Push offline events
* Retry failed sync events
* Last update wins
* Detect internet restored
* Background sync when app opens

Supported offline events:

```txt
mark_dose_taken
mark_dose_skipped
snooze_dose
create_health_log
```

---

# 24. Notifications Layer

```txt
src/notifications/
├── notificationManager.ts
├── localNotificationService.ts
├── fcmService.ts
├── reminderScheduler.ts
├── notificationPermission.ts
├── notificationHandlers.ts
└── types.ts
```

## Handles

* Android notification permission
* Local medicine reminders
* Snooze reminders
* FCM token registration
* Foreground notification handling
* Background notification handling
* Notification tap navigation

---

# 25. Store Layer

Use Zustand or Redux Toolkit. Since your app needs offline-first and simple global state, I recommend **Zustand + persisted storage**.

```txt
src/store/
├── authStore.ts
├── appStore.ts
├── patientStore.ts
├── medicineStore.ts
├── reminderStore.ts
├── syncStore.ts
└── index.ts
```

## Store responsibilities

### `authStore`

* Firebase user
* Profile
* Auth loading
* Logout

### `appStore`

* App settings
* Language
* Maintenance mode
* Force update

### `patientStore`

* Selected patient
* Patient list cache

### `medicineStore`

* Medicine list cache

### `reminderStore`

* Today’s doses
* Pending/taken/missed count

### `syncStore`

* Sync status
* Last sync time
* Pending sync count

---

# 26. i18n Structure

```txt
src/i18n/
├── index.ts
├── locales/
│   ├── en.json
│   └── bn.json
└── keys.ts
```

## Example keys

```json
{
  "common": {
    "save": "Save",
    "cancel": "Cancel",
    "continue": "Continue"
  },
  "auth": {
    "loginTitle": "Login with mobile number",
    "enterOtp": "Enter OTP"
  },
  "home": {
    "todayMedicines": "Today's medicines",
    "noMedicines": "No medicines added yet"
  },
  "medicine": {
    "addMedicine": "Add Medicine",
    "medicineName": "Medicine Name",
    "expiryDate": "Expiry Date"
  }
}
```

---

# 27. Theme Structure

```txt
src/theme/
├── colors.ts
├── spacing.ts
├── typography.ts
├── radius.ts
├── shadows.ts
├── theme.ts
└── useAppTheme.ts
```

## Suggested visual direction

Clean, calm, health-focused.

Suggested colors:

```txt
Primary: Deep blue / teal
Accent: Soft green
Warning: Orange
Danger: Red
Background: Off-white
```

For elderly-friendly UI:

* Large buttons
* Good contrast
* Clear labels
* Avoid clutter
* Medicine cards should be very readable

---

# 28. Config and Constants

```txt
src/config/
├── env.ts
├── firebase.ts
└── appConfig.ts
```

```txt
src/constants/
├── appConstants.ts
├── storageKeys.ts
├── medicineConstants.ts
├── notificationConstants.ts
└── routeNames.ts
```

---

# 29. Hooks

```txt
src/hooks/
├── useAppFocusSync.ts
├── useInternetStatus.ts
├── useDebounce.ts
├── useFormError.ts
├── useKeyboard.ts
└── useBackHandler.ts
```

---

# 30. Utils

```txt
src/utils/
├── dateUtils.ts
├── timeUtils.ts
├── validationUtils.ts
├── phoneUtils.ts
├── medicineUtils.ts
├── reportUtils.ts
├── permissionUtils.ts
├── fileUtils.ts
└── logger.ts
```

---

# 31. Types

```txt
src/types/
├── api.ts
├── auth.ts
├── patient.ts
├── medicine.ts
├── dose.ts
├── healthLog.ts
├── prescription.ts
├── alert.ts
├── report.ts
└── common.ts
```

---

# 32. Recommended Package List

## Navigation

```bash
yarn add @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs
yarn add react-native-screens react-native-safe-area-context
```

## Firebase

```bash
yarn add @react-native-firebase/app @react-native-firebase/auth @react-native-firebase/messaging
```

## Local notifications

```bash
yarn add @notifee/react-native
```

## SQLite

```bash
yarn add react-native-sqlite-storage
```

Alternative later:

```bash
yarn add react-native-quick-sqlite
```

For MVP, `react-native-sqlite-storage` is okay and simple.

## State

```bash
yarn add zustand
```

## Forms & Validation

```bash
yarn add react-hook-form zod @hookform/resolvers
```

## Date/time

```bash
yarn add date-fns
yarn add @react-native-community/datetimepicker
```

Use the version you already prefer:

```bash
yarn add @react-native-community/datetimepicker@8.4.4
```

## Network

```bash
yarn add @react-native-community/netinfo
```

## Camera/OCR

```bash
yarn add react-native-vision-camera
```

For OCR, choose one later based on compatibility:

```bash
react-native-mlkit-ocr
```

or ML Kit text recognition package that supports your RN version.

## Image picker

```bash
yarn add react-native-image-picker
```

## Storage

```bash
yarn add react-native-mmkv
```

Use MMKV for:

* auth/session flags
* app settings
* language
* onboarding completion

Use SQLite for structured data.

---

# 33. Recommended Build Order in Mobile

## Mobile Phase 1 — Foundation

```txt
1. App setup
2. Theme
3. Navigation
4. i18n
5. Firebase config
6. API client
7. Zustand stores
8. SQLite init
```

---

## Mobile Phase 2 — Auth

```txt
1. Login screen
2. OTP screen
3. Firebase OTP flow
4. Profile sync API
5. Create profile screen
6. Safety disclaimer
7. Session persistence
```

---

## Mobile Phase 3 — Patients

```txt
1. Family tab
2. Patient list
3. Add patient profile
4. Patient details
5. Emergency contact
6. Patient selector
```

---

## Mobile Phase 4 — Medicines

```txt
1. Medicines list
2. Add medicine basic details
3. Schedule setup
4. Stock & expiry
5. Safety confirmation
6. Medicine details
7. Edit/pause/archive
```

---

## Mobile Phase 5 — Reminders

```txt
1. Home today’s medicines
2. Dose card
3. Local notification scheduler
4. Taken action
5. Skipped action
6. Snooze action
7. Missed status handling
```

---

## Mobile Phase 6 — Offline Sync

```txt
1. Local SQLite cache
2. Sync queue
3. Pull sync
4. Push sync
5. Offline dose actions
6. Health logs offline
```

---

## Mobile Phase 7 — Family + Alerts

```txt
1. Manage family access
2. Add family member
3. Accept invites
4. FCM token registration
5. Push handling
6. Alerts screen
```

---

## Mobile Phase 8 — Health, Reports, Prescriptions

```txt
1. Health logs
2. Reports
3. Prescription upload
4. Settings
5. Support/data requests
```

---

# 34. First Files to Create

Start with these first:

```txt
src/app/App.tsx
src/app/AppProviders.tsx
src/app/AppInitGate.tsx

src/navigation/RootNavigator.tsx
src/navigation/AuthNavigator.tsx
src/navigation/MainTabNavigator.tsx
src/navigation/types.ts

src/services/apiClient.ts
src/config/env.ts
src/config/firebase.ts

src/store/authStore.ts
src/store/appStore.ts

src/i18n/index.ts
src/i18n/locales/en.json
src/i18n/locales/bn.json

src/theme/theme.ts
src/theme/colors.ts

src/db/database.ts
src/db/migrations/001_init.sql
```

---

# 35. MVP Folder Summary

The most important folders for MVP are:

```txt
src/features/auth
src/features/patients
src/features/medicines
src/features/doses
src/features/home
src/db
src/sync
src/notifications
src/services
src/store
src/navigation
src/i18n
src/theme
```

These folders cover the core MVP loop:

```txt
Login
→ Add patient
→ Add medicine
→ Local reminder
→ Mark taken/skipped/snooze
→ Offline sync
→ Family alert
```

---
