# Student Success Hub (SSH)

**University of Professional Studies, Accra (UPSA)**

*Smart Attendance, GPA Calculator & Study Centre*



## 🌐 Live Demo

**Visit the application:** [https://grp5.freedev.app/](https://grp5.freedev.app/)

Student Success Hub is a web-based academic support platform developed as a group academic project at the University of Professional Studies, Accra (UPSA).

The live link provides access to the deployed application prototype.



## 1. Project Overview

Student Success Hub (SSH) is designed to bring essential academic tools and student support services together in one platform.

The system provides features for attendance management, Grade Point Average (GPA) calculation, study resources and role-based access for students, lecturers and administrators.

The project aims to improve academic organisation, accessibility and interaction within the university environment.

## 2. Project Objectives

The main objectives are to:

- Simplify student attendance management.
- Provide an accessible GPA calculation tool.
- Create a centralised study resource centre.
- Support academic administration through role-based dashboards.
- Improve accessibility for users with different needs.
- Provide a central platform for selected academic activities.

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

The project was developed using the following technologies:

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| JavaScript | Client-side interactivity |
| PHP | Server-side development |
| JSON | Temporary data storage for selected features |
| PHP Sessions | Session management and temporary user data |
| XAMPP | Local development environment |

**Database:** PostgreSQL was considered for integration. However, full database connectivity, schema creation and migration were not completed in this project version.

## 5. Project Structure

The repository is organised into the following directories and files:

```text
G5_attend/
│
├── admin/              # Administrator features
├── assets/             # CSS, JavaScript and other assets
├── attendance/         # Attendance management
├── gpa/                # GPA calculator
├── includes/           # Shared PHP files and configuration
├── lecturer/           # Lecturer features
├── student/            # Student features
├── study-centre/       # Study Centre resources
│
├── about.php           # About page
├── index.php           # Main application page
├── login.php           # Login page
├── logout.php          # Logout functionality
├── register.php        # Student registration
├── Dockerfile          # Docker configuration
└── README.md           # Project documentation
```

## 6. Installation and Setup

To run the project locally:

1. Download and install [XAMPP](https://www.apachefriends.org/).
2. Clone or download this repository.
3. Place the `G5_attend` project folder inside the XAMPP `htdocs` directory.
4. Open the XAMPP Control Panel.
5. Start the Apache server.
6. Open a web browser.
7. Visit:

```text
http://localhost/G5_attend/
```

## 7. Authentication

The current prototype includes demonstration accounts for the following user roles:

- Student
- Lecturer
- Administrator

Authentication uses PHP password hashing and verification.

The current implementation uses temporary PHP session-based data for authentication and selected user operations rather than a fully integrated PostgreSQL database.

## 8. Project Status and Limitations

Student Success Hub is a working web application prototype developed for academic purposes.

The project includes user interfaces, role-based dashboards, attendance functionality, GPA calculation, Study Centre resources and accessibility features.

However, the following limitations remain:

- Full PostgreSQL database integration has not been completed.
- Database schema creation and migration have not been completed.
- User information is not fully managed through persistent database storage.
- Some prototype data is maintained using PHP sessions and JSON files.

These areas can be addressed in future development.

## 9. Project Contributors

Developed collaboratively by **Group 5** as part of academic coursework at the University of Professional Studies, Accra (UPSA).

The project represents the collective effort of the group in analysing, designing and developing a web-based academic support platform.

## 10. Future Improvements

Potential improvements include:

- Complete PostgreSQL database integration.
- Persistent user account management.
- Improved attendance data management.
- Enhanced reporting and analytics.
- Additional academic support features.
- Further security and performance improvements.

## 11. Disclaimer

This project was developed for educational and academic purposes. It demonstrates the application of web development concepts in designing and developing an academic support platform.



**Student Success Hub (SSH)**

*Smart Attendance, GPA Calculator & Study Centre*

**University of Professional Studies, Accra (UPSA)**

**Group 5**
