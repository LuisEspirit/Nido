# Despliegue de Nido en Render

Un solo servicio web en Render sirve la API REST (`/api/v1`), Swagger y la aplicación Angular (`/`).
Render no ofrece MySQL, así que la base de datos va en **Aiven for MySQL** (plan gratuito).

```
Navegador ──► Render (Docker: Spring Boot + Angular) ──► Aiven (MySQL 8, bd_nido)
```

## 1. Base de datos en Aiven

1. Crear una cuenta en <https://aiven.io> y un servicio **MySQL**, plan **Free**.
2. Cuando el servicio esté en *Running*, copiar de la pestaña *Overview*: **Host**, **Port**, **User** (`avnadmin`) y **Password**.
3. Cargar el script desde la carpeta `Nido` (pide la contraseña; no se escribe en el comando):

   ```powershell
   cmd /c '"C:\Program Files\MySQL\MySQL Server 9.7\bin\mysql.exe" -h HOST -P PUERTO -u avnadmin -p --ssl-mode=REQUIRED < database\bd_nido.sql'
   ```

   (Si `mysql` está en el PATH, basta con `mysql` en lugar de la ruta completa.)

   El script crea la base `bd_nido` con sus tablas y datos de ejemplo.

## 2. Servicio web en Render

1. En <https://render.com>: **New → Web Service → Public Git Repository** y pegar
   `https://github.com/LuisEspirit/Nido`.
2. Configuración:

   | Campo | Valor |
   |---|---|
   | Branch | `main` |
   | Root Directory | `Nido` |
   | Language | `Docker` (usa `Nido/Dockerfile`) |
   | Instance Type | `Free` |

3. Variables de entorno (*Environment*):

   | Variable | Valor |
   |---|---|
   | `SPRING_DATASOURCE_URL` | `jdbc:mysql://HOST:PUERTO/bd_nido?sslMode=REQUIRED&serverTimezone=America/Lima` |
   | `SPRING_DATASOURCE_USERNAME` | `avnadmin` |
   | `SPRING_DATASOURCE_PASSWORD` | la contraseña de Aiven |
   | `NIDO_JWT_SECRET` | texto aleatorio de 32 caracteres o más |

   Para generar el secreto JWT en PowerShell:

   ```powershell
   -join ((48..57)+(65..90)+(97..122) | Get-Random -Count 48 | ForEach-Object {[char]$_})
   ```

4. **Create Web Service**. La primera compilación tarda unos minutos. Al terminar, la URL es
   `https://NOMBRE.onrender.com`.

## 3. Verificación

- Aplicación: `https://NOMBRE.onrender.com/` (login con los usuarios de prueba, contraseña `Nido2026!`)
- Swagger: `https://NOMBRE.onrender.com/swagger-ui.html`
- Postman: cambiar `baseUrl` a `https://NOMBRE.onrender.com/api/v1`

## Notas

- **Plan gratuito:** Render apaga el servicio tras 15 minutos sin uso y el primer acceso tarda alrededor de 1 minuto en
  despertar. Antes de una demostración, abrir la URL unos minutos antes.
- **Fotos de evidencia:** las fotos de ejemplo vienen dentro de la imagen. Las que se suban en Render se pierden cuando el
  servicio se reinicia, porque el plan gratuito no tiene disco persistente.
- **Cambios:** cada push a `main` no se despliega solo (el repositorio se conectó como público); en Render usar
  **Manual Deploy → Deploy latest commit**.
- Las contraseñas solo van en las variables de entorno de Render, nunca en el repositorio.
