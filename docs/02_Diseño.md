## 2. Diseño funcional y modelo de datos

Diseño inicial que permite comprender el funcionamiento de la solución para el Club de Pádel con cafetería: roles de usuario, módulos principales, casos de uso, modelo entidad-relación y modelo relacional.

### 2.1. Usuarios del sistema

| Rol | Descripción |
|---|---|
| **Administrador** | Gestiona usuarios, roles, pistas, torneos, eventos y mantenimiento. |
| **Empleado** | Atiende reservas, gestiona la lista de espera y registra las ventas de la cafetería. |
| **Profesor** | Gestiona sus clases y consulta los alumnos inscritos. |
| **Cliente** | Reserva pistas, se inscribe a clases, torneos y eventos, y consulta su carnet. |

### 2.2. Módulos y componentes principales

#### 2.2.1. Módulos funcionales

| Módulo | Descripción | Roles que lo usan | Tablas principales |
|---|---|---|---|
| **Usuarios y acceso** | Registro, inicio de sesión y gestión de roles. | Todos | `ROL`, `USUARIO`, `ADMINISTRADOR`, `EMPLEADO`, `PROFESOR`, `CLIENTE` |
| **Pistas y reservas** | Consulta de disponibilidad, reserva y cancelación de pistas. | Cliente, Empleado, Administrador | `PISTA`, `RESERVA` |
| **Lista de espera** | Registro de clientes interesados en franjas ocupadas y aviso si se libera una pista. | Cliente, Empleado | `LISTA_ESPERA` |
| **Clases** | Planificación de clases por profesor e inscripción de clientes. | Profesor, Cliente, Administrador | `CLASE`, `INSCRIPCION_CLASE` |
| **Torneos** | Creación de torneos e inscripción de clientes. | Administrador, Cliente | `TORNEO`, `INSCRIPCION_TORNEO` |
| **Eventos** | Charlas, demostraciones y exhibiciones, con registro de asistentes. | Administrador, Cliente | `EVENTO`, `ASISTENCIA_EVENTO` |
| **Fidelización** | Carnet de socio con puntos y nivel. | Cliente, Empleado | `CARNET` |
| **Cafetería y ventas** | Catálogo de productos, stock y registro de ventas. | Empleado, Administrador | `PRODUCTO`, `VENTA`, `LINEA_VENTA` |
| **Mantenimiento** | Registro de tareas de mantenimiento de las pistas. | Administrador | `MANTENIMIENTO` |

#### 2.2.2. Arquitectura general

<!-- MODIFICAR: cambia las tecnologías por las que uséis realmente -->

```mermaid
flowchart LR
    U[Usuarios<br/>Cliente, Profesor,<br/>Empleado, Administrador]
    W[Página web<br/>Interfaz de usuario]
    A[Lógica de negocio<br/>Autenticación y roles]
    D[(Base de datos<br/>relacional)]

    U --> W --> A --> D
```

### 2.3. Casos de uso

#### 2.3.1. Diagrama de casos de uso

```mermaid
flowchart LR
    CL([👤 Cliente])
    PR([👤 Profesor])
    EM([👤 Empleado])
    AD([👤 Administrador])

    subgraph SISTEMA["Sistema de gestión del Club de Pádel"]
        direction TB
        LOGIN(["Iniciar sesión"])
        REG(["Registrarse"])
        DISP(["Consultar disponibilidad de pistas"])
        RES(["Reservar pista"])
        CAN(["Cancelar reserva"])
        ESP(["Apuntarse a lista de espera"])
        AVI(["Avisar a lista de espera"])
        ICL(["Inscribirse a clase"])
        ITO(["Inscribirse a torneo"])
        REV(["Registrarse en evento"])
        CAR(["Consultar carnet y puntos"])

        GCL(["Gestionar clases"])
        ALU(["Consultar alumnos inscritos"])

        GRE(["Gestionar reservas"])
        VEN(["Registrar venta de cafetería"])
        STO(["Gestionar productos y stock"])
        GCA(["Gestionar carnets de socios"])

        GUS(["Gestionar usuarios y roles"])
        GPI(["Gestionar pistas"])
        GTO(["Gestionar torneos"])
        GEV(["Gestionar eventos"])
        GMA(["Gestionar mantenimiento"])
    end

    CL --- REG
    CL --- DISP
    CL --- RES
    CL --- CAN
    CL --- ESP
    CL --- ICL
    CL --- ITO
    CL --- REV
    CL --- CAR

    PR --- GCL
    PR --- ALU

    EM --- GRE
    EM --- AVI
    EM --- VEN
    EM --- STO
    EM --- GCA

    AD --- GUS
    AD --- GPI
    AD --- GTO
    AD --- GEV
    AD --- GMA

    RES -. "«include»" .-> LOGIN
    CAN -. "«include»" .-> LOGIN
    ICL -. "«include»" .-> LOGIN
    ITO -. "«include»" .-> LOGIN
    GCL -. "«include»" .-> LOGIN
    VEN -. "«include»" .-> LOGIN
    GUS -. "«include»" .-> LOGIN
    RES -. "«include»" .-> DISP
    AVI -. "«extend»" .-> CAN
    ESP -. "«extend»" .-> DISP
```

