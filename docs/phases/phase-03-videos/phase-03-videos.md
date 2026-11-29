---
kind: phase
name: phase-03-videos
test_specs_aware: true
sources_mtime:
  docs/phases/phase-03-videos/context.md: "2026-11-29T17:03:25Z"
  docs/decisions/technical-decisions-phase-03-videos.md: "2026-11-29T17:01:22Z"
  docs/decisions/technical-decisions-openapi-docs-nestjs.md: "2026-10-28T14:39:40Z"
  docs/decisions/technical-decisions-next-frontend-config-base.md: "2026-10-28T14:39:40Z"
  docs/decisions/technical-decisions-next-frontend-msw-foundation.md: "2026-10-28T14:39:40Z"
---

# Phase 03 — Upload e Processamento de Vídeos

## Objective

Deliver, in `nestjs-project` (API, video worker and Docker infrastructure), the S3-compatible storage service for videos and thumbnails, the background processing service (queue), upload of videos up to 10GB without performance impact with automatic draft pre-registration, automatic processing after upload (duration and metadata extraction plus thumbnail generation from a frame), a unique URL per video, streaming playback without full download, and video download — so that a 10GB upload works, videos are processed automatically, streaming works and unique URLs are generated.

---

## Step Implementations

### SI-03.1.1 — Infra: MinIO no Docker Compose e variáveis de storage (auto-split from SI-03.1 by /plan-build)

_Auto-split rationale: original SI would have 8 Technical actions; split per "infrastructure vs behavior"._

**Description:** Sobe o object storage S3-compatível (MinIO) no ambiente Docker, com bucket e regra de lifecycle provisionados, e valida as variáveis de storage no boot da API.

**Technical actions:**

1. Adicionar o serviço `minio` em `nestjs-project/compose.yaml` (imagem `minio/minio`, `server /data --console-address ":9001"`, portas `9000:9000` e `9001:9001`, volume nomeado, healthcheck) e `depends_on` de `nestjs-api` em `minio` (per `phase-03-videos/TD-02`, `phase-03-videos/TD-04`)
2. Adicionar o serviço one-shot `minio-init` (imagem `minio/mc`) que cria o bucket `${S3_BUCKET}` de forma idempotente e aplica a regra de lifecycle `AbortIncompleteMultipartUpload` (per `phase-03-videos/TD-02`, `phase-03-videos/TD-04`)
3. Adicionar `S3_ENDPOINT=http://minio:9000`, `S3_PUBLIC_ENDPOINT=http://localhost:9000`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_BUCKET` e as credenciais root do MinIO em `.env.example` e `.env` — o endpoint interno usa o nome do serviço do Compose; o público é o endereço entregue a clientes fora do Docker (per `phase-03-videos/TD-04` → Docker networking)
4. Estender o schema Joi em `src/config/env.validation.ts` com as chaves `S3_*` obrigatórias (per `phase-01-configuracao-base/TD-02`)

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| Schema Joi de env (`S3_*`) | Integration: rejeita chaves `S3_*` ausentes ou com formato inválido | `src/config/env.validation.integration-spec.ts` |

**Dependencies:** none

**Acceptance criteria:**

- `docker compose up -d` deixa o serviço `minio` healthy e o `minio-init` termina com exit code 0
- O bucket `${S3_BUCKET}` existe após o `minio-init`, e rodar o `minio-init` de novo termina sem erro (idempotente)
- O bucket tem uma regra de lifecycle `AbortIncompleteMultipartUpload` configurada
- Iniciar a API sem `S3_BUCKET` (ou sem outra chave `S3_*` obrigatória) falha no boot com erro de validação de env
- O console do MinIO responde no host em `http://localhost:9001`

---

### SI-03.1.2 — Implementar StorageModule com clientes S3 interno e de assinatura (auto-split from SI-03.1 by /plan-build)

_Auto-split rationale: original SI would have 8 Technical actions; split per "infrastructure vs behavior"._

**Description:** Cria o serviço de armazenamento que a API e o worker usam para operações no bucket e para gerar URLs pré-assinadas com o host correto para cada consumidor.

**Technical actions:**

1. Instalar `@aws-sdk/client-s3` e `@aws-sdk/s3-request-presigner` no `nestjs-project` (dentro do container `nestjs-api`)
2. Criar `src/config/storage.config.ts` com `registerAs('storage', ...)` lendo as chaves `S3_*` (per `phase-01-configuracao-base/TD-03`)
3. Criar `src/storage/storage.service.ts` com dois `S3Client` (`forcePathStyle: true`): o **interno** (`S3_ENDPOINT`) executa `CreateMultipartUpload`, `ListParts`, `CompleteMultipartUpload`, `AbortMultipartUpload`, `HeadObject`, `PutObject`, `DeleteObject` e assina as URLs consumidas pelo worker; o **de assinatura** (`S3_PUBLIC_ENDPOINT`) só é usado em `getSignedUrl` para URLs entregues a clientes, sem abrir conexão (per `phase-03-videos/TD-04`, `phase-03-videos/TD-09`)
4. Criar `src/storage/storage.module.ts` exportando `StorageService` e registrá-lo no `AppModule`. Nas suítes de teste, `S3_PUBLIC_ENDPOINT` aponta para o endpoint interno, para que URLs de cliente sejam alcançáveis de dentro do container

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `StorageService` | Integration: multipart create → `PUT` de parte na URL pré-assinada → `ListParts` → complete → `HeadObject`; `GET` com `Range` numa URL pré-assinada retorna `206` | `src/storage/storage.service.integration-spec.ts` |
| `StorageModule` | Unit: compilation | `src/storage/storage.module.spec.ts` |

**Dependencies:** SI-03.1.1 — o bucket e as variáveis `S3_*` precisam existir

**Acceptance criteria:**

- Uma URL pré-assinada de `UploadPart` gerada pelo cliente de assinatura tem o host de `S3_PUBLIC_ENDPOINT`
- Operações do servidor (`HeadObject`, `ListParts` etc.) usam `S3_ENDPOINT` e funcionam de dentro do container `nestjs-api`
- `PUT` de uma parte na URL pré-assinada seguido de `CompleteMultipartUpload` resulta num objeto cujo `HeadObject` retorna o tamanho enviado
- `GET` com `Range: bytes=0-99` numa URL pré-assinada de `GetObject` retorna `206` com 100 bytes

---

### SI-03.2 — Criar entidade Video, migration e gerador de public_id

**Description:** Cria o modelo persistido do vídeo com os dois campos de status, o identificador público curto e os metadados que o worker vai preencher.

**Technical actions:**

