
# DOME NOIR - Café Point of Sale System

## Project Overview

DOME NOIR is a web-based Point of Sale (POS) application designed for cafés and coffee shops.

The system supports daily café operations, including sales transactions, product and menu management, customer management, membership management, and user authentication.

This project was developed as an academic project at Mahanakorn University of Technology in 2026.

## Features

- **Point of Sale (POS):** Records customer orders and sales transactions.
- **Product and Menu Management:** Supports adding, editing, and deleting products and beverage menus.
- **Customer Management:** Stores and manages customer information.
- **Membership Management:** Supports café membership records.
- **User Authentication:** Provides user registration and login functionality.
- **Role-Based Access Control:** Restricts administrative functions to authorized users.
- **Password Hashing:** Uses bcrypt for password hashing.

## Tech Stack

| Category | Technologies |
| --- | --- |
| Programming Language | JavaScript |
| Backend | Node.js, Express.js |
| Frontend | EJS |
| Database | MongoDB |
| Authentication | Session-based Authentication |
| Password Hashing | bcrypt |
| Version Control | Git, GitHub |

## Project Structure

```text
POS-Mini-Project-Dome-Noir/
├── config/             # Database and authentication configuration
├── controllers/        # Application and business logic
├── middleware/         # Authentication and authorization middleware
├── models/             # Database models
├── public/             # Static assets
├── routes/             # Application routes
├── views/              # EJS templates
├── app.js              # Application entry point
├── generateAdmin.js    # Administrator account setup script
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB
- Git

### Installation

1. Clone the repository.

```bash
git clone https://github.com/Wattana2005/POS-Mini-Project-Dome-Noir.git
cd POS-Mini-Project-Dome-Noir
```

2. Install project dependencies.

```bash
npm install
```

3. Configure the MongoDB connection.

Review the database configuration in:

```text
config/db.js
```

Set up a local MongoDB database or a MongoDB Atlas database using your own connection settings.

4. Configure authentication and session settings.

Review the authentication configuration in:

```text
config/auth.js
```

Do not commit database credentials or session secrets to the repository.

5. Administrator account setup.

The repository includes an administrator account setup script:

```text
generateAdmin.js
```

Review its configuration before running it and use your own administrator credentials.

6. Start the application.

```bash
node app.js
```

7. Open the application using the local address and port configured in `app.js`.

## Learning Outcomes

This project provided practical experience in:

- Backend development using Node.js and Express.js.
- Server-side rendering with EJS.
- MongoDB database management.
- CRUD operations and application routing.
- User authentication and role-based access control.
- Organizing a web application using MVC concepts.

## Project Information

- Project Type: Academic Project
- Year: 2026
- University: Mahanakorn University of Technology

## GitHub

Wattana Kongthong

https://github.com/Wattana2005
