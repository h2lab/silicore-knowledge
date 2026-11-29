<!--
SPDX-FileCopyrightText: 2026 H2Lab Development Team
SPDX-License-Identifier: Apache-2.0
-->

# Docker quickstart

This guide builds the image, deploys it on Linux and imports a first document. It starts with
lexical search: no embedding model is needed. The service returns passages with provenance, not
generated answers. Allow time for document review and threshold calibration before exposing it
to users or agents.

The commands use the [example Compose file](../docker-compose.yml): `knowledge` is published
only on the host's `127.0.0.1:8080`, and Qdrant has no published port. Named volumes preserve
the workspace and Qdrant data. For other configurations and detailed procedures, see the
[operations guide](operations.md).

## 1. Build the image

On a build machine with Docker, Compose and the source checkout, build the image for the
**target Linux architecture**. The simplest option is to build on the target itself:

```sh
docker build --build-arg EXTRAS=pdf -t silicore-knowledge:latest .
docker pull qdrant/qdrant:v1.20.2
```

Run these commands at the checkout root. The `pdf` extra provides PDF import and lexical
search; SVD import is also supported. The example Compose still starts Qdrant, even with
embeddings disabled.

For a different target architecture, use a configured Docker Buildx builder with the necessary
cross-platform support, or build natively on the target. For example, on a Buildx setup able to
build `linux/arm64` images:

```sh
docker buildx build --platform linux/arm64 --load --build-arg EXTRAS=pdf \
  -t silicore-knowledge:latest .
docker pull --platform linux/arm64 qdrant/qdrant:v1.20.2
```

Check the target architecture (`uname -m`) and the image architecture
(`docker image inspect silicore-knowledge:latest --format '{{.Os}}/{{.Architecture}}'`).
`aarch64` corresponds to `linux/arm64`. Both images must be compatible with the target.

## 2. Transfer and prepare the deployment

If building on the target, use the checkout as the deployment directory and skip the transfer.
Otherwise, on the build machine replace `operator@linux-host` with the deployment account:

```sh
ssh operator@linux-host 'mkdir -p ~/silicore-knowledge'
scp -r docker-compose.yml .env.example config operator@linux-host:~/silicore-knowledge/
docker save silicore-knowledge:latest qdrant/qdrant:v1.20.2 \
  | ssh operator@linux-host docker load
```

Transfer only to an authorized host over a trusted connection. On the target, work consistently
from the deployment directory, for example `cd ~/silicore-knowledge`. When deploying a prebuilt
image without the checkout, remove the `build:` block **under `knowledge`** from the deployed
`docker-compose.yml`, but keep `image: silicore-knowledge:latest` and the other settings. Do not
use `--build` on the target.

