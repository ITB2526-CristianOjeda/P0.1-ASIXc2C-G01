# Sprint 1 - Memoria técnica y ejecución del MVP

**Proyecto:** P0.1 - Desplegament aplicació extagram (Mòdul 0379)  
**Grupo:** G01 (Cristian Ojeda, Sorin Nicoara)  
**Periodo:** `15/12/26 - 19/01/27`  
**Entorno MVP:** VM Ubuntu en ISARD B-N01 (`192.168.1.2/24`, interfaz `enp3s0`)

## 1. Configuración SSH y flujo de trabajo con Git
Documentación del acceso por clave pública/privada con GitHub y comandos empleados para trabajar en equipo:

- **Generación y configuración de clave SSH:** *(anotar pasos realizados y verificación con `ssh -T git@github.com`)*
- **Comandos utilizados:**
  - `git clone ...`
  - `git add ...`
  - `git commit -m "..."`
  - `git push`
  - `git pull`
- **Evidencia:** *(pegar captura de terminal o enlace a imagen)*

## 2. Entorno de red, VM en ISARD y base de datos
Registro de la preparación de la máquina virtual Ubuntu en ISARD y del servicio MySQL:

- **Red (Netplan) y acceso SSH:** configuración de `enp3s0` con `192.168.1.2/24`, comprobación de `ping` y conexión SSH entre Sorin y Cristian.
- **Resolución local (`/etc/hosts`):** entradas configuradas para `extagramSC.itb`, `db.extagramSC.itb`, `static.extagramSC.itb` y `storage.extagramSC.itb`.
- **Instalación de servicios:** NGINX, PHP-FPM y MySQL instalados y activos (`systemctl status ...`).
- **Base de datos (`extagramSC_db`):** creación de la base de datos, usuario `extagramSC_admin` y tabla `posts`.
- **Evidencia:** *(pegar capturas de red, servicios o consulta SQL)*

## 3. Configuración de NGINX y despliegue del código base en B-N01
Detalles de los *server blocks* de NGINX, los archivos de la aplicación y los permisos de carpetas:

- **Server blocks configurados:** `extagramSC.itb`+`static.extagramSC.itb` por un lado y `storage.extagramSC.itb` apuntando a /var/www/extagram/uploads por otro (y validación con `sudo nginx -t`).
- **Ajustes en el código del MVP:**
  - Cambio temporal de `https://` a `http://` en referencias de recursos (`style.css`, `preview.svg` e imágenes servidas desde `storage.extagramSC.itb`) para las pruebas locales del MVP.
  - Revisión de `extagram.php` y `upload.php` (conexión a `db.extagramSC.itb` y guardado en `var/www/extagram/uploads/`).
- **Permisos en `var/www/extagram/uploads/`:** directorio creado y con permisos de escritura para el usuario del servidor web/PHP-FPM.
- **Evidencia:** *(pegar capturas de configuración, `nginx -t` o estructura de carpetas)*

## 4. Pruebas funcionales del MVP y evidencias
Comprobación de que la aplicación funciona de principio a fin en el entorno del MVP:

- **Carga de la interfaz:** acceso a `http://extagramSC.itb` verificando que aplican los estilos de `style.css` y se muestra `preview.svg`.
- **Subida y visualización de imágenes:** publicación de un texto con una imagen de prueba y comprobación de que:
  1. El fichero se guarda en la carpeta `uploads/`.
  2. El registro queda guardado en `extagramSC_db.posts`.
  3. La publicación y su imagen se muestran correctamente en la página.
- **Capturas de pantalla:** *(insertar aquí las capturas del navegador, de `uploads/` y de MySQL)*

## 5. Incidencias encontradas y resolución
*(Anotar aquí cualquier problema surgido durante el montaje o las pruebas —por ejemplo, permisos, rutas, dominios o espera de acceso a ProofHub— y cómo se resolvió.)*
