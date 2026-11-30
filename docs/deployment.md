
# Guía de despliegue de PoliByte4U

## 1. Introducción

Este documento describe el procedimiento de instalación,
configuración y despliegue de la infraestructura PoliByte4U.

El objetivo es facilitar la reproducción del entorno por
parte de otro administrador de sistemas, utilizando Docker
Compose y archivos de configuración versionados.

La guía se basa en la infraestructura existente en sauron,
inventariada el 30 de noviembre de 2026.

Los procedimientos de reconstrucción completa deberán
validarse en un entorno de pruebas antes de aplicarlos
sobre un servidor en producción.

## 2. Requisitos previos

- Servidor VPS con Debian 13.
- Arquitectura x86-64.
- Usuario con permisos sudo.
- Acceso remoto mediante SSH.
- Conexión a Internet.
- Docker Engine.
- Docker Compose.
- Nombre de dominio y acceso a su configuración DNS.
- Recursos suficientes de CPU, RAM y almacenamiento.

El servidor utilizado dispone de:

- 2 vCPU.
- 3,7 GiB de memoria RAM.
- 40 GB de almacenamiento.
- Docker 29.10.0.
- Docker Compose v5.8.0.

## 3. Preparación del sistema

Estos comandos están destinados a un servidor nuevo.
No es necesario reinstalar Docker en sauron.

### 3.1. Actualización del sistema

```bash
sudo apt update
sudo apt upgrade -y
```

### 3.2. Instalación de dependencias

```bash
sudo apt install -y ca-certificates curl git
```

### 3.3. Configuración del repositorio oficial de Docker

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL \
https://download.docker.com/linux/debian/gpg \
-o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list
```

### 3.4. Instalación de Docker y Docker Compose

```bash
sudo apt update

sudo apt install -y docker-ce docker-ce-cli \
containerd.io docker-buildx-plugin docker-compose-plugin
```

```bash
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

Cerrar la sesión SSH y volver a iniciarla.

La pertenencia al grupo docker concede privilegios
equivalentes a root sobre el servidor. Solo debe
asignarse a administradores autorizados.

### 3.5. Comprobación

```bash
docker --version
docker compose version
docker run --rm hello-world
```

## 4. Organización de los directorios

```bash
mkdir -p ~/stacks/{npm,portainer,uptime-kuma,osTicket,dbmisterio,nextcloud-postgresql}

mkdir -p ~/stacks/webdav/ejer8/lamp
```

Cada servicio dispone de su propio directorio y
archivo compose.yaml.

Los archivos .env se almacenan localmente y no
deben publicarse en GitHub.

## 5. Creación de la red del proxy inverso

```bash
docker network inspect proxy >/dev/null 2>&1 || \
docker network create proxy
```

Comprobación:

```bash
docker network ls
```

Esta red permite conectar Nginx Proxy Manager con
los contenedores que necesitan acceso mediante
un proxy inverso.

## 6. Despliegue de Nginx Proxy Manager

### 6.1. Finalidad

Nginx Proxy Manager permite gestionar proxies inversos,
dominios y certificados SSL/TLS mediante una interfaz
gráfica.

### 6.2. Archivo de configuración

Ubicación:

`~/stacks/npm/compose.yaml`

```yaml
services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: npm
    restart: unless-stopped

    ports:
      - "80:80"
      - "443:443"
      - "127.0.0.1:81:81"

    environment:
      TZ: Europe/Madrid

    volumes:
      - npm_data:/data
      - npm_letsencrypt:/etc/letsencrypt

    networks:
      - proxy

volumes:
  npm_data:
  npm_letsencrypt:

networks:
  proxy:
    external: true
```

### 6.3. Despliegue

```bash
cd ~/stacks/npm
docker compose config --quiet
docker compose up -d
docker compose ps
```

### 6.4. Acceso mediante túnel SSH

Desde el ordenador cliente:

