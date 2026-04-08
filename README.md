# Desafio DevOps Junior — Infraestrutura Local com MiniStack

## Cenário

Uma equipe de desenvolvimento criou uma API simples e precisa da sua ajuda para montar toda a infraestrutura de forma local usando [MiniStack](https://github.com/Nahuel990/ministack), simulando um ambiente AWS real.

> **MiniStack** é uma alternativa ao LocalStack, 100% compatível com as mesmas configurações e endpoints.

A API (já fornecida em `app/`) possui dois endpoints:

- `POST /upload/<filename>` — faz upload de um arquivo para o S3 e envia uma mensagem para uma fila SQS
- `GET /files` — lista os arquivos armazenados no bucket S3

## O que você deve entregar

### 1. Docker (40%)

- Criar um `Dockerfile` para a aplicação dentro de `app/`:
  - Imagem base leve (ex: `python:3.12-slim`)
  - Usuário não-root
  - Apenas dependências necessárias

- Criar um `docker-compose.yml` na raiz do projeto que suba:
  - A aplicação (porta 8080)
  - O MiniStack (porta 4566) — imagem: `ghcr.io/nahuel990/ministack`
  - Rede configurada para que a aplicação consiga acessar o MiniStack

- As variáveis de ambiente da aplicação devem ser configuradas no compose:
  - `AWS_ENDPOINT_URL` — endpoint do MiniStack
  - `S3_BUCKET` — nome do bucket
  - `SQS_QUEUE_URL` — URL da fila SQS
  - `AWS_ACCESS_KEY_ID=test`
  - `AWS_SECRET_ACCESS_KEY=test`
  - `AWS_DEFAULT_REGION=us-east-1`

### 2. Terraform + MiniStack (40%)

- Dentro do diretório `terraform/`, criar os recursos apontando para o MiniStack:
  - **Bucket S3** para armazenamento dos arquivos
  - **Fila SQS** para mensageria
- O provider AWS deve estar configurado para o endpoint do MiniStack
- Organização mínima esperada: `main.tf`, `variables.tf`, `outputs.tf`
- Os outputs devem expor o nome do bucket e a URL da fila

### 3. Documentação (20%)

- Atualizar este README com:
  - Instruções de como subir tudo do zero (passo a passo)
  - Diagrama simples do fluxo de rede (pode ser ASCII/texto)
  - Decisões técnicas que você tomou e por quê

## Pré-requisitos

- Docker e Docker Compose
- Terraform
- curl (para testar)

## Como validar

Após subir o ambiente, os seguintes comandos devem funcionar:

```bash
# Upload de arquivo
curl -X POST http://localhost:8080/upload/teste.txt
# Esperado: {"status": "ok", "file": "teste.txt"}

# Listar arquivos
curl http://localhost:8080/files
# Esperado: {"files": ["teste.txt"]}
```

## Critérios de Avaliação

| Critério | O que será observado |
|---|---|
| Dockerfile | Imagem otimizada, segura, funcional |
| Docker Compose | Serviços sobem, rede funciona, variáveis corretas |
| Terraform | Recursos criados no MiniStack, código organizado |
| Documentação | Clareza, diagrama, instruções que funcionam |

## Prazo

2 a 3 dias.

## Bônus (diferencial)

- Health check no docker-compose
- Terraform com backend local organizado
- Script ou Makefile que suba tudo com um único comando
- Teste automatizado end-to-end (upload + listagem)

---

> **Abaixo deste ponto, adicione sua documentação.**

---
