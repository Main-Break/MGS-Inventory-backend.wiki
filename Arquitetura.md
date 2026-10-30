# Arquitetura

O backend é uma única aplicação [FastAPI](https://fastapi.tiangolo.com/),
organizada em camadas, onde cada camada só pode conhecer as camadas
anteriores a ela. Essa regra é o que mantém o projeto fácil de entender: se
você está lendo um arquivo de uma camada, sabe exatamente onde procurar o
que ele usa (nas camadas antes dela) e onde procurar quem o usa (nas
camadas depois).

## Visão geral em camadas

```mermaid
flowchart TD
    DB[("database/\nDatabase: único lugar com SQL")]
    MODELS["models/\nDataUser, DataItem, DataMaterial,\nDataVerification, DataPermission"]
    CORE["core.py\n.env, objetos compartilhados,\nautenticação e permissões"]
    ROUTES["routes/\nAPI JSON (outros sistemas)"]
    VIEWS["views/ + templates/\nInterface web (uso humano)"]
    REGISTER["register.py\nregistra as rotas no app"]
    MAIN["main.py\nsobe o servidor"]

    DB --> MODELS --> CORE
    CORE --> ROUTES
    CORE --> VIEWS
    ROUTES --> REGISTER
    VIEWS --> REGISTER
    REGISTER --> MAIN
```

## Duas interfaces, uma base só

O ponto mais importante da arquitetura é este: **a API JSON e a interface
web não são dois projetos, são duas portas de entrada para a mesma base de
regras**.

```mermaid
flowchart LR
    subgraph Entrada
        API_CLIENT["Outro sistema\n(ex: o ERP da empresa)"]
        NAVEGADOR["Navegador\n(gestor ou funcionário)"]
    end

    subgraph "Aplicação FastAPI"
        ROUTES["routes/\n(JSON, header Authorization)"]
        VIEWS["views/\n(HTML, cookie de sessão)"]
        CORE["core.py\ncurrent_user, require_permission,\ncurrent_manager"]
        MODELS["models/\nregra de cada entidade"]
    end

    DB[(Banco de dados)]

    API_CLIENT -->|JSON| ROUTES
    NAVEGADOR -->|HTML| VIEWS
    ROUTES --> CORE
    VIEWS --> CORE
    CORE --> MODELS
    MODELS --> DB
```

Tanto uma rota da API quanto uma tela da interface web passam pela mesma
checagem de login e de permissão (`core.py`) e chamam o mesmo model. A
única diferença de verdade é a última linha de cada função: uma devolve um
JSON, a outra devolve uma página HTML. Isso significa que uma regra de
negócio ou de permissão nunca precisa ser escrita duas vezes.

Um exemplo concreto: o envio de uma foto para contagem é uma única função,
`core.py::create_verification_from_photo` (salva a foto, roda a IA, grava
a verificação). `routes/verifications.py::create_verification` (API) e
`views/verifications.py::create_verification_view` (interface web, tela
`/app/verificacoes/nova`) só chamam essa função e traduzem o resultado
para JSON ou para uma página — a regra em si existe num lugar só.

## Responsabilidade de cada camada

| Camada | Responsabilidade | Não faz |
|---|---|---|
| `database/database.py` | Executa comandos SQL (`INSERT`, `UPDATE`, `DELETE`, `SELECT`), com proteção contra SQL Injection. | Não sabe o que é um "usuário" ou um "item": só sabe tabela, coluna e valor. |
| `database/migrate.py` | Garante que o esquema do banco existe, sozinho, a cada subida do sistema. | Não decide o esquema, só aplica o que está em `database.sql`. |
| `models/` | Uma classe por tabela, com a regra de cada entidade: o que é obrigatório, o que não pode duplicar, como aplicar um soft delete. | Não sabe o que é HTTP, nem quem está logado. |
| `core.py` | Lê a configuração, cria as instâncias únicas dos models e da rede neural, define quem está logado (`current_user`), o que cada um pode fazer (`require_permission`) e monta o app FastAPI. | Não implementa regra de negócio de nenhuma entidade específica. |
| `routes/` | Uma rota por operação da API: valida a entrada (Pydantic), chama o model certo, traduz o resultado num código HTTP e num JSON. | Não decide se um e-mail pode repetir, isso é do model. |
| `views/` + `templates/` | Mesma ideia de `routes/`, mas a resposta é uma página HTML. | Não reimplementa nenhuma regra que já existe em `core.py` ou `models/`. |
| `register.py` | Liga todas as rotas (de `routes/` e `views/`) ao app FastAPI. | |
| `main.py` | Sobe o servidor (`uvicorn`). | |
| `CLI/cli.py` | Funções administrativas pelo terminal, direto nos models, sem passar pela API. Útil para manutenção no servidor. | Não tem autenticação própria: quem acessa o terminal do servidor já tem acesso total. |
| `util/calculo_peso.py` | Calcula o peso teórico de um item pela geometria e pela densidade do material (volume × densidade). | Não conhece banco, nem rota: é uma função pura, como `util/security.py`. |

## Padrões de projeto usados

Esses padrões aparecem porque resolveram um problema real do projeto, não
por serem "a forma certa" de se fazer. Vale entender o porquê de cada um:

- **Repository**: toda tabela é acessada só através da classe `Database`
  (`insert_table`, `update_table`, `delete_data`, `select_one`,
  `select_all`, `search_data`). Isso existe porque o projeto quer controlar
  exatamente qual SQL roda contra o banco (sem um ORM escondendo isso) e
  ainda assim não repetir a lógica de conexão, proteção contra SQL
  Injection e geração de id em cada tabela.
- **Dependency Injection**: o FastAPI injeta `current_user`,
  `require_permission("...")` e `current_manager` nas rotas via
  `Depends(...)`. A rota declara o que precisa ("preciso de um usuário
  logado com a permissão X"), sem saber como isso é verificado.
- **Factory de checagem de permissão**: `require_permission(permissão)`
  (em `core.py`) constrói a dependência certa na hora, a partir de uma
  string (ex: `"itens.create"`). Isso evita escrever uma função de checagem
  nova para cada permissão.
- **Controllers finos**: nenhuma rota, de nenhuma das duas interfaces,
  decide regra de negócio. Ela só recebe a entrada, chama o model, e
  traduz a resposta. Toda regra fica nos models, num lugar só.

## Autenticação: um token, dois jeitos de chegar

```mermaid
sequenceDiagram
    participant C as Cliente (API ou navegador)
    participant R as Rota (routes/ ou views/)
    participant Core as core.py
    participant DB as Banco

    C->>R: Requisição (header Authorization ou cookie)
    R->>Core: Depends(current_user)
    Core->>Core: extract_token() - header ou cookie
    Core->>Core: read_token() - valida o JWT
    Core->>DB: busca o usuário pelo id do token
    DB-->>Core: usuário (ou nada)
    Core-->>R: usuário logado, ou 401
```

`core.py::extract_token` é o único ponto do sistema que decide de onde vem
o token: primeiro tenta o header `Authorization: Bearer`, usado pela API;
se não tiver, tenta o cookie de sessão, usado pela interface web. A partir
daí, o resto do fluxo (ler o token, buscar o usuário, checar se está ativo)
é idêntico para as duas interfaces.

## Erros: JSON para quem integra, página para quem navega

Um erro de autenticação ou de permissão é tratado de forma diferente
dependendo de quem perguntou: a API sempre devolve um JSON
(`{"detail": "..."}`), para o sistema que está integrando conseguir tratar
a resposta; a interface web devolve uma página (redireciona para o login,
ou mostra uma página de erro), porque quem está do outro lado é uma
pessoa olhando o navegador. Essa decisão é tomada em um único lugar
(`core.py`, no tratador de exceções do FastAPI), olhando se a URL
pedida começa com `/app`.