1. Criar `src/videos/entities/video.entity.ts` conforme `### Data Model → Video` (enums `video_processing_status` e `video_failure_reason`, índices e FK) e a relação `OneToMany` correspondente em `Channel` (per `phase-03-videos/TD-10`, `phase-03-videos/TD-13`, `phase-03-videos/TD-08`, `phase-03-videos/TD-02`)
2. Gerar a migration com `npm run migration:generate` contra o banco migrado — nunca escrita à mão
3. Criar `src/videos/public-id.util.ts` com `generatePublicId()`: 8 bytes aleatórios de `node:crypto` codificados em base64url (11 caracteres) (per `phase-03-videos/TD-13`)
4. Criar `src/videos/videos.module.ts` com `TypeOrmModule.forFeature([Video])` e registrá-lo no `AppModule`
5. Atualizar `src/database/migrations.integration-spec.ts` com a nova migration na lista explícita, a tabela `videos` nas tabelas gerenciadas e o `DROP TYPE` dos dois enums novos no `beforeAll`

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `Video` | Integration: unique de `public_id` e `storage_key`, FK de `channel_id`, default `uploading`, rejeição de valor fora do enum | `src/videos/entities/video.entity.integration-spec.ts` |
| `generatePublicId` | Unit: 11 caracteres, alfabeto base64url, valores distintos em chamadas sucessivas | `src/videos/public-id.util.spec.ts` |
| Migrations | Integration: aplica e reverte a nova migration | `src/database/migrations.integration-spec.ts` |
| `VideosModule` | Unit: compilation | `src/videos/videos.module.spec.ts` |

**Dependencies:** none

**Acceptance criteria:**

- `npm run migration:run` cria a tabela `videos` e os tipos `video_processing_status` e `video_failure_reason`
- Inserir dois vídeos com o mesmo `public_id`, ou com o mesmo `storage_key`, viola a constraint unique
- Inserir um vídeo com `channel_id` inexistente viola a FK
- Um vídeo inserido sem `processing_status` recebe `uploading`
- `generatePublicId()` retorna 11 caracteres de `[A-Za-z0-9_-]`
- Reverter a migration remove a tabela `videos` e os dois tipos enum

---

### SI-03.3 — Infra: módulo de fila pg-boss com enqueue transacional

**Description:** Configura a fila de processamento no PostgreSQL existente e o enqueue na mesma transação do vídeo, que é a garantia central da decisão da fila.

**Technical actions:**

1. Instalar `pg-boss` (confirmar a versão com `npm view pg-boss version`; requer Node 22.12+ e PostgreSQL 13+) (per `phase-03-videos/TD-01`)
2. Criar `src/queue/queue.module.ts` com um provider `PgBoss` que usa os parâmetros de conexão do `databaseConfig` existente e o schema `pgboss`, chama `start()` no bootstrap e `stop()` no shutdown (per `phase-03-videos/TD-01`)
3. Criar `src/queue/queue.constants.ts` com os nomes `video-processing`, `video-processing-dlq` e `video-upload-reconcile`, e criar as filas com as opções de `### Events/Messages` (per `phase-03-videos/TD-01`, `phase-03-videos/TD-11`)
4. Criar o adapter `executeSql` sobre o `QueryRunner` do TypeORM e `QueueService.sendInTransaction(queue, data, queryRunner)` (per `phase-03-videos/TD-01`)

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `QueueService` | Integration: `send` em transação com commit cria o job; rollback não deixa job; o adapter devolve o `id` do `RETURNING` | `src/queue/queue.service.integration-spec.ts` |
| `QueueModule` | Unit: compilation | `src/queue/queue.module.spec.ts` |

**Dependencies:** none

**Acceptance criteria:**

- Após a inicialização, o schema `pgboss` existe e as filas `video-processing` e `video-processing-dlq` estão criadas
- A fila `video-processing` tem `deadLetter` = `video-processing-dlq`, `retryLimit` 2, `retryBackoff` true, `expireInSeconds` 7200 e `heartbeatSeconds` 120
- `sendInTransaction` numa transação que faz commit cria exatamente um job em `video-processing`
- `sendInTransaction` numa transação que faz rollback não deixa nenhum job
- Encerrar a aplicação chama `stop()` sem deixar conexões do pg-boss abertas

---

### SI-03.4 — Endpoint POST /videos/uploads

**Route:** POST /videos/uploads
**Test Specs:** see `nestjs-project/specs/videos-upload-init.plan.md`
**Authorization:** Authenticated — cria o vídeo no canal do próprio usuário

**Description:** Inicia o upload: valida o arquivo declarado, cria o rascunho e abre o multipart no servidor, que fica dono da chave e do upload ID.

**Technical actions:**

1. Criar as exceções de domínio `FileTooLargeException` (413 `FILE_TOO_LARGE`), `UnsupportedFormatException` (415 `UNSUPPORTED_FORMAT`), `VideoNotFoundException` (404 `VIDEO_NOT_FOUND`), `VideoNotUploadingException` (409 `VIDEO_NOT_UPLOADING`), `UploadIncompleteException` (409 `UPLOAD_INCOMPLETE`) e `VideoNotReadyException` (409 `VIDEO_NOT_READY`), estendendo `DomainException` (per `phase-02-auth/TD-07`)
2. Criar `src/videos/dto/create-upload.dto.ts` (`filename`, `content_type`, `size_bytes`) com class-validator conforme `#### Validation Rules — videos` (per `phase-02-auth/TD-06`)
3. Criar `VideosService.initUpload(userId, dto)`: allowlist `video/mp4` / `video/webm` com extensão coerente, limite de 10737418240 bytes, canal do usuário via `ChannelsService`, `id` gerado na aplicação, `public_id` com retry em violação de unique, `storage_key = videos/{id}/original`, `CreateMultipartUpload` pelo cliente interno e insert com `upload_id` e `processing_status = uploading`; calcula `part_size_bytes` (16777216) e `part_count` (per `phase-03-videos/TD-05`, `phase-03-videos/TD-15`, `phase-03-videos/TD-13`, `phase-03-videos/TD-02`)
4. Criar `src/videos/videos.controller.ts` com `POST /videos/uploads` e os decorators `@ApiOperation`, `@ApiBody` e `@ApiResponse` para 201, 400, 401, 413 e 415 (per `openapi-docs-nestjs/TD-01`)

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `VideosService.initUpload` | Unit: allowlist, limite de tamanho, retry de `public_id` em colisão (repo e storage mockados) | `src/videos/videos.service.spec.ts` |
| `VideosService.initUpload` | Integration: linha criada no banco e multipart aberto no MinIO | `src/videos/videos.service.integration-spec.ts` |

**Dependencies:** SI-03.1.2 (StorageService), SI-03.2 (entidade Video)

**Acceptance criteria:**

