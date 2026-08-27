# 🗄️ Banco de Dados

## 📌 Visão Geral

O GameHub utiliza **MySQL** para armazenar permanentemente os jogos cadastrados pelo usuário.

A API externa TheGamesDB é utilizada apenas para auxiliar na obtenção das informações dos jogos. Depois que um jogo é cadastrado, seus dados passam a pertencer à base local do GameHub.

```text
TheGamesDB
    ↓
informações do jogo
    ↓
GameHub
    ↓
cadastro
    ↓
MySQL
```

O banco é utilizado para:

- armazenar os jogos cadastrados;
- armazenar a avaliação do usuário;
- pesquisar jogos pelo nome;
- carregar a biblioteca;
- realizar paginação;
- impedir o cadastro duplicado de jogos provenientes da TheGamesDB.

---

# 🛠️ Tecnologia Utilizada

## MySQL

O MySQL foi escolhido como sistema de gerenciamento de banco de dados relacional do projeto.

A aplicação utiliza uma única tabela principal:

```text
gamehub
└── jogos
```

Para fins educacionais, essa estrutura é suficiente para demonstrar persistência, consultas, integração com backend e containerização do banco.

---

# 🏗️ Estrutura do Banco

O banco utilizado pela aplicação possui o nome:

```text
gamehub
```

A tabela principal é:

```text
jogos
```

O script utilizado para sua criação é:

```sql
CREATE DATABASE IF NOT EXISTS gamehub;

USE gamehub;

CREATE TABLE IF NOT EXISTS jogos (

    id INT AUTO_INCREMENT PRIMARY KEY,

    thegamesdb_id INT NULL UNIQUE,

    nome VARCHAR(255) NOT NULL,

    genero VARCHAR(100) NOT NULL,

    ano INT NOT NULL,

    publisher VARCHAR(255) NOT NULL,

    desenvolvedora VARCHAR(255) NOT NULL,

    capa TEXT,

    avaliacao INT NOT NULL
);
```

> A estrutura documentada deve acompanhar o arquivo `database/init.sql` presente no repositório.

---

# 🔑 Identificadores

A tabela utiliza dois identificadores diferentes.

```text
id
↓
identificador interno do GameHub


thegamesdb_id
↓
identificador do jogo na API TheGamesDB
```

## `id`

```sql
id INT AUTO_INCREMENT PRIMARY KEY
```

É criado automaticamente pelo MySQL.

Exemplo:

```text
1
2
3
4
...
```

Esse valor identifica cada registro dentro do próprio banco do GameHub.

---

## `thegamesdb_id`

```sql
thegamesdb_id INT NULL UNIQUE
```

Representa o identificador retornado pela API externa TheGamesDB.

Exemplo conceitual:

```text
GameHub

id = 15
thegamesdb_id = 12345
```

O primeiro pertence ao nosso banco.

O segundo pertence à API externa.

O modificador:

```sql
UNIQUE
```

impede que o mesmo identificador da TheGamesDB seja cadastrado mais de uma vez.

Como também aceitamos preenchimento manual, o campo pode ser:

```text
NULL
```

quando o jogo não foi selecionado através da API.

---

# 📋 Campos da Tabela

| Campo | Tipo | Finalidade |
|---|---|---|
| `id` | INT | Identificador interno |
| `thegamesdb_id` | INT | Identificador externo da TheGamesDB |
| `nome` | VARCHAR(255) | Nome do jogo |
| `genero` | VARCHAR(100) | Gênero |
| `ano` | INT | Ano de lançamento |
| `publisher` | VARCHAR(255) | Publisher |
| `desenvolvedora` | VARCHAR(255) | Desenvolvedora |
| `capa` | TEXT | URL da capa |
| `avaliacao` | INT | Avaliação de 1 a 5 |

A capa é opcional porque nem todos os jogos consultados necessariamente possuem uma imagem disponível.

---

# 🔌 Conexão com Node.js

O backend utiliza o pacote:

