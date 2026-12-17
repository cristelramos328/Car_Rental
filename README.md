# Car Rental System

**Group:** Hanbok Byte  
**Subject:** IPT - Web System Project

## Members

| Name | GitHub username | Role |
|------|-----------------|------|
| Cristel Rose M. Ramos | cristelramos328 | Backend |
| Quinie C. Capangpangan | capangpanganquinie-20 | Frontend |

## Description

Car Rental System is a web-based application developed to simplify vehicle rental operations. Customers can browse available vehicles, create accounts, submit rental requests, and monitor their rental status. Vehicle owners or administrators can manage vehicles, review rental requests, approve or reject bookings, and manage payments.

The system is designed for car rental businesses that want to manage their rental operations through a centralized web application.

## Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5
- **Backend:** PHP, PHP MVC-style architecture, PHP Controllers and Models, PHPMailer
- **Database:** MySQL

## How to Run

### 1. Clone the Repository

Choose the instructions based on your operating system.

**Windows (XAMPP)**

Open PowerShell:

```powershell
cd C:\xampp\htdocs
git clone https://github.com/cristelramos328/Car_Rental.git
cd Car_Rental
```

**macOS (XAMPP)**

Open Terminal:

```bash
cd /Applications/XAMPP/htdocs
git clone https://github.com/cristelramos328/Car_Rental.git
cd Car_Rental
```

**Linux (XAMPP)**

Open Terminal:

```bash
cd /opt/lampp/htdocs
git clone https://github.com/cristelramos328/Car_Rental.git
cd Car_Rental
```

For Linux users with a separately installed Apache server, the common directory is:

```bash
cd /var/www/html
git clone https://github.com/cristelramos328/Car_Rental.git
cd Car_Rental
```

### 2. Start XAMPP

- Open the XAMPP Control Panel.
- Start **Apache**.
- Start **MySQL**.

### 3. Configure the Environment File

Inside the project folder, create your `.env` file by copying `.env.example`.

**Windows (PowerShell):**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

### 4. Configure the Database

Open phpMyAdmin:

```text
http://localhost/phpmyadmin
```

- Select the Import tab.
- Choose the `database.sql` file from the project folder.
- Click Import to initialize the database.

Default database settings:

```ini
DB_SERVER=127.0.0.1
DB_PORT=3306
DB_NAME=car_rental
DB_USERNAME=root
DB_PASSWORD=
```

### 5. Open the System

Open your browser and visit:

```text
http://localhost/Car_Rental/
```

### 6. Configure Email (Optional)

To enable customer OTP login and password reset, configure your SMTP credentials in `.env`.

```ini
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your-email@gmail.com
SMTP_PASSWORD=your-app-password
SMTP_ENCRYPTION=tls
SMTP_FROM_EMAIL=your-email@gmail.com
SMTP_FROM_NAME="Vehicle Rental Management System"
```

For Gmail, use an App Password instead of your regular Gmail password.

### 7. Configure PayMongo (Optional)

For testing e-wallet payments, add your PayMongo test credentials to `.env`.

```ini
PAYMONGO_PUBLIC_KEY=pk_test_your_public_key
PAYMONGO_SECRET_KEY=sk_test_your_secret_key
PAYMONGO_WEBHOOK_SECRET=your_test_webhook_secret
```

The system uses PayMongo test mode only. Do not use live payment credentials.

## Default Accounts

| Role | Username / Email | Password |
|------|----------|----------|
| Owner / Admin | admin@carental.com | admin123 |
| Customer | Register a new account | Set during registration |

**Note:** Change the default administrator password after your first login.

## Live Demo

Not yet deployed. Run the project locally using XAMPP.

## Folder Guide

- `app/` - Main application files, including Controllers, Models, Services, and Views.
- `app/Controllers/` - Handles user requests and system processes.
- `app/Models/` - Handles database operations and application data.
- `app/Services/` - Handles email delivery and PayMongo integration.
- `app/Views/` - Contains the system's user interface pages.
- `admin/` - Administrator pages and related libraries.
- `assets/css/` - Stylesheets and design files.
- `uploads/` - Uploaded vehicle images and rental documents.
- `database.sql` - SQL file for database initialization.
- `config.php` - Database connection and application configuration.
- `document.php` - Handles private document access.
- `paymongo_*.php` - PayMongo checkout and payment processing.
- `privacy_policy.php` - Privacy policy page.
- `terms.php` - Terms and conditions page.
- `README.md` - Project documentation.

## Important Notes

- PHP 8.x is required.
- MySQL or MariaDB is required.
- Apache must have PHP and MySQLi enabled.
- PHP cURL is required for PayMongo checkout.
- Internet access is needed for external Bootstrap and icon libraries.
- Email and e-wallet payment features require additional configuration.
- This project is intended for academic learning, demonstration, and early-stage development. Review security and privacy requirements before production use.