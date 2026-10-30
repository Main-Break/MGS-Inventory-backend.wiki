# Diagrama de Classes

Este diagrama mostra as classes principais do backend e como elas se
relacionam. Não é um diagrama de classes completo (não entra em schemas de
validação, que são muitos e simples), e sim um mapa das classes que
concentram a lógica do sistema.

## Classes de acesso ao banco (`database/` e `models/`)

```mermaid
classDiagram
    class Database {
        -_host: str
        -_port: int
        -_user: str
        -_password: str
        -_database: str
        +connect() Connection
        +cmd(command, params, fetch) tuple
        +check_names(names) void
        +insert_table(table, columns, values) tuple
        +update_table(table, columns, values, where_column, where_value) tuple
        +delete_data(table, where_column, where_value) tuple
        +select_one(table, where_column, where_value) tuple
        +select_all(table, where_column, where_value, order_by, descending) tuple
        +search_data(table, columns, term, order_by) tuple
    }

    class DataUser {
        +TABLE = "users"
        +find_by_id(user_id) tuple
        +find_by_email(email) tuple
        +create(name, email, password_hash, role) tuple
        +list_all() tuple
        +search(term) tuple
        +update(user_id, name, email, password_hash) tuple
        +set_status(user_id, status) tuple
        +set_role(user_id, role) tuple
        +has_manager() bool
    }

    class DataMaterial {
        +TABLE = "materials"
        +find_by_id(material_id) tuple
        +find_by_code(code) tuple
        +create(data) tuple
        +update(material_id, data) tuple
        +set_status(material_id, status) tuple
        +list_all() tuple
        +search(term) tuple
    }

    class DataItem {
        +TABLE = "itens"
        +UNIQUE_COLUMNS: dict
        +TOLERANCIA_DIVERGENCIA = 0.05
        +find_by_id(item_id) tuple
        +find_by_sku(sku) tuple
        +find_by_barcode(barcode) tuple
        +check_duplicate(data, item_id) str
        +clean(data) dict
        +create(data) tuple
        +update(item_id, data) tuple
        +set_status(item_id, status) tuple
        +list_all() tuple
        +search(term) tuple
        +import_row(data) tuple
        +list_with_divergence() tuple
    }

    class DataVerification {
        +TABLE = "verifications"
        +find_by_id(verification_id) tuple
        +create(user_id, item_id, photo_filename, detections_json) tuple
        +list_all() tuple
        +list_by_user(user_id) tuple
        +approve(verification_id, approved) tuple
    }

    class DataPermission {
        +TABLE = "user_permissions"
        +PERMISSIONS: dict
        +list_by_user(user_id) tuple
        +grant(user_id, permission) tuple
        +revoke(user_id, permission) tuple
    }

    Database <|-- DataUser
    Database <|-- DataMaterial
    Database <|-- DataItem
    Database <|-- DataVerification
    Database <|-- DataPermission

    DataItem --> DataMaterial : material_id
    DataVerification --> DataUser : user_id
    DataVerification --> DataItem : item_id
    DataPermission --> DataUser : user_id
```

Todas as classes de `models/` herdam de `Database` e usam só os métodos
genéricos dela. Nenhuma escreve um `SELECT`, `INSERT`, `UPDATE` ou `DELETE`
na mão, isso é proposital: é o que garante que toda consulta passa pela
mesma proteção contra SQL Injection (ver [Segurança](Seguranca)).

Toda função pública de um model devolve uma tupla `(sucesso, dado)`: se
`sucesso` é `True`, `dado` é o registro ou a lista pedida; se é `False`,
`dado` é uma mensagem de erro já pronta para ser mostrada a quem usou o
sistema.

`import_row` cria ou atualiza um item pelo SKU (upsert, usado pela
importação de planilha, ver [Interface Web](Interface-Web)).
`list_with_divergence` compara o peso teórico do estoque com o saldo do
ERP e devolve os itens acima da tolerância, ordenados pelo maior impacto
em quilos (fila de divergências).

## Cálculo de peso (`util/calculo_peso.py`)

Função pura, sem banco nem rotas, igual `util/security.py`:

```mermaid
classDiagram
    class calculo_peso_py {
        <<módulo>>
        +SHAPES: list
        +peso_kg(shape, density_g_cm3, height_cm, width_cm, length_cm) float
    }
```

`peso_kg` calcula o volume (uma fórmula por `shape`: bastão redondo,
bastão quadrado, tubo ou chapa — ver [Banco de Dados](Banco-de-Dados)) e
multiplica pela densidade do material. Validado em teste contra a tabela
oficial de pesos e medidas da MGS. Usado tanto pela rota auxiliar `GET
/app/itens/calcular-peso` (botão "Calcular peso" do formulário) quanto
pelo `seed_data.py`, para os pesos de exemplo não serem digitados à mão.

## Reconhecimento por IA (`neural/`)

```mermaid
classDiagram
    class Neural {
        -_model_path: str
        -_model
        +is_available() bool
        +load_model() Model
        +count_items(image_path) list
    }

    class ModelUnavailableError {
        <<exception>>
    }

    class Train {
        +dataset_path: str
        +train(...) void
    }

    Neural ..> ModelUnavailableError : levanta se o modelo não existe
```

`Neural.count_items` é o que transforma uma foto numa lista de detecções
(`[{"label": "...", "count": N, "confidence": 0.9}]`). Enquanto o arquivo
do modelo treinado não existir no caminho configurado, qualquer chamada
levanta `ModelUnavailableError`, e a rota correspondente responde `503`.
Essa parte está fora do escopo desta entrega (ver [Pendências e Próximos
Passos](Pendencias-e-Proximos-Passos)).

## Camada de acesso e permissões (`core.py`)

`core.py` não é uma classe, é um módulo com funções e os objetos
compartilhados pelo projeto inteiro. O diagrama abaixo mostra como as
funções de acesso se encaixam:

```mermaid
classDiagram
    class core_py {
        <<módulo>>
        +config: Config
        +users: DataUser
        +itens: DataItem
        +materials: DataMaterial
        +verifications: DataVerification
        +permissions: DataPermission
        +neural: Neural
        +extract_token(request, credentials) str
        +current_user(request, credentials) dict
        +current_manager(user) dict
        +user_permissions(user) list
        +has_permission(user, permission) bool
        +require_permission(permission) Callable
        +web_context(user, extra) dict
        +create_verification_from_photo(user, item_id, filename, content) tuple
    }

    class Config {
        +DATABASE: dict
        +JWT_SECRET: str
        +ADMIN_EMAIL: str
        +ADMIN_PASSWORD: str
        +...
    }

    core_py --> Config : lê o .env
    core_py --> DataUser
    core_py --> DataItem
    core_py --> DataMaterial
    core_py --> DataVerification
    core_py --> DataPermission
    core_py --> Neural
```

`require_permission(permission)` é uma fábrica: dado o nome de uma
permissão (ex: `"materials.edit"`), ela devolve uma função pronta para ser
usada como dependência do FastAPI em qualquer rota, de `routes/` ou de
`views/`.

`create_verification_from_photo` centraliza a regra de salvar a foto,
rodar `Neural.count_items` e gravar a verificação. É chamada tanto por
`routes/verifications.py::create_verification` (API JSON) quanto por
`views/verifications.py::create_verification_view` (interface web), para
a regra não existir em dois lugares.
