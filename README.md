# OpenBot Server

**Paquete Operativo** self-hosted para desplegar y operar una **Instancia de Servidor** del **Servidor OpenBot** ([`nightly-labs/openbot`](https://github.com/nightly-labs/openbot)) en **Modo Servidor Headless** usando la **Imagen de Servidor** publicada en GitHub Container Registry (`ghcr.io/lopez19/openbot-server`) mediante Docker y Docker Compose.

## Características principales

- **Despliegue listo para usar desde GHCR**: utiliza la **Imagen de Servidor** preconstruida `ghcr.io/lopez19/openbot-server` con soporte multiarquitectura (`amd64` y `arm64`).
- **Modo Servidor Headless**: pensado para hospedar y administrar agentes de IA persistentes de forma remota sin pantalla física ni interfaz gráfica para el operador.
- **Perfil de Aislamiento endurecido**: incluye un perfil [`seccomp.json`](seccomp.json) personalizado junto con `no-new-privileges:true`, ejecución como usuario no root `openbot` (`UID`/`GID` `1000`), `tini` como `PID 1` con apagado ordenado (`SIGTERM`, `stop_grace_period: 60s`) y `HEALTHCHECK` integrado.
- **Persistencia centralizada**: monta el volumen nombrado `openbot-data` en `/data` como **Espacio de Datos** indivisible de la instancia.

## Requisitos previos

- **Docker Engine**
- **Docker Compose v2** (`docker compose`)
- Host Linux con arquitectura `amd64` (`x86_64`) o `arm64` (`aarch64`)
- Acceso de red a `ghcr.io` para descargar la **Imagen de Servidor**

## Inicio rápido

### 1. Clonar el repositorio y preparar la configuración (opcional)

```bash
git clone https://github.com/Lopez19/openbot-server.git
cd openbot-server
cp .env.example .env
```

> Crear `.env` es opcional si vas a usar los valores por defecto definidos en [`compose.yaml`](compose.yaml) (`OPENBOT_VERSION=0.85.0`, `TZ=UTC`, `OPENBOT_DISPLAY_SIZE=1280x800`).

### 2. Iniciar la Instancia de Servidor

Descarga la **Imagen de Servidor** publicada en `ghcr.io/lopez19/openbot-server` e inicia el servicio en segundo plano:

```bash
docker compose up -d
```

### 3. Completar la Reclamación

Una vez iniciada la **Instancia de Servidor**, vincúlala con tu cuenta de OpenBot mediante el flujo de **Reclamación**:

- **Verificación interactiva** (solicita correo electrónico y código de un solo uso; admite `--name <nombre>` para identificar la instancia):

  ```bash
  docker compose exec openbot openbot login
  ```

- **Mediante token temporal de Reclamación** (útil cuando un operador despliega la instancia para otro usuario):

  ```bash
  docker compose exec openbot openbot login --claim
  ```

### 4. Verificar estado y registros

```bash
docker compose ps
docker compose exec openbot openbot status
docker compose logs -f openbot
```

La imagen incluye un `HEALTHCHECK` que verifica cada `30s` (tras un `start-period` de `45s`, con timeout de `10s` y hasta `3` reintentos) que exista el socket `/run/openbot/control.sock` y que `openbot status` responda correctamente.

## Configuración

Las variables soportadas para el despliegue en [`compose.yaml`](compose.yaml) se resumen a continuación:

| Variable | Valor por defecto | Descripción |
| :--- | :--- | :--- |
| `OPENBOT_VERSION` | `0.85.0` | Etiqueta de versión de `ghcr.io/lopez19/openbot-server` a desplegar. |
| `TZ` | `UTC` | Zona horaria del contenedor. |
| `OPENBOT_DISPLAY_SIZE` | `1280x800` | Resolución del display virtual usado en **Modo Servidor Headless**. |
| `XAI_API_KEY` | — | Clave de API de xAI (opcional). |
| `CURSOR_API_KEY` | — | Clave de API de Cursor (opcional). |
| `CLINE_API_KEY` | — | Clave de API de Cline (opcional). |
| `OPENBOT_AUTH_API_URL` | — | URL del servicio de autenticación de OpenBot self-hosted (opcional; debe configurarse junto con `OPENBOT_REMOTE_SIGNAL_URL`). |
| `OPENBOT_REMOTE_SIGNAL_URL` | — | URL del servicio de señalización remota self-hosted (opcional; debe configurarse junto con `OPENBOT_AUTH_API_URL`). |
| `API_ANYTHING_HOST_DIR` | `${HOME}/.api-anything` | Directorio del host montado en `/data/.api-anything` (`rw`) para compartir configuración y sesiones de `api-anything` (opcional; requiere descomentar el montaje en [`compose.yaml`](compose.yaml)). |

> **Nota de seguridad**: los agentes ejecutados dentro del contenedor heredan sus variables de entorno. Por ello, las claves de proveedores y las URLs del servicio self-hosted vienen comentadas en [`compose.yaml`](compose.yaml); descomenta únicamente las variables que realmente necesites antes de definirlas en `.env` (archivo ignorado por Git en [`.gitignore`](.gitignore)).

## Seguridad y Perfil de Aislamiento

Este repositorio define un **Perfil de Aislamiento** diseñado para ejecutar el sandbox interno de Electron/Chromium sin otorgar privilegios elevados sobre el host:

- **Perfil [`seccomp.json`](seccomp.json)**: amplía la política `seccomp` estándar permitiendo explícitamente las llamadas `clone` y `unshare` necesarias para que el sandbox de Electron cree namespaces de usuario, PID y red.
- **`no-new-privileges:true`**: impide que los procesos dentro del contenedor adquieran privilegios adicionales mediante binarios `setuid`/`setgid` o capacidades heredadas.
- **Usuario no root**: el servicio se ejecuta como usuario `openbot` (`UID 1000`, `GID 1000`), con `XDG_RUNTIME_DIR=/run/openbot` (`0700`).
- **Memoria compartida (`shm_size: 1g`)**: asigna `1 GiB` en `/dev/shm` para los procesos de Electron/Chromium.
- **Gestión de señales y reinicio (`tini`)**: `tini` actúa como `PID 1` reenviando `SIGTERM` al proceso del servidor, con `stop_grace_period: 60s` y `restart: unless-stopped` en [`compose.yaml`](compose.yaml) para permitir un cierre limpio sin procesos huérfanos.

## Persistencia (Espacio de Datos)

[`compose.yaml`](compose.yaml) monta el volumen nombrado `openbot-data` en `/data`, que actúa como el **Espacio de Datos** indivisible de la **Instancia de Servidor**. Allí se almacenan:

- Bases de datos y estado interno de la instancia.
- Sesiones cifradas vinculadas tras la **Reclamación**.
- Espacios de trabajo de los agentes.
- Herramientas instaladas por el usuario bajo `/data/.local/bin` (incluido automáticamente en `PATH`).

Para detener el contenedor conservando intacto el **Espacio de Datos**:

```bash
docker compose down
```

> **Advertencia**: ejecutar `docker compose down -v` elimina el volumen `openbot-data` y destruye de forma permanente todo el estado persistente de la **Instancia de Servidor**.

### Volumen opcional para `api-anything`

De forma opcional, puedes montar el directorio de configuración de `api-anything` del host en `/data/.api-anything` en modo lectura y escritura (`rw`) para compartir sitios aprendidos, entradas del catálogo y sesiones autenticadas (configuradas desde el host, por ejemplo, mediante `api-anything login <sitio>`). Así, los agentes dentro de la **Instancia de Servidor** pueden leer sesiones, guardar entradas del catálogo y aprender o reparar operaciones. El binario `api-anything` detecta `/data/.api-anything` automáticamente como `~/.api-anything` porque el usuario `openbot` del contenedor (`UID 1000`, `GID 1000`) tiene `HOME=/data`.

1. **Crea primero el directorio en el host** antes de ejecutar `docker compose up -d`:

   ```bash
   mkdir -p ~/.api-anything
   ```

   En [`compose.yaml`](compose.yaml), el montaje usa `type: bind` con `create_host_path: false` para que Docker falle de forma limpia si la ruta no existe, evitando que cree automáticamente un directorio propiedad de `root:root`.

2. **Verifica los permisos del directorio en el host**: asegúrate de que sea legible y escribible por `UID 1000` / `GID 1000` (el usuario `openbot` dentro del contenedor).

3. **Configura la ruta en `.env` (opcional)**: si usas una ubicación distinta a `${HOME}/.api-anything`, define `API_ANYTHING_HOST_DIR` en `.env` con una **ruta absoluta** (no uses `~` en `.env` ni definas `API_ANYTHING_HOME`).

4. **Habilita el montaje y verifica**: descomenta el bind mount correspondiente en [`compose.yaml`](compose.yaml) y ejecuta:

   ```bash
   docker compose config
   docker compose up -d
   docker compose exec openbot ls -la /data/.api-anything
   ```

> **Notas de seguridad y ciclo de vida**:
> - El montaje en modo `rw` expone las sesiones autenticadas y cookies del directorio compartido a los agentes dentro de la **Instancia de Servidor**; comparte únicamente las sesiones destinadas a los agentes.
> - Este bind mount externo del host es independiente del volumen nombrado `openbot-data` (**Espacio de Datos**), por lo que `docker compose down -v` no elimina los archivos almacenados en el host.

## Actualización de versión de OpenBot

Cuando exista una nueva versión publicada de la **Imagen de Servidor** en el registro:

1. Confirma la nueva etiqueta disponible en `ghcr.io/lopez19/openbot-server`.
2. Actualiza `OPENBOT_VERSION` en tu archivo `.env` (o actualiza el repositorio con `git pull` si utilizas el valor por defecto definido en [`compose.yaml`](compose.yaml)).
3. Descarga la nueva imagen y recrea la **Instancia de Servidor** conservando el volumen `openbot-data`:

   ```bash
   docker compose pull
   docker compose up -d
   ```

4. Verifica que la instancia haya iniciado correctamente:

   ```bash
   docker compose ps
   docker compose exec openbot openbot status
   ```

## Estructura del repositorio

| Archivo | Propósito |
| :--- | :--- |
| [`compose.yaml`](compose.yaml) | Despliegue de la **Instancia de Servidor** usando la imagen publicada en GHCR, aislamiento y volumen persistente. |
| [`seccomp.json`](seccomp.json) | Perfil `seccomp` que habilita los namespaces requeridos por el sandbox de Electron/Chromium. |
| [`.env.example`](.env.example) | Plantilla de variables de entorno para personalizar el despliegue. |
| [`.gitignore`](.gitignore) | Exclusiones locales de Git (incluye `.env`). |

## Licencia

La **Imagen de Servidor** empaqueta los binarios oficiales de [`nightly-labs/openbot`](https://github.com/nightly-labs/openbot), distribuidos bajo la licencia [`PolyForm-Noncommercial-1.0.0`](https://polyformproject.org/licenses/noncommercial/1.0.0/).
