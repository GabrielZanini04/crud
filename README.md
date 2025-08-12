# Aplicação de Cadastro e Listagem de Usuários

Este projeto consiste em um **CRUD simples** desenvolvido em **PHP** e **MySQL** para cadastrar, listar, editar e excluir usuários.

## 🚀 Tecnologias Utilizadas
- **Back-end**: PHP (mysqli)
- **Banco de Dados**: MySQL
- **Front-end**: HTML5, CSS3, Bootstrap
- **Servidor Local**: Laragon
---

## 📌 Funcionalidades
- **Cadastrar** um novo usuário (nome, e-mail, etc.).
- **Listar** todos os usuários cadastrados.
- **Editar** informações de um usuário existente.
- **Excluir** usuários do banco de dados.

---

## 🗄 Estrutura do Banco de Dados
**Banco:** `crud`

**Tabela:** `usuarios`

| Campo     | Tipo           | Descrição                       |
|-----------|---------------|---------------------------------|
| id        | INT (PK, AI)  | Identificador único do usuário  |
| nome      | VARCHAR(100)  | Nome do usuário                 |
| email     | VARCHAR(100)  | E-mail do usuário               |
| criado_em | TIMESTAMP     | Data e hora do cadastro         |

**Script SQL de criação:**
```sql
CREATE DATABASE crud;

USE crud;

CREATE TABLE usuarios (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    criado_em TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
##⚙️ Como Executar o Projeto
1️. **Clonar o repositório**
```bash
Copiar
Editar
git clone https://github.com/GabrielZanini04/crud.git
cd crud
```
2️. **Configurar o banco de dados**
 - Crie o banco crud no MySQL.
 - Execute o script SQL acima para criar a tabela.
 - Ajuste as credenciais no arquivo conexao.php:

```php
Copiar
Editar
$servidor = "localhost";
$usuario  = "root";
$senha    = "";
$banco    = "crud";
```
3️. Executar no servidor local
- Coloque o projeto dentro da pasta www (Laragon) ou htdocs (XAMPP/WAMP).
- Inicie o Apache e o MySQL.
- Acesse no navegador: http://localhost/php-crud-usuarios


