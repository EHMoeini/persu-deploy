# Persu Deployment (DeployKit)

مخزن رسمی استقرار خودکار سرویس‌های **Persu** (شامل Backend جنگو، Chatbot فست‌ای‌پی‌آی، Router داخلی Nginx، Frontend نکست، PostgreSQL 17 و Redis 7) بر روی سرور با استفاده از Ansible و Docker.

---

## معماری

- **Router (Nginx):** `nginx:1.27-alpine` (پورت `8000` روی `api.persu.fpna.ir`؛ مسیریابی `/api/chat` به `chatbot:8000` و سایر مسیرها به `backend:8000`)
- **Backend (Django):** `ghcr.io/ehmoeini/persu-backend:latest` (ایزوله روی شبکه داخلی، ۲ رپلیکا، Redis DB `/1`)
- **Chatbot (FastAPI):** `ghcr.io/negarr6/persu-chatbot:latest` (ایزوله روی شبکه داخلی، ۲ رپلیکا، Redis DB `/2`)
- **Frontend (Next.js):** `ghcr.io/ehmoeini/persu-frontend:latest` (`persu.fpna.ir`)
- **Database:** `postgres:17-alpine` (ایزوله روی شبکه داخلی با والیوم `postgres_data`)
- **Cache:** `redis:7-alpine` (ایزوله روی شبکه داخلی)

---