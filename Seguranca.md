# Segurança

Como os dados cadastrados (usuários, estoque, fotos) são sensíveis, a
segurança não foi tratada como um detalhe de implementação: é uma das
regras que o projeto não abre mão em nenhuma entrega.

## Proteção contra SQL Injection

Todo SQL do projeto está em `database/database.py`, e segue duas regras
sem exceção:

1. **Valores sempre vão como parâmetro.** Nenhum dado digitado por um
   usuário é colocado diretamente no texto do comando SQL. Todo valor usa
   `%s` e é passado separadamente para o driver do banco, que trata o
   escape corretamente.
2. **Nomes de tabela e coluna passam por `check_names`.** Como nome de
   tabela e coluna não podem ir como parâmetro (`%s` só funciona para
   valores), e uma consulta genérica como `select_all(table, ...)`
   recebe esses nomes como texto, a função `check_names` recusa qualquer
   nome que não seja só letras, números e `_`. Um espaço, aspas, ponto e
   vírgula ou qualquer outro caractere faz a chamada falhar antes de
   montar o SQL.

Na prática, isso significa que mesmo as funções mais genéricas da classe
`Database` (`select_all`, `search_data`, que recebem nome de tabela e
coluna dinamicamente) não abrem brecha: o valor é sempre parâmetro, o nome
é sempre validado.

## Senhas

Guardadas com **PBKDF2-HMAC-SHA256**, com salt aleatório por senha e
600.000 iterações (a recomendação atual da OWASP para esse algoritmo). O
formato salvo no banco é `salt$hash`, nunca a senha em texto puro, nem um
hash sem salt.

A comparação da senha informada no login usa `hmac.compare_digest`, que
leva sempre o mesmo tempo para comparar, independente de onde a diferença
aparece. Isso evita um ataque de temporização (medir o tempo de resposta
para adivinhar a senha caractere por caractere).

## Autenticação (token)

O login devolve um token JWT, assinado com uma chave secreta
(`JWT_SECRET`, configurada no `.env`, nunca no código). O token expira em
8 horas. A cada requisição, o usuário é buscado de novo no banco (nunca
confiando só no conteúdo do token), então uma conta desativada perde o
acesso imediatamente, mesmo com um token ainda válido.

O mesmo token funciona nas duas interfaces do sistema: como header
`Authorization: Bearer` na API, ou como cookie `httponly` na interface
web (ver [Interface Web](Interface-Web)). O cookie `httponly` não pode ser
lido por JavaScript no navegador, o que reduz o risco de um ataque de XSS
roubar a sessão de alguém.

## Permissões

O sistema tem dois papéis: `gestor` (acesso total) e `funcionario`
(acesso básico, mais o que for liberado). As permissões liberáveis são:

| Permissão | O que libera |
|---|---|
| `users.create` | Cadastrar usuários (menos gestor) |
| `users.list` | Listar e buscar usuários |
| `users.status` | Ativar, desativar e apagar usuários (menos gestor) |
| `materials.create` | Cadastrar materiais |
| `materials.edit` | Editar materiais |
| `materials.status` | Ativar, desativar e apagar materiais |
| `itens.create` | Cadastrar itens |
| `itens.edit` | Editar itens |
| `itens.status` | Ativar, desativar e apagar itens |
| `verifications.view_all` | Ver as verificações de todos os usuários |
| `verifications.approve` | Aprovar e reprovar verificações |

Duas regras não têm exceção, mesmo com permissão liberada:

- Um funcionário **nunca** cadastra ou altera um gestor, mesmo tendo
  `users.create` ou `users.status`.
- Só um gestor libera e retira permissões. Essa ação não pode ser
  delegada por permissão (ver `current_manager` em `core.py`).

A permissão é lida do banco a cada requisição, nunca gravada no token.
Isso significa que liberar ou retirar uma permissão vale imediatamente,
sem o usuário precisar logar de novo.

## Identificadores (ids)

Todo id é um UUID-4, gerado pelo próprio banco de acesso
(`database/database.py::insert_table`) no momento do cadastro. Como não
segue uma sequência numérica previsível, não é possível adivinhar o id de
outro registro tentando um número vizinho (o que seria possível com um id
autoincrementado comum, ex: `1`, `2`, `3`...).

## Dados sensíveis no ambiente

Toda configuração sensível (senha do banco, chave do token, senha do
gestor inicial) fica no arquivo `.env`, que nunca é versionado no
repositório (está no `.gitignore`). O que é versionado é o
`.env.example`, com valores de exemplo, nunca os reais.