#### 2.3.2. Descripción de los casos de uso

| Actor | Caso de uso | Descripción |
|---|---|---|
| Cliente | Registrarse | Crea una cuenta de usuario con sus datos personales. |
| Cliente | Consultar disponibilidad | Ve las pistas y franjas libres. |
| Cliente | Reservar pista | Reserva una pista libre en una fecha y franja. |
| Cliente | Cancelar reserva | Cancela una reserva propia; la franja queda libre. |
| Cliente | Apuntarse a lista de espera | Pide aviso si se libera una franja ocupada. |
| Cliente | Inscribirse a clase | Se apunta a una clase con plazas disponibles. |
| Cliente | Inscribirse a torneo | Se apunta a un torneo abierto. |
| Cliente | Registrarse en evento | Reserva su asistencia a una charla, demostración o exhibición. |
| Cliente | Consultar carnet y puntos | Ve su nivel de fidelización y sus puntos. |
| Profesor | Gestionar clases | Crea y modifica sus clases (fecha, pista, plazas, precio). |
| Profesor | Consultar alumnos inscritos | Ve los clientes apuntados a cada clase. |
| Empleado | Gestionar reservas | Crea, modifica o cancela reservas de clientes. |
| Empleado | Avisar a lista de espera | Avisa a los clientes en espera cuando se libera una pista. |
| Empleado | Registrar venta de cafetería | Registra una venta con sus productos; el cliente es opcional. |
| Empleado | Gestionar productos y stock | Da de alta productos y actualiza su stock. |
| Empleado | Gestionar carnets de socios | Da de alta carnets y actualiza puntos y nivel. |
| Administrador | Gestionar usuarios y roles | Crea, desactiva y asigna roles a los usuarios. |
| Administrador | Gestionar pistas | Da de alta pistas y define su tipo y precio por hora. |
| Administrador | Gestionar torneos | Crea torneos oficiales y gestiona inscripciones. |
| Administrador | Gestionar eventos | Organiza eventos y controla el aforo. |
| Administrador | Gestionar mantenimiento | Registra y planifica tareas de mantenimiento de pistas. |

### 2.4. Modelo entidad-relación

