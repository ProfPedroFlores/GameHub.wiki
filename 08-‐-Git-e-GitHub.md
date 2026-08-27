# 🔄 Git e GitHub

## 📌 Visão Geral

O GameHub foi desenvolvido de maneira incremental utilizando Git para controle de versão e GitHub como repositório remoto e ambiente de colaboração.

A proposta foi registrar as principais evoluções do projeto em commits pequenos e significativos, permitindo acompanhar a transformação da aplicação ao longo da disciplina.

```text
Alteração no projeto
      ↓
git add
      ↓
git commit
      ↓
git push
      ↓
GitHub
```

O histórico do repositório funciona como um registro das decisões e entregas realizadas durante o desenvolvimento.

---

# 🧭 Estratégia de Versionamento

Cada funcionalidade, correção ou mudança relevante foi registrada em um commit próprio sempre que possível.

O objetivo foi evitar commits genéricos como:

```text
update
alterações
coisas novas
versão final
```

e utilizar mensagens que indiquem claramente o tipo de mudança realizada.

Exemplo:

```text
feat: adiciona pesquisa de jogos na biblioteca
```

permite entender rapidamente:

```text
feat
↓
nova funcionalidade

pesquisa de jogos
↓
o que foi implementado
```

---

# 📝 Convenção de Commits

Durante o projeto foi adotada uma convenção simples baseada em prefixos.

## `feat`

Utilizado para novas funcionalidades.

Exemplos:

```text
feat: adiciona pesquisa de jogos na biblioteca
feat: adiciona paginação da biblioteca
feat: adiciona health check da aplicação
```

---

## `fix`

Utilizado para correções de problemas ou comportamentos inesperados.

Exemplos:

```text
fix: evita cadastro por enter na modal
fix: adiciona validação dos campos no cadastro de jogos
fix: corrige estrutura do workflow de CI
```

---

## `style`

Utilizado para alterações visuais ou de apresentação que não modificam a lógica da aplicação.

Exemplos:

```text
style: melhora botões, paginação e exibição das capas
style: ajusta responsividade dos cards
```

---

## `refactor`

Utilizado para reorganizações internas do código sem adicionar uma nova funcionalidade.

Exemplos:

```text
refactor: reorganiza lógica de busca e seleção de jogos
refactor: reorganiza consultas e seleção de jogos
```

---

## `docs`

Utilizado para documentação.

Exemplos:

```text
docs: atualiza README do projeto
docs: documenta configuração do ambiente
docs: atualiza Wiki do GameHub
```

---

## `chore`

Utilizado para tarefas gerais de manutenção e configuração que não representam diretamente uma funcionalidade da aplicação.

Exemplo:

```text
chore: ajusta arquivos ignorados do projeto
```

---

## `ci`

Utilizado para alterações relacionadas a pipelines e automações de Integração Contínua ou entrega.

Exemplos:

```text
ci: adiciona validação contínua do GameHub
ci: adiciona estrutura inicial da pipeline Jenkins
ci: completa pipeline de deploy do GameHub com Jenkins
```

---

## `build`

Utilizado para alterações relacionadas à construção, empacotamento e ambiente da aplicação.

Exemplos:

```text
build: adiciona ambiente Docker completo do GameHub
build: adiciona Docker Compose, MySQL e persistência
```

---

# 📋 Resumo da Convenção

| Prefixo | Finalidade |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug ou comportamento |
| `style` | Alteração visual ou formatação |
| `refactor` | Reorganização interna do código |
| `docs` | Documentação |
| `chore` | Configurações e manutenção geral |
| `ci` | Pipelines e automações |
| `build` | Docker, build e empacotamento |

---

# 🧱 Desenvolvimento Incremental

O projeto foi construído em pequenas etapas.

Exemplo simplificado da evolução:

```text
Estrutura inicial
      ↓
Interface HTML
      ↓
Estilização
      ↓
JavaScript
      ↓
Integração com API
      ↓
Banco MySQL
      ↓
Pesquisa
      ↓
Paginação
      ↓
Validações
      ↓
Health Check
      ↓
Docker
      ↓
Docker Compose
      ↓
GitHub Actions
      ↓
Jenkins
```

Cada etapa pôde gerar um commit específico, tornando o histórico do projeto mais compreensível.

---

# 📜 Exemplos de Commits do Projeto

