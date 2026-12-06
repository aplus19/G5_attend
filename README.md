# Student Success Hub (SSH)

**University of Professional Studies, Accra (UPSA)**

*Smart Attendance, GPA Calculator & Study Centre*

## 1. Project Overview

Student Success Hub (SSH) is a web-based academic support platform developed as a group academic project at the University of Professional Studies, Accra (UPSA).

The platform aims to bring essential academic tools and student support services together in one system. It provides features for attendance management, Grade Point Average (GPA) calculation, study resources and role-based access for students, lecturers and administrators.

## 2. Project Objectives

The main objectives are to:

- Simplify student attendance management.
- Provide an accessible GPA calculation tool.
- Create a centralised study resource centre.
- Support academic administration through role-based dashboards.
- Improve accessibility for users with different needs.

## 3. System Features

### Student Module
- Student dashboard.
- Attendance participation.
- GPA calculator.
- Study Centre access.
- Profile management.

### Lecturer Module
- Lecturer dashboard.
- Course management.
- Attendance session management.
- Attendance reporting.

### Administrator Module
- Administrative dashboard.
- Course management.
- System administration features.

### Accessibility Features
- Read-aloud functionality.
- Text-size adjustment.
- High-contrast mode.
- Keyboard accessibility support.

## 4. Technologies Used

- HTML5
- CSS3
- JavaScript
- PHP
- JSON files and PHP sessions for prototype data handling
- XAMPP for local development

**Database:** PostgreSQL was considered for database integration. However, full database connectivity, schema creation and migration were not completed in this project version.

## 5. Project Structure

The project is organised into the following modules:

- `admin/` – Administrative features.
- `attendance/` – Attendance management.
- `assets/` – Stylesheets, scripts and other assets.
- `gpa/` – GPA calculation.
- `includes/` – Shared configuration, authentication and layout files.
- `lecturer/` – Lecturer features.
- `student/` – Student features.
- `study-centre/` – Study resources.
- `index.php` – Main application entry point.
- `login.php` – User login.
- `register.php` – Student registration.

## 6. Installation and Setup

To run the project locally:

1. Install XAMPP.
2. Clone or download this repository.
3. Place the project folder inside the XAMPP `htdocs` directory.
4. Start Apache from the XAMPP Control Panel.
5. Open a browser.
6. Visit:

   `http://localhost/G5_attend/`

## 7. Authentication

The current prototype includes demonstration accounts for student, lecturer and administrator roles.

Authentication uses PHP password hashing and verification. User information is handled through temporary PHP session-based data rather than a fully integrated PostgreSQL database.

## 8. Project Status and Limitations

Student Success Hub is an academic group project and a working web application prototype.

Implemented features include the main user interfaces, role-based dashboards, attendance functionality, GPA calculator, Study Centre and accessibility tools.

The current version uses PHP sessions and JSON-based storage for selected features. Full PostgreSQL database integration, including database connectivity, table creation and persistent user management, remains incomplete.

## 9. Project Contributors

Developed collaboratively by Group 5 as part of academic coursework at the University of Professional Studies, Accra (UPSA).

**Group:** G5

## 10. Disclaimer

This project was developed for educational and academic purposes. It demonstrates the application of web development concepts in designing an academic support platform.

---

**Student Success Hub (SSH)**  
*Smart Attendance, GPA Calculator & Study Centre*  
University of Professional Studies, Accra (UPSA)
