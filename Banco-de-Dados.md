# Banco de Dados

O sistema usa MySQL ou MariaDB, sem ORM. Todo SQL do projeto fica
concentrado em um único arquivo, `database/database.py` (ver
[Arquitetura](Arquitetura) e [Segurança](Seguranca)). O esquema completo
das tabelas fica em `database/database.sql`, que é a fonte única de
verdade: não existem arquivos soltos de migração incremental
(`update_2.sql`, `update_3.sql`...) que alguém precisaria lembrar de rodar
à mão.

## Diagrama entidade-relacionamento

```mermaid
erDiagram
    USERS ||--o{ USER_PERMISSIONS : "tem permissões extras"
    USERS ||--o{ VERIFICATIONS : "envia"
    MATERIALS ||--o{ ITENS : "é o material de"
    ITENS ||--o{ VERIFICATIONS : "é conferido em"

    USERS {
        char_36 id PK
        varchar name
        varchar email
        varchar password_hash
        enum role "gestor ou funcionario"
        enum status "active, disable ou deleted"
        datetime created_at
        datetime updated_at
    }

    USER_PERMISSIONS {
        char_36 id PK
        char_36 user_id FK
        varchar permission
        datetime created_at
    }

    MATERIALS {
        char_36 id PK
        varchar code "sigla: PEAD, PP, POM..."
        varchar name
        decimal density "g/cm3"
        text description
        enum status
        datetime created_at
        datetime updated_at
    }

    ITENS {
        char_36 id PK
        varchar name
        text description
        varchar label "classe que a IA devolve"
        varchar sku
        varchar barcode
        varchar brand
        varchar category
        char_36 material_id FK
        varchar unit
        enum shape "bastao_redondo, bastao_quadrado, tubo ou chapa"
        decimal weight_kg "peso unitario, calculado ou manual"
        decimal height_cm
        decimal width_cm
        decimal length_cm
        int stock_quantity "peças"
        decimal stock_kg_erp "saldo em kg do ERP, para o batimento"
        int min_stock
        varchar location
        enum status
        datetime created_at
        datetime updated_at
    }

    VERIFICATIONS {
        char_36 id PK
        char_36 user_id FK
        char_36 item_id FK
        varchar photo_filename
        json detections
        tinyint approved "NULL até ser avaliado"
        datetime created_at
    }
```

## Padrões usados em todas as tabelas

- **`id`**: um UUID-4 (`CHAR(36)`), gerado pela classe `Database` no
  momento do `insert`. Como o id não segue uma sequência numérica, não é
  possível adivinhar o id de outro registro tentando um número vizinho.
- **`status`**: `active`, `disable` ou `deleted`. "Apagar" um registro
  nunca remove a linha de fato, o status vira `deleted` (soft delete). Isso
  existe porque o histórico de verificações precisa continuar íntegro
  mesmo que o item ou usuário envolvido tenha sido removido depois.
- **`created_at` / `updated_at`**: preenchidos pelo próprio banco
  (`DEFAULT CURRENT_TIMESTAMP` e `ON UPDATE CURRENT_TIMESTAMP`), ninguém
  precisa setar isso na aplicação.

## Migração automática

Até uma versão anterior deste projeto, o esquema era aplicado à mão
(`mariadb -u usuario -p banco < database/database.sql`) em cada ambiente
novo. Esse tipo de passo manual já causou incidente real em outros
projetos da mesma natureza: alguém esquece de rodar o arquivo, e uma
tabela ou coluna nova simplesmente não existe quando o sistema entra em
produção.

```mermaid
sequenceDiagram
    participant Main as main.py
    participant Core as core.py (lifespan)
    participant Migrate as database/migrate.py
    participant SQL as database.sql
    participant DB as Banco de dados

    Main->>Core: sobe o servidor
    Core->>Migrate: apply_schema()
    Migrate->>SQL: lê o arquivo inteiro
    Migrate->>DB: executa cada comando\n(CREATE TABLE IF NOT EXISTS)
    DB-->>Migrate: ok (tabela já existia ou foi criada)
    Core->>Core: cria o gestor inicial, se não existir nenhum
    Core-->>Main: aplicação pronta para receber requisições
```

Como todo comando de criação de tabela usa `IF NOT EXISTS`, rodar o
arquivo de novo num banco que já tem as tabelas não causa erro nem
duplica nada. Por isso é seguro chamar essa função em toda subida do
sistema, sem precisar saber de antemão se é a primeira vez.

Se, no futuro, uma tabela já existente precisar de uma coluna nova, quem
alterar `database.sql` deve acrescentar também o `ALTER TABLE` necessário
no mesmo arquivo (o `CREATE TABLE IF NOT EXISTS` não altera uma tabela que
já existe). O arquivo continua sendo a representação completa e atual do
banco, nunca um histórico de passos para montar. Foi exatamente assim que
`shape` e `stock_kg_erp` entraram em `itens`: `database.sql` tem o `CREATE
TABLE` já com as colunas (schema consolidado) e, logo depois, um `ALTER
TABLE itens ADD COLUMN IF NOT EXISTS ...` para quem já tinha a tabela
criada sem elas.

## Geometria do item (`shape`)

`height_cm`/`width_cm`/`length_cm` são lidos de um jeito diferente
conforme o `shape` do item, usado pelo cálculo de peso (ver [Interface
Web](Interface-Web) e `util/calculo_peso.py`):

| `shape` | `width_cm` | `height_cm` | `length_cm` |
|---|---|---|---|
| `bastao_redondo` | diâmetro | (não usado) | comprimento |
| `bastao_quadrado` | (não usado) | lado | comprimento |
| `tubo` | diâmetro externo | diâmetro interno | comprimento |
| `chapa` | largura | espessura | comprimento |

## Batimento por peso

`weight_kg` é o peso unitário (calculado pela geometria, ou digitado à
mão) e `stock_kg_erp` é o saldo em quilos vindo do ERP (digitado ou
importado por CSV). O peso teórico do estoque é `stock_quantity *
weight_kg`; quando ele diverge de `stock_kg_erp` em mais de 5%, o item
aparece na fila de divergências (`models/itens.py::list_with_divergence`,
`TOLERANCIA_DIVERGENCIA`). Nenhum desses dois campos é obrigatório: um
item sem `weight_kg` ou sem `stock_kg_erp` simplesmente não entra no
cálculo.
