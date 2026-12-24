# Spring Boot Security

[English](README.md) | Português

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?logo=springsecurity&logoColor=white)

Projeto de estudo dos fundamentos do Spring Security: uma rota pública que qualquer um acessa e uma rota privada que exige autenticação, protegidas por um `SecurityFilterChain` com HTTP Basic e form login.

## Como funciona

- `GET /public` é aberta para todos
- `GET /private` exige autenticação
- A configuração de segurança usa o estilo moderno com bean `SecurityFilterChain`, `authorizeHttpRequests`, HTTP Basic e form login
- Nenhum usuário customizado é definido, então o Spring Security gera um usuário padrão com a senha exibida no console ao subir

## Tecnologias

| Tecnologia | O que faz aqui |
|---|---|
| Spring Boot 3.5 e Java 17 | A aplicação |
| Spring Security | Autenticação e autorização de rotas |
| Lombok | Menos código repetitivo |

## Como rodar

```bash
./mvnw spring-boot:run
```

Depois abra `http://localhost:8080/public` sem login, e `http://localhost:8080/private` com o usuário gerado e a senha do console.

## Autor

**Higor Amaral Hungria**, desenvolvedor backend com foco em Java e Spring Boot, também trabalhando com TypeScript e Node.js.

- GitHub: [github.com/Higur1](https://github.com/Higur1)
- LinkedIn: [linkedin.com/in/higorhungria](https://www.linkedin.com/in/higorhungria)
