# Tecnologias Usadas

## MySQL

### Executar o seguinte SQL para a criação do banco

```sql
CREATE DATABASE IF NOT EXISTS gamehub;

USE gamehub;

CREATE TABLE jogos (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    genero VARCHAR(100),
    ano INT,
    publisher VARCHAR(255),
    desenvolvedora VARCHAR(255),
    capa TEXT,
    avaliacao INT
);
```