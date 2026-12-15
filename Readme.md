# Onion Platform

> **Nome proposto: Sigilo.** O projeto é uma caixa de mensagens que pode ser acessada pela rede Tor sem expor quem escreve. "Sigilo" diz isso em uma palavra. O repositório continua como `onion-platform` até a troca ser aprovada.

API em Node.js para receber mensagens de forma privada. Quem envia recebe um código de acompanhamento de 16 caracteres e, com ele, consegue consultar a situação da mensagem depois. A API foi feita para rodar só no endereço local e ser publicada por um Onion Service do Tor, de modo que nem o servidor nem quem envia precisam de IP público.

É um projeto experimental de estudo sobre privacidade, APIs e serviços `.onion`.

## O que ele faz hoje

- Recebe uma mensagem com título (3 a 120 caracteres) e texto (10 a 5000 caracteres), valida o formato e grava no PostgreSQL.
- Gera um código de acompanhamento aleatório (8 bytes, em hexadecimal maiúsculo) e devolve para quem enviou.
- Consulta a situação de uma mensagem pelo código. A resposta traz só o código, a situação e a data, nunca o conteúdo.
- Informa se a API e o banco estão no ar.
- Fecha as conexões com o banco de forma ordenada ao receber `SIGINT` ou `SIGTERM`.

## Como funciona

```
Pessoa no Tor Browser
      │  http://<endereço>.onion
      ▼
Tor (Onion Service)  ──encaminha──►  127.0.0.1:8080
                                      │
                                      ▼
                     Fastify: rota ► controller ► service ► repository
                                                              │
                                                              ▼
                                                         PostgreSQL
```

- `server.js` carrega o `.env`, testa o banco com `SELECT 1` e só então sobe a API em `127.0.0.1:8080`.
- `src/app.js` monta o Fastify com as rotas de saúde e registra as rotas de mensagens.
- `src/schemas/` valida corpo e parâmetros com JSON Schema do próprio Fastify. Campos extras são recusados.
- `src/services/message.service.js` gera o código e define a situação inicial `received`.
- `src/repositories/message.repository.js` fala com o banco usando consultas parametrizadas (`$1`, `$2`).

## Rotas

| Método | Caminho | O que faz |
| :--- | :--- | :--- |
| `GET` | `/` | Diz que o serviço está no ar |
| `GET` | `/health` | Saúde da API |
| `GET` | `/health/database` | Saúde do banco, com a hora do servidor |
| `POST` | `/messages` | Recebe `{ "title", "message" }` e devolve `trackingCode`, `status` e `createdAt` |
| `GET` | `/messages/:trackingCode` | Devolve a situação da mensagem ou 404 |

Exemplo:

```bash
curl -X POST http://127.0.0.1:8080/messages \
  -H 'Content-Type: application/json' \
  -d '{"title":"Assunto","message":"Texto com pelo menos dez letras"}'
```

## Rodar localmente

Precisa de Node 20 e PostgreSQL.

1. Crie a tabela (o repositório ainda não traz migração, veja os planos):

```sql
CREATE TABLE messages (
  id            BIGSERIAL PRIMARY KEY,
  tracking_code CHAR(16)     NOT NULL UNIQUE,
  title         VARCHAR(120) NOT NULL,
  message       TEXT         NOT NULL,
  status        VARCHAR(32)  NOT NULL DEFAULT 'received',
  created_at    TIMESTAMPTZ  NOT NULL DEFAULT now()
);
```

2. Crie `backend/.env`:

```env
PORT=8080
HOST=127.0.0.1
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=onion_platform
DB_USER=onion_app
DB_PASSWORD=sua_senha
```

3. Suba:

```bash
cd backend
npm install
node server.js
```

## Publicar como Onion Service

No `torrc` do servidor:

```
HiddenServiceDir /var/lib/tor/onion-platform/
HiddenServicePort 80 127.0.0.1:8080
```

Depois de reiniciar o Tor, o endereço fica em `/var/lib/tor/onion-platform/hostname`. As chaves dessa pasta nunca vão para o repositório.

## O que ele não faz

- **Ninguém lê as mensagens ainda.** Não existe painel nem rota para quem recebe. Elas só ficam gravadas no banco.
- **A situação nunca muda.** Toda mensagem fica como `received` para sempre.
- **Não protege contra abuso.** Não há limite de envios nem captcha, então um robô pode encher o banco.
- **Não cifra o conteúdo no banco.** Quem tiver acesso ao PostgreSQL lê tudo.
- **Não tem testes.** O CI só confere se os arquivos `.js` têm sintaxe válida.
- **Não cria a tabela sozinho.** Falta migração.
- **Não tem frontend.** É só API.

## Planos atuais

Cada item tem uma issue aberta.

- Migração para criar a tabela `messages`.
- Limite de envios por intervalo de tempo.
- Parar de registrar o código de acompanhamento nos logs.
- Tratamento centralizado de erros e respostas no mesmo formato.
- Testes automatizados das rotas.
- Docker Compose com API, banco e Tor.

## Planos futuros

- Painel protegido para quem recebe ler, responder e mudar a situação das mensagens.
- Conteúdo cifrado no banco com a chave pública de quem recebe.
- Página simples em HTML sem JavaScript, para funcionar no Tor Browser no modo mais seguro.
- Resposta de quem recebe visível para quem enviou, usando o mesmo código.

## Tecnologias

Node.js 20, Fastify 5, PostgreSQL (`pg`), dotenv e Tor Onion Service.
