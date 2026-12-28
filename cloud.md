# Nuvem

Notas de nuvem para o projeto 8, Nuvem, IaC e operação. Veja o mapa geral e as dependências no `README.md`.

## Princípio

A aplicação usa só protocolos abertos: JDBC e Postgres, protocolo Kafka, AMQP, protocolo Redis, OIDC, OTLP e HTTP. A diferença entre nuvens fica na infraestrutura e na configuração, não no código.

## Equivalências entre local, AWS e GCP

| Capacidade | Local | AWS | GCP |
|---|---|---|---|
| Kubernetes | k3d | EKS | GKE |
| PostgreSQL | container | RDS | Cloud SQL |
| Kafka | container (KRaft) | MSK ou Strimzi no cluster | Managed Kafka ou Strimzi |
| RabbitMQ | container | Amazon MQ ou operador no cluster | operador no cluster |
| Redis | container | ElastiCache | Memorystore |
| MongoDB | container | Atlas ou DocumentDB (comparar compatibilidade) | Atlas |
| OpenSearch | container | Amazon OpenSearch | operador no cluster |
| Segredos | `.env` local | Secrets Manager via External Secrets | Secret Manager via External Secrets |
| Observabilidade | grafana/otel-lgtm | OTel Collector para o backend escolhido | OTel Collector para o backend escolhido |

A escolha entre serviço gerenciado e "no cluster" é decidida em cada nuvem, com custo como critério explícito.

## Roteiro do projeto

| Etapa | Item | Pré-requisito |
|---|---|---|
| Terraform: VPC, EKS, RDS | AWS | 7 Kubernetes |
| Terraform: GKE, Cloud SQL | GCP | 7 Kubernetes |
| Decisão gerenciado x cluster para Kafka, RabbitMQ e OpenSearch, com custo | AWS e GCP | 7 Kubernetes |
| External Secrets | AWS e GCP | 7 Kubernetes, 13 Segurança |
| Backup, restore, RPO e RTO medido | AWS e GCP | 6 Dados |
| Capacity planning para 10x e 100x | AWS e GCP | 9 Performance |
| Multi-região active/passive | AWS e GCP | DR concluído |
| Crossplane, Pulumi e infraestrutura como API | AWS e GCP | Terraform |
| Backstage e plataforma interna (IDP) | AWS e GCP | Terraform |
| Imutabilidade de infraestrutura | AWS e GCP | Terraform |
| SQS e EventBridge | AWS | 2 Mensageria, conta AWS |

## Critérios

- Ambiente efêmero: aplicar, validar o fluxo ponta a ponta e destruir. Registrar o custo.
- O mesmo fluxo deve passar nas duas nuvens sem mudança no código. Documentar as diferenças.
- Para cada decisão de serviço gerenciado, registrar o custo e o motivo, em ADR.
