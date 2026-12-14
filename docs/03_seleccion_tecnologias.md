# 3. Selección de tecnologías y diseño de la arquitectura

Para el desarrollo del proyecto se ha decidido utilizar un conjunto de tecnologías que permitan crear una aplicación web para la gestión de un club de pádel con cafetería. El objetivo es desarrollar un sistema que facilite la administración de los clientes, las reservas de pistas, las clases, los torneos, los eventos y las ventas de productos.

A la hora de seleccionar las tecnologías se han tenido en cuenta diferentes factores, como los conocimientos adquiridos durante el ciclo de Administración de Sistemas Informáticos en Red (ASIR), los recursos disponibles y el tiempo del que dispone el equipo para realizar el proyecto.

Se ha optado por utilizar tecnologías gratuitas, conocidas y que permitan desarrollar una aplicación web funcional sin necesidad de disponer de una infraestructura demasiado compleja.

## 3.1. Lenguajes de programación y frameworks

Para desarrollar la aplicación web se utilizarán los siguientes lenguajes y herramientas:

**HTML5:**

Se utilizará para crear la estructura de las diferentes páginas de la aplicación, organizando los contenidos, formularios, menús y apartados que utilizarán los clientes y administradores.

**CSS3:**

Permitirá definir el diseño visual de la aplicación, incluyendo colores, tamaños, distribución de los elementos y estilos de las diferentes páginas.

**JavaScript:**

Se utilizará para añadir funcionalidades interactivas a la aplicación, como validaciones de formularios, avisos y determinadas acciones que mejoren la experiencia del usuario.

**PHP:**

Será el lenguaje principal utilizado en la parte del servidor (backend). Se encargará de procesar las solicitudes de los usuarios, gestionar las reservas, controlar las inscripciones en torneos y clases, administrar las ventas y comunicarse con la base de datos.

También permitirá gestionar el inicio de sesión y comprobar los permisos de cada usuario según el rol que tenga asignado.

**Bootstrap:**

Se utilizará como framework CSS para facilitar el diseño de la interfaz. Permitirá crear páginas adaptables a diferentes dispositivos, como ordenadores, tablets y teléfonos móviles, sin tener que desarrollar todos los estilos desde cero.

La combinación de estas tecnologías permitirá separar la parte visual de la aplicación de la lógica encargada de gestionar los datos y las operaciones del sistema.

## 3.2. Sistema gestor de bases de datos

Para almacenar y gestionar toda la información del club se utilizará **MariaDB**, un sistema gestor de bases de datos relacional de código abierto.

Se ha elegido esta tecnología porque permite organizar la información mediante tablas relacionadas entre sí, utilizando claves primarias (PK) y claves foráneas (FK). Esto resulta especialmente adecuado para nuestro proyecto, ya que necesita gestionar diferentes tipos de información que están relacionados.

Actualmente, el diseño de la base de datos está formado por **20 tablas**, que permiten organizar las diferentes áreas del club.

Entre ellas destacan las tablas relacionadas con la gestión de usuarios y permisos:

- **ROL:** almacena los diferentes roles disponibles en la aplicación, como administrador, empleado, profesor y cliente.
- **USUARIO:** contiene los datos de acceso de los usuarios, como el nombre de usuario, correo electrónico y contraseña.
- **ADMINISTRADOR:** almacena la información específica de los administradores.
- **EMPLEADO:** contiene los datos específicos de los empleados.
- **PROFESOR:** almacena la información de los profesores.
- **CLIENTE:** contiene los datos personales de los clientes.

Además, la base de datos incluye otras tablas necesarias para gestionar el funcionamiento del club:

- **PISTA:** registra las pistas disponibles y sus características.
- **RESERVA:** gestiona las reservas de las pistas.
- **CLASE:** almacena la información de las clases impartidas.
- **INSCRIPCION_CLASE:** gestiona las inscripciones de los clientes en las clases.
- **TORNEO:** registra los torneos organizados por el club.
- **INSCRIPCION_TORNEO:** gestiona las inscripciones en los torneos.
- **EVENTO:** almacena los eventos organizados.
- **ASISTENCIA_EVENTO:** registra la asistencia de los clientes a los eventos.
- **MANTENIMIENTO:** registra las tareas de mantenimiento de las pistas.
- **LISTA_ESPERA:** controla los clientes que esperan disponibilidad.
- **CARNET:** almacena la información de los carnés de los clientes.
- **VENTA:** registra las ventas realizadas.
- **PRODUCTO:** almacena los productos disponibles y su stock.
- **LINEA_VENTA:** relaciona las ventas con los productos correspondientes.

La estructura permite mantener organizada la información y establecer relaciones entre los diferentes elementos del sistema. Por ejemplo, relacionar los clientes con sus reservas, las ventas con los productos o los profesores con las clases que imparten.

También se ha incorporado un sistema de usuarios y roles que permitirá controlar el acceso a las diferentes funcionalidades de la aplicación, dependiendo del tipo de usuario que inicie sesión.

