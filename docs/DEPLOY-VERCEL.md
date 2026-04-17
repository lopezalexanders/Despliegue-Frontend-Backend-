# Despliegue en Vercel (Frontend + Backend externo)

Guía paso a paso para registrarte en Vercel y desplegar este proyecto. En Vercel desplegamos el **frontend** (ideal para Vite/React). El **backend** (NestJS + PostgreSQL) se despliega en un servicio externo (Railway, Render, etc.) y se conecta mediante la variable `VITE_API_BASE`. Incluye **GitHub Actions** para tests unitarios y e2e antes de permitir merge/deploy.

---

## 1. Registro en Vercel

1. Entra en [vercel.com](https://vercel.com) y pulsa **Sign Up**.
2. Elige **Continue with GitHub** (recomendado para conectar el repo).
3. Autoriza a Vercel para acceder a tus repositorios.
4. No hace falta tarjeta para el plan **Hobby (gratuito)**.

### Plan Hobby (gratuito)

- **Sitios estáticos y Serverless**: Deploy ilimitados, ancho de banda generoso.
- **Límites**: 1 build concurrente; 100 GB-hora de ejecución de serverless; adecuado para frontends y APIs ligeras.
- **Dominio**: Puedes usar un dominio propio o el subdominio `*.vercel.app`.

---

## 2. Desplegar el frontend en Vercel

1. En el dashboard de Vercel: **Add New** → **Project**.
2. Importa el repositorio **academic-ddd** desde GitHub.
3. Configura el proyecto como **monorepo**:
   - **Root Directory**: `packages/frontend` (o deja la raíz y configura Framework Preset y paths).
   - Si usas **Root Directory** = `packages/frontend`:
     - **Framework Preset**: Vite.
     - **Build Command**: `npm run build` (se ejecuta dentro de `packages/frontend`; necesitas instalar dependencias desde la raíz).
   - Para monorepos con npm workspaces, suele ser mejor dejar **Root Directory** vacío y configurar todo en la raíz:
     - **Root Directory**: (vacío)
     - **Framework Preset**: Other o Vite.
     - **Build Command**: `npm ci && npm run build -w packages/frontend`
     - **Output Directory**: `packages/frontend/dist`
     - **Install Command**: `npm ci`

4. **Environment Variables** (en Vercel, pestaña del proyecto):
   - `VITE_API_BASE`: URL pública del backend. La primera vez puedes poner un placeholder (ej. `https://tu-api.railway.app`) y actualizarla cuando tengas el backend desplegado.

5. **Deploy**. Vercel asignará una URL (ej. `academic-ddd-xxx.vercel.app`). Cada push a `main` generará un nuevo deploy si tienes la integración con GitHub activada.

### Si Root Directory = `packages/frontend`

- **Install Command**: desde la raíz no se puede si el root del proyecto en Vercel es `packages/frontend`. En ese caso:
  - **Install**: `npm ci` (solo instala de `packages/frontend`); si el frontend no tiene todas las dependencias en su `package.json`, puede fallar.
  - Mejor: **Root Directory** vacío, **Build Command** = `npm ci && npm run build -w packages/frontend`, **Output Directory** = `packages/frontend/dist`.

---

## 3. Desplegar el backend (Railway o Render, gratuito)

Vercel no está pensado para una app NestJS con PostgreSQL persistente. Opciones recomendadas:

### Opción A: Railway

1. [railway.app](https://railway.app) → **Login with GitHub**.
2. **New Project** → **Deploy from GitHub repo** → elige **academic-ddd**.
3. **Settings** del servicio:
   - **Root Directory**: `packages/backend`
   - **Build Command**: `npm ci --prefix ../.. && npm run build -w packages/backend` (o desde raíz: `npm ci && npm run build -w packages/backend` si el contexto es la raíz).
   - **Start Command**: `node dist/main.js` (o `node packages/backend/dist/main.js` si ejecutas desde raíz).
4. Añade el **add-on PostgreSQL** en el mismo proyecto; Railway asigna variables `DATABASE_URL` o separadas. Adapta el backend para usar `TYPEORM_URL` o las variables que exponga Railway (o configura TYPEORM_HOST, PORT, etc. desde el panel).
5. Variables de entorno: `NODE_ENV=production`, `JWT_SECRET`, y las de TypeORM/Postgres.
6. Anota la URL pública del servicio (ej. `https://academic-ddd-production.up.railway.app`) y ponla en **Vercel** como `VITE_API_BASE` en el proyecto frontend.

### Opción B: Render

1. [render.com](https://render.com) → **Get Started** con GitHub.
2. **New** → **Web Service** → conecta el repo **academic-ddd**.
3. **Root Directory**: `packages/backend`.
4. **Build Command**: `npm install -g npm && npm ci --prefix ../.. && npm run build -w backend` (ajusta si el contexto es la raíz).
5. **Start Command**: `node dist/main.js`.
6. **Add PostgreSQL** (base de datos) en el mismo grupo; Render inyecta variables como `DATABASE_URL`. Configura en el backend el uso de esa URL o mapea a TYPEORM_*.
7. Añade `JWT_SECRET`, `NODE_ENV=production`, etc. en **Environment**.
8. Anota la URL del Web Service y úsala como `VITE_API_BASE` en Vercel.

---


## 4. Resumen de pasos

1. **Vercel** (frontend): Cuenta con GitHub, nuevo proyecto desde repo, monorepo con root en raíz, build `npm ci && npm run build -w packages/frontend`, output `packages/frontend/dist`, variable `VITE_API_BASE` = URL del backend.
2. **Backend**: Railway o Render, repo mismo, root `packages/backend`, build/start según guía, PostgreSQL añadido, variables de entorno y URL pública.
3. **Conectar**: En Vercel, `VITE_API_BASE` = URL del backend; redeploy del frontend si cambias la URL.
4. **CI**: Workflow con tests unitarios y e2e; branch protection para que solo se fusione cuando pasen los tests.

**Backend con Docker:** Despliega el backend como imagen Docker en Railway o Render (Dockerfile Path = `packages/backend/Dockerfile`). Opcional: usar imágenes construidas en GitHub Actions (ghcr.io) si el servicio soporta deploy desde registry.

---

## Tips para usar Vercel y backend de forma gratuita

- **Vercel Hobby**: Sin tarjeta, suficiente para el frontend; evita funciones serverless pesadas o muchas invocaciones si no quieres límites.
- **Railway**: Plan gratuito con límite de uso mensual; suficiente para un backend de pruebas/demo.
- **Render**: Tier gratuito para Web Services (se duerme tras inactividad); gratis para PostgreSQL pequeño. Ideal para backend + DB de desarrollo/demo.
- **Dominio**: En Vercel puedes añadir un dominio propio gratis (solo el dominio lo pagas a tu registrador).

---

## Mejores prácticas

- **CORS**: En el backend (NestJS), configura CORS con el origen del frontend en producción (ej. `https://tu-app.vercel.app`).
- **Secrets**: `JWT_SECRET` y credenciales de DB solo en variables de entorno del backend (Railway/Render), nunca en el repo ni en el frontend.
- **VITE_API_BASE**: Solo se usa en build; si cambias la URL del backend, hay que volver a desplegar el frontend en Vercel.
- **Rama**: Despliega solo desde `main` y exige que el CI pase antes de merge.
- **HTTPS**: Usa siempre `https://` en `VITE_API_BASE` y en producción.
