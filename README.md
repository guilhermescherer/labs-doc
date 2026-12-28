# labs-doc

Repositório de estudos de arquitetura. Este README é o mapa geral: os projetos de estudo, o que cada um cobre e o que precisa estar pronto antes de cada um.

Arquivos:
- `README.md`: este mapa geral.
- `CLAUDE.md`: instruções para o Claude ao trabalhar neste repositório.

## Projetos ativos

1. Observabilidade
2. Mensageria comparada
3. Resiliência e caos
4. APIs e contratos
5. Concorrência e consistência de dados
6. Dados e leitura
7. Kubernetes e entrega
8. Nuvem, IaC e operação
9. Performance e JVM
10. Arquitetura de código e domínio
11. Regras de negócio e pagamentos
12. IA aplicada em backend
13. Segurança de borda e rede

## Pausados (não concluídos)

- P-K Kafka
- P-S Saga
- P-A OAuth2 e Keycloak

---

## 1. Observabilidade (prioridade)

| Item | Status |
|---|---|
| OpenTelemetry, Micrometer, grafana/otel-lgtm | ativo |
| Traces HTTP, JDBC e propagação de contexto entre serviços | ativo |
| Kafka como ponto observado: lag, hops de mensagem, trace atravessando tópico | ativo |
| Métricas RED e USE, cardinalidade | ativo |
| Métricas de negócio, dashboards, logs correlacionados ao trace | ativo |
| Logs JSON estruturados | ativo |
| SLOs, alertas e runbooks | ativo |
| Observabilidade de chamadas a LLM e custo por requisição | ativo |

## 2. Mensageria comparada

| Item | Status |
|---|---|
| RabbitMQ: exchange, routing key, ack, prefetch, DLQ | ativo |
| Worker de notificação: retry, DLQ, dedup | ativo |
| Push e SMS, múltiplos canais, preferências do usuário | ativo |
| SQS | ativo |
| EventBridge | ativo |
| NATS | ativo |
| Redis Streams | ativo |
| Comparação Kafka x RabbitMQ (Kafka como linha de base, sem estudar Kafka agora) | ativo |

## 3. Resiliência e caos

| Item | Status |
|---|---|
| Resilience4j: timeout, retry com backoff e jitter, circuit breaker, bulkhead | ativo |
| Load shedding e retry storm | ativo |
| Toxiproxy e matriz de falhas (PSP lento, 500, 429; banco e catálogo fora) | ativo |
| Chaos Mesh: pod kill, partição de rede | ativo |
| Experimentos: matar container, derrubar Postgres ou Redis, latência, consumidor lento, pressão de CPU e memória | ativo |
| Timeout e status HTTP em consultas síncronas | ativo |

## 4. APIs e contratos

| Item | Status |
|---|---|
| REST, OpenAPI, RFC 9457 Problem Details, versionamento `/api/v1` | ativo |
| Idempotência HTTP com `Idempotency-Key` | ativo |
| Pact: contract testing entre serviços | ativo |
| Protobuf e Buf: detecção de quebra de contrato | ativo |
| Publicação versionada de contratos no GitHub Packages | ativo |
| gRPC numa consulta síncrona interna | ativo |
| Avro e Schema Registry (comparação com Protobuf) | ativo |
| GraphQL | ativo |
| BFF com frontend | ativo |
| Cliente HTTP declarativo (`@HttpExchange` ou OpenFeign) | ativo |

## 5. Concorrência e consistência de dados

| Item | Status |
|---|---|
| Optimistic lock (`@Version`) com 409 | ativo |
| `SELECT … FOR UPDATE`, `UPDATE … WHERE available >= q`, comparação das estratégias | ativo |
| Race condition, deadlock, ordem dos locks | ativo |
| Níveis de isolamento | ativo |
| `FOR UPDATE SKIP LOCKED` | ativo |
| Estoque sob concorrência: 100 requisições para 1 unidade | ativo |
| Job idempotente e expiração sem liberação dupla | ativo |
| Cupons e promoções: concorrência no limite de uso | ativo |

## 6. Dados e leitura

