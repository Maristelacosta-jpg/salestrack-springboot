# SalesTrack | Product Management Dashboard

**Java • Spring Boot • PostgreSQL • JavaScript • Chart.js**

A full-stack learning project featuring a REST API, PostgreSQL persistence and an interactive product management dashboard.

*Um link potencialmente inseguro foi removido* | *Um link potencialmente inseguro foi removido*

---

## Português

### Sobre o projeto

O **SalesTrack** é uma aplicação web para gerenciamento e visualização de produtos, desenvolvida para demonstrar conhecimentos práticos em desenvolvimento backend, integração com banco de dados e visualização de informações.

A aplicação utiliza Java e Spring Boot para disponibilizar APIs REST, PostgreSQL para persistência dos dados e HTML, CSS, JavaScript e Chart.js para apresentar um dashboard interativo.

### Funcionalidades implementadas

- Cadastro de produtos com nome e preço.
- Listagem e consulta de produtos por ID.
- Atualização e exclusão por meio da API REST.
- Dashboard com gráfico de preços.
- Pesquisa de produtos pelo nome.
- Indicadores de quantidade, preço médio e maior preço.
- Atualização dos indicadores após o cadastro.
- Integração entre frontend, backend e PostgreSQL.

### Tecnologias

| Camada | Tecnologias |
|---|---|
| Backend | Java, Spring Boot |
| Persistência | PostgreSQL, Spring Data JPA, Hibernate |
| Frontend | HTML5, CSS3, JavaScript |
| Visualização | Chart.js |
| Build | Maven |
| Versionamento | Git, GitHub |

### Arquitetura

O frontend consome a API REST por requisições HTTP e recebe os produtos em JSON.

**Fluxo:** Dashboard → ProdutoController → ProdutoRepository → PostgreSQL

A entidade `Produto` representa os dados armazenados no banco. O Spring Data JPA gerencia as operações de persistência.

### Endpoints da API

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/produtos` | Listar produtos |
| GET | `/produtos/{id}` | Consultar produto |
| POST | `/produtos` | Cadastrar produto |
| PUT | `/produtos/{id}` | Atualizar produto |
| DELETE | `/produtos/{id}` | Excluir produto |

Exemplo de cadastro:

```json
{
  "nome": "Notebook",
  "preco": 3200.00
}
```

### Como executar localmente

**Pré-requisitos:** JDK compatível com Java 21, PostgreSQL e Maven Wrapper incluído no projeto.

1. Clone o repositório:

```bash
git clone https://github.com/Maristelacosta-jpg/salestrack-springboot.git
cd salestrack-springboot
```

2. Crie o banco de dados PostgreSQL:

```sql
CREATE DATABASE salestrack_db;
```

3. Configure `src/main/resources/application.properties` com a URL, usuário e variável de ambiente da senha do banco.

4. No PowerShell, configure a senha localmente:

```powershell
$env:DB_PASSWORD = "SUA_SENHA_LOCAL"
```

5. Inicie a aplicação:

```powershell
.\mvnw.cmd spring-boot:run
```

6. Acesse:

- API: `http://localhost:8080/produtos`
- Dashboard: `http://localhost:8080/grafico.html`

O gráfico utiliza Chart.js por CDN e requer acesso à internet para carregar a biblioteca.

### Próximas melhorias

- [ ] Implementar camada Service.
- [ ] Adicionar testes automatizados.
- [ ] Criar edição e exclusão diretamente no dashboard.
- [ ] Implementar autenticação e autorização.
- [ ] Containerizar a aplicação com Docker.
- [ ] Desenvolver uma interface Angular.
- [ ] Configurar CI/CD.

---

## English

### About

**SalesTrack** is a product management web application designed to demonstrate practical backend development, relational database integration and interactive data visualization.

It combines a Java and Spring Boot REST API, PostgreSQL persistence and a dashboard built with HTML, CSS, JavaScript and Chart.js.

### Implemented features

- Product creation, retrieval, update and deletion through REST endpoints.
- PostgreSQL persistence with Spring Data JPA.
- Interactive product price chart.
- Product search by name.
- Dashboard metrics including product count, average price and maximum price.
- Product registration through the web interface.
- Dashboard refresh after product registration.

### Architecture

**Dashboard → REST Controller → JPA Repository → PostgreSQL**

The frontend retrieves JSON data from the Spring Boot API and renders product indicators and charts.

### API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/produtos` | List products |
| GET | `/produtos/{id}` | Get product by ID |
| POST | `/produtos` | Create product |
| PUT | `/produtos/{id}` | Update product |
| DELETE | `/produtos/{id}` | Delete product |

### Roadmap

- Service layer and automated tests.
- Frontend editing and deletion.
- Authentication and authorization.
- Docker and CI/CD.
- Angular frontend.

---

## Desenvolvedora | Developer

**Maristela Aparecida Costa**

Bacharel em Sistemas de Informação, com MBAs em andamento em Business Intelligence, Big Data e Analytics e Cibersegurança e Proteção de Dados.

GitHub: https://github.com/Maristelacosta-jpg

*Projeto de portfólio e aprendizado contínuo em desenvolvimento de software.*
