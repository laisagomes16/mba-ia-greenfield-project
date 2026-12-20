---
subproject: backend
runner: jest+supertest
scope: phase-03-videos
si: SI-03.7
target_file: nestjs-project/test/videos-read.e2e-spec.ts
---

# GET /videos/:public_id, /playback and /download Test Plan

## Application Overview

Three owner-only read endpoints for a video. `GET /videos/:public_id` returns the processing state and metadata that clients poll while the video is `uploading` or `processing`, including a presigned `thumbnail_url` when a thumbnail exists. `GET /videos/:public_id/playback` returns a presigned URL, valid for 2 hours, for progressive playback; the storage answers Range requests with `206`. `GET /videos/:public_id/download` returns a presigned URL, valid for 15 minutes, that downloads the original file under its original filename. Playback and download require `processing_status = ready`.

## Test Scenarios

### 1. GET /videos/:public_id

**Setup:** truncate `videos`, `channels`, `users` (and `verification_tokens`, `refresh_tokens`) before each test; bootstrap the Nest app from `AppModule` with the same global `ValidationPipe` and `DomainExceptionFilter` as `main.ts`; seed two confirmed users (owner and other), each with a channel, and log both in. Helper "ready video": as the owner, create a draft through `POST /videos/uploads` with `{ "filename": "My Clip.mp4", "content_type": "video/mp4", "size_bytes": <fixture size> }`, put the fixture MP4 at the video's `storage_key` and a JPEG at `videos/{id}/thumbnail.jpg` with the storage client, then update the row to `processing_status = ready` with `thumbnail_key`, metadata columns and `processed_at` filled (the worker is not running in this suite). `S3_PUBLIC_ENDPOINT` points to the internal MinIO endpoint in the test environment.

#### 1.1. returns-uploading-video-with-null-metadata

**Covers AC:** #1
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. As the owner, create a draft through `POST /videos/uploads` with `{ "filename": "clip.mp4", "content_type": "video/mp4", "size_bytes": 52428800 }`
  2. As the owner, send `GET /videos/{public_id}`
    - expect: status `200`
    - expect: body has `public_id`, `original_filename: "clip.mp4"`, `content_type: "video/mp4"`, `size_bytes: 52428800`, `processing_status: "uploading"` and `created_at`
    - expect: `failure_reason`, `duration_seconds`, `width`, `height`, `video_codec`, `audio_codec`, `container_format`, `thumbnail_url` and `processed_at` are all `null`

#### 1.2. ready-video-exposes-reachable-thumbnail

**Covers AC:** #2
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Create a "ready video"
  2. As the owner, send `GET /videos/{public_id}`
    - expect: status `200`
    - expect: `processing_status` is `"ready"` and metadata fields are filled
    - expect: `thumbnail_url` is a string
  3. Send `GET` to `thumbnail_url`
    - expect: status `200`
    - expect: `Content-Type` is `image/jpeg`

### 2. GET /videos/:public_id/playback

**Setup:** same as group 1.

#### 2.1. returns-playback-url-that-serves-range

**Covers AC:** #3
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Create a "ready video"
  2. As the owner, send `GET /videos/{public_id}/playback`
    - expect: status `200`
    - expect: body has `url` and `expires_at`
    - expect: `expires_at` is between 115 and 125 minutes after the request time
  3. Send `GET` to `url` with header `Range: bytes=0-1023`
    - expect: status `206`
    - expect: `Content-Range` starts with `bytes 0-1023/`
    - expect: `Content-Type` is `video/mp4`

#### 2.2. rejects-playback-of-video-not-ready

**Covers AC:** #5
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. As the owner, create a draft (still `uploading`)
  2. As the owner, send `GET /videos/{public_id}/playback`
    - expect: status `409`
    - expect: body `error` is `"VIDEO_NOT_READY"`

### 3. GET /videos/:public_id/download

**Setup:** same as group 1.

#### 3.1. returns-download-url-with-attachment-disposition

**Covers AC:** #4
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Create a "ready video"
  2. As the owner, send `GET /videos/{public_id}/download`
    - expect: status `200`
    - expect: body has `url` and `expires_at`
    - expect: `expires_at` is between 10 and 20 minutes after the request time
  3. Send `GET` to `url`
    - expect: status `200`
    - expect: `Content-Disposition` starts with `attachment` and contains `My Clip.mp4`

#### 3.2. rejects-download-of-video-not-ready

**Covers AC:** #5
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. As the owner, create a draft (still `uploading`)
  2. As the owner, send `GET /videos/{public_id}/download`
    - expect: status `409`
    - expect: body `error` is `"VIDEO_NOT_READY"`

### 4. Access control (all three endpoints)

**Setup:** same as group 1.

#### 4.1. hides-video-of-another-user

**Covers AC:** #6
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Create a "ready video" as the owner
  2. As the other user, send `GET /videos/{public_id}`, `GET /videos/{public_id}/playback` and `GET /videos/{public_id}/download`
    - expect: each returns status `404`
    - expect: each body `error` is `"VIDEO_NOT_FOUND"`

#### 4.2. requires-authentication

**Covers AC:** #7
**Source:** auto
**Last sync:** 2026-11-29T19:46:50Z

**Steps:**
  1. Create a "ready video" as the owner
  2. Without the `Authorization` header, send `GET /videos/{public_id}`, `GET /videos/{public_id}/playback` and `GET /videos/{public_id}/download`
    - expect: each returns status `401`
