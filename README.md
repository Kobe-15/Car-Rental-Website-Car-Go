# Car&Go

**Car Rental Management System** — a PHP and MySQL-based car rental web application for browsing available vehicles, registering users, listing cars for rent, uploading car documents, and completing checkout details.

## Status
Academic project (2023) — not actively maintained, shared for portfolio purposes.

## Academic Project Disclaimer

This repository contains a student academic project completed for learning and portfolio presentation.

- The code reflects beginner-level practices and the requirements at the time of submission.
- It is provided as-is for demonstration and review, not as a production-ready system.
- Security, scalability, and reliability hardening are intentionally out of scope for this archived version.
- Any credentials, secrets, and environment-specific values should be replaced with local values before running.

## Purpose

Car&Go helps users and car owners manage the rental flow in one place by:
- Letting guests browse the landing page, services page, and car categories
- Supporting user registration and login
- Allowing logged-in users to view available cars and proceed to checkout
- Letting car owners submit a car listing with vehicle details, photos, license files, and registration files
- Storing uploaded car photos and papers separately for organized management
- Displaying dynamic car listings from the database

## Project Structure

```text
car-rental-system/
├── index.php                 # Public landing page
├── login.php                 # Login form
├── login_index.php           # Logged-in home page
├── login_services.php        # Logged-in car listing page
├── services.php              # Public car gallery page
├── Listing.php               # Add-car/listing form and upload handler
├── checkout.php              # Checkout and payment form
├── signup.php                # User registration page
├── logout.php                # Session logout handler
├── forgot.php                # Password recovery page
├── database.php              # MySQL connection helper
├── config.php                # Database and mail credentials
├── mail.php                  # Email-related logic
├── autocomplete.js           # Location search autocomplete
├── filter.js                 # Car category filtering
├── menu.js                   # Mobile menu and UI behavior
├── checkout.js               # Checkout form interactions
├── signup.js                 # Signup form interactions
├── style.css                 # Main site styles
├── checkout.css             # Checkout page styles
├── DATABASE/
│   └── car_go.sql            # Database dump and sample data
├── Car_images/               # Uploaded car photos
├── Car_papers/               # Uploaded licenses and registration files
├── img/                      # Site assets and sample team/car images
├── includes/
│   └── header.php            # Shared header markup
├── PHPMailer-master/         # Email library
└── fontawesome-free-6.4.0-web/ # Icon set
```

## Main Features

- **Public car browsing** — guests can explore the landing page and the static services gallery
- **User accounts** — signup, login, logout, and forgot-password flow
- **Car listings** — logged-in users can view dynamic listings pulled from the database
- **Add car form** — owners can submit vehicle information, upload a car photo, and upload supporting papers
- **Category filtering** — sedan, crossover, hatchback, MPV, SUV, van, and pickup truck filters
- **Checkout form** — billing and payment details for the rental flow
- **Responsive UI** — built with HTML, CSS, JavaScript, and icon libraries

## Tech Stack

- **Backend:** PHP
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript
- **Email:** PHPMailer
- **Icons:** Font Awesome, Boxicons, Unicons

## Data and File Storage

- Car photos uploaded through the listing form are stored in `Car_images/`
- Owner license and registration files are stored in `Car_papers/`
- Sample and production listing data are stored in the `listing` table
- User account data is stored in the `cargo` table
- Verification/reset codes are stored in the `codes` table

## Getting Started

### Prerequisites

- PHP 8.x or compatible PHP 7.x environment
- MySQL or MariaDB
- Apache or another local PHP web server

### Setup

1. Clone or copy the project into your web server directory.
2. Create the database named `car_go`.
3. Import `DATABASE/car_go.sql` into MySQL.
4. Update `config.php` with your local database credentials.
5. If you plan to use email features, update the mail credentials in `config.php` as well.
6. Make sure the `Car_images/` and `Car_papers/` folders are writable by the web server.
7. Open `index.php` in your browser through your local server.

## Usage Flow

1. Visit the public landing page in `index.php`.
2. Browse the public car gallery in `services.php`.
3. Sign up or log in.
4. After login, browse the dynamic car list in `login_services.php`.
5. Add a car through `Listing.php` if you are submitting a listing.
6. Continue to `checkout.php` to enter billing and payment details.

## Notes

- The project currently keeps database and mail credentials inside `config.php`; move secrets out of source control before production use.
- The public car gallery in `services.php` uses static image paths, while `login_services.php` uses database-driven listings from `Car_images/`.
- Pickup truck naming differs slightly across some files (`pickup-truck`, `pick-up_truck`), so keep category names consistent if you extend the project.

## Files Worth Reviewing

- `index.php` and `login_index.php` for the home pages
- `services.php` and `login_services.php` for car browsing
- `Listing.php` for uploads and database insertion
- `checkout.php` for the checkout form
- `DATABASE/car_go.sql` for schema and sample records
- `config.php` and `database.php` for connection settings

## Screenshots

### Home Page
![Home page](screenshots/CarGo_home.png)

### Listing / Add Car
![Listing form](screenshots/CarGo_listing.png)

### Login
![Login page](screenshots/CarGo_login.png)

### Checkout
![Checkout page](screenshots/CarGo_checkout.png)

## License

All rights reserved.