# API Rest

Uma API Rest robusta simulando funcionalidades de um ecossistema bancário simples. O projeto foi desenvolvido utilizando **Spring Boot**, aplicando as práticas de desenvolvimento de software, como arquitetura em camadas, validações de regras de negócio, tratamento global de exceções e documentação automatizada com OpenAPI (Swagger).

---

## 🛠️ Tecnologias e Ferramentas

* **Linguagem:** Java 17+
* **Framework Core:** Spring Boot 3.x
* **Persistência de Dados:** Spring Data JPA / Hibernate
* **Bancos de Dados:** 
  * H2 Database *(Ambiente de Desenvolvimento)*
  * PostgreSQL *(Ambiente de Produção)*
* **Documentação:** Springdoc OpenAPI (Swagger)

---

## 🏗️ Arquitetura e Modelo de Dados

O projeto utiliza uma arquitetura  dividida em camadas (`Controller`, `Service`, `Repository` e `Model`), garantindo a separação de responsabilidades.

### Diagrama de Classes (Domínio da API)

```mermaid
classDiagram
  class User {
    -String name
    -Account account
    -Feature[] features
    -Card card
    -News[] news
  }

  class Account {
    -String number
    -String agency
    -Number balance
    -Number limit
  }

  class Feature {
    -String icon
    -String description
  }

  class Card {
    -String number
    -Number limit
  }

  class News {
    -String icon
    -String description
  }

  User "1" *-- "1" Account
  User "1" *-- "N" Feature
  User "1" *-- "1" Card
  User "1" *-- "N" News
```
---

## 🛣️ Endpoints da API

A API expõe as seguintes rotas sob o recurso `/users`:

| Método | Endpoint | Descrição | Status Sucesso |
| :--- | :--- | :--- | :--- |
| **GET** | `/users/{id}` | Busca um usuário pelo seu ID único. | `200 OK` |
| **POST** | `/users/{id}` | Cadastra um novo usuário no sistema. | `201 Created` |

---

## 🛡️ Tratamento de Erros (Global Exception Handler)

A API possui um mecanismo centralizado (`@RestControllerAdvice`) para capturar exceções específicas e retornar respostas HTTP sem expor detalhes sensíveis do sistema:

* **`422 Unprocessable Entity`**: Retornado quando há violação de regras de negócio (ex: tentar cadastrar um número de conta que já existe).
* **`404 Not Found`**: Retornado através de um `NoSuchElementException` quando um recurso solicitado via ID não é localizado.
* **`500 Internal Server Error`**: Retornado para falhas genéricas ou inesperadas do servidor (`Throwable`), gerando um log seguro para análise técnica.

---

## ⚙️ Configuração de Ambientes (Profiles)

O projeto está configurado para trabalhar dinamicamente em ambientes distintos através de arquivos YAML dedicados:

### 🟢 Desenvolvimento (`application-dev.yml`)
* Banco de dados em memória **H2**.
* Criação e recriação automática das tabelas a cada inicialização (`ddl-auto: create`).
* Console do H2 habilitado no caminho: `http://localhost:8080/h2-console`.

### 🔵 Produção (`application-prd.yml`)
* Banco de dados relacional **PostgreSQL**.
* Variáveis de ambiente injetadas de forma segura para credenciais de acesso (`${PGHOST}`, `${PGUSER}`, etc.).
* Apenas valida a estrutura do banco de dados existente, impedindo alterações acidentais em produção (`ddl-auto: validate`).

---

## 🚀 Como Executar o Projeto

1. Certifique-se de ter o **Java 17** e o **Maven** ou **Gradle** instalados.
2. Clone o repositório para sua máquina local:
    ```bash
    git clone https://github.com/VitorBarateli/API-Rest.git
    ```
3. Acesse o diretório do projeto:
   ```bash
   cd nome-do-repositorio
   ```
4. Execute a aplicação utilizando:
   ```bash
   Application-DEV para usar o banco de dados H2
   Application-PRD para usar o banco de dados PostgreSQL
   ```
5. Acesse a documentação do Swagger para testar as requisições interativamente:
   ```bash
   http://localhost:8080/swagger-ui.html
   ```