```bash
ssh -N -L 8181:127.0.0.1:81 usuario@IP_DEL_VPS
```

Abrir en el navegador:

http://localhost:8181

El puerto de administración no está publicado
directamente en Internet.

## 7. Despliegue de Portainer

### 7.1. Finalidad

Portainer permite administrar contenedores, imágenes,
redes, volúmenes y stacks mediante una interfaz web.

### 7.2. Archivo Compose

Ubicación:

`~/stacks/portainer/compose.yaml`

```yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    container_name: portainer
    restart: unless-stopped

    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

    networks:
      - proxy

volumes:
  portainer_data:

networks:
  proxy:
    external: true
```

### 7.3. Despliegue

```bash
cd ~/stacks/portainer
docker compose config --quiet
docker compose up -d
docker compose ps
```

### 7.4. Configuración propuesta del proxy

En Nginx Proxy Manager:

| Campo | Valor |
|---|---|
| Domain Names | portainer.polibyte4u.es |
| Scheme | http |
| Forward Hostname | portainer |
| Forward Port | 9000 |
| Websockets Support | Activado |

Solicitar un certificado SSL y activar Force SSL.

El acceso mediante el socket Docker concede amplios
privilegios sobre el anfitrión. Portainer debe estar
protegido mediante autenticación y acceso restringido.

## 8. Despliegue de Uptime Kuma

### 8.1. Finalidad

Uptime Kuma permite monitorizar la disponibilidad
de servicios y detectar posibles interrupciones.

### 8.2. Archivo Compose

Ubicación:

`~/stacks/uptime-kuma/compose.yaml`

```yaml
name: ukuma-p12

services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: ukuma-p12
    restart: unless-stopped

    environment:
      TZ: Europe/Madrid

    expose:
      - "3001"

    volumes:
      - kuma_data:/app/data

    networks:
      - proxy

volumes:
  kuma_data:

networks:
  proxy:
    external: true
```

### 8.3. Despliegue

```bash
cd ~/stacks/uptime-kuma
docker compose config --quiet
docker compose up -d
docker compose ps
```

### 8.4. Configuración del proxy inverso

Crear un Proxy Host en Nginx Proxy Manager:

- Dominio: subdominio DNS asignado a Uptime Kuma.
- Scheme: http.
- Forward Hostname: ukuma-p12.
- Forward Port: 3001.
- Websockets Support: activado.
- Certificado SSL y Force SSL.

El dominio exacto deberá comprobarse en la
configuración existente de Nginx Proxy Manager.

## 9. Despliegue de osTicket

### 9.1. Finalidad

osTicket permite gestionar incidencias, solicitudes
de soporte y tickets de usuarios.

Utiliza MariaDB como sistema gestor de bases de datos.

### 9.2. Variables de entorno

Crear el archivo:

`~/stacks/osTicket/.env`

Ejemplo de plantilla:

```dotenv
MYSQL_ROOT_PASSWORD=CAMBIAR_CLAVE_ROOT
MYSQL_DATABASE=osticket
MYSQL_USER=osticket
MYSQL_PASSWORD=CAMBIAR_CLAVE_BD

INSTALL_SECRET=CAMBIAR_SECRETO
INSTALL_EMAIL=correo@example.com

ADMIN_EMAIL=admin@example.com
ADMIN_USER=administrador
ADMIN_PASS=CAMBIAR_CLAVE_ADMIN
```

Los valores son ejemplos y deben sustituirse por
credenciales seguras antes del despliegue.

```bash
chmod 600 ~/stacks/osTicket/.env
```

### 9.3. Archivo Compose

Ubicación:

`~/stacks/osTicket/compose.yaml`

