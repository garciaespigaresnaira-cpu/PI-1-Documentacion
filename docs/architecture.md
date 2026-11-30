
# Arquitectura del sistema PoliByte4U

## 1. Introducción

PoliByte4U es una infraestructura informática en la nube
orientada a la administración de sistemas, virtualización
mediante contenedores, monitorización, gestión de incidencias
y documentación técnica.

La infraestructura utiliza un servidor VPS denominado sauron,
sobre el cual se ejecutan servicios nativos y dockerizados.

## 2. Características del servidor

| Característica | Valor |
|---|---|
| Hostname | sauron |
| Sistema operativo | Debian 13 Trixie |
| Kernel | 6.12.100+deb13-cloud-amd64 |
| Arquitectura | x86-64 |
| Virtualización | KVM |
| CPU | 2 vCPU |
| RAM | 3,7 GiB |
| Almacenamiento | 40 GB |
| Docker | 29.10.0 |
| Docker Compose | v5.8.0 |

Inventario realizado el 30/11/2026.

## 3. Diagrama general de arquitectura

El siguiente diagrama representa la organización de los
servicios y sus principales conexiones de red.

```mermaid
flowchart TD
    U[Usuarios] -->|HTTP / HTTPS| NPM
    ADM[Administrador] -->|SSH TCP 22| VPS

    subgraph VPS["Sauron - Debian 13"]
        subgraph PROXY["Red Docker proxy"]
            NPM[Nginx Proxy Manager]
            PORT[Portainer]
            KUMA[Uptime Kuma P12]
            OST[osTicket]

            NPM -.->|Proxy previsto o configurado| PORT
            NPM -.-> KUMA
            NPM -.-> OST
        end

        subgraph OSTNET["Red interna osTicket"]
            OST --> MDB[MariaDB 10.11]
        end

        subgraph NCNET["Red Nextcloud"]
            NC[Nextcloud Apache]
            NC --> PGNC[PostgreSQL 16]
        end

        subgraph DBNET["Red dbmisterio"]
            PGM[PostgreSQL Misterio]
            PGC[PostgreSQL Cripta]
        end

        subgraph LAMP["Red p12-lamp-red"]
            WEB[LAMP Web]
            WEB --> DBL[MariaDB 10.11]
        end

        APACHE[Apache nativo 8888 y 8889]

        subgraph FUTURO["Ampliacion PI-1 prevista"]
            BS[BookStack]
            WIKI[Wiki.js]
        end
    end

    subgraph DOCS["Documentacion externa"]
        GH[GitHub] <-->|Git Sync| GB[GitBook]
    end

    ADM --> GH
    U --> GB
```

Las conexiones de las aplicaciones con sus bases de datos
representan la arquitectura prevista según sus redes y
funciones. Las reglas concretas del proxy inverso se
comprobarán mediante su panel de administración.

BookStack y Wiki.js corresponden a una ampliación prevista
durante la práctica PI-1.

## 4. Inventario de contenedores

| Contenedor | Imagen | Estado |
|---|---|---|
| portainer | portainer/portainer-ce:lts | Activo |
| p12-lamp-web | ngaresp/p12-lamp:v1 | Activo |
| p12-lamp-db | mariadb:10.11 | Activo |
| p12-debian-php | ngaresp/debian-php:v1 | Activo |
| p12-web-compose | ngaresp/p12-web:v1 | Activo |
| p12-web-propia | ngaresp/p12-web:v1 | Activo |
| p12-volumen | nginx:alpine | Activo |
| p12-bind | nginx:alpine | Activo |
| osticket | restovuds/osticket:1.18.4-php8.4.27 | Activo |
| osticket-antiguo | osticket/osticket:latest | Detenido |
| osticket-db | mariadb:10.11 | Activo |
| ukuma-p12 | louislam/uptime-kuma:2 | Activo |
| npm | jc21/nginx-proxy-manager:latest | Activo |
| postgres-misterio | postgres:16 | Activo |
| postgres-cripta | postgres:16 | Activo |
| uptime-kuma | louislam/uptime-kuma:1 | Detenido |
| nextcloud-postgresql-nextcloud-1 | nextcloud:apache | Activo |
| nextcloud-postgresql-db-1 | postgres:16 | Activo |

