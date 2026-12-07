# SCA-QR | Sistema de Control de Accesos mediante QR

<p align="center">
  <img src="https://img.shields.io/badge/Estado-En%20operación-198754?style=for-the-badge" alt="Estado: En operación"/>
  <img src="https://img.shields.io/badge/Despliegue-3%20plantas-0d6efd?style=for-the-badge" alt="Despliegue: 3 plantas"/>
  <img src="https://img.shields.io/badge/Alcance-~2%2C500%20empleados-6f42c1?style=for-the-badge" alt="Alcance aproximado: 2500 empleados"/>
</p>

<p align="center">
  <strong>Una solución web para administrar, validar y registrar el acceso de personal interno y externo a instalaciones industriales.</strong>
</p>

<p align="center">
  Digitalización de procesos · Validación QR · Gestión de autorizaciones · Trazabilidad de accesos
</p>

---

## Acerca del proyecto

SCA-QR es un sistema web desarrollado para fortalecer el control de acceso físico en instalaciones industriales, mediante la identificación con códigos QR, la gestión digital de autorizaciones y el registro de movimientos de entrada y salida.

El proyecto fue implementado en tres plantas, con un alcance aproximado de 2,500 empleados que utilizan el sistema para gestionar su acceso. Esta cifra puede variar debido a la rotación de personal y no contempla a visitantes, contratistas ni otras personas externas que también pueden ingresar mediante autorizaciones.

La solución sustituye procesos manuales por un flujo digital centralizado que permite conocer quién ingresa o sale, cuándo lo hace y bajo qué condiciones está autorizado.

Más allá de agilizar el registro de accesos, SCA-QR contribuye a fortalecer la seguridad e integridad de la operación, reducir el riesgo de ingresos no autorizados y mejorar la organización de los movimientos del personal y de personas externas.

## Impacto de la implementación

<p align="center">
  <img src="https://img.shields.io/badge/3-Plantas%20con%20despliegue-198754?style=for-the-badge" alt="3 plantas"/>
  <img src="https://img.shields.io/badge/~2%2C500-Empleados%20alcanzados-0d6efd?style=for-the-badge" alt="Aproximadamente 2500 empleados"/>
  <img src="https://img.shields.io/badge/QR-Validación%20digital-6f42c1?style=for-the-badge" alt="Validación QR"/>
</p>

### Resultados y beneficios operativos

| Área | Aportación |
| :--- | :--- |
| **Seguridad** | Fortalecimiento de los controles de acceso y reducción del riesgo de ingresos no autorizados. |
| **Control operativo** | Validación de entradas y salidas mediante reglas de negocio y autorizaciones. |
| **Gestión del personal** | Administración de permisos, pases de salida y movimientos entre plantas. |
| **Control de externos** | Registro y autorización de visitantes y contratistas mediante credenciales QR. |
| **Trazabilidad** | Historial digital de eventos para consulta, seguimiento y auditoría. |
| **Organización** | Centralización de procesos que anteriormente dependían de registros manuales. |
| **Supervisión** | Herramientas para guardias, aprobadores y administradores según sus responsabilidades. |

> «El alcance de aproximadamente 2,500 empleados representa el personal contemplado en la operación del sistema. No es una cifra de usuarios simultáneos ni una medición de reducción porcentual de incidentes.»

---

## ¿Qué problema resuelve?

En instalaciones industriales, controlar los movimientos de personal y visitantes requiere más que identificar a una persona en una entrada.

Es necesario determinar si tiene autorización, a qué instalación puede acceder, si cuenta con un permiso vigente y si su movimiento corresponde a las condiciones establecidas.

SCA-QR aborda estas necesidades mediante:

- Identificación digital del personal mediante QR.
- Validación de autorizaciones antes de permitir el acceso.
- Control de entradas y salidas.
- Gestión de permisos y solicitudes internas.
- Autorización de visitantes y contratistas.
- Registro y consulta de eventos de acceso.
- Atención de situaciones que requieren revisión del personal de seguridad.

## Funcionalidades principales

### 1. Validación de accesos mediante QR

- Lectura de códigos QR desde kioskos con cámara.
- Identificación de empleados y personas externas.
- Validación de credenciales contra las fuentes de información correspondientes.
- Determinación del tipo de movimiento: entrada o salida.
- Evaluación de permisos, vigencias y condiciones de acceso.
- Respuesta visual del resultado del escaneo.
- Registro de eventos autorizados, denegados o pendientes de revisión.

