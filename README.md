# Book-Library-
A simple, Dockerized RESTful API for managing a library of books, written in Go.   This project is intended as a practical introduction to building clean APIs, handling CRUD operations, and deploying Go apps with Docker.

## Features

- **CRUD operations** for books: Create, Read, Update, Delete
- **RESTful API design**
- Built with idiomatic Go and [gorilla/mux](https://github.com/gorilla/mux)
- Easily deployable with Docker or Docker Compose
- In-memory storage for simplicity (can connect to PostgreSQL or any DB later)

---

## 🚀 Quick Start with Docker

Run the app immediately:
`docker build -t book-library-api .
docker run -p 8080:8080 book-library-api`

API will be live at: [**http://localhost:8080**](http://localhost:8080)

---

## 🚀 Quick Start with Docker Compose (with PostgreSQL)

This setup runs the API with a **PostgreSQL database**.  
Even if your current code uses in-memory storage, this setup prepares you for adding DB support later.

1. Create a `docker-compose.yml` file:
```
version: "3.8"
services:
app:
build: .
ports:
- "8080:8080"
depends_on:
- db
environment:
- DB_HOST=db
- DB_PORT=5432
- DB_USER=postgres
- DB_PASSWORD=postgres
- DB_NAME=bookdb

db:
image: postgres:15
restart: always
environment:
POSTGRES_USER: postgres
POSTGRES_PASSWORD: postgres
POSTGRES_DB: bookdb
ports:
- "5432:5432"
volumes:
- postgres_data:/var/lib/postgresql/data

volumes:
postgres_data:
```
2. Start the stack:
`docker-compose up --build`

3. API will be live at: [**http://localhost:8080**](http://localhost:8080)  
   PostgreSQL will be running at `localhost:5432` with user `postgres` and password `postgres`.

---

## API Endpoints

| Method | Endpoint            | Description            |
|--------|---------------------|------------------------|
| GET    | `/books`            | Get all books          |
| GET    | `/books/{id}`       | Get a book by ID       |
| POST   | `/books`            | Add a new book         |
| PUT    | `/books/{id}`       | Update a book by ID    |
| DELETE | `/books/{id}`       | Delete a book by ID    |

### Example Request: Create a Book
`curl -X POST -H "Content-Type: application/json"
-d '{"title":"Test Book", "author":"Jane Doe", "year":2023, "genre":"Fiction"}'
http://localhost:8080/books`

### Example Response

```
{
"id": "1",
"title": "Test Book",
"author": "Jane Doe",
"year": 2023,
"genre": "Fiction"
}
```

---

## Project Structure

```
book-library-api/
├── main.go
├── models/
│ └── book.go
├── handlers/
│ └── book_handlers.go
├── Dockerfile
├── docker-compose.yml
├── go.mod
└── README.md
```

## Customization

- Replace in-memory storage with PostgreSQL integration using the env vars set in `docker-compose.yml`.
- Add authentication, filtering, pagination, or advanced query features.
- For production: use migrations (e.g. `golang-migrate`) to manage DB schema.

## License

MIT License.  
See [LICENSE](LICENSE) for more information.


