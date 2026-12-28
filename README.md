# labs-doc

Repositório de estudos de arquitetura. Este README é o mapa geral: os projetos de estudo, o que cada um cobre e o que precisa estar pronto antes de cada um.

Arquivos:
- `README.md`: este mapa geral.
- `CLAUDE.md`: instruções para o Claude ao trabalhar neste repositório.

Origem dos itens: **estudo** (tema de arquitetura já planejado para estudo), **mercado** (pesquisa de 2026 sobre o que o mercado pede) e **pedido do usuário**.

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
| OpenTelemetry, Micrometer, grafana/otel-lgtm | estudo | ativo |
| Traces HTTP, JDBC e propagação de contexto entre serviços | estudo | ativo |
| Kafka como ponto observado: lag, hops de mensagem, trace atravessando tópico | estudo | ativo |
| Métricas RED e USE, cardinalidade | estudo | ativo |
| Métricas de negócio, dashboards, logs correlacionados ao trace | estudo | ativo |
| Logs JSON estruturados | estudo | ativo |
| SLOs, alertas e runbooks | estudo | ativo |
| Observabilidade de chamadas a LLM e custo por requisição | mercado | ativo |

## 2. Mensageria comparada

| Item | Origem | Status |
|---|---|---|
| RabbitMQ: exchange, routing key, ack, prefetch, DLQ | estudo | ativo |
| Worker de notificação: retry, DLQ, dedup | estudo | ativo |
| Push e SMS, múltiplos canais, preferências do usuário | estudo | ativo |
| SQS | pedido do usuário | ativo |
| EventBridge | pedido do usuário | ativo |
| NATS | estudo | ativo |
| Redis Streams | estudo | ativo |
| Comparação Kafka x RabbitMQ (Kafka como linha de base, sem estudar Kafka agora) | estudo | ativo |

## 3. Resiliência e caos

| Item | Origem | Status |
|---|---|---|
| Resilience4j: timeout, retry com backoff e jitter, circuit breaker, bulkhead | estudo | ativo |
| Load shedding e retry storm | estudo | ativo |
| Toxiproxy e matriz de falhas (PSP lento, 500, 429; banco e catálogo fora) | estudo | ativo |
| Chaos Mesh: pod kill, partição de rede | estudo | ativo |
| Experimentos: matar container, derrubar Postgres ou Redis, latência, consumidor lento, pressão de CPU e memória | estudo | ativo |
| Timeout e status HTTP em consultas síncronas | estudo | ativo |

## 4. APIs e contratos

| Item | Origem | Status |
|---|---|---|
| REST, OpenAPI, RFC 9457 Problem Details, versionamento `/api/v1` | estudo | ativo |
| Idempotência HTTP com `Idempotency-Key` | estudo | ativo |
| Pact: contract testing entre serviços | estudo | ativo |
| Protobuf e Buf: detecção de quebra de contrato | estudo | ativo |
| Publicação versionada de contratos no GitHub Packages | estudo | ativo |
| gRPC numa consulta síncrona interna | estudo | ativo |
| Avro e Schema Registry (comparação com Protobuf) | estudo | ativo |
| GraphQL | estudo | ativo |
| BFF com frontend | estudo | ativo |
| Cliente HTTP declarativo (`@HttpExchange` ou OpenFeign) | estudo | ativo |

## 5. Concorrência e consistência de dados

| Item | Origem | Status |
|---|---|---|
| Optimistic lock (`@Version`) com 409 | estudo | ativo |
| `SELECT … FOR UPDATE`, `UPDATE … WHERE available >= q`, comparação das estratégias | estudo | ativo |
| Race condition, deadlock, ordem dos locks | estudo | ativo |
| Níveis de isolamento | estudo | ativo |
| `FOR UPDATE SKIP LOCKED` | estudo | ativo |
| Estoque sob concorrência: 100 requisições para 1 unidade | estudo | ativo |
| Job idempotente e expiração sem liberação dupla | estudo | ativo |
| Cupons e promoções: concorrência no limite de uso | estudo | ativo |

## 6. Dados e leitura

| Item | Origem | Status |
|---|---|---|
| Redis: cache-aside, TTL, invalidação por evento, hot key | estudo | ativo |
| Cache stampede e Redis fora (sistema segue, mais lento) | estudo | ativo |
| Redis para rate limit | estudo | ativo |
| OpenSearch: busca, filtros, reindexação, atraso entre fonte e índice | estudo | ativo |
| MongoDB com CQRS: projeção de histórico reconstruível por replay | estudo | ativo |
| Event Sourcing de um agregado, com snapshots, comparado com CRUD | estudo | ativo |
| Datomic: histórico de preço, comparado com Postgres e MongoDB | estudo | ativo |
| Postgres avançado: EXPLAIN, índices, particionamento, JSONB | mercado | ativo |
| Cache de respostas de LLM e cache de embeddings | mercado | ativo |

## 7. Kubernetes e entrega

