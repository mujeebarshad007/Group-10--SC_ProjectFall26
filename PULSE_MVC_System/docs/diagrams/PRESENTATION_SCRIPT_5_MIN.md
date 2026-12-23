# PULSE: 3 diagrams in 5 minutes

Speaking plan: **Use Case 1:30 · Class 1:45 · Architecture 1:45.** One person per slide works well.

---

## Slide 1: Use Case Diagram (about 1:30)

**Say:**
- "PULSE is a health information and appointment system. It has **5 actors**: Unregistered User, Patient, Doctor, Lab Technician and Administrator."
- "An unregistered user can only **register**, as a Patient or a Doctor. Every registered actor first **signs in**, and can manage their own account."
- "The **Patient** searches doctors, makes appointments, pays (a demo payment), manages their profile and searches lab tests. **Book Lab Test extends Search Lab Test**, because you book from the search results."
- "The four use cases in the middle are **shared by Patient and Doctor**: manage appointments, view lab results, consultation history and disease information."
- "The **Doctor** manages their profile, defines their schedule and does online diagnosis. The **Lab Technician** uploads results. The **Admin** manages accounts, laboratories and tests, disease information and dropdown lists."
- "The colours show who built each use case: Huzaifa, Mujeeb, Rayan, or common."

**If asked "Why is Sign In not linked to every actor?"** "It applies to all four registered actors. Drawing four extra lines would cross the whole diagram, so we show it once with a note."

---

## Slide 2: Class Diagram (about 1:45)

**Say:**
- "These are the real classes from our `model` folders. Each class matches a table in MySQL."
- "**User** is the base account with a **Role** (Patient, Doctor, Lab Technician, Admin). **UserAccount extends User**; the Admin uses it, and it adds the lab a technician works at."
- "A User has a **PatientProfile** or a **DoctorProfile**. Both point to a **Location**. A doctor's specialty is a **LookupItem**, the one class we use for all database dropdowns."
- "Booking flow: a **DoctorProfile owns many ScheduleSlots** (composition: a slot cannot exist without its doctor). A **Patient books an Appointment** on one slot. An appointment can have one **Consultation**, and a consultation can diagnose many **Diseases**."
- "Lab flow: a **Laboratory offers LabTests**. A patient books a test as a **LabTestRecord**, and the technician uploads one **LabResult** for it."
- "A **Payment** pays for **either** an appointment **or** a lab test, never both. That is the `{xor}`."
- "Each class has **static methods that run its own SQL**, like `LabTestRecord.book()`. That pattern is called **Active Record**."

---

## Slide 3: Architecture Diagram (about 1:45)

**Say:**
- "PULSE is a **Java Swing desktop app** using **layered MVC** with **JDBC to MySQL**."
- "**View:** the Swing screens. They only show data and take input, with no SQL and no rules. Shared UI parts like `BasePanel`, `DataTable` and `UiTask` keep every screen consistent and stop the screen from freezing."
- "**Controller:** the use case logic. It checks the user's role with `SessionContext`, validates input with `Validator`, applies the business rules and returns a `Result` with either the data or an error message."
- "**Model:** the domain classes from the class diagram. They run SQL through `DatabaseConnection` using PreparedStatements. `DbErrors` turns database errors into friendly messages."
- "**Database:** MySQL with 20 tables. Foreign keys and checks protect the data."
- "Each member owns one folder with the same three layers, so the four columns line up."
- Walk through the example on the right (5 steps): "When a patient books a lab test, the panel calls the controller. The controller checks the role and the lab hours, 08:00 to 19:59. The model inserts the row, MySQL saves it, and the result comes back up as a popup."

**Close:** "So the use case diagram shows *what* the system does, the class diagram shows *what data* it keeps, and the architecture shows *how* the code is built."

---

## What was wrong with the old diagrams (if Ma'am asks why we changed them)

**Use case (old):**
- It had "Confirm Appointment" linked to the Lab Technician. In our system, bookings confirm automatically and the lab tech never confirms appointments.
- Admin was linked to Login, Manage Doctor Profile and Manage Patient Profile. Admin doesn't do those in our app.
- It was missing Manage Appointments, Consultation History, Disease Information (view), Laboratories and Tests, Dropdown Lists, Book Lab Test and My Account.
- It had many crossing lines, no «extend» or «include», and a Visual Paradigm watermark.

**Domain model (old):**
- "Unregistered user" was the parent of Doctor, Patient and Lab Technician, which is wrong. In the code, all of them are a **User** with a role.
- It had duplicated "address" fields instead of one Location class, and no Specialty, Location or LookupItem.
- It had wrong links (prescription to schedule) and messy multiplicities.

**Package diagram (old):**
- It called the UI a **"Web User Interface"**, but PULSE is a Swing desktop app.
- Its packages (Account Mgmt, Doctor & Scheduling, …) don't match our real folders (common / huzaifa / mujeeb / rayan, each with view / controller / model).
- It showed an external payment service. Our payment is a demo only.