```yaml
services:
  osticket-app:
    image: restovuds/osticket:1.18.4-php8.4.27
    container_name: osticket
    restart: unless-stopped

    environment:
      TIMEZONE: Europe/Madrid
      DB_HOST: osticket-db
      DB_PORT: 3306
      DB_NAME: ${MYSQL_DATABASE}
      DB_USER: ${MYSQL_USER}
      DB_PASS: ${MYSQL_PASSWORD}

      INSTALL_SECRET: ${INSTALL_SECRET}
      INSTALL_URL: https://osticket.asircloud4asir.es/
      INSTALL_NAME: Helpdesk P12
      INSTALL_EMAIL: ${INSTALL_EMAIL}

      ADMIN_FIRSTNAME: Frodo
      ADMIN_LASTNAME: Bolson
      ADMIN_EMAIL: ${ADMIN_EMAIL}
      ADMIN_USER: ${ADMIN_USER}
      ADMIN_PASS: ${ADMIN_PASS}

    depends_on:
      osticket-db:
        condition: service_healthy

    expose:
      - "80"

    networks:
      - proxy
      - osticket_internal

  osticket-db:
    image: mariadb:10.11
    container_name: osticket-db
    restart: unless-stopped

    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}

    volumes:
      - mariadb_data:/var/lib/mysql

    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 10

    networks:
      - osticket_internal

volumes:
  mariadb_data:

networks:
  proxy:
    external: true

  osticket_internal:
    internal: true
```

### 9.4. Despliegue

```bash
cd ~/stacks/osTicket
docker compose config --quiet
docker compose up -d
docker compose ps
```

### 9.5. Proxy inverso

- Dominio: osticket.asircloud4asir.es.
- Scheme: http.
- Forward Hostname: osticket.
- Forward Port: 80.
- Certificado SSL y Force SSL.

La base de datos permanece conectada a una red interna
y no publica directamente el puerto 3306.

### 9.6. Persistencia

El Compose actual conserva la base de datos mediante
el volumen mariadb_data.

Se deberá revisar la persistencia de los archivos
de la aplicación y los adjuntos antes de considerar
completo el procedimiento de recuperación.

## 10. Despliegue de Nextcloud

### 10.1. Finalidad

Nextcloud proporciona almacenamiento y gestión
de archivos mediante una interfaz web.

Utiliza PostgreSQL 16 como base de datos.

### 10.2. Variables de entorno

Archivo:

`~/stacks/nextcloud-postgresql/.env`

```dotenv
POSTGRES_DB=nextcloud
POSTGRES_USER=nextcloud
POSTGRES_PASSWORD=CAMBIAR_CLAVE_BD

NEXTCLOUD_ADMIN_USER=administrador
NEXTCLOUD_ADMIN_PASSWORD=CAMBIAR_CLAVE_ADMIN
```

```bash
chmod 600 ~/stacks/nextcloud-postgresql/.env
```

### 10.3. Archivo Compose

```yaml
services:
  db:
    image: postgres:16
    restart: unless-stopped

    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}

    volumes:
      - postgres_data:/var/lib/postgresql/data

    networks:
      - nextcloud_net

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 10s
      timeout: 5s
      retries: 10

  nextcloud:
    image: nextcloud:apache
    restart: unless-stopped

    ports:
      - "127.0.0.1:8081:80"

    environment:
      POSTGRES_HOST: db
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      NEXTCLOUD_ADMIN_USER: ${NEXTCLOUD_ADMIN_USER}
      NEXTCLOUD_ADMIN_PASSWORD: ${NEXTCLOUD_ADMIN_PASSWORD}

    volumes:
      - nextcloud_data:/var/www/html

    depends_on:
      db:
        condition: service_healthy

    networks:
      - nextcloud_net

volumes:
  postgres_data:
  nextcloud_data:

networks:
  nextcloud_net:
    driver: bridge
```

### 10.4. Despliegue

```bash
cd ~/stacks/nextcloud-postgresql
docker compose config --quiet
docker compose up -d
docker compose ps
```

### 10.5. Acceso mediante túnel SSH

