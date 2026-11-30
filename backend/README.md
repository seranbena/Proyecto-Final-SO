# Backend – Información de Sistemas Operativos

API REST hecha con **Flask** y **PostgreSQL**, empaquetada con **Docker** y desplegada en una máquina virtual de **Azure**. Es la parte backend del proyecto final del corte 3 de la asignatura de Sistemas Operativos: expone la información de sistemas operativos guardada en una base de datos para que el frontend la consuma.

**URL pública:** https://api-proyectososergio.scaleautomatization.tech

---

## Tecnologías

| Componente | Tecnología |
|---|---|
| Lenguaje / framework | Python 3.12, Flask |
| Conexión a la base de datos | psycopg 3 |
| Servidor de aplicación | Gunicorn (2 workers) |
| Base de datos | PostgreSQL 17 (Alpine) |
| Contenedores | Docker y Docker Compose |
| Nube | Azure VM (Ubuntu 24.04) |
| Proxy inverso | Nginx |
| Certificado HTTPS | Certbot (Let's Encrypt) |
| Registro de imágenes | Docker Hub |

## Estructura del repositorio

```
.
├── frontend/     # Interfaz del proyecto
├── Backend/      # API Flask (app.py, requirements.txt, Dockerfile, docker-compose.yml)
└── db/           # Scripts / datos de la base de datos
```

---

## Endpoints

La API no usa autenticación.

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/salud` | Ejecuta `SELECT 1` en la base de datos y devuelve `{"estado": "ok"}` si responde. Si la base de datos no responde, el endpoint falla con un error 500. |
| `GET` | `/api/sistemas` | Devuelve la lista de sistemas operativos guardada en la base de datos, ordenada por año. |

### Formato de `/api/sistemas`

Devuelve un arreglo JSON donde cada elemento tiene:

| Campo | Descripción |
|---|---|
| `nombre` | Nombre del sistema operativo. |
| `anio` | Año asociado al sistema operativo. |
| `tipo` | Tipo de sistema operativo. |

Los datos salen de la tabla `sistemas_operativos`:

```sql
SELECT nombre, anio, tipo FROM sistemas_operativos ORDER BY anio
```

Ejemplo de respuesta (valores ilustrativos):

```json
[
  { "nombre": "Ejemplo A", "anio": 1991, "tipo": "Ejemplo" },
  { "nombre": "Ejemplo B", "anio": 2001, "tipo": "Ejemplo" }
]
```

### Ejemplos

```bash
curl https://api-proyectososergio.scaleautomatization.tech/api/salud
# {"estado": "ok"}

curl https://api-proyectososergio.scaleautomatization.tech/api/sistemas
# [ { ... }, { ... } ]
```

---

## Variables de entorno

Crea un archivo `.env` junto al `docker-compose.yml` (no lo subas al repositorio):

```dotenv
POSTGRES_USER=so
POSTGRES_PASSWORD=cambia-esta-clave
POSTGRES_DB=so
DATABASE_URL=postgresql://so:cambia-esta-clave@HOST_DE_LA_DB:5432/so
ORIGEN_PERMITIDO=https://gNN.dominio-del-curso
```

| Variable | Descripción |
|---|---|
| `POSTGRES_USER` | Usuario de PostgreSQL. |
| `POSTGRES_PASSWORD` | Contraseña de PostgreSQL. |
| `POSTGRES_DB` | Nombre de la base de datos. |
| `DATABASE_URL` | Cadena de conexión que usa el backend. **Obligatoria**: sin ella la app no arranca. |
| `ORIGEN_PERMITIDO` | URL del frontend permitida por CORS (por ejemplo `https://g07.dominio.com`, sin `/` al final). Se envía en el encabezado `Access-Control-Allow-Origin`. Si queda vacía, no se agrega el encabezado y el navegador bloqueará las peticiones del frontend. |

> Cambia `cambia-esta-clave` por una contraseña propia y mantenla igual en `POSTGRES_PASSWORD` y en `DATABASE_URL`.

---

## Ejecución local con Docker

**Requisitos:** Docker y Docker Compose.

```bash
# 1. Clonar el repositorio
git clone <URL_DEL_REPOSITORIO>
cd <CARPETA_DEL_REPOSITORIO>/Backend

# 2. Crear el archivo .env (ver sección anterior)

# 3. Construir y levantar los contenedores
docker compose up -d --build

# 4. Probar
curl http://localhost:8000/api/salud
```

Comandos útiles:

```bash
docker compose logs -f backend   # ver logs del backend
docker compose ps                # estado de los contenedores
docker compose down              # detener
docker compose down -v           # detener y borrar el volumen de datos
```

### Servicios definidos en `docker-compose.yml`

- **backend** (`flask-backend`): construido desde el `Dockerfile`, expone el puerto `8000` y espera a que la base de datos esté saludable antes de iniciar.
- **db** (`flask-postgres`): `postgres:17-alpine` con healthcheck (`pg_isready`) y volumen persistente `postgres_data`.

### Imagen Docker

La imagen del backend usa `python:3.12-slim`, corre con un usuario sin privilegios (`appuser`) y arranca con Gunicorn en el puerto `8000`.

### Publicar la imagen en Docker Hub

```bash
docker login
docker build -t alejandroqh0906/flask-backend:tagname .
docker push alejandroqh0906/flask-backend:tagname
```

Reemplaza `tagname` por la versión que publiques (por ejemplo `1.0`).

---

## Despliegue en Azure

El backend corre en una máquina virtual creada con una cuenta de estudiante de Azure.

| Característica | Valor |
|---|---|
| Sistema operativo | Ubuntu 24.04 (Linux) |
| Región | North Central US |
| Tamaño | Standard B2as v2 (2 vCPU, 8 GiB de memoria) |
| Puertos abiertos (NSG) | 22 (SSH), 80 (HTTP), 443 (HTTPS) |

### Pasos seguidos

1. **Crear la VM** en Azure con Ubuntu 24.04 y el tamaño indicado.
2. **Configurar el acceso SSH** con un par de llaves; Azure entrega el archivo `.pem`, que se guarda de forma segura.
3. **Abrir los puertos** 22, 80 y 443 en el grupo de seguridad de red (NSG).
4. **Conectarse por SSH:**
   ```bash
   chmod 400 llave.pem
   ssh -i llave.pem <USUARIO>@<IP_PUBLICA>
   ```
5. **Actualizar los paquetes:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```
6. **Instalar Docker** (y el plugin de Compose).
7. **Descargar la imagen del backend** desde Docker Hub:
   ```bash
   docker pull alejandroqh0906/flask-backend:tagname
   ```
8. **Crear el `.env`** en la VM con los valores reales y **levantar los servicios:**
   ```bash
   docker compose up -d
   ```
9. **Exponer la API con Nginx** como proxy inverso hacia el puerto `8000` del contenedor (ver sección siguiente).
10. **Activar HTTPS con Certbot** para el dominio `api-proyectososergio.scaleautomatization.tech`.

### Nginx y HTTPS con Certbot

El dominio apunta a la IP pública de la VM. Nginx recibe el tráfico en los puertos 80 y 443 y lo reenvía al backend, que escucha en el puerto `8000` de la propia VM. En Azure solo se abren los puertos 22, 80 y 443, así que el 8000 no es accesible desde internet.

```bash
sudo apt install -y nginx certbot python3-certbot-nginx
```

Configuración de ejemplo en `/etc/nginx/sites-available/api`:

```nginx
server {
    listen 80;
    server_name api-proyectososergio.scaleautomatization.tech;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/api /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx

# Obtener el certificado y configurar la redirección a HTTPS
sudo certbot --nginx -d api-proyectososergio.scaleautomatization.tech
```

Certbot instala el certificado de Let's Encrypt, modifica la configuración de Nginx para usar HTTPS y programa la renovación automática. Se puede comprobar con:

```bash
sudo certbot renew --dry-run
```

### Actualizar el despliegue

```bash
docker pull alejandroqh0906/flask-backend:tagname
docker compose up -d
```

---

## Autor

- **Autor 1:** `DIEGO ALEJANDRO QUICENO HERNANDEZ`
- **Autor 2:** `SERGIO ANDRES NARANJO BENAVIDES`
- **Curso:** Sistemas Operativos – Corte 3, proyecto final
- **Universidad:** `UNIVERSIDAD AUTONOMA DE MANIZALES`
