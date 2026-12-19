# Spring Boot HTTP demo

A Java 21 Spring Boot app with a static homepage and a JSON greeting endpoint. No database is required.

## Run locally

Install JDK 21. The Maven Wrapper downloads the pinned Maven distribution on first use.

```bash
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`. Open [the homepage](http://localhost:8080/) or request the greeting directly:

```bash
curl http://localhost:8080/api/hello
```

## Run tests

```bash
./mvnw test
```

On Windows, use `mvnw.cmd test`. Tests cover the homepage and the greeting response.
