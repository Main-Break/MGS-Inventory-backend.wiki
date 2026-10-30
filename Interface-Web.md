# Interface Web

Dashboard, cadastros, listagens e gráficos, no prefixo `/app`, servidos pelo
mesmo processo FastAPI da API JSON (sem um projeto de front-end separado). A
API JSON continua existindo normalmente para outros sistemas consumirem (e
continua com os nomes em inglês, por ser contrato externo); a interface web
é uma segunda porta de entrada para as mesmas regras, com rotas em
português (ver [Arquitetura](Arquitetura)).

Visual em Bootstrap 5 + Bootstrap Icons + Chart.js, todos vendorizados
(baixados uma vez, servidos localmente em `static/vendor/`, sem CDN e sem
passo de build), seguindo o mesmo layout já validado no front em React do
projeto (sidebar clara, navbar, tabelas `striped/hover`, badges de status).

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

## Sidebar

Menu lateral com submenus (expandem sozinhos conforme a página atual):

- **Dashboard** (`/app`)
- **Catálogo**: Materiais, Itens
- **Verificações**: Todas, Nova verificação, Divergências
- **Usuários**

## Telas disponíveis

| Tela | Rota | Quem acessa |
|---|---|---|
| Login | `/app/login` | Qualquer um |
| Dashboard (com gráficos) | `/app` | Qualquer usuário logado |
| Meu perfil | `/app/me` | Qualquer usuário logado |
| Lista de usuários | `/app/usuarios` | `users.list` |
| Novo usuário | `/app/usuarios/novo` | `users.create` |
| Permissões de um usuário | `/app/usuarios/{id}/permissoes` | Só gestor |
| Lista de materiais | `/app/materiais` | Qualquer usuário logado |
| Novo / editar material | `/app/materiais/novo`, `/app/materiais/{id}/editar` | `materials.create` / `materials.edit` |
| Lista de itens | `/app/itens` | Qualquer usuário logado |
| Novo / editar item (com cálculo de peso) | `/app/itens/novo`, `/app/itens/{id}/editar` | `itens.create` / `itens.edit` |
| Importar itens por CSV | `/app/itens/importar` | `itens.create` |
| Exportar itens em CSV | `/app/itens/exportar` | Qualquer usuário logado |
| Fila de divergências | `/app/divergencias` | Qualquer usuário logado |
| Lista de verificações | `/app/verificacoes` | Qualquer usuário logado (próprias, ou todas com `verifications.view_all`) |
| Nova verificação | `/app/verificacoes/nova` | Qualquer usuário logado |
| Relatório de uma verificação | `/app/verificacoes/{id}` | Dono da verificação, ou quem tem `verifications.view_all` |

Em cada listagem, os botões de ação (editar, ativar/desativar, liberar
permissão) só aparecem para quem tem a permissão correspondente. Isso é
só uma questão de usabilidade: a permissão de verdade é sempre checada de
novo no servidor, então mesmo que alguém monte a URL manualmente sem ter
a permissão, a ação é bloqueada. Ações de apagar, desativar e reprovar
pedem confirmação num modal genérico (`templates/base.html` +
`static/js/app.js`), reaproveitado em todas as telas.

## Nova verificação: três métodos, uma regra só

`GET /app/verificacoes/nova` mostra três cards, auto-explicativos, sem
precisar de tutorial:

- **Selecionar item**: escolhe o item numa lista, a IA conta pela foto.
- **Escanear código de barras**: a câmera lê o código (`BarcodeDetector`,
  API nativa do navegador — Chrome/Edge, sem biblioteca externa) e
  identifica o item sozinha, depois a foto conta. Sem suporte no
  navegador, a tela avisa e sugere o método manual.
- **Só a foto**: sem informar o item, a IA identifica e conta tudo pela
  foto.

Os três terminam no mesmo `POST /app/verificacoes/nova`, que usa a mesma
função (`core.py::create_verification_from_photo`) chamada pela rota da
API (`POST /verifications`) — salva a foto, roda a IA, grava na tabela
`verifications`. O método escolhido muda só o que foi preenchido antes do
envio, nunca o formato do registro gravado.

## Relatório de verificação

`GET /app/verificacoes/{id}`: dados completos à esquerda (quem enviou,
total de peças contadas, status, tabela de itens reconhecidos pela IA com
label/contagem/confiança, botões de aprovar/reprovar quando pendente) e a
foto, grande, à direita, como evidência.

## Batimento por peso e fila de divergências

No formulário de item, a seção "Geometria e peso" tem um formato
geométrico (bastão redondo, bastão quadrado, tubo ou chapa), as medidas, e
um botão "Calcular peso" que chama `GET /app/itens/calcular-peso`
(`util/calculo_peso.py`: volume × densidade do material) e preenche o peso
unitário — a fórmula mora só no backend, o botão só chama a rota.

Com o peso unitário e o saldo em quilos do ERP preenchidos (`stock_kg_erp`,
digitado ou importado por CSV), o item entra em `/app/divergencias` sempre
que o peso teórico do estoque (peças × peso unitário) diverge do saldo do
ERP em mais de 5%, ordenado pelo maior impacto em quilos primeiro — o
mesmo critério de priorização descrito na proposta de parceria com a MGS.

## O que acontece quando dá erro

- Sem estar logado: a tela redireciona para `/app/login`.
- Logado, mas sem a permissão necessária: aparece uma página de erro com a
  mensagem (`403: Você não tem permissão para fazer isso.`).
- Dado inválido num formulário (ex: sigla de material repetida): o
  formulário é mostrado de novo, com a mensagem de erro e os dados já
  preenchidos.

## Decisão de escopo

A única coisa que a interface web **não faz**, de propósito: editar o
cadastro de **outro** usuário. A API também não tem essa rota (só `PUT
/users/me`, cada usuário edita a si mesmo), então a tela não inventa uma
permissão que o backend não suporta. O gestor consegue ativar, desativar,
apagar e gerenciar as permissões de qualquer usuário, só não troca o nome
ou e-mail de outra pessoa.

Mais detalhes em [Pendências e Próximos Passos](Pendencias-e-Proximos-Passos).
