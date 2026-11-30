
# Manual de usuario y administración de PoliByte4U

## 1. Introducción

Este manual tiene como finalidad facilitar el uso,
la administración y el mantenimiento de los servicios
informáticos que forman parte de PoliByte4U.

Está dirigido a estudiantes de ASIR, administradores
de sistemas y usuarios autorizados de la infraestructura.

## 2. Acceso a los servicios

| Servicio | Dirección o método de acceso |
|---|---|
| Página web | https://polibyte4u.es |
| Portainer | https://portainer.polibyte4u.es |
| osTicket | https://osticket.asircloud4asir.es |
| GitBook | https://polibyte4u.gitbook.io/polibyte4u-docs |
| GitHub | https://github.com/garciaespigaresnaira-cpu/PI-1-Documentacion |
| Docker Hub | https://hub.docker.com/u/ngaresp |
| Nginx Proxy Manager | Túnel SSH, puerto 81 |
| Nextcloud | Túnel SSH, puerto 8081 |
| PostgreSQL Misterio | Túnel SSH, puerto 5433 |
| PostgreSQL Cripta | Túnel SSH, puerto 5432 |
| Uptime Kuma | Proxy inverso, dominio pendiente de verificar |
| LAMP | Túnel SSH, puerto 8086 |

## 3. Administración remota mediante SSH

SSH permite establecer una conexión cifrada con
el servidor sauron.

Desde PowerShell, MobaXterm o una terminal Linux:

```bash
ssh naira@IP_DEL_VPS
```

Para comprobar el servidor al que estamos conectados:

```bash
hostname
whoami
```

Para cerrar la conexión:

```bash
exit
```

## 4. Administración de contenedores Docker

### 4.1. Consultar contenedores activos

```bash
docker ps
```

### 4.2. Consultar todos los contenedores

```bash
docker ps -a
```

### 4.3. Iniciar un contenedor

```bash
docker start NOMBRE_CONTENEDOR
```

### 4.4. Detener un contenedor

```bash
docker stop NOMBRE_CONTENEDOR
```

### 4.5. Reiniciar un contenedor

```bash
docker restart NOMBRE_CONTENEDOR
```

### 4.6. Consultar registros

```bash
docker logs --tail 100 NOMBRE_CONTENEDOR
```

Para visualizar los registros en tiempo real:

```bash
docker logs -f NOMBRE_CONTENEDOR
```

### 4.7. Consultar recursos

```bash
docker stats --no-stream
```

### 4.8. Consultar redes y volúmenes

```bash
docker network ls
docker volume ls
```

## 5. Manual básico de Portainer

### 5.1. Acceso

https://portainer.polibyte4u.es

Introducir las credenciales del administrador autorizado.

### 5.2. Funciones principales

- Containers: administrar contenedores.
- Images: consultar imágenes Docker.
- Networks: administrar redes virtuales.
- Volumes: consultar almacenamiento persistente.
- Stacks: gestionar aplicaciones Docker Compose.

### 5.3. Consultar un contenedor

1. Seleccionar el entorno Docker.
2. Acceder a Containers.
3. Seleccionar el contenedor.
4. Consultar su estado, configuración y registros.

### 5.4. Reiniciar un contenedor

1. Acceder a Containers.
2. Seleccionar el contenedor correspondiente.
3. Pulsar Restart.
4. Comprobar que vuelve al estado Running.

### 5.5. Comprobación desde terminal

```bash
docker ps --filter name=portainer
docker logs --tail 50 portainer
```

## 6. Manual básico de Nginx Proxy Manager

### 6.1. Acceso mediante túnel SSH

Desde el ordenador cliente:

```bash
ssh -N -L 8181:127.0.0.1:81 naira@IP_DEL_VPS
```

Abrir en el navegador:

http://localhost:8181

Mantener abierta la conexión SSH mientras se utiliza
la interfaz de administración.

### 6.2. Crear un Proxy Host

1. Acceder a Hosts.
2. Seleccionar Proxy Hosts.
3. Pulsar Add Proxy Host.
4. Introducir el dominio.
5. Indicar el protocolo del servicio interno.
6. Introducir el nombre del contenedor o dirección.
7. Introducir el puerto correspondiente.
8. Guardar la configuración.

### 6.3. Configurar HTTPS

1. Editar el Proxy Host.
2. Acceder a la pestaña SSL.
3. Solicitar o seleccionar un certificado válido.
4. Activar Force SSL.
5. Guardar los cambios.

### 6.4. Comprobar la redirección

```bash
curl -I http://polibyte4u.es
curl -I https://polibyte4u.es
```

Una respuesta 301 o 308 con destino HTTPS indica
que existe una redirección permanente.

### 6.5. Consultar registros

```bash
docker logs --tail 100 npm
```

## 7. Manual básico de Uptime Kuma

### 7.1. Finalidad

Uptime Kuma permite monitorizar servicios y detectar
interrupciones de disponibilidad.

### 7.2. Crear un monitor