Desde el ordenador cliente:

```bash
ssh -N -L 8081:127.0.0.1:8081 usuario@IP_DEL_VPS
```

Abrir:

http://localhost:8081

Nextcloud no tiene publicado directamente su puerto
web en todas las interfaces del servidor.

## 11. Despliegue de PostgreSQL

### 11.1. Finalidad

PostgreSQL permite almacenar y gestionar bases de datos
relacionales utilizadas durante las prácticas de ASIR.

### 11.2. Variables de entorno

Archivo:

`~/stacks/dbmisterio/.env`

```dotenv
POSTGRES_DB=dbMisterio
POSTGRES_USER=usuario_bd
POSTGRES_PASSWORD=CAMBIAR_CLAVE_BD
```

```bash
chmod 600 ~/stacks/dbmisterio/.env
```

### 11.3. Archivo Compose

```yaml
services:
  postgres_misterio:
    image: postgres:16
    container_name: postgres-misterio
    restart: unless-stopped

    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}

    ports:
      - "127.0.0.1:5433:5432"

    volumes:
      - postgres_misterio_data:/var/lib/postgresql/data
      - ./initdb/dbMisterio.sql:/docker-entrypoint-initdb.d/01-dbMisterio.sql:ro

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_misterio_data:
```

### 11.4. Inicialización de la base de datos

```bash
mkdir -p ~/stacks/dbmisterio/initdb
```

Copiar el archivo SQL original de la práctica P11
a la siguiente ubicación:

`~/stacks/dbmisterio/initdb/dbMisterio.sql`

Comprobar que existe:

```bash
test -f ~/stacks/dbmisterio/initdb/dbMisterio.sql
```

El script SQL se ejecutará automáticamente durante
la primera inicialización de un volumen vacío.

### 11.5. Despliegue

```bash
cd ~/stacks/dbmisterio
docker compose config --quiet
docker compose up -d
docker compose ps
```

### 11.6. Acceso remoto seguro

Desde el ordenador cliente:

```bash
ssh -N -L 15433:127.0.0.1:5433 usuario@IP_DEL_VPS
```

En pgAdmin o DBeaver:

| Parámetro | Valor |
|---|---|
| Host | 127.0.0.1 |
| Puerto | 15433 |
| Base de datos | dbMisterio |
| Usuario | Usuario autorizado |
| Contraseña | Credencial correspondiente |

### 11.7. Incidencia pendiente

Existe un segundo contenedor llamado postgres-cripta,
que utiliza el puerto local 5432.

Sin embargo, este contenedor no aparece definido en
el archivo Compose actual de dbmisterio.

Será necesario recuperar su configuración original
para reproducir completamente este servicio.

No debe eliminarse el contenedor ni su volumen.

## 12. Despliegue de la aplicación LAMP

### 12.1. Finalidad

LAMP es una arquitectura formada por Linux, Apache,
MariaDB o MySQL y PHP.

En PoliByte4U se utiliza para desplegar aplicaciones
web dinámicas mediante contenedores.

### 12.2. Variables de entorno

Archivo:

`~/stacks/webdav/ejer8/lamp/.env`

```dotenv
DB_NAME=lamp
DB_USER=lamp
DB_PASS=CAMBIAR_CLAVE_BD
DB_ROOT_PASS=CAMBIAR_CLAVE_ROOT
```

### 12.3. Archivo Compose

```yaml
services:
  web:
    build: .
    image: ngaresp/p12-lamp:v1
    container_name: p12-lamp-web
    restart: unless-stopped

    ports:
      - "127.0.0.1:8086:80"

    environment:
      DB_HOST: db
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASS: ${DB_PASS}

    depends_on:
      db:
        condition: service_healthy

    networks:
      - lamp

  db:
    image: mariadb:10.11
    container_name: p12-lamp-db
    restart: unless-stopped

    environment:
      MARIADB_DATABASE: ${DB_NAME}
      MARIADB_USER: ${DB_USER}
      MARIADB_PASSWORD: ${DB_PASS}
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASS}

    volumes:
      - lamp_datos:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro

    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 5s
      retries: 20

    networks:
      - lamp

volumes:
  lamp_datos:
    name: lamp_datos

networks:
  lamp:
    name: p12-lamp-red
    driver: bridge
```