```mermaid
erDiagram
    ROL ||--o{ USUARIO : "asigna"
    USUARIO ||--o| ADMINISTRADOR : "es"
    USUARIO ||--o| EMPLEADO : "es"
    USUARIO ||--o| PROFESOR : "es"
    USUARIO ||--o| CLIENTE : "es"

    CLIENTE ||--o| CARNET : "tiene"
    CLIENTE ||--o{ RESERVA : "realiza"
    PISTA ||--o{ RESERVA : "se reserva"
    CLIENTE ||--o{ LISTA_ESPERA : "se apunta"
    PISTA ||--o{ MANTENIMIENTO : "recibe"

    PROFESOR ||--o{ CLASE : "imparte"
    PISTA ||--o{ CLASE : "se usa en"
    CLIENTE ||--o{ INSCRIPCION_CLASE : "se inscribe"
    CLASE ||--o{ INSCRIPCION_CLASE : "recibe"

    TORNEO ||--o{ INSCRIPCION_TORNEO : "recibe"
    CLIENTE ||--o{ INSCRIPCION_TORNEO : "participa"
    EVENTO ||--o{ ASISTENCIA_EVENTO : "registra"
    CLIENTE ||--o{ ASISTENCIA_EVENTO : "asiste"

    CLIENTE |o--o{ VENTA : "compra"
    EMPLEADO ||--o{ VENTA : "registra"
    VENTA ||--|{ LINEA_VENTA : "contiene"
    PRODUCTO ||--o{ LINEA_VENTA : "se vende en"

    ROL {
        int id_rol PK
        string nombre "administrador/empleado/profesor/cliente"
        string descripcion
    }
    USUARIO {
        int id_usuario PK
        int id_rol FK
        string nombre_usuario
        string email
        string password
        boolean activo
        datetime fecha_creacion
        datetime ultimo_acceso
    }
    ADMINISTRADOR {
        int id_administrador PK
        int id_usuario FK
        string dni
        string nombre
        string apellidos
        string telefono
    }
    EMPLEADO {
        int id_empleado PK
        int id_usuario FK
        string dni
        string nombre
        string apellidos
        string telefono
        string puesto
        string turno
        date fecha_alta
    }
    PROFESOR {
        int id_profesor PK
        int id_usuario FK
        string dni
        string nombre
        string apellidos
        string telefono
        string turno
        string especialidad
    }
    CLIENTE {
        int id_cliente PK
        int id_usuario FK
        string dni
        string nombre
        string apellidos
        string telefono
        string nivel_juego
        date fecha_alta
    }
    CARNET {
        int id_carnet PK
        int id_cliente FK
        date fecha_alta
        int puntos
        string nivel
    }
    PISTA {
        int id_pista PK
        string nombre
        string tipo
        decimal precio_hora
    }
    RESERVA {
        int id_reserva PK
        int id_cliente FK
        int id_pista FK
        date fecha
        time hora_inicio
        time hora_fin
        string estado
    }
    LISTA_ESPERA {
        int id_espera PK
        int id_cliente FK
        date fecha
        time franja_inicio
        time franja_fin
        string estado
    }
    MANTENIMIENTO {
        int id_mantenimiento PK
        int id_pista FK
        string descripcion
        date fecha
        decimal coste
    }
    CLASE {
        int id_clase PK
        int id_profesor FK
        int id_pista FK
        date fecha
        time hora_inicio
        int plazas_max
        decimal precio
    }
    INSCRIPCION_CLASE {
        int id_cliente FK
        int id_clase FK
        date fecha_inscripcion
    }
    TORNEO {
        int id_torneo PK
        string nombre
        string tipo
        date fecha_inicio
        decimal precio_inscripcion
    }
    INSCRIPCION_TORNEO {
        int id_cliente FK
        int id_torneo FK
        date fecha_inscripcion
    }
    EVENTO {
        int id_evento PK
        string nombre
        string tipo
        date fecha
        int aforo
    }
    ASISTENCIA_EVENTO {
        int id_cliente FK
        int id_evento FK
    }
    PRODUCTO {
        int id_producto PK
        string nombre
        decimal precio
        int stock
    }
    VENTA {
        int id_venta PK
        int id_cliente FK
        int id_empleado FK
        datetime fecha
        decimal total
    }
    LINEA_VENTA {
        int id_venta FK
        int id_producto FK
        int cantidad
    }
```

#### 2.4.1. Cardinalidades

Se leen en ambos sentidos. Por ejemplo, `1 : 0..N` significa que un cliente tiene de 0 a N reservas y que cada reserva pertenece a exactamente 1 cliente.

