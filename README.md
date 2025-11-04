# gym-for-ever

Proyecto listo para subir a GitHub — App para controlar cobros mensuales y check-ins en un gimnasio.

## Estructura
- backend/  -> Node.js + Express + SQLite (servidor API)
- frontend/ -> React app (UI moderno, colores vivos)

## Cómo usar localmente
1. Backend:
   ```bash
   cd backend
   npm install
   node server.js
   ```
   El servidor arranca en http://localhost:3001 y creará `gym.db` automáticamente.

2. Frontend:
   ```bash
   cd frontend
   npm install
   npm start
   ```
   Abre http://localhost:3000

## Subir a GitHub
- Inicia un repo con el nombre `gym-for-ever`.
- Sube todos los archivos (puedes arrastrar el ZIP al nuevo repo o usar `git`).

## Notas
- Base de datos SQLite incluida (se crea en primer arranque).
- Cambiá moneda o textos en el frontend fácilmente.
