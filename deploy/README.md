# Deploiement

`compose.yaml` decrit la pile OdyssAI complete : `db` (Postgres avec pgvector), `redis`, `migrate` (ponctuel), `api`, `worker` et `web`. Aucun port n'est publie : le reverse proxy joint `api` et `web` par leurs alias sur le reseau externe. Les images applicatives viennent de `.github/workflows/image.yml` (`jyok1m/odyssai-{api,worker,web,migrate}`).

Les valeurs concretes et les secrets vivent dans le depot d'environnement, pas ici.

## Variables

Obligatoires (le compose refuse de demarrer sans elles) :

| Variable | Role |
| --- | --- |
| `ODYSSAI_API_IMAGE`, `ODYSSAI_WORKER_IMAGE`, `ODYSSAI_WEB_IMAGE`, `ODYSSAI_MIGRATE_IMAGE` | Images : tag `sha-<commit>` et digest `@sha256:<digest>`. Le web a deux tags par commit, `sha-<commit>` (URLs de prod) et `sha-<commit>-dev` (URLs de dev). |
| `PROXY_NETWORK` | Reseau Docker externe du reverse proxy (un par environnement). |
| `PROXY_ALIAS_PREFIX` | Prefixe des alias sur ce reseau (`<prefixe>-api.traefik.internal`, `<prefixe>-web.traefik.internal`). Distinct par environnement : Traefik rejoint tous les reseaux et un alias commun resoudrait vers l'une ou l'autre pile. |
| `POSTGRES_PASSWORD`, `REDIS_PASSWORD` | Mots de passe. Hexadecimaux ou alphanumeriques : ils entrent dans une URL (et `REDIS_PASSWORD` dans une configuration Redis entre guillemets). |
| `API_BASE_URL`, `WEB_BASE_URL`, `SITE_URL` | Origines publiques de l'API et du web. `SITE_URL` doit egaler celle figee dans l'image web au build. |
| `KEYCLOAK_ISSUER`, `KEYCLOAK_CLIENT_ID`, `KEYCLOAK_CLIENT_SECRET` | Authentification, requises par l'API tant qu'elle passe par Keycloak. |
| `LLM_GUIDE_MODEL`, `LLM_GUIDE_PRICE_INPUT_USD_PER_MTOK`, `LLM_GUIDE_PRICE_OUTPUT_USD_PER_MTOK` | Modele du guide du site, sans valeur par defaut dans l'application. |
| `GUIDE_IP_HASH_SECRET`, `TURNSTILE_SECRET_KEY` | Secrets du guide. Une cle Turnstile de test est refusee en production. |
| `TRUST_PROXY` | Nombre de sauts de proxy dont l'API croit `X-Forwarded-For` : `2` derriere Cloudflare puis Traefik, `false` sans proxy. Obligatoire : un oubli ferait voir l'IP du proxy a la limitation de debit par IP. |

Facultatives, avec le defaut du compose :

| Variable | Defaut | Role |
| --- | --- | --- |
| `ODYSSAI_ENV` | `development` | `development`, `staging` ou `production` : decide du mode Stripe autorise. |
| `POSTGRES_DB`, `POSTGRES_USER` | `odyssai` | Base et proprietaire (un seul role, application et migrations). |
| `REDIS_MAXMEMORY` | `192mb` | A garder sous `REDIS_MEM_LIMIT`. |
| `REDIS_MEM_LIMIT`, `DB_MEM_LIMIT`, `API_MEM_LIMIT`, `WORKER_MEM_LIMIT`, `WEB_MEM_LIMIT`, `MIGRATE_MEM_LIMIT` | `256m`, `512m`, `512m`, `512m`, `512m`, `512m` | Plafonds memoire. |
| `API_HEAP_MB`, `WORKER_HEAP_MB`, `WEB_HEAP_MB` | `384` | Tas V8, a garder sous le plafond du service : V8 s'arrete avec une trace au lieu d'un SIGKILL. |
| `PG_SHARED_BUFFERS`, `PG_EFFECTIVE_CACHE_SIZE`, `PG_MAX_CONNECTIONS` | `128MB`, `384MB`, `50` | Reglages Postgres, a reduire avec `DB_MEM_LIMIT`. |

