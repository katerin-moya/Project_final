# TodoApp - React (Vite) + FastAPI + MySQL

## Estructura
- backend/: FastAPI app (carpeta `app`)
- frontend/: Vite + React app

## Pasos rápidos
1. Crear la base de datos MySQL y la tabla `tasks`:

```sql
CREATE DATABASE todoapp;
USE todoapp;
CREATE TABLE tasks (
  id INT PRIMARY KEY AUTO_INCREMENT,
  title VARCHAR(255) NOT NULL,
  completed TINYINT(1) DEFAULT 0
);
```

2. Backend:
- Ir a `backend/`
- Crear y activar virtualenv
- `pip install -r app/requirements.txt`
- Ajustar las variables de entorno `DB_USER`, `DB_PASS` si las usas
- Ejecutar: `uvicorn app.main:app --reload --port 8000`

3. Frontend:
- Ir a `frontend/`
- `npm install`
- `npm run dev`

4. Abrir `http://localhost:5173` (por defecto) y la API en `http://localhost:8000`

**Recuerda** cambiar la contraseña en el `database.py` o exportar `DB_PASS`.
