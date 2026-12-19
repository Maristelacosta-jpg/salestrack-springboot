# SalesTrack | Product Management REST API

**English | Português**

## English

### About the Project

SalesTrack is a backend application developed with Java, Spring Boot, and PostgreSQL to manage products through RESTful APIs.

The project demonstrates backend development, database integration, CRUD operations, and input validation.

### Technologies

- Java
- Spring Boot
- Spring Data JPA / Hibernate
- PostgreSQL
- Maven
- Git and GitHub
- Jakarta Bean Validation

### Features

- Create new products
- List all products
- Retrieve products by ID
- Update product information
- Delete products
- Validate required fields and positive prices
- Persist data in PostgreSQL

### REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/produtos` | List all products |
| GET | `/produtos/{id}` | Find product by ID |
| POST | `/produtos` | Create a product |
| PUT | `/produtos/{id}` | Update a product |
| DELETE | `/produtos/{id}` | Delete a product |

### Example Request

```json
{
  "nome": "Notebook",
  "preco": 3200.00
}
```

### Running Locally

1. Install Java 21 or a compatible newer JDK, Maven, and PostgreSQL.
2. Create a PostgreSQL database named `salestrack_db`.
3. Configure the database connection in `application.properties`.
4. Set the `DB_PASSWORD` environment variable locally.
5. Run:

```bash
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

6. Access `http://localhost:8080/produtos`.

---

## Português

### Sobre o Projeto

O SalesTrack é uma aplicação backend desenvolvida com Java, Spring Boot e PostgreSQL para gerenciamento de produtos por meio de APIs REST.

O projeto demonstra desenvolvimento backend, integração com banco de dados, operações CRUD e validação de informações.

### Tecnologias Utilizadas

- Java
- Spring Boot
- Spring Data JPA / Hibernate
- PostgreSQL
- Maven
- Git e GitHub
- Jakarta Bean Validation

### Funcionalidades

- Cadastrar produtos
- Listar produtos
- Consultar produtos por ID
- Atualizar informações
- Excluir produtos
- Validar campos obrigatórios e preços positivos
- Armazenar dados no PostgreSQL

### Arquitetura Atual

- **ProdutoController:** recebe requisições HTTP e disponibiliza os endpoints REST.
- **Produto:** representa a entidade persistida no banco.
- **ProdutoRepository:** realiza operações de persistência com Spring Data JPA.
- **PostgreSQL:** armazena os produtos cadastrados.

### Próximas Melhorias

- Implementar camada Service
- Adicionar testes automatizados para os endpoints
- Melhorar o tratamento de erros
- Implementar autenticação e autorização
- Desenvolver frontend Angular
- Configurar Docker e CI/CD

### Desenvolvedora

**Maristela Aparecida Costa**

Bacharel em Sistemas de Informação, com MBAs em andamento em Business Intelligence, Big Data e Analytics e Cibersegurança e Proteção de Dados.

GitHub: https://github.com/Maristelacosta-jpg