| Entidad A | Relación | Entidad B | Cardinalidad |
|---|---|---|---|
| ROL | asigna | USUARIO | 1 : 0..N |
| USUARIO | es | ADMINISTRADOR | 1 : 0..1 |
| USUARIO | es | EMPLEADO | 1 : 0..1 |
| USUARIO | es | PROFESOR | 1 : 0..1 |
| USUARIO | es | CLIENTE | 1 : 0..1 |
| CLIENTE | tiene | CARNET | 1 : 0..1 |
| CLIENTE | realiza | RESERVA | 1 : 0..N |
| PISTA | se reserva | RESERVA | 1 : 0..N |
| CLIENTE | se apunta | LISTA_ESPERA | 1 : 0..N |
| PISTA | recibe | MANTENIMIENTO | 1 : 0..N |
| PROFESOR | imparte | CLASE | 1 : 0..N |
| PISTA | se usa en | CLASE | 1 : 0..N |
| CLIENTE | se inscribe | INSCRIPCION_CLASE | 1 : 0..N |
| CLASE | recibe | INSCRIPCION_CLASE | 1 : 0..N |
| TORNEO | recibe | INSCRIPCION_TORNEO | 1 : 0..N |
| CLIENTE | participa | INSCRIPCION_TORNEO | 1 : 0..N |
| EVENTO | registra | ASISTENCIA_EVENTO | 1 : 0..N |
| CLIENTE | asiste | ASISTENCIA_EVENTO | 1 : 0..N |
| CLIENTE | compra | VENTA | 0..1 : 0..N |
| EMPLEADO | registra | VENTA | 1 : 0..N |
| VENTA | contiene | LINEA_VENTA | 1 : 1..N |
| PRODUCTO | se vende en | LINEA_VENTA | 1 : 0..N |

#### 2.4.2. Relaciones N:M

Se resuelven con tablas intermedias, que convierten cada relación N:M en dos relaciones 1:N:

| Relación N:M | Tabla intermedia |
|---|---|
| CLIENTE ↔ CLASE | `INSCRIPCION_CLASE` |
| CLIENTE ↔ TORNEO | `INSCRIPCION_TORNEO` |
| CLIENTE ↔ EVENTO | `ASISTENCIA_EVENTO` |
| VENTA ↔ PRODUCTO | `LINEA_VENTA` |

### 2.5. Modelo relacional

**Leyenda:** las claves primarias (PK) van en **negrita** y las claves foráneas (FK) en *cursiva*. En las claves compuestas, todos los campos que forman la PK van en negrita.

#### 2.5.1. Tablas

**ROL**(**id_rol**, nombre, descripcion)

**USUARIO**(**id_usuario**, *id_rol*, nombre_usuario, email, password, activo, fecha_creacion, ultimo_acceso)

**ADMINISTRADOR**(**id_administrador**, *id_usuario*, dni, nombre, apellidos, telefono)

**EMPLEADO**(**id_empleado**, *id_usuario*, dni, nombre, apellidos, telefono, puesto, turno, fecha_alta)

**PROFESOR**(**id_profesor**, *id_usuario*, dni, nombre, apellidos, telefono, turno, especialidad)

**CLIENTE**(**id_cliente**, *id_usuario*, dni, nombre, apellidos, telefono, nivel_juego, fecha_alta)

**CARNET**(**id_carnet**, *id_cliente*, fecha_alta, puntos, nivel)

**PISTA**(**id_pista**, nombre, tipo, precio_hora)

**RESERVA**(**id_reserva**, *id_cliente*, *id_pista*, fecha, hora_inicio, hora_fin, estado)

**LISTA_ESPERA**(**id_espera**, *id_cliente*, fecha, franja_inicio, franja_fin, estado)

**MANTENIMIENTO**(**id_mantenimiento**, *id_pista*, descripcion, fecha, coste)

**CLASE**(**id_clase**, *id_profesor*, *id_pista*, fecha, hora_inicio, plazas_max, precio)

**INSCRIPCION_CLASE**(***id_cliente***, ***id_clase***, fecha_inscripcion)

**TORNEO**(**id_torneo**, nombre, tipo, fecha_inicio, precio_inscripcion)

**INSCRIPCION_TORNEO**(***id_cliente***, ***id_torneo***, fecha_inscripcion)

**EVENTO**(**id_evento**, nombre, tipo, fecha, aforo)

**ASISTENCIA_EVENTO**(***id_cliente***, ***id_evento***)

**PRODUCTO**(**id_producto**, nombre, precio, stock)

**VENTA**(**id_venta**, *id_cliente*, *id_empleado*, fecha, total)

**LINEA_VENTA**(***id_venta***, ***id_producto***, cantidad)

#### 2.5.2. Claves foráneas

