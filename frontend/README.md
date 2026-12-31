# KHM Wholesale ERP frontend

## API configuration

Set `VITE_BACKEND_URL` to the backend origin (for example, `https://api.example.com`) in the frontend build environment. The frontend appends `/api` to this value. If it is unset, requests use the same-origin `/api` path.

For local development, set `VITE_BACKEND_URL` or `BACKEND_URL` in `frontend/.env`; Vite uses it to proxy `/api` and `/pdfs` requests to the backend.