| Item | Status |
|---|---|
| Redis: cache-aside, TTL, invalidação por evento, hot key | ativo |
| Cache stampede e Redis fora (sistema segue, mais lento) | ativo |
| Redis para rate limit | ativo |
| OpenSearch: busca, filtros, reindexação, atraso entre fonte e índice | ativo |
| MongoDB com CQRS: projeção de histórico reconstruível por replay | ativo |
| Event Sourcing de um agregado, com snapshots, comparado com CRUD | ativo |
| Datomic: histórico de preço, comparado com Postgres e MongoDB | ativo |
| Postgres avançado: EXPLAIN, índices, particionamento, JSONB | ativo |
| Cache de respostas de LLM e cache de embeddings | ativo |

## 7. Kubernetes e entrega

| Item | Status |
|---|---|
| k3d, Helm, probes, requests e limits, ConfigMap, Secret, Ingress | ativo |
| ClusterIP x headless no gateway; reinício de pod sem afetar roteamento | ativo |
| Argo CD e GitOps | ativo |
| Argo Rollouts: canary e blue/green com migrations expand/contract, banco e consumidores compartilhados | ativo |
| Pipeline de CI/CD por repositório | ativo |
| KEDA: autoscaling por consumer lag | ativo |
| Testcontainers Cloud e ambientes efêmeros por PR | ativo |
| CI incremental e detecção do que mudou | ativo |

## 8. Nuvem, IaC e operação

| Item | Status |
|---|---|
| Terraform: VPC, EKS, RDS, GKE, Cloud SQL | ativo |
| Decisão gerenciado x cluster para Kafka, RabbitMQ e OpenSearch, com custo | ativo |
| External Secrets | ativo |
| Backup, restore, RPO e RTO medido | ativo |
| Capacity planning para 10x e 100x | ativo |
| Multi-região active/passive | ativo |
| Crossplane, Pulumi e infraestrutura como API | ativo |
| Backstage e plataforma interna (IDP) | ativo |
| Imutabilidade de infraestrutura | ativo |

## 9. Performance e JVM

| Item | Status |
|---|---|
| k6: 10, 100 e 1.000 req/s, p50, p95, p99, gargalo corrigido com antes e depois | ativo |
| JFR e async-profiler: CPU, alocação, GC | ativo |
| Análise de pinning e de pools | ativo |
| MVC x Virtual Threads x WebFlux | ativo |
| GraalVM native image: start e RAM | ativo |
| Capacity planning comparado com o observado em carga | ativo |

## 10. Arquitetura de código e domínio

| Item | Status |
|---|---|
| DDD: agregado, value object, bounded context | ativo |
| Modelagem de variantes de produto | ativo |
| Snapshot x referência e máquina de estados | ativo |
| Hexagonal estrito x 3 camadas, com ArchUnit | ativo |
| JPA no domínio x hexagonal estrito | ativo |
| Maven: parent POM e BOM | ativo |
| Monorepo x multi-repo | ativo |
| Biblioteca técnica de borda compartilhada (web commons) | ativo |
| Biblioteca de domínio compartilhada | ativo |
| Feature flags com OpenFeature | ativo |
| ADRs, C4 e trade-offs na comunicação técnica | ativo |

## 11. Regras de negócio e pagamentos

| Item | Status |
|---|---|
| Múltiplos centros de distribuição: escolha de CD, reserva distribuída, split de remessa | ativo |
| Frete calculado: cotação externa, nova invariante | ativo |
| Reembolso parcial e devolução pelo cliente | ativo |
| Pré-autorização e captura no cartão | ativo |
| Webhooks com HMAC | ativo |
| Reconciliação, estado `UNKNOWN`, PIX com expiração | ativo |
| Marketplace com múltiplos vendedores: split de pedido e pagamento | ativo |
| Novas tentativas de pagamento após recusa (depende de P-S Saga) | ativo, com dependência de Saga |
| Antifraude: decisão assíncrona no meio da saga (depende de P-S Saga) | ativo, com dependência de Saga |

## 12. IA aplicada em backend

| Item | Status |
|---|---|
| APIs de LLM: OpenAI, Anthropic e modelos locais | ativo |
| RAG: chunking, embeddings, busca vetorial e contexto para o LLM | ativo |
| Vector databases: pgvector, Qdrant, Weaviate | ativo |
| Roteamento de modelos e limites de contexto | ativo |
| Agentes e MCP | ativo |
| OWASP Top 10 para aplicações com LLM | ativo |