Se ha elegido MariaDB porque es gratuito, permite trabajar con bases de datos relacionales y ofrece un buen rendimiento para aplicaciones de este tamaño. Además, es compatible con PHP y dispone de herramientas que facilitan su administración, como phpMyAdmin.

## 3.3. Servidor web y otros servicios necesarios

Para alojar y ejecutar la aplicación web se utilizará **Apache HTTP Server**.

Apache será el encargado de recibir las peticiones realizadas por los usuarios desde sus navegadores y servir las páginas de la aplicación. Al trabajar conjuntamente con PHP, permitirá ejecutar la lógica del servidor y devolver los resultados correspondientes.

Los principales componentes y servicios necesarios serán:

**Apache:**

Servidor web encargado de recibir y gestionar las peticiones HTTP y HTTPS de los usuarios.

**PHP:**

Se ejecutará en el servidor para procesar las operaciones de la aplicación, gestionar las funcionalidades y comunicarse con la base de datos.

**MariaDB:**

Servicio encargado de almacenar y gestionar toda la información del club.

**phpMyAdmin:**

Herramienta web que permitirá administrar la base de datos mediante una interfaz gráfica, facilitando la creación de tablas, consultas y modificaciones.

**SSH:**

Se utilizará para administrar remotamente el servidor Linux de forma segura, permitiendo realizar tareas de configuración y mantenimiento.

**HTTPS:**

Se utilizará para proteger las comunicaciones entre los usuarios y el servidor mediante un certificado SSL/TLS, evitando que la información transmitida viaje sin cifrar.

La instalación de estos servicios se realizará en un servidor Linux, que podrá estar alojado en una máquina virtual durante el desarrollo y las pruebas del proyecto.

## 3.4. Sistemas operativos y entornos de desarrollo

Para el servidor de la aplicación se utilizará **Debian GNU/Linux**.

Se ha elegido Debian porque es un sistema operativo gratuito, estable y muy utilizado en entornos de servidores. Además, permite instalar y configurar fácilmente Apache, PHP y MariaDB.

Su utilización también permitirá poner en práctica los conocimientos adquiridos durante el ciclo, especialmente en administración de sistemas Linux, gestión de servicios, configuración de redes y administración de servidores.

Para el desarrollo de la aplicación se utilizará **Visual Studio Code** como entorno de desarrollo.

Este editor permite trabajar con los diferentes lenguajes utilizados en el proyecto, como PHP, HTML, CSS y JavaScript. También dispone de extensiones que facilitan la programación y la detección de errores.

Los equipos de desarrollo podrán utilizar Windows o Linux, ya que las herramientas seleccionadas son compatibles con ambos sistemas operativos.

Para realizar las pruebas del servidor se podrá utilizar una máquina virtual con Debian, lo que permitirá disponer de un entorno de pruebas independiente sin necesidad de utilizar inicialmente un servidor físico.

## 3.5. Herramientas adicionales necesarias

Además de las tecnologías necesarias para desarrollar y ejecutar la aplicación, se utilizarán diferentes herramientas para organizar el trabajo y facilitar la colaboración entre los integrantes del equipo.

**Git y GitHub:**

Se utilizarán para el control de versiones y el almacenamiento del código fuente del proyecto.

Git permitirá registrar los cambios realizados por cada integrante del equipo, mientras que GitHub servirá como repositorio compartido para trabajar de forma colaborativa y mantener organizado el código.

**Trello:**

Se utilizará para organizar y repartir las tareas entre los tres integrantes del equipo. Mediante sus diferentes listas podremos conocer el estado de cada actividad, diferenciando las tareas pendientes, en proceso, en revisión y finalizadas.

**MkDocs:**

Se utilizará para elaborar la documentación técnica del proyecto, permitiendo organizar la información en diferentes apartados y generar una documentación estructurada.

**GitHub Pages:**

Se utilizará para publicar la documentación elaborada con MkDocs y permitir que pueda consultarse desde un navegador web.

**phpMyAdmin:**

Se utilizará como herramienta de administración de MariaDB, facilitando la gestión de las tablas, relaciones y consultas de la base de datos.

Estas herramientas permitirán mantener organizado el desarrollo del proyecto, facilitar la comunicación entre los integrantes y disponer de un historial de los cambios realizados.

## 3.6. Diseño de la arquitectura

La aplicación se desarrollará siguiendo una arquitectura web de tres capas, separando la interfaz de usuario, la lógica de la aplicación y el almacenamiento de los datos.

Esta distribución permite organizar mejor los diferentes componentes del sistema y facilita su mantenimiento.

Las tres capas serán las siguientes:

**1. Capa de presentación:**

Es la parte con la que interactuarán los usuarios mediante un navegador web.

Estará desarrollada utilizando HTML5, CSS3, JavaScript y Bootstrap. Desde esta capa se podrán realizar operaciones como consultar la disponibilidad de pistas, realizar reservas, inscribirse en actividades o consultar productos.

