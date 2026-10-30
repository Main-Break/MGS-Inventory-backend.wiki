# Como Rodar o Projeto

## Pré-requisitos

- Python 3.11 ou mais novo.
- Um servidor MySQL ou MariaDB (local ou de rede).

## Passo a passo

### 1. Clonar e preparar o ambiente Python

```bash
git clone https://github.com/Main-Break/MGS-Inventory-backend.git
cd MGS-Inventory-backend

python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

A última linha do `requirements.txt` (`ultralytics`) é a biblioteca do
modelo de IA. Ela é pesada (traz o PyTorch) e só é necessária para treinar
ou rodar o reconhecimento de verdade. Sem ela instalada, o restante do
sistema funciona normalmente, só a rota de envio de foto responde `503`
(ver [Pendências e Próximos Passos](Pendencias-e-Proximos-Passos)).

### 2. Criar o usuário e os bancos no MySQL/MariaDB

Só é preciso criar o usuário e os bancos vazios, as tabelas são criadas
sozinhas na primeira subida (ver [Banco de Dados](Banco-de-Dados)):

```sql
CREATE USER IF NOT EXISTS 'inventario'@'localhost' IDENTIFIED BY 'escolha-uma-senha';
CREATE DATABASE IF NOT EXISTS inventario CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE IF NOT EXISTS inventario_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON inventario.* TO 'inventario'@'localhost';
GRANT ALL PRIVILEGES ON inventario_test.* TO 'inventario'@'localhost';
FLUSH PRIVILEGES;
```

(`inventario_test` é usado só pelos testes automatizados, ver [Testes
Automatizados](Testes).)

### 3. Configurar o `.env`

```bash
cp .env.example .env
```

Preencha pelo menos:

| Variável | O que é |
|---|---|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | Conexão com o banco principal |
| `DB_NAME_TEST` | Banco usado pelos testes automatizados |
| `JWT_SECRET` | Chave de assinatura do token. Gere com `python -c "import secrets; print(secrets.token_urlsafe(32))"` |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Credenciais do gestor criado automaticamente na primeira subida |

### 4. Subir o servidor

```bash
python main.py
```

- API JSON e documentação interativa: `http://localhost:8000/docs`
- Interface web: `http://localhost:8000/app`

Na primeira subida, o esquema do banco é criado sozinho, e um usuário
gestor é criado com o `ADMIN_EMAIL` e `ADMIN_PASSWORD` do `.env`.

### 5. Dados de exemplo (opcional)

```bash
python seed_data.py
```

Popula materiais e itens reais da MGS (densidades da tabela oficial,
nomes e dimensões de bastões/chapas do catálogo), funcionários de
exemplo e algumas verificações, incluindo duas divergências de peso de
propósito, só para ver as telas com dado de verdade. Não é parte do
sistema (não é importado por nenhum outro arquivo), pode rodar quantas
vezes quiser: o que já existe é ignorado, nada duplica.

### 6. Funções administrativas pelo terminal

```bash
python -m CLI.cli
```

Dá acesso direto aos models (usuários, itens, materiais, verificações,
treino do modelo), sem passar pela autenticação da API. Pensado para uso
no próprio servidor, por quem já tem acesso a ele.

## Alternativa: rodar com Docker

```bash
cp .env.example .env    # preencha, incluindo DB_ROOT_PASSWORD
docker compose up -d --build
```

`docker-compose.yml` sobe dois containers isolados: a aplicação e um
MariaDB próprio (`DB_HOST=db` já é setado automaticamente pelo compose).
Útil para testar num ambiente igual ao de produção, sem instalar Python
nem MariaDB na máquina. Mais detalhes de um deploy real em [Deploy](Deploy).

## Variável de ambiente para outro front-end

`FRONTEND_ORIGIN` libera, no CORS, outro endereço que queira consumir a
API JSON (por exemplo, um painel em outro domínio). A interface web deste
projeto (`/app`) não depende dessa variável, porque roda no mesmo
processo e porta da API.
