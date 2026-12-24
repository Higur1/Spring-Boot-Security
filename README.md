# Spring Boot Security

English | [Português](README.pt-BR.md)

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?logo=springsecurity&logoColor=white)

Study project on Spring Security basics: a public route anyone can access and a private route that requires authentication, protected by a `SecurityFilterChain` with HTTP Basic and form login.

## How it works

- `GET /public` is open to everyone
- `GET /private` requires authentication
- The security configuration uses the modern `SecurityFilterChain` bean style, with `authorizeHttpRequests`, HTTP Basic and form login
- No custom user is defined, so Spring Security generates a default user with a password printed in the console at startup

## Tech stack

| Technology | What it does here |
|---|---|
| Spring Boot 3.5 and Java 17 | The application |
| Spring Security | Authentication and route authorization |
| Lombok | Less boilerplate |

## How to run

```bash
./mvnw spring-boot:run
```

Then open `http://localhost:8080/public` without login, and `http://localhost:8080/private` with the generated user and the password from the console.

## Author

**Higor Amaral Hungria**, backend developer focused on Java and Spring Boot, also working with TypeScript and Node.js.

- GitHub: [github.com/Higur1](https://github.com/Higur1)
- LinkedIn: [linkedin.com/in/higorhungria](https://www.linkedin.com/in/higorhungria)
