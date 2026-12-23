# 🎓 Quiz and Examination Management System (QEMS)

<p align="center">
  <strong>A Java-Based Desktop Application for Digital Quiz and Examination Management</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Java-orange?style=for-the-badge&logo=openjdk" />
  <img src="https://img.shields.io/badge/GUI-Java%20Swing-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-Academic-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" />
</p>

---

## 📌 About the Project

The **Quiz and Examination Management System (QEMS)** is a Java-based desktop application designed to simplify and streamline the process of conducting quizzes and managing examinations.

The application provides separate interfaces for administrators/teachers and students, ensuring organized management of student information, quiz creation, question management, examination attempts, and result tracking.

Developed using **Java Swing** and Object-Oriented Programming principles, QEMS provides an interactive graphical user interface and a structured approach to digital examination management.

## 🎯 Objectives

- To develop a user-friendly examination management application.
- To simplify student registration and management.
- To enable teachers to create and manage quizzes.
- To provide students with an interface to attend examinations.
- To automate the evaluation of objective-type questions.
- To provide easy access to examination results.

## ✨ Key Features

### 👨‍🏫 Admin / Teacher Module

- Secure Admin/Teacher Login.
- Student Registration and Management.
- View Registered Student Details.
- Create and Manage Quizzes.
- Add and Manage Multiple Choice Questions (MCQs).
- Monitor Student Examination Performance.
- View Examination Results.

### 👨‍🎓 Student Module

- Student Login.
- Access Available Quizzes.
- Attempt Multiple Choice Questions.
- Submit Examination Answers.
- Automatic Evaluation of Answers.
- View Examination Results and Scores.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java | Core Programming Language |
| Java Swing | Graphical User Interface |
| AWT | GUI Components and Event Handling |
| VS Code | Development Environment |
| Git | Version Control |
| GitHub | Source Code Hosting |

## 🧠 Concepts of Object-Oriented Programming

The project demonstrates the practical implementation of the following Java concepts:

- **Encapsulation:** Organizing data and methods within classes.
- **Inheritance:** Reusing properties and methods through class relationships.
- **Polymorphism:** Supporting flexible method behavior.
- **Abstraction:** Simplifying implementation through essential interfaces and functionality.
- **Exception Handling:** Managing runtime errors and unexpected situations.
- **Collections Framework:** Managing student, quiz, question, and result data using ArrayLists.
- **Event Handling:** Managing user interactions through Java Swing components.

## 📂 Project Structure

```text
QuizManagementSystem/
│
├── src/
│   ├── Main.java
│   ├── AdminLogin.java
│   ├── AdminDashboard.java
│   ├── Student.java
│   ├── StudentStore.java
│   ├── StudentManagement.java
│   ├── QuestionManagement.java
│   ├── StudentQuizAttempt.java
│   ├── Result.java
│   ├── ResultStore.java
│   ├── StudentResults.java
│   └── AdminResults.java
│
├── out/
│   └── Compiled Classes
│
└── README.md
```

*Note: The directory structure is illustrative. Adjust it according to the actual project files.*

## ⚙️ Installation and Execution

### Prerequisites

Make sure the following are installed:

- Java Development Kit (JDK 17 or later).
- Visual Studio Code (or any Java-compatible IDE).
- Git (optional, for cloning the repository).

### Step 1: Clone the Repository

```bash
git clone https://github.com/USERNAME/QuizManagementSystem.git
```

### Step 2: Navigate to the Project Directory

```bash
cd QuizManagementSystem
```

### Step 3: Compile the Source Files

```bash
mkdir -p out
javac -d out src/*.java
```

### Step 4: Run the Application

```bash
java -cp out Main
```

The QEMS desktop application will launch.

## 🖥️ Application Modules

| Module | Description |
|---|---|
| Main Dashboard | Entry point of the application |
| Admin Login | Authentication for administrators/teachers |
| Student Management | Registration and management of