### 12.4. Archivos necesarios

Para reconstruir la aplicación se necesitan:

- compose.yaml.
- Dockerfile.
- Código fuente de la aplicación PHP.
- init.sql.
- Archivo .env local.

Estos archivos proceden de la práctica P12.

La imagen publicada en Docker Hub es:

https://hub.docker.com/r/ngaresp/p12-lamp

### 12.5. Despliegue

Una vez recuperados todos los archivos necesarios:

```bash
cd ~/stacks/webdav/ejer8/lamp
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

### 12.6. Comprobación local

```bash
curl -I http://127.0.0.1:8086
```

## 13. Configuración de Apache nativo

Apache se encuentra instalado directamente en Debian.

En el servidor actual existen dos VirtualHosts:

| Puerto | Archivo de configuración |
|---|---|
| 8888 | polibyte4u-apache.conf |
| 8889 | webdav-polibyte4u.conf |

Ambos escuchan en loopback y en la dirección
privada 172.21.0.1 del servidor.

### 13.1. Instalación en un servidor nuevo

```bash
sudo apt install -y apache2
```

Antes de iniciar Apache junto a Nginx Proxy Manager,
se debe modificar su configuración de escucha para
evitar conflictos con los puertos 80 y 443.

### 13.2. Comprobación de VirtualHosts

```bash
sudo apache2ctl -S
```

### 13.3. Validación de configuración

```bash
sudo apache2ctl configtest
```

### 13.4. Recarga de configuración

```bash
sudo systemctl reload apache2
```

### 13.5. Comprobación del servicio

```bash
systemctl is-active apache2
curl -I http://127.0.0.1:8888
curl -I http://127.0.0.1:8889
```

La reproducción completa requiere recuperar los
VirtualHosts originales, el contenido web y los
archivos de configuración de autenticación y WebDAV.

## 14. Configuración DNS y HTTPS

Para publicar un servicio web:

1. Crear un registro DNS de tipo A.
2. Asociar el dominio o subdominio a la IP del VPS.
3. Crear un Proxy Host en Nginx Proxy Manager.
4. Configurar el destino y puerto interno.
5. Solicitar un certificado Let's Encrypt.
6. Activar Force SSL.
7. Comprobar el acceso HTTPS.

Ejemplo de comprobación:

```bash
curl -I http://portainer.polibyte4u.es
curl -I https://portainer.polibyte4u.es
```

La primera petición debería redirigir a HTTPS si
Force SSL está correctamente configurado.

## 15. Volúmenes persistentes

Los volúmenes Docker permiten conservar los datos
aunque se recree un contenedor.

| Volumen | Finalidad |
|---|---|
| npm_npm_data | Configuración de NPM |
| npm_npm_letsencrypt | Certificados SSL |
| portainer_portainer_data | Configuración de Portainer |
| ukuma-p12_kuma_data | Monitores de Uptime Kuma |
| osticket_mariadb_data | Base de datos osTicket |
| nextcloud-postgresql_nextcloud_data | Archivos Nextcloud |
| nextcloud-postgresql_postgres_data | Base de datos Nextcloud |
| dbmisterio_postgres_misterio_data | Base de datos Misterio |
| dbmisterio_cripta_datos | Base de datos Cripta |
| lamp_datos | Base de datos LAMP |

Comprobación:

```bash
docker volume ls
```

Los volúmenes proporcionan persistencia, pero no
sustituyen a las copias de seguridad.

No utilizar docker compose down -v sobre servicios
con información que deba conservarse.

## 16. Flujo de despliegue

```mermaid
flowchart TD
    A[Preparar servidor Debian] --> B[Instalar Docker]
    B --> C[Crear red proxy]
    C --> D[Preparar archivos Compose]
    D --> E[Configurar variables de entorno]
    E --> F[Validar configuracion]
    F --> G[Desplegar contenedores]
    G --> H[Comprobar estado y logs]
    H --> I[Configurar DNS y proxy]
    I --> J[Configurar HTTPS]
    J --> K[Verificar funcionamiento]
    K --> L[Documentar en GitHub]
