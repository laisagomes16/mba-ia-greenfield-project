---
subproject: backend
runner: jest+supertest
scope: phase-03-videos
si: SI-03.4
target_file: nestjs-project/test/videos-upload-init.e2e-spec.ts
---

# POST /videos/uploads Test Plan

## Application Overview

`POST /videos/uploads` starts a video upload. It checks the declared file against the format allowlist (`video/mp4`, `video/webm`, with a matching extension) and the 10 GB limit, creates the video draft in the caller's channel with `processing_status = uploading`, and opens an S3 multipart upload on the server, which owns the object key and the upload ID. The response tells the client how to split the file (`part_size_bytes`, `part_count`) so it can request presigned part URLs next.

## Test Scenarios

### 1. POST /videos/uploads

**Setup:** truncate `videos`, `channels`, `users` (and `verification_tokens`, `refresh_tokens`) before each test; bootstrap the Nest app from `AppModule` with the same global `ValidationPipe` and `DomainExceptionFilter` as `main.ts`; seed a confirmed user with its channel and log in through `POST /auth/login` to get an access token; the MinIO bucket exists (created by the storage bootstrap).

#### 1.1. creates-draft-and-returns-multipart-plan

**Covers AC:** #1
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Send `POST /videos/uploads` with `Authorization: Bearer <token>` and body `{ "filename": "clip.mp4", "content_type": "video/mp4", "size_bytes": 52428800 }`
    - expect: status `201`
    - expect: `public_id` is a string of 11 characters matching `^[A-Za-z0-9_-]{11}$`
    - expect: `processing_status` is `"uploading"`
    - expect: `part_size_bytes` is `16777216`
    - expect: `part_count` is `4`

#### 1.2. persists-draft-row-with-upload-id

**Covers AC:** #7
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Send the valid request from 1.1
    - expect: status `201`
  2. Query `videos` by the returned `public_id`
    - expect: exactly one row with `processing_status = uploading`
    - expect: `upload_id` is not null
    - expect: `storage_key` equals `videos/{id}/original`, where `{id}` is the row's `id`
    - expect: `channel_id` equals the id of the seeded user's channel

#### 1.3. rejects-file-larger-than-10gb

**Covers AC:** #2
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Send `POST /videos/uploads` authenticated with `{ "filename": "clip.mp4", "content_type": "video/mp4", "size_bytes": 10737418241 }`
    - expect: status `413`
    - expect: body `error` is `"FILE_TOO_LARGE"`
    - expect: no row in `videos`

#### 1.4. rejects-content-type-outside-allowlist

**Covers AC:** #3
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Send `POST /videos/uploads` authenticated with `{ "filename": "clip.mov", "content_type": "video/quicktime", "size_bytes": 52428800 }`
    - expect: status `415`
    - expect: body `error` is `"UNSUPPORTED_FORMAT"`
    - expect: no row in `videos`

#### 1.5. rejects-extension-not-matching-content-type

**Covers AC:** #4
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Send `POST /videos/uploads` authenticated with `{ "filename": "clip.mov", "content_type": "video/mp4", "size_bytes": 52428800 }`
    - expect: status `415`
    - expect: body `error` is `"UNSUPPORTED_FORMAT"`

#### 1.6. rejects-unknown-body-field

**Covers AC:** #5
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Send `POST /videos/uploads` authenticated with the valid body from 1.1 plus `"title": "x"`
    - expect: status `400`
    - expect: body `error` is `"VALIDATION_ERROR"`

#### 1.7. requires-authentication

**Covers AC:** #6
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Send `POST /videos/uploads` without the `Authorization` header and with the valid body from 1.1
    - expect: status `401`
    - expect: no row in `videos`