```text
mysql2
```

Para instalar a dependência manualmente no ambiente de desenvolvimento:

```bash
npm install mysql2
```

A dependência passa a fazer parte do:

```text
package.json
```

e sua versão resolvida fica registrada no:

```text
package-lock.json
```

Quando o projeto é clonado posteriormente, não é necessário executar novamente `npm install mysql2` especificamente.

Basta instalar as dependências do projeto:

```bash
npm install
```

ou, nos processos automatizados:

```bash
npm ci
```

---

# 📁 Arquivo de Conexão

A conexão com o banco é centralizada em:

```text
backend/db.js
```

De forma simplificada, o projeto utiliza:

```javascript
const mysql = require("mysql2/promise");

const pool = mysql.createPool({
    host: process.env.DB_HOST,
    port: process.env.DB_PORT,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME
});

module.exports = pool;
```

---

# ♻️ Pool de Conexões

A aplicação utiliza:

```javascript
mysql.createPool(...)
```

em vez de criar uma nova conexão manual para cada requisição.

Conceitualmente:

```text
GameHub
   ↓
Pool de conexões
   ↓
MySQL
```

O pool gerencia conexões que podem ser reutilizadas pelo backend.

---

# 🔐 Variáveis de Ambiente

As informações de conexão não são escritas diretamente no código.

O `db.js` utiliza:

```text
DB_HOST
DB_PORT
DB_USER
DB_PASSWORD
DB_NAME
```

No ambiente local, um exemplo seria:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=SUA_SENHA
DB_NAME=gamehub
```

Os valores reais ficam em:

```text
backend/.env
```

e esse arquivo não deve ser enviado ao GitHub.

---

# 🐳 Banco no Docker

Quando o projeto é executado através do Docker Compose, o MySQL deixa de depender de uma instalação manual utilizada pela aplicação.

O Compose cria um serviço próprio:

```text
GameHub
   ↓
DB_HOST=mysql
   ↓
Rede Docker
   ↓
MySQL
```

Por isso, no ambiente Docker utilizamos:

```env
DB_HOST=mysql
```

e não:

```env
DB_HOST=localhost
```

O nome `mysql` corresponde ao serviço definido no arquivo:

```text
compose.yaml
```

---

# 👤 Usuários no Ambiente Docker

No laboratório Docker, são utilizados dois contextos de usuário.

```text
root
↓
administrador do MySQL


gamehub
↓
usuário utilizado pela aplicação
```

Um exemplo de configuração é:

```env
DB_HOST=mysql
DB_PORT=3306
DB_USER=gamehub
DB_PASSWORD=SUA_SENHA_GAMEHUB
DB_NAME=gamehub

MYSQL_ROOT_PASSWORD=SUA_SENHA_ROOT
MYSQL_DATABASE=gamehub
MYSQL_USER=gamehub
MYSQL_PASSWORD=SUA_SENHA_GAMEHUB
```

É importante observar que:

```text
DB_USER=gamehub
DB_PASSWORD=...

        ↓ correspondem a ↓

MYSQL_USER=gamehub
MYSQL_PASSWORD=...
```

O MySQL cria esse usuário e o GameHub utiliza as mesmas credenciais para se conectar.

O usuário `root` fica reservado para administração do banco.

---

# 🚀 Inicialização Automática no Docker

O projeto possui o arquivo:

```text
database/init.sql
```

O `compose.yaml` disponibiliza esse arquivo dentro do container MySQL:

```text
database/init.sql
        ↓
/docker-entrypoint-initdb.d/01-init.sql
```

Na primeira inicialização de um banco vazio, o MySQL executa o script automaticamente.

O fluxo passa a ser:

```text
docker compose up
        ↓
MySQL inicia
        ↓
cria banco gamehub
        ↓
cria usuário
        ↓
executa init.sql
        ↓
cria tabela jogos
        ↓