1. Acceder a Uptime Kuma.
2. Pulsar Add New Monitor.
3. Seleccionar HTTP(s).
4. Introducir un nombre descriptivo.
5. Introducir la URL del servicio.
6. Configurar el intervalo de comprobación.
7. Guardar el monitor.

### 7.3. Interpretar los estados

| Estado | Significado |
|---|---|
| UP | Servicio disponible |
| DOWN | Servicio no disponible |
| PENDING | Comprobación pendiente |
| MAINTENANCE | Servicio en mantenimiento |

### 7.4. Comprobar el contenedor

```bash
docker ps --filter name=ukuma-p12
docker logs --tail 50 ukuma-p12
```

### 7.5. Actuación ante una caída

Cuando se detecte una caída, se deberá comprobar
el servicio afectado, sus registros, la conectividad
y la configuración del proxy inverso.

No se deben provocar interrupciones en servicios
de producción sin autorización.

## 8. Manual básico de osTicket

### 8.1. Acceso

Portal de usuarios:

https://osticket.asircloud4asir.es/

Panel de agentes:

https://osticket.asircloud4asir.es/scp/

### 8.2. Crear una incidencia

1. Acceder al portal de usuarios.
2. Seleccionar la opción de abrir un ticket.
3. Introducir los datos solicitados.
4. Indicar el asunto de la incidencia.
5. Describir detalladamente el problema.
6. Adjuntar evidencias si es necesario.
7. Enviar el ticket.

### 8.3. Gestionar una incidencia

1. Acceder al panel de agentes.
2. Consultar los tickets abiertos.
3. Seleccionar la incidencia.
4. Analizar el problema.
5. Registrar las actuaciones realizadas.
6. Responder al usuario.
7. Cerrar el ticket cuando esté solucionado.

### 8.4. Comprobar los contenedores

```bash
docker ps --filter name=osticket
docker logs --tail 50 osticket
docker logs --tail 50 osticket-db
```

## 9. Manual básico de Nextcloud

### 9.1. Acceso mediante túnel SSH

```bash
ssh -N -L 8081:127.0.0.1:8081 naira@IP_DEL_VPS
```

Abrir:

http://localhost:8081

### 9.2. Funciones principales

- Subir archivos.
- Descargar documentos.
- Crear carpetas.
- Organizar información.
- Compartir archivos con usuarios autorizados.
- Gestionar permisos de acceso.

### 9.3. Comprobar el servicio

```bash
cd ~/stacks/nextcloud-postgresql
docker compose ps
docker compose logs --tail 50
```

## 10. Acceso a PostgreSQL

### 10.1. Base de datos Misterio

Abrir un túnel SSH desde el ordenador cliente:

```bash
ssh -N -L 15433:127.0.0.1:5433 naira@IP_DEL_VPS
```

Configurar pgAdmin o DBeaver:

| Parámetro | Valor |
|---|---|
| Host | 127.0.0.1 |
| Puerto | 15433 |
| Base de datos | dbMisterio |
| Usuario | Usuario autorizado |
| Contraseña | Credencial correspondiente |

### 10.2. PostgreSQL Cripta

```bash
ssh -N -L 15432:127.0.0.1:5432 naira@IP_DEL_VPS
```

Configurar el cliente PostgreSQL utilizando
127.0.0.1 y el puerto 15432.

El nombre exacto de la base de datos y las
credenciales deberán consultarse localmente.

### 10.3. Consultas básicas SQL

```sql
SELECT current_database();
SELECT current_user;
SELECT version();
```

### 10.4. Comprobar conexiones activas

```sql
SELECT datname, usename, application_name, state
FROM pg_stat_activity;
```

La información disponible dependerá de los permisos
del usuario conectado.

## 11. Administración de Apache

### 11.1. Consultar el estado

```bash
systemctl status apache2
```

### 11.2. Validar la configuración

```bash
sudo apache2ctl configtest
```

### 11.3. Consultar VirtualHosts

```bash
sudo apache2ctl -S
```

### 11.4. Recargar la configuración

```bash
sudo systemctl reload apache2
```

Reload permite aplicar cambios de configuración
sin realizar una parada completa del servicio.

### 11.5. Reiniciar Apache

```bash
sudo systemctl restart apache2
```

Restart detiene y vuelve a iniciar el servicio,
pudiendo provocar una interrupción temporal.

### 11.6. Consultar registros

```bash
sudo journalctl -u apache2 -n 50
sudo tail -n 50 /var/log/apache2/error.log
```

## 12. Acceso a la aplicación LAMP

Abrir un túnel SSH:

```bash
ssh -N -L 8086:127.0.0.1:8086 naira@IP_DEL_VPS
```

Acceder desde el navegador:

http://localhost:8086

Comprobar los contenedores:

```bash
docker ps --filter name=p12-lamp
```

## 13. Resumen de túneles SSH

| Servicio | Puerto cliente | Puerto servidor |
|---|---|---|
| Nginx Proxy Manager | 8181 | 81 |
| Nextcloud | 8081 | 8081 |
| PostgreSQL Misterio | 15433 | 5433 |
| PostgreSQL Cripta | 15432 | 5432 |
| LAMP | 8086 | 8086 |