- `POST /videos/uploads` com `{ filename: "clip.mp4", content_type: "video/mp4", size_bytes: 52428800 }` retorna `201` com `public_id` de 11 caracteres, `processing_status: "uploading"`, `part_size_bytes: 16777216` e `part_count: 4`
- `POST /videos/uploads` com `size_bytes: 10737418241` retorna `413` com `error: "FILE_TOO_LARGE"`
- `POST /videos/uploads` com `content_type: "video/quicktime"` retorna `415` com `error: "UNSUPPORTED_FORMAT"`
- `POST /videos/uploads` com `filename: "clip.mov"` e `content_type: "video/mp4"` retorna `415` com `error: "UNSUPPORTED_FORMAT"`
- `POST /videos/uploads` com um campo desconhecido no body retorna `400` com `error: "VALIDATION_ERROR"`
- `POST /videos/uploads` sem `Authorization` retorna `401`
- Após o `201`, existe uma linha em `videos` com `processing_status = uploading`, `upload_id` preenchido, `storage_key = videos/{id}/original` e `channel_id` do canal do usuário

---

### SI-03.5 — Endpoint POST /videos/:public_id/upload/parts

**Route:** POST /videos/:public_id/upload/parts
**Test Specs:** see `nestjs-project/specs/videos-upload-parts.plan.md`
**Authorization:** Owner

**Description:** Entrega ao cliente as URLs pré-assinadas de cada parte, para que os bytes vão direto ao storage sem passar pela API.

**Technical actions:**

1. Criar `src/videos/dto/sign-parts.dto.ts` (`part_numbers`: 1 a 100 inteiros distintos) (per `phase-02-auth/TD-06`)
2. Criar `VideosService.findOwnedOrFail(userId, publicId)`: `public_id` malformado, inexistente ou de outro dono gera `VideoNotFoundException` (per `phase-03-videos/TD-14` → Revision 2026-11-29)
3. Criar `VideosService.signParts(userId, publicId, dto)`: exige `processing_status = uploading` (senão 409), valida cada número contra `part_count` e gera URLs de `UploadPart` com o cliente de assinatura, válidas por 1 hora (per `phase-03-videos/TD-04`, `phase-03-videos/TD-06`)
4. Adicionar a rota ao `VideosController` com decorators OpenAPI para 200, 400, 401, 404 e 409 (per `openapi-docs-nestjs/TD-01`)

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `VideosService.signParts` / `findOwnedOrFail` | Unit: dono, status, faixa de `part_numbers` | `src/videos/videos.service.spec.ts` |
| `VideosService.signParts` | Integration: a URL assinada aceita o `PUT` da parte e a parte aparece no `ListParts` | `src/videos/videos.service.integration-spec.ts` |

**Dependencies:** SI-03.4 — o rascunho e o multipart são criados no init

**Acceptance criteria:**

- `POST /videos/:public_id/upload/parts` com `{ part_numbers: [1, 2] }` para um vídeo `uploading` do próprio usuário retorna `200` com 2 itens `{ part_number, url, expires_at }` e `expires_at` cerca de 1 hora à frente
- `PUT` dos bytes de uma parte na `url` retornada é aceito pelo storage e a parte aparece em `ListParts`
- `part_numbers` com um valor maior que `part_count` retorna `400` com `error: "VALIDATION_ERROR"`
- `part_numbers` com 101 valores retorna `400` com `error: "VALIDATION_ERROR"`
- Pedir partes de um vídeo de outro usuário retorna `404` com `error: "VIDEO_NOT_FOUND"`
- `public_id` inexistente ou malformado retorna `404` com `error: "VIDEO_NOT_FOUND"`
- Pedir partes de um vídeo em `processing` retorna `409` com `error: "VIDEO_NOT_UPLOADING"`

---

### SI-03.6 — Endpoint POST /videos/:public_id/upload/complete

**Route:** POST /videos/:public_id/upload/complete
**Test Specs:** see `nestjs-project/specs/videos-upload-complete.plan.md`
**Authorization:** Owner

**Description:** Conclui o upload, confere o objeto e coloca o vídeo em processamento na mesma transação em que o job é enfileirado.

**Technical actions:**

1. Criar `VideosService.completeUpload(userId, publicId)`: exige dono e `uploading`; `ListParts` precisa conter todas as partes 1..`part_count`, senão `UploadIncompleteException` (per `phase-03-videos/TD-05`)
2. Executar `CompleteMultipartUpload` e `HeadObject` pelo cliente interno; se o tamanho exceder o limite ou divergir de `size_bytes`, executar `DeleteObject` e lançar `FileTooLargeException` (per `phase-03-videos/TD-05`)
3. Numa transação TypeORM, fazer o update condicional `uploading → processing` (com `upload_id = null`) e `QueueService.sendInTransaction('video-processing', { video_id })` (per `phase-03-videos/TD-01`, `phase-03-videos/TD-05`, `phase-03-videos/TD-10`)
4. Adicionar a rota ao `VideosController` com decorators OpenAPI para 200, 401, 404, 409 e 413 (per `openapi-docs-nestjs/TD-01`)

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `VideosService.completeUpload` | Unit: partes faltando, tamanho divergente, status inválido | `src/videos/videos.service.spec.ts` |
| `VideosService.completeUpload` | Integration: status `processing` com job criado; falha no enqueue desfaz a mudança de status | `src/videos/videos.service.integration-spec.ts` |

**Dependencies:** SI-03.3 (enqueue transacional), SI-03.5 (partes enviadas)

**Acceptance criteria:**

- Com todas as partes enviadas, `POST /videos/:public_id/upload/complete` retorna `200` com `{ public_id, processing_status: "processing" }`
- Após o `200`, o vídeo está em `processing` com `upload_id` nulo e existe exatamente um job `video-processing` com `{ video_id }`
- Com alguma parte faltando, a chamada retorna `409` com `error: "UPLOAD_INCOMPLETE"` e o vídeo continua em `uploading`
- Quando o objeto final tem tamanho diferente de `size_bytes`, a chamada retorna `413` com `error: "FILE_TOO_LARGE"` e o objeto não existe mais no bucket
- Uma segunda chamada após o sucesso retorna `409` com `error: "VIDEO_NOT_UPLOADING"` e não cria um segundo job
- A chamada para um vídeo de outro usuário retorna `404` com `error: "VIDEO_NOT_FOUND"`
- Se o enqueue falhar, o vídeo permanece em `uploading` (transação desfeita)

---

### SI-03.7 — Endpoints GET de status, reprodução e download

**Route:** GET /videos/:public_id, GET /videos/:public_id/playback, GET /videos/:public_id/download
**Test Specs:** see `nestjs-project/specs/videos-read.plan.md`
**Authorization:** Owner

**Description:** Expõe o estado do vídeo para o polling e as URLs pré-assinadas de reprodução progressiva e de download.

**Technical actions:**

