# Sprint 5 Final Security and Access Testing Report

## 1. Scope

I completed final automated security and access testing after the patient–provider assignment implementation and appointment updates were integrated into `main`.

The review covered authentication, JWT validation, role-based access control, patient and provider data access, active patient–provider assignments, and appointment-related assignment behavior.

## 2. Test Command and Result

From the project root, I ran the full backend test suite:

```powershell
.\.venv\Scripts\python.exe -m pytest backend/tests -q
```

**Result: 278 passed in 155.94 seconds.**

No test failures were reported.

## 3. Test and Implementation Files Reviewed

### Security and Access Tests

- `backend/tests/test_rbac.py`
- `backend/tests/test_auth.py`
- `backend/tests/test_jwt_secret.py`
- `backend/tests/test_medical_records.py`
- `backend/tests/test_appointments.py`
- `backend/tests/test_appointment_changes.py`
- `backend/tests/test_booking_assignment.py`
- `backend/tests/test_messages.py`
- `backend/tests/test_audit.py`

### Related Implementation Files

- `database/init_db.py`
- `backend/routes/permissions.py`
- `backend/routes/appointments.py`
- `backend/routes/dr_nr_dashboard.py`
- `backend/routes/reports.py`
- `backend/routes/messages.py`
- `backend/routes/patients.py`

## 4. Security and Access Coverage

The backend test suite includes checks for:

- Missing, invalid, expired, and tampered authentication tokens
- Patients accessing their own records and being denied access to another patient's records
- Providers accessing patients with active assignments
- Providers being denied access when they are unassigned or their assignment is inactive
- Role restrictions on protected patient, medical-record, appointment, and audit operations
- Audit logging of allowed and denied access
- Assignment behavior during appointment booking and appointment changes

Some test fixtures create assignment rows directly because they insert appointments after `init_db.py` has run. Those appointments are not included in the initialization backfill.

## 5. Patient–Provider Assignment Implementation

I implemented a separate database table for patient–provider assignments and updated authorization and provider-facing patient and medical-record lists to use active assignments. I also updated the related test fixtures to create assignment data in the new table.

### 5.1 Added the assignment table and backfill

**File:** `database/init_db.py`

I added `patient_provider_assignments` to link patients with providers. The table includes patient and provider foreign keys, an active-status field, assignment and end timestamps, a uniqueness constraint for each patient–provider pair, and an index for assignment lookups.

I also added an initialization backfill from existing non-cancelled appointments, including completed appointments. It creates assignments for the appointment’s doctor and, when present, the assisting nurse.

### 5.2 Updated the authorization lookup

**File:** `backend/routes/permissions.py`

I updated `is_assigned()` to check for a matching active row in `patient_provider_assignments`. A provider is considered assigned when the provider and patient IDs match an active assignment.

### 5.3 Updated provider dashboard and report lists

**Files:** `backend/routes/dr_nr_dashboard.py` and `backend/routes/reports.py`

I changed the patient and medical-record lists to use active assignments for the logged-in provider. The appointment lists continue to use appointment data.

### 5.4 Updated test fixtures

I updated fixtures that create appointments after database initialization to insert assignment rows directly, because those appointments are not included in the initial backfill.

**Test files:**

- `backend/tests/test_rbac.py`
- `backend/tests/test_medical_records.py`
- `backend/tests/test_audit.py`
- `backend/tests/test_appointments.py`
- `backend/tests/test_appointment_changes.py`

## 6. Appointment Booking and Update Changes

Alex implemented the appointment booking and update changes on my patient–provider assignment branch so they would be integrated with the assignment table. The backfill covers existing appointments, so successful bookings made afterward also need to create assignment rows. Without that change, a provider could be booked with a new patient but lack access to the patient’s information. 

When a booking succeeds, the system creates or reactivates assignments for the selected doctor and, if present, the assisting nurse. If an assignment already exists but was ended, the upsert reactivates it and clears `ended_at`. A rejected booking does not leave an assignment behind.

When an appointment is updated to a different doctor, the system creates or reactivates an assignment for the new doctor. The original doctor's assignment is retained; moving one appointment does not automatically end the provider's assignment. The update route does not support changing the assisting nurse.

The `ensure_assignment()` helper is located in `backend/routes/permissions.py` beside `is_assigned()`. The appointment and assignment changes are made in the same database transaction.
Cancelling an appointment does not automatically end its patient–provider assignment. Ending an assignment remains a separate, deliberate action.

Alex added 11 tests in `backend/tests/test_booking_assignment.py`. They cover new doctor and nurse assignments, reactivation and clearing `ended_at`, repeated bookings without duplicate rows, doctor reassignment, and rejected bookings that must not create assignments. Alex also reported deliberately breaking the implementation in five ways to confirm that the tests detected those failures.

## 7. JWT Configuration

The application requires `JWT_SECRET` unless `MEDLINK_DEV=1` is enabled for local development. The development setting is intended for local use. The JWT configuration tests cover configured-secret behavior and local development mode.

## 8. Outcome

I implemented the patient–provider assignment table, the assignment-based authorization lookup, and the dashboard and report query updates. Alex's merged appointment changes ensure that successful bookings and doctor changes create or reactivate the appropriate assignments, while rejected bookings do not leave assignments behind.

After these changes were integrated, I ran the full backend test suite. **All 278 tests passed in 155.94 seconds.**