# market-app

REST API for a small supermarket: products, categories, purchases and customers. Spring Boot 3.4, Java 21, PostgreSQL, JWT authentication.

## Features

- JWT login (`POST /auth/login`), BCrypt password check, all other routes require a Bearer token
- Products: list, get by id, filter by category, create, delete
- Purchases: list, list by customer, save a purchase with its items
- Layered design: web (controllers) → domain (services, DTOs) → persistence (entities, MapStruct mappers, Spring Data repositories)
- OpenAPI / Swagger UI through springdoc
- GitHub Actions CI with a PostgreSQL service

## Endpoints

Base path: `/market-3b/ap1` (port `8091`).

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/auth/login` | no | Returns a JWT for valid credentials |
| GET | `/products/all` | yes | All products |
| GET | `/products/{id}` | yes | One product |
| GET | `/products/category/{id}` | yes | Products of a category |
| POST | `/products` | yes | Create a product |
| DELETE | `/products/{id}` | yes | Delete a product |
| GET | `/purchases/all` | yes | All purchases |
| GET | `/purchases/client/{idClient}` | yes | Purchases of one customer |
| POST | `/purchases/save` | yes | Save a purchase |

Interactive docs: `http://localhost:8091/market-3b/ap1/swagger.html`

## Run locally

Requirements: JDK 21 and a PostgreSQL database.

```bash
export DB_URL=jdbc:postgresql://localhost:5432/prueba
export DB_USER=postgres
export DB_PASSWORD=your-password
export JWT_SECRET=a-long-random-string-of-32-or-more-characters
./gradlew bootRun
```

Without `JWT_SECRET` a development-only default is used. Always set your own outside local development.

## Test

```bash
./gradlew test
```

The context test needs a reachable PostgreSQL. CI starts one automatically.

## Notes

Tokens expire after 3 minutes. The database schema is not included in the repository.