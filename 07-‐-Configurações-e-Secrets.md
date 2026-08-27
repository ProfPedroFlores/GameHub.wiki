# 🔐 Configurações e Secrets

## 📌 Visão Geral

O GameHub utiliza variáveis de ambiente para armazenar configurações que podem mudar entre diferentes ambientes de execução.

Entre essas informações estão:

- chave de acesso à API TheGamesDB;
- endereço do banco de dados;
- porta do MySQL;
- usuário do banco;
- senha do banco;
- nome do banco;
- credenciais utilizadas na inicialização do MySQL em Docker.

Esses valores não devem ser escritos diretamente no código-fonte.

```text
Código-fonte
     ↓
define COMO utilizar a configuração

Variáveis de ambiente
     ↓
definem QUAL configuração utilizar
```

Essa separação permite executar a mesma aplicação em ambientes diferentes sem alterar o código.

---

# 🚫 O que não deve ser versionado

Arquivos contendo credenciais reais não devem ser enviados ao GitHub.

No GameHub, os principais arquivos protegidos são:

```text
backend/.env
backend/.env.docker
```

Esses arquivos devem permanecer ignorados pelo Git através do:

```text
.gitignore
```

Exemplo:

```gitignore
.env
.env.docker
```

O objetivo é evitar que informações como:

```text
API Keys
senhas
usuários
credenciais
```

sejam registradas permanentemente no histórico do Git.

---

# 📄 Arquivos de exemplo

Embora os arquivos reais não sejam versionados, quem clonar o projeto precisa saber quais variáveis devem ser configuradas.

Por isso o repositório disponibiliza arquivos de exemplo:

```text
backend/.env.example
backend/.env.docker.example
```

Esses arquivos possuem apenas os nomes das configurações e valores que podem ser utilizados como referência.

```text
.env.example
→ modelo
→ versionado


.env
→ configuração real
→ NÃO versionado
```

O mesmo princípio é utilizado no ambiente Docker:

```text
.env.docker.example
→ modelo
→ versionado


.env.docker
→ configuração real
→ NÃO versionado
```

---

# 💻 Configuração para execução local

Para executar o backend diretamente através do Node.js, deve ser criado:

```text
backend/.env
```

Uma forma simples é copiar o arquivo de exemplo:

```text
backend/.env.example
```

e criar:

```text
backend/.env
```

Exemplo de estrutura:

```env
# Chave utilizada para consultar a API TheGamesDB
THEGAMESDB_API_KEY=SUA_CHAVE


# Configuração do MySQL local
DB_HOST=localhost
DB_PORT=3306
DB_USER=SEU_USUARIO
DB_PASSWORD=SUA_SENHA
DB_NAME=gamehub
```

---

## 🔑 THEGAMESDB_API_KEY

```env
THEGAMESDB_API_KEY=
```

Essa variável deve receber uma chave válida da API TheGamesDB.

Ela permite que o backend realize consultas de informações sobre jogos.

A chave deve existir apenas no ambiente responsável pela execução do backend.

```text
Browser
   ↓
Frontend
   ↓
Backend
   ↓
THEGAMESDB_API_KEY
   ↓
TheGamesDB
```

A chave não deve ser inserida diretamente no:

```text
public/js/script.js
```

porque arquivos do frontend são enviados ao navegador e podem ser visualizados pelo usuário.

---

# 🗄️ Variáveis do Banco

A conexão com o MySQL utiliza:

```env
DB_HOST=
DB_PORT=
DB_USER=
DB_PASSWORD=
DB_NAME=
```

## `DB_HOST`

Define onde o MySQL está localizado.

Na execução local:

```env
DB_HOST=localhost
```

No Docker:

```env
DB_HOST=mysql
```

Essa diferença ocorre porque, dentro do Docker Compose, `mysql` é o nome do serviço responsável pelo banco.

---

## `DB_PORT`

Porta utilizada pelo MySQL:

```env
DB_PORT=3306
```

---

## `DB_USER`

Usuário utilizado pelo GameHub para acessar o banco:

```env
DB_USER=
```

No ambiente Docker utilizado no laboratório, foi criado um usuário próprio para a aplicação:

```env
DB_USER=gamehub
```

---

## `DB_PASSWORD`

Senha do usuário utilizado pela aplicação:

```env
DB_PASSWORD=
```

O valor real deve ser definido pelo responsável pelo ambiente.

---

## `DB_NAME`

Nome do banco utilizado pelo sistema:

```env
DB_NAME=gamehub
```

---

# 🐳 Configuração para Docker

Para executar o ambiente utilizando Docker Compose, deve ser criado:

```text
backend/.env.docker
```

O modelo encontra-se em:

```text
backend/.env.docker.example
```

Uma configuração de laboratório pode seguir esta estrutura:

