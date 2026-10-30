# MGS Inventory Backend

Bem-vindo à documentação do backend do sistema de inventário por foto da
**MGS Plásticos de Engenharia**.

## O que o sistema faz

Um funcionário fotografa os itens do estoque, um modelo de visão computacional
(YOLO) reconhece e conta cada item na foto, e o resultado fica registrado no
sistema junto com quem fez a contagem. Um gestor confere e aprova (ou
reprova) cada verificação.

O sistema expõe duas interfaces, construídas sobre a mesma base de código:

- **API JSON**, para outros sistemas da empresa (como o ERP) consumirem.
- **Interface web**, com dashboard, cadastros, listagens e gráficos, para
  uso direto por quem administra o estoque.

Além da contagem por foto, o sistema faz o **batimento por peso**: a partir
da geometria e do material de cada item, calcula o peso teórico do estoque
(peças × peso unitário) e compara com o saldo em quilos do ERP, sinalizando
divergências por ordem de impacto — o problema real descrito na proposta de
parceria com a MGS (466 itens com kg e peças que não batiam).

O modelo de IA treinado para o reconhecimento das fotos é o único ponto
fora do escopo desta entrega (ver [Pendências e Próximos
Passos](Pendencias-e-Proximos-Passos)).

## Por onde começar

Se você é da equipe que vai dar continuidade a este projeto e nunca viu o
código, esta é a ordem sugerida de leitura:

1. **[Arquitetura](Arquitetura)**: como o projeto é organizado em camadas, e
   por que cada camada existe.
2. **[Diagrama de Classes](Diagrama-de-Classes)**: as classes principais e
   como elas se relacionam.
3. **[Casos de Uso](Casos-de-Uso)**: o que cada tipo de usuário (gestor,
   funcionário) consegue fazer no sistema.
4. **[Banco de Dados](Banco-de-Dados)**: o esquema das tabelas e como a
   migração automática funciona.
5. **[Rotas da API](Rotas-da-API)**: a lista completa de rotas JSON, para
   quem for integrar outro sistema.
6. **[Interface Web](Interface-Web)**: as telas disponíveis e quem pode
   acessar cada uma.
7. **[Segurança](Seguranca)**: como senha, token e proteção contra SQL
   Injection são tratados.
8. **[Como Rodar o Projeto](Como-Rodar)**: passo a passo para subir o
   ambiente localmente ou via Docker.
9. **[Deploy](Deploy)**: como a aplicação está publicada no servidor de
   testes, para quem for mexer nisso depois.
10. **[Testes Automatizados](Testes)**: como a suíte de testes está
    organizada e como rodá-la.
11. **[Pendências e Próximos Passos](Pendencias-e-Proximos-Passos)**: o que
    ficou de fora desta entrega e o que considerar a seguir.

## Resumo técnico

| Item | Detalhe |
|---|---|
| Linguagem | Python |
| Framework web | FastAPI |
| Banco de dados | MySQL / MariaDB (sem ORM, SQL direto) |
| Autenticação | Token JWT (header, na API) ou cookie (na interface web) |
| Interface web | Bootstrap 5 + Chart.js, vendorizados, sem build step |
| Testes | pytest, 50 testes, contra um banco de teste real |
| IA de reconhecimento | YOLO (via biblioteca `ultralytics`), modelo treinado fica fora desta entrega |
| Deploy de teste | Docker (Dockerfile + docker-compose.yml), container isolado |

## Onde fica o quê no repositório

O código fonte completo está no repositório
[MGS-Inventory-backend](https://github.com/Main-Break/MGS-Inventory-backend).
Essa wiki explica o "porquê" das decisões; o repositório também tem uma
pasta `docs/` com anotações técnicas mais diretas, pensadas para consulta
rápida durante o desenvolvimento.