### 2. Gestión de solicitudes y permisos

El sistema contempla distintos escenarios operativos:

| Tipo de solicitud | Descripción |
| :--- | :--- |
| **Pase de salida** | Autoriza la salida temporal de un empleado durante su jornada. |
| **Permiso interplantas** | Gestiona traslados de empleados entre instalaciones. |
| **Permiso de entrada** | Administra autorizaciones específicas de ingreso. |
| **Visita** | Permite solicitar el acceso de personas externas. |
| **Contratista** | Gestiona autorizaciones de acceso para personal contratista. |

Las solicitudes cuentan con estados, vigencias y mecanismos de aprobación o rechazo.

### 3. Credenciales para personas externas

- Generación de códigos QR únicos para visitantes y contratistas.
- Creación de credenciales digitales.
- Descarga de credenciales en PDF e imagen.
- Envío de credenciales mediante correo electrónico.
- Control de vigencia y expiración.
- Invalidación de autorizaciones canceladas o vencidas.

Las credenciales de empleados se generan mediante un sistema externo; SCA-QR valida los códigos existentes, mientras que las credenciales para personas externas sí son generadas por la aplicación.

### 4. Aprobaciones y control de autorizaciones

- Bandejas de solicitudes pendientes.
- Aprobación y rechazo según el rol y la planta correspondiente.
- Flujo de aprobación en origen y destino para movimientos interplantas.
- Autorizaciones individuales y grupales.
- Aprobaciones parciales cuando corresponde.
- Cancelación y expiración de solicitudes.
- Notificaciones dentro de la aplicación y por correo electrónico.

### 5. Kiosko de acceso

Interfaz diseñada para operar en puntos de entrada y salida:

- Activación y operación por turno.
- Lectura de QR mediante cámara.
- Comunicación con el backend para validar cada escaneo.
- Presentación de resultados de autorización.
- Seguimiento de eventos pendientes.
- Integración con el panel de seguridad.

### 6. Panel del personal de seguridad

- Consulta de eventos pendientes.
- Resolución de revisiones de acceso.
- Registro de justificaciones.
- Atención de incidencias relacionadas con horarios.
- Búsqueda manual de personas cuando se requiere.
- Supervisión de personas dentro de las instalaciones.

### 7. Bitácora y trazabilidad

Cada evento de acceso genera información para su seguimiento:

- Persona identificada.
- Fecha y hora.
- Instalación correspondiente.
- Tipo de movimiento.
- Resultado de la validación.
- Guardia asociado al evento.
- Motivos de denegación o revisión, cuando corresponde.
- Relación con solicitudes y autorizaciones.

La bitácora permite consultar historiales, aplicar filtros y dar seguimiento a los movimientos registrados.

---

## Arquitectura general

SCA-QR utiliza una arquitectura web basada en Laravel, con separación de responsabilidades entre controladores, servicios de negocio, modelos y vistas.

La aplicación integra dos fuentes de información: su propia base de datos operativa y una base de datos existente que proporciona información del personal.

### Diagrama de arquitectura

```mermaid
flowchart TB
    subgraph CLIENTES["Interfaces de usuario"]
        EMP["Panel del empleado"]
        AP["Panel de aprobaciones"]
        ADM["Panel administrativo"]
        GUA["Panel del guardia"]
        KIO["Kiosko QR"]
    end

    subgraph APP["Aplicación SCA-QR"]
        WEB["Rutas y middleware"]
        CTRL["Controladores"]
        VALID["Validación de solicitudes"]
        SERV["Servicios de negocio"]
        MODEL["Modelos Eloquent"]
    end

    subgraph DATA["Fuentes de información"]
        SCA[("Base de datos operativa")]
        SITE[("Base de datos de personal")]
    end

    EMP --> WEB
    AP --> WEB
    ADM --> WEB
    GUA --> WEB
    KIO --> WEB

    WEB --> CTRL
    CTRL --> VALID
    VALID --> SERV
    SERV --> MODEL

    MODEL --> SCA
    MODEL --> SITE
```

### Flujo general de validación de acceso

