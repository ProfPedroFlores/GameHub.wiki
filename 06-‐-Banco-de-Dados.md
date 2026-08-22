# Tecnologias Usadas

## MySQL

### Executar o seguinte SQL para a criação do banco

```sql
CREATE DATABASE IF NOT EXISTS gamehub;

USE gamehub;

CREATE TABLE IF NOT EXISTS jogos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    thegamesdb_id INT NULL UNIQUE,
    nome VARCHAR(255) NOT NULL,
    genero VARCHAR(100),
    ano INT,
    publisher VARCHAR(255),
    desenvolvedora VARCHAR(255),
    capa TEXT,
    avaliacao INT
);
```

## Conceituando ambos IDs

```text
id                 → ID interno do GameHub
thegamesdb_id      → ID externo da TheGamesDB
```

## Executar na IDE/PowerShell

```bash
npm install mysql2
```