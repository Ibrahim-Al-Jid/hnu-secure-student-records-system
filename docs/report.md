# SRMS Technical Report

**English** | [العربية](report.ar.md)

Technical documentation of the Secure Student Records Management System (SRMS), a database-centric security project built at Helwan National University. This report was checked against `sql/srms_db.sql` and the application in `src/`.

## 1. Overview

SRMS combines a Python Tkinter desktop GUI with a Microsoft SQL Server backend. All sensitive logic is enforced inside the database. The GUI is a presentation layer only and holds no security logic.

SQL Server is responsible for:

- Authentication
- Authorization
- Data confidentiality
- Integrity enforcement
- Auditing

## 2. Security models

SRMS combines five complementary models, each covering a different part of security.

### 2.1 Authentication

- Login is handled entirely in SQL Server by `sp_User_Login`.
- Passwords are never stored in plain text. They are stored as `HASHBYTES('SHA2_256', ...)` hashes.
- The hash comparison happens inside SQL Server.
- On success the database returns the username, role and clearance level.

The application never verifies a password locally.

### 2.2 Role-Based Access Control (RBAC)

- Each user has exactly one role: `Admin`, `Instructor`, `TA`, `Student` or `Guestrole`.
- Role order comes from the `RBAC_RANK` table (Guestrole 1, Student 2, TA 3, Instructor 4, Admin 5).
- `sp_CheckAccess` is the single enforcement point. It accepts either an allow-list of exact roles or a minimum role by rank.
- Direct table access is denied (`DENY SELECT, INSERT, UPDATE, DELETE`) for every role on every table. Roles can only run stored procedures and read views.

### 2.3 Mandatory Access Control (MLS, Bell-LaPadula)

Users and data both carry a clearance level from 1 to 5.

| Level | Meaning | Typical subject |
|------:|---------|-----------------|
| 1 | Unclassified (public) | Guest |
| 2 | Confidential (student data) | Student |
| 3 | Secret (grades, attendance) | TA |
| 4 | Instructor / authorized | Instructor |
| 5 | Administrative | Admin |

Rules enforced in `sp_CheckAccess`:

- **No read up.** A read is refused when the user's clearance is below the data's level.
- **No write down.** A write is refused when the user's clearance is above the data's level.

This blocks leakage even between valid roles.

### 2.4 Cryptographic data protection

Encryption uses SQL Server's hierarchy: a database master key, a certificate (`SRMSCert`), and an AES-256 symmetric key (`SRMSSymmetricKey`).

Encrypted with `EncryptByKey`:

- Student phone numbers (`EncryptedPhone`)
- Grades (`EncryptedGradeValue`)
- A copy of each username (`EncryptedUsername`)

The plain `Username` stays in `USERS` as the primary key, so usernames are not hidden from the database itself. Encryption and decryption happen only inside stored procedures, never in the GUI.

### 2.5 Auditing and accountability

- Sensitive and privileged actions are logged by `sp_LogAction`.
- Logs are stored in the `LOGS` table.
- Admins read them through the read-only view `vw_Admin_Logs`.

## 3. Roles

| Role | Can do | Cannot do |
|------|--------|-----------|
| Admin | Manage users, roles, courses and assignments. Approve or deny role requests. Read audit logs. | Edit logs. |
| Instructor | View assigned courses and their students and attendance. Save, view and delete grades. View safe aggregate statistics. | Touch courses they are not assigned to. |
| TA | View assigned courses and students. Record, update and delete attendance. | Access grades. |
| Student | View own profile, courses, grades and attendance. Update own phone. Submit a role upgrade request. | See other students' data. |
| Guestrole | View public (level 1) course information. | See any private data. |

## 4. Stored procedures

All data operations go through stored procedures. The groups below list the public procedures in `sql/srms_db.sql`. Internal helpers (`sp__Ensure*`, `sp__GetCurrentStudentID`, `sp_Key_Open`, `sp_Key_Close`) are omitted.

**Authentication and access**
`sp_User_Login`, `sp_CheckAccess`, `sp_LogAction`

**Users**
`sp_User_Register`, `sp_Admin_CreateUser`, `sp_User_UpdateRole`, `sp_User_UpdatePassword`, `sp_User_Delete`, `sp_User_GetAll`

**Courses**
`sp_Admin_CreateCourse`, `sp_Admin_UpdateCourse`, `sp_Admin_DeleteCourse`, `sp_Admin_GetCourses`, `sp_Get_PublicCourses`