1. Criar `src/videos/dto/video-response.dto.ts` com os campos de `GET /videos/:public_id` em `### API Contracts` e `@ApiProperty` (per `openapi-docs-nestjs/TD-01`)
2. Criar `VideosService.getVideo(userId, publicId)`: mapeia o vídeo do dono e gera `thumbnail_url` pré-assinada (1 hora) quando `thumbnail_key` existe (per `phase-03-videos/TD-03`, `phase-03-videos/TD-12`)
3. Criar `VideosService.getPlaybackUrl` e `getDownloadUrl`: exigem `ready` (senão `VideoNotReadyException`); assinam `GetObject` com `ResponseContentType` (2 horas) e com `ResponseContentDisposition: attachment; filename="{original_filename}"` (15 minutos) pelo cliente de assinatura (per `phase-03-videos/TD-14`)
4. Adicionar as três rotas ao `VideosController` com decorators OpenAPI para 200, 401, 404 e 409 (per `openapi-docs-nestjs/TD-01`)

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `VideosService.getVideo` / `getPlaybackUrl` / `getDownloadUrl` | Unit: `ready` e não `ready`, thumbnail ausente, dono | `src/videos/videos.service.spec.ts` |
| `VideosService.getPlaybackUrl` / `getDownloadUrl` | Integration: a URL de playback responde `Range` com `206`; a URL de download traz `Content-Disposition: attachment` | `src/videos/videos.service.integration-spec.ts` |

**Dependencies:** SI-03.4 — controller e rascunho existentes

**Acceptance criteria:**

- `GET /videos/:public_id` do dono retorna `200` com os campos de `### API Contracts`; para um vídeo em `uploading`, os metadados e `thumbnail_url` vêm `null`
- Para um vídeo `ready` com thumbnail, `GET` na `thumbnail_url` retorna a imagem JPEG
- `GET /videos/:public_id/playback` de um vídeo `ready` retorna `200` com `{ url, expires_at }` (cerca de 2 horas à frente), e `GET` na `url` com `Range: bytes=0-1023` retorna `206`
- `GET /videos/:public_id/download` de um vídeo `ready` retorna uma `url` cuja resposta traz `Content-Disposition: attachment` com o `original_filename`
- Playback ou download de um vídeo que não está `ready` retorna `409` com `error: "VIDEO_NOT_READY"`
- Qualquer um dos três endpoints para um vídeo de outro usuário retorna `404` com `error: "VIDEO_NOT_FOUND"`
- Qualquer um dos três endpoints sem `Authorization` retorna `401`

---

### SI-03.8 — Infra: processo do Video Worker (entrypoint, imagem com FFmpeg e serviço no Compose)

**Description:** Cria o processo separado que consome a fila, no mesmo código do `nestjs-project`, com FFmpeg disponível só na imagem do worker.

**Technical actions:**

1. Criar `src/worker.ts` com `NestFactory.createApplicationContext(WorkerModule)` e `enableShutdownHooks()`, sem servidor HTTP (per `phase-03-videos/TD-07`)
2. Criar `src/worker/worker.module.ts` importando `ConfigModule`, o `TypeOrmModule.forRootAsync` existente (mesmo `databaseConfig`), `StorageModule`, `QueueModule` e o repositório de `Video` — sem controllers nem guards HTTP (per `phase-03-videos/TD-07`)
3. Criar a imagem (ou estágio de build) do worker com `ffmpeg` e `ffprobe` instalados pelo gerenciador de pacotes do SO, sem alterar a imagem da API, e os scripts npm `start:worker` e `start:worker:dev` (per `phase-03-videos/TD-07`, `phase-03-videos/TD-08`)
4. Adicionar o serviço `video-worker` em `compose.yaml`, com `depends_on` em `db` (healthy) e `minio` (healthy) e as mesmas variáveis da API (`DB_HOST=db`, `S3_ENDPOINT=http://minio:9000`) (per `phase-03-videos/TD-07`)

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `WorkerModule` | Unit: compilation | `src/worker/worker.module.spec.ts` |

**Dependencies:** SI-03.1.2 (StorageModule), SI-03.3 (QueueModule)

**Acceptance criteria:**

- `docker compose up -d` sobe o `video-worker` e ele permanece em `running` sem expor porta HTTP
- Dentro do `video-worker`, `ffprobe -version` e `ffmpeg -version` executam com sucesso
- A imagem do `nestjs-api` continua sem FFmpeg instalado
- `docker compose stop video-worker` encerra o processo de forma limpa, com o pg-boss parado
- O worker conecta ao banco pelo host `db` e ao MinIO por `minio:9000`

---

### SI-03.9 — Implementar processamento do vídeo (metadados, validação de codec e thumbnail)

**Description:** Consome o job `video-processing`, extrai os metadados, confere o codec contra a lista de formatos aceitos e gera o thumbnail, deixando o vídeo `ready` ou `failed` com motivo.

**Technical actions:**

1. Criar `src/worker/media/ffprobe.service.ts`: `spawn('ffprobe', ['-v', 'error', '-print_format', 'json', '-show_format', '-show_streams', url])` com timeout e kill, convertendo o JSON em `duration_seconds`, `width`, `height`, `video_codec`, `audio_codec` e `container_format`; saída ilegível ou sem stream de vídeo gera `CORRUPT_FILE` (per `phase-03-videos/TD-08`, `phase-03-videos/TD-08` → Revision 2026-11-29)
2. Criar `src/worker/media/codec-allowlist.ts`: MP4 com `h264` + `aac`; WebM com `vp8`/`vp9`/`av1` + `opus`/`vorbis`; qualquer outra combinação gera `UNSUPPORTED_FORMAT` (per `phase-03-videos/TD-15`)
3. Criar `src/worker/media/thumbnail.service.ts`: `ffmpeg -ss <10% da duração> -i <url> -frames:v 1` em JPEG e `PutObject` em `videos/{id}/thumbnail.jpg` (per `phase-03-videos/TD-08`, `phase-03-videos/TD-02`)
4. Criar `src/worker/handlers/video-processing.handler.ts`: ignora vídeo fora de `processing` (idempotente); assina uma URL GET interna de curta duração (per `phase-03-videos/TD-09`); executa probe, allowlist e thumbnail; faz o update condicional `processing → ready` com os metadados, `thumbnail_key` e `processed_at`; erros permanentes marcam `failed` e concluem o job, erros transitórios são relançados para retry (per `phase-03-videos/TD-11`, `phase-03-videos/TD-10`)
5. Registrar `work('video-processing')` no bootstrap do worker

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `FfprobeService` | Unit: JSON de fixture convertido nos campos persistidos; saída inválida gera `CORRUPT_FILE` | `src/worker/media/ffprobe.service.spec.ts` |
| `codec-allowlist` | Unit: combinações aceitas e rejeitadas | `src/worker/media/codec-allowlist.spec.ts` |
| `VideoProcessingHandler` | Unit: erro permanente, erro transitório, idempotência | `src/worker/handlers/video-processing.handler.spec.ts` |
| `VideoProcessingHandler` | Integration (roda no container `video-worker`): MP4 H.264/AAC curto gerado com `ffmpeg` vira `ready` com metadados e thumbnail; arquivo HEVC vira `failed` com `UNSUPPORTED_FORMAT` | `src/worker/handlers/video-processing.handler.integration-spec.ts` |

