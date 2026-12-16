# UMass Dining Hall Tracker

A web app for tracking dining hall menu items across campus.

| Name          | Github      |
| ------------- | ----------- |
| Sunny Xie     | sunnyxie29  |
| Thomas Draghi | umassmilker |
| Mark Kulmizev | mkulmizev   |

## Prerequisites

The recommended setup is the course-provided Cargo development environment.

- Git and GitHub CLI (gh)
- Docker Desktop
- Visual Studio Code
- VS Code Dev Containers extension
- The Cargo development environment: https://github.com/timdrichards/cargo

## Set Up Instructions

This project uses the course-provided [Cargo development environment](https://github.com/timdrichards/cargo), which provides the development container and required services, including MongoDB.

1. Start Docker Desktop
2. Clone the Cargo repository:

```bash
gh repo clone timdrichards/cargo
```

3. Follow the Cargo README to configure the development environment and reopen the workspace in the Dev Container.

4. Inside the Cargo workspace, open a terminal, navigate to the `work` directory and clone this repository:

```bash
cd work
gh repo clone sunnyxie29/UMass_Dining_Hall_Tracker
cd UMass_Dining_Hall_Tracker
```

5. Install dependencies

```bash
npm install
```

6.  Create a `.env` file in the project root using the provided `.env.example`:

```bash
cp .env.example .env
```

## Environment Variables

Configure the required environment variables in `.env` file before starting the application.

Update the environment variables with your own configuration:

- MONGODB_URI: MongoDB connection string used by Mongoose to connect to the database.

- ADMIN_EMAIL: Email address for the initial administrator account.

- ADMIN_PASSWORD: Password for the initial administrator account. Must be at least 8 characters.

- SESSION_SECRET: Secret used to sign session cookies.

- PORT: The port number used by the application. Defaults to 3000 if not specified.

Both ADMIN_EMAIL and ADMIN_PASSWORD must be provided for the initial admin account to be created.

If SESSION_SECRET is not provided, the application generates a temporary secret at startup. Existing signed cookies will become invalid after restarting the server.

Do not commit your `.env` to GitHub.

## Database Setup and Seeding

This project uses MongoDB with Mongoose for database storage.

### Start MongoDB

The project uses the MongoDB service provided by the Cargo development environment.

Start MongoDB using:

```bash
dc-up mongo
```

### Initial Admin Account

The application automatically creates an administrator account when the server starts.

The initial admin account is configured using:

- `ADMIN_EMAIL`
- `ADMIN_PASSWORD`

During startup, the application checks whether an account with the configured email already exists. If it does not exist, a new account is created with the `admin` role. The password is hashed using bcrypt before being stored.

If the account already exists, the application does not create a duplicate account.

### Menu Item Data

There is no separate menu item seed script. Menu items are stored in MongoDB and can be created through the application after logging in.

New users who register through the signup page automatically receive the `member` role.

## Start the application

```bash
npm start
```

Open `http://localhost:3000` in your browser. (change the port accordingly if you changed it in '.env')

Useful pages and endpoints:
| Path | Description |
| --- | --- |
| `/` | Home page |
| `/halls` | Dining hall information |
| `/menu` | Menu page |
| `/signup` | Create a member account |
| `/login` | Log in |
| `/logout` | Log out (POST route) |
| `/me` | Return the signed-in user's public account information |
| `/health` | Health check; returns HTTP 200 when the server is running |
| `/menu-items` | Menu-item API/HTMX endpoint |

## Run tests

```bash
npm test
```

The test suite uses Jest to test the application's services, controllers, authentication, sessions, and middleware.

Tests use mocked repositories, so a running MongoDB database is not required.

Main test files:

- `tests/authService.test.js`: Signup, login, password hashing, and admin account creation.
- `tests/authController.test.js`: Authentication controller behavior.
- `tests/attachUser.test.js`: Session authentication middleware.
- `tests/sessions.test.js`: Session creation, retrieval, and deletion.
- `tests/menuItemService.test.js`: Menu item validation and authorization rules.
- `tests/menuItemController.test.js`: Menu item controller behavior.
- `tests/menuItemViews.test.js`: HTMX response views.
- `tests/errorHandler.test.js`: Error handling for JSON and HTMX requests.

## System Diagram

![System Diagram Image](./systemDiagrams/sprint4-fixed.png)

## Project Structure

```text
.
├── config/          # MongoDB connection
├── controllers/     # Authentication and menu-item request handlers
├── dtos/            # Data transfer objects and dining hall definitions
├── middleware/      # Session attachment, login guard, and error handling
├── models/          # Mongoose User and MenuItem schemas
├── public/          # Static assets and browser-side scripts
├── repositories/    # MongoDB data access
├── routes/          # Authentication and menu-item routes
├── services/        # Authentication, validation, and authorization rules
├── systemDiagrams/  # System architecture diagrams
├── tests/           # Jest unit tests
├── views/           # EJS pages and HTMX partials
├── sessions.js      # In-memory session store
├── server.js        # Express application and startup
└── package.json
```

## Project documentation

- [Course sprint history and design decisions](./docs/course-sprint-history.md)
- [AI Disclosures](./ai-disclosure)
