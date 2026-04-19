# Desafio DevOps Junior — Parte 2: Migrando para ECS

## Contexto

No Lab 1 você subiu a aplicação Flask direto via Docker Compose. Agora o objetivo é dar um passo mais próximo do que acontece em produção: provisionar toda a infraestrutura via Terraform, incluindo o container da aplicação rodando como uma **ECS Task**.

---

## O que você vai entregar

Adapte o projeto do Lab 1 para que o Terraform provisione, além do S3 e SQS, os seguintes recursos:

### 1. Terraform (60%)

Dentro do diretório `terraform/`, adicione os recursos abaixo. Organize em arquivos separados por responsabilidade:

| Arquivo | Conteúdo |
|---|---|
| `main.tf` | Provider AWS apontando para o MiniStack |
| `variables.tf` | Variáveis de entrada |
| `outputs.tf` | Outputs dos recursos criados |
| `ecs.tf` | Cluster, Task Definition e Service |
| `iam.tf` | Roles necessárias para o ECS |

**Recursos a criar:**

- `aws_ecr_repository` — repositório para armazenar a imagem Docker da aplicação
- `aws_ecs_cluster` — cluster onde as tasks vão rodar
- `aws_ecs_task_definition` — define o container, a imagem, as variáveis de ambiente e os recursos (CPU/memória)
- `aws_ecs_service` — mantém a task rodando dentro do cluster
- `aws_iam_role` — roles de task e execution necessárias pelo ECS

Os **outputs** devem expor: nome do cluster, ARN da task definition e nome do repositório ECR.

### 2. Docker Compose (20%)

O `docker-compose.yaml` deve ser simplificado: ele passa a subir **apenas o MiniStack**. A aplicação não é mais um serviço do Compose.

Adicione o volume abaixo no serviço do MiniStack — sem ele, o ECS não consegue subir containers reais:

```yaml
ministack:
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock
```

### 3. Documentação (20%)

Atualize (ou crie uma seção no) README com:

- Passo a passo completo para subir o ambiente do zero
- Diagrama ASCII mostrando o novo fluxo (MiniStack → ECS → container da app)
- Decisões técnicas: por que separar os arquivos Terraform dessa forma?

---

## Fluxo esperado após a entrega

```bash
# 1. Sobe o MiniStack
docker compose up -d

# 2. Build e push da imagem para o ECR local
docker build -t app_sqs:latest .
docker tag app_sqs:latest localhost:4566/app_sqs:latest
docker push localhost:4566/app_sqs:latest

# 3. Provisiona toda a infraestrutura (S3, SQS, ECR, ECS)
cd terraform
terraform init
terraform apply -auto-approve

# 4. Valida que a aplicação está respondendo via ECS
curl -X POST http://localhost:8080/upload/teste.txt
# Esperado: {"status": "ok", "file": "teste.txt"}

curl http://localhost:8080/files
# Esperado: {"files": ["teste.txt"]}
```

---

## Dicas

- A `aws_ecs_task_definition` recebe o campo `container_definitions` como uma string JSON. Nele você define a imagem, as portas expostas e as variáveis de ambiente (`AWS_ENDPOINT_URL`, `S3_BUCKET`, `SQS_QUEUE_URL`, etc.). Use a função `jsonencode()` do Terraform para evitar escapar manualmente.
- Mesmo no MiniStack, o ECS exige que `task_role_arn` e `execution_role_arn` existam. Crie os recursos `aws_iam_role` no `iam.tf` — eles não precisam de políticas reais para funcionar localmente, mas precisam ser criados.
- O endpoint do ECR local é `http://localhost:4566`. Configure o provider com `endpoints { ecr = "http://localhost:4566" }`.
- Para o `aws_ecs_service` funcionar, o `launch_type` deve ser `"FARGATE"` e a `network_configuration` deve apontar para uma subnet válida — no MiniStack você pode usar valores fictícios como `subnet-00000000`.

---

## Critérios de Avaliação

| Critério | O que será observado |
|---|---|
| Terraform | Recursos criados corretamente, código organizado por arquivo |
| ECS | Task Definition com variáveis corretas, Service mantendo a task ativa |
| IAM | Roles criadas, mesmo que sem políticas reais |
| Docker Compose | Apenas MiniStack, com volume do Docker socket |
| Documentação | Passo a passo funcional, diagrama do novo fluxo |

## Prazo

2 a 3 dias.

## Bônus (diferencial)

- Script ou Makefile que automatize o build, push e apply em um único comando
- Health check na Task Definition
- Output do Terraform com a URL completa para acessar a aplicação
