# 🌐 Aplicação Web

## 📌 Visão Geral

O GameHub é uma aplicação Web composta por duas partes principais:

```text
Frontend
   ↓
interface apresentada ao usuário

Backend
   ↓
regras da aplicação, integração com API e acesso ao banco
```

O frontend é responsável pela interação com o usuário, enquanto o backend centraliza as operações relacionadas à busca de jogos, persistência dos dados e comunicação com serviços externos.

---

# 🎨 Frontend

O frontend é responsável pela interface apresentada ao usuário.

## Tecnologias utilizadas

- HTML
- CSS
- JavaScript

---

## 🧱 HTML

O HTML é responsável pela estrutura da aplicação.

Entre os principais elementos da interface estão:

- cabeçalho com a identidade visual do GameHub;
- campo de pesquisa da biblioteca;
- botão para adicionar novos jogos;
- grid de jogos cadastrados;
- paginação;
- janela modal para cadastro de jogos;
- campos de informações do jogo;
- seleção da avaliação.

A página principal está localizada em:

```text
public/index.html
```

---

## 🎨 CSS

O CSS é responsável pela apresentação visual da aplicação.

O arquivo principal está localizado em:

```text
public/css/style.css
```

Entre suas responsabilidades estão:

- definição de tipografia;
- organização da interface;
- grid responsivo de jogos;
- estilização dos cards;
- efeitos de hover;
- modal de cadastro;
- botões;
- paginação;
- responsividade;
- indicação visual de campos inválidos.

A interface adapta a quantidade de colunas de acordo com o tamanho da tela.

```text
Desktop
   ↓
3 colunas

Tablet
   ↓
2 colunas

Mobile
   ↓
1 coluna
```

---

## ⚙️ JavaScript do Frontend

O JavaScript é responsável pelo comportamento dinâmico da interface.

O arquivo principal está localizado em:

```text
public/js/script.js
```

Entre suas responsabilidades estão:

- abrir e fechar a modal de cadastro;
- realizar buscas de jogos;
- consumir as rotas disponibilizadas pelo backend;
- apresentar resultados da API;
- selecionar um jogo;
- preencher automaticamente os campos disponíveis;
- validar os campos obrigatórios;
- cadastrar jogos;
- carregar a biblioteca;
- pesquisar jogos já cadastrados;
- criar os cards dinamicamente;
- controlar a paginação.

---

## 🎮 Fluxo de Cadastro

O fluxo de cadastro ocorre da seguinte maneira:

```text
Usuário
   ↓
Adicionar novo jogo
   ↓
Modal de cadastro
   ↓
Pesquisar jogo pelo nome
   ↓
Frontend chama o backend
   ↓
Backend consulta TheGamesDB
   ↓
Resultados apresentados
   ↓
Usuário seleciona um jogo
   ↓
Campos preenchidos
   ↓
Usuário informa/ajusta os dados
   ↓
Escolhe avaliação
   ↓
Validação
   ↓
Salvar
   ↓
Backend
   ↓
MySQL
```

Caso alguma informação não seja retornada pela API externa, o usuário pode preenchê-la manualmente.

---

## ✅ Validação dos Campos

O formulário de cadastro possui campos obrigatórios.

Caso o usuário tente salvar um jogo sem preencher todas as informações necessárias:

```text
Salvar
   ↓
Validação do formulário
   ↓
Campo vazio?
   │
   ├── Sim
   │    ↓
   │ campo destacado em vermelho
   │ cadastro interrompido
   │
   └── Não
        ↓
     envio ao backend
```

A validação no frontend melhora a experiência do usuário.

Entretanto, o backend também realiza validações, evitando que requisições incompletas sejam gravadas diretamente no banco.

```text
Frontend
→ melhora a experiência

Backend
→ protege a integridade dos dados
```

---

# 🖥️ Backend

O backend é responsável por centralizar as regras e integrações utilizadas pela aplicação.

## Tecnologias utilizadas

- Node.js
- Express

