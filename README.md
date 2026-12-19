# SalesTrack | Product Management Dashboard

**Java • Spring Boot • PostgreSQL • JavaScript • Chart.js**

Aplicação web para gerenciamento de produtos, com API REST, persistência em PostgreSQL e dashboard interativo.

## Português

### Sobre o projeto

O SalesTrack permite cadastrar, consultar, atualizar e excluir produtos por meio de uma API REST desenvolvida com Java e Spring Boot.

O dashboard utiliza HTML, CSS, JavaScript e Chart.js para apresentar gráficos, indicadores de preços e pesquisa de produtos.

### Funcionalidades implementadas

- Cadastro e listagem de produtos.
- Consulta, atualização e exclusão por API REST.
- Persistência com PostgreSQL e Spring Data JPA.
- Gráfico interativo de preços.
- Pesquisa de produtos por nome.
- Indicadores de quantidade, preço médio e maior preço.
- Cadastro diretamente pelo dashboard.

### Arquitetura

Dashboard → ProdutoController → ProdutoRepository → PostgreSQL

### Endpoints

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/produtos` | Listar produtos |
| GET | `/produtos/{id}` | Consultar produto |
| POST | `/produtos` | Cadastrar produto |
| PUT | `/produtos/{id}` | Atualizar produto |
| DELETE | `/produtos/{id}` | Excluir produto |

## Instalação e execução local

### 1. Pré-requisitos

- JDK 21 ou versão mais recente compatível.
- Git.
- PostgreSQL com servidor ativo.
- VS Code ou outra IDE Java.
- Internet para carregar o Chart.js via CDN.

O projeto inclui Maven Wrapper, portanto não exige instalação separada do Maven.

### 2. Clonar o repositório

No PowerShell:

```powershell
git clone https://github.com/Maristelacosta-jpg/salestrack-springboot.git
cd salestrack-springboot
```

### 3. Conectar ao PostgreSQL

Abra o pgAdmin 4 ou utilize o terminal PowerShell.

Para localizar o cliente `psql.exe`, caso o PostgreSQL 18 tenha sido instalado no caminho padrão:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" --version
```

Para conectar ao servidor:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -h localhost -p 5432 -U postgres -d postgres
```

Digite sua senha quando solicitada.

A porta `5432` deve corresponder à porta real do servidor PostgreSQL utilizado.

### 4. Criar o banco de dados

Dentro do terminal `psql`, execute:

```sql
CREATE DATABASE salestrack_db;
```

Para listar os bancos existentes:

```sql
\l
```

Para conectar ao banco SalesTrack:

```sql
\c salestrack_db
```

Para confirmar a conexão:

```sql
SELECT current_database(), current_user, current_schema();
```

Se o banco já existir, não execute novamente `CREATE DATABASE`.

### 5. Verificar a tabela de produtos

Com o Spring Boot já executado pelo menos uma vez e o Hibernate configurado para atualizar o esquema, verifique as tabelas:

```sql
\dt
```

Para visualizar a estrutura da tabela:

```sql
\d produto
```

Para consultar os produtos:

```sql
SELECT id, nome, preco
FROM produto
ORDER BY id;
```

Para contar os produtos:

```sql
SELECT COUNT(*) AS total_produtos
FROM produto;
```

Para calcular indicadores:

```sql
SELECT
    COUNT(*) AS total_produtos,
    ROUND(AVG(preco), 2) AS preco_medio,
    MAX(preco) AS maior_preco
FROM produto;
```

Esses indicadores podem ser comparados com os valores exibidos no dashboard.

### 6. Testar comandos SQL

Para inserir um produto de teste:

```sql
INSERT INTO produto (nome, preco)
VALUES ('Produto SQL Teste', 99.90)
RETURNING id, nome, preco;
```

Para atualizar o preço do produto criado, substitua `ID_RETORNADO` pelo ID recebido:

```sql
UPDATE produto
SET preco = 89.90
WHERE id = ID_RETORNADO
RETURNING id, nome, preco;
```

Para excluir somente o produto de teste:

```sql
DELETE FROM produto
WHERE id = ID_RETORNADO
RETURNING id, nome;
```

**Atenção:** os comandos INSERT, UPDATE e DELETE modificam dados reais. Use apenas registros de teste e confira o ID antes de atualizar ou excluir. No uso normal do SalesTrack, prefira a API REST para realizar essas operações.

### 7. Configurar o Spring Boot

Abra:

`src/main/resources/application.properties`

Confira:

```properties
spring.application.name=salestrack
spring.datasource.url=jdbc:postgresql://localhost:5432/salestrack_db
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