| Commit | Descrição |
|---|---|
| `chore: inicia projeto` | Estrutura inicial do repositório |
| `feat: cria estrutura HTML` | Primeira versão da interface |
| `style: adiciona identidade visual` | Estilização da aplicação |
| `feat: adiciona interação` | Primeiras funcionalidades em JavaScript |
| `refactor: reorganiza lógica de busca e seleção de jogos` | Organização do código da integração |
| `feat: adiciona pesquisa de jogos na biblioteca` | Pesquisa no banco local |
| `feat: adiciona paginação da biblioteca` | Paginação dinâmica |
| `fix: adiciona validação dos campos no cadastro de jogos` | Validação do formulário |
| `feat: adiciona health check da aplicação` | Endpoint operacional |
| `ci: adiciona validação contínua do GameHub` | Workflow de CI |
| `build: adiciona ambiente Docker completo do GameHub` | Docker, Compose, MySQL e persistência |
| `ci: completa pipeline de deploy do GameHub com Jenkins` | Pipeline de CD |

---

# 🌿 Branches e Pull Requests

O Git também permite que alterações sejam desenvolvidas fora da branch principal.

Exemplo:

```text
main
 │
 └──── feature/nova-funcionalidade
              │
              ▼
           commits
              │
              ▼
        Pull Request
              │
              ▼
         validação CI
              │
              ▼
            merge
              │
              ▼
             main
```

Essa estratégia permite testar mudanças antes de integrá-las à versão principal do projeto.

---

## Pull Request e Integração Contínua

O workflow de CI do GameHub pode ser executado quando um Pull Request é direcionado para a branch:

```text
main
```

O fluxo pode ser representado por:

```text
Nova branch
    ↓
Alteração
    ↓
Commit
    ↓
Push
    ↓
Pull Request
    ↓
GitHub Actions
    ↓
CI
    │
    ├── sucesso → mudança pode ser integrada
    │
    └── falha   → código deve ser corrigido
```

Isso ajuda a detectar problemas antes que uma alteração seja incorporada à branch principal.

---

# ☁️ GitHub

O GitHub foi utilizado como repositório remoto do projeto.

Além de armazenar o código, ele também foi utilizado para:

- histórico de commits;
- branches;
- Pull Requests;
- documentação através da Wiki;
- GitHub Actions;
- Releases;
- Deploy do frontend estático através do GitHub Pages.

---

# ⚙️ GitHub Actions

Os workflows ficam armazenados em:

```text
.github/workflows/
```

O projeto utiliza automações para diferentes responsabilidades.

Exemplo conceitual:

```text
GitHub
   ↓
Push / Pull Request
   ↓
GitHub Actions
   ↓
Runner
   ↓
Validações
```

A Integração Contínua permite executar verificações automaticamente sempre que determinadas alterações chegam ao repositório.

---

# 🏷️ Tags e Releases

O projeto também utilizou tags e Releases para representar versões específicas.

Exemplo:

```text
Código estável
    ↓
Tag
    ↓
v1.0.0
    ↓
GitHub Release
```

Isso permite identificar versões importantes do projeto dentro do histórico do Git.

---

# 🔐 Arquivos que não devem ser versionados

Alguns arquivos utilizados durante a execução contêm configurações locais ou informações sensíveis.

Exemplos:

```text
backend/.env
backend/.env.docker
backend/node_modules/
```

Esses arquivos devem ser ignorados.

Em contrapartida, arquivos de exemplo podem ser versionados:

```text
backend/.env.example
backend/.env.docker.example
```

Assim o repositório documenta quais configurações são necessárias sem publicar os valores reais.

---

# 🔄 Git dentro do Fluxo DevOps

No GameHub, Git e GitHub representam o início do processo automatizado.

```text
Desenvolvedor
     ↓
Git
     ↓
Commit
     ↓
Push
     ↓
GitHub
     ↓
GitHub Actions
     ↓
Integração Contínua
     ↓
Jenkins
     ↓
Deploy
```

Isso demonstra que o versionamento não é apenas uma forma de salvar cópias do código.

O repositório também funciona como ponto de partida para diferentes automações utilizadas durante o ciclo DevOps.

---

# 📌 Resumo

O uso de Git e GitHub no GameHub teve como objetivos:

- registrar a evolução do projeto;
- manter histórico das alterações;
- permitir desenvolvimento incremental;
- organizar mensagens de commit;
- trabalhar com branches e Pull Requests;
- armazenar o projeto remotamente;
- integrar o código com GitHub Actions;
- registrar versões através de tags e Releases;
- centralizar a documentação na Wiki;
- servir como origem para a pipeline de deploy do Jenkins.

```text
Código local
    ↓
Git
    ↓
GitHub
    ↓
Automação
    ↓
Entrega
```

O Git registra a evolução do software, enquanto o GitHub conecta esse histórico às demais práticas utilizadas no fluxo DevOps.