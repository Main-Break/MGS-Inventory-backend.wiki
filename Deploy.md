# Deploy

Há um ambiente de teste rodando em container Docker na infraestrutura da
Thenorian, para a equipe validar antes da apresentação. Esta página
explica como ele está montado, para quem for mexer nisso depois — sem
expor credenciais nem detalhes de acesso ao servidor, que ficam só com
quem administra a infraestrutura.

## Como está montado

```mermaid
flowchart LR
    Internet(["Internet\n(mgs.thenorian.com)"])
    NPM["Nginx Proxy Manager\n(já existia no servidor)"]
    App["Container: MGSInventory\n(porta 8000, só interna)"]
    DB["Container: MGSInventory_DB\n(MariaDB, isolado)"]

    Internet --> NPM
    NPM -->|proxy reverso, por nome do container| App
    App --> DB
```

- **Isolado de propósito**: o banco de dados (`MGSInventory_DB`) é um
  container próprio, não compartilhado com nenhum outro serviço já
  hospedado no mesmo servidor. A aplicação (`MGSInventory`) só entra em
  duas redes Docker: uma interna (só ela e o banco) e a rede do Nginx
  Proxy Manager (para o proxy reverso conseguir alcançá-la).
- **Sem porta pública própria**: a aplicação não publica a porta 8000 no
  host, só é alcançável de dentro da rede Docker. Todo acesso de fora
  passa pelo Nginx Proxy Manager (que publica 80/443) e pelo domínio
  configurado nele.
- **`docker-compose.yml`** (na raiz do repositório) descreve os dois
  containers e as duas redes; `Dockerfile` descreve a imagem da
  aplicação (sem `ultralytics`, ver [Pendências e Próximos
  Passos](Pendencias-e-Proximos-Passos)).

## Para rodar/atualizar o deploy

Em qualquer servidor com Docker, clonando o repositório:

```bash
git clone https://github.com/Main-Break/MGS-Inventory-backend.git
cd MGS-Inventory-backend
git checkout <branch de deploy>

cp .env.example .env    # preencha com segredos de verdade, gerados ali mesmo
docker compose build
docker compose up -d
docker exec <nome do container da app> python3 seed_data.py   # opcional, dados de exemplo
```

Para atualizar depois de um novo commit:

```bash
git pull
docker compose up -d --build
```

## Ligar ao domínio (Nginx Proxy Manager)

Quem administra o Nginx Proxy Manager do servidor cria um Proxy Host
apontando para o nome do container da aplicação, na porta 8000 (HTTP),
com o domínio desejado. Como a aplicação já está na mesma rede Docker do
proxy, não precisa de IP fixo nem de porta publicada: o proxy resolve o
nome do container sozinho.

## Observações

- Este ambiente é de **teste**, para a equipe validar o sistema antes da
  apresentação. Não é o ambiente final de produção da MGS.
- Os segredos (senha do banco, chave do token, senha do gestor inicial)
  são gerados na hora do deploy, direto no servidor, e nunca ficam no
  repositório nem nesta wiki (`.env` está no `.gitignore`).
- Quando o teste terminar, o ambiente pode ser removido sem afetar
  nenhum outro serviço do servidor, exatamente por estar isolado em
  containers e rede próprios.
