# Proyecto Intermodular ASIR

## Sistema de gestión y servicios para un Club de Pádel con cafetería

Proyecto Intermodular del ciclo de Administración de Sistemas Informáticos en Red (ASIR).

El proyecto plantea el diseño de un sistema de gestión para un Club de Pádel en Talavera de la Reina, orientado a la gestión de reservas, actividades deportivas, torneos, clientes, socios y servicios del club.

La documentación técnica del proyecto se publica mediante MkDocs y GitHub Pages.

## Instalación

1. Clonar el repositorio.
2. Copiar el proyecto en la carpeta web (/var/www/html en Debian o htdocs en XAMPP).
3. Copiar config.example.php como config.php y poner los datos de tu base de datos.
4. Crear la base de datos e importar database/schema.sql, las migraciones y los datos de prueba.
5. Abrir http://localhost/ en el navegador y comprobar que carga.
