# 📁 Dufs [![GitHub](https://img.shields.io/badge/GitHub-dufs-blue?style=for-the-badge&logo=github)](https://github.com/sigoden/dufs) [![Docker](https://img.shields.io/badge/Docker-sigoden/dufs-blue?style=for-the-badge&logo=docker)](https://hub.docker.com/r/sigoden/dufs) [![License](https://img.shields.io/badge/License-MIT%2FApache--2.0-green?style=for-the-badge)](LICENSE)

## 📋 Descripción general

**Dufs** (*Distinctive Utility File Server*) es un servidor de archivos ligero escrito en Rust que combina simplicidad y potencia en un único binario sin dependencias externas. Permite servir archivos estáticos, subir y descargar recursos, realizar búsquedas, ofrecer acceso WebDAV y aplicar control de acceso basado en cuentas, todo desde un solo contenedor o ejecutable. Es ideal para homelabs, entornos de self-hosting y casos donde se necesita un reemplazo minimalista de soluciones más pesadas como Nextcloud o ownCloud.

## ✨ Características principales

- **Servicio de archivos estáticos**: sirve directorios y archivos con listado navegable, renderizado de `index.html`, soporte para SPA y descarga de carpetas como ZIP.
- **Subida y gestión de archivos**: subida por arrastrar y soltar, creación, edición, búsqueda, movimiento y eliminación de recursos. Soporta subidas y descargas reanudables (partial content).
- **Control de acceso granular**: reglas de autenticación con formato `usuario:contraseña@/ruta:rw|ro`, permisos evaluados en la ruta solicitada y canónica, y soporte para contraseñas hash SHA-512.
- **WebDAV nativo**: implementa métodos WebDAV (`PROPFIND`, `MKCOL`, `MOVE`, `COPY`, `DELETE`, `LOCK`, `UNLOCK`) para integración con clientes de escritorio y móviles.
- **HTTPS y CORS**: activa TLS mediante certificado y clave privada (`--tls-cert`/`--tls-key`) y habilita CORS global (`--enable-cors`).
- **API compatible con curl**: operaciones CRUD, búsqueda, hash SHA-256, health check y autenticación básica/digest mediante HTTP estándar.
- **Personalización de interfaz**: reemplaza la UI integrada con un directorio de assets propio usando placeholders `__INDEX_DATA__`, `__ASSETS_PREFIX__` y `__PATH_PREFIX__`.
- **Configuración flexible**: parámetros vía CLI, variables de entorno `DUFS_*` o archivo YAML (`--config`).

## 📋 Requisitos del sistema

- Linux, macOS o Windows (binarios nativos).
- Docker Engine (imagen multi-arquitectura `linux/amd64`, `linux/arm64`).
- Rust toolchain si se compila desde fuente (`cargo install dufs`).
- Puerto `5000` TCP libre por defecto (configurable con `-p`/`--port`).

## 🐳 Instalación

### Docker (recomendado)

Ejecuta el contenedor oficial montando el directorio a servir en `/data` y exponiendo el puerto `5000`. La opción `-A` habilita todas las operaciones (subida, borrado, búsqueda, etc.).

```bash
docker run -d --name dufs \
  -v $(pwd):/data \
  -p 5000:5000 \
  --restart unless-stopped \
  sigoden/dufs /data -A
```

### Docker con autenticación y HTTPS

Monta certificados y pasa reglas de auth mediante CLI.

```bash
docker run -d --name dufs \
  -v $(pwd):/data \
  -v /ruta/certs:/certs:ro \
  -p 5000:5000 \
  --restart unless-stopped \
  sigoden/dufs /data \
  --tls-cert /certs/cert.pem \
  --tls-key /certs/key.pem \
  -a admin:password@/:rw \
  -a @/public:ro
```

### Docker Compose

```yaml
services:
  dufs:
    image: sigoden/dufs:latest
    container_name: dufs
    restart: unless-stopped
    ports:
      - "5000:5000"
    volumes:
      - ./data:/data
    command: /data -A
```

### Cargo (desde fuente)

Requiere toolchain Rust instalado. Compila e instala el binario en `~/.cargo/bin`.

```bash
cargo install dufs
```

### Homebrew (macOS/Linux)

```bash
brew install dufs
```

### Binarios precompilados

Descarga el archivo correspondiente a tu arquitectura desde GitHub Releases, descomprime y coloca el binario `dufs` en tu `PATH`.

```bash
# Ejemplo Linux x86_64
wget https://github.com/sigoden/dufs/releases/latest/download/dufs-x86_64-unknown-linux-gnu.tar.gz
tar xzf dufs-x86_64-unknown-linux-gnu.tar.gz
sudo mv dufs /usr/local/bin/
```

