# Guia de Instalacion y Despliegue

## 1. Alcance
Esta guia cubre:
- Instalacion local (Windows + PowerShell).
- Ejecucion con Docker Compose (recomendada).
- Verificaciones de funcionamiento.
- Operaciones basicas de despliegue y mantenimiento.

## 2. Requisitos
- Docker Desktop (recomendado) con engine Linux activo.
- Opcion alternativa sin Docker:
  - Python 3.10 o superior.
  - MongoDB local accesible en `mongodb://localhost:27017/`.

## 3. Variables de entorno
Archivo base: `.env.example`

Variables:
- `SECRET_KEY`: clave de sesion Flask.
- `MONGO_URI`: cadena de conexion MongoDB.

Ejemplo:
```env
SECRET_KEY=pon_aqui_una_clave_larga
MONGO_URI=mongodb://localhost:27017/
```

## 4. Instalacion y arranque con Docker (recomendado)
Desde la carpeta del proyecto (`proyecto/`):

```powershell
docker compose up --build
```

Servicios esperados:
- App Flask: `http://localhost:5000`
- Mongo Express: `http://localhost:8081`
- MongoDB: puerto `27017`

Detener servicios:
```powershell
docker compose down
```

Detener y eliminar volumen de datos:
```powershell
docker compose down -v
```

## 5. Instalacion y arranque local (sin Docker)
Desde `proyecto/`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python app.py
```

Acceso:
- `http://127.0.0.1:5000`

## 6. Verificacion de despliegue
Checklist rapido:
1. `docker compose ps` muestra `app`, `mongo` y `mongo-express` en estado `Up` (si usas Docker).
2. La app responde en `http://localhost:5000`.
3. Login funcional con credenciales iniciales:
   - usuario: `admin`
   - password: `admin123`
4. Puedes crear un alumno y verlo en `/alumnos/listar`.

## 7. Comandos operativos utiles
Ver logs de la app:
```powershell
docker compose logs app --tail=100
```

Rebuild completo:
```powershell
docker compose down
docker compose up --build
```

Estado de contenedores:
```powershell
docker compose ps
```

## 8. Problemas frecuentes
- `ModuleNotFoundError: No module named 'pymongo'`
  - Instalar dependencias: `pip install -r requirements.txt`.
- `localhost:5000` no abre con Docker
  - Verificar `docker compose ps` y `docker compose logs app`.
- Error de Docker pipe en Windows (`dockerDesktopLinuxEngine`)
  - Iniciar/reiniciar Docker Desktop.

## 9. Despliegue a servidor
Pasos generales:
1. Instalar Docker y Docker Compose en el servidor.
2. Copiar el proyecto y definir variables de entorno en `.env`.
3. Ejecutar:
   - `docker compose up --build -d`
4. Publicar puertos necesarios (5000, opcional 8081).
5. Configurar proxy inverso (Nginx/Caddy) y HTTPS para entorno productivo.

Nota:
- El servidor de Flask actual es de desarrollo (`debug=True`). Para produccion se recomienda WSGI (por ejemplo, Gunicorn + proxy inverso).
