# API de Segurança com Node.js

API REST com autenticação JWT e controle de permissões (ACL) desenvolvida em Node.js.

## 🚀 Funcionalidades

- **Autenticação JWT** - Login seguro com tokens
- **CRUD de Usuários** - Cadastro, listagem, edição e exclusão
- **CRUD de Roles** - Gerenciamento de papéis/funções
- **CRUD de Permissões** - Controle granular de permissões
- **Banco SQLite** - Banco de dados leve e rápido
- **Testes Automatizados** - Cobertura completa com Jest

## 📋 Pré-requisitos

- Node.js 18.15.0 ou superior
- npm ou yarn

## 🛠️ Instalação

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd seguranca-node
```

2. Instale as dependências:
```bash
npm install
```

3. Execute as migrações:
```bash
sequelize db:migrate
```

4. Inicie o servidor:
```bash
npm start
```

O servidor estará rodando em `http://localhost:3000`

## 🧪 Testes

Execute todos os testes:
```bash
npm test
```

Execute testes em modo watch:
```bash
npm run test:watch
```

## 📚 Endpoints

### Autenticação
- `POST /auth/login` - Login de usuário

### Usuários
- `POST /usuarios` - Cadastrar usuário
- `GET /usuarios` - Listar usuários
- `GET /usuarios/id/:id` - Buscar usuário por ID
- `PUT /usuarios/id/:id` - Atualizar usuário
- `DELETE /usuarios/:id` - Deletar usuário

### Roles
- `POST /roles` - Cadastrar role
- `GET /roles` - Listar roles
- `GET /roles/:id` - Buscar role por ID
- `PUT /roles/:id` - Atualizar role
- `DELETE /roles/:id` - Deletar role

### Permissões
- `POST /permissao` - Cadastrar permissão
- `GET /permissao` - Listar permissões
- `GET /permissao/:id` - Buscar permissão por ID
- `PUT /permissao/:id` - Atualizar permissão
- `DELETE /permissao/:id` - Deletar permissão

## 🗄️ Estrutura do Banco

### Tabelas
- **usuarios** - Dados dos usuários
- **roles** - Papéis/funções
- **permissoes** - Permissões específicas
- **produtos** - Produtos (exemplo)

## 🔧 Tecnologias

- **Node.js** - Runtime JavaScript
- **Express** - Framework web
- **Sequelize** - ORM para banco de dados
- **SQLite** - Banco de dados
- **JWT** - Autenticação
- **bcryptjs** - Criptografia de senhas
- **Jest** - Framework de testes
- **Supertest** - Testes de API

## 📁 Estrutura do Projeto

```
├── api/
│   ├── config/          # Configurações
│   ├── controllers/     # Controladores
│   ├── models/          # Modelos Sequelize
│   ├── routes/          # Rotas da API
│   ├── services/        # Lógica de negócio
│   └── index.js         # Servidor principal
├── tests/               # Testes automatizados
├── migrations/          # Migrações do banco
└── package.json
```

## 🔐 Segurança

- Senhas criptografadas com bcrypt
- Tokens JWT para autenticação
- Validação de dados de entrada
- Controle de acesso baseado em roles

## 📝 Licença

ISC License 