En el momento de realizar el inventario existen 18
contenedores, de los cuales 16 están en ejecución y
2 permanecen detenidos.

## 5. Arquitectura de red

Docker permite crear redes virtuales independientes
para organizar y aislar los diferentes servicios.

| Red Docker | Función |
|---|---|
| proxy | Comunicación entre NPM, Portainer, osTicket y Uptime Kuma P12 |
| dbmisterio_default | Bases de datos Misterio y Cripta |
| ejer6_default | Contenedores de prácticas de volúmenes y bind mounts |
| nextcloud-postgresql_nextcloud_net | Nextcloud y PostgreSQL |
| osticket_osticket_internal | Comunicación de osTicket con MariaDB |
| p12-lamp-red | Aplicación LAMP y MariaDB |
| p12_red_web | Aplicación web desplegada con Compose |
| uptime-kuma_monitoring_net | Red del contenedor antiguo de monitorización |
| bridge | Red predeterminada de Docker |
| host | Red del anfitrión |
| none | Red sin conectividad externa |

### 5.1. Red del proxy inverso

```mermaid
flowchart LR
    INTERNET[Internet] -->|TCP 80 y 443| NPM

    subgraph PROXY["Red Docker proxy"]
        NPM[Nginx Proxy Manager]
        PORT[Portainer]
        OST[osTicket]
        KUMA[Uptime Kuma P12]
        NPM --- PORT
        NPM --- OST
        NPM --- KUMA
    end

    subgraph INTERNAL["Red interna osTicket"]
        OST --- DB[MariaDB]
    end
```

La red proxy permite que los contenedores conectados a
ella puedan comunicarse sin necesidad de publicar
individualmente todos sus puertos en Internet.

Las conexiones del diagrama representan la pertenencia
a las redes Docker, no una comprobación de las reglas
HTTP configuradas en Nginx Proxy Manager.

## 6. Puertos y comunicaciones

### 6.1. Puertos en escucha en todas las interfaces

| Puerto | Protocolo | Servicio |
|---|---|---|
| 22 | TCP | SSH |
| 80 | TCP | HTTP - Nginx Proxy Manager |
| 443 | TCP | HTTPS - Nginx Proxy Manager |
| 5355 | TCP/UDP | Resolución local LLMNR |

La accesibilidad real desde Internet depende también
de las reglas del firewall y del proveedor del VPS.

Se deberá revisar si es necesario mantener LLMNR
habilitado en un servidor de producción.

### 6.2. Puertos locales

Los siguientes puertos están asociados a la dirección
de loopback 127.0.0.1.

| Puerto local | Servicio |
|---|---|
| 81 | Administración de Nginx Proxy Manager |
| 5432 | PostgreSQL Cripta |
| 5433 | PostgreSQL Misterio |
| 8061 | Contenedor p12-volumen |
| 8062 | Contenedor p12-bind |
| 8078 | Contenedor p12-web-propia |
| 8079 | Contenedor p12-web-compose |
| 8081 | Nextcloud |
| 8085 | Debian PHP |
| 8086 | Aplicación LAMP |
| 8888 | Apache nativo |
| 8889 | Apache nativo |

Apache también escucha en una dirección privada
del anfitrión en los puertos 8888 y 8889.

### 6.3. Puertos internos de contenedores

| Servicio | Puerto interno |
|---|---|
| Portainer | 8000, 9000 y 9443 |
| Uptime Kuma P12 | 3001 |
| osTicket | 80 y 9000 |
| MariaDB | 3306 |
| PostgreSQL | 5432 |

Estos puertos no aparecen publicados directamente
en todas las interfaces del servidor.