A configuração `ddl-auto=update` é adequada para facilitar o desenvolvimento local. Em produção, recomenda-se utilizar migrações versionadas, como Flyway ou Liquibase.

### 8. Configurar a senha local

No PowerShell:

```powershell
$env:DB_PASSWORD = "SUA_SENHA_LOCAL"
```

Substitua o exemplo pela senha do seu PostgreSQL.

Nunca publique credenciais no GitHub. Em ambientes compartilhados, utilize um gerenciador de segredos e evite registrar senhas no histórico do terminal.

### 9. Compilar e iniciar

Verifique o Maven Wrapper:

```powershell
.\mvnw.cmd -version
```

Compile o projeto:

```powershell
.\mvnw.cmd clean package
```

Inicie a aplicação:

```powershell
.\mvnw.cmd spring-boot:run
```

Aguarde a mensagem `Started SalestrackApplication` e mantenha o terminal aberto.

### 10. Acessar a aplicação

- API REST: `http://localhost:8080/produtos`
- Dashboard: `http://localhost:8080/grafico.html`

### 11. Testar o cadastro pela API

Em outro terminal PowerShell:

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

Depois atualize o dashboard para visualizar o produto.

### 12. Solução de problemas

| Erro | Possível solução |
|---|---|
| `JAVA_HOME` incorreto | Configurar a variável com a pasta principal do JDK |
| `Connection refused` | Conferir serviço PostgreSQL, host e porta |
| `database does not exist` | Criar `salestrack_db` no servidor correto |
| Falha de autenticação | Conferir usuário e `DB_PASSWORD` |
| Erro 404 no dashboard | Conferir `src/main/resources/static/grafico.html` |
| Chart.js não carregado | Conferir internet e importação da biblioteca |
| Porta 8080 ocupada | Encerrar o processo conflitante ou configurar outra porta |

## Próximas melhorias

- [ ] Implementar camada Service.
- [ ] Adicionar testes automatizados.
- [ ] Criar edição e exclusão pelo dashboard.
- [ ] Implementar autenticação e autorização.
- [ ] Configurar Docker e CI/CD.
- [ ] Desenvolver frontend Angular.

---

## English

### About

SalesTrack is a product management web application built with Java, Spring Boot, PostgreSQL, JavaScript and Chart.js.

It provides REST endpoints for product CRUD operations and an interactive dashboard for product search, registration and price analysis.

### Local setup

1. Install a compatible JDK, Git and PostgreSQL.
2. Clone the repository.
3. Connect to PostgreSQL using `psql` or pgAdmin.
4. Create the `salestrack_db` database.
5. Configure `application.properties` and the `DB_PASSWORD` environment variable.
6. Build and run the application with the Maven Wrapper.
7. Open `/produtos` or `/grafico.html` on `localhost:8080`.

### Implemented features

- REST API for product CRUD operations.
- PostgreSQL persistence with Spring Data JPA.
- Interactive Chart.js visualization.
- Product search and registration.
- Dashboard metrics for product count, average price and maximum price.

### Roadmap

- Service layer and automated tests.
- Authentication and authorization.
- Docker and CI/CD.
- Angular frontend.

---

## Desenvolvedora | Developer

**Maristela Aparecida Costa**

Bacharel em Sistemas de Informação, com MBAs em andamento em Business Intelligence, Big Data e Analytics e Cibersegurança e Proteção de Dados.

GitHub: https://github.com/Maristelacosta-jpg

*Projeto de portfólio e aprendizado contínuo em desenvolvimento de software.*
