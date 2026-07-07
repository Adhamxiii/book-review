# Book Review

A Laravel application for managing books and their reviews. Users can browse books, read reviews, and filter books by title. The project includes Eloquent models, database migrations, factories, and seeders that populate the database with realistic sample data.

---

## Table of Contents

-   [About](#about)
-   [Features](#features)
-   [Installation](#installation)
-   [Database Schema](#database-schema)
-   [Models & Relationships](#models--relationships)
-   [API Endpoints](#api-endpoints)
-   [Contact Me](#contact-me)

---

## About

Book Review is a backend-focused Laravel project built around two core domain models: **Books** and **Reviews**. Each book can have many reviews with a text body and a star rating (1–5). The application ships with factories and a seeder that generate 100 books and hundreds of reviews for local development and testing.

The project is in early development. Models, migrations, and seed data are in place; HTTP controllers and REST API routes are not yet implemented.

---

## Features

-   **Book management** — Store books with a title and author.
-   **Review system** — Attach multiple reviews to each book with text and a 1–5 rating.
-   **Query scopes** — Filter books by title using the `title` scope on the `Book` model.
-   **Sample data** — Seed 100 books with 5–30 reviews each, grouped into good, average, and bad rating distributions.
-   **SQLite by default** — Zero-config local database using `database/database.sqlite`.

---

## Installation

1. **Clone the repository**

    ```bash
    git clone https://github.com/Adhamxiii/book-review
    cd book-review
    ```

2. **Install PHP dependencies**

    ```bash
    composer install
    ```

3. **Install Node dependencies**

    ```bash
    npm install
    ```

4. **Environment setup**

    ```bash
    cp .env.example .env
    php artisan key:generate
    ```

5. **Create the SQLite database file**

    ```bash
    touch database/database.sqlite
    ```

6. **Run migrations**

    ```bash
    php artisan migrate
    ```

7. **Seed the database** (optional)

    ```bash
    php artisan db:seed
    ```

8. **Start the development server**

    ```bash
    php artisan serve
    ```

    Or run the full dev stack (server, queue, logs, and Vite):

    ```bash
    composer dev
    ```

    The application will be available at `http://localhost:8000`.

---

## Database Schema

### Entity Relationship Diagram

```mermaid
erDiagram
    books ||--o{ reviews : "has many"
    users ||--o{ sessions : "has many"

    books {
        bigint id PK
        string title
        string author
        timestamp created_at
        timestamp updated_at
    }

    reviews {
        bigint id PK
        bigint book_id FK
        text review
        tinyint rating
        timestamp created_at
        timestamp updated_at
    }

    users {
        bigint id PK
        string name
        string email UK
        timestamp email_verified_at
        string password
        string remember_token
        timestamp created_at
        timestamp updated_at
    }
```

### Tables

#### `books`

| Column       | Type      | Constraints        | Description             |
| ------------ | --------- | ------------------ | ----------------------- |
| `id`         | bigint    | PK, auto-increment | Primary key             |
| `title`      | varchar   | NOT NULL           | Book title              |
| `author`     | varchar   | NOT NULL           | Book author name        |
| `created_at` | timestamp | nullable           | Record creation time    |
| `updated_at` | timestamp | nullable           | Record last update time |

#### `reviews`

| Column       | Type      | Constraints                        | Description             |
| ------------ | --------- | ---------------------------------- | ----------------------- |
| `id`         | bigint    | PK, auto-increment                 | Primary key             |
| `book_id`    | bigint    | FK → `books.id`, ON DELETE CASCADE | Parent book             |
| `review`     | text      | NOT NULL                           | Review body text        |
| `rating`     | tinyint   | NOT NULL                           | Star rating (1–5)       |
| `created_at` | timestamp | nullable                           | Record creation time    |
| `updated_at` | timestamp | nullable                           | Record last update time |

#### `users`

Standard Laravel authentication table (included for future auth features).

| Column              | Type      | Constraints      |
| ------------------- | --------- | ---------------- |
| `id`                | bigint    | PK               |
| `name`              | varchar   | NOT NULL         |
| `email`             | varchar   | UNIQUE, NOT NULL |
| `email_verified_at` | timestamp | nullable         |
| `password`          | varchar   | NOT NULL         |
| `remember_token`    | varchar   | nullable         |
| `created_at`        | timestamp | nullable         |
| `updated_at`        | timestamp | nullable         |

#### Framework tables

Laravel also creates these supporting tables via default migrations:

-   `cache`, `cache_locks` — database cache storage
-   `jobs`, `job_batches`, `failed_jobs` — queue processing
-   `password_reset_tokens` — password reset flow
-   `sessions` — session storage

---

## Models & Relationships

### `Book` (`app/Models/Book.php`)

| Relationship / Scope | Type        | Description                                |
| -------------------- | ----------- | ------------------------------------------ |
| `reviews()`          | hasMany     | All reviews for this book                  |
| `scopeTitle()`       | query scope | Filter books where title contains a string |

### `Review` (`app/Models/Review.php`)

| Attribute | Fillable             |
| --------- | -------------------- |
| `review`  | Review text body     |
| `rating`  | Integer rating (1–5) |

| Relationship | Type      | Description        |
| ------------ | --------- | ------------------ |
| `book()`     | belongsTo | Parent book record |

### `User` (`app/Models/User.php`)

Standard Laravel authenticatable user model. Not yet connected to books or reviews.

---

## API Endpoints

> **Note:** REST API routes are not yet implemented. The table below documents the routes that currently exist and the endpoints planned for a typical book-review API.

### Current Routes

| Method | URI   | Name | Description                                      |
| ------ | ----- | ---- | ------------------------------------------------ |
| GET    | `/`   | —    | Placeholder route (currently dumps empty string) |
| GET    | `/up` | —    | Laravel health check endpoint                    |

### Planned REST API (not yet implemented)

These endpoints represent the intended API surface based on the existing models:

#### Books

| Method | URI               | Description                            |
| ------ | ----------------- | -------------------------------------- |
| GET    | `/api/books`      | List all books (with optional filters) |
| GET    | `/api/books/{id}` | Get a single book with its reviews     |
| POST   | `/api/books`      | Create a new book                      |
| PUT    | `/api/books/{id}` | Update a book                          |
| DELETE | `/api/books/{id}` | Delete a book and its reviews          |

**Query parameters (planned for `GET /api/books`):**

| Parameter | Type   | Description                               |
| --------- | ------ | ----------------------------------------- |
| `title`   | string | Filter by title (uses `Book::scopeTitle`) |

#### Reviews

| Method | URI                       | Description                |
| ------ | ------------------------- | -------------------------- |
| GET    | `/api/books/{id}/reviews` | List reviews for a book    |
| POST   | `/api/books/{id}/reviews` | Create a review for a book |
| GET    | `/api/reviews/{id}`       | Get a single review        |
| PUT    | `/api/reviews/{id}`       | Update a review            |
| DELETE | `/api/reviews/{id}`       | Delete a review            |

**Example request body (planned for `POST /api/books/{id}/reviews`):**

```json
{
    "review": "A compelling read from start to finish.",
    "rating": 5
}
```

---

## Contact Me

**Adham Nasser**

-   **Email:** [adhamxiii22@gmail.com](mailto:adhamxiii22@gmail.com)
-   **GitHub:** [Adhamxiii](https://github.com/Adhamxiii)
-   **LinkedIn:** [adhamnasser](https://linkedin.com/in/adhamnasser)

If you have questions, suggestions, or want to collaborate, feel free to reach out.
