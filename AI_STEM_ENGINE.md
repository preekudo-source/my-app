# KUPABEATS AI Stem Separation integration

## Product behavior
Beat Studio is wired into the app navigation and contains four independent stem controls:
- Vocals
- Drums / beats
- Bass
- Other instruments

The UI supports offline/on-device and online modes as product choices. It does **not** claim to separate audio yet.

## Required engine integration

### Offline
Package a compatible, licensed four-stem model (for example, a suitably licensed Demucs-family model converted to an Android-supported runtime such as ONNX Runtime Mobile). Implement model download/installation, model versioning, device capability checks, chunked inference, cancellation, progress, temporary-file cleanup and output WAV encoding. Model weights are intentionally not included in this starter.

### Online
Deploy a backend that accepts an authenticated upload and returns job status plus four downloadable stem URLs. Do not put private API keys in the Android app. Use TLS, upload size limits, retention controls, rate limiting, consent, and delete uploaded audio when processing/retention policy allows.

Suggested API contract:
- `POST /v1/separations` multipart audio upload; returns `{ "jobId": "..."}`
- `GET /v1/separations/{jobId}` returns queued/running/complete/failed status
- Completed response returns `vocalsUrl`, `drumsUrl`, `bassUrl`, `otherUrl`
- `DELETE /v1/separations/{jobId}` deletes the job and stored source/stems

The Android app must download the stems and mix them locally using the four gain controls. Export WAV/MP3 only after a real stem result exists.

## Important
An equalizer, center-channel cancellation, or phase inversion is not reliable vocal/beat separation. A real source-separation model is required.
