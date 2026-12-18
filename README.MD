# Security Password — Validação de Senha Segura

Resolução do desafio "Senha Segura" do repositório [Backend Brasil](https://github.com/backend-br/desafios): uma API REST em Java com Spring Boot que valida a força de uma senha e retorna a lista de critérios não atendidos.

## Tecnologias

- Java 21
- Spring Boot 3.5.7
- Spring Web
- Maven (com Maven Wrapper)

Não há banco de dados neste projeto.

## Pré-requisitos

- JDK 21

## Como rodar

```bash
git clone https://github.com/CezinhaDev/security-password.git
cd security-password
./mvnw spring-boot:run
```

A API sobe, por padrão, em `http://localhost:8080`.

## Endpoint

| Método | Endpoint | Descrição |
| --- | --- | --- |
| POST | `/` | Valida a senha enviada no corpo da requisição |

Requisição:

```bash
curl -X POST http://localhost:8080/ \
  -H "Content-Type: application/json" \
  -d '{"password": "Exemplo@123"}'
```

Respostas:

- **`204 No Content`** — senha válida, nenhum critério falhou.
- **`400 Bad Request`** — corpo com a lista de mensagens dos critérios não atendidos, por exemplo:

```json
[
  "A senha deve possuir pelo menos 08 caracteres.",
  "A senha deve possuir pelo menos uma letra maiúscula."
]
```

## Regras implementadas

Conforme o `PasswordService`, a senha deve:

- possuir pelo menos **8 caracteres**;
- conter ao menos **1 letra maiúscula**;
- conter ao menos **1 letra minúscula**;
- conter ao menos **1 dígito numérico**;
- conter ao menos **1 caractere especial** (qualquer caractere que não seja letra, número ou `_`, via regex `\W`).

> Observação: o enunciado original do desafio pede mínimo de 9 caracteres, ausência de espaços em branco e ausência de caracteres repetidos. Essas três regras ainda **não** estão implementadas no código atual (o mínimo implementado é 8).
