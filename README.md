# HNU Secure Student Records System (SRMS)

**English** | [العربية](README.ar.md)

A secure student records management system built with a database-centric security architecture. A Python Tkinter desktop application connects to Microsoft SQL Server, where all authentication, authorization, encryption and auditing are enforced inside the database itself. The GUI is strictly a presentation layer and holds no security logic. Built as a Database Security term project at Helwan National University (HNU).

## At a glance

| Item | Value |
| --- | --- |
| GUI | Python (Tkinter) |
| Database | Microsoft SQL Server |
| Architecture | Database-centric security |
| Access control | RBAC + MLS (Bell-LaPadula) |
| Encryption | AES-256 symmetric key |
| Password hashing | SHA2-256 |
| Data access | Stored procedures only |
| Auditing | Full action log |

## Architecture

The system follows a database-centric security model with three layers:

| Layer | Technology | Responsibility |
| --- | --- | --- |
| Presentation | Python Tkinter | Screens only, no security decisions |
| Security and logic | SQL Server stored procedures | Authentication, RBAC, MLS, encryption, auditing |
| Data | SQL Server tables | Encrypted sensitive attributes, soft deletes |

All operations go through stored procedures. Direct table access is denied to every application role.

## Security models

### Authentication

- Handled entirely in SQL Server by `sp_User_Login`
- Passwords hashed with `HASHBYTES('SHA2_256', ...)`, never stored in plaintext
- On success the database returns the username, role and clearance level

### Role-Based Access Control (RBAC)

- Five roles: Admin, Instructor, TA, Student, Guest
- Role hierarchy stored in `RBAC_RANK`, enforced centrally by `sp_CheckAccess`
- Explicit permission validation per action
- Students can request a role upgrade through `ROLE_REQUESTS`, approved by an admin

### Mandatory Access Control (MLS, Bell-LaPadula)

- Five clearance levels: Public, Student, TA, Instructor, Admin
- No read up, no write down, enforced inside the stored procedures

### Encryption at rest

- Key hierarchy: database master key, certificate, AES-256 symmetric key
- Encrypted attributes include usernames, phone numbers and grades
- Encryption and decryption happen only inside SQL Server

### Auditing

- Every sensitive action is logged by `sp_LogAction` into the `LOGS` table
- Admins read the log through the `vw_Admin_Logs` view

## Repository contents

```
.
├── src/                          Python Tkinter application
│   ├── main.py                   Entry point
│   ├── login.py                  Login screen and role routing
│   ├── db.py                     Connection and stored procedure helpers
│   ├── security.py               SHA2-256 helpers matching SQL Server
│   ├── session.py                Session state (user, role, clearance)
│   └── dashboard_*.py            One dashboard per role
├── sql/
│   └── srms_db.sql               Full database: schema, keys, roles, procedures, seed data
├── docs/
│   ├── report.md                 Full technical report (English)
│   ├── report.ar.md              Full technical report (Arabic)
│   ├── img/                      Report screenshots
│   └── project_requirements.pdf  Original project specification
├── requirements.txt
└── LICENSE
```

## How to run

1. Install Microsoft SQL Server and the ODBC Driver 17 for SQL Server.
2. Execute `sql/srms_db.sql` in SQL Server Management Studio. It creates the `SRMS_DB` database with all tables, keys, roles, stored procedures and demo data.
3. Install the Python dependency:

   ```bash
   pip install -r requirements.txt
   ```

4. If your server is not `localhost\SQLEXPRESS`, set the connection environment variables:

   ```bash
   set SRMS_DB_SERVER=your-server\your-instance
   set SRMS_DB_NAME=SRMS_DB
   ```

5. Run the application:

   ```bash
   python src/main.py
   ```

### Demo accounts

The seed script creates demo users, all with the password `Demo@1234`:

| Username | Role |
| --- | --- |
| `admin1`, `admin2` | Admin |
| `DrHassan`, `DrMona`, `DrKarim` | Instructor |
| `AshrafTA`, `SaraTA`, `OmarTA`, `LailaTA` | TA |
| `student1` to `student20` | Student |
| `Guest1` | Guest |

These credentials are for local demonstration only. Change them before any real use.

## Documentation

- [Technical report](docs/report.md) ([Arabic](docs/report.ar.md)) - full documentation of the security design, with screenshots
- [docs/project_requirements.pdf](docs/project_requirements.pdf) - original project specification

## License

MIT
