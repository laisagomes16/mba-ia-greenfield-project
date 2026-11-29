---
subproject: backend
runner: jest+supertest
scope: phase-03-videos
si: SI-03.5
target_file: nestjs-project/test/videos-upload-parts.e2e-spec.ts
---

# POST /videos/:public_id/upload/parts Test Plan

## Application Overview

`POST /videos/:public_id/upload/parts` returns presigned `UploadPart` URLs, valid for 1 hour, for the requested part numbers of a video that is still `uploading`. The client then sends each part's bytes straight to the storage, so the file never goes through the API. Only the video's owner can request URLs; any other caller gets `404` so the video's existence is not revealed.

## Test Scenarios

### 1. POST /videos/:public_id/upload/parts

**Setup:** truncate `videos`, `channels`, `users` (and `verification_tokens`, `refresh_tokens`) before each test; bootstrap the Nest app from `AppModule` with the same global `ValidationPipe` and `DomainExceptionFilter` as `main.ts`; seed two confirmed users (owner and other), each with a channel, and log both in; as the owner, create a draft through `POST /videos/uploads` with `{ "filename": "clip.mp4", "content_type": "video/mp4", "size_bytes": 52428800 }` (`part_count` 4). In the test environment `S3_PUBLIC_ENDPOINT` points to the internal MinIO endpoint so the test process can reach the signed URLs.

#### 1.1. returns-signed-urls-for-requested-parts

**Covers AC:** #1
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. As the owner, send `POST /videos/{public_id}/upload/parts` with `{ "part_numbers": [1, 2] }`
    - expect: status `200`
    - expect: the response holds 2 items, each with `part_number`, `url` and `expires_at`
    - expect: the `part_number` values are `1` and `2`
    - expect: each `expires_at` is between 55 and 65 minutes after the request time

#### 1.2. signed-url-accepts-part-upload

**Covers AC:** #2
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. As the owner, request `{ "part_numbers": [1] }`
    - expect: status `200`
  2. Send `PUT` to the returned `url` with a 16777216-byte body
    - expect: storage answers `200` with an `ETag` header
  3. Call `ListParts` on the video's `storage_key` and `upload_id` through the storage client
    - expect: part number `1` is listed

#### 1.3. rejects-part-number-above-part-count

**Covers AC:** #3
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. As the owner, send `{ "part_numbers": [5] }` for the 4-part video
    - expect: status `400`
    - expect: body `error` is `"VALIDATION_ERROR"`

#### 1.4. rejects-more-than-100-part-numbers

**Covers AC:** #4
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. As the owner, send `part_numbers` with 101 distinct integers (`1..101`)
    - expect: status `400`
    - expect: body `error` is `"VALIDATION_ERROR"`

#### 1.5. hides-video-of-another-user

**Covers AC:** #5
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. As the other user, send `POST /videos/{public_id}/upload/parts` with `{ "part_numbers": [1] }` for the owner's video
    - expect: status `404`
    - expect: body `error` is `"VIDEO_NOT_FOUND"`

#### 1.6. returns-404-for-unknown-or-malformed-public-id

**Covers AC:** #6
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. As the owner, send the request with a well-formed `public_id` that does not exist (`AAAAAAAAAAA`)
    - expect: status `404`
    - expect: body `error` is `"VIDEO_NOT_FOUND"`
  2. As the owner, send the request with a malformed `public_id` (`not-a-valid-id!`)
    - expect: status `404`
    - expect: body `error` is `"VIDEO_NOT_FOUND"`

#### 1.7. rejects-video-not-uploading

**Covers AC:** #7
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Set the owner's video to `processing_status = processing` directly in the database
  2. As the owner, send `{ "part_numbers": [1] }`
    - expect: status `409`
    - expect: body `error` is `"VIDEO_NOT_UPLOADING"`
