# Fórum API · Kotlin + Spring Boot com testes automatizados

Projeto de estudo feito a partir do curso da Alura sobre testes em Kotlin e Spring Boot. É uma API REST de fórum (tópicos, cursos, respostas e usuários) que usei para praticar testes em várias camadas.

## O que tem aqui

- API REST em **Kotlin** com **Spring Boot**, Spring Data JPA e migrações com **Flyway**
- Autenticação com **Spring Security** e **JWT**, com perfis de acesso
- Tratamento de erros centralizado e mapeamento entre DTOs e entidades
- Profiles `dev` e `prod` e **Dockerfile**

## Testes

- Testes de unidade dos modelos e do serviço de tópicos
- Testes de controller com MockMvc
- Teste de integração do repositório

```bash
./mvnw test
```

## Rodar

```bash
./mvnw spring-boot:run
```
