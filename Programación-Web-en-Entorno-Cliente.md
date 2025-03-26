
**Especificación de Requisitos para la Implementación del Entorno Cliente**
==========================================================================================
# Turno de Mañana
**1\. Introducción**
--------------------

El objetivo de este proyecto es desarrollar la parte cliente de una aplicación web utilizando **Angular** o cualquier otro famework o librería vista en la fase DUAL y de FCT. 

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

### **2.3. Autenticación y Seguridad**

-   Implementación de **login** y **registro de usuarios**.
-   Uso de **Token** almacenado en **LocalStorage** o **SessionStorage**.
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
-   **Conexión con API implementada en PHP** para gestión de una base de datos en **MySQL**.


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
    -   **Conexión con API implementada en Flask (Python)** para gestión de una base de datos en **MySQL**.

### **3.5. Automatización del Despliegue**

-   **No se ha visto en clase** y pertenece al módulo de Despliegue de Aplicaciones Web, por lo que **no es necesario**.

# Turno de Tarde
TBC