# Guia de Instalacion de Docker y MongoDB (Windows)

## 1. Instalar Docker Desktop
1. Descarga Docker Desktop desde la web oficial de Docker.
2. Ejecuta el instalador y deja activada la opcion de usar WSL2.
3. Reinicia el equipo si el instalador lo solicita.
4. Abre Docker Desktop y espera el estado "Engine running".

Verificacion:
```powershell
docker version
docker info
```

Si aparece error de pipe `dockerDesktopLinuxEngine`, Docker Desktop no esta iniciado.

## 2. Arrancar MongoDB con Docker
Desde la carpeta del proyecto:

```powershell
cd C:\Users\Vargas\Desktop\arquitectura\proyecto\proyecto
docker compose up --build
```

Esto levanta:
- `mongo` (MongoDB) en `localhost:27017`
- `mongo-express` en `http://localhost:8081`
- `app` en `http://localhost:5000`

## 3. Validar que MongoDB esta corriendo
Comprobar contenedores:
```powershell
docker compose ps
```

Debes ver `mongo` en estado `Up`.

Comprobar logs de Mongo:
```powershell
docker compose logs mongo --tail=50
```

## 4. Acceder a Mongo Express (interfaz web)
URL:
- `http://localhost:8081`

Credenciales:
- usuario: `mongoexpressuser`
- password: `mongoexpresspass`

## 5. Conexion de la app con MongoDB
La app usa esta variable:
- `MONGO_URI` (por defecto en Docker: `mongodb://mongo:27017/`)

Con Docker Compose no necesitas tocar nada adicional: ya va configurada.

## 6. Comandos utiles
Levantar en segundo plano:
```powershell
docker compose up --build -d
```

Detener:
```powershell
docker compose down
```

Detener y borrar datos:
```powershell
docker compose down -v
```

Revisar logs de app:
```powershell
docker compose logs app --tail=100
```

## 7. Problemas comunes
- `localhost:5000` no abre y `mongo` si:
  - Revisar `docker compose logs app --tail=100`.
- `ModuleNotFoundError` al ejecutar `python app.py` local:
  - Ejecutar `pip install -r requirements.txt`.
- Error de Docker engine no encontrado:
  - Abrir/reiniciar Docker Desktop.
