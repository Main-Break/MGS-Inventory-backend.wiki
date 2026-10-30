# Testes Automatizados

```bash
python -m pytest
```

## Como os testes são organizados

A suíte roda contra um banco MySQL/MariaDB de teste real (a variável
`DB_NAME_TEST` do `.env`), não contra mocks. Essa escolha é proposital:
como o projeto fala direto com o SQL (sem ORM), testar contra um banco de
mentira escondido por trás de um mock daria falsa confiança, o que
interessa é saber que o SQL que roda em produção também funciona aqui.

Antes de cada teste, as tabelas do banco de teste são limpas
(`tests/conftest.py::clean_tables`), e o `TestClient` do FastAPI sobe a
aplicação completa, incluindo o mesmo processo de migração automática e
criação do gestor inicial que acontece em produção (`core.py::lifespan`).

| Arquivo | O que cobre |
|---|---|
| `tests/test_auth.py` | Login com senha certa, senha errada, usuário desativado, mensagem genérica para e-mail inexistente. |
| `tests/test_permissions.py` | Funcionário sem permissão recebe 403; gestor libera/retira permissão e o acesso muda na hora; funcionário nunca cadastra ou altera um gestor, mesmo com `users.create`/`users.status` liberado. |
| `tests/test_materials.py` | Criar, editar, mudar status (ativo → desativado → apagado), sigla duplicada. |
| `tests/test_itens.py` | Criar, editar, mudar status, label duplicado, material inexistente, busca por texto, `import_row` (cria, atualiza pelo SKU, sem SKU sempre cria), `find_by_sku`. |
| `tests/test_users.py` | Criar, e-mail duplicado, busca por nome, perfil próprio (`/me`), mudar status. |
| `tests/test_verifications.py` | Envio de foto sem modelo treinado responde 503, extensão inválida, listagem respeitando `verifications.view_all`, aprovação exigindo permissão. |
| `tests/test_calculo_peso.py` | Cada `shape` (bastão redondo, quadrado, tubo, chapa), ancorado na tabela oficial de pesos e medidas da MGS, dimensão faltando vira zero, formato desconhecido levanta erro. |
| `tests/test_divergencias.py` | Item sem peso/saldo do ERP não aparece; dentro da tolerância não aparece; acima da tolerância aparece com os campos calculados certos; ordenação pelo maior impacto em kg; item desativado não entra na fila. |

50 testes no total.

## Fixtures principais (`tests/conftest.py`)

- `client`: sobe a aplicação FastAPI de teste (`TestClient`), disparando o
  mesmo `lifespan` usado em produção.
- `manager_token`: token do gestor criado automaticamente pelo `lifespan`
  (as credenciais `ADMIN_EMAIL`/`ADMIN_PASSWORD` do `.env`).
- `employee_token`: token de um funcionário novo, sem nenhuma permissão
  extra, pronto para testar o comportamento de quem não é gestor.

## Por que isso importa para quem for continuar o projeto

Qualquer alteração em uma regra de permissão, numa validação de cadastro
ou no fluxo de login tem um teste correspondente que vai falhar se a
regra for quebrada sem querer. Antes de alterar `core.py`, qualquer
arquivo de `models/` ou as rotas de autenticação, rodar `python -m
pytest` é a forma mais rápida de saber se algo que já funcionava parou de
funcionar.
