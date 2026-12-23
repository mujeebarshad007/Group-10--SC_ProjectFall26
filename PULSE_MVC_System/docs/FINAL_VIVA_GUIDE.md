# PULSE viva guide: the code through three diagrams

## The one idea to remember

Each diagram answers one question about the same code.

| Diagram | Question | Where it is in the code |
|---|---|---|
| Use case | **What** can each user do? | `AppScreens.java` and the `view/` folders |
| Class | **What data** do we keep, and how is it linked? | The `model/` folders and `database/schema.sql` |
| Architecture | **How** does a click reach the database and come back? | The `view/`, `controller/` and `model/` folders |

**Opening line:** "The use case diagram shows what PULSE does, the class diagram shows the data behind it, and the architecture diagram shows how the code is layered to do it."

---

## 1. Use case diagram

**Say:** "The stick figures are actors. The ovals are use cases. A line means that actor can use that feature."

**In the code:** after sign-in, `AppScreens.forRole(role)` builds the menu for that role. Each controller then checks the role again:

```java
if (!SessionContext.hasRole(Role.PATIENT)) return Result.fail(SessionContext.NOT_ALLOWED);
```

So a line in the diagram is a menu item plus a role check.

| Oval | Actor | Open this controller | What it does in simple words |
|---|---|---|---|
| User Registration | Unregistered User | `AuthController.register` | Makes a Patient or Doctor account and hashes the password |
| Login | Everyone else | `AuthController.signIn` | Finds the email, checks the hash, remembers the user in `SessionContext` |
| Manage Doctor Profile | Doctor | `DoctorProfileController` | Doctor edits specialty, fee, experience and clinic |
| Manage Patient Profile | Patient | `PatientProfileController` | Patient edits phone, birth date and address |
| Search for Doctors | Patient | `SearchDoctorController` | Filters by specialty, city, name and fee |
| Make an Appointment | Patient | `AppointmentController.bookSlot` | Books one free slot, online or physical |
| View / Cancel Appointment | Patient, Doctor | `AppointmentController.cancelAppointment` | Cancels before the start time and frees the slot |
| Define / Update Schedule | Doctor | `ScheduleController` | Splits a time window into equal slots and refuses overlaps |
| Online diagnosis | Doctor | `OnlineDiagnosisController` | Saves symptoms, diagnosis and medicine for an online appointment |
| Search for Lab Tests | Patient | `SearchLabTestController` | Finds a test and books it, 08:00 to 19:59 |
| Upload Lab Test Results | Lab Technician | `UploadLabResultController` | Uploads a PDF, PNG or JPG for their own lab |
| View Lab Test Results | Patient, Doctor | `ViewLabResultsController` | Patient sees own reports; doctor sees own patients' reports |
| Make Payments | Patient | `PaymentController.payItem` | Demo payment with a receipt; cannot pay twice |
| Manage User accounts | Admin | `ManageAccountsController` | Creates, edits, activates and deactivates accounts |
| Manage Disease Information | Admin | `DiseaseController.saveDisease` | Adds and updates disease pages |

**If Ma'am asks about screens that are not ovals:** "The diagram shows the main use cases. Laboratories, Lab Test Catalogue, Dropdown Lists, Consultation History and reading Disease Information are supporting screens."

---

## 2. Class diagram

**Say:** "Each box is a model class. The top is its name, the middle is its data, and the bottom is its functions. Minus means private and plus means public. Underlined functions are static."

### The five links, each with real code

| Link | Example in our diagram | In the code |
|---|---|---|
| Inheritance (hollow triangle) | `UserAccount` is a `User` | `public class UserAccount extends User` |
| Dependency (dashed arrow) | `User` uses `Role` | `private Role role;` in `User.java` |
| Composition (black diamond) | A slot belongs to one doctor | `doctor_schedule.doctor_id NOT NULL` |
| Association (plain line) | Patient books Appointments | `doctor_appointment.patient_id` foreign key |
| Many to many (`*` to `*`) | Consultation diagnoses Disease | The `consultation_disease` table |

### Tell it as a story

1. A **User** has one **Role**. A patient has a **PatientProfile** and a doctor has a **DoctorProfile**.
2. The doctor defines **ScheduleSlots**. A patient books one, which makes an **Appointment**.
3. An online appointment can have a **Consultation**, linked to a **Disease**.
4. A **Laboratory** offers **LabTests**. A patient books one, which makes a **LabTestRecord**, and later it gets one **LabResult**.
5. A **Payment** is for an appointment **or** a lab test, never both. That is what `{xor}` means.

### Small differences between the diagram and the code

The diagram is a simplified view. Know these in case Ma'am opens the code:

| In the diagram | In the code | What to say |
|---|---|---|
| Lines between classes | Classes keep ids and names, not whole objects | "The link is a foreign key in MySQL. The model reads it with a JOIN." |
| `fee` in DoctorProfile | `consultationFee` | "Short name for the diagram." |
| `specialty`, `category` | An id and a name, from lookup tables | "They come from dropdown tables, so we left those tables out." |
| Functions with few parameters | Some have more parameters and there are more functions | "We show only the main ones." |
| Slot to Appointment is `0..1` | Cancelled appointments stay as history | "One **active** appointment per slot. A unique key enforces it." |
| Payment is `0..1` | Failed attempts are also saved | "One **successful** payment per item." |
| Consultation to Disease is many to many | The screen picks one disease at a time | "The database supports many. The screen keeps it simple." |

