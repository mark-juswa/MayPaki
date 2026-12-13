---
status: accepted
date: 2026-12-13
---

# Cloudflare R2 for photo attachments

Residents can attach **photos** (not documents) to messages, because a photo shows a clogged canal or a broken streetlight better than text. Photos need file storage outside Postgres. We use **Cloudflare R2** because it has **the most free space (10 GB) and keeps photo traffic off Render**. The backend hands the client a short-lived presigned URL, and the photo goes directly between the device and R2, so the slow free-tier backend never streams image bytes. R2 also charges nothing for downloads and speaks the standard S3 API, so moving to another provider later means changing configuration, not code.

## How it works

1. The client compresses and re-encodes the photo (for example with `expo-image-manipulator`). Re-encoding also strips EXIF metadata, including GPS location, which residents may not mean to share.
2. The client asks the API for an upload URL, naming the content type. The API allows only `image/jpeg`, `image/png` and `image/webp`, and returns a presigned `PUT` URL valid for a few minutes, under a random object key.
3. The client uploads to R2, then sends the message with the object key.
4. The API checks the object exists and is within the size cap (for example 5 MB, with a `HEAD` request) before saving the attachment row. An oversized object is deleted and the message is rejected.
5. The bucket is **private**. To view a photo, a client asks the API, which checks that the user can see the conversation and returns a presigned `GET` URL valid for a few minutes.

## Considered Options

- **Postgres `bytea` in Neon:** no new service, but Neon's free 0.5 GB would fill with a few hundred photos, crowding out messages.
- **Supabase Storage:** simple API, but only 1 GB free, and another vendor whose main product we don't use.
- **Render's local disk:** not possible. The free tier's filesystem is wiped on every deploy and restart.

## Consequences

- One more external service, with its own credentials (`R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, bucket name) kept in Render's environment variables.
- Presigned `PUT` URLs can't enforce a maximum size, so the size check happens after the upload (step 4).
- An upload whose message is never sent leaves an orphan object. A daily cleanup, run with the accountability clock's scheduler, deletes objects with no attachment row after 24 hours.
- Photos are personal data under the Data Privacy Act (RA 10173): the private bucket and per-request authorization apply to them like messages.