| Tabla | Campo FK | Referencia | Obligatoria |
|---|---|---|---|
| USUARIO | id_rol | ROL(id_rol) | Sí |
| ADMINISTRADOR | id_usuario | USUARIO(id_usuario) | Sí |
| EMPLEADO | id_usuario | USUARIO(id_usuario) | Sí |
| PROFESOR | id_usuario | USUARIO(id_usuario) | Sí |
| CLIENTE | id_usuario | USUARIO(id_usuario) | Sí |
| CARNET | id_cliente | CLIENTE(id_cliente) | Sí |
| RESERVA | id_cliente | CLIENTE(id_cliente) | Sí |
| RESERVA | id_pista | PISTA(id_pista) | Sí |
| LISTA_ESPERA | id_cliente | CLIENTE(id_cliente) | Sí |
| MANTENIMIENTO | id_pista | PISTA(id_pista) | Sí |
| CLASE | id_profesor | PROFESOR(id_profesor) | Sí |
| CLASE | id_pista | PISTA(id_pista) | Sí |
| INSCRIPCION_CLASE | id_cliente | CLIENTE(id_cliente) | Sí (parte de la PK) |
| INSCRIPCION_CLASE | id_clase | CLASE(id_clase) | Sí (parte de la PK) |
| INSCRIPCION_TORNEO | id_cliente | CLIENTE(id_cliente) | Sí (parte de la PK) |
| INSCRIPCION_TORNEO | id_torneo | TORNEO(id_torneo) | Sí (parte de la PK) |
| ASISTENCIA_EVENTO | id_cliente | CLIENTE(id_cliente) | Sí (parte de la PK) |
| ASISTENCIA_EVENTO | id_evento | EVENTO(id_evento) | Sí (parte de la PK) |
| VENTA | id_cliente | CLIENTE(id_cliente) | **No** (NULL = venta anónima) |
| VENTA | id_empleado | EMPLEADO(id_empleado) | Sí |
| LINEA_VENTA | id_venta | VENTA(id_venta) | Sí (parte de la PK) |
| LINEA_VENTA | id_producto | PRODUCTO(id_producto) | Sí (parte de la PK) |

#### 2.5.3. Restricciones adicionales

- **UNIQUE** en `USUARIO.nombre_usuario`, `USUARIO.email` y `ROL.nombre`.
- **UNIQUE** en `id_usuario` de ADMINISTRADOR, EMPLEADO, PROFESOR y CLIENTE, para que cada usuario tenga como máximo un perfil (relación 1:0..1).
- **UNIQUE** en `dni` de ADMINISTRADOR, EMPLEADO, PROFESOR y CLIENTE.
- **UNIQUE** en `CARNET.id_cliente`, para que cada cliente tenga como máximo un carnet.
- **UNIQUE (id_pista, fecha, hora_inicio)** en RESERVA, para evitar dobles reservas exactas de una misma pista.
- **CHECK** `hora_fin > hora_inicio` en RESERVA.
- **CHECK** `plazas_max > 0` en CLASE, `stock >= 0` en PRODUCTO y `cantidad > 0` en LINEA_VENTA.
- **NOT NULL** en todas las claves foráneas marcadas como obligatorias.

### 2.6. Decisiones de diseño

- **Socio = cliente con carnet.** En vez de crear una entidad SOCIO aparte, el carnet es una entidad 1:0..1 con CLIENTE. Un cliente sin carnet es un cliente ocasional.
- **Cancelaciones de última hora.** Cuando una reserva pasa a estado "cancelada", se consulta `LISTA_ESPERA` para avisar a los clientes cuya franja coincida.
- **Usuarios y roles.** `USUARIO` guarda las credenciales y el rol. Cada tipo de persona (administrador, empleado, profesor y cliente) tiene su tabla con sus datos personales, enlazada con `USUARIO` mediante `id_usuario`.
- **Contraseñas.** El campo `password` debe guardar la contraseña cifrada (hash con bcrypt o Argon2), nunca en texto plano. Conviene definirlo como `VARCHAR(255)`.
- **Ventas.** Una venta la registra siempre un empleado. El cliente es opcional para permitir ventas anónimas en la cafetería.
- **Solapes de pista.** Una pista puede usarse en reservas y en clases. Para evitar solapes entre ambas, la aplicación debe comprobar la disponibilidad antes de crear una clase.
- **Fuera del alcance.** El modelo no incluye proveedores, pedidos, inversores, parejas de torneo ni partidos. Si se necesitan, pueden añadirse como ampliación.
