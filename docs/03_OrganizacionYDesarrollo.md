# 4. Organización del desarrollo colaborativo

En este apartado se explica cómo trabajará el equipo, formado por Alejandro, Cristóbal y Miguel, durante el desarrollo del proyecto. El procedimiento se adapta a las tecnologías elegidas en el punto 3 (PHP, Apache, MariaDB y Debian) y a la base de datos de 20 tablas.

## 4.1. Organización del código en GitHub

El repositorio se organizará en las siguientes carpetas:

- `public`: páginas y archivos accesibles desde el navegador, incluidos los estilos, scripts e imágenes.
- `src`: código PHP de la aplicación, con la configuración, los archivos comunes (cabecera, menú, sesión y roles) y una carpeta por cada módulo.
- `database`: el esquema completo (`schema.sql`), las migraciones y los datos de prueba.
- `docs`: la documentación técnica con MkDocs.

En la raíz del proyecto estarán también el `README.md` con la guía de instalación, el archivo `mkdocs.yml`, el `.gitignore` y el archivo `config.example.php`, que sirve de plantilla de configuración sin contraseñas.

Para organizar el trabajo se usarán estas ramas:

- `main`: versión estable. Solo recibe cambios desde `develop` al cerrar un hito.
- `develop`: rama donde se junta el trabajo de los tres.
- `feature/nombre`: una rama por cada funcionalidad, por ejemplo `feature/reservas-cancelacion`.
- `fix/nombre` y `docs/nombre`: para corregir errores y para cambios de documentación.

Las reglas son sencillas. Nadie sube cambios directamente a `main` ni a `develop`, ambas están protegidas y solo se modifican mediante Pull Request con la aprobación de un compañero. Cada rama sale de `develop`, dura pocos días y se borra al terminar. Cada rama corresponde a una tarjeta de Trello. El archivo `config.php` real, con las credenciales de la base de datos, nunca se sube a GitHub.

Los commits seguirán el formato `tipo(modulo): descripción`, por ejemplo `feat(reservas): añadir cancelación de reservas` o `fix(login): corregir comprobación del rol`. Los tipos habituales son `feat`, `fix`, `docs`, `refactor`, `test` y `chore`.

## 4.2. Reparto de funcionalidades

El trabajo se divide en tres módulos, uno por integrante, para que cada persona trabaje sobre sus propias tablas y haya menos conflictos.

- **Alejandro, usuarios y acceso:** registro e inicio de sesión, roles y permisos, gestión de clientes, empleados y administradores y carnés. Tablas: ROL, USUARIO, ADMINISTRADOR, EMPLEADO, CLIENTE y CARNET.
- **Cristóbal, pistas, reservas y clases:** disponibilidad, reservas, cancelaciones, lista de espera, mantenimiento, profesores y clases con sus inscripciones. Tablas: PISTA, RESERVA, LISTA_ESPERA, MANTENIMIENTO, PROFESOR, CLASE e INSCRIPCION_CLASE.
- **Miguel, torneos, eventos, ventas e infraestructura:** torneos y eventos con sus inscripciones y asistencia, productos y ventas, además del servidor Debian, MkDocs y GitHub Pages. Tablas: TORNEO, INSCRIPCION_TORNEO, EVENTO, ASISTENCIA_EVENTO, PRODUCTO, VENTA y LINEA_VENTA.

Lo primero que se desarrollará es la parte común: la conexión a la base de datos, el inicio de sesión con roles y la cabecera y el menú. Se integrará en `develop` y después cada uno trabajará sobre ello. Mientras tanto, los demás módulos pueden usar usuarios de prueba cargados desde los datos de ejemplo.

Cada tarjeta de Trello tiene un responsable. Si una tarea afecta a dos módulos, se divide en dos tarjetas. Cada integrante documenta su módulo en MkDocs y revisa el código de los demás. El reparto se revisa al empezar cada hito.

## 4.3. Gestión de cambios en la base de datos

La base de datos se trata como código: todo cambio debe quedar guardado en el repositorio. Aunque phpMyAdmin permite modificar tablas, un cambio no se da por válido hasta que está en un script.

El archivo `schema.sql` contiene el esquema completo y actualizado para crear la base desde cero. Los cambios posteriores se guardan como scripts numerados en la carpeta `migrations`, por ejemplo `001_crear_tablas_base.sql` o `002_anadir_campo_nivel_cliente.sql`. Una migración que ya está en `develop` no se edita; si tiene un error, se crea otra que lo corrija. Si dos personas usan el mismo número, quien llegó después renumera la suya.

Cada cambio se sube en un Pull Request que incluye la migración y el `schema.sql` actualizado. Cada módulo es responsable de sus tablas, y si alguien necesita cambiar una tabla de otro módulo, lo habla antes con su responsable.

La carpeta `seeds` contiene datos de prueba (roles, usuarios, pistas, clientes, productos) para que los tres trabajen con los mismos datos. Las contraseñas de prueba se guardan cifradas. No se suben nunca volcados con datos reales.

## 4.4. Entornos de desarrollo individuales

Cada integrante puede trabajar en Windows o Linux, pero con la misma pila: Apache, PHP y MariaDB, y las mismas versiones, que se anotarán en el `README.md`. Se usará Visual Studio Code con la extensión de PHP, Git, phpMyAdmin y Python con MkDocs para la documentación. En Linux se instalará todo con `apt` y en Windows se usará XAMPP.

Para poner el proyecto en marcha cada persona seguirá estos pasos:

1. Clonar el repositorio.
2. Colocarlo en la carpeta web (`/var/www/html` en Debian o `htdocs` en XAMPP).
3. Copiar `config.example.php` como `config.php` y poner sus datos locales de la base de datos.
4. Crear la base de datos e importar `schema.sql`, las migraciones y los datos de prueba.
5. Abrir la aplicación en el navegador y comprobar que carga.

Además de los entornos locales, habrá una máquina virtual Debian con Apache, PHP, MariaDB y HTTPS, donde se desplegará `develop` para probar el conjunto antes de cerrar cada hito.

## 4.5. Integración y comprobación

Cada funcionalidad sigue este recorrido:

1. Se mueve la tarjeta de Trello a *En proceso*.
2. Se crea la rama desde `develop` actualizada.
3. Se desarrolla con commits pequeños y frecuentes.
4. Se actualiza la rama con `develop` y se prueba en local.
5. Se abre un Pull Request hacia `develop` y la tarjeta pasa a *En revisión*.
6. Otro integrante revisa y aprueba el código.
7. Se integra con *Squash and merge* y la tarjeta pasa a *Finalizada* si cumple sus criterios.

Antes de aprobar un cambio se comprueba lo siguiente:

- Pruebas manuales siguiendo los pasos del Pull Request, incluyendo casos límite como reservar una pista ya ocupada, cancelar a última hora o vender un producto sin stock.
- Pruebas con un usuario de cada rol (administrador, empleado, profesor y cliente) para comprobar que solo accede a lo que le corresponde.
- Revisión de sintaxis PHP con `php -l`.
- Seguridad básica: consultas preparadas, contraseñas con `password_hash` y validación de formularios.
- Si hay cambios en la base de datos, comprobar que los scripts se ejecutan sin errores sobre una base vacía.

Una tarea se considera terminada cuando cumple los criterios de su tarjeta, funciona sobre `develop` sin romper nada, ha sido aprobada por un compañero e incluye los cambios de base de datos y documentación necesarios.

Al final de cada hito se prueba `develop` completa en la máquina virtual Debian. Si es estable, se fusiona en `main` y se crea una versión (`v0.1`, `v0.2`...).
