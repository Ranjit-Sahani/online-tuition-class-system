# Software Requirements Specification (SRS)

## 1. Introduction

The Online Tuition Class System is a web-based application that allows administrators, teachers, and students to manage and participate in online tuition classes.

## 2. Functional Requirements

### 2.1 Admin Module
- Admin can log in securely.
- Admin can add, view, update, and delete teachers.
- Admin can manage student accounts.
- Admin can create, update, and delete courses.
- Admin can assign teachers to courses.
- Admin can monitor student enrollments.
- Admin can manage application information.

### 2.2 Teacher Module
- Teachers can log in securely.
- Teachers can view assigned courses.
- Teachers can schedule online classes.
- Teachers can add online meeting links.
- Teachers can upload study materials.
- Teachers can create assignments.
- Teachers can view student submissions.
- Teachers can evaluate assignments and publish results.

### 2.3 Student Module
- Students can register and log in.
- Students can manage their profiles.
- Students can browse available courses.
- Students can enroll in courses.
- Students can view upcoming online classes.
- Students can join classes through meeting links.
- Students can download study materials.
- Students can submit assignments.
- Students can view marks and results.

## 3. Non-Functional Requirements

### 3.1 Performance
- The application should respond quickly to user requests.
- Database queries should be optimized.

### 3.2 Security
- User authentication must be implemented.
- Role-based access must be maintained.
- Sensitive information must be protected.
- Passwords must not be stored as plain text.

### 3.3 Usability
- The interface should be simple and user-friendly.
- The application should be responsive on different screen sizes.

### 3.4 Reliability
- The application should handle errors properly.
- User data should be stored reliably.

### 3.5 Maintainability
- The application should use organized and reusable code.
- Frontend and backend code should be maintained separately.

## 4. Hardware Requirements

- Computer or laptop
- Minimum 4 GB RAM
- Internet connection
- Modern web browser

## 5. Software Requirements

- Windows / Linux / macOS
- Visual Studio Code
- Node.js 20+
- Angular 17+
- Express.js
- MongoDB
- MongoDB Compass
- Firebase

## 6. User Requirements

- Admin: Manages the application.
- Teacher: Manages courses and learning activities.
- Student: Participates in online learning.

## 7. Project Constraints

- An internet connection is required.
- Only authorized users can access protected features.
- Online meetings will use external meeting links such as Google Meet or Zoom.

## 8. Conclusion

The system aims to provide an organized online learning environment for administrators, teachers, and students.