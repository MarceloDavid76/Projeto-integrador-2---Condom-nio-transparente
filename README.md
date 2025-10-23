# 🏢 Projeto Condomínio Transparente

## 🎯 Descrição do Projeto
O **Condomínio Transparente** é um sistema web desenvolvido como parte de um projeto acadêmico, com o objetivo de **melhorar a comunicação e a transparência na gestão condominial**.

A aplicação permite que moradores e administradores realizem login, cadastro e interajam em um ambiente digital que facilita o acesso a informações internas do condomínio.  
O sistema conta com um **frontend em React** e um **backend em Flask (Python)**, integrados por uma API REST.

---

## 🧩 Estrutura do Sistema

O sistema foi dividido em duas principais camadas:

- **Frontend (React):**
  - Interface web desenvolvida em React.js.
  - Responsável pela interação com o usuário.
  - Comunicação com o backend via requisições HTTP (fetch API).
  - Contém as páginas:
    - `Login.jsx`
    - `Register.jsx`
    - `Dashboard.jsx` (painel principal)
  
- **Backend (Flask - Python):**
  - API desenvolvida com Flask.
  - Responsável pelo gerenciamento de usuários e autenticação.
  - Utiliza **SQLite** como banco de dados local.
  - Arquivos principais:
    - `app.py`
    - `models.py`
    - `database.db`
    - `requirements.txt`

---

## 🛠️ Tecnologias Utilizadas

| Camada | Tecnologias |
|--------|--------------|
| **Frontend** | React.js, JavaScript, HTML5, CSS3, Bootstrap |
| **Backend** | Python, Flask, Flask-CORS, SQLite3 |
| **Outros** | API REST, Fetch API |

---

## ⚙️ Como Executar o Projeto

### 🔹 Pré-requisitos
Antes de rodar o projeto, certifique-se de ter instalado:

- [Node.js](https://nodejs.org)
- [Python 3.x](https://www.python.org)
- [Git](https://git-scm.com/)

---


### 🔹 1. Clonar o repositório

git clone https://github.com/seu-usuario/condominio-transparente.git
cd condominio-transparente



###🔹 2. Configurar o Backend (Flask)
Entre na pasta backend:
cd backend

Crie e ative um ambiente virtual (opcional, mas recomendado):

python -m venv venv
venv\Scripts\activate    # (Windows)
source venv/bin/activate # (Linux/Mac)

Instale as dependências:

pip install -r requirements.txt

Inicie o servidor Flask:

python app.py

O backend estará rodando em:

http://127.0.0.1:5000




###🔹 3. Configurar o Frontend (React)

Abra outro terminal, entre na pasta frontend:

cd ../frontend

Instale as dependências:

npm install

Rode o servidor de desenvolvimento:

npm start

O frontend estará disponível em:

http://localhost:3000

### 🧱 Estrutura de Pastas (Resumo)
PI2_2S_2025-main/
│
├── backend/
│   ├── app.py
│   ├── models.py
│   ├── database.db
│   ├── requirements.txt
│   └── ...
│
└── frontend/
    ├── src/
    │   ├── Login.jsx
    │   ├── Register.jsx
    │   ├── Dashboard.jsx
    │   └── ...
    ├── package.json
    └── ...

### 👩💻 Equipe de Desenvolvimento

Projeto desenvolvido por estudantes do curso de Bacharelado em Tecnologia da Informação, como parte da disciplina de Projeto Integrador II – 2º Semestre de 2025.

### 📚 Objetivos Acadêmicos

Aplicar conceitos de programação web full stack.

Integrar frontend (React) com backend (Flask).

Trabalhar com banco de dados relacional (SQLite).

Compreender o fluxo completo de uma aplicação cliente-servidor.

### 🚀 Possíveis Melhorias Futuras

Implementar autenticação JWT.

Criar dashboards administrativos com gráficos.

Adicionar envio de notificações aos moradores.

Migrar o banco de dados para MySQL ou PostgreSQL.

### 📄 Licença

Este projeto foi desenvolvido para fins educacionais e não possui fins comerciais