```mermaid
flowchart TD
    A["Persona presenta su credencial QR"] --> B["Kiosko captura el código"]
    B --> C["Backend recibe el escaneo"]
    C --> D{"¿Tipo de credencial?"}

    D -->|"Empleado"| E["Consultar información del personal"]
    D -->|"Externo"| F["Consultar credencial temporal"]

    E --> G["Evaluar reglas de acceso"]
    F --> G

    G --> H{"Resultado de validación"}

    H -->|"Autorizado"| I["Registrar evento de acceso"]
    H -->|"Denegado"| J["Registrar motivo de denegación"]
    H -->|"Revisión"| K["Enviar evento al panel del guardia"]

    K --> L["Guardia revisa y resuelve"]
    L --> I

    I --> M["Actualizar información de presencia"]
    J --> N["Finalizar operación"]
    M --> O["Mostrar resultado en kiosko"]
    N --> O
```

---

## Reglas de negocio y control operativo

Una parte importante del desarrollo consistió en implementar reglas que contemplan situaciones reales de la operación industrial.

Entre ellas:

- Validación de acceso según clasificación y asignación de planta.
- Restricción de movimientos entre instalaciones cuando no existe autorización.
- Consideración de turnos y tolerancias de horario.
- Validación de vigencia de permisos y credenciales.
- Control de entradas y salidas para evitar inconsistencias en los registros.
- Gestión de solicitudes individuales y grupales.
- Prevención de autorizaciones externas traslapadas para una misma planta.
- Revisión aleatoria de accesos.
- Justificación de eventos fuera de horario.
- Resolución de eventos pendientes por parte del guardia.
- Conservación de la posibilidad de registrar la salida de una persona que ya se encuentra dentro, aun cuando su autorización haya vencido, conforme a las reglas del sistema.

Estas condiciones hacen que la solución no dependa únicamente de leer un QR, sino de evaluar el contexto y las autorizaciones asociadas a cada movimiento.

---

## Roles y niveles de acceso

El sistema implementa cinco perfiles principales:

| Rol | Responsabilidad |
| :--- | :--- |
| **Superadmin** | Administración global de usuarios, roles y configuración. |
| **Admin** | Supervisión y administración general de las operaciones. |
| **Aprobador** | Revisión y autorización de solicitudes según su ámbito de responsabilidad. |
| **Empleado** | Consulta y creación de solicitudes relacionadas con sus accesos. |
| **Guardia** | Validación de credenciales y atención de eventos en los puntos de acceso. |

Los permisos y la información disponible se delimitan de acuerdo con el rol y el alcance operativo correspondiente.

---

## Tecnologías utilizadas

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.3-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP"/>
  <img src="https://img.shields.io/badge/Laravel-13.8-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel"/>
  <img src="https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Blade-Templates-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Blade"/>
</p>

| Tecnología | Aplicación dentro del proyecto |
| :--- | :--- |
| **PHP 8.3** | Lenguaje principal del backend. |
| **Laravel 13.8** | Framework de aplicación, rutas, controladores, middleware y servicios. |
| **MySQL** | Persistencia de información operativa e integración con datos existentes. |
| **Eloquent ORM** | Acceso y gestión de modelos de datos. |
| **Blade** | Motor de plantillas para las interfaces web. |
| **JavaScript** | Interactividad, kiosko y comportamiento de las interfaces. |
| **Tailwind CSS 4** | Estilos y componentes visuales. |
| **Vite 8** | Compilación y administración de recursos frontend. |
| **SimpleSoftwareIO QR Code** | Generación de códigos QR. |
| **jsQR** | Procesamiento y lectura de códigos QR en el navegador. |
| **Browsershot** | Generación de credenciales imprimibles mediante Chrome headless. |
| **PHPUnit 12.5** | Herramientas de pruebas del entorno de desarrollo. |

---

## Organización técnica

De acuerdo con el inventario técnico de la versión V15, el proyecto cuenta con:

<p align="center">
  <img src="https://img.shields.io/badge/17-Controladores-0d6efd?style=for-the-badge" alt="17 controladores"/>
  <img src="https://img.shields.io/badge/21-Modelos%20Eloquent-198754?style=for-the-badge" alt="21 modelos"/>
  <img src="https://img.shields.io/badge/44-Vistas%20Blade-6f42c1?style=for-the-badge" alt="44 vistas"/>
  <img src="https://img.shields.io/badge/~15%2C400-Líneas%20PHP-343a40?style=for-the-badge" alt="15400 líneas PHP"/>
</p>