**Assignments and enrollment**
`sp_Admin_AssignInstructorToCourse`, `sp_Admin_UnassignInstructorFromCourse`, `sp_Admin_AssignTAtoCourse`, `sp_Admin_UnassignTAFromCourse`, `sp_Admin_EnrollStudentInCourse`, `sp_Admin_RemoveEnrollment`, `sp_Admin_GetInstructors`, `sp_Admin_GetTAs`, `sp_Admin_GetStudents`, `sp_Admin_GetInstructorAssignments`, `sp_Admin_GetTAAssignments`

**Instructor**
`sp_Instructor_ViewProfile`, `sp_Instructor_UpdateProfile`, `sp_Instructor_ViewCourses`, `sp_Instructor_GetMyCourses`, `sp_Instructor_ViewStudentsByCourse`, `sp_Instructor_GetMyStudentsByCourse_UI`, `sp_Instructor_GetMyTAsByCourse`, `sp_Instructor_SaveGrade`, `sp_Instructor_GetGrade`, `sp_Instructor_DeleteGrade`, `sp_Instructor_ViewGradesByCourse`, `sp_Instructor_ViewAttendanceByCourse`, `sp_Get_AvgGrade_Safe`

**Teaching assistant**
`sp_TA_ViewCourses`, `sp_TA_ViewStudentsByCourse`, `sp_TA_ViewAttendance`, `sp_TA_RecordAttendance`, `sp_TA_UpdateAttendance`, `sp_TA_DeleteAttendance`

**Student**
`sp_Student_ViewProfile`, `sp_Student_UpdateOwnPhone`, `sp_Student_ViewCourses`, `sp_Student_ViewGrades`, `sp_Student_ViewAttendance`

**Role requests**
`sp_RoleRequest_Submit`, `sp_RoleRequest_GetMy`, `sp_RoleRequest_GetPending`, `sp_RoleRequest_Approve`, `sp_RoleRequest_Deny`

## 5. Views

Views give controlled, read-only access to filtered or decrypted data. Examples:

- `vw_Admin_Logs`, `vw_Admin_Users`, `vw_Admin_Courses`, `vw_Admin_RoleRequests`: admin screens.
- `vw_Student_Self`, `vw_Student_Courses`, `vw_Student_Grades`, `vw_Student_Attendance`: a student's own data.
- `vw_Instructor_*` and `vw_TA_*`: data limited to assigned courses.
- `vw_Course_Public`: level 1 course information for guests.
- `vw_Grades_GroupSize_Safe`, `vw_Attendance_Aggregate_Safe`: aggregates that hide small groups.
- `vw_MLS_Levels`, `vw_Security_Matrix`: reference views of the security model.

## 6. Database schema

| Table | Purpose |
|-------|---------|
| `USERS` | Accounts with role, clearance and a link to the student, instructor or TA record |
| `STUDENT` | Student data, including the encrypted phone |
| `INSTRUCTOR` | Instructor data |
| `TA` | Teaching assistant data |
| `COURSE` | Course data and its clearance level |
| `GRADES` | Encrypted grades per student and course |
| `ATTENDANCE` | Attendance records |
| `COURSE_STUDENT` | Student enrollment |
| `INSTRUCTOR_COURSE` | Instructor to course assignment |
| `TA_COURSE` | TA to course assignment |
| `ROLE_REQUESTS` | Role upgrade requests |
| `LOGS` | Audit trail |
| `RBAC_RANK` | Role hierarchy |

Design principles:

- Soft deletes (`IsDeleted`) instead of hard deletes
- Encrypted sensitive attributes
- Foreign key integrity and check constraints
- Centralized access control
- Clear separation of duties

## 7. Screenshots

The screens below are the admin side of the application. They show that all actions go through stored procedures and that sensitive actions are logged.

### 7.1 Admin dashboard

![Admin dashboard menu](img/admin-menu.png)

The main control panel is available only to the Admin role (clearance 5). From here the admin manages users, role requests, courses and assignments, and opens the read-only logs.

### 7.2 User management

![System users](img/users.png)

All accounts with their role and clearance level. The admin can add users, change roles and delete users. Every operation runs through a stored procedure, so RBAC is enforced in the database.

### 7.3 Role upgrade requests

![Role requests](img/role-requests.png)

Pending requests submitted by students. The admin approves or denies each one. A processed request updates the user's role, changes the request status and writes an audit log entry. This controls privilege escalation.

### 7.4 Instructor assignments

![Assign or unassign instructor](img/assign-instructor.png)

The admin assigns or removes instructors on courses. The database validates that only admins can change assignments and that the course is valid.

### 7.5 Audit logs

![System logs](img/audit-logs.png)

Read-only log with username, action, details and timestamp. Entries are created automatically for sensitive operations such as registration, role changes and assignments. Only the admin can read it.

## 8. Summary

- Access is controlled by role and by clearance level.
- Sensitive operations are enforced in the database, not in the GUI.
- Sensitive attributes are encrypted with AES-256.
- Critical actions are audited.
