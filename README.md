# labs-doc

Repositório de estudos de arquitetura. Este README tem o mapa geral: os projetos de estudo, o que cada um cobre e o que precisa estar pronto antes de cada um.

Arquivos:
- `README.md`: este mapa geral.
- `CLAUDE.md`: instruções para o Claude ao trabalhar neste repositório.

Origem dos itens: **backlog** (STUDY_BACKLOG do mercatus-doc), **roadmap** (fase do IMPLEMENTATION_ROADMAP), **tecnologia** (TECHNOLOGY), **mercado** (pesquisa de 2026).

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

| Item | Origem | Status |
|---|---|---|
| OpenTelemetry, Micrometer, grafana/otel-lgtm | roadmap, Fase 8 | ativo |
| Traces HTTP, JDBC e propagação de contexto entre serviços | roadmap, Fase 8 | ativo |
| Kafka como ponto observado: lag, hops de mensagem, trace atravessando tópico | roadmap, Fase 8 e 6.5 | ativo |
| Métricas RED e USE, cardinalidade | roadmap, Fase 8 | ativo |
| Métricas de negócio, dashboards, logs correlacionados ao trace | roadmap, Fase 8 | ativo |
| Logs JSON estruturados (revisar o que já existe da Fase 1) | roadmap, Fase 1 | ativo |
| SLOs, alertas e runbooks | roadmap, Fase 26 | ativo |
| Observabilidade de chamadas a LLM e custo por requisição | mercado | ativo |

## 2. Mensageria comparada

| Item | Origem | Status |
|---|---|---|
| RabbitMQ: exchange, routing key, ack, prefetch, DLQ | roadmap, Fase 7 | ativo |
| Worker de notificação: retry, DLQ, dedup | roadmap, Fase 7 | ativo |
| Push e SMS, múltiplos canais, preferências do cliente | backlog, domínio | ativo |
| SQS | pedido do usuário | ativo |
| EventBridge | pedido do usuário | ativo |
| NATS | backlog, arquitetura | ativo |
| Redis Streams | backlog, arquitetura | ativo |
| Comparação Kafka x RabbitMQ (Kafka como linha de base, sem estudar Kafka agora) | roadmap, Fase 7 | ativo |

## 3. Resiliência e caos

| Item | Origem | Status |
|---|---|---|
| Resilience4j: timeout, retry com backoff e jitter, circuit breaker, bulkhead | roadmap, Fase 10 | ativo |
| Load shedding e retry storm | roadmap, Fase 10 | ativo |
| Toxiproxy e matriz de falhas (PSP lento, 500, 429; Postgres e catálogo fora) | roadmap, Fase 10 | ativo |
| Chaos Mesh: pod kill, partição de rede | roadmap, Fase 20 | ativo |
| Experimentos: matar container, derrubar Postgres ou Redis, latência, consumidor lento, pressão de CPU e memória | roadmap, Fase 20 | ativo |
| Timeout e status HTTP em consultas síncronas | roadmap, Fase 4 | ativo |

## 4. APIs e contratos

| Item | Origem | Status |
|---|---|---|
| REST, OpenAPI, RFC 9457 Problem Details, versionamento `/api/v1` | tecnologia | ativo |
| Idempotência HTTP com `Idempotency-Key` | roadmap, Fase 5 | ativo |
| Pact: contract testing entre serviços | roadmap, Fase 9 | ativo |
| Protobuf, Buf e a virada para `mercatus-contracts` | tecnologia | ativo |
| Publicação versionada de contratos no GitHub Packages | backlog | ativo |
| gRPC numa consulta síncrona interna | backlog, arquitetura | ativo |
| Avro e Schema Registry (comparação com Protobuf) | backlog, arquitetura | ativo |
| GraphQL | backlog, arquitetura | ativo |
| BFF com frontend | backlog, arquitetura | ativo |
| Cliente HTTP declarativo (`@HttpExchange` ou OpenFeign) | backlog, arquitetura | ativo |

## 5. Concorrência e consistência de dados

| Item | Origem | Status |
|---|---|---|
| Optimistic lock (`@Version`) com 409 | roadmap, Fase 2 | ativo |
| `SELECT … FOR UPDATE`, `UPDATE … WHERE available >= q`, comparação das estratégias | roadmap, Fase 4 | ativo |
| Race condition, deadlock, ordem dos locks | roadmap, Fase 4 | ativo |
| Níveis de isolamento | roadmap, Fase 4 | ativo |
| `FOR UPDATE SKIP LOCKED` | tecnologia | ativo |
| Estoque sob concorrência: 100 requisições para 1 unidade | roadmap, Fase 4 | ativo |
| Job idempotente e expiração sem liberação dupla | roadmap, Fase 4 | ativo |
| Cupons e promoções: concorrência no limite de uso | backlog, domínio | ativo |