**Dependencies:** SI-03.8 — processo do worker com FFmpeg

**Acceptance criteria:**

- Um job `video-processing` para um vídeo em `processing` com um MP4 H.264/AAC válido deixa o vídeo `ready` com `duration_seconds`, `width`, `height`, `video_codec: "h264"`, `audio_codec: "aac"`, `container_format` e `processed_at` preenchidos
- Após o `ready`, existe o objeto `videos/{id}/thumbnail.jpg` e `thumbnail_key` aponta para ele
- Um arquivo com codec fora da lista deixa o vídeo `failed` com `failure_reason = UNSUPPORTED_FORMAT`, e o job é concluído sem nova tentativa
- Um arquivo ilegível deixa o vídeo `failed` com `failure_reason = CORRUPT_FILE`
- Um job para um vídeo já `ready` é concluído sem alterar a linha
- Um erro transitório de storage devolve o job para retry e o vídeo continua em `processing`

---

### SI-03.10 — Implementar dead letter queue e reconciliação de uploads abandonados

**Description:** Fecha os caminhos em que um vídeo poderia ficar preso: tentativas esgotadas no processamento e rascunhos abandonados antes do finalize.

**Technical actions:**

1. Criar `src/worker/handlers/video-processing-dlq.handler.ts`: `work('video-processing-dlq')` faz o update condicional `processing → failed` com `failure_reason = PROCESSING_FAILED` e registra `sourceOutput` no log (per `phase-03-videos/TD-11`)
2. Criar `src/worker/handlers/upload-reconciliation.handler.ts`: `schedule('video-upload-reconcile', '0 * * * *')`; seleciona vídeos em `uploading` com `updated_at` anterior a 24 horas, executa `AbortMultipartUpload` (ignorando `NoSuchUpload`) e faz o update `uploading → failed` com `failure_reason = UPLOAD_INCOMPLETE` (per `phase-03-videos/TD-05`)
3. Registrar os dois handlers no bootstrap do worker

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `VideoProcessingDeadLetterHandler` | Integration: job na DLQ deixa o vídeo `failed` com `PROCESSING_FAILED`; vídeo já finalizado não é alterado | `src/worker/handlers/video-processing-dlq.handler.integration-spec.ts` |
| `UploadReconciliationHandler` | Integration: rascunho antigo vira `failed` e o multipart é abortado; rascunho recente não é alterado | `src/worker/handlers/upload-reconciliation.handler.integration-spec.ts` |

**Dependencies:** SI-03.8 — processo do worker

**Acceptance criteria:**

- Um job `video-processing` que falha em todas as tentativas termina com o vídeo `failed` e `failure_reason = PROCESSING_FAILED`
- Um vídeo já `ready` ou `failed` não é alterado pelo handler da DLQ
- Um rascunho em `uploading` parado há mais de 24 horas passa a `failed` com `failure_reason = UPLOAD_INCOMPLETE`, e o multipart dele não aparece mais em `ListMultipartUploads`
- Um rascunho em `uploading` criado há menos de 24 horas não é alterado
- O schedule `video-upload-reconcile` existe com cron horário

---

### SI-03.11 — Criar cliente de upload de referência e demonstrar o upload de 10 GB

**Description:** Substitui o cliente do navegador nesta fase: um script que faz o fluxo completo de upload multipart e demonstra a entrega de 10 GB (per `phase-03-videos/TD-06` → Revision 2026-11-29).

**Technical actions:**

1. Criar `nestjs-project/scripts/upload-video.mjs` sem dependências (Node 20+ no host, `fetch` e streams de `fs`): recebe o access token e o caminho do arquivo, chama `POST /videos/uploads`, pede URLs em lotes de até 100 partes, envia as partes com concorrência limitada e retry por parte, chama `complete` e faz polling de `GET /videos/:public_id` até `ready` ou `failed` (per `phase-03-videos/TD-04`, `phase-03-videos/TD-05`, `phase-03-videos/TD-12`)
2. Extrair o cálculo de offsets e tamanhos das partes para `nestjs-project/scripts/lib/part-plan.mjs`
3. Documentar no `nestjs-project/README.md` como rodar o script no host contra `http://localhost:3000` e `http://localhost:9000` e como gerar um arquivo de teste grande. Exceção registrada à regra de executar comandos no container: o script é um cliente externo, como o navegador, e precisa alcançar o endpoint público do storage (per `phase-03-videos/TD-04` → Docker networking)

**Tests:**

| Artifact | Layer | Test file |
|----------|-------|-----------|
| `part-plan` | Unit (`node --test`, no host): 10 GiB gera 640 partes de 16 MiB; última parte menor quando o tamanho não é múltiplo | `nestjs-project/scripts/lib/part-plan.test.mjs` |

**Dependencies:** SI-03.6 (finalize), SI-03.7 (GET de status), SI-03.9 (processamento)

**Acceptance criteria:**

- Rodando o script no host com um MP4 H.264/AAC de cerca de 50 MB, o vídeo termina `ready` e o script imprime `public_id`, duração e status final
- Com um arquivo de 10 GB, o upload termina e o vídeo chega a `ready`, sem o uso de memória do container `nestjs-api` crescer na proporção do arquivo
- Interromper a conexão durante uma parte faz o script reenviar só aquela parte
- Os bytes do arquivo vão para `localhost:9000` (storage); os logs da API registram apenas init, parts, complete e os GET de status

---

## Technical Specifications

### Data Model

#### Video

