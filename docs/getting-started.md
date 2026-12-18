# Primeiros passos

## Pré-requisitos

- Docker com **Compose v2** (comando `docker compose`, sem hífen). Validado com Docker Desktop no macOS e no Windows 11 (WSL 2).
- RAM suficiente para o que você pretende subir (veja [Recursos](#recursos)).
- Acesso à internet na primeira subida: as imagens são baixadas (a do MongoDB Atlas Local tem ~1.4 GB).

## 1. Criar a rede compartilhada

Todos os composes declaram a rede como `external: true`, então ela precisa existir **antes** do primeiro
`docker compose up`:

```bash
docker network inspect shared_net >/dev/null 2>&1 || docker network create shared_net
```

Sem ela, o Compose falha com `network shared_net declared as external, but could not be found`.

## 2. Operação do dia a dia

Cada serviço é independente: entre na pasta e use o Compose normalmente.

```bash
cd postgres
docker compose up -d        # sobe (e baixa a imagem, se preciso)
docker compose ps           # estado e saúde
docker compose logs -f      # logs
docker compose stop         # para, mantendo container e dados
docker compose down         # remove o container, MANTÉM os volumes (dados)
docker compose down -v      # remove o container E os volumes (apaga os dados)
```

- **Ordem de subida:** livre. Não há dependência entre composes de pastas diferentes; só a `shared_net` precisa existir.
- **Dados:** ficam em volumes nomeados do Docker, **na sua máquina**. O repositório guarda apenas a configuração, não os dados.
- **Nome do volume** = `<pasta>_<volume>` (ex.: `postgres_postgres_data`). Por isso não se renomeiam as pastas.
- Credenciais e parâmetros de inicialização (ex.: `POSTGRES_PASSWORD`, `MARIADB_ROOT_PASSWORD`, `RABBITMQ_DEFAULT_USER`)
  **só valem na primeira inicialização**, com o volume vazio. Para mudá-los depois é preciso `docker compose down -v` (apaga os dados) ou alterar pelo próprio serviço.

### Deixar os containers prontos e ligar/desligar pelo Docker Desktop

Em vez de rodar `docker compose up -d` a cada uso, você pode **criar os containers uma vez, sem iniciá-los**, e
depois ligar e desligar cada serviço pelo Docker Desktop (aba **Containers**, botões ▶ e ■). Cada serviço aparece num
grupo com o nome da pasta (`postgres`, `mysql`...).

Para criar os containers de todos os serviços (a partir da raiz do repositório):

```bash
# bash / zsh
for s in postgres mysql mariadb redis rabbitmq localstack elasticsearch opensearch mongodb n8n; do
  docker compose --project-directory "$s" create
done
```

```powershell
# PowerShell (Windows)
foreach ($s in 'postgres','mysql','mariadb','redis','rabbitmq','localstack','elasticsearch','opensearch','mongodb','n8n') {
  docker compose --project-directory $s create
}
```

`create` baixa a imagem se preciso e cria o container parado, ligado aos mesmos volumes de sempre. Se o container já
existe, nada muda. Depois disso:

- **Ligar / desligar:** ▶ e ■ no Docker Desktop, ou `docker compose start` / `docker compose stop` na pasta do serviço.
- **Não use `docker compose down` nem a lixeira do Docker Desktop** se quiser manter esse modo: eles **apagam o
  container** (os dados ficam no volume). Para voltar a tê-lo pronto, rode o `create` de novo.
- **Elasticsearch:** ligue pelo ▶ do **grupo** `elasticsearch`, não só do container `elasticsearch-local`. Assim roda
  antes o `elasticsearch-sysctl-fix`, que reaplica o `vm.max_map_count` (o Docker Desktop perde esse ajuste a cada
  restart). É normal o `sysctl-fix` ficar como "Exited" logo depois: ele só aplica o ajuste e termina.
- **Mudou um `docker-compose.yml`?** O container existente não pega a mudança sozinho. Rode `docker compose up -d`
  na pasta do serviço para recriá-lo (os dados continuam no volume) e `docker compose stop` se não quiser deixá-lo ligado.
- Com `restart: unless-stopped`, um container que você deixou parado **continua parado** quando o Docker Desktop
  reinicia; só volta sozinho o que estava ligado.

## 3. Como os serviços se enxergam

| De onde | Como acessar o serviço | Exemplo |
|---|---|---|
| Outro container na `shared_net` (n8n, sua API) | **nome do host** + porta **interna** | `postgres:5432`, `rabbitmq:5672`, `redis:6379` |
| Seu computador (psql, Compass, navegador) | `localhost` + porta **publicada** | `localhost:5432`, `http://localhost:15672` |

Regras que evitam a maioria dos problemas:

- Dentro de um container, `localhost` é **o próprio container**. No n8n, nunca use `localhost` para falar com outro serviço.
- O nome DNS é o **nome do serviço/hostname** (coluna "Host" do README), não o `container_name`. Os dois resolvem na rede, mas a documentação usa sempre o nome curto.
- Se publicar a porta em outro número (`"3307:3306"`), isso só muda o acesso **do host**; entre containers continua a porta interna.
- Para sua própria API entrar na rede, adicione `networks: [shared_net]` (com `external: true`) ao compose dela.

## Recursos

Limites definidos em cada compose (`mem_limit` / `cpus`) e consumo **medido** com `docker stats --no-stream`:

| Serviço | Limite RAM | CPU | Consumo medido | Observação |
|---|---|---|---|---|
| n8n | **sem limite** | sem limite | não medido | único serviço sem limite, veja [n8n](services/n8n.md) |
| RabbitMQ | 512 MB | 1.0 | não medido | alarme de memória em 40% do limite |
| MongoDB Atlas Local | 2 GB | 2.0 | ~380 MB logo após subir; ~660 MB com índice de Search criado | 2 GB/2 CPUs é o mínimo oficial |
| Elasticsearch | 1.5 GB | 1.0 | ~850 MB parado; ~850 MB após indexar 51 docs | heap fixo em 512 MB |
| OpenSearch | 1.5 GB | 1.0 | ~885 MB parado; ~897 MB após indexar 2000 docs + k-NN | heap fixo em 512 MB |
| PostgreSQL | 512 MB | 1.0 | ~19 MB | |
| MariaDB | 512 MB | 1.0 | ~110 MB | |
| MySQL | 512 MB | 1.0 | ~186 MB parado; ~194 MB após inserir 50 mil linhas | |
| Redis | 256 MB | 0.5 | ~12 MB | `maxmemory` de 128 MB |
| LocalStack | 1 GB | 1.0 | ~95 MB parado; ~310 MB com S3/SQS/SNS/DynamoDB em uso | DynamoDB roda numa JVM |

- A soma dos **limites** (sem o n8n) é ~8.3 GB. O consumo real em repouso é bem menor, mas com tudo ligado
  ao mesmo tempo e sob carga você pode encostar na memória da VM do Docker Desktop. **Suba só o que for usar.**
- Ajuste a memória da VM em Docker Desktop → Settings → Resources. MongoDB Atlas Local + Elasticsearch juntos pedem, na prática, ≥ 4 GB livres
  (some ~1 GB se o OpenSearch também estiver ligado).
- Se um container é morto por falta de memória, ele sai com código **137**. Confirme com
  `docker inspect <container> --format '{{.State.OOMKilled}}'`.
- Espaço em disco: nenhum volume tem quota. Eles crescem com os dados dentro do disco virtual do Docker Desktop
  (Settings → Resources → Disk image size). O volume do MongoDB já ocupa ~210 MB vazio.

## Portas publicadas (conflitos)

| Porta | Serviço |
|---|---|
| 5678 | n8n |
| 5672 / 15672 | RabbitMQ (AMQP / UI) |
| 27017 | MongoDB |
| 9200 | Elasticsearch |
| 9201 | OpenSearch (9201 para não conflitar com o Elasticsearch) |
| 5432 | PostgreSQL |
| 3306 | MariaDB (conflita com um MySQL local) |
| 3307 | MySQL (3307 para não conflitar com o MariaDB) |
| 6379 | Redis (conflita com um Redis local) |
| 4566 | LocalStack (todos os serviços AWS) |

Erro `port is already allocated`: algo na sua máquina já usa a porta. Troque só o lado esquerdo do mapeamento
(`"3307:3306"`) e use `localhost:3307` do host.

## Segurança

Estas configurações são para **máquina de desenvolvimento**:

- Credenciais fixas e triviais estão no próprio repositório. Nunca coloque segredos reais aqui.
- Elasticsearch, OpenSearch, Redis e LocalStack **não têm autenticação**; Postgres, MariaDB, MySQL, MongoDB e RabbitMQ usam senhas óbvias
  (o `guest` do RabbitMQ foi liberado para conexões fora de `localhost`).
- As portas são publicadas como `"porta:porta"`, ou seja, **em todas as interfaces do seu computador**: qualquer
  máquina da mesma rede (Wi-Fi do escritório, café) pode alcançá-las. Em redes que você não controla, publique só no
  loopback (`"127.0.0.1:9200:9200"`) ou pare os serviços.

## Solução de problemas

| Sintoma | Causa provável e solução |
|---|---|
| `network shared_net declared as external, but could not be found` | Rede não criada. Rode o comando da seção 1. |
| `port is already allocated` | Conflito de porta, veja acima. |
| Container reinicia em loop | `docker compose logs <servico>`. Em geral, credencial abaixo do mínimo da imagem; no Elasticsearch, `vm.max_map_count` baixo. |
| Primeira subida interrompida (Docker Desktop fechado, container parado) | MySQL: loop com `data files are corrupt`. MariaDB: `healthy`, mas `Host ... is not allowed to connect`. MongoDB: sai com código 2 após `ReplicaSetNoPrimary`/`RSGhost`. Sem dados a perder: `docker compose down -v` e `docker compose up -d` na pasta do serviço. |
| Container some com código 137 | Se `OOMKilled` for `true`, falta de memória: aumente `mem_limit` e/ou a RAM do Docker Desktop. Se for `false`, o Docker matou o processo por não parar dentro do `stop_grace_period` (era o caso do MongoDB, já corrigido). |
| Container parado com código 143 | Normal em serviços Java (OpenSearch, Elasticsearch): a JVM saiu pelo SIGTERM do Stop. |
| Elasticsearch não sobe (`max virtual memory areas`) | O serviço auxiliar `sysctl-fix` já tenta corrigir; veja [Elasticsearch](services/elasticsearch.md). |
| Compass/cliente não conecta no MongoDB | Faltou `directConnection=true&authSource=admin`, veja [MongoDB](services/mongodb.md). |
| Compass conecta, mas não mostra `admin`, `config` e `local` | Desde o Compass 1.53.1 esses bancos ficam ocultos por padrão. Ative a exibição de namespaces ocultos em Settings → General. |
| Container sumiu do Docker Desktop | Foi removido por `docker compose down` ou pela lixeira. Os dados estão no volume: recrie com `docker compose create` (parado) ou `up -d` (ligado). |
| `pull access denied` / `401 UNAUTHORIZED` no pull | A imagem não está mais disponível no registry. Foi o que aconteceu com o MinIO, removido do repositório. |
| Serviço subiu "vazio" depois de renomear a pasta | O Compose criou volumes novos com o nome novo; os dados antigos estão em `<pastaantiga>_<volume>`. |
| `docker compose ls` mostra caminho antigo | Os rótulos do container guardam onde ele foi criado; atualizam no próximo `docker compose up -d`. |

## Usando em outro computador

```bash
git clone <url-do-repositorio> dockyard && cd dockyard
docker network create shared_net
cd <servico> && docker compose up -d
```

Os dados **não** vão junto (ficam em volumes locais). Para levar dados, exporte/importe pelo próprio serviço
(`pg_dump`, `mysqldump`, `mongodump`, etc.).
