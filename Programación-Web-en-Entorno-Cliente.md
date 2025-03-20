**Especificación de Requisitos para la Implementación del Entorno Cliente en Angular 16+**
==========================================================================================

**1\. Introducción**
--------------------

El objetivo de este proyecto es desarrollar la parte cliente de una aplicación web utilizando **Angular 16+**. La aplicación debe cumplir con los requisitos funcionales, técnicos y de despliegue establecidos en la normativa del proyecto y en el módulo de **Despliegue de Aplicaciones Web**.

Este documento especifica los requisitos mínimos que deben cumplirse y los requisitos adicionales para obtener una calificación superior.

* * * * *

**2\. Requisitos Mínimos**
--------------------------

### **2.1. Estructura y Configuración del Proyecto**

-   El proyecto debe ser generado con **Angular CLI 16+**.
-   Se debe emplear **Git y GitHub** para el control de versiones, subiendo código actualizado semanalmente.
-   Se usará el **sistema de construcción propio de Angular** (esbuild o webpack según la versión).
-   Se requiere un **README** en GitHub con:
    -   Título y descripción del proyecto.
    -   Objetivos y tecnologías utilizadas.
    -   Bitácora de tareas realizadas por cada integrante.
    -   Bibliografía y enlaces a documentación de apoyo.

### **2.2. Gestión de Rutas y Navegación**

-   Uso del **módulo de routing** (`RouterModule`) con navegación entre componentes.
-   **No es necesario implementar lazy loading**, ya que no se ha visto en clase.

### **2.3. Autenticación y Seguridad**

-   Implementación de **login** y **registro de usuarios** con validación en la API (Flask o PHP).
-   Uso de **JWT Token** almacenado en **LocalStorage** o **SessionStorage**.
-   Implementación de un **módulo de administración** accesible solo por usuarios con rol de administrador.

### **2.4. Comunicación entre Componentes**

-   Preferiblemente se debe utilizar **Observables** para la comunicación entre componentes.
-   Dependiendo de la necesidad del componente y la estructura de comunicación, se podrán usar **decoradores** (`@Input()`, `@Output()`).

### **2.5. Consumo de API REST**

-   Uso de **HttpClientModule** para realizar peticiones a la API.
-   Implementación de **métodos GET, POST, PUT y DELETE** para gestionar datos desde el cliente.
-   El consumo de API se debe utilizar **para rellenar automáticamente los contenidos de la aplicación**, facilitando así su prueba.
-   Manejo de errores en las peticiones mediante `try...catch`.

### **2.6. Almacenamiento en el Navegador**

-   Uso de **LocalStorage y SessionStorage** para la gestión del acceso de usuarios con **tokens de autenticación**.
-   Implementación de **IndexedDB** con la librería **idx** para almacenamiento estructurado.

### **2.7. Programación Orientada a Objetos**

-   Uso de **clases y módulos** en TypeScript para estructurar el código de manera modular.
-   **No se ha visto en clase la implementación de estructuras de datos gestionadas con Programación Orientada a Objetos (POO)**.\
    Por lo tanto, no es obligatorio su uso en la aplicación.

### **2.8. Despliegue y Documentación**

-   Los alumnos deberán desplegar la aplicación cliente en **GitHub Pages o Netlify**, ya que se ha visto en clase.
-   La aplicación cliente se conectará a la API desplegada en un servidor, mediante **HttpClient**, aplicando una arquitectura **CSR (Client Side Rendering)**.\
    **(Nota: Esto es correcto. CSR implica que la renderización de la aplicación ocurre en el navegador y solo se solicita la información a la API cuando sea necesario).**
-   Se deberá documentar el proceso de despliegue en el **README**, incluyendo:
    -   Instrucciones detalladas para desplegar en **GitHub Pages o Netlify**.
    -   Capturas de pantalla o material multimedia explicativo.
    -   URL del despliegue.

* * * * *

**3\. Requisitos Adicionales (Para un Desarrollo en Angular Moderno 17, 18, 19)**
---------------------------------------------------------------------------------

Para aquellos alumnos que deseen una mayor calificación y profundizar en el desarrollo moderno con Angular, se establecen los siguientes requisitos adicionales:

### **3.1. Uso de Angular Moderno**

-   Implementación utilizando **Angular 17, 18 o 19**.
-   **No se ha visto en clase**, pero se recomendó un curso donde se desarrolla un **CRUD de personajes de Marvel**, similar al que se hizo en clase con **Dragon Ball Z**.

### **3.2. Optimización de Estado y Reactividad**

-   En clase se han visto **Decoradores (`@Input`, `@Output`) y Observables**.
    -   Se podrá optimizar el código migrando a **Señales (Signals)** en Angular 17+ si el alumno lo desea.

### **3.3. Uso de Material Design o Componentes UI Avanzados**

-   En clase se ha utilizado **Bootstrap**.
-   Se recomienda que los estudiantes investiguen **Material Design** o **PrimeNG** para mejorar la interfaz gráfica.

### **3.4. Persistencia y Seguridad Avanzadas**

-   En clase se han visto:
    -   **Cookies, LocalStorage, SessionStorage e IndexedDB**.
    -   **Conexión con API implementada en PHP y Flask (Python)** para gestión de una base de datos en **MySQL**.
-   Para una implementación más avanzada, se puede incluir **manejo de roles y permisos** en el backend.

### **3.5. Automatización del Despliegue**

-   **No se ha visto en clase** y pertenece al módulo de Despliegue de Aplicaciones Web, por lo que **no es necesario**.

* * * * *

**4\. Entrega y Evaluación**
----------------------------

### **4.1. Entrega**

Cada equipo deberá entregar:

1.  **Código fuente** en un **repositorio privado de GitHub**, con acceso al profesorado.

2.  **README documentado** con:

    -   Título, descripción y tecnologías utilizadas.
    -   Bitácora de tareas detallada.
    -   Instrucciones de despliegue en GitHub Pages o Netlify.
    -   Capturas de pantalla del funcionamiento.
    -   URL del despliegue.
    -   URL de la landing page de la aplicación.
3.  **Vídeo explicativo** subido a YouTube, Vimeo u otra plataforma, con:

    -   Introducción al proyecto y su funcionalidad.
    -   Explicación de la implementación técnica.
    -   Demostración de uso.
    -   Reflexión sobre dificultades y mejoras futuras.
4.  **Presentación en PDF** con:

    -   Nombre del proyecto.
    -   Objetivos y funcionalidades clave.
    -   Tecnologías utilizadas y su justificación.
    -   Reparto de tareas (si es un grupo).
    -   Dificultades encontradas y soluciones aplicadas.
    -   Posibles mejoras futuras.

### **4.2. Evaluación**

Se evaluará considerando:

-   **Correcto funcionamiento** de la aplicación.
-   **Estructura del código y uso de buenas prácticas** en Angular.
-   **Implementación de los requisitos mínimos** especificados.
-   **Cumplimiento de la documentación exigida** (README, tutorial, vídeo y presentación).
-   **Incorporación de requisitos adicionales** (si aplica).

**Nota:** Para poder presentar el proyecto, se deberá haber pasado por el **checkpoint obligatorio** en el que el equipo docente revisará el avance y sugerirá mejoras.