# SalesTrack | Product Management Dashboard

**Java • Spring Boot • PostgreSQL • JavaScript • Chart.js**

A full-stack learning project featuring a REST API, PostgreSQL persistence and an interactive product management dashboard.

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

### Instalação e execução local

Estas instruções utilizam **Windows 11 e PowerShell**. Para Linux ou macOS, adapte os comandos e a configuração das variáveis de ambiente.

#### 1. Pré-requisitos

Instale:

- **JDK 21** ou JDK mais recente compatível com o projeto.
- **Git** para clonar o repositório.
- **PostgreSQL** com o serviço de banco de dados em execução.
- **VS Code** ou outra IDE Java, opcional.

O projeto inclui o Maven Wrapper (`mvnw` e `mvnw.cmd`), portanto não é necessário instalar o Maven separadamente.

Verifique as ferramentas no terminal:

```powershell
java -version
javac -version
git --version
```

#### 2. Clonar o projeto

No PowerShell, execute:

```powershell
git clone https://github.com/Maristelacosta-jpg/salestrack-springboot.git
cd salestrack-springboot
```

#### 3. Criar o banco de dados

Abra o pgAdmin, conecte-se ao servidor PostgreSQL e crie um banco com o nome:

```sql
CREATE DATABASE salestrack_db;
```

O banco também pode ser criado pela opção **Databases → Create → Database** do pgAdmin.

Confirme o host e a porta utilizados pelo servidor. Os exemplos abaixo consideram `localhost:5432`.

#### 4. Configurar o Spring Boot

Abra o arquivo:

`src/main/resources/application.properties`

Confira as propriedades:

```properties
spring.application.name=salestrack
spring.datasource.url=jdbc:postgresql://localhost:5432/salestrack_db
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Se seu PostgreSQL utilizar outra porta ou usuário, ajuste os respectivos valores.

A propriedade `ddl-auto=update` é utilizada para facilitar o desenvolvimento local. Em ambientes de produção, recomenda-se utilizar migrações versionadas de banco de dados.

#### 5. Configurar a senha com segurança

No PowerShell, defina a senha do PostgreSQL para a sessão atual:

```powershell
$env:DB_PASSWORD = "SUA_SENHA_LOCAL"
```

Substitua o valor de exemplo pela senha configurada no PostgreSQL.

**Nunca publique a senha no GitHub.** Para ambientes compartilhados, utilize um gerenciador de segredos e evite registrar credenciais no histórico do terminal.

#### 6. Verificar o Java e o Maven Wrapper

Execute:

```powershell
.\mvnw.cmd -version
```

O resultado deverá indicar a versão do Maven e o JDK utilizado.

Se aparecer um erro de `JAVA_HOME`, configure a variável para apontar à pasta principal do JDK instalado, sem incluir `\bin`, e abra um novo terminal.

#### 7. Compilar o projeto

Execute:

```powershell
.\mvnw.cmd clean package
```

Aguarde a conclusão. O resultado esperado é:

`BUILD SUCCESS`

Se houver falhas, consulte as mensagens anteriores ao resumo do Maven.

#### 8. Iniciar a aplicação

Execute:

```powershell
.\mvnw.cmd spring-boot:run
```

Quando aparecer `Started SalestrackApplication` e o Tomcat estiver na porta 8080, mantenha o terminal aberto.

#### 9. Acessar a API e o dashboard

Abra no navegador:

- **API REST:** `http://localhost:8080/produtos`
- **Dashboard:** `http://localhost:8080/grafico.html`

Se ainda não houver produtos, a API poderá retornar uma lista vazia (`[]`).

O dashboard utiliza Chart.js por CDN, portanto requer conexão com a internet para carregar a biblioteca.

#### 10. Testar o cadastro de produtos

Com a aplicação em execução, abra outro terminal PowerShell:

```powershell
$produto = @{
    nome = "Notebook"
    preco = 3200.00
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri "http://localhost:8080/produtos" `
    -Method Post `
    -ContentType "application/json" `
    -Body $produto
```

Depois atualize o dashboard. O novo produto deverá aparecer nos indicadores e no gráfico.

#### 11. Solução de problemas comuns

| Problema | Verificação recomendada |
|---|---|
| `JAVA_HOME` incorreto | Conferir a pasta do JDK e a variável de ambiente |
| `Connection refused` | Confirmar se o PostgreSQL está em execução e na porta correta |
| `database does not exist` | Criar `salestrack_db` no servidor PostgreSQL utilizado |
| Falha de autenticação | Conferir usuário e `DB_PASSWORD` |
| Erro 404 no dashboard | Verificar `src/main/resources/static/grafico.html` |
| Gráfico não aparece | Verificar o carregamento do Chart.js e o console do navegador |
| Porta 8080 ocupada | Encerrar o processo conflitante ou configurar outra porta |

---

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

### Local setup (Windows PowerShell)

1. Install JDK 21 or a compatible newer JDK, Git and PostgreSQL.
2. Clone the repository:

```powershell
git clone https://github.com/Maristelacosta-jpg/salestrack-springboot.git
cd salestrack-springboot
```

3. Create a PostgreSQL database named `salestrack_db`.
4. Configure `src/main/resources/application.properties` using the PostgreSQL connection settings and `${DB_PASSWORD}`.
5. Set the database password in your PowerShell session:

```powershell
$env:DB_PASSWORD = "YOUR_LOCAL_PASSWORD"
```

6. Build and run the application:

```powershell
.\mvnw.cmd clean package
.\mvnw.cmd spring-boot:run
```

7. Open:

- API: `http://localhost:8080/produtos`
- Dashboard: `http://localhost:8080/grafico.html`

Keep the application running while using the dashboard. Chart.js requires internet access when loaded through its CDN.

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
