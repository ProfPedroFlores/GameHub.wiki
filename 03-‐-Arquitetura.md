# 🏗️ Arquitetura do Sistema

No início ela irá conter apenas:

Browser ──────► GameHub ──────► API externa ──────► MySQL

Após finalização do banco de dados local a ideia é termos este fluxo:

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
              ▼                   ▼
       ┌─────────────┐     ┌─────────────┐
       │ API externa │     │    MySQL    │
       └─────────────┘     └─────────────┘

E, no final, com o uso completo de DevOps:

                 Docker Compose
                       │
              ┌────────┴────────┐
              │                 │
              ▼                 ▼
       gamehub-app          gamehub-db
       Node/Express           MySQL
              │
              ▼
         API externa
