# OnlineOrder

OnlineOrder is the backend of a food-ordering web app, built with Spring Boot and PostgreSQL. It provides a REST API for browsing restaurants and menus, creating an account, and managing a cart. It can also serve its React frontend, [QuickBite](https://github.com/xiyanhou04-cloud/quickbite), from the same origin.

## Features

- List restaurants with their menus, or get the menu of one restaurant
- Sign up, sign in, and sign out, using session cookies and hashed passwords
- Add menu items to a cart, view the cart, and check out
- Cache restaurant and cart reads in memory for 60 seconds
- Create the database tables and load sample restaurants on startup

Checkout only empties the cart. Orders are not saved, and no payment is taken.

## Tech stack

- Java 21 and Spring Boot 4.1 (Web MVC, Security, Data JDBC, Cache)
- PostgreSQL 18, run with Docker Compose
- Caffeine for caching
- Gradle 9, through the included wrapper

## Getting started

### Prerequisites

- JDK 21, with `JAVA_HOME` pointing to it (Gradle 9 does not run on Java 16 or earlier)
- Docker, or your own PostgreSQL server with a database named `onlineorder`

The commands below are for Windows. On macOS or Linux, use `./gradlew` instead of `.\gradlew.bat`.

### 1. Start the database

```powershell
docker compose up -d
```

### 2. Start the server

```powershell
.\gradlew.bat bootRun
```

The server listens on http://localhost:8080. To check that it works, open http://localhost:8080/api/restaurants/menu, which returns three sample restaurants.

> [!WARNING]
> By default, the server **drops and recreates its tables on every start**, which deletes all accounts and carts. To keep your data, set the environment variable `INIT_DB=never` after the first run.

## Configuration

Settings are read from environment variables. The defaults match `docker-compose.yml`.

| Variable | Default | Description |
| --- | --- | --- |
| `DATABASE_URL` | `localhost` | Database host name only, not a full URL |
| `DATABASE_PORT` | `5432` | Database port |
| `DATABASE_USERNAME` | `postgres` | Database user |
| `DATABASE_PASSWORD` | `secret` | Database password |
| `INIT_DB` | `always` | `always` resets the database on every start; `never` leaves it unchanged |

The default password and the logging levels in `application.yaml` are meant for local development. Request logging is set to `TRACE`, which writes submitted passwords to the log in plain text, so lower it before deploying.

## API

| Method | Path | Sign-in required | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/restaurants/menu` | No | List all restaurants with their menus |
| `GET` | `/api/restaurant/{restaurantId}/menu` | No | Get one restaurant's menu |
| `POST` | `/api/signup` | No | Create an account; returns `201` |
| `POST` | `/api/login` | No | Sign in and receive a session cookie |
| `POST` | `/api/logout` | No | Sign out |
| `GET` | `/api/cart` | Yes | Get the current cart |
| `POST` | `/api/cart` | Yes | Add one unit of a menu item to the cart |
| `POST` | `/api/cart/checkout` | Yes | Empty the cart |

- JSON fields use snake_case, and null fields are left out of responses.
- `/api/login` takes form data, not JSON. The `username` is the email address used at signup, in lowercase.
- Requests that need sign-in return `401` without a valid session.
- Signing up with an email address that is already registered also returns `401`.

### Example

These commands use Bash syntax (Git Bash works on Windows). They create an account, sign in, add an item, and show the cart:

```bash
curl -X POST http://localhost:8080/api/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"ada@example.com","password":"demo-pass","first_name":"Ada","last_name":"Lovelace"}'

curl -c cookies.txt http://localhost:8080/api/login \
  -d "username=ada@example.com" -d "password=demo-pass"

curl -b cookies.txt http://localhost:8080/api/cart \
  -H "Content-Type: application/json" \
  -d '{"menu_id":1}'

curl -b cookies.txt http://localhost:8080/api/cart
```

## Serving the frontend

The frontend files are not stored in this repository, so a fresh clone serves only the API. To add them:

1. Clone [QuickBite](https://github.com/xiyanhou04-cloud/quickbite) next to this repository, in a folder named `quickbite`.
2. In that folder, run `npm install`, then `npm run build`.
3. Copy the contents of its `dist/` folder into `src/main/resources/public/` in this repository. Git ignores that folder.
4. Restart the server and open http://localhost:8080.

**Known limitation:** the server has no fallback route for client-side pages. Start from the home page: opening or refreshing a URL such as `/cart` or `/restaurants/1` does not load the app.

For frontend development, use QuickBite's own dev server, which forwards `/api` requests to this one.

## Building and testing

| Command | Description |
| --- | --- |
| `.\gradlew.bat bootJar` | Build `build/libs/OnlineOrder-0.0.1-SNAPSHOT.jar`, which runs with `java -jar` |
| `.\gradlew.bat test` | Run the tests |
| `.\gradlew.bat build` | Build the JAR and run the tests |

The only test checks that the application starts. It needs a running database, and it **resets that database** unless `INIT_DB=never` is set.

## Project structure

```text
src/main/java/com/laioffer/onlineorder/
├── controller/      REST endpoints
├── service/         Business logic, transactions, and caching
├── repository/      Spring Data JDBC repositories
├── entity/          Records that map to database tables
├── model/           Request and response bodies
├── hello/           Practice endpoint, not part of the app
├── AppConfig.java   Security rules and the /api path prefix
└── DevRunner.java   Sample calls that run at startup in the dev profile
src/main/resources/
├── application.yaml    Configuration
└── database-init.sql   Table definitions and sample data
```