## 6. Dados e leitura

| Item | Origem | Status |
|---|---|---|
| Redis: cache-aside de SKU, TTL, invalidação por evento, hot key | roadmap, Fase 13 | ativo |
| Cache stampede e Redis fora (sistema segue, mais lento) | roadmap, Fase 13 | ativo |
| Redis para rate limit no gateway | tecnologia | ativo |
| OpenSearch: busca, filtros, reindexação, atraso entre fonte e índice | roadmap, Fase 14 | ativo |
| MongoDB com CQRS: histórico do pedido, projeção reconstruível por replay | roadmap, Fase 15 | ativo |
| Event Sourcing no Payment, com snapshots, comparado com CRUD | roadmap, Fase 16 | ativo |
| Datomic: histórico de preço, comparado com Postgres e MongoDB | roadmap, Fase 17 | ativo |
| Postgres avançado: EXPLAIN, índices, particionamento, JSONB | mercado | ativo |
| Cache de respostas de LLM e cache de embeddings | mercado | ativo |

## 7. Kubernetes e entrega

| Item | Origem | Status |
|---|---|---|
| k3d, Helm, probes, requests e limits, ConfigMap, Secret, Ingress | roadmap, Fase 21 | ativo |
| ClusterIP x headless no gateway; reinício de pod sem afetar roteamento | roadmap, Fase 21 | ativo |
| Argo CD e GitOps | roadmap, Fase 22 | ativo |
| Argo Rollouts: canary e blue/green com migrations expand/contract, banco e consumidores compartilhados | backlog, arquitetura | ativo |
| Pipeline de CI/CD por repositório | roadmap, Fase 22 | ativo |
| KEDA: autoscaling por consumer lag | backlog, plataforma | ativo |
| Testcontainers Cloud e ambientes efêmeros por PR | backlog, plataforma | ativo |
| CI incremental e detecção do que mudou | backlog, plataforma | ativo |

## 8. Nuvem, IaC e operação

| Item | Origem | Status |
|---|---|---|
| Terraform: VPC, EKS, RDS, GKE, Cloud SQL | roadmap, Fases 24 e 25 | ativo |
| Decisão gerenciado x cluster para Kafka, RabbitMQ e OpenSearch, com custo | roadmap, Fase 24 | ativo |
| External Secrets | roadmap, Fase 24 | ativo |
| Backup, restore, RPO e RTO medido | roadmap, Fase 27 | ativo |
| Capacity planning para 10x e 100x | roadmap, Fase 28 | ativo |
| Multi-região active/passive | roadmap, Fase 29 | ativo |
| Crossplane, Pulumi e infraestrutura como API | mercado | ativo |
| Backstage e plataforma interna (IDP) | mercado | ativo |
| Imutabilidade de infraestrutura | mercado | ativo |

## 9. Performance e JVM

| Item | Origem | Status |
|---|---|---|
| k6: 10, 100 e 1.000 req/s, p50, p95, p99, gargalo corrigido com antes e depois | roadmap, Fase 18 | ativo |
| JFR e async-profiler: CPU, alocação, GC | roadmap, Fase 19 | ativo |
| Análise de pinning e de pools | roadmap, Fase 19 | ativo |
| MVC x Virtual Threads x WebFlux | roadmap, Fase 19 | ativo |
| GraalVM native image: start e RAM | backlog, plataforma | ativo |
| Capacity planning comparado com o observado na Fase 18 | roadmap, Fase 28 | ativo |

## 10. Arquitetura de código e domínio

| Item | Origem | Status |
|---|---|---|
| DDD: agregado, value object, bounded context | roadmap, Fase 2 | ativo |
| Modelagem de variantes de produto | roadmap, Fase 2 | ativo |
| Snapshot x referência e máquina de estados | roadmap, Fase 5 | ativo |
| Hexagonal estrito x 3 camadas, com ArchUnit | backlog, arquitetura | ativo |
| JPA no domínio x hexagonal estrito | backlog, arquitetura | ativo |
| Maven: parent POM e BOM | roadmap, Fase 1 | ativo |
| Monorepo x multi-repo | backlog, arquitetura | ativo |
| Biblioteca técnica de borda compartilhada (web commons) | backlog, arquitetura | ativo |
| Biblioteca de domínio compartilhada | backlog, arquitetura | ativo |
| Feature flags com OpenFeature | backlog, plataforma | ativo |
| ADRs, C4 e trade-offs na comunicação técnica | mercado | ativo |

