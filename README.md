# Library Management System

A **Web-Based Library Management System** that enables users to search, reserve, check out, and review books, while administrators manage book inventory, reservations, user accounts, and generate reports.

## Features

### User

* **Search** books by title, author, ISBN, or category
* **View availability** status (Available, Checked Out, Reserved)
* **Reserve** out-of-stock books & receive email notification when available
* **Check out** available books
* **Leave** ratings & reviews
* **Favorite** books for quick access
* **Email OTP–based login (2FA)** for enhanced security

### Admin / Librarian

* **Add**, **update**, **delete** book records
* **Approve** or **deny** reservation requests
* **Generate reports** (top borrowed, overdue books)
* **Manage user** accounts & borrowing history

## Tech Stack

* **Frontend:** React, React Router, Context API (theming)
* **Backend:** PHP (session-based auth, PHPMailer)
* **Database:** MySQL

## Setup & Installation

### 2. Backend

1. Copy all `.php` files into `htdocs/LMS` (or equivalent) directory.
2. Update **`db.php`** with MySQL credentials.
3. Install PHP dependencies:

   ```bash
   cd LMS
   composer install
   ```
4. Start local PHP server or XAMPP/AMP stack at **`http://localhost/LMS`**.

### 3. Frontend

```bash
cd lms-frontend
npm install
npm start
```

App will run at **`http://localhost:3000`**.
