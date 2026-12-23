# PULSE: Health Information and Appointment System

PULSE is a Java desktop application where patients find doctors, book appointments and lab tests, see their lab reports and pay fees (demo). Doctors, lab technicians and administrators use the same application, and each role sees only its own screens.

**Course:** CS-322 Software Construction, Quaid-e-Azam University, Islamabad
**Team:** Huzaifa Aousaf (lead), Mujeeb Arshad, Rayyan Umer
**Built with:** Java 21, Swing, JDBC, MySQL 8

![Patient home screen](docs/screenshots/patient_00_home.png)

## Contents

1. [What each user can do](#what-each-user-can-do)
2. [Quick start](#quick-start)
3. [Design in three diagrams](#design-in-three-diagrams)
4. [How one request works](#how-one-request-works)
5. [Project structure](#project-structure)
6. [Database](#database)
7. [Validation and security](#validation-and-security)
8. [Testing](#testing)
9. [Troubleshooting](#troubleshooting)
10. [More documentation](#more-documentation)

## What each user can do

| Role               | Screens                                                                                                                                                        |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Patient**        | Search Doctor, Book Appointment, My Appointments, Search Lab Tests, My Lab Results, Make Payment (demo), Consultation History, Disease Information, My Profile |
| **Doctor**         | My Doctor Profile, Define Schedule, My Appointments, Online Diagnosis, Patient Lab Results, Consultation History, Disease Information                          |
| **Lab Technician** | Upload Lab Results                                                                                                                                             |
| **Administrator**  | Manage User Accounts, Laboratories, Lab Test Catalogue, Manage Diseases, Dropdown Lists                                                                        |

Every role also has **Home** (live counts from the database) and **My Account** (change password). Patients and doctors register themselves. An administrator creates lab technicians and other administrators.

## Quick start

You need Java 21 (JDK) and a running MySQL 8 server. MySQL Connector/J is already in `lib/`.

1. **Create the database (first time only).**
   ```bash
   mysql -u YOUR_MYSQL_USERNAME -p < database/schema.sql
   ```
2. **Add your MySQL login.** Copy the example file, then put your user and password in it. Git ignores the copy.
   ```bash
   cp config/db.properties.example config/db.properties
   ```
3. **Start the application.**
   ```bash
   ./run.sh
   ```
4. **Create the first administrator.** When no active administrator exists, the sign-in screen offers _First administrator setup_.

If you already have a PULSE database, skip step 1. The application applies new files from `database/migrations/` when it starts, or you can run `./migrate.sh`. Each file runs once, and existing data is never dropped.

## Design in three diagrams

### 1. Use case diagram: what the system does

![Use case diagram](docs/diagrams/final/1_USE_CASE.png)

| Use case                   | Actor             | View → Controller → Model                                                      | Owner   |
| -------------------------- | ----------------- | ------------------------------------------------------------------------------ | ------- |
| User Registration          | Unregistered User | `AuthScreen` → `AuthController.register` → `User.insertAccount`                | Common  |
| Login / Authenticate       | All roles         | `AuthScreen` → `AuthController.signIn` → `User.findByEmail`                    | Common  |
| Manage Doctor Profile      | Doctor            | `DoctorProfilePanel` → `DoctorProfileController` → `DoctorProfile.update`      | Huzaifa |
| Manage Patient Profile     | Patient           | `PatientProfilePanel` → `PatientProfileController` → `PatientProfile.update`   | Huzaifa |
| Search for Doctors         | Patient           | `SearchDoctorPanel` → `SearchDoctorController` → `DoctorProfile.search`        | Huzaifa |
| Online diagnosis           | Doctor            | `OnlineDiagnosisPanel` → `OnlineDiagnosisController` → `Consultation.save`     | Huzaifa |
| Search for Lab Tests       | Patient           | `SearchLabTestPanel` → `SearchLabTestController` → `LabTest.search`            | Mujeeb  |
| Upload Lab Test Results    | Lab Technician    | `UploadLabResultPanel` → `UploadLabResultController` → `LabResult.insert`      | Mujeeb  |
| View Lab Test Results      | Patient, Doctor   | `ViewLabResultsPanel` → `ViewLabResultsController` → `LabResult.findByPatient` | Mujeeb  |
| Manage User accounts       | Admin             | `ManageAccountsPanel` → `ManageAccountsController` → `UserAccount`             | Mujeeb  |
| Make an Appointment        | Patient           | `BookAppointmentPanel` → `AppointmentController.bookSlot` → `Appointment.book` | Rayan   |
| View / Cancel Appointment  | Patient, Doctor   | `MyAppointmentsPanel` → `AppointmentController` → `Appointment.cancel`         | Rayan   |
| Define / Update Schedule   | Doctor            | `DefineSchedulePanel` → `ScheduleController` → `ScheduleSlot`                  | Rayan   |
| Make Payments (demo)       | Patient           | `MakePaymentPanel` → `PaymentController.payItem` → `Payment.insert`            | Rayan   |
| Manage Disease Information | Admin             | `ManageDiseasePanel` → `DiseaseController.saveDisease` → `Disease`             | Rayan   |

### 2. Class diagram: what the system stores

![Class diagram](docs/diagrams/final/2_CLASS.png)

Each box is a class in a `model/` folder, except `Role`, which is an enum in `common/session`. A class holds the data of one concept and the SQL functions for it (the Active Record style). In the code, a line between two classes is a foreign key in MySQL.

### 3. Architecture diagram: how the code is organised

![MVC tiered architecture](docs/diagrams/final/3_ARCHITECTURE.png)

| Layer      | Folder          | Its job                                             | What it never does  |
| ---------- | --------------- | --------------------------------------------------- | ------------------- |
| View       | `*/view/`       | Shows the form and the result                       | SQL, business rules |
| Controller | `*/controller/` | Checks the role, validates input, applies the rules | SQL, Swing code     |
| Model      | `*/model/`      | Holds data and runs SQL                             | Swing code          |

## How one request works

Example: a patient books a lab test.

1. **View:** `SearchLabTestPanel` reads the test, date and time, and calls the controller on a background thread (`UiTask`) so the window does not freeze.
2. **Controller:** `SearchLabTestController.bookTest(...)` checks that the user is a patient, the date is valid and the time is from 08:00 to 19:59. It also refuses the same test twice on one day.
3. **Model:** `LabTestRecord.book(...)` runs the `INSERT` in a transaction.
4. **MySQL** saves the row and returns its new id.
5. **Back to the screen:** the controller returns a `Result`, and the view shows a success message or the errors beside the fields.

## Project structure

```text
src/main/java/pulse/
  Main.java          starts the app: migrations, starter data, theme, window
  AppScreens.java    which screens each role sees
  common/            shared code: db, session, validation, result, theme, view,
                     model, auth, home, lookup, account
  huzaifa/           view/  controller/  model/
  mujeeb/            view/  controller/  model/
  rayan/             view/  controller/  model/
src/test/java/       ValidatorTest, DatabaseCheck, DatabaseViewer, EndToEndCheck
database/            schema.sql (fresh install) and migrations/ (existing database)
config/              db.properties.example, and your own db.properties
lib/                 MySQL Connector/J
docs/                diagrams, screenshots and guides
legacy/              the code before restructuring, for reference only
```

## Database

There are 20 tables for the system's data, plus `schema_migration`, which records the migrations already applied.

| Group                   | Tables                                                                                              |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| Users                   | `user_account`, `patient_profile`, `doctor_profile`, `lab_technician_profile`, `account_change_log` |
| Appointments            | `doctor_schedule`, `doctor_appointment`, `consultation`, `consultation_disease`, `prescription`     |
| Laboratory              | `laboratory`, `lab_test`, `lab_test_record`, `lab_test_result`                                      |
| Payment and information | `payment`, `disease`, `location`                                                                    |
| Dropdown lists          | `specialty`, `test_category`, `payment_method`                                                      |

Two rules are protected by the database as well as the code:

- **No double booking.** `Appointment.book` locks the slot with `SELECT ... FOR UPDATE`, and a unique key allows only one active appointment per slot.
- **A payment is for one thing.** A `CHECK` rule allows either an appointment or a lab test, never both.

## Validation and security

- `Validator` holds the shared input rules. Errors appear beside the field that caused them.
- Passwords are stored as salted PBKDF2 hashes, never as plain text.
- Values reach SQL through `PreparedStatement` parameters, which prevents SQL injection.
- Controllers check the user's role again, so hiding a menu item is not the only protection.
- A doctor can open lab reports only for their own patients.
- Uploaded reports must be real PDF, PNG or JPG files of 5 MB or less. The file's first bytes are checked as well as its name.

Payments are a **demo**. No money moves and no bank or wallet is contacted. To show a failed payment, use a wallet number ending in `0000`.

## Testing

| Command          | What it does                                                                                                                 |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `./compile.sh`   | Compiles the application                                                                                                     |
| `./test.sh`      | Checks validation rules and boundary values (64 checks)                                                                      |
| `./db-check.sh`  | Confirms that all 21 tables can be read                                                                                      |
| `./db-view.sh`   | Shows row counts, read-only. Add `users` or a table name to see rows                                                         |
| `./e2e-check.sh` | Runs the use cases through the real controllers and MySQL (105 checks), including two patients booking the same slot at once |

`./e2e-check.sh` creates temporary `e2e-*` users and `Zz…` rows and removes them at the end. Run it after 08:00, because one check expects 08:00 today to have passed.

## Troubleshooting

| Problem                                       | What to do                                                               |
| --------------------------------------------- | ------------------------------------------------------------------------ |
| "Cannot reach the database"                   | Start MySQL, then check the user and password in `config/db.properties`  |
| "MySQL username is not configured" in the log | Create `config/db.properties` from the example file                      |
| `Permission denied` when running a script     | Run `chmod +x *.sh`                                                      |
| "PULSE needs a desktop session"               | Run it on a computer with a screen, not over a plain terminal connection |
| Any other error                               | Read `logs/pulse.log`                                                    |

## More documentation

| File                                                                                                                                                           | What it explains                                                   |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| [`docs/FINAL_VIVA_GUIDE.md`](docs/FINAL_VIVA_GUIDE.md)                                                                                                         | The code explained through the three diagrams, with viva questions |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)                                                                                                                 | Layers, folders and one request step by step                       |
| [`docs/USE_CASE_MAP.md`](docs/USE_CASE_MAP.md)                                                                                                                 | Every use case with its view, controller and model                 |
| [`docs/DOMAIN_MODEL.md`](docs/DOMAIN_MODEL.md)                                                                                                                 | Domain concepts, tables and statuses                               |
| [`docs/VALIDATION_RULES.md`](docs/VALIDATION_RULES.md)                                                                                                         | Every input and business rule                                      |
| [`docs/THEME.md`](docs/THEME.md)                                                                                                                               | Colours, fonts and screen layout                                   |
| [`docs/CONFLICTS_AND_DECISIONS.md`](docs/CONFLICTS_AND_DECISIONS.md)                                                                                           | Where the documents differed and what was chosen                   |
| [`docs/GAP_MAP.md`](docs/GAP_MAP.md)                                                                                                                           | What changed from the old code                                     |
| `docs/members/*/README.md`                                                                                                                                     | Each member's use cases in detail                                  |
| [`docs/BLACK_BOX_TESTING_GUIDE_ROMAN_URDU.md`](docs/BLACK_BOX_TESTING_GUIDE_ROMAN_URDU.md)                                                                     | Manual black box testing steps (Roman Urdu)                        |
| [`docs/PROJECT_WALKTHROUGH_ROMAN_URDU.md`](docs/PROJECT_WALKTHROUGH_ROMAN_URDU.md)                                                                             | The whole project (Roman Urdu)                                     |
| [`docs/REDESIGN_ROMAN_URDU.md`](docs/REDESIGN_ROMAN_URDU.md)                                                                                                   | What the redesign changed and why (Roman Urdu)                     |
| [`docs/DATABASE_AND_VIVA_A_TO_Z_ROMAN_URDU.md`](docs/DATABASE_AND_VIVA_A_TO_Z_ROMAN_URDU.md), [`docs/VIVA_GUIDE_ROMAN_URDU.md`](docs/VIVA_GUIDE_ROMAN_URDU.md) | Older viva preparation (Roman Urdu)                                |
