# 📚 EduSync Documentation Wiki

## 🏠 Home

Welcome to the **EduSync Wiki** – your comprehensive guide to understanding, installing, and using the EduSync Streamlined Student Administration Platform.

---

## 📋 Table of Contents

### 🚀 Getting Started
- [System Overview](#-system-overview)
- [Installation Guide](#-installation-guide)
- [Quick Start](#-quick-start)

### 👥 User Guides
- [Student Guide](#-student-guide)
- [Faculty Guide](#-faculty-guide)  
- [Parent Guide](#-parent-guide)
- [Admin Guide](#-admin-guide)

### 🛠️ Technical Documentation
- [Database Schema](#-database-schema)
- [API Reference](#-api-reference)
- [Configuration](#-configuration)
- [Troubleshooting](#-troubleshooting)

### 📊 Development
- [Project Structure](#-project-structure)
- [Code Standards](#-code-standards)
- [Contribution Guide](#-contribution-guide)
- [Testing](#-testing)

---

## 🎯 System Overview

### What is EduSync?
EduSync is a comprehensive educational management system designed to streamline administrative tasks in academic institutions. It provides role-based dashboards for students, faculty, parents, and administrators.

### Key Features
- ✅ **Four-role dashboard system** (Student, Faculty, Parent, Admin)
- ✅ **Course management** with enrollment tracking
- ✅ **Attendance system** with real-time updates
- ✅ **Grade management** with automatic calculations
- ✅ **Notice board** for institutional communication
- ✅ **Reporting and analytics** for performance insights

### Tech Stack
```
Frontend: HTML5, CSS3, JavaScript, Bootstrap
Backend: PHP 7.4+
Database: MySQL 5.7+
Server: XAMPP/Apache
Tools: phpMyAdmin, VS Code
```

---

## ⚡ Installation Guide

### Prerequisites
Before installing EduSync, ensure you have:
- XAMPP/WAMP installed and running
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Modern web browser (Chrome, Firefox, Edge)

### Step-by-Step Installation

#### 1. Download and Extract
```bash
# Clone the repository or download ZIP
git clone https://github.com/yourusername/EduSync.git
```

#### 2. Setup Project Directory
```
# Move to XAMPP htdocs folder
C:\xampp\htdocs\EduSync\
```

#### 3. Database Setup
```sql
-- Access phpMyAdmin: http://localhost/phpmyadmin
-- Create new database: edusync
-- Import: database/edusync.sql
```

#### 4. Configuration
Edit `config/database.php`:
```php
$host = 'localhost';
$username = 'root';
$password = '';
$database = 'edusync';
```

#### 5. Launch Application
```
Open browser and navigate to:
http://localhost/EduSync/
```

### Default Credentials
| Role | Username | Password |
|------|----------|----------|
| Student | student@example.com | password123 |
| Faculty | faculty@example.com | password123 |
| Parent | parent@example.com | password123 |
| Admin | admin@example.com | admin123 |

---

## 👨‍🎓 Student Guide

### Dashboard Features
1. **Course Information**
   - View enrolled courses
   - Access course materials
   - Check course schedules

2. **Attendance Tracking**
   - Daily attendance view
   - Attendance percentage
   - Department-wise analytics

3. **Grade Monitoring**
   - Exam results
   - Assignment marks
   - Grade point average

4. **Notices**
   - Institutional announcements
   - Important dates
   - Event notifications

### How-to Videos
- [How to check attendance](link-to-video)
- [How to view grades](link-to-video)
- [How to download transcripts](link-to-video)

---

## 👨‍🏫 Faculty Guide

### Dashboard Features
1. **Attendance Management**
   - Mark daily attendance
   - Update attendance records
   - Generate attendance reports

2. **Grade Management**
   - Enter exam marks
   - Upload assignment grades
   - Calculate final grades

3. **Course Administration**
   - Create new courses
   - Update course information
   - Manage course materials

4. **Student Monitoring**
   - View student performance
   - Identify at-risk students
   - Generate class reports

### Quick Actions
```
Mark Attendance: Dashboard → Attendance → Select Course → Mark
Enter Grades: Dashboard → Grades → Select Course → Enter Marks
Add Course: Dashboard → Courses → Add New Course
```

---

## 👨‍👩‍👧‍👦 Parent Guide

### Dashboard Features
1. **Child Monitoring**
   - View attendance records
   - Check academic performance
   - Monitor class participation

2. **Communication**
   - Institutional notices
   - Teacher messages
   - Event announcements

3. **Reports**
   - Performance analytics
   - Attendance statistics
   - Progress reports

4. **Downloads**
   - Report cards
   - Attendance sheets
   - Performance graphs

### Access Requirements
- Registered parent account
- Linked student account
- Valid email verification

---

## 👨‍💼 Admin Guide

### Dashboard Features
1. **User Management**
   - Create/Edit/Delete users
   - Assign roles and permissions
   - Reset passwords

2. **Academic Management**
   - Department setup
   - Course catalog management
   - Academic calendar

3. **System Configuration**
   - General settings
   - Email configurations
   - Security settings

4. **Reports & Analytics**
   - Institutional reports
   - Performance analytics
   - Financial reports

### Admin Privileges
- Full system access
- Database management
- Backup and restore
- System logs view

---

## 🗃️ Database Schema

### Core Tables
```sql
-- Users Table
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('student', 'faculty', 'parent', 'admin') NOT NULL,
    full_name VARCHAR(100) NOT NULL,
    department_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Courses Table
CREATE TABLE courses (
    course_id INT PRIMARY KEY AUTO_INCREMENT,
    course_code VARCHAR(20) UNIQUE NOT NULL,
    course_name VARCHAR(100) NOT NULL,
    credit_hours INT NOT NULL,
    department_id INT NOT NULL,
    faculty_id INT,
    schedule VARCHAR(100)
);

-- Attendance Table
CREATE TABLE attendance (
    attendance_id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    attendance_date DATE NOT NULL,
    status ENUM('present', 'absent', 'late') NOT NULL,
    recorded_by INT NOT NULL
);
```

### Entity Relationships
```
Users (1) → (M) Courses (Teaching)
Users (1) → (M) Attendance (Recording)
Courses (1) → (M) Students (Enrollment)
Departments (1) → (M) Users (Membership)
```

---

## ⚙️ Configuration

### Database Configuration
Edit `config/database.php`:
```php
<?php
class Database {
    private $host = "localhost";
    private $username = "root";
    private $password = "";
    private $database = "edusync";
    
    // Connection method
    public function connect() {
        // Implementation
    }
}
?>
```

### Security Settings
Edit `config/security.php`:
```php
<?php
// Session security
session_start();
ini_set('session.cookie_httponly', 1);
ini_set('session.use_only_cookies', 1);

// Password hashing
define('PASSWORD_ALGO', PASSWORD_BCRYPT);
define('PASSWORD_COST', 12);
?>
```

### Email Configuration
Edit `config/email.php`:
```php
<?php
// SMTP settings
define('SMTP_HOST', 'smtp.gmail.com');
define('SMTP_PORT', 587);
define('SMTP_USER', 'your-email@gmail.com');
define('SMTP_PASS', 'your-password');
?>
```

---

## 🐛 Troubleshooting

### Common Issues

#### 1. Database Connection Error
**Problem**: Cannot connect to MySQL database
**Solution**:
```php
// Check database credentials
// Verify MySQL service is running
// Ensure database 'edusync' exists
```

#### 2. Login Issues
**Problem**: Unable to login with correct credentials
**Solution**:
- Clear browser cookies
- Check session configuration
- Verify password hashing

#### 3. File Upload Errors
**Problem**: Cannot upload files to server
**Solution**:
```php
// Check upload directory permissions
// Verify PHP upload limits
// Check file size restrictions
```

#### 4. Performance Issues
**Problem**: Slow page loading
**Solution**:
- Enable MySQL query caching
- Optimize database indexes
- Implement page caching

### Error Codes Reference
| Code | Meaning | Solution |
|------|---------|----------|
| ERR-DB-001 | Database connection failed | Check MySQL service |
| ERR-AUTH-001 | Authentication failed | Verify credentials |
| ERR-FILE-001 | File upload error | Check permissions |
| ERR-SESS-001 | Session expired | Clear cookies |

---

## 📁 Project Structure

```
EduSync/
├── 📂 assets/                  # Static Resources
│   ├── css/                   # Stylesheets
│   ├── js/                    # JavaScript files
│   ├── images/                # UI assets
│   └── uploads/               # File storage
├── 📂 config/                 # Configuration
│   ├── database.php           # DB connection
│   ├── constants.php          # App constants
│   └── security.php           # Security settings
├── 📂 includes/               # Common components
│   ├── header.php             # Page header
│   ├── footer.php             # Page footer
│   ├── auth.php               # Auth functions
│   └── database.php           # DB functions
├── 📂 dashboard/              # Role dashboards
│   ├── student/               # Student interface
│   ├── faculty/               # Faculty interface
│   ├── parent/                # Parent interface
│   └── admin/                 # Admin interface
├── 📂 modules/                # Feature modules
│   ├── courses/               # Course management
│   ├── attendance/            # Attendance system
│   ├── grades/                # Grade management
│   └── notices/               # Notice board
├── 📂 database/               # Database files
│   ├── schema.sql             # Database schema
│   ├── sample_data.sql        # Sample data
│   └── backup/                # Backup files
├── index.php                  # Home page
├── login.php                  # Login page
├── register.php               # Registration
└── README.md                  # Documentation
```

---

## 📝 Code Standards

### PHP Coding Standards
```php
<?php
// Use PSR-12 coding standards
namespace EduSync;

class ExampleClass
{
    private $property;
    
    public function __construct($parameter)
    {
        $this->property = $parameter;
    }
    
    public function exampleMethod(): string
    {
        return $this->property;
    }
}
?>
```

### Database Naming Conventions
- Tables: `snake_case` (e.g., `student_courses`)
- Columns: `snake_case` (e.g., `first_name`)
- Primary keys: `table_name_id` (e.g., `user_id`)
- Foreign keys: `referenced_table_id` (e.g., `course_id`)

### Security Guidelines
1. Always validate user input
2. Use prepared statements for SQL
3. Hash passwords with bcrypt
4. Implement CSRF protection
5. Use HTTPS in production

---

## 🤝 Contribution Guide

### How to Contribute
1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes**
4. **Commit with descriptive messages**
   ```bash
   git commit -m "Add: New feature description"
   ```
5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```
6. **Create a Pull Request**

### Code Review Process
1. Automated testing
2. Manual code review
3. Security review
4. Performance testing

### Issue Reporting
Use the GitHub issue tracker with:
- Clear description
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable

---

## 🧪 Testing

### Unit Tests
```php
<?php
use PHPUnit\Framework\TestCase;

class UserTest extends TestCase
{
    public function testUserCreation()
    {
        $user = new User("test@example.com", "John Doe");
        $this->assertEquals("test@example.com", $user->getEmail());
    }
}
?>
```

### Integration Tests
- Database connection tests
- Authentication flow tests
- CRUD operation tests
- Role permission tests

### Browser Tests
- Cross-browser compatibility
- Responsive design testing
- User flow testing
- Performance testing

---

## 🔄 Version History

### v1.0.0 (Initial Release)
- Four-role dashboard system
- Basic CRUD operations
- Authentication system
- Database integration

### v1.1.0 (Planned)
- [ ] Mobile-responsive design
- [ ] Advanced reporting
- [ ] Email notifications
- [ ] API development

### v2.0.0 (Future)
- [ ] Mobile application
- [ ] Real-time features
- [ ] AI-powered analytics
- [ ] Cloud integration

---

## 📞 Support & Contact

### Getting Help
- **Documentation**: This wiki
- **Issues**: GitHub Issues
- **Email**: support@edusync.example.com
- **Forum**: Community discussions

### Development Team
- Project Lead: [Jablay Noor Rahman]
- Database Architect: [Jablay Noor rahman]
- Frontend Developer: [Gazi Mohammad Abrar Zawad]
- Backend Developer: [Prithviraj Chowdhury]

### Academic Context
- **Course**: Database Management Systems Lab (ICE-2108)
- **Institution**: [Your University]
- **Semester**: 2nd Year, 2nd Semester
- **Academic Year**: [Year]

---

