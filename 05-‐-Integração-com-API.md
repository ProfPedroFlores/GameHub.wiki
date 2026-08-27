# 🔌 Integração com API Externa

## 📌 Visão Geral

O GameHub utiliza a API externa **TheGamesDB** para auxiliar no preenchimento das informações dos jogos durante o cadastro.

A integração permite pesquisar jogos pelo nome e recuperar informações como:

- título;
- ano de lançamento;
- gênero;
- publisher;
- desenvolvedora;
- capa do jogo.

A API externa não é acessada diretamente pelo frontend.

O fluxo utilizado é:

```text
Browser
   ↓
Frontend
   ↓
Backend GameHub
   ↓
TheGamesDB
```

Essa abordagem permite centralizar no backend:

- a chave de acesso à API;
- o tratamento das respostas;
- a normalização dos dados;
- o tratamento de erros;
- os timeouts das requisições.

---

# 🔐 Chave da API

A TheGamesDB utiliza uma chave de autenticação para permitir o acesso à API.

Essa chave é armazenada em uma variável de ambiente:

```env
THEGAMESDB_API_KEY=
```

O valor real não deve ser armazenado diretamente:

```text
❌ server.js
❌ script.js
❌ GitHub
❌ Dockerfile
```

Ele deve ser fornecido através dos arquivos de ambiente utilizados pelo projeto.

```text
Execução local
   ↓
backend/.env

Execução com Docker
   ↓
backend/.env.docker

Jenkins
   ↓
Jenkins Credentials
```

Os arquivos contendo os valores reais não são versionados.

O repositório disponibiliza apenas arquivos de exemplo:

```text
.env.example
.env.docker.example
```

---

# 🔎 Pesquisa de Jogos

Durante o cadastro, o usuário informa o nome do jogo e solicita uma busca.

Exemplo:

```text
Final Fantasy
```

O frontend envia uma requisição para o backend:

```text
GET /api/jogos?nome=Final%20Fantasy
```

O backend recebe o nome e realiza uma consulta à API TheGamesDB.

```text
Usuário
   ↓
"Final Fantasy"
   ↓
Frontend
   ↓
GET /api/jogos
   ↓
Backend
   ↓
TheGamesDB
```

---

# 🌐 Consulta à TheGamesDB

O backend utiliza a rota de pesquisa da API para buscar jogos pelo nome.

A requisição utiliza parâmetros como:

```text
apikey
name
fields
include
```

Durante o projeto foram solicitadas informações adicionais através de:

```text
fields=genres,publishers
include=boxart
```

Isso permite que a resposta contenha não apenas os dados básicos do jogo, mas também referências para informações auxiliares e imagens.

---

# 📦 Resposta da API

A resposta original da TheGamesDB possui uma estrutura maior do que aquela necessária pelo GameHub.

De forma simplificada:

```json
{
  "data": {
    "games": [
      {
        "id": 123,
        "game_title": "Nome do jogo",
        "release_date": "2020-01-01",
        "genres": [],
        "publishers": [],
        "developers": []
      }
    ]
  },
  "include": {
    "boxart": {}
  }
}
```

O GameHub não envia toda essa estrutura diretamente para o frontend.

O backend transforma os dados em um formato mais simples.

---

# 🔄 Normalização dos Dados

Os dados retornados pela API são convertidos para um formato utilizado internamente pelo GameHub.

Exemplo:

```javascript
{
    id: jogo.id,
    nome: jogo.game_title,
    ano: jogo.release_date
        ? jogo.release_date.substring(0, 4)
        : null,
    capa: capa,
    generos: jogo.genres || [],
    publishers: jogo.publishers || [],
    desenvolvedores: jogo.developers || []
}
```

O objetivo dessa transformação é impedir que o frontend dependa diretamente da estrutura da API externa.

```text
TheGamesDB
   ↓
estrutura externa
   ↓
Backend
   ↓
normalização
   ↓
estrutura do GameHub
   ↓
Frontend
```

Isso também facilita futuras alterações caso a API externa modifique seu formato.

---

# 🖼️ Capas dos Jogos

A API também fornece imagens associadas aos jogos.

Durante a busca, o GameHub procura preferencialmente uma capa frontal:

```javascript
const capasJogo = capas[jogo.id] || [];

const capaFront = capasJogo.find(
    capa => capa.side === "front"
);
```

Quando uma capa frontal é encontrada, sua URL é construída utilizando a URL base fornecida pela própria API.

```text
TheGamesDB
   ↓
lista de imagens
   ↓
GameHub procura "front"
   ↓
capa selecionada
   ↓
Frontend
```

Caso nenhuma capa seja encontrada, o cadastro ainda pode continuar sem imagem.

---

# 🧩 Informações Auxiliares

Algumas informações retornadas pela API não chegam diretamente como texto.

Em determinadas respostas, gênero, publisher e desenvolvedora podem ser representados por identificadores.

Por esse motivo, o backend disponibiliza rotas auxiliares.

## Gêneros

```text
GET /api/generos/:id
```

## Publishers

```text
GET /api/publishers/:id
```

## Desenvolvedoras

```text
GET /api/developers/:id
```

O fluxo é:

```text
API retorna ID
     ↓
GameHub recebe ID
     ↓
consulta endpoint auxiliar
     ↓
obtém nome
     ↓
preenche formulário
```

Exemplo:

```text
publisher ID: 11
        ↓
/api/publishers/11
        ↓
nome do publisher
```

---

# ⚡ Consultas Paralelas

Após o usuário selecionar um jogo, gênero, publisher e desenvolvedora podem ser consultados em paralelo.

O projeto utiliza:

```javascript
Promise.all([
    buscarGenero(idGenero),
    buscarPublisher(idPublisher),
    buscarDesenvolvedora(idDesenvolvedora)
]);
```

Em vez de executar:

```text
buscar gênero
     ↓
esperar
     ↓
buscar publisher
     ↓
esperar
     ↓
buscar desenvolvedora
```

as consultas podem acontecer simultaneamente:

```text
             ┌── gênero
             │
seleção ─────┼── publisher
             │
             └── desenvolvedora
```

Isso reduz o tempo necessário para preencher os campos do formulário.

---

# ⏱️ Timeout

Durante o desenvolvimento foram observadas situações em que algumas requisições externas permaneciam aguardando resposta por muito tempo.

Para evitar que a aplicação fique indefinidamente esperando a API, foram adicionados timeouts às consultas externas.

Exemplo:

```javascript
fetch(url, {
    signal: AbortSignal.timeout(5000)
});
```

Nesse exemplo, a requisição possui um limite de aproximadamente:

```text
5 segundos
```

Caso a API externa não responda dentro desse período, a operação é interrompida e o erro pode ser tratado pelo backend.

---

# ⚠️ Tratamento de Erros

As consultas utilizam estruturas como:

```javascript
try {
    // requisição
} catch (erro) {
    // tratamento
}
```

Também é verificado se a resposta HTTP foi bem-sucedida:

```javascript
if (!resposta.ok) {
    // tratar erro
}
```

Isso permite lidar com situações como:

- API indisponível;
- jogo não encontrado;
- conexão interrompida;
- timeout;
- resposta HTTP com erro;
- informação auxiliar inexistente.

O frontend pode então apresentar uma mensagem amigável ao usuário sem expor detalhes internos da aplicação.

---

# ✏️ Preenchimento Manual

A API externa é utilizada apenas para **auxiliar** no cadastro.

Ela não é considerada uma fonte obrigatória para todos os campos.

Caso uma informação não esteja disponível, o usuário pode preencher o formulário manualmente.

```text
API encontrou informação?
        │
   ┌────┴────┐
   │         │
  Sim       Não
   │         │
   ▼         ▼
preenche   usuário
campo      digita
```

Isso evita que uma ausência de dados na TheGamesDB impeça o cadastro.

---

# 💾 API Externa × Banco Local

É importante diferenciar as duas fontes de informação utilizadas pelo GameHub.

## TheGamesDB

Utilizada para:

```text
buscar informações sobre jogos
```

## MySQL

Utilizado para:

```text
armazenar a biblioteca do usuário
```

O fluxo completo de cadastro é:

```text
Usuário pesquisa jogo
        ↓
TheGamesDB
        ↓
informações retornadas
        ↓
formulário GameHub
        ↓
usuário confirma / complementa dados
        ↓
POST /api/jogos
        ↓
MySQL
```

Depois que o jogo é cadastrado, a biblioteca é carregada a partir do **MySQL**, e não da API externa.

---

# 🚫 Pesquisa da Biblioteca Não Usa a API Externa

O campo de pesquisa presente na biblioteca consulta apenas os jogos já cadastrados.

```text
Pesquisar "Final"
       ↓
GET /api/biblioteca?nome=Final
       ↓
MySQL
```

Ele não realiza uma nova chamada à TheGamesDB.

Essa separação reduz chamadas externas desnecessárias e garante que a pesquisa da biblioteca represente apenas os jogos pertencentes ao usuário.

---

# 🔄 Fluxo Completo da Integração

```text
Usuário
   │
   │ pesquisa um jogo
   ▼
Frontend
   │
   │ GET /api/jogos
   ▼
Backend
   │
   ▼
TheGamesDB
   │
   │ dados do jogo
   ▼
Backend
   │
   │ normaliza resposta
   ▼
Frontend
   │
   │ usuário seleciona
   ▼
Consultas auxiliares
   │
   ├── gênero
   ├── publisher
   └── desenvolvedora
   │
   ▼
Formulário preenchido
   │
   │ usuário revisa
   ▼
POST /api/jogos
   │
   ▼
MySQL
```

---

# 📌 Resumo

A integração com a TheGamesDB permite enriquecer o processo de cadastro sem criar uma dependência direta entre o frontend e o serviço externo.

```text
Frontend
   ↓
Backend
   ↓
TheGamesDB
```

O backend funciona como intermediário e é responsável por:

- proteger a chave da API;
- realizar as consultas;
- tratar erros;
- aplicar timeout;
- selecionar capas;
- resolver informações auxiliares;
- normalizar os dados;
- entregar ao frontend apenas as informações necessárias.

A persistência final dos jogos continua sendo responsabilidade do banco MySQL.