## 11. Regras de negócio e pagamentos

| Item | Origem | Status |
|---|---|---|
| Múltiplos centros de distribuição: escolha de CD, reserva distribuída, split de remessa | backlog, domínio | ativo |
| Frete calculado: cotação externa, nova invariante | backlog, domínio | ativo |
| Reembolso parcial e devolução pelo cliente | backlog, domínio | ativo |
| Pré-autorização e captura no cartão | backlog, domínio | ativo |
| Webhooks com HMAC | roadmap, Fase 7 | ativo |
| Reconciliação, estado `UNKNOWN`, PIX com expiração | roadmap, Fase 7 | ativo |
| Marketplace com múltiplos vendedores: split de pedido e pagamento | backlog, domínio | ativo |
| Novas tentativas de pagamento após recusa (depende de P-S Saga) | backlog, domínio | ativo, com dependência de Saga |
| Antifraude: decisão assíncrona no meio da saga (depende de P-S Saga) | backlog, domínio | ativo, com dependência de Saga |

## 12. IA aplicada em backend

| Item | Origem | Status |
|---|---|---|
| APIs de LLM: OpenAI, Anthropic e modelos locais | mercado | ativo |
| RAG: chunking, embeddings, busca vetorial e contexto para o LLM | mercado | ativo |
| Vector databases: pgvector, Qdrant, Weaviate | mercado | ativo |
| Roteamento de modelos e limites de contexto | mercado | ativo |
| Agentes e MCP | mercado | ativo |
| OWASP Top 10 para aplicações com LLM | mercado | ativo |

## 13. Segurança de borda e rede

| Item | Origem | Status |
|---|---|---|
| WAF: Coraza com OWASP CRS, Cloudflare, AWS WAF | backlog, plataforma | ativo |
| mTLS entre serviços | tecnologia | ativo |
| Service mesh: Linkerd, Istio, comparação com Consul Connect | backlog, plataforma | ativo |
| Gateway de infraestrutura: Kong e Envoy Gateway, comparado com Spring Cloud Gateway | backlog, plataforma | ativo |
| Kyverno, Gatekeeper e ValidatingAdmissionPolicy | backlog, plataforma | ativo |
| Supply chain: Dependabot, Trivy, Syft/SBOM, secret scanning, imagens assinadas | roadmap, Fase 23 | ativo |

## Pausados

### P-K Kafka

| Item | Origem | Status |
|---|---|---|
| Kafka Streams: agregações em tempo real | backlog, arquitetura | pausado |
| Debezium (CDC) como outbox, comparado ao polling | backlog, arquitetura | pausado |
| Cluster Kafka com 3 brokers, replicação, ISR, queda de broker | backlog, plataforma | pausado |
| Autenticação e ACL no Kafka (SASL/SCRAM) | backlog, plataforma | pausado |
| Redrive em massa da DLT | backlog, arquitetura | pausado |
| Fase 6.5, specs 3 a 6: partições, ordem por chave, saga travada, retenção, offsets, replay, lag | roadmap, Fase 6.5 | pausado |
| Limpeza de outbox e inbox | roadmap, Fase 5 | pausado |

### P-S Saga

| Item | Origem | Status |
|---|---|---|
| Saga coreografada num trecho do fluxo, comparada com a orquestração | backlog, arquitetura | pausado |
| Timeouts e recuperação da saga | roadmap, Fase 5 | pausado |

### P-A OAuth2 e Keycloak

| Item | Origem | Status |
|---|---|---|
| OAuth2, OIDC, JWT, RBAC, BOLA e IDOR | roadmap, Fase 6 | pausado |
| Keycloak pronto para ambientes reais (TLS, secret em cofre, realm sem usuários) | backlog, plataforma | pausado |
| Papéis por client no token (`fullScopeAllowed=false`) | backlog, plataforma | pausado |

---

## Dependências entre projetos

O que precisa estar pronto ou estudado antes de cada projeto. Docker e REST não entram aqui, porque já são conhecimento seu.

| Projeto | Precisa estar pronto antes | Observação |
|---|---|---|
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
