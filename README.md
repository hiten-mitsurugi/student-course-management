# Student & Course Management System

A distributed student and course management system built with Java RMI for backend services and Laravel for the web interface. This project demonstrates a three-tier architecture integrating Java-based RMI servers, XML data handling, and a modern PHP web application.

## 📋 Overview

This system consists of three main components:
- **Java RMI Server**: Handles business logic and database operations for students and courses
- **Java Client**: Parses XML files and sends data to the RMI server
- **Laravel Web Application**: Provides a web interface to view and manage students and courses

## 🏗️ Architecture

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│   Java Client   │─────▶│  Java RMI Server │─────▶│   PostgreSQL    │
│  (XML Parser)   │      │  (Port 9100)     │      │    Database     │
└─────────────────┘      └──────────────────┘      └─────────────────┘
                                   │
                                   │
                         ┌─────────▼──────────┐
                         │  Laravel Web App   │
                         │   (PHP 8.2+)       │
                         └────────────────────┘
```

## 📁 Project Structure

```
FinalFinalProject/
├── server/                 # Java RMI Server
│   ├── Server.java        # Main RMI server
│   ├── StudentAdmission.java
│   ├── CoursesAvailable.java
│   ├── DatabaseOperations.java
│   ├── DatabaseConnect.java
│   └── org/postgresql/    # PostgreSQL JDBC driver
├── client/                # Java RMI Client
│   ├── Client.java        # Main client application
│   ├── Students.xml       # Student data
│   ├── Courses.xml        # Course data
│   └── Trial.java
└── ProjectIT106/          # Laravel Web Application
    ├── app/
    ├── database/
    ├── routes/
    └── resources/
```

## 🚀 Features

### Java RMI Server
- **Remote Method Invocation (RMI)** for distributed computing
- Student enrollment management
- Course registration system
- PostgreSQL database integration
- Separate interfaces for students and courses

### Java Client
- XML parsing for bulk data import
- RMI client for remote server communication
- Automated data synchronization

### Laravel Web Application
- Student listing and management
- Course viewing per student
- Modern MVC architecture
- Database migrations for easy setup
- Eloquent ORM for database operations

## 🛠️ Technologies Used

### Backend (Java)
- Java SE
- Java RMI (Remote Method Invocation)
- PostgreSQL JDBC Driver (42.7.3)
- XML DOM Parser

### Web Application
- Laravel 11.0
- PHP 8.2+
- PostgreSQL Database
- Blade Template Engine
- Pest Testing Framework

## 📦 Prerequisites

- **Java Development Kit (JDK)** 8 or higher
- **PostgreSQL** database server
- **PHP** 8.2 or higher
- **Composer** (PHP dependency manager)
- **Node.js & npm** (for Laravel assets)

## ⚙️ Installation & Setup

### 1. Database Setup

Create a PostgreSQL database:
```sql
CREATE DATABASE student_course_db;
```

### 2. Java RMI Server Setup

Navigate to the server directory:
```bash
cd server
```

Compile the Java files:
```bash
javac -classpath postgresql-42.7.3.jar *.java
```

Start the RMI server:
```bash
java -classpath postgresql-42.7.3.jar; Server
```

The server will start on port **9100**.

### 3. Java Client Setup

Navigate to the client directory:
```bash
cd client
```

Compile the client:
```bash
javac *.java
```

Run the client to import XML data:
```bash
java Client
```

### 4. Laravel Application Setup

Navigate to the Laravel project:
```bash
cd ProjectIT106
```

Install PHP dependencies:
```bash
composer install
```

Install Node.js dependencies:
```bash
npm install
```

Copy environment file:
```bash
cp .env.example .env
```

Generate application key:
```bash
php artisan key:generate
```

Configure your database in `.env`:
```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=student_course_db
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

Run database migrations:
```bash
php artisan migrate
```

Start the development server:
```bash
php artisan serve
```

Build assets:
```bash
npm run dev
```

## 🎯 Usage

### Running the System

1. **Start PostgreSQL** database server
2. **Start the Java RMI Server** (runs on port 9100)
3. **Run the Java Client** to import XML data
4. **Start the Laravel application** (`php artisan serve`)
5. Access the web interface at `http://localhost:8000`

### Web Interface Routes

- `/` - Welcome page
- `/students` - List all students
- `/view-courses/{student_id}` - View courses for a specific student

## 📊 Database Schema

### Students Table
- `student_id` - Primary key
- `name` - Student name
- `age` - Student age
- `address` - Student address
- `contact_number` - Contact information

### Courses Table
- `course_id` - Primary key
- `student_id` - Foreign key to students
- `course_title` - Course name
- `course_description` - Course details

## 🧪 Testing

Run Laravel tests:
```bash
php artisan test
```

Or using Pest:
```bash
./vendor/bin/pest
```

## 🔒 RMI Configuration

The RMI server binds the following services:
- `StudentEnrolled` - Student management service
- `CoursesOffered` - Course management service

Default RMI server hostname: `127.0.0.1`  
Default RMI port: `9100`

## 📝 XML Data Format

### Students.xml Example
```xml
<students>
    <student>
        <student_id>2210001</student_id>
        <name>Osorio Roman</name>
        <age>35</age>
        <address>Baragay Agao, Butuan City</address>
        <contact_number>09123456781</contact_number>
    </student>
</students>
```

### Courses.xml Example
```xml
<courses>
    <course>
        <course_id>1001</course_id>
        <student_id>2210001</student_id>
        <course_title>Course Title</course_title>
        <course_description>Course Description</course_description>
    </course>
</courses>
```

## 🤝 Contributing

This is an academic project for IT106. Contributions, issues, and feature requests are welcome for educational purposes.

## 📄 License

This project is created for academic purposes.

## 👥 Authors

IT106 - 2nd Year, 2nd Semester Final Project

## 🐛 Troubleshooting

### RMI Server Issues
- Ensure port 9100 is not blocked by firewall
- Verify PostgreSQL JDBC driver is in classpath
- Check database connection settings

### Laravel Issues
- Run `composer install` if dependencies are missing
- Ensure PostgreSQL is running
- Check `.env` file database credentials
- Run `php artisan config:clear` to clear cached config

### Client Connection Issues
- Verify RMI server is running
- Check XML file paths are correct
- Ensure network connectivity to localhost:9100

## 📞 Support

For questions or issues, please open an issue in the repository.

---

**Note**: This project demonstrates integration between Java RMI distributed systems and modern web frameworks for educational purposes.
