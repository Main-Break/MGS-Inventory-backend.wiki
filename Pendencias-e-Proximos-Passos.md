# Pendências e Próximos Passos

Esta entrega é um MVP: a base de cadastro, autenticação, permissões e as
duas interfaces (API e web) estão completas e testadas. Alguns pontos
ficaram de fora de propósito, por causa do prazo, e estão listados aqui
para quem assumir o projeto a seguir.

## Modelo de IA de reconhecimento

O maior ponto em aberto. A classe `Neural` (`neural/neural.py`) e a rota
`POST /verifications` já estão prontas para receber o modelo treinado:
sem o arquivo em `MODEL_PATH` (padrão `neural/producao.pt`), a rota
responde `503 Service Unavailable` em vez de quebrar, e isso está coberto
por teste automatizado.

Para treinar um modelo:

1. Monte um dataset no formato YOLO em `data/train/` (imagens e
   anotações).
2. Use a opção de treino do CLI (`python -m CLI.cli`, classe `Train` em
   `neural/train.py`).
3. Copie o resultado treinado para o caminho configurado em `MODEL_PATH`.

A biblioteca usada para o reconhecimento (`ultralytics`, que traz o
PyTorch) é pesada e fica fora da instalação padrão do projeto, por
decisão de manter o ambiente leve para quem não precisa treinar ou rodar
o modelo agora.

## Funcionalidades descritas no propósito do projeto, ainda não implementadas

A descrição do repositório aponta um objetivo maior para este backend:
receber as contagens sincronizadas pelo app, fazer o **batimento por
peso contra o ERP** (contagem × peso unitário comparado com os quilos
registrados), gerenciar uma **fila de divergências**, e permitir
**import/export por planilha**. Nenhuma dessas três funcionalidades está
implementada nesta entrega. O que existe hoje é a base necessária para
construí-las a seguir:

- O cadastro de itens já guarda `weight_kg` (peso unitário), que é o dado
  que faltaria multiplicar pela contagem de uma verificação para chegar
  no peso total contado.
- O cadastro de verificações já guarda a contagem por item
  (`detections`, incluindo `label` e `count`) e o status de aprovação,
  que seria a base de uma fila de divergência (ex: verificações com
  contagem muito diferente do esperado, aguardando decisão do gestor).
- Não existe hoje nenhuma integração com um ERP, nem rota de
  importação/exportação por planilha. Isso precisaria de uma pasta nova
  (ex: `integrations/` ou `routes/export.py`), sem alterar a estrutura em
  camadas já existente.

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
próximo passo: um comando no CLI, ou uma tarefa agendada no servidor.

## Upload de foto pela interface web

A tela web (`/app/verifications`) só lista e aprova verificações já
enviadas. O envio da foto (`POST /verifications` na API) é pensado para
o dispositivo que tira a foto, não para o navegador do computador. Se um
dia for necessário enviar foto também pela tela web, é só acrescentar um
formulário com `<input type="file">` em `views/verifications.py`,
chamando a mesma lógica já usada pela rota da API.