## 13. Segurança de borda e rede

| Item | Status |
|---|---|
| WAF: Coraza com OWASP CRS, Cloudflare, AWS WAF | ativo |
| mTLS entre serviços | ativo |
| Service mesh: Linkerd, Istio, comparação com Consul Connect | ativo |
| Gateway de infraestrutura: Kong e Envoy Gateway, comparado com Spring Cloud Gateway | ativo |
| Kyverno, Gatekeeper e ValidatingAdmissionPolicy | ativo |
| Supply chain: Dependabot, Trivy, Syft/SBOM, secret scanning, imagens assinadas | ativo |

## Pausados

### P-K Kafka

| Item | Status |
|---|---|
| Kafka Streams: agregações em tempo real | pausado |
| Debezium (CDC) como outbox, comparado ao polling | pausado |
| Cluster Kafka com 3 brokers, replicação, ISR, queda de broker | pausado |
| Autenticação e ACL no Kafka (SASL/SCRAM) | pausado |
| Redrive em massa de tópico de mensagens com erro (DLT) | pausado |
| Partições, ordem por chave, offsets, replay e consumer lag | pausado |
| Limpeza de outbox e inbox | pausado |

### P-S Saga

| Item | Status |
|---|---|
| Saga coreografada num trecho do fluxo, comparada com a orquestração | pausado |
| Timeouts e recuperação da saga | pausado |

### P-A OAuth2 e Keycloak

| Item | Status |
|---|---|
| OAuth2, OIDC, JWT, RBAC, BOLA e IDOR | pausado |
| Keycloak pronto para ambientes reais (TLS, secret em cofre, realm sem usuários) | pausado |
| Papéis por client no token (`fullScopeAllowed=false`) | pausado |

---

## Dependências entre projetos

O que precisa estar pronto ou estudado antes de cada projeto. Docker e REST não entram aqui, porque já são conhecimento seu.

| Projeto | Precisa estar pronto antes | Observação |
|---|---|
| 1 Observabilidade base (Compose) | nada | pode começar já |
| 1 Observabilidade em Kubernetes | 7 Kubernetes | estudar K8s antes |
| 2 Mensageria: RabbitMQ | nada | roda em Compose |
| 2 Mensageria: SQS e EventBridge | 8 Nuvem (conta AWS) | |
| 3 Resiliência, falhas em Compose | nada | melhor depois de 1, para ver o efeito |
| 3 Chaos Mesh | 7 Kubernetes | |
| 4 APIs e contratos | nada | |
| 5 Concorrência | nada além de Postgres | |
| 6 Dados: Redis, OpenSearch, Mongo | nada | OpenSearch pede bastante RAM |
| 6 Event Sourcing | 5 Concorrência | |
| 6 CQRS por eventos | 2 Mensageria | Kafka pausado |
| 7 Kubernetes | nada | |
| 7 Argo Rollouts (canary) | 1 Observabilidade (métricas para promover) e 6 (migrations) | |
| 8 Terraform e EKS | 7 Kubernetes | |
| 8 DR (backup e restore) | 6 Dados | |
| 8 Capacity planning | 9 Performance | |
| 9 Performance | nada obrigatório | melhor depois de 6 e 1 |
| 10 Arquitetura de código | nada | |
| 11 Webhooks e timeouts de PSP | 3 Resiliência e 4 APIs | |
| 11 Cupons | 5 Concorrência | |
| 11 Push e SMS | 2 Mensageria | |
| 11 Novas tentativas e antifraude | Saga (pausado) | |
| 12 IA: RAG com pgvector | 6 Dados (Postgres) | |
| 12 IA: observar LLM | 1 Observabilidade | |
| 13 WAF, mTLS, service mesh, Kyverno | 7 Kubernetes | |
| 13 Supply chain | 7 (pipeline e imagens) | |

**Ordem sugerida:** 7 Kubernetes, depois 1 em Kubernetes. Em paralelo, podem começar 4, 5, 6 e 10, que não dependem de nada.
