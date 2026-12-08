# Spring Boot Microservices Demo

[![Java CI with Maven](https://github.com/hendisantika/spring-boot-microservice/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/spring-boot-microservice/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F?logo=springboot)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2026.0.0-6DB33F?logo=spring)

Sample microservices architecture built with Spring Boot & Spring Cloud: service discovery (Eureka),
an API gateway (Spring Cloud Gateway) and OAuth2 security (Spring Authorization Server + JWT resource server).

## Tech Stack

| Component            | Version / Library                                     |
|----------------------|-------------------------------------------------------|
| Java                 | 25                                                    |
| Spring Boot          | 4.2.0                                                 |
| Spring Cloud         | 2026.0.0                                              |
| Service discovery    | Spring Cloud Netflix Eureka                           |
| API gateway          | Spring Cloud Gateway (WebFlux)                        |
| Authorization server | Spring Authorization Server (`client_credentials`)    |
| Resource server      | Spring Security OAuth2 Resource Server (JWT)          |
| Build                | Maven 3.9+                                            |

## Modules

| Module      | Application name   | Default port | Description                                             |
|-------------|--------------------|--------------|---------------------------------------------------------|
| `discovery` | `discovery-server` | `8761`       | Eureka server (service registry + dashboard)            |
| `auth`      | `auth-server`      | `9999`       | OAuth2 authorization server, issues JWT access tokens   |
| `account`   | `account-service`  | `8080`       | Sample REST API protected as a JWT resource server      |
| `gateway`   | `gateway-server`   | `8765`       | API gateway routing `/uaa/**` and `/account/**`         |

```
                 ┌──────────────────────┐
                 │ discovery (Eureka)   │ :8761
                 └──────────▲───────────┘
                            │ register / lookup
 client ──► gateway :8765 ──┼──► /uaa/**     ──► auth-server     :9999
                            └──► /account/** ──► account-service :8080
```

Every port can be overridden with the `PORT` environment variable.

## Prerequisites

- JDK 25
- Maven 3.9+

## Build & Test

```bash
git clone https://github.com/hendisantika/spring-boot-microservice.git
cd spring-boot-microservice
mvn clean verify
```

## Run

Start the services in this order (each one in its own terminal):

```bash
cd discovery && mvn spring-boot:run
cd auth      && mvn spring-boot:run
cd account   && mvn spring-boot:run
cd gateway   && mvn spring-boot:run
```

Or run the packaged jars:

```bash
java -jar discovery/target/discovery-0.0.1-SNAPSHOT.jar
java -jar auth/target/auth-0.0.1-SNAPSHOT.jar
java -jar account/target/account-0.0.1-SNAPSHOT.jar
java -jar gateway/target/gateway-0.0.1-SNAPSHOT.jar
```

Open the Eureka dashboard at http://localhost:8761 to see the registered services.

## Try It

1. Request an access token (client `acme` / secret `secret`) through the gateway:

   ```bash
   TOKEN=$(curl -s -u acme:secret \
     -d grant_type=client_credentials -d scope=read \
     http://localhost:8765/uaa/oauth2/token | jq -r .access_token)
   ```

2. Call the protected account service through the gateway:

   ```bash
   curl -H "Authorization: Bearer $TOKEN" http://localhost:8765/account/
   ```

   ```json
   {"id":1,"customerId":1,"number":"123456789","amount":1234}
   ```

   Without a token the request is rejected with `401 Unauthorized`.

3. Inspect the authenticated principal:

   ```bash
   curl -H "Authorization: Bearer $TOKEN" http://localhost:8765/uaa/user
   ```

Useful auth server endpoints: `/.well-known/openid-configuration`, `/oauth2/jwks`, `/oauth2/token`.

## CI & Dependency Updates

- **GitHub Actions** — [`.github/workflows/maven.yml`](.github/workflows/maven.yml) builds and tests all modules on
  Temurin JDK 25 for every push and pull request to `master`.
- **Dependabot** — [`.github/dependabot.yml`](.github/dependabot.yml) checks Maven dependencies (root and every module)
  and GitHub Actions weekly, grouping Spring Boot, Spring Cloud, Maven plugins and other updates into separate PRs.

## Author

**Hendi Santika**

- Email: hendisantika@gmail.com
- Telegram: [@hendisantika34](https://t.me/hendisantika34)
- Link: [s.id/hendisantika](https://s.id/hendisantika)
