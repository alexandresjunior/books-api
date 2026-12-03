# Books API

API REST de exemplo, construída com **Spring Boot**, para servir como **projeto de referência de deploy no [Render](https://render.com)**. A aplicação expõe um CRUD mínimo de livros, persiste os dados em um banco **PostgreSQL** e é empacotada com **Docker**.

## Tecnologias

| Item | Versão / detalhe |
| --- | --- |
| Java | 17 |
| Spring Boot | 3.1.3 (Web + Data JPA) |
| Banco de dados | PostgreSQL |
| Build | Maven (wrapper incluso: `mvnw` / `mvnw.cmd`) |
| Lombok | 1.18.28 |
| Empacotamento | Docker (multi-stage) |

## Endpoints

Base path: `/books`

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/books/` | Lista todos os livros |
| `POST` | `/books/` | Cadastra um livro |

Exemplo de corpo para `POST /books/`:

```json
{
  "code": "978-85-250-5000-0",
  "name": "Dom Casmurro",
  "description": "Romance de Machado de Assis"
}
```

O campo `id` (UUID) é gerado automaticamente. A barra final nas rotas (`/books/`) é obrigatória.

## Estrutura do projeto

```
books-api/
├── .mvn/wrapper/                  # Maven Wrapper
├── src/main/
│   ├── java/br/com/profalexandrejr/books/api/
│   │   ├── BooksApiApplication.java      # Classe principal (main)
│   │   └── books/
│   │       ├── Book.java                 # Entidade JPA (tabela "books")
│   │       ├── BooksController.java      # Controller REST (/books)
│   │       └── BooksRepository.java      # Repositório Spring Data JPA
│   └── resources/
│       └── application.properties        # Configuração (lê variáveis de ambiente)
├── Dockerfile                     # Build multi-stage e imagem final
├── mvnw / mvnw.cmd                # Scripts do Maven Wrapper
└── pom.xml                        # Dependências e build
```

## Configuração por variáveis de ambiente

O [application.properties](src/main/resources/application.properties) não contém credenciais: elas são lidas do ambiente, o que permite usar o mesmo código localmente e no Render.

| Variável | Descrição | Exemplo |
| --- | --- | --- |
| `DATABASE_URL` | URL **JDBC** do PostgreSQL | `jdbc:postgresql://localhost:5432/books` |
| `DATABASE_USERNAME` | Usuário do banco | `postgres` |
| `DATABASE_PASSWORD` | Senha do banco | `postgres` |

O Hibernate está com `ddl-auto=update`, então a tabela `books` é criada automaticamente na primeira execução.

## Dockerfile explicado

O [Dockerfile](Dockerfile) usa **multi-stage build**: um estágio compila o projeto e outro executa apenas o resultado, gerando uma imagem final menor.

### Estágio 1: build da aplicação

| Linha | O que faz |
| --- | --- |
| `# Estágio 1: Build da aplicação` | Comentário; não tem efeito no build. |
| `FROM eclipse-temurin:17-jdk-jammy AS build` | Usa como base a imagem com o **JDK 17** (compilador incluso) sobre Ubuntu 22.04 (*jammy*) e nomeia este estágio como `build`, para ser referenciado depois. |
| `WORKDIR /app` | Define `/app` como diretório de trabalho; ele é criado se não existir, e os comandos seguintes rodam nele. |
| `COPY . .` | Copia todo o conteúdo do projeto (pasta atual do host) para `/app` dentro da imagem. |
| `RUN chmod +x mvnw` | Dá permissão de execução ao Maven Wrapper, que pode perder o bit de execução ao ser versionado no Windows. |
| `RUN ./mvnw clean package -DskipTests` | Limpa builds anteriores (`clean`), compila e empacota o projeto em um `.jar` em `target/` (`package`), pulando os testes (`-DskipTests`) para acelerar o deploy. |

### Estágio 2: execução

| Linha | O que faz |
| --- | --- |
| `# Estágio 2: Execução (imagem mais leve usando JRE)` | Comentário; não tem efeito no build. |
| `FROM eclipse-temurin:17-jre-jammy` | Inicia uma nova imagem, agora só com o **JRE 17** (sem compilador nem Maven), que é bem menor. Tudo do estágio anterior é descartado, exceto o que for copiado explicitamente. |
| `WORKDIR /app` | Define `/app` como diretório de trabalho da imagem final. |
| `COPY --from=build /app/target/*.jar app.jar` | Copia do estágio `build` apenas o `.jar` gerado e o renomeia para `app.jar`. |
| `EXPOSE 8080` | Documenta que a aplicação escuta na porta 8080 (porta padrão do Spring Boot). Não publica a porta por si só; o Render detecta a porta automaticamente. |
| `ENTRYPOINT ["java", "-jar", "app.jar"]` | Comando executado ao iniciar o contêiner: roda a aplicação com `java -jar app.jar`. A forma em lista (*exec form*) faz o Java ser o processo principal e receber sinais de parada corretamente. |

As variáveis `DATABASE_URL`, `DATABASE_USERNAME` e `DATABASE_PASSWORD` não são definidas no Dockerfile: o Render as injeta como variáveis de ambiente quando o contêiner inicia.

## Executando localmente

Pré-requisitos: JDK 17 e um PostgreSQL acessível.

PowerShell:

```powershell
$env:DATABASE_URL = "jdbc:postgresql://localhost:5432/books"
$env:DATABASE_USERNAME = "postgres"
$env:DATABASE_PASSWORD = "postgres"
./mvnw spring-boot:run
```

Linux/macOS:

```bash
export DATABASE_URL=jdbc:postgresql://localhost:5432/books
export DATABASE_USERNAME=postgres
export DATABASE_PASSWORD=postgres
./mvnw spring-boot:run
```

A API ficará disponível em `http://localhost:8080/books/`.

## Deploy no Render

O deploy usa o [Dockerfile](Dockerfile) do repositório e um banco PostgreSQL gerenciado pelo Render.

### 1. Publicar o código no GitHub

Crie um repositório e envie o projeto (o Render faz deploy a partir de GitHub, GitLab ou Bitbucket).

```bash
git init
git add .
git commit -m "Primeiro commit"
git branch -M main
git remote add origin https://github.com/<seu-usuario>/books-api.git
git push -u origin main
```

### 2. Criar o banco PostgreSQL

1. Acesse o [Dashboard do Render](https://dashboard.render.com) e clique em **New +** → **PostgreSQL**.
2. Informe um **Name** (ex.: `books-db`), escolha a **Region** e o plano (**Free** serve para testes).
3. Clique em **Create Database** e aguarde o status **Available**.
4. Na página do banco, em **Connections**, anote: **Hostname**, **Port**, **Database**, **Username** e **Password** (ou use a *Internal Database URL*, caso o serviço web esteja na mesma região).

> **Importante:** o Render exibe a URL no formato `postgres://usuario:senha@host:porta/banco`, mas o driver JDBC exige o formato `jdbc:postgresql://host:porta/banco`, com usuário e senha em variáveis separadas.

#### Como converter a URL do Render para o valor de `DATABASE_URL`

Para montar o valor de `DATABASE_URL`:

1. **Remova o usuário e a senha** da URL (tudo entre `postgres://` e o `@`).
2. **Adicione o prefixo `jdbc:`** e use o esquema `postgresql://`.
3. **Inclua a porta `:5432`** entre o hostname e o nome do banco.

| Etapa | Valor |
| --- | --- |
| URL exibida pelo Render | `postgres://usuario:senha@dpg-dc8mn82jnfac73ebdn20-a/books_f1n1` |
| Sem usuário e senha | `postgres://dpg-dc8mn82jnfac73ebdn20-a/books_f1n1` |
| Valor final de `DATABASE_URL` | `jdbc:postgresql://dpg-dc8mn82jnfac73ebdn20-a:5432/books_f1n1` |

> **Nota:** como o Web Service e o banco estão na mesma região do Render, o hostname interno (`dpg-dc8mn82jnfac73ebdn20-a`) funciona diretamente. Se o banco estiver em outra região ou conta, utilize a **External Database URL**, com o domínio completo `.render.com` (ex.: `dpg-dc8mn82jnfac73ebdn20-a.<regiao>-postgres.render.com`).

O usuário e a senha removidos da URL devem ser informados nas variáveis `DATABASE_USERNAME` e `DATABASE_PASSWORD`.

### 3. Criar o Web Service

1. Clique em **New +** → **Web Service**.
2. Conecte sua conta do GitHub e selecione o repositório `books-api`.
3. Preencha:
   - **Name:** `books-api`
   - **Region:** a mesma do banco de dados
   - **Branch:** `main`
   - **Runtime / Language:** `Docker` (o Render detecta o `Dockerfile` na raiz)
   - **Instance Type:** `Free`

### 4. Configurar as variáveis de ambiente

Em **Environment Variables**, adicione:

| Chave | Valor |
| --- | --- |
| `DATABASE_URL` | `jdbc:postgresql://dpg-dc8mn82jnfac73ebdn20-a:5432/books_f1n1` (sem usuário e senha, com `jdbc:` e porta `:5432`) |
| `DATABASE_USERNAME` | usuário do banco |
| `DATABASE_PASSWORD` | senha do banco |

Prefira o **hostname interno** do banco (disponível na aba *Connections*), pois ele só é acessível por serviços na mesma região e conta, o que é mais rápido e seguro. Se o banco estiver em outra região ou conta, use a **External Database URL** com o domínio completo `.render.com` e acrescente `?sslmode=require` à URL.

### 5. Fazer o deploy

1. Clique em **Create Web Service**.
2. Acompanhe os logs: o Render executa o build do `Dockerfile` (Maven gera o `.jar`) e inicia a aplicação.
3. O deploy termina quando aparecer **Your service is live** e o status ficar **Live**.
4. A URL pública (ex.: `https://books-api-xxxx.onrender.com`) aparece no topo da página do serviço.

### 6. Testar

```bash
# Cadastrar um livro
curl -X POST https://<sua-url>.onrender.com/books/ \
  -H "Content-Type: application/json" \
  -d '{"code":"001","name":"Dom Casmurro","description":"Romance de Machado de Assis"}'

# Listar livros
curl https://<sua-url>.onrender.com/books/
```

### Observações sobre o plano Free

- O serviço web é **suspenso após ~15 minutos sem requisições**; a primeira chamada depois disso pode levar cerca de um minuto.
- O banco PostgreSQL gratuito **expira após um período limitado** (consulte a documentação atual do Render). Não use para dados de produção.
- Cada novo `git push` na branch configurada dispara um novo deploy automaticamente (*Auto-Deploy*).

## Problemas comuns

| Sintoma | Causa provável |
| --- | --- |
| `Driver org.postgresql.Driver claims to not accept jdbcUrl` | `DATABASE_URL` sem o prefixo `jdbc:` (veja o passo 2) |
| `password authentication failed` | `DATABASE_USERNAME` ou `DATABASE_PASSWORD` incorretos |
| `Connection refused` / timeout | Banco e serviço em regiões diferentes usando hostname interno |
| `404` em `/books` | Faltou a barra final: use `/books/` |

## Referências

- [Documentação do Render: Deploying Spring Boot](https://render.com/docs/deploy-spring-boot)
- [Documentação do Render: PostgreSQL](https://render.com/docs/databases)
- [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/3.1.3/reference/html/)