```

## 17. Comandos de administración

### Listar contenedores

```bash
docker ps -a
```

### Listar proyectos Compose

```bash
docker compose ls -a
```

### Consultar logs de un servicio

```bash
docker logs --tail 100 portainer
```

### Consultar consumo de recursos

```bash
docker stats --no-stream
free -h
df -h /
```

### Reiniciar un contenedor

```bash
docker restart portainer
```

### Validar un archivo Compose

```bash
docker compose config --quiet
```

### Consultar redes y volúmenes

```bash
docker network ls
docker volume ls
```

Los reinicios y despliegues deben realizarse durante
una ventana de mantenimiento cuando puedan afectar
a los usuarios.

## 18. Protección de credenciales

Crear un archivo .gitignore en el repositorio de
configuraciones:

```gitignore
.env
.env.*
!.env.example
*.key
*.pem
*.p12
*.bak
secrets/
backups/
```

Se podrán publicar archivos .env.example que
contengan únicamente valores ficticios.

No deben publicarse:

- Contraseñas.
- Claves privadas SSH.
- Tokens de acceso.
- Secretos de instalación.
- Certificados que incluyan claves privadas.
- Copias de seguridad con información confidencial.

## 19. Incidencias y limitaciones identificadas

Durante el inventario se han identificado:

- Rutas antiguas de proyectos Compose que hacen
  referencia al directorio p12_SRI-SAD.
- Contenedores antiguos de osTicket y Uptime Kuma.
- Configuración de postgres-cripta ausente del
  archivo Compose actual.
- Dependencias locales de la aplicación LAMP
  pendientes de incorporar a la documentación.
- Configuraciones completas de Apache pendientes
  de recopilar.
- Persistencia de archivos de osTicket pendiente
  de verificar.
- Ausencia de memoria swap.
- Imágenes con etiquetas variables que dificultan
  reproducir exactamente la misma versión.

Estas incidencias se registrarán posteriormente
en la base de conocimiento del proyecto.

## 20. Ampliaciones previstas

Durante la práctica PI-1 se incorporarán:

- BookStack.
- Wiki.js.
- Registro de decisiones técnicas.
- Histórico de incidencias.
- Manuales de administración.
- Procedimientos de mantenimiento y recuperación.

## 21. Referencias técnicas

- Docker: https://docs.docker.com/
- Docker Compose: https://docs.docker.com/compose/
- Nginx Proxy Manager: https://nginxproxymanager.com/
- Portainer: https://docs.portainer.io/
- Uptime Kuma: https://github.com/louislam/uptime-kuma
- Nextcloud: https://docs.nextcloud.com/
- PostgreSQL: https://www.postgresql.org/docs/
- Apache: https://httpd.apache.org/docs/
- osTicket: https://docs.osticket.com/
- Let's Encrypt: https://letsencrypt.org/

## 22. Conclusión

Docker Compose facilita la automatización y
reproducción de los despliegues mediante archivos
de configuración declarativos.

La separación de redes, el almacenamiento persistente
y el uso de un proxy inverso permiten organizar la
infraestructura y reducir la exposición innecesaria
de servicios.

La documentación de los procedimientos facilita
el mantenimiento, la resolución de incidencias y
la incorporación de nuevos administradores.

---

[Volver al índice](README.md)
