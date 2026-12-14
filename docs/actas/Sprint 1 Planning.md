# Acta - Sprint 1 Planning

**Proyecto:** P0.1 - Desplegament aplicació extagram (Mòdul 0379)  
**Grupo:** 2 integrantes (Sorin Nicoara, Cristian Ojeda)  
**Sprint:** Sprint 1 (`10/12/25 - 19/01/26`)  
**Estado del acta:** Actualizada (captura del estado de tareas en ProofHub pendiente de insertar al final)

## 1. Objetivo del Sprint 1
Realizar el análisis inicial del proyecto **extagram** y de las tecnologías necesarias, organizar el repositorio en GitHub con validación SSH y desplegar un primer diseño mínimamente viable (MVP) funcional en una sola máquina antes de pasar a la segregación en contenedores Docker en los siguientes sprints.

## 2. Decisiones técnicas del MVP
- **Entorno:** una única máquina virtual Ubuntu en **ISARD** (`192.168.1.2/24` en interfaz `enp3s0`), con conectividad SSH verificada entre ambos miembros del equipo.
- **Servidor web, aplicación y base de datos:** **NGINX**, **PHP-FPM** y **MySQL** (`extagram_db`, usuario `extagram_admin` y tabla `posts`).
- **Resolución de dominios:** resolución local mediante `/etc/hosts` para `extagram.itb`, `db.extagram.itb`, `static.extagram.itb` y `storage.extagram.itb`, cambiando temporalmente las referencias `https://` a `http://` en las pruebas locales del MVP.
- **Carga de imágenes:** guardado de archivos en la carpeta `uploads/` (siguiendo el comportamiento base de `upload.php` y registrando la referencia en `posts`), aplazando la redundancia con `BLOB` en MySQL para fases posteriores.

## 3. Tareas previstas y reparto provisional
- **1. Estructura de GitHub y análisis inicial** *(Cristian Ojeda)*: mantener la estructura de carpetas del repositorio, actualizar el `README.md` y dejar definido `docs/Sprint1/analisis-y-mvp.md`.
- **2. Configuración SSH y flujo Git** *(Sorin Nicoara)*: configurar la clave pública/privada SSH con GitHub y documentar el flujo con `git clone`, `git add`, `git commit -m`, `git push` y `git pull`.
- **3. Entorno VM ISARD y Base de Datos** *(Sorin Nicoara)*: preparar la VM Ubuntu en ISARD, configurar `/etc/hosts`, instalar NGINX, PHP-FPM y MySQL, y crear `extagram_db`, `extagram_admin` y la tabla `posts`.
- **4. Configuración de NGINX y código base** *(Cristian Ojeda)*: configurar los *server blocks* de NGINX para `extagram.itb`, `static.extagram.itb` y `storage.extagram.itb`, desplegar `extagram.php`, `upload.php`, `style.css` y `preview.svg` (ajustando `https://` a `http://`) y asignar permisos a `uploads/`.
- **5. Pruebas del MVP y evidencias** *(Cristian Ojeda)*: comprobar la carga de la web con estilos y `preview.svg`, probar la subida y visualización de imágenes en `uploads/` y documentar los resultados con capturas en `docs/Sprint1/sprint1.md`.
- **6. Gestión en ProofHub y Actas** *(Sorin Nicoara)*: registrar las tareas en ProofHub y completar las actas de *Sprint 1 Planning* y *Sprint 1 Review* en `docs/actas/` con sus capturas de pantalla.

## 4. Evidencia de ProofHub
Las tareas del Sprint 1 se encuentran registradas en ProofHub. A continuación se añade la captura de pantalla con el estado de las tareas:

<img width="672" height="789" alt="image" src="https://github.com/user-attachments/assets/f74dba29-75ea-4d53-9b96-5e85a1f04f86" />
