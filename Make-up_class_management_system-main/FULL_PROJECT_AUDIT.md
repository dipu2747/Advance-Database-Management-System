# Make-up Class Management System — Full Project Audit

## Audit scope
Reviewed every file in the uploaded ZIP, including all PHP, JavaScript, CSS, README and both project-report PDFs. The application source contains 34 files under `Code of the project`; 17 PHP files were checked with `php -l`. All PHP files pass PHP syntax linting. This only confirms parse-level syntax, not successful database execution.

## Project overview
The project is a browser-based Make-up Class Management System for three roles:
- Student: register/login, view their class details, submit weekly time-slot availability, and view approved/rejected make-up class notifications and class requests.
- Teacher: register/login, view assigned classes, check student availability, choose a weekday/time slot and classroom, submit make-up class requests, and view request statuses.
- HOD (Head of Department): view requests routed to their department, approve/reject requests, and trigger notifications to students in the affected class.

### Stack found in the source
- Front end: HTML5, CSS3, vanilla JavaScript.
- Server side: PHP.
- Database: Oracle Database, accessed with PHP OCI8 (`oci_connect`, `oci_parse`, `oci_execute`).
- Authentication: PHP sessions and `password_hash` / `password_verify`.
- Database SQL style: Oracle SQL, `DUAL`, sequences, `SYSDATE`/`SYSTIMESTAMP`, `TO_DATE`, and `ROWNUM`.

## Main source layout
- `auth/`: login, registration, login processing, registration processing, logout. `forgot-password.php` is empty.
- `student/`: student dashboard. `availability.php` and `notifications.php` are empty.
- `teacher/`: teacher dashboard and classroom availability JSON endpoint. `my-requests.php` and `request-class.php` are empty.
- `hod/`: HOD dashboard. `approved-requests.php` and `pending-requests.php` are empty.
- `config/database.php`: Oracle connection configuration.
- `css/`: login, signup, student, teacher and HOD dashboard styles. Several CSS files are empty.
- `js/`: signup, login and teacher dashboard scripts. Several JS files are empty.
- `Project Reprots/`: midterm and final project reports. (The directory name is misspelled in the original ZIP.)

## Defects and risks found

### 1. Missing or empty application pages
The following PHP files are zero bytes and therefore do not implement the feature implied by their names:
- `auth/forgot-password.php`
- `student/availability.php`
- `student/notifications.php`
- `teacher/my-requests.php`
- `teacher/request-class.php`
- `hod/approved-requests.php`
- `hod/pending-requests.php`

The following supporting files are empty: `css/hod.css`, `css/style.css`, `css/teacher.css`, `js/main.js`, `js/hod.js`, and `js/student.js`. The current dashboards may contain inline implementations, but these empty files cannot provide the advertised standalone pages/scripts.

### 2. Database configuration and deployment
`config/database.php` contains a hard-coded Oracle username, password and connect string. This exposes credentials in source control and makes deployment environment-specific. The connection failure path prints raw Oracle error text, which may reveal database/server details. Configuration should be loaded from environment variables and errors should be logged privately.

The archive does not include a complete, executable Oracle schema/seed script. The reports describe normalized tables, but the PHP code depends on additional operational tables and exact columns. The database cannot be recreated reliably from the ZIP alone.

### 3. Schema mismatch between report and PHP implementation
The final report describes `Notification_Recipient(notif_id, s_id)` as a many-to-many bridge and a `Notification` table containing notification data and request ID. However, HOD PHP inserts `s_id` directly into `Notification`, and the student dashboard reads notifications directly from `Notification`. These are incompatible designs. Choose one design and update both SQL and PHP consistently.

The report uses varying names in different places (`notif_id` versus `n_id`; `sent_datetime` versus `date_time`; `req_id` versus `r_id`; `dept_id`/`d_id`, `hod_id`/`h_id`). The PHP code expects `req_id`, `requested_date`, `proposed_time`, `approved_date`, `status`, `class_id`, `hod_id`, `room_id`, `sent_datetime`, and `s_id` in the relevant tables. A single canonical schema is required.