Transmises a l'API ou au worker seulement si definies (sinon l'application prend son propre defaut) : `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM_NAME`, `CONTACT_TO`, `STRIPE_PRIVATE_KEY`, `STRIPE_WEBHOOK_SECRET`, `OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `LANGSMITH_TRACING`, `LANGSMITH_ENDPOINT`, `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT`, `LLM_GUIDE_PROVIDER`, `LLM_GUIDE_EXTRA_BODY`, `LLM_GUIDE_TEMPERATURE`, `LLM_GUIDE_MAX_OUTPUT_TOKENS`, `LLM_NARRATOR_PROVIDER`, `LLM_NARRATOR_EXTRA_BODY`, `LLM_NARRATOR_PRICE_INPUT_USD_PER_MTOK`, `LLM_NARRATOR_PRICE_OUTPUT_USD_PER_MTOK`, `LLM_EMBED_MODEL`, `LLM_EMBED_DIMENSIONS`, `MODERATION_MODEL`, `MODERATION_MAX_OUTPUT_TOKENS`, `GUIDE_ENABLED`, `GUIDE_DAILY_BUDGET_USD`, `GUIDE_RATE_PER_HOUR`, `GUIDE_RATE_PER_DAY`, `GUIDE_MAX_CONCURRENT`, `GUIDE_PASS_QUESTIONS`, `GUIDE_PASS_TTL_SECONDS`, `GUIDE_LOG_RETENTION_DAYS`, `TURN_RATE_PER_HOUR`, `TURN_RATE_PER_DAY`, `WORKER_CONCURRENCY`. Une variable ajoutee a l'application doit l'etre aussi dans `compose.yaml` : seules celles listees traversent vers les conteneurs, et le worker ne recoit ni Stripe, ni SMTP, ni Turnstile.

## Reseaux

- `internal` (`internal: true`) : `db`, `redis`, `migrate`, `api`, `worker`. Postgres, Redis et `migrate` ne sont que sur ce reseau, sans sortie.
- `${PROXY_NETWORK}` (externe) : `api` (alias `<prefixe>-api.traefik.internal`, port 3001), `web` (alias `<prefixe>-web.traefik.internal`, port 3000) et `worker`, sans alias. C'est la seule sortie vers l'exterieur (modeles, Stripe, Turnstile, SMTP) : `web` n'est que sur ce reseau (il appelle l'API par son URL publique, jamais par `internal`).

## Redis

Le mot de passe n'est ni dans un fichier versionne, ni dans la ligne de commande du processus (visible par `ps`), ni dans la commande de `docker inspect` (qui montre `$REDIS_PASSWORD`). Le conteneur lance `redis-server -` : la configuration arrive par l'entree standard, avec un `include` de `redis.conf` (sans secret : AOF, `noeviction`, commandes dangereuses renommees), puis `requirepass` et `maxmemory` lus de l'environnement. La variable d'environnement du conteneur reste lisible par `docker inspect`, comme celles de toutes les autres piles. Le healthcheck s'authentifie par `REDISCLI_AUTH`, sans mot de passe en argv.

## migrate et Komodo

`migrate` est un service ordinaire qui sort en 0 : `api` et `worker` attendent `service_completed_successfully`, et un `up -d` echoue si la migration echoue. Komodo v2.3.4 calcule l'etat de la Stack sur tous ses conteneurs : un conteneur sorti parmi des conteneurs en marche donne `Unhealthy` (`get_stack_state_from_containers`, `bin/core/src/helpers/query.rs`). La Stack doit donc declarer `ignore_services = ["migrate"]`, prevu pour ce cas (un service d'init sorti). Un `migrate` en echec reste visible : le Deploy echoue.

## Ecritures a l'execution

Toutes les images tournent sans root (`node`, `postgres`, `redis`), avec `read_only: true`, `cap_drop: ALL` et `no-new-privileges`. Ecritures permises :

- `db-data` et `redis-data` : volumes nommes (Postgres, AOF Redis).
- `/tmp` en tmpfs plafonne sur chaque service (le `HOME` de `migrate` y pointe, la CLI Prisma y ecrit).
- `/run/postgresql` en tmpfs pour `db`.
- `web` : `/app/apps/web/.next/cache` en tmpfs de 64 Mo. C'est la seule ecriture de Next a l'execution : le cache de `/_next/image` (`cache/images`). Un tmpfs compte dans le plafond memoire du conteneur, d'ou la taille bornee ; plein, Next journalise l'echec d'ecriture et sert l'image sans cache (verifie).

## Developpement : tunnel

`compose.tunnel.yaml` publie Postgres et Redis sur `127.0.0.1` de l'hote, pour un tunnel SSH depuis le poste (`make tunnel`). Desactive par defaut, a ajouter en second fichier de la Stack de dev seulement :

```bash
docker compose -f compose.yaml -f compose.tunnel.yaml up -d
```

Ports hote : `PG_HOST_PORT` (defaut `15432`) et `REDIS_HOST_PORT` (defaut `16379`). L'adresse `127.0.0.1` est fixe. Les deux services rejoignent alors un pont ordinaire, donc ont une sortie reseau.

## Donnees

`db` : volume `db-data` monte sur `/var/lib/postgresql` (depuis la 18, PGDATA est un niveau plus bas). Le dump se restaure sans les roles : les mots de passe viennent de `POSTGRES_PASSWORD` au premier demarrage d'un volume vide. `redis` : volume `redis-data` (sessions et file BullMQ).
