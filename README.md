# Investor Onboarding Events

API inicial para receber solicitações de cadastro de investidores. O endpoint
`POST /investors` exige autenticação JWT e valida nome, documento e e-mail.
Em ambiente `Development`, `POST /dev/token` gera um token de teste válido por
uma hora.

## Requisitos

- Docker com Docker Compose
- OpenSSL para gerar uma chave JWT segura

## Como executar

1. Crie o arquivo local de configuração:

   ```sh
   cp .env.example .env
   ```

2. Edite `.env`: defina uma senha forte para `SA_PASSWORD` e gere um segredo
   para `JWT_KEY` com pelo menos 32 caracteres:

   ```sh
   openssl rand -hex 32
   ```

   Use o resultado como valor de `JWT_KEY`. O arquivo `.env` é local e não deve
   ser enviado ao Git.

3. Inicie a API e o SQL Server:

   ```sh
   docker compose up --build
   ```

   A API ficará disponível em `http://localhost:8080`.

## Testar a API

Sem token, o cadastro deve responder `401 Unauthorized`:

```sh
curl -i -X POST http://localhost:8080/investors \
  -H "Content-Type: application/json" \
  -d '{"nome":"Ana","documento":"123","email":"ana@exemplo.com"}'
```

Para testar em ambiente de desenvolvimento, inicie a API com
`ASPNETCORE_ENVIRONMENT=Development` e solicite um token. Por exemplo:

```sh
ASPNETCORE_ENVIRONMENT=Development docker compose up --build
```

Em outro terminal:

```sh
curl -sS -X POST http://localhost:8080/dev/token
```

Envie o valor `accessToken` retornado no cabeçalho
`Authorization: Bearer <token>` ao repetir a solicitação de cadastro. Uma
solicitação válida responde `202 Accepted`; campos ausentes ou um e-mail
inválido respondem `400 Bad Request`.
