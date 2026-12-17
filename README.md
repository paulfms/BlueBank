# BlueBank

**English** · [Português](./README.pt-BR.md)

## About

A team-built banking API manages users, accounts, and transactions. This fork preserves the ZenCoderz project by Dídimo Yokoyama, Bengt Karlsson, Paul Anderson, and Nathan Oliveira.

## Usage example

Inspect the OpenAPI document for request bodies and authentication requirements.

```sh
curl -fsS http://localhost:8080/api/v3/api-docs
```

## Technologies and structure

| Location | Responsibility |
| --- | --- |
| [`src/main/java/com/zencoderz/bluebank`](./src/main/java/com/zencoderz/bluebank) | Spring MVC controllers accept DTOs, services apply account and transaction rules, and repositories persist entities in PostgreSQL. |
| [`src/main/java/com/zencoderz/bluebank/auth`](./src/main/java/com/zencoderz/bluebank/auth) | Spring Security filters handle login and bearer tokens. The application mounts its routes under /api. |

```mermaid
flowchart LR
  Client --> Security[Spring Security] --> MVC[REST controllers] --> Services --> JPA --> PostgreSQL
```

[Original project notes and acknowledgments](https://github.com/paulfms/BlueBank/blob/3e850ec62eb0a3ae897ec56bf67a22da8b2ae198/README.md)

## How to test locally

Use JDK 11 and a dedicated, disposable PostgreSQL database. The dev profile uses Hibernate create-drop, which recreates the schema. Set the database URL and credentials for that database in your shell, then start the API.

```sh
export ACTIVE_PROFILE=dev
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/bluebank_dev
export SPRING_DATASOURCE_USERNAME=bluebank_dev
# Set SPRING_DATASOURCE_PASSWORD in your shell.
sh ./mvnw spring-boot:run
```