**2. Capa de aplicación:**

Estará desarrollada en PHP y se ejecutará en el servidor Apache.

Se encargará de procesar las solicitudes recibidas, comprobar las credenciales y los permisos de los usuarios, aplicar las reglas del negocio y realizar las operaciones necesarias sobre la base de datos.

También gestionará las diferentes funcionalidades del sistema, como las reservas, las clases, los torneos, los eventos y las ventas.

**3. Capa de datos:**

Estará gestionada mediante MariaDB.

En ella se almacenará toda la información necesaria para el funcionamiento del club, incluyendo usuarios, roles, clientes, profesores, pistas, reservas, torneos, eventos, productos y ventas.

### Diagrama de arquitectura

La siguiente representación muestra los principales componentes de la solución y cómo se relacionan entre sí:

```text
                USUARIOS DEL SISTEMA
                         |
        +----------------+----------------+
        |                |                |
   ADMINISTRADOR      EMPLEADO        PROFESOR
        |                |                |
        +----------------+----------------+
                         |
                       CLIENTE
                         |
                         v
                  NAVEGADOR WEB
                         |
                    HTTP / HTTPS
                         |
                         v
              +----------------------+
              |     SERVIDOR WEB     |
              |        APACHE        |
              +----------------------+
                         |
                         v
              +----------------------+
              |    APLICACIÓN WEB    |
              |         PHP          |
              +----------------------+
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
         GESTIÓN     GESTIÓN DE   GESTIÓN DE
        DE USUARIOS  RESERVAS Y   VENTAS Y
         Y ROLES     ACTIVIDADES  PRODUCTOS
             |           |           |
             +-----------+-----------+
                         |
                         v
              +----------------------+
              |       MARIADB        |
              |    BASE DE DATOS     |
              +----------------------+
                         |
                         v
              +----------------------+
              |     20 TABLAS        |
              |   RELACIONADAS       |
              +----------------------+
```

La arquitectura permitirá que los usuarios accedan a la aplicación desde los dispositivos compatibles mediante un navegador web.

Cuando un usuario realice una operación, como iniciar sesión o reservar una pista, la petición llegará al servidor Apache, que ejecutará el código PHP correspondiente.

En el caso del inicio de sesión, PHP comprobará las credenciales almacenadas en MariaDB e identificará el rol asociado al usuario. De esta forma, la aplicación podrá controlar qué funcionalidades tiene disponibles cada persona.

Posteriormente, PHP realizará las consultas o modificaciones necesarias en MariaDB y devolverá el resultado al navegador.

De esta forma, la información estará centralizada en el servidor y podrá ser consultada y modificada según los permisos de cada usuario.

## 3.7. Justificación de las decisiones tecnológicas y viabilidad

Las tecnologías seleccionadas se han elegido teniendo en cuenta las características del proyecto, los conocimientos del equipo y los recursos disponibles.

En primer lugar, se ha optado por PHP, HTML, CSS y JavaScript porque permiten desarrollar una aplicación web completa sin necesidad de utilizar herramientas demasiado complejas. Además, son tecnologías ampliamente utilizadas y cuentan con bastante documentación y recursos de aprendizaje.

Para la base de datos se ha seleccionado MariaDB porque el proyecto necesita almacenar información relacionada entre sí. Su funcionamiento mediante tablas, claves primarias y claves foráneas permite organizar correctamente los datos de clientes, usuarios, reservas, pistas, torneos y ventas.

La incorporación de las tablas ROL y USUARIO permite establecer un sistema de autenticación y control de permisos, diferenciando los accesos de administradores, empleados, profesores y clientes. Esto resulta necesario para que cada tipo de usuario pueda utilizar las funcionalidades que le correspondan.

La elección de Apache y Debian permite disponer de un entorno de servidor estable, gratuito y adecuado para poner en práctica los conocimientos de administración de sistemas adquiridos durante el ciclo de ASIR.

Por otra parte, herramientas como GitHub y Trello facilitarán el trabajo colaborativo entre los tres integrantes del equipo, permitiendo repartir las tareas, controlar los cambios y realizar un seguimiento del desarrollo.

Respecto a la viabilidad, consideramos que la solución propuesta es adecuada porque no requiere licencias de pago ni equipos especialmente potentes. Además, las tecnologías seleccionadas cuentan con documentación y recursos suficientes para resolver los posibles problemas que puedan aparecer durante el desarrollo.

Al tratarse de un equipo de tres personas, será importante repartir correctamente las tareas y establecer una planificación que permita desarrollar primero las funcionalidades principales y posteriormente realizar las pruebas y mejoras necesarias.

En conclusión, consideramos que la arquitectura y las tecnologías seleccionadas permiten desarrollar una aplicación web funcional, segura y fácilmente ampliable, ajustándose a los conocimientos del equipo, los recursos disponibles y el tiempo establecido para la realización del proyecto.
