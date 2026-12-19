# TruthLens

![CI](https://github.com/N-PRANAV-SAI/TruthLens-AI-Driven-Behavioral-Technical-Interview-Analytics/actions/workflows/ci.yml/badge.svg)

Real-time WebRTC interview platform with advisory facial-expression analytics, built to run within a 512 MB cloud memory limit using pure-NumPy inference.

## Live Demo
- App: https://truthlens-lovat-gamma.vercel.app (free tier, first load may take ~30–60s after idle)
- Backend health check: https://truthlens-backend-1ia4.onrender.com/health
- Walkthrough video: https://youtu.be/eqZYe7WvYz4?si=SqQ4uCeusXJKHuzW
- Note: Free uptime pingers can call `GET /health` to reduce cold-start sleep delays.

## Screenshots

| Landing | Live Room | Session Report (`/report`) |
|---|---|---|
| ![TruthLens Landing](assets/screenshots/home.png) | ![TruthLens Live Room](assets/screenshots/demo-workflow.png) | ![TruthLens Report](assets/screenshots/results.png) |

## Results

| Metric | Value | Sample Size / Setup | Caveat |
|---|---|---|---|
| Peak RAM (inference) | `89.68–95.17 MB` | Render Free Plan (512 MB RAM ceiling, Python 3.11.9, 1 worker); exact CPU hardware not recorded | Single-worker measurement; `ENABLE_DEEPFACE_AUTH=false` |
| Model load time | `413.1 ms` | `emotion_model_omni_mlx.npz` (78 `float32` tensors, 4.4 MB); exact CPU hardware not recorded | One-time startup load |
| Inference latency | `62–90 ms/frame` | CPU inference via `NumpyCNNLSTMEngine`; exact CPU hardware not recorded | Advisory 7-class facial-expression output only |
| Archived OMNI Top-1 Accuracy | `81.54%` | Archived training run (50 epochs, group-aware video-prefix split) | Not re-benchmarked in the cloud repo; not a lie detector |
| Automated tests | `8/8` pytest, `4/4` Jest | Local test suite (`tests/test_production_readiness.py`, `frontend/`) | Two-laptop cross-network WebRTC media not yet tested |

## Architecture
- React 19 frontend on Vercel connects to a FastAPI backend on Render over WebRTC and JWT-authenticated WebSockets (`/ws/{room_code}`).
- Pure-NumPy `NumpyCNNLSTMEngine` (CNN + Squeeze-and-Excitation + Dual-BiLSTM + Bahdanau Attention) caches per-session embeddings.
- Supabase PostgreSQL 17 persists 6 tables protected by 22 Row-Level Security policies; private Storage serves PDF reports via 300s signed URLs.
- Diagram: [docs/architecture.md](docs/architecture.md)

## Run Locally
```powershell
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
cd frontend; npm install --legacy-peer-deps; npm start
pytest -v tests/test_production_readiness.py
```

## Limitations & Known Issues
- **Render free-tier spin-down:** Backend sleeps after 15 minutes of inactivity; the first request can take ~30–60s to wake. The frontend shows `ServerStatusBanner` while waking.
- **Prior Supabase 526 incident (resolved):** An earlier health check returned PostgREST status `526`; the latest `/health` check returned HTTP `200` with `database.connected: true` (`mode: supabase`).
- **Ephemeral disk & RAM ceiling:** Local Render disk resets on redeploy (all data persists in Supabase), and Face ID biometric auth (`ENABLE_DEEPFACE_AUTH`) is disabled to stay under 512 MB RAM.
- **NAT traversal:** Google STUN is configured; symmetric NATs across two physical networks may require a TURN server.
- **Ethical scope:** Outputs are advisory 7-class facial-expression estimates only and do not determine honesty, deception, or psychological state.
