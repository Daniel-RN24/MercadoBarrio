# MercadoBarrio

Monorepo del proyecto MercadoBarrio.

| Carpeta | Contenido | Stack |
|---|---|---|
| [`backend/`](backend) | API REST | Node.js, Express, Prisma (MariaDB) |
| [`frontend/`](frontend) | Aplicación web | React, Vite, Tailwind CSS, daisyUI |

La documentación (diagramas y colección de Postman) está en [`backend/documentacion/`](backend/documentacion).

## Cómo ejecutarlo

Cada parte tiene sus propias dependencias y su propio archivo `.env` (no se suben al repositorio).

```bash
# Backend
cd backend
npm install      # también ejecuta "prisma generate"
npm run dev

# Frontend (en otra terminal)
cd frontend
npm install
npm run dev
```

## Historial

Este repositorio une los antiguos `MercadoBarrio-Backend` y `MercadoBarrio-Frontend`
conservando todos sus commits de `main`. Para ver la historia completa de un archivo
anterior a la unión, usa `--follow`:

```bash
git log --follow -- backend/index.js
```