### Funcionamiento de un túnel SSH

```mermaid
flowchart LR
    A[Ordenador cliente] --> B[Puerto local]
    B -->|Tunel SSH cifrado| C[Servidor Sauron]
    C --> D[Servicio en loopback]
```

Los túneles permiten acceder a servicios restringidos
a la interfaz local del servidor sin publicar
directamente sus puertos en Internet.

## 14. Resolución de incidencias

### 14.1. Procedimiento general

```mermaid
flowchart TD
    A[Detectar incidencia] --> B[Comprobar conectividad]
    B --> C[Consultar estado del servicio]
    C --> D[Revisar registros]
    D --> E[Identificar causa]
    E --> F[Aplicar solucion autorizada]
    F --> G{Funciona correctamente?}
    G -->|Si| H[Documentar solucion]
    G -->|No| D
    H --> I[Cerrar incidencia]
```

### 14.2. Errores habituales

| Error | Posible causa | Comprobación |
|---|---|---|
| Connection refused | Servicio detenido o puerto incorrecto | docker ps y ss |
| HTTP 502 | Destino del proxy no disponible | Estado del contenedor y NPM |
| HTTP 503 | Servicio temporalmente no disponible | Registros de la aplicación |
| HTTP 401 | Autenticación requerida | Credenciales autorizadas |
| HTTP 403 | Acceso no permitido | Permisos y reglas de acceso |
| Error SSL | Certificado o dominio incorrecto | Configuración SSL de NPM |
| Error PostgreSQL | Túnel, usuario o puerto incorrecto | SSH y configuración del cliente |
| Disco lleno | Consumo excesivo de almacenamiento | df -h |
| Memoria insuficiente | Exceso de servicios o procesos | free -h y docker stats |

### 14.3. Comandos de diagnóstico

```bash
hostnamectl
uptime
free -h
df -h
docker ps -a
docker stats --no-stream
sudo ss -tulnp
```

## 15. Gestión de la documentación

### 15.1. GitHub

GitHub permite almacenar los archivos Markdown
y consultar su historial de modificaciones.

Para modificar un documento:

1. Acceder al repositorio.
2. Seleccionar el archivo.
3. Pulsar el icono del lápiz.
4. Realizar los cambios.
5. Pulsar Commit changes.
6. Introducir un mensaje descriptivo.
7. Confirmar los cambios.

### 15.2. GitBook

GitBook permite publicar documentación técnica
en formato web.

La integración Git Sync sincroniza el contenido
configurado entre GitHub y GitBook.

La incorporación de la carpeta docs al contenido
publicado deberá configurarse y verificarse.

### 15.3. Markdown

Markdown permite redactar documentación mediante
una sintaxis sencilla que incluye:

- Encabezados.
- Tablas.
- Listas.
- Enlaces.
- Bloques de código.
- Imágenes.

### 15.4. Mermaid

Mermaid permite representar diagramas mediante código
integrado dentro de archivos Markdown.

Su utilización facilita el control de versiones
y la actualización de los diagramas técnicos.

## 16. Mantenimiento preventivo

| Tarea | Frecuencia recomendada |
|---|---|
| Comprobar disponibilidad | Diaria |
| Revisar Uptime Kuma | Diaria |
| Consultar espacio en disco | Semanal |
| Revisar consumo de memoria | Semanal |
| Revisar registros de errores | Semanal |
| Realizar copias de seguridad | Según criticidad |
| Verificar certificados SSL | Mensual |
| Revisar actualizaciones | Mensual |
| Actualizar documentación | Después de cada cambio |

Estas frecuencias son recomendaciones de mantenimiento,
no tareas automatizadas actualmente.

## 17. Buenas prácticas de seguridad

- Utilizar contraseñas robustas y diferentes.
- Utilizar claves SSH cuando sea posible.
- Mantener los sistemas actualizados.
- Utilizar HTTPS.
- Evitar publicar puertos innecesarios.
- Proteger los archivos .env.
- No compartir claves privadas.
- Realizar copias de seguridad.
- Verificar la recuperación de las copias.
- Registrar los cambios de configuración.
- Restringir los permisos de administración.
- No publicar credenciales en GitHub.

## 18. Ampliaciones previstas

El manual se ampliará con los siguientes servicios:

- BookStack.
- Wiki.js.
- Base de conocimiento.
- Registro de incidencias.
- Registro de decisiones técnicas ADR.

Estos apartados se incorporarán cuando se hayan
instalado y comprobado las herramientas.

## 19. Conclusión

Este manual centraliza los procedimientos de acceso,
administración, mantenimiento y resolución de
incidencias de la infraestructura PoliByte4U.

La documentación permite reducir el tiempo necesario
para resolver problemas, facilita la transferencia
de conocimientos y mejora la organización de los
servicios informáticos.

---

[Volver al índice](README.md)