banco pronto
```

Isso elimina a necessidade de abrir manualmente o MySQL Workbench para criar a estrutura quando o ambiente Docker é utilizado.

---

# 💾 Persistência com Volume

O MySQL armazena seus arquivos internamente em:

```text
/var/lib/mysql
```

No GameHub, esse diretório é associado a um volume Docker.

```text
Container MySQL
       │
       │ /var/lib/mysql
       ▼
 Docker Volume
  gamehub-data
```

Dessa forma:

```text
docker compose down
```

remove os containers, mas os dados permanecem no volume.

Ao executar novamente:

```text
docker compose up
```

o novo container reutiliza os dados existentes.

---

## ⚠️ Removendo os dados

O comando:

```bash
docker compose down
```

mantém os volumes.

Já:

```bash
docker compose down -v
```

remove também os volumes.

Portanto:

```text
docker compose down
→ containers removidos
→ dados preservados


docker compose down -v
→ containers removidos
→ volume removido
→ dados apagados
```

O parâmetro `-v` deve ser utilizado apenas quando houver intenção de reinicializar o banco.

---

# ➕ Cadastro de Jogos

O backend utiliza:

```text
POST /api/jogos
```

para cadastrar novos registros.

A consulta SQL utiliza parâmetros:

```sql
INSERT INTO jogos
(
    thegamesdb_id,
    nome,
    genero,
    ano,
    publisher,
    desenvolvedora,
    capa,
    avaliacao
)
VALUES (?, ?, ?, ?, ?, ?, ?, ?)
```

Os valores são enviados separadamente para o MySQL.

Esse formato evita concatenar diretamente os dados recebidos na instrução SQL.

---

# 🔍 Pesquisa na Biblioteca

A pesquisa realizada na biblioteca consulta o banco local.

Exemplo:

```text
Final
```

gera uma consulta utilizando:

```sql
WHERE nome LIKE ?
```

Conceitualmente:

```text
Usuário pesquisa "Final"
        ↓
GET /api/biblioteca?nome=Final
        ↓
Backend
        ↓
MySQL
        ↓
WHERE nome LIKE '%Final%'
```

A pesquisa não realiza uma nova chamada à TheGamesDB.

---

# 📄 Paginação

O backend também realiza a paginação dos registros diretamente no banco.

A aplicação utiliza:

```text
9 jogos por página
```

São utilizados os conceitos de:

```sql
LIMIT
OFFSET
```

Exemplo:

```text
Página 1
OFFSET 0
LIMIT 9

Página 2
OFFSET 9
LIMIT 9

Página 3
OFFSET 18
LIMIT 9
```

O backend também executa uma consulta de contagem para calcular:

```text
total de registros
        ↓
total de páginas
```

Essas informações são enviadas ao frontend para gerar dinamicamente os botões de paginação.

---

# ❤️ Health Check e Banco

O endpoint:

```text
GET /api/health
```

também verifica a disponibilidade do MySQL.

Para isso, é realizada uma consulta simples:

```sql
SELECT 1;
```

Não precisamos consultar jogos reais.

O objetivo é apenas responder:

```text
GameHub consegue conversar com o banco?
```

Se o MySQL responder:

```text
HTTP 200
↓
aplicação saudável
```

Caso contrário:

```text
HTTP 503
↓
serviço indisponível
```

Esse Health Check é posteriormente utilizado pela pipeline do Jenkins após o deploy.

---

# 🔄 Resumo

A integração com o banco pode ser representada por:

```text
Frontend
   ↓
Express
   ↓
db.js
   ↓
mysql2
   ↓
MySQL
   ↓
Docker Volume
```

No ambiente local, o banco pode ser executado através de uma instalação existente do MySQL.

No ambiente Docker:

```text
docker compose up
        ↓
MySQL container
        ↓
init.sql
        ↓
volume persistente
        ↓
GameHub conectado
```

Essa estrutura permite que o ambiente completo seja recriado de maneira padronizada sem depender da criação manual do banco em cada nova máquina.