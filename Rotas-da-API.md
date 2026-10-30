# Rotas da API

Esta é a API JSON, pensada para outros sistemas consumirem (por exemplo, o
ERP da empresa). Documentação interativa (Swagger) disponível em
`/docs` quando o servidor está no ar.

Essas rotas continuam com os nomes em inglês (`/users`, `/materials`,
`/itens`, `/verifications`), por serem um contrato externo já em uso. A
interface web (ver [Interface Web](Interface-Web)) usa os mesmos nomes em
português (`/app/usuarios`, `/app/materiais`, `/app/verificacoes`), mas é
uma segunda porta de entrada para as mesmas regras, não uma API diferente.

## Autenticação

`POST /auth/login` recebe e-mail e senha e devolve um token:

```json
{ "access_token": "...", "token_type": "bearer" }
```

Todas as rotas abaixo, exceto `/health` e `/auth/login`, exigem o header:

```
Authorization: Bearer <access_token>
```

O token vale por 8 horas. Se a conta do usuário for desativada, o acesso é
perdido imediatamente na próxima requisição (o usuário é sempre
revalidado no banco, nunca só no conteúdo do token).

## Usuários

| Rota | Permissão | Descrição |
|---|---|---|
| `POST /users` | `users.create` | Cadastra um usuário. Só um gestor cadastra outro gestor. |
| `GET /users?q=` | `users.list` | Lista e busca usuários por nome ou e-mail. |
| `GET /users/me` | logado | Dados e permissões do próprio usuário. |
| `PUT /users/me` | logado | Edita nome, e-mail e senha do próprio usuário. |
| `PATCH /users/{id}/status?new_status=` | `users.status` | Ativa, desativa ou apaga (soft delete) um usuário. Só um gestor altera outro gestor. |
| `GET /users/permissions/available` | logado | Lista todas as permissões que existem e podem ser liberadas. |
| `GET /users/{id}/permissions` | só gestor | Permissões já liberadas para um usuário. |
| `POST /users/{id}/permissions/{permissão}` | só gestor | Libera uma permissão. |
| `DELETE /users/{id}/permissions/{permissão}` | só gestor | Retira uma permissão. |

## Materiais

| Rota | Permissão | Descrição |
|---|---|---|
| `POST /materials` | `materials.create` | Cadastra um material (sigla, nome, densidade). |
| `GET /materials?q=` | logado | Lista e busca materiais por sigla ou nome. |
| `GET /materials/{id}` | logado | Detalhe de um material. |
| `PUT /materials/{id}` | `materials.edit` | Edita um material. |
| `PATCH /materials/{id}/status?new_status=` | `materials.status` | Ativa, desativa ou apaga um material. |

## Itens

| Rota | Permissão | Descrição |
|---|---|---|
| `POST /itens` | `itens.create` | Cadastra um item do estoque. |
| `GET /itens?q=` | logado | Lista e busca itens por nome, label, SKU ou código de barras. |
| `GET /itens/{id}` | logado | Detalhe de um item. |
| `PUT /itens/{id}` | `itens.edit` | Edita um item. |
| `PATCH /itens/{id}/status?new_status=` | `itens.status` | Ativa, desativa ou apaga um item. |

O corpo de `POST`/`PUT /itens` aceita também `shape` (`bastao_redondo`,
`bastao_quadrado`, `tubo` ou `chapa`) e `stock_kg_erp` (saldo em quilos do
ERP), usados no cálculo de peso e no batimento (ver [Banco de
Dados](Banco-de-Dados)). Só a interface web tem as rotas de
calcular-peso, importar e exportar por CSV, por serem auxiliares de tela,
não parte do contrato da API (ver [Interface Web](Interface-Web)).

## Verificações

| Rota | Permissão | Descrição |
|---|---|---|
| `POST /verifications` | logado | Envia uma foto (`file`, `item_id` opcional) para contagem pela IA. Responde `503` sem modelo treinado. |
| `GET /verifications` | logado | Lista as próprias verificações, ou todas com `verifications.view_all`. |
| `GET /verifications/{id}` | logado | Detalhe de uma verificação (a própria, ou qualquer uma com `verifications.view_all`). |
| `PATCH /verifications/{id}/approve?approved=` | `verifications.approve` | Aprova ou reprova uma verificação. |

## Permissões disponíveis

A lista completa, com a descrição de cada uma, está em
`models/permissions.py::DataPermission.PERMISSIONS` e também pode ser
consultada em tempo real por `GET /users/permissions/available`. O gestor
sempre pode tudo, uma permissão liberada é sempre para um funcionário.

## Rota de saúde

`GET /health` não exige autenticação e devolve `{"status": "ok"}`, para
sistemas de monitoramento confirmarem que a API está no ar.