The PHP also uses `StudentEmail`, `StudentPhone`, `TeacherPhone`, and `StudentAvailability`; these are not all consistently documented in the final report. In particular, the report's final-table list and its example SQL/table screenshots appear inconsistent about `StudentEmail`.

### 4. Transaction and exception handling
Several PHP files wrap OCI operations in `try/catch (Exception)`, but OCI8 normally reports many failures through false return values and warning/error information rather than throwing an `Exception`. Therefore, the catch block alone does not guarantee rollback. Each `oci_parse` and `oci_execute` result must be checked, and a failed operation must trigger `oci_rollback`.

In `auth/signup_process.php`, validation and database errors use `die()` from inside the transaction block. `die()` terminates the request; it does not execute the catch block, so rollback is not guaranteed. The registration flow inserts role-specific records before `UserAccount`; every statement must be checked and rollback must be explicit on any failure.

### 5. Authentication and security improvements needed
- Login does not regenerate the session ID after successful authentication.
- No CSRF token protection is visible on state-changing forms.
- Signup checks email/ID duplication before beginning the inserts; concurrent requests can still race unless the database has unique constraints.
- Password minimum length is only six characters.
- Role and ownership checks exist in dashboards, but all state-changing endpoints should independently enforce role, ownership and input validation.
- Use generic user-facing errors and log detailed database errors server-side.
- Add request method checks and safe output escaping consistently.
- Logout is a GET endpoint; a CSRF-protected POST logout is preferable.

### 6. Date/time and availability logic
Teacher and classroom endpoints calculate the next occurrence of a weekday using PHP `strtotime("next ...")`. That skips the current day even if the chosen slot is still in the future. This may be intended, but the UI should make that rule explicit or use a date picker.
The classroom availability check is performed before the request insert. Two teachers can pass the check concurrently and reserve the same room/time. A database-level uniqueness/locking strategy or serialized transaction is required to prevent double booking.
Capacity is fetched for classrooms, but the teacher request path shown does not compare classroom capacity with the number of students who indicated availability.
The allowed time-slot strings are repeated in multiple PHP/JS files, creating a maintenance risk if one copy changes.

### 7. Request approval and notification logic
HOD approval/rejection updates request status and inserts a separate notification per student. The business flow is sensible, but it must be made atomic: status update and all notification inserts should commit together or roll back together. The HOD dashboard must also verify the request belongs to the logged-in HOD's department before processing it. The current source contains ownership predicates in the update statements, but every read/update path should be checked consistently.
The report's normalized notification-recipient bridge should be used if the final schema is intended to be normalized.

### 8. Error handling and usability
Several failures are displayed with `die()`, producing abrupt plain-text responses rather than a consistent error page or redirect with a flash message. Database connection and query failures should be handled centrally. Empty pages need implementation or removal from navigation. The README is only a minimal placeholder and does not explain installation, schema setup, roles, or configuration.

## Verification performed
- Enumerated all archive entries and reviewed all non-empty application source files.
- Extracted text from both included PDFs and compared their documented model with the PHP SQL usage.
- Ran PHP syntax lint over every PHP file: all 17 PHP files passed.
- The local PHP runtime OCI8 availability check: OCI8 is not enabled in this runtime, so Oracle queries and end-to-end database behavior could not be executed.

## What is needed to complete a safe, fully verified repair
1. The Oracle DDL/schema script currently used by the project, including sequences, constraints and seed rows (or permission to create a canonical schema based on the report).
2. Oracle version/service name and whether the project must use the report's `Notification_Recipient` bridge.
3. A local Oracle database with OCI8 enabled for integration testing.

Without a working Oracle database and an agreed canonical schema, it would be misleading to claim that the full application has been repaired and tested. The source-level defects above are confirmed from the uploaded project; database-dependent behavior remains unverified.
