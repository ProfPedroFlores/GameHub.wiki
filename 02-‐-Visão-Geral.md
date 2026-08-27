# 🗒️ Visão Geral

## 📌 Contexto

O GameHub é uma aplicação Web desenvolvida para permitir que usuários mantenham uma biblioteca pessoal dos jogos que já jogaram.

O sistema foi utilizado como projeto integrador da disciplina de DevOps e Integração Contínua, permitindo aplicar práticas de versionamento, integração contínua, containerização, persistência de dados, automação de deploy e documentação em um cenário de aplicação real.

O foco principal do projeto não é a complexidade do desenvolvimento Web, mas a utilização da aplicação como base para demonstrar um fluxo DevOps completo.

---

## 🎮 Funcionalidades implementadas

A versão educacional atual do GameHub possui:

- Cadastro de jogos;
- Consulta de informações por meio da API externa TheGamesDB;
- Preenchimento automático de informações quando disponíveis na API;
- Possibilidade de preenchimento manual dos dados;
- Avaliação de jogos de 1 a 5 estrelas;
- Validação dos campos obrigatórios no cadastro;
- Exibição dos jogos em grid;
- Limite de 9 jogos por página;
- Paginação dinâmica;
- Pesquisa de jogos cadastrados na biblioteca;
- Persistência dos dados em banco MySQL;
- Atualização automática da biblioteca após um novo cadastro;
- Endpoint de Health Check para verificação da aplicação e do banco.

### 🔮 Evoluções futuras

Algumas funcionalidades foram deliberadamente deixadas fora do escopo da versão educacional atual:

- Alteração de jogos cadastrados;
- Exclusão de jogos;
- Ampliação da cobertura de testes automatizados;
- Melhorias adicionais de interface e experiência do usuário.

Essas funcionalidades podem ser implementadas futuramente como evolução do projeto.

---

# 📋 Requisitos

## Requisitos Funcionais

**RF01** - O sistema deve permitir cadastrar jogos na biblioteca.

**RF02** - O sistema deve consultar informações de jogos em uma API externa.

**RF03** - O sistema deve permitir o preenchimento manual das informações quando necessário.

**RF04** - O sistema deve permitir avaliar um jogo utilizando uma escala de 1 a 5 estrelas.

**RF05** - O sistema deve listar os jogos cadastrados.

**RF06** - O sistema deve permitir pesquisar jogos cadastrados pelo nome.

**RF07** - O sistema deve apresentar os jogos utilizando paginação.

**RF08** - O sistema deve validar os campos obrigatórios antes de realizar um cadastro.

**RF09** - O sistema deve persistir os jogos cadastrados em banco de dados.

---

## Requisitos Não Funcionais

**RNF01** - O projeto deve utilizar Git para controle de versão.

**RNF02** - O código-fonte deve ser armazenado em um repositório remoto no GitHub.

**RNF03** - O projeto deve possuir um processo de Integração Contínua utilizando GitHub Actions.

**RNF04** - A aplicação deve poder ser executada em container Docker.

**RNF05** - O banco de dados deve poder ser executado em container.

**RNF06** - Os serviços da aplicação devem poder ser inicializados utilizando Docker Compose.

**RNF07** - Os dados do banco devem permanecer persistentes independentemente da recriação do container.

**RNF08** - Informações sensíveis, como senhas e chaves de API, não devem ser armazenadas diretamente no código-fonte ou no repositório.

**RNF09** - O projeto deve disponibilizar arquivos de exemplo para orientar a configuração das variáveis de ambiente.

**RNF10** - A aplicação deve disponibilizar um Health Check para verificar sua disponibilidade e a comunicação com o banco de dados.

**RNF11** - O processo de build e deploy deve poder ser automatizado utilizando Jenkins.

**RNF12** - O ambiente deve ser reproduzível a partir dos arquivos de configuração versionados no repositório.

---

## 🔄 Escopo DevOps

O GameHub foi utilizado para demonstrar um fluxo composto por diferentes práticas e ferramentas:

```text
Código
  ↓
Git
  ↓
GitHub
  ↓
GitHub Actions
  ↓
Docker
  ↓
Docker Compose
  ↓
Jenkins
  ↓
Health Check
  ↓
Aplicação em execução
```