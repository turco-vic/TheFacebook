# [ thefacebook ]

Clone do thefacebook original (lançado em 4 de fevereiro de 2004), feito para estudar **Java 21** e **Spring Boot** na prática.

> ⚠️ Projeto de estudo, sem nenhuma ligação com a Meta. Todos os dados são fictícios.

## Sobre

A ideia é recriar o thefacebook de 2004 com foco no back-end: entidades, regras de negócio, segurança e banco de dados. O visual imita o layout original, mas o foco é o Java.

## Stack

| Peça | Tecnologia |
| --- | --- |
| Linguagem | Java 21 |
| Framework | Spring Boot 4 |
| Build | Maven |
| Telas | Thymeleaf + CSS puro |
| Banco | H2 (em arquivo) |
| Persistência | Spring Data JPA |
| Login | Spring Security + BCrypt |
| Formulários | Bean Validation |

## Como rodar

Pré-requisito: Java 21 instalado.

```bash
git clone https://github.com/turco-vic/TheFacebook.git
cd TheFacebook
./mvnw spring-boot:run
```

No Windows, use `mvnw.cmd spring-boot:run`. Depois abra http://localhost:8080.

## Funcionalidades

- [x] Layout base (Welcome, About, FAQ)
- [ ] Cadastro e login
- [ ] Perfil com foto
- [ ] Busca
- [ ] Amigos e amigos em comum
- [ ] Mensagens
- [ ] Poke
- [ ] Festas (My Parties)
- [ ] Privacidade

## Estrutura

```
src/main/java/com/turcovic/thefacebook/
├── config/       configurações (segurança etc.)
├── controller/   recebe as requisições
├── dto/          dados dos formulários
├── model/        entidades do banco
├── repository/   acesso ao banco
└── service/      regras de negócio
```

## Autor

**Enzo Turcovic** · [GitHub](https://github.com/turco-vic)
