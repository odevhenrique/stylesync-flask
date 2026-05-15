# StyleSync — Painel de Gerenciamento

Sistema de gerenciamento de produtos e vendas para uma loja de moda, desenvolvido com **Flask** e **MongoDB**. O projeto abrange autenticação via JWT, operações CRUD completas, importação de vendas por CSV e uma interface web responsiva com Bootstrap.

## Funcionalidades

- **Autenticação** — Login com geração e validação de token JWT
- **Gestão de Produtos** — Criar, listar, buscar, atualizar e deletar produtos (CRUD completo)
- **Importação de Vendas** — Upload de arquivo CSV com validação de cada linha e relatório de erros
- **Dashboard** — Visão geral com totais de produtos e vendas
- **API REST** — Endpoints JSON protegidos por Bearer Token para integração externa
- **Testes Unitários** — Cobertura das funções utilitárias com pytest

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Backend | Python 3 · Flask 3.1 |
| Banco de dados | MongoDB · PyMongo 4.17 |
| Validação | Pydantic v2 |
| Autenticação | PyJWT 2.12 |
| Frontend | Jinja2 · Bootstrap 5.3 |
| Testes | pytest 9.0 |

## Estrutura do Projeto

```
python-flask/
├── app/
│   ├── __init__.py          # Factory da aplicação Flask
│   ├── decorators.py        # Decorator de autenticação JWT
│   ├── utils.py             # Funções utilitárias
│   ├── models/
│   │   ├── user.py          # Modelo de autenticação
│   │   ├── products.py      # Modelos de produto (Pydantic)
│   │   └── sale.py          # Modelo de venda
│   ├── routes/
│   │   └── main.py          # Todas as rotas (web + API)
│   └── templates/           # Templates Jinja2
├── tests/
│   └── test_utils.py        # Testes unitários
├── config.py                # Configuração via variáveis de ambiente
├── run.py                   # Ponto de entrada
├── requirements.txt
└── .env.example
```

## Como Executar

### Pré-requisitos

- Python 3.10+
- MongoDB rodando localmente na porta `27017`

### Instalação

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/stylesync-flask.git
cd stylesync-flask

# Crie e ative o ambiente virtual
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux/macOS

# Instale as dependências
pip install -r requirements.txt

# Configure as variáveis de ambiente
cp .env.example .env
# Edite o .env com suas configurações
```

### Executar a aplicação

```bash
python run.py
```

Acesse `http://localhost:5000` no navegador.

### Criar um usuário para login

Insira um documento diretamente no MongoDB:

```javascript
db.users.insertOne({ username: "admin", password: "senha123" })
```

> **Nota:** O projeto armazena senhas em texto simples intencionalmente, para manter o foco nos conceitos de Flask e JWT. Em produção, use hashing com `werkzeug.security`.

### Executar os testes

```bash
pytest
```

## API REST

As rotas a seguir retornam JSON e exigem autenticação via Bearer Token.

Obtenha o token fazendo `POST /login` pela interface web (armazenado na sessão) ou implemente a chamada diretamente:

| Método | Rota | Descrição | Auth |
|---|---|---|---|
| `POST` | `/produtos` | Criar produto (JSON) | Bearer Token |
| `GET` | `/produto/<id>` | Buscar produto por ID | — |
| `PUT` | `/produto/<id>` | Atualizar produto | Bearer Token |
| `DELETE` | `/produto/<id>` | Deletar produto | Bearer Token |

### Exemplo — Criar produto via API

```bash
curl -X POST http://localhost:5000/produtos \
  -H "Authorization: Bearer SEU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Camiseta Básica", "price": 59.90, "stock": 100}'
```

## Formato do CSV de Vendas

O arquivo CSV deve conter as seguintes colunas:

```csv
sale_date,product_id,quantity,total_value
2024-01-15,64f1a2b3c4d5e6f7a8b9c0d1,2,119.80
```

| Campo | Tipo | Formato |
|---|---|---|
| `sale_date` | Data | `YYYY-MM-DD` |
| `product_id` | String | ObjectId válido do MongoDB |
| `quantity` | Inteiro | — |
| `total_value` | Decimal | — |

## Licença

MIT