| Field | Type | Constraints |
|-------|------|-------------|
| id | uuid | PK, generated by the application before insert (needed to derive `storage_key`) |
| public_id | varchar(11) | unique, not null — 11 URL-safe characters (base64url of random bytes from `node:crypto`), generated at draft creation; insert retries with a new value on unique violation *(per phase-03-videos/TD-13)* |
| channel_id | uuid | FK → `channels.id`, not null — ownership: the video's owner is the channel's `user_id` |
| original_filename | varchar(255) | not null — the user's filename; never used in storage keys, applied on download via `Content-Disposition` *(per phase-03-videos/TD-02, TD-14)* |
| content_type | varchar(50) | not null — one of `video/mp4`, `video/webm` (upload init allowlist) *(per phase-03-videos/TD-15)* |
| size_bytes | bigint | not null — declared at init (≤ 10 GiB), verified against `HeadObject` on finalize *(per phase-03-videos/TD-05)* |
| storage_key | varchar(255) | unique, not null — `videos/{id}/original` *(per phase-03-videos/TD-02)* |
| upload_id | varchar(255) | nullable — S3 multipart upload ID owned by the server; cleared after `CompleteMultipartUpload` *(per phase-03-videos/TD-05)* |
| processing_status | enum `video_processing_status` (`uploading`, `processing`, `ready`, `failed`) | not null, default `uploading` *(per phase-03-videos/TD-10)* |
| failure_reason | enum `video_failure_reason` (`UNSUPPORTED_FORMAT`, `CORRUPT_FILE`, `PROCESSING_FAILED`, `UPLOAD_INCOMPLETE`) | nullable — set only when `processing_status = failed` *(per phase-03-videos/TD-11, TD-15)* |
| duration_seconds | numeric(12,3) | nullable — from `ffprobe` *(per phase-03-videos/TD-08)* |
| width | integer | nullable — from `ffprobe` *(per phase-03-videos/TD-08)* |
| height | integer | nullable — from `ffprobe` *(per phase-03-videos/TD-08)* |
| video_codec | varchar(50) | nullable — from `ffprobe` *(per phase-03-videos/TD-08)* |
| audio_codec | varchar(50) | nullable — from `ffprobe`; null when the file has no audio stream *(per phase-03-videos/TD-08)* |
| container_format | varchar(50) | nullable — from `ffprobe` *(per phase-03-videos/TD-08)* |
| thumbnail_key | varchar(255) | nullable — `videos/{id}/thumbnail.jpg`, set when the worker writes the thumbnail *(per phase-03-videos/TD-02)* |
| processed_at | timestamptz | nullable — set on the `processing → ready` transition |
| created_at | timestamptz | default now() |
| updated_at | timestamptz | default now(), updated on change |

**Relations:** `Channel` has many `Video` (one-to-many, via `channel_id`).
**Indexes:** unique on `public_id`; unique on `storage_key`; index on `channel_id`; composite index on (`processing_status`, `updated_at`) for the stale-upload reconciliation sweep.
**State transitions** (guarded conditional updates — a transition applies only when the current status matches, which keeps worker handlers idempotent *(per phase-03-videos/TD-10, TD-01)*):
- `uploading` → `processing` — on finalize, in the same database transaction as the pg-boss enqueue *(per phase-03-videos/TD-05, TD-01)*.
- `uploading` → `failed` (`UPLOAD_INCOMPLETE`) — by the reconciliation sweep for drafts abandoned before finalize *(per phase-03-videos/TD-05)*.
- `processing` → `ready` — worker success (metadata + thumbnail persisted).
- `processing` → `failed` (`UNSUPPORTED_FORMAT` | `CORRUPT_FILE`) — worker permanent error; (`PROCESSING_FAILED`) — dead letter queue handler after exhausted retries *(per phase-03-videos/TD-11)*.
**Out of this phase:** publication status (draft/published) and visibility are added by Phase 04 *(per phase-03-videos/TD-10)*. pg-boss creates and migrates its own schema on start; its tables are not part of the TypeORM migrations *(per phase-03-videos/TD-01)*.

### API Contracts

All endpoints below require a valid access token (`Authorization: Bearer <access_token>`, enforced by the global `JwtAuthGuard` inherited from Phase 02) and are restricted to the video owner — see `### Authorization Matrix`. Path parameter `public_id` is the 11-character public identifier *(per phase-03-videos/TD-13)*. Error bodies use the inherited envelope `{ statusCode, error, message }` *(per phase-02-auth/TD-07)*. Every endpoint is documented with explicit `@nestjs/swagger` decorators (`@ApiOperation`, `@ApiResponse` per status, `@ApiBody`, `@ApiParam`) *(per openapi-docs-nestjs/TD-01 Revision 2026-05-12)*.

#### POST /videos/uploads (SI-03.4)

Starts an upload: validates the declared file, creates the draft video and opens the S3 multipart upload server-side *(per phase-03-videos/TD-05, TD-15)*.

**Request headers:**
- Authorization: Bearer <access_token>
- Content-Type: application/json

**Request body:**
- filename: string, required — 1 to 255 characters
- content_type: string, required — one of `video/mp4`, `video/webm`
- size_bytes: integer, required — 1 to 10737418240 (10 GiB)

**Response 201:**
- public_id: string (11 characters)
- processing_status: string — `uploading`
- part_size_bytes: integer — fixed part size (16777216, 16 MiB) the client must use for every part except the last *(per phase-03-videos/TD-04)*
- part_count: integer — `ceil(size_bytes / part_size_bytes)`; part numbers are 1..`part_count`

**Error responses:**
- 400 VALIDATION_ERROR: when the request body fails schema validation
- 413 FILE_TOO_LARGE: when `size_bytes` exceeds 10737418240
- 415 UNSUPPORTED_FORMAT: when `content_type` (or the filename extension) is not `video/mp4` / `.mp4` or `video/webm` / `.webm`

---

#### POST /videos/:public_id/upload/parts (SI-03.5)

Returns presigned `PUT` URLs for a batch of parts, signed for the client-facing storage endpoint *(per phase-03-videos/TD-04, TD-06)*. Clients `PUT` each part's bytes directly to its URL; bytes never pass through the API.

**Request headers:**
- Authorization: Bearer <access_token>
- Content-Type: application/json

**Request body:**
- part_numbers: integer[], required — 1 to 100 distinct values, each between 1 and the video's `part_count`

**Response 200:**
- parts: array of
  - part_number: integer
  - url: string — presigned `UploadPart` URL
  - expires_at: string (ISO-8601) — URL validity is 1 hour

**Error responses:**
- 400 VALIDATION_ERROR: when `part_numbers` is missing, empty, has more than 100 entries, duplicates, or a value outside 1..`part_count`
- 404 VIDEO_NOT_FOUND: when no video with `public_id` exists or the caller is not its owner
- 409 VIDEO_NOT_UPLOADING: when the video's `processing_status` is not `uploading`

---

#### POST /videos/:public_id/upload/complete (SI-03.6)

Finalizes the upload: the server lists the uploaded parts, completes the multipart upload, verifies the object with `HeadObject`, then — in one database transaction — sets `processing_status = processing` and enqueues the `video-processing` job *(per phase-03-videos/TD-05, TD-01)*.

**Request headers:**
- Authorization: Bearer <access_token>

**Request body:** none.

**Response 200:**
- public_id: string
- processing_status: string — `processing`