Os principais arquivos estão localizados em:

```text
backend/
├── server.js
├── db.js
├── package.json
└── package-lock.json
```

---

## 🚀 Node.js

O Node.js é utilizado como ambiente de execução do backend.

Ele permite executar JavaScript fora do navegador e é responsável por iniciar o servidor da aplicação.

No ambiente local, o backend pode ser iniciado através de:

```bash
node server.js
```

No ambiente Docker, esse mesmo comando é definido no `Dockerfile` e executado automaticamente quando o container da aplicação é iniciado.

---

## 🌐 Express

O Express é utilizado para criação do servidor HTTP e das rotas da aplicação.

Entre suas responsabilidades estão:

- disponibilizar os arquivos estáticos do frontend;
- receber requisições do navegador;
- consultar a API externa;
- acessar o banco MySQL;
- cadastrar jogos;
- listar jogos;
- realizar pesquisas;
- fornecer dados ao frontend;
- disponibilizar o Health Check.

---

## 📁 Arquivos estáticos

O Express também é responsável por disponibilizar os arquivos da pasta:

```text
public/
```

Dessa forma, frontend e backend são acessados através do mesmo servidor.

```text
Browser
   ↓
http://localhost:3000
   ↓
Node + Express
   ↓
public/
```

Isso evita a necessidade de executar o frontend separadamente através de ferramentas como Live Server.

---

# 🔌 Principais Rotas

O backend disponibiliza diferentes rotas utilizadas pelo frontend.

## Busca de jogos na API externa

```text
GET /api/jogos?nome=NOME_DO_JOGO
```

Consulta jogos através da API externa TheGamesDB.

---

## Consulta de informações auxiliares

```text
GET /api/generos/:id
GET /api/publishers/:id
GET /api/developers/:id
```

Essas rotas são utilizadas para transformar identificadores retornados pela API externa em informações compreensíveis para o usuário.

---

## Cadastro de jogos

```text
POST /api/jogos
```

Recebe os dados preenchidos no formulário e realiza a persistência no banco MySQL.

---

## Biblioteca

```text
GET /api/biblioteca
```

Retorna os jogos cadastrados.

A rota também aceita parâmetros utilizados para pesquisa e paginação.

Exemplo:

```text
GET /api/biblioteca?nome=Final&pagina=1&limite=9
```

---

## Health Check

```text
GET /api/health
```

Utilizado para verificar se a aplicação está funcionando e se consegue acessar o banco de dados.

Esse endpoint também é utilizado posteriormente pela pipeline do Jenkins para validar o deploy.

---

# 🗄️ Acesso ao Banco

A conexão com o MySQL é centralizada no arquivo:

```text
backend/db.js
```

A aplicação utiliza variáveis de ambiente para definir:

```text
DB_HOST
DB_PORT
DB_USER
DB_PASSWORD
DB_NAME
```

Dessa forma, as informações de infraestrutura não precisam ser armazenadas diretamente no código-fonte.

```text
server.js
   ↓
db.js
   ↓
variáveis de ambiente
   ↓
MySQL
```

---

# 🔄 Comunicação Frontend × Backend

O frontend não acessa diretamente o MySQL nem a API TheGamesDB.

As requisições passam pelo backend.

```text
Browser
   ↓
Frontend
   ↓
fetch()
   ↓
Express
   ├──────────────► TheGamesDB
   │
   └──────────────► MySQL
```

Essa separação é importante porque permite que o backend centralize:

- regras da aplicação;
- validações;
- credenciais;
- acesso ao banco;
- chamadas à API externa.

---

# 📌 Resumo

A aplicação Web pode ser resumida da seguinte forma:

```text
Frontend
HTML + CSS + JavaScript
        │
        ▼
     Express
        │
   ┌────┴────┐
   ▼         ▼
TheGamesDB  MySQL
```

O frontend é responsável pela interação com o usuário, enquanto o backend funciona como intermediário entre a interface, a API externa e o banco de dados.