| Item | Origem | Status |
|---|---|---|
| k3d, Helm, probes, requests e limits, ConfigMap, Secret, Ingress | estudo | ativo |
| ClusterIP x headless no gateway; reinício de pod sem afetar roteamento | estudo | ativo |
| Argo CD e GitOps | estudo | ativo |
| Argo Rollouts: canary e blue/green com migrations expand/contract, banco e consumidores compartilhados | estudo | ativo |
| Pipeline de CI/CD por repositório | estudo | ativo |
| KEDA: autoscaling por consumer lag | estudo | ativo |
| Testcontainers Cloud e ambientes efêmeros por PR | estudo | ativo |
| CI incremental e detecção do que mudou | estudo | ativo |

## 8. Nuvem, IaC e operação

| Item | Origem | Status |
|---|---|---|
| Terraform: VPC, EKS, RDS, GKE, Cloud SQL | estudo | ativo |
| Decisão gerenciado x cluster para Kafka, RabbitMQ e OpenSearch, com custo | estudo | ativo |
| External Secrets | estudo | ativo |
| Backup, restore, RPO e RTO medido | estudo | ativo |
| Capacity planning para 10x e 100x | estudo | ativo |
| Multi-região active/passive | estudo | ativo |
| Crossplane, Pulumi e infraestrutura como API | mercado | ativo |
| Backstage e plataforma interna (IDP) | mercado | ativo |
| Imutabilidade de infraestrutura | mercado | ativo |

## 9. Performance e JVM

| Item | Origem | Status |
|---|---|---|
| k6: 10, 100 e 1.000 req/s, p50, p95, p99, gargalo corrigido com antes e depois | estudo | ativo |
| JFR e async-profiler: CPU, alocação, GC | estudo | ativo |
| Análise de pinning e de pools | estudo | ativo |
| MVC x Virtual Threads x WebFlux | estudo | ativo |
| GraalVM native image: start e RAM | estudo | ativo |
| Capacity planning comparado com o observado em carga | estudo | ativo |

## 10. Arquitetura de código e domínio

| Item | Origem | Status |
|---|---|---|
| DDD: agregado, value object, bounded context | estudo | ativo |
| Modelagem de variantes de produto | estudo | ativo |
| Snapshot x referência e máquina de estados | estudo | ativo |
| Hexagonal estrito x 3 camadas, com ArchUnit | estudo | ativo |
| JPA no domínio x hexagonal estrito | estudo | ativo |
| Maven: parent POM e BOM | estudo | ativo |
| Monorepo x multi-repo | estudo | ativo |
| Biblioteca técnica de borda compartilhada (web commons) | estudo | ativo |
| Biblioteca de domínio compartilhada | estudo | ativo |
| Feature flags com OpenFeature | estudo | ativo |
| ADRs, C4 e trade-offs na comunicação técnica | mercado | ativo |

## 11. Regras de negócio e pagamentos

| Item | Origem | Status |
|---|---|---|
| Múltiplos centros de distribuição: escolha de CD, reserva distribuída, split de remessa | estudo | ativo |
| Frete calculado: cotação externa, nova invariante | estudo | ativo |
| Reembolso parcial e devolução pelo cliente | estudo | ativo |
| Pré-autorização e captura no cartão | estudo | ativo |
| Webhooks com HMAC | estudo | ativo |
| Reconciliação, estado `UNKNOWN`, PIX com expiração | estudo | ativo |
| Marketplace com múltiplos vendedores: split de pedido e pagamento | estudo | ativo |
| Novas tentativas de pagamento após recusa (depende de P-S Saga) | estudo | ativo, com dependência de Saga |
| Antifraude: decisão assíncrona no meio da saga (depende de P-S Saga) | estudo | ativo, com dependência de Saga |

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
| WAF: Coraza com OWASP CRS, Cloudflare, AWS WAF | estudo | ativo |
| mTLS entre serviços | estudo | ativo |
| Service mesh: Linkerd, Istio, comparação com Consul Connect | estudo | ativo |
| Gateway de infraestrutura: Kong e Envoy Gateway, comparado com Spring Cloud Gateway | estudo | ativo |
| Kyverno, Gatekeeper e ValidatingAdmissionPolicy | estudo | ativo |
| Supply chain: Dependabot, Trivy, Syft/SBOM, secret scanning, imagens assinadas | estudo | ativo |

## Pausados

### P-K Kafka

| Item | Origem | Status |
|---|---|---|
| Kafka Streams: agregações em tempo real | estudo | pausado |
| Debezium (CDC) como outbox, comparado ao polling | estudo | pausado |
| Cluster Kafka com 3 brokers, replicação, ISR, queda de broker | estudo | pausado |
| Autenticação e ACL no Kafka (SASL/SCRAM) | estudo | pausado |
| Redrive em massa de tópico de mensagens com erro (DLT) | estudo | pausado |
| Partições, ordem por chave, offsets, replay e consumer lag | estudo | pausado |
| Limpeza de outbox e inbox | estudo | pausado |

### P-S Saga

| Item | Origem | Status |
|---|---|---|
| Saga coreografada num trecho do fluxo, comparada com a orquestração | estudo | pausado |
| Timeouts e recuperação da saga | estudo | pausado |

### P-A OAuth2 e Keycloak

| Item | Origem | Status |
|---|---|---|
| OAuth2, OIDC, JWT, RBAC, BOLA e IDOR | estudo | pausado |
| Keycloak pronto para ambientes reais (TLS, secret em cofre, realm sem usuários) | estudo | pausado |
| Papéis por client no token (`fullScopeAllowed=false`) | estudo | pausado |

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
