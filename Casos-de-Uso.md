# Casos de Uso

Esta página descreve o que cada tipo de usuário consegue fazer no sistema.
O Mermaid não tem um tipo de diagrama de "caso de uso" formal (UML), então
os diagramas abaixo usam um fluxograma para representar a mesma ideia: cada
ator à esquerda, ligado às ações que consegue realizar.

## Visão geral por ator

```mermaid
flowchart LR
    Gestor(["Gestor"])
    Funcionario(["Funcionário"])
    ERP(["Sistema externo (ex: ERP)"])

    Gestor --> UC1(["Cadastrar e gerenciar usuários"])
    Gestor --> UC2(["Liberar e retirar permissões"])
    Gestor --> UC3(["Cadastrar e editar materiais"])
    Gestor --> UC4(["Cadastrar e editar itens"])
    Gestor --> UC5(["Aprovar ou reprovar verificações"])
    Gestor --> UC6(["Ativar, desativar ou apagar registros"])
    Gestor --> UC7(["Criar verificação\n(manual, código de barras ou só IA)"])
    Gestor --> UC8(["Ver o dashboard com gráficos"])
    Gestor --> UC13(["Ver a fila de divergências de peso"])
    Gestor --> UC14(["Importar/exportar itens por CSV"])

    Funcionario --> UC7
    Funcionario --> UC8
    Funcionario --> UC9(["Consultar materiais e itens"])
    Funcionario --> UC10(["Ver as próprias verificações"])
    Funcionario --> UC11(["Editar o próprio perfil"])
    Funcionario --> UC13
    Funcionario -.->|se liberado pelo gestor| UC1
    Funcionario -.->|se liberado pelo gestor| UC3
    Funcionario -.->|se liberado pelo gestor| UC4
    Funcionario -.->|se liberado pelo gestor| UC5
    Funcionario -.->|se liberado pelo gestor| UC6
    Funcionario -.->|se liberado pelo gestor| UC14

    ERP --> UC12(["Consultar usuários, materiais, itens e verificações via API"])
```

A linha pontilhada (`-.->`) indica que a ação só é possível se o gestor
liberar aquela permissão específica para o funcionário (ver a tabela de
permissões em [Segurança](Seguranca)). O gestor nunca precisa de permissão
liberada: ele sempre pode tudo.

## Caso de uso: fazer login

```mermaid
flowchart TD
    Inicio(["Usuário informa e-mail e senha"]) --> Valida{"E-mail e senha\nconferem?"}
    Valida -->|não| Erro1["Mensagem genérica de erro\n(não revela se o e-mail existe)"]
    Valida -->|sim| Status{"Conta está\nativa?"}
    Status -->|não, desativada| Erro2["403: usuário desativado"]
    Status -->|sim| Token["Gera o token (JWT)"]
    Token --> Entrega{"De onde veio\no pedido?"}
    Entrega -->|API| JSON["Devolve o token no JSON"]
    Entrega -->|interface web| Cookie["Grava o token num cookie\ne redireciona para o dashboard"]
```

## Caso de uso: criar uma verificação

A interface web (`/app/verificacoes/nova`) oferece três jeitos de chegar à
mesma foto, auto-explicativos, sem precisar de tutorial:

```mermaid
flowchart TD
    Inicio(["Usuário escolhe o método"]) --> Metodo{"Qual?"}
    Metodo -->|Selecionar item| Manual["Escolhe o item numa lista"]
    Metodo -->|Escanear código| Scan["Câmera lê o código de barras\n(BarcodeDetector do navegador)"]
    Metodo -->|Só a foto| IA["Nenhum item informado"]

    Scan --> Busca{"Código encontrado\nno catálogo?"}
    Busca -->|sim| ItemOk["Item identificado automaticamente"]
    Busca -->|não| Scan

    Manual --> Foto["Escolhe ou tira a foto"]
    ItemOk --> Foto
    IA --> Foto

    Foto --> Envio["POST /app/verificacoes/nova\n(mesma regra de POST /verifications da API)"]
```

Os três métodos terminam na mesma rota e na mesma tabela. O que muda é só
o que foi preenchido antes de enviar a foto, nunca o formato do registro.

## Caso de uso: enviar uma foto para contagem (o que a rota faz)

```mermaid
flowchart TD
    Inicio(["Foto enviada (API ou interface web)"]) --> Extensao{"Extensão da\nimagem é válida?"}
    Extensao -->|não| Erro1["400: extensão não suportada"]
    Extensao -->|sim| Item{"Informou um\nitem_id?"}
    Item -->|sim, mas não existe| Erro2["404: item não encontrado"]
    Item -->|sim e existe, ou não informou| Salva["Salva a foto em data/upload/\ncom um nome gerado pelo sistema"]
    Salva --> Modelo{"Modelo de IA\ntreinado existe?"}
    Modelo -->|não| Erro3["503: serviço indisponível"]
    Modelo -->|sim| Conta["IA reconhece e conta os itens"]
    Conta --> Registra["Registra a verificação:\nquem enviou, a foto, as contagens"]
    Registra --> Pendente["Fica pendente até um gestor aprovar"]
```

Esse fluxo é `core.py::create_verification_from_photo`, usado pelas duas
interfaces. O passo "modelo de IA treinado existe" sempre será "não" nesta
entrega, pelo motivo explicado em [Pendências e Próximos
Passos](Pendencias-e-Proximos-Passos). O restante do fluxo (extensão,
item, salvar a foto, registrar) já funciona e está testado.

## Caso de uso: identificar uma divergência de peso

```mermaid
flowchart TD
    Inicio(["Item tem peso unitário\ne saldo do ERP cadastrados"]) --> Calculo["peso_teorico = peças x peso_unitario"]
    Calculo --> Compara{"Diferença para o\nsaldo do ERP > 5%?"}
    Compara -->|não| Fora["Não aparece na fila"]
    Compara -->|sim| Fila["Entra em /app/divergencias,\nordenado pelo maior impacto em kg"]
```

O peso unitário pode vir digitado à mão ou calculado pelo formato
geométrico do item (botão "Calcular peso"). O saldo do ERP chega digitado
ou importado por planilha (`/app/itens/importar`).

## Caso de uso: liberar uma permissão para um funcionário

```mermaid
flowchart TD
    Inicio(["Gestor abre a tela de permissões\nde um funcionário"]) --> Lista["Vê a lista de todas as permissões\ne quais já estão liberadas"]
    Lista --> Decide{"Liberar ou\nretirar?"}
    Decide -->|liberar| Grant["Permissão passa a valer\nna próxima requisição do funcionário"]
    Decide -->|retirar| Revoke["Funcionário perde o acesso\nna próxima requisição"]
```

A permissão é lida do banco a cada requisição (não fica guardada no token),
então liberar ou retirar vale imediatamente, sem o funcionário precisar
logar de novo.