The following steps assume a **new** deployment. Do not overwrite an existing `.env`,
configuration, workspace lock or volumes. For an existing installation, see
[updating the service](#8-update-and-maintain).

```sh
mkdir -p models
cp .env.example .env
chmod 600 .env
```

Edit `.env` privately:

1. Generate two different secrets with `openssl rand -hex 32` (run it twice). Set
   `KNOWLEDGE_READ_TOKEN` and `KNOWLEDGE_ADMIN_TOKEN` to the respective values. Never commit or
   share `.env`; keep the admin token out of reader clients.
2. Leave `KNOWLEDGE_ALLOWED_DOCUMENTS='[]'` and `KNOWLEDGE_EMBEDDINGS=false` initially. An empty
   list denies all reader access.
3. Leave `KNOWLEDGE_MIN_SCORE` unset until calibration. One-off commands below explicitly use
   zero; do not start the API with zero.

The container runs as UID 10001 and must traverse and read `config/`. If necessary, on a
filesystem with ACL support:

```sh
setfacl -m u:10001:--x config config/eval
setfacl -m u:10001:r-- config/corpus.yaml config/corpus.lock.json \
  config/concepts.yaml config/taxonomy.yaml config/eval/questions.yaml
```

Ensure parent directories are traversable too. Repeat the relevant file ACL when replacing a
file. Never grant this access to secret files.

## 3. Import into quarantine

Initialize the writable workspace lock **once**, from the reviewed shipped lock:

```sh
KNOWLEDGE_MIN_SCORE=0 docker compose run --rm --no-deps --entrypoint /bin/sh knowledge -c \
  'if [ -e /var/lib/silicore-knowledge/corpus.lock.json ]; then
     echo "Workspace lock exists; compare it before changing it."
   else
     cp /corpus/corpus.lock.json /var/lib/silicore-knowledge/corpus.lock.json
   fi'
```

Preview and import one document from the `st-documents` source in
[`config/corpus.yaml`](../config/corpus.yaml):

```sh
KNOWLEDGE_MIN_SCORE=0 docker compose run --rm --no-deps knowledge sync \
  --manifest /corpus/corpus.yaml --lock /var/lib/silicore-knowledge/corpus.lock.json \
  --source st-documents --limit 1 --dry-run
KNOWLEDGE_MIN_SCORE=0 docker compose run --rm --no-deps knowledge sync \
  --manifest /corpus/corpus.yaml --lock /var/lib/silicore-knowledge/corpus.lock.json \
  --source st-documents --limit 1
KNOWLEDGE_MIN_SCORE=0 docker compose run -T --rm --no-deps knowledge audit --quarantined
```

Sync needs network access to the manifest's allowed HTTPS hosts. Check its reported errors.
The last command prints one JSON record per quarantined document, including its `document_id`
and `content_hash` (SHA-256). `audit --quarantined-ids` prints IDs alone.

For a first-seen URL without a pinned hash, sync records the downloaded hash in the workspace
lock. This is trust on first use, **not** authentication of the source. Prefer a hash verified
independently. Review the [lock maintenance procedure](operations.md#5-update-the-corpus-and-maintain-the-lock)
before reconciling workspace and repository locks.

## 4. Review and release

For each document, replace `DOCUMENT_ID` with its exact ID:

```sh
KNOWLEDGE_MIN_SCORE=0 docker compose run --rm --no-deps knowledge screen DOCUMENT_ID
```

Independently obtain and review the exact original file, and compare `sha256sum reviewed-file.pdf`
(or `.svd`) to its `content_hash`. Screening is heuristic; `rules=none` is not proof of safety.
After a human approves the exact bytes:

```sh
KNOWLEDGE_MIN_SCORE=0 docker compose run --rm --no-deps knowledge release DOCUMENT_ID
KNOWLEDGE_MIN_SCORE=0 docker compose run --rm --no-deps knowledge audit DOCUMENT_ID
```

Release verifies the hash and indexes the document. If indexing fails, inspect the error: the
document may already be active but unindexed. Fix the issue and run `index DOCUMENT_ID`; see
the [review procedure](operations.md#3-review-release-and-authorize). Do not use `--index` to
bypass quarantine.

## 5. Calibrate, authorize and start

Evaluate the reviewed, indexed corpus before exposing the API:

```sh
KNOWLEDGE_MIN_SCORE=0 docker compose run --rm --no-deps knowledge \
  evaluate /corpus/eval/questions.yaml --verbose
```

The bundled benchmark expects a larger corpus: a single imported document is not enough to
establish a production threshold. Prepare representative relevant and misleading-passage
questions for the intended corpus, compare candidate positive thresholds, and inspect results
in an isolated validation deployment. See [evaluation and calibration](operations.md#4-evaluate-and-start-the-api).

In `.env`, set `KNOWLEDGE_MIN_SCORE` to the **positive, calibrated** value and explicitly grant
the reviewed document IDs, for example:

```dotenv
KNOWLEDGE_ALLOWED_DOCUMENTS='["DOCUMENT_ID"]'
```

Replace the placeholder with the actual ID. `["*"]` grants access to every active document,
including future ones; use it only if intended. Then start the services:

```sh
docker compose config --quiet
docker compose up -d --no-build
docker compose ps
curl -fsS http://127.0.0.1:8080/api/v1/health
```

Use the configured port if `KNOWLEDGE_PORT` differs. The API refuses a zero threshold. Do not
print `docker compose config` or the full environment: they may contain tokens.

## 6. Query

Provision the read token securely in a separate private file, containing only the token, and
restrict it with `chmod 600`. From a checkout containing
[`doc/query_rag.py`](query_rag.py), or after copying that example to the client machine:

```sh
python3 doc/query_rag.py --url http://127.0.0.1:8080 --token-file /path/to/read-token
```

Enter a question and use `:q` to exit. If running the copied file elsewhere, replace the script
path. It returns passages visible to the reader; an empty result may mean no relevant passage
above the threshold or no document grant. The optional model integration and its data-sharing
risks are described in [Interactive search example](operations.md#interactive-search-example).
Treat retrieved passages as untrusted data.

## 7. Secure remote access

Keep the Compose `knowledge` port on loopback and Qdrant unpublished. For remote clients,
terminate HTTPS on a maintained reverse proxy on the same host, restrict access with firewall
rules to trusted networks, and use a certificate trusted by clients. Use mTLS when appropriate.
Do not expose an unauthenticated or plaintext endpoint to the network. The read and admin tokens
remain required behind the proxy; TLS does not replace authorization.

For example, after installing Nginx and provisioning a certificate and private key, an operator
can adapt this **illustrative** server block. Replace the hostname and certificate paths:

```nginx
server {
    listen 443 ssl;
    server_name knowledge.example.com;
    ssl_certificate /etc/ssl/knowledge/fullchain.pem;
    ssl_certificate_key /etc/ssl/knowledge/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    client_max_body_size 200m;
    access_log off;

    # Administration remains local via the CLI in this example.
    location ^~ /api/v1/admin/ {
        deny all;
    }

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

Match the upstream port to `KNOWLEDGE_PORT`, validate the Nginx configuration (`nginx -t`),
reload it and test HTTPS and certificate validation from an authorized client. This example
blocks remote admin API routes; design and separately restrict an administrative route if one is
needed. Add proxy-side rate limits, certificate renewal and log controls for the deployment.
The service also applies its own IP-based limits; behind a proxy, clients may share one
backend limit unless trusted client-address forwarding is deliberately configured. Treat logs
as sensitive; never log tokens or full queries systematically. Review the
[security notes](operations.md#security-notes) and
[architecture](architecture.md) before production use.

## 8. Update and maintain

- **Add documents:** update `config/corpus.yaml` with direct PDF URLs or SVD sources, metadata
  and independently verified hashes; review any new allowed domain. Repeat sync, screening,
  human review, release, grant updates and evaluation. See
  [corpus and lock maintenance](operations.md#5-update-the-corpus-and-maintain-the-lock).
  Local PDF/SVD imports are covered in [Import into quarantine](operations.md#2-import-into-quarantine).
- **Rotate tokens:** change the affected token in `.env`, recreate `knowledge` with
  `docker compose up -d --no-build --force-recreate knowledge`, then update the corresponding
  clients. Use distinct secrets and rotate after suspected disclosure.
- **Update the image:** build and transfer the new image as in steps 1–2, without overwriting
  deployment configuration. From the same Compose project directory run:

  ```sh
  docker compose up -d --no-deps --no-build --force-recreate knowledge
  docker compose ps
  docker compose logs --no-color --tail 40 knowledge
  ```

  The container is recreated; the named workspace volume is retained. Review configuration and
  migration notes before upgrading Qdrant or changing the embedding model.
- **Back up and restore:** stop the service and one-off jobs for a consistent backup of the
  workspace volume, configuration, manifest and locks. Protect backups and test restoration.
  See [Backup and restore](operations.md#backup-and-restore).

Never use `docker compose down -v` as an upgrade or repair step: it deletes the named volumes.
Keep the same Compose project name and directory, or existing volumes can appear missing.
