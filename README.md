# Student Record Management System (C)

A console-based **Student Record Management System** developed in **C** as a first-year semester project. It provides **role-based access control (RBAC)** and persistent plain-text file storage for managing student records.

---

## Features

- **Role-Based Login System (`login`):**
  - Authenticates against `credentials.txt` (`username password role`) with up to **3 login attempts** (`MAX_ATTEMPTS = 3`).
  - Routes users to role-specific menus based on their role:
    - **`admin` (`adminMenu`):** Add, Display All, Search by Roll, Update, and Delete student records.
    - **`staff` (`staffMenu`):** Add, Display All, Search by Roll, and Update student records (no Delete access).
    - **`guest` (`guestMenu`):** Read-only access to Display All and Search by Roll.
- **CRUD Operations on `students.txt`:**
  - **Add Student (`addStudent`):** Appends `roll`, `name`, and `mark` to `students.txt`.
  - **Display All Students (`displayStudents`):** Prints a formatted table (`Roll | Name | Mark`) of all stored records.
  - **Search Student (`searchStudent`):** Looks up a student record by roll number.
  - **Update Student (`updateStudent`):** Modifies a student's name and marks by roll number using a temporary file (`temp.txt`) swap.
  - **Delete Student (`deleteStudent`):** Removes a student record by roll number using a temporary file (`temp.txt`) swap.

---

## Tech Stack

- **Language:** C (`stdio.h`, `stdlib.h`, `string.h`)
- **Storage:** Plain-text File I/O (`students.txt`, `credentials.txt`)

---

## Project Structure

```text
Student-Record-Management-System-project/
├── project.c          # Complete C source code (auth, RBAC menus, CRUD)
├── credentials.txt    # Default user credentials and roles (admin, staff, guest)
├── a.exe              # Precompiled Windows executable
└── README.md
```

---

## Default Credentials (`credentials.txt`)

| Username | Password | Role | Permissions |
| :--- | :--- | :--- | :--- |
| `admin` | `admin123` | `admin` | Add, Display, Search, Update, Delete |
| `staff` | `staff123` | `staff` | Add, Display, Search, Update |
| `guest` | `guest123` | `guest` | Display, Search (Read-only) |

---

## Getting Started

### Compile & Run

```bash
gcc project.c -o student_mgmt
./student_mgmt
```

On Windows (PowerShell / CMD):

```powershell
gcc project.c -o student_mgmt.exe
.\student_mgmt.exe
```

> **Note:** Ensure `credentials.txt` is present in the same working directory as the executable before running the program.