| Componente | Organización |
| :--- | :--- |
| **Controladores** | Gestión de solicitudes, escaneos, aprobaciones, usuarios y bitácora. |
| **Modelos** | Entidades operativas y modelos de consulta de información del personal. |
| **Servicios** | Reglas de acceso, presencia, configuración, credenciales y notificaciones. |
| **Form Requests** | Validación de datos de entrada. |
| **Middleware** | Control de roles, sesiones y restricciones de acceso. |
| **Vistas Blade** | Interfaces organizadas por módulo y perfil. |
| **Comandos de consola** | Expiración de solicitudes y verificación de integridad lógica de la bitácora. |
| **Tareas programadas** | Ejecución automática de procesos de mantenimiento. |

### Organización conceptual del código

```text
SCA-QR/
│
├── app/
│   ├── Console/
│   │   └── Commands/
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   └── Requests/
│   ├── Mail/
│   ├── Models/
│   │   └── Sitec/
│   └── Services/
│
├── config/
├── database/
│   ├── migrations/
│   └── seeders/
│
├── public/
│   ├── css/
│   └── js/
│
├── resources/
│   └── views/
│
├── routes/
│   ├── web.php
│   └── console.php
│
├── tests/
├── composer.json
└── package.json
```

*Estructura representativa basada en el inventario técnico documentado de V15.*

---

## Desarrollo y participación

**Responsable principal del desarrollo de SCA-QR.**

Mi participación abarcó el ciclo de vida del proyecto, desde el análisis de las necesidades operativas hasta la implementación y puesta en marcha.

### Responsabilidades desempeñadas

- Participación en reuniones con stakeholders y usuarios involucrados en la operación.
- Análisis de necesidades y levantamiento de requerimientos.
- Elaboración, presentación y refinamiento de propuestas de solución.
- Diseño e implementación de módulos funcionales.
- Desarrollo de reglas de negocio para escenarios reales de control de acceso.
- Integración con fuentes de información existentes.
- Diseño de flujos de autorización y validación.
- Documentación técnica y funcional.
- Capacitación a usuarios para la operación del sistema.
- Preparación del entorno y despliegue local sobre Ubuntu Server.

### Organización del trabajo

El desarrollo se llevó a cabo con un enfoque ágil, incorporando prácticas de Scrum y Extreme Programming (XP).

Se realizaron reuniones diarias (Daily Meetings) para compartir avances, comunicar decisiones, identificar necesidades, revisar mejoras y dar seguimiento a correcciones.

La colaboración con los involucrados permitió ajustar progresivamente la solución a las condiciones reales de operación.

---

## Despliegue e implementación

SCA-QR fue desplegado en un entorno local basado en Ubuntu Server, preparado para dar servicio a las instalaciones donde opera el sistema.

La implementación contempla:

- Aplicación web centralizada.
- Kioskos de acceso con cámara para lectura de QR.
- Paneles de administración y supervisión.
- Conexión con fuentes de información existentes.
- Operación en tres plantas.
- Procesos automatizados para expiración y mantenimiento de registros.

El despliegue implicó no solo desarrollar la aplicación, sino preparar el entorno de ejecución y acompañar su adopción mediante documentación y capacitación.

---

## Consideraciones de seguridad y confidencialidad

Por tratarse de una solución utilizada en un entorno industrial real, este repositorio de portafolio describe sus capacidades y arquitectura general sin publicar información operativa sensible.

Se omiten deliberadamente:

- Direcciones IP y datos de infraestructura.
- Credenciales, secretos y configuraciones privadas.
- Información personal de empleados.
- Estructuras internas sensibles de bases de datos.
- Rutas y detalles que puedan comprometer la operación.
- Nombres de instalaciones y datos internos de la organización.

---

## Aprendizajes y experiencia técnica

El desarrollo de SCA-QR representó una experiencia integral de ingeniería de software, al involucrar tanto decisiones técnicas como necesidades reales de negocio.

Entre los principales aprendizajes y áreas de experiencia se encuentran:

- Desarrollo de aplicaciones web con Laravel.
- Diseño de reglas de negocio y flujos de autorización.
- Integración con bases de datos existentes.
- Modelado y persistencia de información.
- Desarrollo de interfaces para distintos perfiles de usuario.
- Procesamiento de códigos QR desde el navegador.
- Automatización de procesos operativos.
- Despliegue de aplicaciones en Linux.
- Análisis de requerimientos y comunicación con stakeholders.
- Documentación, capacitación y acompañamiento a usuarios.

---

<p align="center">
  <strong>SCA-QR</strong>
  <br/>
  Tecnología aplicada a la seguridad, el control y la trazabilidad de operaciones.
</p>