**Error responses:**
- 404 VIDEO_NOT_FOUND: when no video with `public_id` exists or the caller is not its owner
- 409 VIDEO_NOT_UPLOADING: when the video's `processing_status` is not `uploading`
- 409 UPLOAD_INCOMPLETE: when `ListParts` does not return every part 1..`part_count`
- 413 FILE_TOO_LARGE: when the completed object's size (from `HeadObject`) exceeds 10737418240 or differs from the declared `size_bytes`; the object is deleted

---

#### GET /videos/:public_id (SI-03.7)

Returns the video's processing state and metadata — the endpoint clients poll while the video is `uploading` or `processing` *(per phase-03-videos/TD-12)*.

**Request headers:**
- Authorization: Bearer <access_token>

**Response 200:**
- public_id: string
- original_filename: string
- content_type: string
- size_bytes: integer
- processing_status: string — `uploading` | `processing` | `ready` | `failed`
- failure_reason: string | null — `UNSUPPORTED_FORMAT` | `CORRUPT_FILE` | `PROCESSING_FAILED` | `UPLOAD_INCOMPLETE`
- duration_seconds: number | null
- width: integer | null
- height: integer | null
- video_codec: string | null
- audio_codec: string | null
- container_format: string | null
- thumbnail_url: string | null — presigned `GET` URL valid for 1 hour, present only when a thumbnail exists *(per phase-03-videos/TD-03)*
- created_at: string (ISO-8601)
- processed_at: string (ISO-8601) | null

**Error responses:**
- 404 VIDEO_NOT_FOUND: when no video with `public_id` exists or the caller is not its owner

---

#### GET /videos/:public_id/playback (SI-03.7)

Returns a presigned `GET` URL for progressive playback; the storage answers HTTP Range requests with `206 Partial Content` *(per phase-03-videos/TD-14)*.

**Request headers:**
- Authorization: Bearer <access_token>

**Response 200:**
- url: string — presigned `GetObject` URL with `ResponseContentType` set to the video's `content_type`, signed for the client-facing storage endpoint
- expires_at: string (ISO-8601) — URL validity is 2 hours; clients request a new URL when it expires

**Error responses:**
- 404 VIDEO_NOT_FOUND: when no video with `public_id` exists or the caller is not its owner
- 409 VIDEO_NOT_READY: when `processing_status` is not `ready`

---

#### GET /videos/:public_id/download (SI-03.7)

Returns a presigned `GET` URL that downloads the original file under its original filename *(per phase-03-videos/TD-14)*.

**Request headers:**
- Authorization: Bearer <access_token>

**Response 200:**
- url: string — presigned `GetObject` URL with `ResponseContentDisposition: attachment; filename="{original_filename}"`, signed for the client-facing storage endpoint
- expires_at: string (ISO-8601) — URL validity is 15 minutes

**Error responses:**
- 404 VIDEO_NOT_FOUND: when no video with `public_id` exists or the caller is not its owner
- 409 VIDEO_NOT_READY: when `processing_status` is not `ready`

---

#### Validation Rules — videos

- `filename`: required, string, 1 to 255 characters; extension must be `.mp4` or `.webm` and match `content_type`
- `content_type`: required, one of `video/mp4`, `video/webm` *(per phase-03-videos/TD-15)*
- `size_bytes`: required, integer, 1 to 10737418240
- `part_numbers`: required, array of 1 to 100 distinct integers, each 1..`part_count`
- `public_id` (path): 11 characters from the base64url alphabet `[A-Za-z0-9_-]`; malformed values return 404 VIDEO_NOT_FOUND
- Unknown body fields are rejected (`forbidNonWhitelisted`), as in Phase 02 *(per phase-02-auth/TD-06)*

### Authorization Matrix

Phase 03 access rule: only the authenticated owner of a video can act on it or obtain its URLs; public/unlisted access arrives with Phase 04 visibility *(per phase-03-videos/TD-14 Revision 2026-11-29)*. Ownership = the video's `channel_id` belongs to the channel whose `user_id` equals the JWT `sub`. Non-owners receive 404 VIDEO_NOT_FOUND (not 403), so the existence of another user's draft is not revealed.

