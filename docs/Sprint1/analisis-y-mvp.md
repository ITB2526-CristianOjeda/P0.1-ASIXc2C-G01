# Sprint 1 - Análisis inicial y diseño mínimamente viable (MVP)

**Grupo:** G01 (Cristian Ojeda, Sorin Nicoara)  
**Periodo del Sprint 1:** `15/12/25 - 19/01/26` (10 horas de duración)

## 1. Análisis del proyecto

### Contexto y objetivo
El proyecto consiste en desplegar la aplicación web **extagram**, desarrollada en PHP y respaldada por una base de datos MySQL, para permitir subir y publicar imágenes con alta disponibilidad y escalabilidad. En este primer sprint se sientan las bases analizando el sistema, preparando el repositorio y levantando un primer prototipo funcional en una sola máquina antes de pasar a la segregación en contenedores Docker (`S1` a `S7`) en los sprints siguientes.

### Arquitectura objetivo (visión general del proyecto)
<img width="554" height="634" alt="image" src="https://github.com/user-attachments/assets/449a4613-9182-48b4-8586-ad2a9adfb28d" />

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
- Una máquina virtual de pruebas en la que instalar y configurar el servidor web, PHP-FPM y MySQL para validar el MVP.

### Tecnologías previstas
- **Entorno de pruebas (MVP):** máquina virtual **Ubuntu** en **ISARD**.
- **Servidor web y aplicación:** **NGINX** + **PHP-FPM** para el MVP inicial en una sola máquina, evolucionando a contenedores `nginx:alpine` y `php:fpm` en la arquitectura segregada posterior.
- **Base de datos:** **MySQL** (`extagram_db`).
- **Contenedores y red (fases siguientes):** Docker y herramienta de diseño de red tipo Packet Tracer (o similar).
- **Gestión y control de versiones:** GitHub (SSH), ProofHub y documentación en Markdown.

## 3. Diseño mínimamente viable (MVP - Sprint 1)

### Alcance y entorno del MVP
El MVP consistirá en desplegar una versión funcional de **extagram** en **una sola máquina virtual Ubuntu en ISARD**, utilizando **NGINX**, **PHP-FPM** y **MySQL**. Se ha elegido **NGINX** frente a Apache para repasar desde el primer sprint su configuración con PHP-FPM, ya que será el mismo servidor web empleado en los contenedores (`nginx:alpine`) en los sprints siguientes.

### Resolución de nombres y dominios
Para mantener el código base prácticamente intacto sin montar todavía un servidor DNS, se utilizará el archivo `/etc/hosts` de la máquina Ubuntu apuntando los dominios del proyecto a local (`127.0.0.1`):

```text
127.0.0.1 extagram.itb db.extagram.itb static.extagram.itb storage.extagram.itb
```

## 4. Tareas y reparto
- [ ] **1. Estructura de GitHub y análisis inicial** *(Cristian Ojeda)*: mantener la estructura de carpetas del repositorio, actualizar el `README.md` y dejar definido `docs/Sprint1/analisis-y-mvp.md`.
- [ ] **2. Configuración SSH y flujo Git** *(Sorin Nicoara)*: configurar la clave pública/privada SSH con GitHub y documentar el flujo con `git clone`, `git add`, `git commit -m`, `git push` y `git pull`.
- [ ] **3. Entorno VM ISARD y Base de Datos** *(Sorin Nicoara)*: preparar la VM Ubuntu en ISARD (`192.168.1.2/24` en `enp3s0`), configurar `/etc/hosts`, instalar NGINX, PHP-FPM y MySQL, y crear `extagram_db`, `extagram_admin` y la tabla `posts`.
- [ ] **4. Configuración de NGINX y código base** *(Cristian Ojeda)*: configurar los *server blocks* de NGINX para `extagram.itb`, `static.extagram.itb` y `storage.extagram.itb`, desplegar `extagram.php`, `upload.php`, `style.css` y `preview.svg` (ajustando `https://` a `http://` para el MVP) y asignar permisos a `uploads/`.
- [ ] **5. Pruebas del MVP y evidencias** *(Cristian Ojeda)*: comprobar que carga la web con estilos (`style.css`) y `preview.svg`, probar la subida y visualización de imágenes en `uploads/` y en el listado, y documentar los resultados con capturas en `docs/Sprint1/sprint1.md`.
- [ ] **6. Gestión en ProofHub y Actas** *(Sorin Nicoara)*: registrar las tareas en ProofHub y completar las actas de *Sprint 1 Planning* y *Sprint 1 Review* en `docs/actas/` con sus capturas de pantalla.
