# Interface Web

Dashboard, cadastros e listagens, no prefixo `/app`, servidos pelo mesmo
processo FastAPI da API JSON (sem um projeto de front-end separado). A API
JSON continua existindo normalmente para outros sistemas consumirem; a
interface web é uma segunda porta de entrada para as mesmas regras (ver
[Arquitetura](Arquitetura)).

## Como a sessão funciona

```mermaid
sequenceDiagram
    participant U as Usuário (navegador)
    participant V as views/auth.py
    participant Core as core.py

    U->>V: POST /app/login (e-mail, senha)
    V->>Core: verifica senha, gera o token (JWT)
    V->>U: grava o token num cookie httponly\ne redireciona para o dashboard
    U->>Core: próximas requisições (cookie enviado automaticamente)
    Core->>Core: extract_token() encontra o cookie
    Core-->>U: acesso liberado, igual a quem usa a API
```

O cookie de sessão expira em 8 horas, o mesmo tempo de vida do token usado
pela API. `POST /app/logout` apaga o cookie e volta para a tela de login.

## Telas disponíveis

| Tela | Rota | Quem acessa |
|---|---|---|
| Login | `/app/login` | Qualquer um |
| Dashboard | `/app` | Qualquer usuário logado |
| Meu perfil | `/app/me` | Qualquer usuário logado |
| Lista de usuários | `/app/users` | `users.list` |
| Novo usuário | `/app/users/novo` | `users.create` |
| Permissões de um usuário | `/app/users/{id}/permissoes` | Só gestor |
| Lista de materiais | `/app/materials` | Qualquer usuário logado |
| Novo / editar material | `/app/materials/novo`, `/app/materials/{id}/editar` | `materials.create` / `materials.edit` |
| Lista de itens | `/app/itens` | Qualquer usuário logado |
| Novo / editar item | `/app/itens/novo`, `/app/itens/{id}/editar` | `itens.create` / `itens.edit` |
| Lista de verificações | `/app/verifications` | Qualquer usuário logado (próprias, ou todas com `verifications.view_all`) |

Em cada listagem, os botões de ação (editar, ativar/desativar, liberar
permissão) só aparecem para quem tem a permissão correspondente. Isso é
só uma questão de usabilidade: a permissão de verdade é sempre checada de
novo no servidor, então mesmo que alguém monte a URL manualmente sem ter
a permissão, a ação é bloqueada.

## O que acontece quando dá erro

- Sem estar logado: a tela redireciona para `/app/login`.
- Logado, mas sem a permissão necessária: aparece uma página de erro com a
  mensagem (`403: Você não tem permissão para fazer isso.`).
- Dado inválido num formulário (ex: sigla de material repetida): o
  formulário é mostrado de novo, com a mensagem de erro e os dados já
  preenchidos.

## Decisões de escopo

Duas coisas que a interface web **não faz**, de propósito:

- **Editar o cadastro de outro usuário.** A API também não tem essa rota
  (só `PUT /users/me`, cada usuário edita a si mesmo), então a tela não
  inventa uma permissão que o backend não suporta. O gestor consegue
  ativar, desativar, apagar e gerenciar as permissões de qualquer usuário,
  só não troca o nome ou e-mail de outra pessoa.
- **Enviar foto para contagem.** Essa ação é pensada para o dispositivo
  que tira a foto (celular, por exemplo), não para o navegador do
  computador. A tela web só lista e aprova o que já foi enviado pela API.

Mais detalhes em [Pendências e Próximos Passos](Pendencias-e-Proximos-Passos).