| Endpoint | Anonymous | Authenticated (non-owner) | Owner |
|----------|-----------|---------------------------|-------|
| POST /videos/uploads | ✗ (401) | ✓ (creates a video in the caller's own channel) | — |
| POST /videos/:public_id/upload/parts | ✗ (401) | ✗ (404) | ✓ |
| POST /videos/:public_id/upload/complete | ✗ (401) | ✗ (404) | ✓ |
| GET /videos/:public_id | ✗ (401) | ✗ (404) | ✓ |
| GET /videos/:public_id/playback | ✗ (401) | ✗ (404) | ✓ |
| GET /videos/:public_id/download | ✗ (401) | ✗ (404) | ✓ |

### Error Catalog

Response shape is inherited from Phase 02: `{ statusCode, error, message }`, with `error` carrying the code below; validation failures keep the inherited `VALIDATION_ERROR` code with `message` as an array *(per phase-02-auth/TD-07)*. New domain exceptions extend the existing `DomainException` base.

| errorCode | HTTP | Trigger |
|-----------|------|---------|
| VALIDATION_ERROR | 400 | Request body / parameters fail validation (inherited) |
| VIDEO_NOT_FOUND | 404 | No video with the given `public_id`, malformed `public_id`, or the caller is not the owner |
| VIDEO_NOT_UPLOADING | 409 | Signing parts or finalizing when `processing_status` is not `uploading` |
| UPLOAD_INCOMPLETE | 409 | Finalize called before every part 1..`part_count` was uploaded |
| VIDEO_NOT_READY | 409 | Playback or download requested when `processing_status` is not `ready` |
| FILE_TOO_LARGE | 413 | Declared size above 10 GiB at init, or completed object larger than allowed / different from the declared size at finalize |
| UNSUPPORTED_FORMAT | 415 | `content_type` / extension outside the allowlist at init *(per phase-03-videos/TD-15)* |

**Processing failure reasons** (not HTTP errors — values of `videos.failure_reason`, exposed by `GET /videos/:public_id`):

| failure_reason | Set by | Trigger |
|----------------|--------|---------|
| UNSUPPORTED_FORMAT | worker (permanent error) | `ffprobe` reports a container/codec outside the allowlist: MP4 with H.264 + AAC; WebM with VP8/VP9/AV1 + Opus/Vorbis *(per phase-03-videos/TD-15)* |
| CORRUPT_FILE | worker (permanent error) | `ffprobe` cannot read the file, or no video stream is present *(per phase-03-videos/TD-11)* |
| PROCESSING_FAILED | dead letter queue handler | Retries exhausted — crash, expiration, heartbeat loss or repeated transient errors *(per phase-03-videos/TD-11)* |
| UPLOAD_INCOMPLETE | reconciliation sweep | Draft left in `uploading` past the abandonment threshold without finalize *(per phase-03-videos/TD-05)* |

### Events/Messages

All queues are pg-boss queues in the existing PostgreSQL database *(per phase-03-videos/TD-01)*. Handlers are idempotent: a job may run more than once (pg-boss documents that a worker that only looked dead may keep running), and state transitions are guarded conditional updates *(per phase-03-videos/TD-01, TD-10)*.

#### video-processing

**Payload:**

```json
{ "video_id": "uuid" }
```

**Producer:** `VideosService.completeUpload` — enqueued with `send()` inside the same TypeORM transaction that sets `processing_status = processing`, through a custom `executeSql` adapter over the transaction's `QueryRunner` (a rollback removes the job) *(per phase-03-videos/TD-01, TD-05)*
**Consumer:** `VideoProcessingHandler` in the Video Worker process *(per phase-03-videos/TD-07)*
**Trigger:** successful finalize of an upload
**Queue options:** `retryLimit` 2, `retryBackoff` true, `expireInSeconds` 7200, `heartbeatSeconds` 120, `deadLetter` `video-processing-dlq` *(per phase-03-videos/TD-01, TD-11)*
**Handler behavior:** reads the original through a short-lived presigned GET URL signed with the internal storage endpoint (HTTP Range reads, no full download) *(per phase-03-videos/TD-09)*; runs `ffprobe -v error -print_format json -show_format -show_streams` and checks codecs against the allowlist *(per phase-03-videos/TD-08, TD-15)*; extracts one frame with `ffmpeg -ss <position> -i <url> -frames:v 1` and uploads it as `videos/{id}/thumbnail.jpg` *(per phase-03-videos/TD-08, TD-02)*; persists duration, width, height, video codec, audio codec, container format and file size *(per phase-03-videos/TD-08 Revision 2026-11-29)*; transitions `processing → ready`. Permanent errors (`UNSUPPORTED_FORMAT`, `CORRUPT_FILE`) mark the video `failed` and complete the job without retry; transient errors are rethrown for pg-boss retry *(per phase-03-videos/TD-11)*.
**Delivery semantics:** at-least-once (per phase-03-videos/TD-01)

#### video-processing-dlq

**Payload:**

```json
{ "video_id": "uuid" }
```

pg-boss also records `sourceName`, `sourceId`, `sourceRetryCount` and `sourceOutput` (the original error) on the dead-lettered job.

**Producer:** pg-boss itself, when a `video-processing` job exhausts its retries (including crashes, expirations and heartbeat loss) *(per phase-03-videos/TD-11)*
**Consumer:** `VideoProcessingDeadLetterHandler` in the Video Worker process
**Trigger:** a `video-processing` job fails after its last retry
**Handler behavior:** transitions `processing → failed` with `failure_reason = PROCESSING_FAILED` and logs `sourceOutput`; the original file is kept so an operator can reprocess with `redrive()` *(per phase-03-videos/TD-11)*.
**Delivery semantics:** at-least-once (per phase-03-videos/TD-01)

#### video-upload-reconcile (scheduled)

**Payload:** none (pg-boss cron schedule).

**Producer:** pg-boss schedule, hourly
**Consumer:** `UploadReconciliationHandler` in the Video Worker process
**Trigger:** periodic sweep for drafts abandoned before finalize *(per phase-03-videos/TD-05)*
**Handler behavior:** selects videos with `processing_status = uploading` and `updated_at` older than 24 hours; aborts their multipart upload (`AbortMultipartUpload`) and transitions them to `failed` with `failure_reason = UPLOAD_INCOMPLETE`. The bucket lifecycle rule `AbortIncompleteMultipartUpload` remains as the storage-side backstop *(per phase-03-videos/TD-04, TD-02)*.
**Delivery semantics:** at-least-once (per phase-03-videos/TD-01)

---

## Dependency Map

SI-03.1.1 (root)
└── SI-03.1.2 — depends on SI-03.1.1 (bucket and `S3_*` variables must exist before the storage clients)
SI-03.2 (root, independent)
SI-03.3 (root, independent)

SI-03.4 — depends on SI-03.1.2 (multipart is opened through StorageService) + SI-03.2 (draft row in `videos`)
├── SI-03.5 — depends on SI-03.4 (draft and multipart created on init)
│   └── SI-03.6 — depends on SI-03.5 (parts uploaded) + SI-03.3 (transactional enqueue)
└── SI-03.7 — depends on SI-03.4 (controller and draft exist)

SI-03.8 — depends on SI-03.1.2 (StorageModule) + SI-03.3 (QueueModule)
├── SI-03.9 — depends on SI-03.8 (worker process with FFmpeg)
└── SI-03.10 — depends on SI-03.8 (worker process)

SI-03.11 — depends on SI-03.6 (finalize) + SI-03.7 (status polling) + SI-03.9 (processing to `ready`)

---

## Deliverables

- [ ] SI-03.1.1 — Infra: MinIO no Docker Compose e variáveis de storage
- [ ] SI-03.1.2 — Implementar StorageModule com clientes S3 interno e de assinatura
- [ ] SI-03.2 — Criar entidade Video, migration e gerador de public_id
- [ ] SI-03.3 — Infra: módulo de fila pg-boss com enqueue transacional
- [ ] SI-03.4 — Endpoint POST /videos/uploads
- [ ] SI-03.5 — Endpoint POST /videos/:public_id/upload/parts
- [ ] SI-03.6 — Endpoint POST /videos/:public_id/upload/complete
- [ ] SI-03.7 — Endpoints GET de status, reprodução e download
- [ ] SI-03.8 — Infra: processo do Video Worker (entrypoint, imagem com FFmpeg e serviço no Compose)
- [ ] SI-03.9 — Implementar processamento do vídeo (metadados, validação de codec e thumbnail)
- [ ] SI-03.10 — Implementar dead letter queue e reconciliação de uploads abandonados
- [ ] SI-03.11 — Criar cliente de upload de referência e demonstrar o upload de 10 GB

**Full test suites:**

- [ ] Backend tests pass (`cd nestjs-project && docker compose exec nestjs-api npm test -- --runInBand`)
- [ ] Worker tests that need FFmpeg pass (`cd nestjs-project && docker compose exec video-worker npm test -- --runInBand src/worker`)
- [ ] E2E tests pass (`cd nestjs-project && docker compose exec nestjs-api npm run test:e2e`)
- [ ] Reference client unit test passes on the host (`cd nestjs-project && node --test scripts/lib/part-plan.test.mjs`)
- [ ] Type/compilation checks pass (`cd nestjs-project && docker compose exec nestjs-api npx tsc --noEmit`)
- [ ] Lint passes (`cd nestjs-project && docker compose exec nestjs-api npm run lint`)