```env
# ==========================================================
# API EXTERNA
# ==========================================================

THEGAMESDB_API_KEY=SUA_CHAVE


# ==========================================================
# CONFIGURAÇÕES UTILIZADAS PELO GAMEHUB
# ==========================================================

DB_HOST=mysql
DB_PORT=3306
DB_USER=gamehub
DB_PASSWORD=SUA_SENHA_GAMEHUB
DB_NAME=gamehub


# ==========================================================
# CONFIGURAÇÕES UTILIZADAS PELO MYSQL
# ==========================================================

MYSQL_ROOT_PASSWORD=SUA_SENHA_ROOT
MYSQL_DATABASE=gamehub
MYSQL_USER=gamehub
MYSQL_PASSWORD=SUA_SENHA_GAMEHUB
```

---

# 🔄 Relação entre as variáveis do GameHub e do MySQL

É importante entender que existem dois conjuntos de variáveis.

## Variáveis `DB_*`

São utilizadas pelo **nosso código Node.js**.

```env
DB_USER=gamehub
DB_PASSWORD=SUA_SENHA_GAMEHUB
```

Elas dizem:

> "GameHub, utilize estas credenciais para acessar o banco."

---

## Variáveis `MYSQL_*`

São utilizadas pela **imagem oficial do MySQL** durante a inicialização.

```env
MYSQL_USER=gamehub
MYSQL_PASSWORD=SUA_SENHA_GAMEHUB
```

Elas dizem:

> "MySQL, crie este usuário com estas credenciais."

Por isso:

```text
DB_USER
   ↓
deve corresponder a
   ↓
MYSQL_USER
```

e:

```text
DB_PASSWORD
   ↓
deve corresponder a
   ↓
MYSQL_PASSWORD
```

Exemplo:

```env
DB_USER=gamehub
DB_PASSWORD=minhaSenha

MYSQL_USER=gamehub
MYSQL_PASSWORD=minhaSenha
```

---

# 👑 Usuário `root`

A imagem do MySQL também exige uma senha administrativa:

```env
MYSQL_ROOT_PASSWORD=
```

Esse usuário possui finalidade diferente.

```text
root
↓
administração do MySQL


gamehub
↓
acesso utilizado pela aplicação
```

O GameHub não precisa utilizar o usuário `root` para executar suas operações normais.

Essa separação evita conceder à aplicação mais privilégios do que ela necessita.

---

# ⚠️ Senhas utilizadas na documentação

Valores como:

```text
root123
gamehub123
```

podem aparecer durante demonstrações em sala de aula para facilitar o aprendizado.

Essas senhas são adequadas apenas para:

```text
laboratórios
ambientes locais
demonstrações
```

Elas não representam boas práticas para ambientes reais de produção.

Em um ambiente real devem ser utilizadas credenciais fortes e mecanismos apropriados de gerenciamento de secrets.

---

# 🐳 Docker e Secrets

O Dockerfile não copia os arquivos reais de ambiente para dentro da imagem.

O `.dockerignore` protege arquivos como:

```text
backend/.env
backend/.env.docker
```

Isso é importante porque não queremos que:

```text
Docker Image
   ├── aplicação
   ├── dependências
   ├── frontend
   └── senhas ❌
```

A imagem deve possuir o software.

As configurações devem ser fornecidas quando o container for criado.

```text
Docker Image
      +
.env.docker
      ↓
Container configurado
```

---

# 🧩 Docker Compose

O `compose.yaml` utiliza:

```yaml
env_file:
  - ./backend/.env.docker
```

Isso permite injetar as variáveis no container em tempo de execução.

```text
.env.docker
     ↓
Docker Compose
     ↓
Container GameHub
     ↓
process.env.DB_HOST
process.env.DB_USER
process.env.DB_PASSWORD
```

O mesmo arquivo também fornece ao serviço MySQL as variáveis necessárias para sua inicialização.

---

# ⚙️ GitHub Actions

Os workflows do GitHub Actions não recebem automaticamente os arquivos:

```text
.env
.env.docker
```

porque eles não estão no repositório.

Isso é esperado.

Para pipelines que precisem de informações sensíveis, o GitHub disponibiliza o recurso:

```text
GitHub Secrets
```

Conceitualmente:

```text
GitHub
   ↓
Settings
   ↓
Secrets
   ↓
Actions
```

Um workflow pode então utilizar uma configuração através de:

```yaml
${{ secrets.NOME_DO_SECRET }}
```

Exemplo conceitual:

```yaml
env:
  THEGAMESDB_API_KEY: ${{ secrets.THEGAMESDB_API_KEY }}
```

No GameHub, secrets devem ser adicionados ao GitHub apenas quando determinado workflow realmente precisar deles.

A CI básica responsável por instalar dependências e validar sintaxe, por exemplo, não precisa acessar a API externa ou o banco.

```text
CI precisa do segredo?
       │
   ┌───┴───┐
   │       │
  Não     Sim
   │       │
   ▼       ▼
não      GitHub
fornece  Secrets
```

Isso segue o princípio de disponibilizar credenciais apenas quando realmente necessárias.

