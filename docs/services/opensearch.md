# OpenSearch

Nó único, **sem autenticação e sem TLS**, com o mínimo de recursos que ainda indexa, consulta e faz busca vetorial (k-NN).
É o fork open source (Apache 2.0) do Elasticsearch mantido pela OpenSearch Software Foundation; a API REST é muito parecida,
mas as versões não são compatíveis entre si (cliente, índices e plugins).

| | |
|---|---|
| Compose | [`opensearch/docker-compose.yml`](../../opensearch/docker-compose.yml) |
| Imagem | `opensearchproject/opensearch:3.10.1` (versão fixa, ~2.9 GB) |
| Container / host na rede | `opensearch-local` / `opensearch` |
| Porta | `9201` no host → `9200` no container (a `9200` do host é do Elasticsearch). A `9300` (transporte) e a `9600` (Performance Analyzer) não são publicadas |
| Credenciais | nenhuma |
| Volume | `opensearch_data` (`/usr/share/opensearch/data`) |
| Recursos | heap `-Xms512m -Xmx512m`, `mem_limit: 1.5g`, `cpus: 1.0` |
| Healthcheck | `curl -sf http://localhost:9200/_cluster/health` |

## Conectar

| De onde | Endereço |
|---|---|
| Container / n8n | `http://opensearch:9200` |
| Seu computador | `http://localhost:9201` |

```bash
curl http://localhost:9201
curl "http://localhost:9201/_cluster/health?pretty"
```

A subida leva ~50 segundos até o `healthy` (mais lenta que a do Elasticsearch, porque a imagem carrega ~25 plugins).

Elasticsearch e OpenSearch podem rodar ao mesmo tempo: na rede são hosts diferentes (`elasticsearch:9200` e `opensearch:9200`),
e no host as portas são `9200` e `9201`.

## Configurações não óbvias

- **`DISABLE_SECURITY_PLUGIN=true` + `DISABLE_INSTALL_DEMO_CONFIG=true`:** desliga autenticação e TLS. Sem isso a imagem
  (desde a 2.12) exige `OPENSEARCH_INITIAL_ADMIN_PASSWORD` com senha forte e sobe só em HTTPS com certificados demo.
- **`node.store.allow_mmap=false`:** o OpenSearch, como o Elasticsearch, exige `vm.max_map_count >= 262144` quando usa mmap nos
  arquivos de índice. Com o mmap desligado essa exigência some, e por isso este compose **não precisa** do container privilegiado
  `sysctl-fix` que o Elasticsearch usa. O custo é leitura de índice um pouco mais lenta, irrelevante em volume de teste.
- **`DISABLE_PERFORMANCE_ANALYZER_AGENT_CLI=true`:** o agente do Performance Analyzer roda numa segunda JVM; desligado, sobra um
  único processo Java.

## Limitações e pontos de atenção

- **Sem segurança alguma**: qualquer cliente que alcance a porta lê, grava e apaga índices. A `9201` é publicada em todas as
  interfaces, então qualquer máquina da sua rede local alcança. O log avisa isso na subida
  (`Security plugin installed but disabled`), e é esperado.
- **Memória apertada por desenho.** Heap de 512 MB; o processo inteiro usa ~885 MB parado e ~900 MB após indexar 2000 documentos
  (~58% de 1.5 GB). Para volumes maiores, ou para usar os plugins de ML/neural search com modelos, aumente o heap **e** o `mem_limit`
  juntos (heap ≤ 50% do limite).
- **Cluster de 1 nó:** crie índices com `"number_of_replicas": 0` para ficarem `green` (com réplica ficam `yellow`).
- **Plugins incluídos** (k-NN, SQL/PPL, alerting, anomaly detection, ML, index management etc.) vêm todos carregados; nenhum foi
  removido. Só o k-NN foi exercitado.
- **Erros esperados no log:** `ERROR ... performance-analyzer.properties failed` e um stack trace do `PluginsService` na subida
  vêm do plugin Performance Analyzer, que fica sem configuração com o agente desligado. Não afetam o nó. Também são normais os
  avisos `SLF4J`, `sun.misc.Unsafe` e o do `SQLPlugin` sobre `masterkey` (só necessário para *datasources* do SQL).
- **Índice `top_queries-*`** aparece sozinho: é do plugin Query Insights.
- **Código de saída 143 ao parar** (`Exited (143)`) é normal: a JVM recebe o SIGTERM, fecha em ~1 s e sai com 128 + 15.
- **Sem OpenSearch Dashboards** (só a API REST).
- **Limites de disco** (watermarks): acima de ~85% de disco usado na VM do Docker ele para de alocar shards; acima de ~95% os
  índices ficam somente leitura.
- Versão **fixa** (3.10.1). Atualizar dentro da linha 3.x mantém os dados; voltar de versão ou pular majors pode exigir recriar o volume.
- Os clientes do Elasticsearch (incluindo versões recentes do node *Elasticsearch* do n8n) podem recusar falar com o OpenSearch
  por checagem de produto/versão. Use o cliente do OpenSearch ou o node **HTTP Request**.

## Validação realizada

Windows 11 + Docker Desktop (WSL 2), 27/11/2026:

- `healthy` em ~52 s, cluster `green` em 1 nó, na `shared_net` (ao mesmo tempo que o Elasticsearch).
- A partir de outro container na `shared_net` (`http://opensearch:9200`): criação de índice, *bulk* de 2000 documentos sem erros,
  `_count`, busca por texto, agregação (`avg`) e índice k-NN (`knn_vector`, dimensão 3) retornando os vizinhos corretos.
- Do host (`localhost:9201`): leitura, escrita (`201`) e consulta k-NN.
- Persistência: os índices continuaram lá após `docker stop` / `docker start`.
- Memória: ~885 MB parado, ~897 MB após a carga (58% do limite); `OOMKilled=false`. Índices de teste removidos.
- **Não testado:** o node do n8n, plugins além do k-NN (SQL, alerting, ML, neural search), a subida com `vm.max_map_count`
  baixo (o valor da VM já estava em 262144, aplicado pelo `sysctl-fix` do Elasticsearch), macOS e Linux nativo.
