# Sprint 1 - Análisis inicial y diseño mínimamente viable (MVP)

**Grupo:** G01 (Cristian Ojeda, Sorin Nicoara)  
**Periodo del Sprint 1:** `15/12/25 - 19/01/26` (10 horas de duración)

## 1. Análisis del proyecto

### Contexto y objetivo
El proyecto consiste en desplegar la aplicación web **extagram**, desarrollada en PHP y respaldada por una base de datos MySQL, para permitir subir y publicar imágenes con alta disponibilidad y escalabilidad. En este primer sprint se sientan las bases analizando el sistema, preparando el repositorio y levantando un primer prototipo funcional en una sola máquina antes de pasar a la segregación en contenedores Docker (`S1` a `S7`) en los sprints siguientes.

### Arquitectura objetivo (visión general del proyecto)
- **S1 (`nginx:alpine`):** proxy inverso y balanceador de carga para las peticiones a `extagram.php` entre `S2` y `S3`, además de enrutar el resto de peticiones.
- **S2 y S3 (`php:fpm`):** ejecución dinámica de `extagram.php` con balanceo de carga.
- **S4 (`php:fpm`):** ejecución de `upload.php` y guardado de las imágenes subidas en el directorio `/uploads`.
- **S5 (`nginx:alpine`):** servidor estático encargado de servir las imágenes subidas.
- **S6 (`nginx:alpine`):** servidor estático encargado de servir `style.css` y `preview.svg`.
- **S7 (`mysql`):** base de datos MySQL (`extagram_db`, tabla `posts`), preparada para replicar/respaldar los ficheros como `BLOB` si la carpeta de imágenes no está disponible.

### Detalles detectados en los anexos de extagram
- **Base de datos:** base de datos `extagram_db`, usuario `'extagram_admin'@'%'` (con contraseña de ejemplo `pass123` en el anexo) y tabla inicial `posts (post TEXT, photourl TEXT)`, ampliable en fases posteriores (por ejemplo con columnas para `BLOB`, nombre, extensión o tipo MIME).
- **Código fuente:** `extagram.php` muestra el formulario y el listado de publicaciones consultando `posts`; `upload.php` recibe el texto y el archivo (`photo`), genera un ID único (`uniqid()`), mueve el archivo a `uploads/` e inserta el registro en `posts`.
- **Referencias/dominios en el código base:** el código de ejemplo hace referencia a `db.extagram.itb`, `static.extagram.itb` y `storage.extagram.itb` (y `uploads/`), por lo que habrá que adaptar o resolver estos nombres/rutas según el entorno de pruebas y despliegue.

## 2. Necesidades y tecnologías a emplear

### Necesidades del Sprint 1
- Repositorio en GitHub configurado y accesible para todo el equipo, con validación por clave pública/privada (SSH) y documentación del flujo con `git clone`, `git add`, `git commit -m`, `git push` y `git pull`.
- Seguimiento de tareas en ProofHub y registro de actas de *Sprint Planning* y *Sprint Review* en Markdown con capturas de pantalla de ProofHub.
- Una máquina/entorno de pruebas en el que instalar y configurar el servidor web, PHP y base de datos para el MVP.

### Tecnologías previstas
- **Servidor web y aplicación:** NGINX o Apache (para el MVP inicial en una sola máquina) y `nginx:alpine` + `php:fpm` en la arquitectura segregada posterior.
- **Base de datos:** MySQL (`extagram_db`).
- **Contenedores y red (fases siguientes):** Docker y herramienta de diseño de red tipo Packet Tracer (o similar).
- **Gestión y control de versiones:** GitHub (SSH), ProofHub y documentación en Markdown.

## 3. Diseño mínimamente viable (MVP - Sprint 1)

### Alcance del MVP
El MVP consistirá en desplegar una versión funcional de **extagram** en **una sola máquina** utilizando un servidor web (NGINX o Apache) y PHP/base de datos para repasar la instalación y configuración de módulos y servicios.

### Método de carga de imágenes para el MVP
- **Método elegido inicialmente:** [Indicar si empezáis guardando en carpeta `uploads/` como en `upload.php` o guardando en base de datos, y por qué lo habéis elegido primero].
- **Comprobaciones básicas del MVP:**
  - Cargar la página principal de `extagram` y comprobar los estilos (`style.css`) y la imagen de previsualización (`preview.svg`).
  - Publicar un texto e imagen y verificar que se almacena correctamente y se muestra en el listado.

## 4. Tareas y reparto provisional (pendiente de confirmar en ProofHub)
- [ ] Revisar y ajustar el código base (`extagram.php`, `upload.php`, `style.css`, `preview.svg`) y el script SQL para el entorno del MVP.
- [ ] Instalar y configurar el servidor web y servicios necesarios en la máquina del MVP.
- [ ] Probar la subida y visualización de imágenes y documentar los resultados en este mismo Sprint.
- [ ] Configurar y documentar la validación por clave SSH con GitHub y los comandos Git utilizados.


### Cómo adaptarlo en un par de minutos

* **Rellenad el corchete del MVP:** decidid si en esta primera máquina vais a probar primero la subida a carpeta (`uploads/`) o a base de datos, y anotadlo ahí[cite: 6].
* **Revisad los dominios del código base:** en `extagram.php` y `upload.php` aparecen `db.extagram.itb`, `static.extagram.itb` y `storage.extagram.itb`; en una sola máquina (o al arrancar el MVP) tendréis que tener en cuenta cómo se resuelven (por ejemplo con `/etc/hosts` o ajustando temporalmente la ruta/host de pruebas) para que no falle la conexión a MySQL ni la carga de CSS/imágenes.

¿Queréis que vayamos afinando este borrador o que revisemos cómo resolver esos nombres/rutas del código (`db.extagram.itb`, `static.extagram.itb`, `storage.extagram.itb`) para vuestro MVP?
