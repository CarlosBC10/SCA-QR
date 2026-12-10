# SCA-QR | Sistema de Control de Accesos mediante QR

[![Estado: En operación](https://img.shields.io/badge/Estado-En%20operaci%C3%B3n-198754?style=flat-square)](#resumen)
[![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=flat-square&logo=php&logoColor=white)](#tecnologías)
[![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white)](#tecnologías)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&logo=mysql&logoColor=white)](#tecnologías)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](#tecnologías)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)](#tecnologías)

SCA-QR es una aplicación web desarrollada para gestionar el acceso de empleados, visitantes y contratistas a instalaciones industriales mediante códigos QR.

El proyecto nació de necesidades reales de operación: validar quién puede ingresar, controlar permisos entre plantas, registrar entradas y salidas y facilitar el trabajo del personal de vigilancia.

Actualmente se encuentra implementado en un entorno industrial de tres plantas.

[Resumen](#resumen) · [Mi participación](#mi-participación) · [Funcionalidades](#funcionalidades) · [Reglas de negocio](#reglas-de-negocio) · [Arquitectura](#arquitectura) · [Tecnologías](#tecnologías) · [Uso de IA](#desarrollo-asistido-por-ia)

---

## Resumen

| Campo | Detalle |
| :--- | :--- |
| **Estado** | En operación |
| **Implementación** | 3 plantas industriales |
| **Alcance** | Aproximadamente 2,500 empleados contemplados en la operación\* |
| **Roles** | 5 perfiles principales |
| **Backend** | Laravel |
| **Despliegue** | Ubuntu Server |
| **Mi participación** | Desarrollador principal |

<sub>\*Es una cifra estimada que puede variar por la rotación de personal. No representa usuarios simultáneos ni incluye visitantes y contratistas.</sub>

### ¿Qué hace SCA-QR?

Cada vez que una persona presenta su credencial, el sistema consulta su información y evalúa si puede realizar el movimiento solicitado.

No se trata únicamente de leer un código QR. También se consideran aspectos como la planta a la que pertenece la persona, sus permisos, el horario, la vigencia de su autorización y si corresponde registrar una entrada o una salida.

La aplicación se divide en tres interfaces principales:

- **Panel web:** permite gestionar solicitudes, autorizaciones, usuarios y consultas.
- **Kiosko de acceso:** utiliza una cámara para leer las credenciales QR en los puntos de entrada y salida.
- **Panel de vigilancia:** permite atender revisiones, registrar justificaciones y consultar las personas que se encuentran dentro de las instalaciones.

---

## Mi participación

Fui el desarrollador principal del proyecto. Participé desde las primeras reuniones para conocer las necesidades de la operación hasta el desarrollo, puesta en marcha y capacitación de los usuarios.

Entre mis responsabilidades estuvieron:

- Reunirme con usuarios y responsables de la operación para conocer sus necesidades.
- Analizar requerimientos y proponer soluciones.
- Presentar propuestas y realizar ajustes a partir de la retroalimentación recibida.
- Definir el funcionamiento de los módulos y las reglas de negocio.
- Desarrollar e integrar las funcionalidades de la aplicación.
- Conectar el sistema con una fuente de información de personal existente.
- Documentar el funcionamiento y los procesos.
- Preparar el entorno de despliegue en Ubuntu Server.
- Capacitar a los usuarios que operarían el sistema.

Durante el desarrollo utilizamos prácticas de Scrum y Extreme Programming (XP), incluyendo reuniones diarias para revisar avances, resolver dudas, comunicar necesidades y acordar mejoras.

---

## Funcionalidades

| Módulo | Funcionalidades |
| :--- | :--- |
| **Accesos QR** | Lectura de credenciales, validación de autorizaciones y registro de entradas y salidas. |
| **Solicitudes** | Pases de salida, permisos de entrada, movimientos entre plantas y solicitudes de visita. |
| **Visitantes y contratistas** | Generación de credenciales QR, vigencias definidas o indefinidas para contratistas, descarga de documentos e invalidación de autorizaciones. |
| **Aprobaciones** | Revisión de solicitudes individuales y grupales, con flujos según el rol y la planta correspondiente. |
| **Kiosko** | Lectura de códigos QR mediante cámara y comunicación con el backend para validar cada movimiento. |
| **Vigilancia** | Atención de eventos pendientes, justificaciones, incidencias de horario y consulta de personas. |
| **Personas dentro** | Seguimiento de las entradas y salidas para consultar quién permanece en las instalaciones. |
| **Bitácora** | Historial de movimientos, resultados de validación y motivos de denegación o revisión. |
| **Administración** | Gestión de usuarios, roles y parámetros operativos. |

Una diferencia importante entre las credenciales: los QR de empleados son generados por un sistema externo. SCA-QR utiliza la información disponible para validarlos. En cambio, los códigos de visitantes y contratistas se generan directamente desde la aplicación.

## Reglas de negocio

Una parte importante del desarrollo consistió en convertir situaciones de la operación en reglas que el sistema pudiera evaluar.

Algunos ejemplos:

| Regla | Comportamiento |
| :--- | :--- |
| **Acceso por planta** | El personal local tiene acceso a su planta asignada; el corporativo puede acceder a otras instalaciones según su clasificación. |
| **Permisos entre plantas** | Los movimientos requieren autorización y pueden involucrar a responsables de la planta de origen y destino. |
| **Horarios y turnos** | Se consideran los turnos y sus tolerancias. Los eventos fuera de horario pueden requerir justificación. |
| **Vigencia de permisos** | Las autorizaciones pueden expirar, cambiar de estado o invalidarse. |
| **Visitantes y contratistas** | Se aplican condiciones de acceso diferentes a las de los empleados y se controlan autorizaciones que puedan traslaparse en una misma planta. |
| **Solicitudes grupales** | Se permite gestionar autorizaciones para varias personas dentro de un mismo flujo. |
| **Revisiones de acceso** | Algunos eventos, incluidos los derivados de revisiones aleatorias, pasan al guardia para su resolución. |
| **Control de presencia** | Se registra quién entra y quién sale. Una persona que ya está dentro puede registrar su salida aunque su autorización haya vencido. |

## Roles

| Rol | Función |
| :--- | :--- |
| **Superadmin** | Administración global de usuarios, roles y configuración. |
| **Admin** | Administración y supervisión dentro de su ámbito. |
| **Aprobador** | Revisión y autorización de solicitudes según su responsabilidad y planta. |
| **Empleado** | Creación y consulta de solicitudes relacionadas con sus accesos. |
| **Guardia** | Validación de credenciales y atención de eventos en los puntos de acceso. |

Cada rol tiene permisos y acceso a información de acuerdo con sus responsabilidades.

---

## Arquitectura

SCA-QR está desarrollada como una aplicación web en Laravel. Sus módulos comparten el mismo backend y se organizan mediante controladores, servicios, modelos Eloquent, middleware y vistas Blade.

La aplicación trabaja con dos fuentes de información:

- **Base de datos de SCA-QR:** almacena las solicitudes, autorizaciones, movimientos y demás información operativa.
- **Fuente de información del personal:** proporciona los datos necesarios para identificar y validar a los empleados.

### Estructura general

```mermaid
flowchart TB
    subgraph Interfaces["Interfaces de usuario"]
        A["Panel web"]
        B["Kiosko QR"]
        C["Panel de vigilancia"]
    end

    subgraph Aplicacion["Aplicación Laravel"]
        D["Rutas y middleware"]
        E["Controladores"]
        F["Servicios y reglas de negocio"]
        G["Modelos Eloquent"]
    end

    subgraph Datos["Fuentes de información"]
        H[("Base de datos SCA-QR")]
        I[("Información del personal")]
    end

    subgraph Servicios["Funciones complementarias"]
        J["Generación de QR y documentos"]
        K["Notificaciones y correo"]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    G --> I
    F --> J
    F --> K
```

### Proceso de validación de acceso

```mermaid
flowchart TD
    A["Presentación de credencial QR"] --> B["Lectura en el kiosko"]
    B --> C["Validación en el backend"]
    C --> D{"Tipo de credencial"}

    D -->|"Empleado"| E["Consulta de información del personal"]
    D -->|"Visitante o contratista"| F["Consulta de credencial"]

    E --> G["Evaluación de reglas de acceso"]
    F --> G

    G --> H{"Resultado"}

    H -->|"Autorizado"| I["Registro del movimiento"]
    H -->|"Denegado"| J["Registro del motivo"]
    H -->|"Revisión"| K["Atención por vigilancia"]

    K --> L{"Resolución del guardia"}
    L -->|"Autorizar"| I
    L -->|"Denegar"| J

    I --> M["Actualización de presencia"]
    J --> N["Resultado de validación"]
    M --> N
```

---

## Tecnologías

| Área | Herramientas |
| :--- | :--- |
| **Backend** | PHP 8.3, Laravel 13, Eloquent ORM, Form Requests y Middleware |
| **Frontend** | Blade, Tailwind CSS 4, JavaScript y Vite 8 |
| **Lectura QR** | BarcodeDetector y jsQR como alternativa |
| **Base de datos** | MySQL e integración con una fuente de información de personal existente |
| **Documentos** | SimpleSoftwareIO QR Code y Spatie Browsershot con Chrome headless |
| **Herramientas de desarrollo** | Composer, NPM, Git y GitHub |
| **Servidor** | Ubuntu Server |

<sub>Las versiones mostradas corresponden a las restricciones declaradas en los archivos de dependencias del proyecto. Las versiones instaladas pueden variar entre entornos.</sub>

---

## Desarrollo asistido por IA

Durante el desarrollo utilicé ChatGPT, DeepSeek y Z.AI como herramientas de apoyo para distintas tareas:

- Generación y modificación de código.
- Análisis de código existente y depuración de errores.
- Evaluación de alternativas técnicas.
- Refinamiento de reglas de negocio y lógica de funcionamiento.
- Diseño de interfaces y documentación.

La IA fue un apoyo durante el proceso, pero los requerimientos, las prioridades, las decisiones funcionales y técnicas, así como la revisión, integración y validación de las soluciones, estuvieron bajo mi responsabilidad.

## Validación operativa

El sistema fue revisado con los involucrados en la operación. Sus funcionalidades se ajustaron a partir de la retroalimentación recibida y de las necesidades identificadas durante su implementación en un entorno industrial real.

---

## Implementación

SCA-QR se encuentra implementado en tres plantas industriales y contempla aproximadamente 2,500 empleados dentro de su alcance operativo.

Su desarrollo permitió digitalizar y centralizar procesos de control de acceso que anteriormente dependían de registros manuales, facilitando:

- La consulta de autorizaciones.
- El seguimiento de entradas y salidas.
- La gestión de permisos y visitantes.
- La atención de incidencias por parte del personal de vigilancia.
- La consulta del historial de movimientos.

Este repositorio se presenta como muestra técnica del proyecto. Su ejecución requiere las conexiones y fuentes de información propias del entorno donde fue implementado; no es una distribución lista para instalar.

Autor: Carlos Blanco · [github.com/CarlosBC10](https://github.com/CarlosBC10)
