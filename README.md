# JOB-PORTAL

A traditional PHP job-management portal for applicants and administrators.

## Overview

JOB-PORTAL provides public job browsing and applicant registration, application submission, résumé/attachment uploads, company and category exploration, and a separate applicant/admin area backed by MySQL or MariaDB.

## Features

- Browse jobs and companies
- Search jobs by title, company, category, or advanced criteria
- Register and authenticate applicants
- Submit job applications and upload attachments
- Track application registration status
- Manage jobs, applicants, companies, categories, and users through the administrative area

## Technology

- PHP
- MySQL/MariaDB
- HTML, CSS, JavaScript
- Bootstrap and jQuery
- Font Awesome

## Project Structure

```text
index.php             Public-site router and entry point
process.php           Registration, login, and application handlers
home.php              Public landing page
applicationform.php    Applicant job application form
register.php          Applicant registration form
login.php             Login interface
applicant/            Applicant account and application views
admin/                Administrative management area
include/              Database configuration and application classes
theme/                Shared page templates and frontend presentation
photos/               Uploaded images or documents
erisdb.sql            Database schema and sample data
```

## Requirements

- PHP 7.3 or newer is recommended
- Apache or another PHP-capable web server
- MySQL or MariaDB
- PHP session support
- File-upload support for applicant attachments

## Setup

1. Clone the repository:

```bash
git clone https://github.com/iamchh/JOB-PORTAL.git
cd JOB-PORTAL
```

2. Create a database named `erisdb`.

3. Import the supplied SQL dump:

```bash
mysql -u root -p erisdb < erisdb.sql
```

You can also import `erisdb.sql` with phpMyAdmin.

4. Open `include/initialize.php` and verify its database host, database name, username, and password. The SQL dump defines the database name as `erisdb`.

5. Place the project in an Apache document root (or run it with PHP's development server):

```bash
php -S localhost:8000
```

6. Visit:

```text
http://localhost:8000/index.php
```

## Database

The `erisdb.sql` dump contains the schema and sample records for tables including:

- `tblapplicants`
- `tblattachmentfile`
- `tblcategory`
- `tblcompany`
- `tblemployees`
- `tbljob`
- `tbljobregistration`
- `tblusers`

## Security Notes

This repository is a basic educational/project implementation and should not be deployed unchanged in production. Before production use:

- Replace SHA-1 password handling with password hashing APIs such as `password_hash()` and `password_verify()`
- Replace direct SQL string construction with prepared statements
- Validate and restrict uploaded file types and sizes
- Add CSRF protection
- Harden session and authentication handling
- Remove embedded credentials or sample accounts

## License

No license has been specified for this repository.