## ⚙️ Configuración

1. **Control de acceso avanzado**: usa reglas `--auth`/`-a` con formato `usuario:pass@/ruta:rw,/otra:ro`. El símbolo `@` solo indica acceso anónimo. Los permisos globales (`--allow-upload`, `--allow-delete`, etc.) restringen lo que las reglas pueden conceder.
2. **Ocultar rutas en listados**: usa `--hidden` con patrones glob sobre nombres (no rutas completas) para ocultar dotfiles, extensiones o directorios concretos.
3. **Formato de logs personalizado**: define variables como `$remote_addr`, `$remote_user`, `$request`, `$status`, `$http_header` en formato JSON o texto. Una cadena vacía desactiva el log HTTP.
4. **Archivo de configuración YAML**: centraliza todos los parámetros en `config.yaml` y lanza `dufs --config config.yaml`.
5. **Personalización de la UI**: copia el directorio `assets` del repositorio, modifica `index.html`/`404.html` y sirve con `--assets ./mi-assets`.
6. **HTTPS y TLS**: activa TLS con `--tls-cert` y `--tls-key`, y combina con reglas de autenticación para acceso seguro.

## 🚀 Primeros pasos

1. Crea un directorio para los datos que deseas servir: `mkdir -p ./dufs-data`.
2. Ejecuta el contenedor Docker montando ese directorio:

   ```bash
   docker run -d --name dufs \
     -v ./dufs-data:/data \
     -p 5000:5000 \
     --restart unless-stopped \
     sigoden/dufs /data -A
   ```

3. Abre tu navegador en `http://localhost:5000` para acceder a la interfaz web.
4. Si configuraste autenticación, accede con las credenciales definidas en las reglas `-a`.
5. Prueba la API con `curl`:

   ```bash
   curl http://localhost:5000/__dufs__/health
   ```

## 💡 Casos de uso

- Compartir archivos en red local sin configurar Samba/NFS.
- Servidor WebDAV ligero para sincronización con clientes de escritorio y móvil.
- Distribución de artefactos de build con autenticación y hash SHA-256.
- Hosting de sitios estáticos o SPA con renderizado de `index.html`.
- Punto de descarga temporal con subida vía `curl` desde CI/CD.
- Sustituto minimalista de Nextcloud/ownCloud para casos simples.

## 🔒 Acceso remoto seguro (opcional)

Para exponer Dufs fuera de tu red local de forma segura se recomienda:

- Activar **TLS** con `--tls-cert` y `--tls-key` o usar un proxy inverso (Nginx Proxy Manager, Traefik, Caddy) que termine SSL.
- Configurar **autenticación básica/digest** mediante las reglas `-a` para restringir el acceso.
- Utilizar una **VPN privada** (WireGuard, Tailscale, ZeroTier) para acceder al servidor sin exponer puertos en Internet.
- Aplicar reglas de **firewall** que solo permitan el puerto `5000` desde IPs de confianza o mediante túnel cifrado.

## 🛠️ Gestión y mantenimiento

- **Health check**: el endpoint `/__dufs__/health` devuelve `200 OK` si el servidor responde. Útil para sondas de orquestadores.

  ```bash
  curl -f http://localhost:5000/__dufs__/health || echo down
  ```

- **Rotación de logs**: redirige `--log-file` a una ruta gestionada por `logrotate` o `systemd/journald`.

  ```bash
  dufs --log-file /var/log/dufs.log
  ```

- **Actualización de imagen Docker**: descarga la etiqueta `latest` o una versión fija y recrea el contenedor manteniendo los volúmenes.

  ```bash
  docker pull sigoden/dufs:latest
  docker stop dufs
  docker rm dufs
  docker run -d --name dufs -v ./dufs-data:/data -p 5000:5000 --restart unless-stopped sigoden/dufs /data -A
  ```

- **Backup de configuración y datos**: los datos servidos residen en el volumen montado (`/data`). Respalda aparte la configuración YAML y los certificados TLS.

  ```bash
  tar czf dufs-backup-$(date +%F).tar.gz /ruta/config.yaml /ruta/certs /ruta/data
  ```

## 📝 Licencia

Este proyecto se distribuye bajo una licencia dual **MIT / Apache-2.0**.

> 📖 **Más detalles**: [Dufs: Servidor de archivos ligero en Rust con WebDAV y control de acceso](https://genbyte.blogspot.com/2026/12/dufs-servidor-de-archivos-ligero-en.html)