---

# 🧰 Jenkins Credentials

No processo de deploy com Jenkins encontramos o mesmo problema:

```text
Jenkins faz checkout
        ↓
GitHub
        ↓
.env.docker não existe
```

Isso está correto, pois o arquivo real não está versionado.

Para fornecer as configurações ao Jenkins foi utilizado:

```text
Jenkins Credentials
```

O arquivo:

```text
backend/.env.docker
```

foi cadastrado como:

```text
Kind: Secret file
```

com um identificador semelhante a:

```text
gamehub-env-docker
```

---

## Fluxo do Secret no Jenkins

```text
.env.docker local
       ↓
Jenkins Credentials
       ↓
Secret File
       ↓
Pipeline
       ↓
arquivo temporário
       ↓
backend/.env.docker
       ↓
Docker Compose
```

No `Jenkinsfile`, a credencial é recuperada através de:

```groovy
withCredentials([
    file(
        credentialsId: 'gamehub-env-docker',
        variable: 'GAMEHUB_ENV_FILE'
    )
])
```

O Jenkins disponibiliza temporariamente o arquivo através da variável:

```text
GAMEHUB_ENV_FILE
```

A pipeline então copia esse arquivo para:

```text
backend/.env.docker
```

antes de executar o Docker Compose.

---

# 🧹 Limpeza após a Pipeline

Após a execução da pipeline, a cópia do arquivo secreto é removida do workspace.

Conceitualmente:

```text
Jenkins Credentials
       ↓
.env.docker temporário
       ↓
Deploy
       ↓
containers configurados
       ↓
arquivo removido do workspace
```

Essa limpeza ocorre mesmo quando a pipeline falha.

O objetivo é evitar manter uma cópia desnecessária das credenciais no diretório de trabalho do Jenkins.

---

# 🛡️ Princípio utilizado no projeto

A estratégia adotada pode ser resumida da seguinte forma:

```text
Código
→ GitHub


Modelos de configuração
.env.example
.env.docker.example
→ GitHub


Segredos locais
.env
.env.docker
→ NÃO GitHub


Secrets utilizados por workflows
→ GitHub Secrets


Secrets utilizados no deploy
→ Jenkins Credentials
```

---

# 📋 Resumo das Variáveis

| Variável | Utilizada por | Finalidade |
|---|---|---|
| `THEGAMESDB_API_KEY` | GameHub | Acesso à API TheGamesDB |
| `DB_HOST` | GameHub | Endereço do MySQL |
| `DB_PORT` | GameHub | Porta do MySQL |
| `DB_USER` | GameHub | Usuário do banco |
| `DB_PASSWORD` | GameHub | Senha do banco |
| `DB_NAME` | GameHub | Nome do banco |
| `MYSQL_ROOT_PASSWORD` | MySQL Docker | Senha administrativa |
| `MYSQL_DATABASE` | MySQL Docker | Banco criado inicialmente |
| `MYSQL_USER` | MySQL Docker | Usuário criado para a aplicação |
| `MYSQL_PASSWORD` | MySQL Docker | Senha do usuário criado |

---

# 🚀 Configuração após Clonar o Projeto

Ao clonar o GameHub, os arquivos contendo credenciais reais não estarão presentes.

Isso é intencional.

O usuário deverá utilizar os arquivos de exemplo como modelo.

## Para execução local

Criar:

```text
backend/.env
```

a partir de:

```text
backend/.env.example
```

e preencher:

```env
THEGAMESDB_API_KEY=
DB_HOST=localhost
DB_PORT=3306
DB_USER=
DB_PASSWORD=
DB_NAME=gamehub
```

---

## Para execução com Docker

Criar:

```text
backend/.env.docker
```

a partir de:

```text
backend/.env.docker.example
```

e preencher suas próprias credenciais.

Após isso, o ambiente poderá ser iniciado através de:

```bash
docker compose up --build
```

---

# ⚠️ Nunca versionar credenciais reais

Antes de realizar um commit, é recomendado verificar:

```bash
git status
```

Os arquivos:

```text
backend/.env
backend/.env.docker
```

não devem aparecer entre os arquivos que serão enviados.

Se uma credencial for enviada acidentalmente para um repositório, simplesmente apagar o arquivo em um commit posterior pode não ser suficiente, pois o valor pode continuar presente no histórico do Git.

Nesse caso, a credencial exposta deve ser considerada comprometida e substituída.

---

# 📌 Resumo

A configuração do GameHub segue o princípio:

```text
Configuração
      ≠
Código-fonte
```

Os arquivos de exemplo documentam **quais configurações são necessárias**, enquanto os valores reais permanecem fora do repositório.

```text
Desenvolvimento local
→ .env


Docker
→ .env.docker


GitHub Actions
→ GitHub Secrets, quando necessário


Jenkins
→ Jenkins Credentials
```

Essa separação permite tornar o projeto reproduzível sem tornar públicas as credenciais utilizadas em cada ambiente.