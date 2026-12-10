# P0.1 - P0.1 - Despliegue aplicación extagram (G01)

Repositorio del proyecto **P0.1** del módulo **0379 - Projecte intermodular d'administració de sistemes informàtics en xarxa** (**Institut Tecnològic de Barcelona**), realizado por el grupo **G01**.

## Integrantes del equipo
- **Cristian Ojeda**
- **Sorin Nicoara**
- **Eduardo Perales**

> **Responsabilidad compartida:** Cada miembro del equipo es responsable de la totalidad del contenido del proyecto (independientemente de qué parte haya desarrollado), de poder defenderlo ante el profesorado y de su custodia, manteniendo el acceso y el trabajo en equipo activos en todo momento.

## Objetivo del proyecto
Desplegar la aplicación web **extagram** (desarrollada en PHP con base de datos MySQL) para subir y publicar imágenes con alta disponibilidad y escalabilidad mediante una red interconectada y servicios segregados en contenedores:
- **S1 (`nginx:alpine`):** proxy inverso y balanceador de carga hacia `S2` y `S3` para `extagram.php`, además de enrutar las peticiones correspondientes al resto de servicios.
- **S2 y S3 (`php:fpm`):** ejecución dinámica de `extagram.php` con balanceo de carga.
- **S4 (`php:fpm`):** ejecución de `upload.php` y almacenamiento de imágenes en el directorio `/uploads`.
- **S5 (`nginx:alpine`):** servidor estático para las imágenes subidas.
- **S6 (`nginx:alpine`):** servidor estático para `style.css` y `preview.svg`.
- **S7 (`mysql`):** base de datos MySQL (`extagram_db`, tabla `posts`), preparada para replicar/respaldar el contenido de la carpeta de imágenes como `BLOB` si la carpeta no está disponible.

## Planificación y sprints
Sprints quincenales de **10 horas** de duración cada uno:
- **Sprint 1:** `15/12/25 - 19/01/26` (análisis del proyecto y necesidades, documentación inicial en GitHub y diseño mínimamente viable en una sola máquina con NGINX o Apache y carga de imágenes por carpeta o BBDD).
- **Sprint 2:** `19/1/26 - 27/1/26` (segregación con contenedores Docker en red puente, proxy inverso, balanceo entre `S2` y `S3`, segregación hacia `S4`/`S5`/`S6` y esquema de red en Packet Tracer o herramienta similar).
- **Sprint 3:** `2/2/26 - 10/2/26` (continuación y cierre de la segregación en Docker, esquema de red, pruebas de operativa de la web y caída de nodos redundantes).

## Herramientas de gestión y control de versiones
- **GitHub:** control de versiones, autenticación del servidor mediante clave pública/privada (SSH) y documentación del flujo con `git clone`, `git add`, `git commit -m`, `git push` y `git pull`.
- **ProofHub:** planificación, seguimiento de tareas y *backlog* del proyecto.
- **Actas de reuniones:** cada reunión de *Sprint Planning* y *Sprint Review* se documenta en Markdown en el repositorio e incluye una captura de pantalla de ProofHub en el momento del acta.

## Estructura del repositorio
- `README.md`: visión general del proyecto, equipo, sprints y estructura.
- `docs/Sprint1/`: análisis inicial, tecnologías y diseño mínimamente viable (MVP).
- `docs/Sprint2/`: segregación inicial con contenedores Docker y esquema de red.
- `docs/Sprint3/`: cierre de la segregación en Docker, pruebas de operativa y caída de nodos redundantes.
- `docs/actas/`: actas en Markdown de *Sprint Planning* y *Sprint Review* con capturas de ProofHub.
- `docs/img/`: capturas de pantalla de ProofHub, diagramas y evidencias de pruebas.
- `config/`: archivos de configuración, código base de `extagram`, esquema SQL y definiciones de contenedores.
