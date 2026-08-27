# 🎮 GameHub

> Uma biblioteca pessoal de jogos desenvolvida como projeto integrador da disciplina de DevOps e Integração Contínua.

## 📌 Sobre o projeto

O GameHub é uma aplicação Web que permite ao usuário cadastrar jogos em sua biblioteca pessoal, consultar informações por meio da API externa TheGamesDB e registrar sua própria avaliação.

O projeto foi desenvolvido de maneira incremental, permitindo aplicar na prática diferentes conceitos e ferramentas relacionados à cultura DevOps durante o ciclo de desenvolvimento, integração, entrega e operação da aplicação.

Mais do que desenvolver uma aplicação Web, o objetivo do projeto é demonstrar como diferentes práticas e ferramentas podem trabalhar em conjunto dentro de um fluxo DevOps.

## 🎯 Objetivos

- Desenvolver uma aplicação Web funcional;
- Consumir uma API externa;
- Persistir informações em banco de dados MySQL;
- Utilizar Git para versionamento local;
- Utilizar GitHub como repositório remoto e ambiente de colaboração;
- Implementar Integração Contínua com GitHub Actions;
- Trabalhar com automação de Releases e Deploy;
- Containerizar a aplicação utilizando Docker;
- Executar aplicação e banco de dados utilizando Docker Compose;
- Utilizar volumes para persistência dos dados;
- Trabalhar com variáveis de ambiente e gerenciamento de secrets;
- Automatizar o processo de build e deploy utilizando Jenkins;
- Implementar verificações de saúde da aplicação por meio de Health Check;
- Documentar o ciclo de desenvolvimento e as decisões do projeto.

## 🧰 Tecnologias

| Tecnologia | Finalidade |
|---|---|
| HTML | Estrutura da interface |
| CSS | Apresentação da aplicação |
| JavaScript | Interação no frontend |
| Node.js | Runtime do backend |
| Express | Servidor Web e API |
| MySQL | Persistência dos dados |
| TheGamesDB | API externa de informações sobre jogos |
| Git | Versionamento local |
| GitHub | Repositório remoto e colaboração |
| GitHub Actions | Integração Contínua e automações |
| Docker | Containerização da aplicação |
| Docker Compose | Orquestração local da aplicação e do banco |
| Jenkins | Automação de build, deploy e verificação da aplicação |

## 🔄 Fluxo DevOps

O projeto integra diferentes ferramentas dentro de um mesmo fluxo:

```text
Desenvolvimento
     ↓
Git
     ↓
GitHub
     ↓
GitHub Actions
     ↓
Integração Contínua
     ↓
Docker
     ↓
Docker Compose
     ↓
Jenkins
     ↓
Deploy
     ↓
Health Check
     ↓
Aplicação em execução
```

## 🏗️ Status

✅ Versão educacional concluída

O fluxo principal proposto para o projeto foi implementado e validado.

Funcionalidades adicionais, como edição e exclusão de jogos, podem ser implementadas futuramente como evolução do sistema.

## 📚 Documentação

A documentação completa do projeto está organizada nesta Wiki.

- [Visão Geral](02-‐-Visão-Geral)
- [Arquitetura](03-‐-Arquitetura)
- [Aplicação Web](04-‐-Aplicação-Web)
- [Integração com API](05-‐-Integração-com-API)
- [Banco de Dados](06-‐-Banco-de-Dados)
- [Configurações e Secrets](07-‐-Configurações-e-Secrets)
- [Git e GitHub](08-‐-Git-e-GitHub)