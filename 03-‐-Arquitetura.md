# 🏗️ Arquitetura do Sistema

## 📌 Visão Geral

O GameHub utiliza uma arquitetura Web simples, composta por frontend, backend, banco de dados e integração com uma API externa.

O navegador acessa a aplicação através do servidor Node.js/Express. O backend é responsável por servir os arquivos da interface, acessar o banco MySQL e realizar consultas à API externa TheGamesDB.

---

## 🔄 Evolução da Arquitetura

Durante o desenvolvimento, a arquitetura foi construída de forma incremental.

### 1. Aplicação Web

Na primeira etapa, o projeto possuía apenas a interface e o backend da aplicação.

```text
Browser
   │
   ▼
GameHub
Node + Express
```

Neste momento, o objetivo era estruturar a aplicação antes de adicionar persistência de dados e integrações externas.

---

### 2. Integração com API externa

Posteriormente, o backend passou a consultar a API TheGamesDB para obter informações sobre os jogos.

```text
                 ┌───────────────┐
                 │    Browser    │
                 └───────┬───────┘
                         │
                         ▼
                ┌─────────────────┐
                │     GameHub     │
                │ Node + Express  │
                └───────┬─────────┘
                        │
                        ▼
                ┌─────────────────┐
                │   TheGamesDB    │
                │   API externa   │
                └─────────────────┘
```

A API externa é utilizada para auxiliar no preenchimento das informações dos jogos.

---

### 3. Persistência com MySQL

Com a implementação do banco de dados, o GameHub passou a possuir duas integrações principais.

```text
                 ┌───────────────┐
                 │    Browser    │
                 └───────┬───────┘
                         │
                         ▼
                ┌─────────────────┐
                │     GameHub     │
                │ Node + Express  │
                └───────┬─────────┘
                        │
              ┌─────────┴─────────┐
              │                   │
              ▼                   ▼
       ┌─────────────┐     ┌─────────────┐
       │ TheGamesDB  │     │    MySQL    │
       │ API externa │     │ Banco local │
       └─────────────┘     └─────────────┘
```

A API externa fornece informações sobre os jogos, enquanto o MySQL armazena os dados da biblioteca do usuário.

---

# 🐳 Arquitetura com Docker

Na versão final do projeto, a aplicação e o banco de dados são executados em containers separados utilizando Docker Compose.

```text
                    Docker Compose
                          │
              ┌───────────┴───────────┐
              │                       │
              ▼                       ▼
       ┌───────────────┐        ┌───────────────┐
       │    GameHub    │        │     MySQL     │
       │ Node/Express  │◄──────►│ Banco de Dados│
       │ Porta 3000    │        │ Porta 3306    │
       └───────┬───────┘        └───────┬───────┘
               │                        │
               ▼                        ▼
       ┌───────────────┐        ┌───────────────┐
       │  TheGamesDB   │        │ Docker Volume │
       │  API externa  │        │ gamehub-data  │
       └───────────────┘        └───────────────┘
```

O Docker Compose é responsável por:

- criar os serviços da aplicação;
- criar a rede utilizada pelos containers;
- disponibilizar as variáveis de ambiente;
- iniciar o MySQL;
- verificar a saúde do banco;
- inicializar a estrutura do banco;
- iniciar o GameHub após o MySQL estar disponível;
- manter os dados persistentes através de um volume.

---

## 🌐 Comunicação entre containers

Dentro da rede criada pelo Docker Compose, o GameHub não acessa o banco utilizando:

```env
DB_HOST=localhost
```

O endereço utilizado é:

```env
DB_HOST=mysql
```

`mysql` corresponde ao nome do serviço definido no arquivo `compose.yaml`.

```text
GameHub
   │
   │ DB_HOST=mysql
   ▼
Rede Docker Compose
   │
   ▼
Serviço MySQL
```

Dessa forma, o Docker consegue resolver automaticamente o endereço do container responsável pelo banco de dados.

---

## 💾 Persistência dos Dados

Os dados do MySQL são armazenados em um volume Docker.

```text
Container MySQL
       │
       │ /var/lib/mysql
       ▼
 Docker Volume
  gamehub-data
```

Dessa forma, os containers podem ser removidos e recriados sem que os jogos cadastrados sejam perdidos.

O container possui um ciclo de vida descartável, enquanto o volume possui a responsabilidade de manter os dados persistentes.

```text
Container
   ↓
pode ser removido
   ↓
pode ser recriado

Volume
   ↓
permanece
   ↓
dados preservados
```

---

# ♾️ Arquitetura DevOps

Além da arquitetura da aplicação, o projeto possui um fluxo de automação utilizado durante o ciclo de desenvolvimento e entrega.

```text
Desenvolvedor
     │
     ▼
    Git
     │
     ▼
   GitHub
     │
     ▼
GitHub Actions
     │
     │ Integração Contínua
     ▼
   Jenkins
     │
     │ Build + Deploy
     ▼
Docker Compose
     │
     ▼
┌─────────────────────┐
│      GameHub        │
│                     │
│ Node/Express ↔ MySQL│
└──────────┬──────────┘
           │
           ▼
      /api/health
```

Cada ferramenta possui uma responsabilidade específica dentro do processo.

### Git

Responsável pelo controle de versão local.

### GitHub

Responsável pelo armazenamento remoto do código e colaboração.

### GitHub Actions

Responsável pelas etapas de Integração Contínua e validações automáticas do projeto.

### Jenkins

Responsável pela execução da pipeline de build e deploy utilizada no laboratório.

### Docker

Responsável pela criação da imagem da aplicação.

### Docker Compose

Responsável pela execução integrada dos serviços GameHub e MySQL.

---

## ❤️ Health Check

A aplicação disponibiliza o endpoint:

```text
GET /api/health
```

Esse endpoint verifica se a aplicação está funcionando e se consegue se comunicar com o banco de dados.

```text
Jenkins
   │
   ▼
/api/health
   │
   ├── HTTP 200
   │       ↓
   │   aplicação saudável
   │       ↓
   │   pipeline SUCCESS
   │
   └── erro
           ↓
       aplicação indisponível
           ↓
       pipeline FAILURE
```

O Health Check permite que ferramentas de automação validem não apenas se o container foi iniciado, mas se a aplicação está realmente disponível para operação.

Isso cria uma diferença importante entre:

```text
Container Running
        ≠
Aplicação Saudável
```

---

# 📌 Resumo da Arquitetura

A arquitetura final do GameHub pode ser observada sob duas perspectivas diferentes.

## Arquitetura da aplicação

Representa como os componentes do sistema se comunicam durante sua execução.

```text
Browser
   │
   ▼
GameHub
   │
   ├──────────────► TheGamesDB
   │
   └──────────────► MySQL
                       │
                       ▼
                  Docker Volume
```

---

## Arquitetura do processo DevOps

Representa como o código percorre o fluxo de integração, construção, deploy e operação.

```text
Código
  │
  ▼
Git
  │
  ▼
GitHub
  │
  ▼
GitHub Actions
  │
  ▼
Integração Contínua
  │
  ▼
Jenkins
  │
  ▼
Build
  │
  ▼
Deploy
  │
  ▼
Docker Compose
  │
  ▼
GameHub + MySQL
  │
  ▼
Health Check
```

A separação entre essas duas visões é importante: a arquitetura da aplicação descreve **como o sistema funciona**, enquanto a arquitetura DevOps descreve **como o sistema é versionado, validado, construído, entregue e verificado**.