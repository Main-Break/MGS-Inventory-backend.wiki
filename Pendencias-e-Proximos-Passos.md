# Pendências e Próximos Passos

Esta entrega é um MVP: a base de cadastro, autenticação, permissões, as
duas interfaces (API e web), o batimento por peso, a fila de divergências
e o import/export por planilha estão completos e testados. Alguns pontos
ficaram de fora de propósito, por causa do prazo, e estão listados aqui
para quem assumir o projeto a seguir.

## Modelo de IA de reconhecimento

O maior ponto em aberto. A classe `Neural` (`neural/neural.py`) e
`core.py::create_verification_from_photo` (usada tanto pela API quanto
pela interface web) já estão prontas para receber o modelo treinado: sem
o arquivo em `MODEL_PATH` (padrão `neural/producao.pt`), a rota responde
`503 Service Unavailable` em vez de quebrar, e isso está coberto por
teste automatizado.

Para treinar um modelo:

1. Monte um dataset no formato YOLO em `data/train/` (imagens e
   anotações).
2. Use a opção de treino do CLI (`python -m CLI.cli`, classe `Train` em
   `neural/train.py`).
3. Copie o resultado treinado para o caminho configurado em `MODEL_PATH`.

A biblioteca usada para o reconhecimento (`ultralytics`, que traz o
PyTorch) é pesada e fica fora da instalação padrão do projeto (inclusive
fora da imagem Docker de deploy, ver [Deploy](Deploy)), por decisão de
manter o ambiente leve para quem não precisa treinar ou rodar o modelo
agora.

## Integração direta com o BrERP

O batimento por peso (contagem × peso unitário vs. kg do ERP) e a fila de
divergências (`/app/divergencias`, `models/itens.py::list_with_divergence`)
já funcionam, e o import/export por planilha (`/app/itens/importar` e
`/app/itens/exportar`) também. O que ainda não existe é uma integração
**direta** com o BrERP (API, arquivo agendado, etc.) que mantenha o saldo
em quilos (`stock_kg_erp`) sincronizado sozinho. Enquanto isso não
existir, alguém precisa exportar o relatório do ERP e importar por CSV
periodicamente (colunas documentadas em `/app/itens/importar`).

## Edição de outro usuário

A API não tem rota para o gestor editar nome ou e-mail de **outro**
usuário (só o próprio usuário edita a si mesmo, em `PUT /users/me`). O
gestor consegue ativar, desativar, apagar e gerenciar permissões de
qualquer um, só não troca nome/e-mail de outra pessoa. Se isso virar uma
necessidade real, o caminho é acrescentar uma rota (ex: `PUT
/users/{id}`, restrita a gestor) e a tela correspondente na interface
web.

## Backup do banco

A pasta `data/backup/` já existe, prevista para isso, mas gerar o backup
em si (por exemplo, com `mariadb-dump`) ainda não é automático. Fica como
próximo passo: um comando no CLI, ou uma tarefa agendada no servidor. No
deploy de teste (ver [Deploy](Deploy)), o banco já fica em volume Docker
nomeado, então sobrevive a um `docker compose down` normal, mas ainda não
tem backup externo automático.

## Leitura de código de barras: depende do navegador

O método "Escanear código de barras" de `/app/verificacoes/nova` usa a
`BarcodeDetector` API nativa do navegador (Chrome/Edge no desktop e no
Android). Sem suporte (Firefox, Safari), a tela avisa e sugere o método
"Selecionar item". Se isso virar um problema real de uso, o caminho é
trocar por uma biblioteca JS de leitura de código de barras (ex:
ZXing-js), vendorizada do mesmo jeito que o Bootstrap e o Chart.js.
