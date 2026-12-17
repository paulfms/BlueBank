# BlueBank

[English](./README.md) · **Português**

## Sobre

API bancária em equipe para usuários, contas e transações. Este fork preserva o projeto da ZenCoderz, de Dídimo Yokoyama, Bengt Karlsson, Paul Anderson e Nathan Oliveira.

## Exemplo de uso

Consulte o documento OpenAPI para ver os corpos das requisições e os requisitos de autenticação.

```sh
curl -fsS http://localhost:8080/api/v3/api-docs
```

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`src/main/java/com/zencoderz/bluebank`](./src/main/java/com/zencoderz/bluebank) | Controllers Spring MVC recebem DTOs, serviços aplicam regras de contas e transações, e repositórios persistem as entidades no PostgreSQL. |
| [`src/main/java/com/zencoderz/bluebank/auth`](./src/main/java/com/zencoderz/bluebank/auth) | Filtros do Spring Security tratam login e tokens de acesso. A aplicação expõe as rotas sob /api. |

```mermaid
flowchart LR
  Client --> Security[Spring Security] --> MVC[REST controllers] --> Services --> JPA --> PostgreSQL
```

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/BlueBank/blob/3e850ec62eb0a3ae897ec56bf67a22da8b2ae198/README.md)

## Como testar localmente

Use JDK 11 e um banco PostgreSQL exclusivo e descartável. O perfil dev usa create-drop do Hibernate, que recria o esquema. Defina no terminal a URL e as credenciais dessa base e inicie a API.

```sh
export ACTIVE_PROFILE=dev
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/bluebank_dev
export SPRING_DATASOURCE_USERNAME=bluebank_dev
# Set SPRING_DATASOURCE_PASSWORD in your shell.
sh ./mvnw spring-boot:run
```