---

## 3. Architecture diagram (MVC tiered)

**Say:** "We have three layers. The View shows, the Controller decides, and the Model stores. A request goes down and the answer comes back up."

Think of a restaurant. The **View** is the waiter who takes the order. The **Controller** is the manager who checks that the order is allowed. The **Model** is the kitchen, and **MySQL** is the store room.

### One click, using the real code: book a lab test

| Arrow | What happens | File |
|---|---|---|
| (1) Request | The Book button reads the test, date and time | `mujeeb/view/SearchLabTestPanel.java` |
| (2) Validated data | Checks role, date, time and duplicate booking | `mujeeb/controller/SearchLabTestController.java`, `bookTest` |
| (3) SQL | Runs `INSERT INTO lab_test_record` | `mujeeb/model/LabTestRecord.java`, `book` |
| (4) Database answer | MySQL returns the new id | Same method |
| (5) Java value | The id goes back to the controller | `bookTest` |
| (6) Result | The screen shows success or an error | `Result.ok(...)` or `Result.fail(...)` |

### Shared helper classes

| Class | Job |
|---|---|
| `DatabaseConnection` | Opens the MySQL connection using `config/db.properties` |
| `SessionContext` | Remembers who is signed in |
| `Validator` | Checks the inputs |
| `Result` | Carries data or an error back to the screen |
| `UiTask` | Runs work in the background so the window does not freeze |
| `DbErrors` | Turns a database error into a simple message |

**If Ma'am sees `import java.sql.SQLException` in a controller:** "The controller only catches the error to show a friendly message. It has no SQL and opens no connection."

**If Ma'am sees a view importing a model class:** "The view only reads the data to show it, for example a `LabTest` in a table. It never calls the SQL functions."

---

## Likely questions and short answers

**Why MVC?**
Each layer has one job. We can change a screen without touching the SQL, and each member could work in their own folder.

**Is it three-tier or MVC?**
Both describe it. MVC names the parts: View, Controller and Model. Tiered means they are stacked in layers. It runs as two programs: the Java application and the MySQL server.

**Where is the SQL, and why there?**
In the static functions of the model classes. This is called Active Record: the class that holds the data also saves it.

**Why are those functions static?**
We call them without first making an object, for example `LabTest.search(...)`.

**What if two patients book the same slot together?**
`Appointment.book` locks the slot row with `SELECT ... FOR UPDATE`. The second patient waits, then sees "This time slot is no longer available." A unique key is the second guard.

**What is a transaction?**
Several SQL steps that all succeed or all fail. Booking adds the appointment and marks the slot BOOKED together.

**How do you stop SQL injection?**
With `PreparedStatement`. User input goes in as a value (`?`), never as part of the SQL text.

**How are passwords stored?**
As a salted PBKDF2 hash. Nobody can read the original password from the database.

**Why does DoctorProfile not extend User?**
Login data is in `User` and doctor data is in `DoctorProfile`. They share the same user id, one to one.

**Why is ScheduleSlot composition?**
A slot has no meaning without its doctor, and the database does not allow a slot without one. Doctors are deactivated, not deleted, so old records stay safe.

**What does "Manage" mean?**
View, add and update the records. For accounts it also means activate and deactivate, not delete.

**Can an admin deactivate everyone?**
No. The last active administrator cannot be deactivated.

**Is payment real?**
No, it is a demo. A wallet number ending in `0000` fails on purpose so we can show the error case.

**How many tables?**
20 for our data, plus `schema_migration`, which records database updates.

**How did you test it?**
64 validation checks, 105 end-to-end checks through the real controllers and MySQL, and black box testing.

---

## Files to keep open during the viva

1. `src/main/java/pulse/AppScreens.java` for the use case diagram
2. `src/main/java/pulse/mujeeb/model/UserAccount.java` for inheritance
3. `src/main/java/pulse/mujeeb/controller/SearchLabTestController.java` for the role check and validation
4. `src/main/java/pulse/mujeeb/model/LabTestRecord.java` for SQL in the model
5. `src/main/java/pulse/rayan/model/Appointment.java` for the transaction and the lock
6. `database/schema.sql` for foreign keys

## Two-minute script

"PULSE is a health information and appointment system in Java Swing and MySQL.

This is the use case diagram. A new user registers. A patient searches doctors and lab tests, books, pays and sees results. A doctor sets a schedule and does online diagnosis. A lab technician uploads reports. The admin manages accounts and disease information.

This is the class diagram. A user has a role and a profile. A doctor defines slots, and a patient books a slot as an appointment. A lab offers tests, and a booked test gets a result. A payment is for an appointment or a lab test, but not both.

This is our MVC tiered architecture. The view takes the input, the controller checks the role and the rules, and the model runs the SQL. The answer comes back the same way. Each member has one folder with these same three layers."