## 7. Organización de los stacks

Los archivos de despliegue se encuentran organizados
en el directorio ~/stacks.

```text
~/stacks/
├── dbmisterio/
│   └── compose.yaml
├── nextcloud-postgresql/
│   └── compose.yaml
├── npm/
│   └── compose.yaml
├── osTicket/
│   └── compose.yaml
├── portainer/
│   └── compose.yaml
├── uptime-kuma/
│   └── compose.yaml
└── webdav/
    ├── ejer6/
    │   └── compose.yaml
    ├── ejer8/
    │   └── lamp/
    │       └── compose.yaml
    └── ejer10/
        └── compose.yaml
```

Esta estructura facilita la administración independiente
de los servicios y la automatización de los despliegues.

## 8. Arquitectura de documentación

```mermaid
flowchart LR
    ADMIN[Administrador] --> GH[GitHub]
    GH <-->|Git Sync| GB[GitBook]
    GH --> MD[Archivos Markdown]
    MD --> MER[Diagramas Mermaid]
    GB --> USER[Usuarios y profesora]

    ADMIN -.-> BS[BookStack previsto]
    ADMIN -.-> WK[Wiki.js previsto]
```

GitHub almacena la documentación técnica y su historial
de versiones. GitBook permite publicar el contenido
para facilitar su consulta desde un navegador.

BookStack y Wiki.js se incorporarán como herramientas
de gestión del conocimiento y registro de incidencias.

## 9. Seguridad

La infraestructura incorpora o contempla las siguientes
medidas de seguridad:

- Administración remota mediante SSH.
- Separación de servicios mediante redes Docker.
- Publicación de servicios web mediante proxy inverso.
- Comunicaciones HTTPS mediante certificados digitales.
- Restricción de puertos mediante la dirección de loopback.
- Bases de datos sin publicación directa en Internet.
- Control de acceso a las aplicaciones.
- Protección de contraseñas y claves privadas.
- Control de versiones de la documentación.

No se almacenarán credenciales, claves privadas ni
archivos .env con secretos en el repositorio público.

La configuración de firewall, certificados y copias
de seguridad se verificará en los apartados posteriores.

## 10. Comandos de comprobación

### Información del servidor

```bash
hostnamectl
nproc
free -h
df -h /
```

### Versiones de Docker

```bash
docker --version
docker compose version
```

### Inventario de contenedores

```bash
docker ps -a
```

### Redes Docker

```bash
docker network ls
docker ps -a --format "table {{.Names}}\t{{.Networks}}"
```

### Puertos en escucha

```bash
sudo ss -tulnp
```

### Servicios web nativos

```bash
systemctl is-active apache2
systemctl is-active nginx
```

### Archivos de despliegue

```bash
ls -la ~/stacks

find ~/stacks -type f \( \
-name "compose.yaml" -o \
-name "compose.yml" -o \
-name "docker-compose.yml" -o \
-name "docker-compose.yaml" \)
```

## 11. Recursos y ampliaciones

Durante el inventario se han obtenido los siguientes
resultados:

- RAM utilizada: 1,7 GiB.
- RAM disponible: 2 GiB.
- Espacio disponible en disco: 24 GB.
- Ocupación del disco: 39 %.
- Memoria swap: no configurada.

Antes de incorporar BookStack y Wiki.js se deberá
comprobar el consumo de recursos y valorar la necesidad
de configurar memoria swap.

## 12. Conclusión

La infraestructura PoliByte4U integra diferentes
tecnologías de administración de sistemas utilizadas
durante el ciclo de ASIR.

El uso de Docker, redes virtuales, proxy inverso y
archivos de configuración independientes facilita
la organización y el mantenimiento de los servicios.

La documentación mediante Markdown y Mermaid permite
representar la arquitectura de forma clara, mantener
un historial de cambios y facilitar la incorporación
de nuevos administradores al proyecto.

---

[Volver al índice](README.md)
