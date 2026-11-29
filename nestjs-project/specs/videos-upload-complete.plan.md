---
subproject: backend
runner: jest+supertest
scope: phase-03-videos
si: SI-03.6
target_file: nestjs-project/test/videos-upload-complete.e2e-spec.ts
---

# POST /videos/:public_id/upload/complete Test Plan

## Application Overview

`POST /videos/:public_id/upload/complete` finishes the multipart upload. The server checks that every part `1..part_count` is in the storage, completes the upload, and checks the final object's size against the declared `size_bytes`. It then moves the video from `uploading` to `processing` and enqueues the `video-processing` job in the same database transaction, so a video is never in `processing` without a job and a job is never created for a video that stayed in `uploading`.

## Test Scenarios

### 1. POST /videos/:public_id/upload/complete

**Setup:** truncate `videos`, `channels`, `users` (and `verification_tokens`, `refresh_tokens`) and delete all `pgboss.job` rows before each test; bootstrap the Nest app from `AppModule` with the same global `ValidationPipe` and `DomainExceptionFilter` as `main.ts` (pg-boss started, no worker consuming the queue); seed two confirmed users (owner and other), each with a channel, and log both in. Helper "upload all parts": as the owner, create a draft through `POST /videos/uploads` with `{ "filename": "clip.mp4", "content_type": "video/mp4", "size_bytes": 20971520 }` (`part_count` 2), request `{ "part_numbers": [1, 2] }`, and `PUT` 16777216 bytes to part 1 and 4194304 bytes to part 2. `S3_PUBLIC_ENDPOINT` points to the internal MinIO endpoint in the test environment.

#### 1.1. completes-upload-and-starts-processing

**Covers AC:** #1, #2
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Run "upload all parts"
  2. As the owner, send `POST /videos/{public_id}/upload/complete`
    - expect: status `200`
    - expect: body is `{ "public_id": "<public_id>", "processing_status": "processing" }`
  3. Query `videos` by `public_id`
    - expect: `processing_status = processing`
    - expect: `upload_id` is null
  4. Query `pgboss.job` where `name = 'video-processing'`
    - expect: exactly one job, whose `data` is `{ "video_id": "<video id>" }`

#### 1.2. rejects-when-a-part-is-missing

**Covers AC:** #3
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Create the 2-part draft and upload only part 1
  2. As the owner, send `POST /videos/{public_id}/upload/complete`
    - expect: status `409`
    - expect: body `error` is `"UPLOAD_INCOMPLETE"`
  3. Query `videos` by `public_id`
    - expect: `processing_status = uploading`
    - expect: no `video-processing` job exists

#### 1.3. rejects-object-size-different-from-declared

**Covers AC:** #4
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Create the 2-part draft, upload part 1 with 16777216 bytes and part 2 with 1048576 bytes (final object 17825792 bytes, declared 20971520)
  2. As the owner, send `POST /videos/{public_id}/upload/complete`
    - expect: status `413`
    - expect: body `error` is `"FILE_TOO_LARGE"`
  3. Call `HeadObject` on the video's `storage_key`
    - expect: storage answers not found (the object was deleted)
    - expect: no `video-processing` job exists

#### 1.4. second-call-is-rejected-without-new-job

**Covers AC:** #5
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Run "upload all parts" and complete the upload once
    - expect: status `200`
  2. As the owner, send `POST /videos/{public_id}/upload/complete` again
    - expect: status `409`
    - expect: body `error` is `"VIDEO_NOT_UPLOADING"`
  3. Query `pgboss.job` where `name = 'video-processing'`
    - expect: still exactly one job

#### 1.5. hides-video-of-another-user

**Covers AC:** #6
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Run "upload all parts" as the owner
  2. As the other user, send `POST /videos/{public_id}/upload/complete`
    - expect: status `404`
    - expect: body `error` is `"VIDEO_NOT_FOUND"`
  3. Query `videos` by `public_id`
    - expect: `processing_status = uploading`

#### 1.6. rolls-back-status-when-enqueue-fails

**Covers AC:** #7
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Bootstrap the app with `QueueService.sendInTransaction` overridden (`overrideProvider`) to throw after the status update ran in the transaction
  2. Run "upload all parts"
  3. As the owner, send `POST /videos/{public_id}/upload/complete`
    - expect: status `500`
  4. Query `videos` by `public_id`
    - expect: `processing_status = uploading` (the transaction was rolled back)
    - expect: no `video-processing` job exists
