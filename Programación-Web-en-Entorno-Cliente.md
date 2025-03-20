**Especificación de Requisitos para la Implementación del Entorno Cliente en Angular 16+**
==========================================================================================

**1\. Introducción**
--------------------

El objetivo de este proyecto es desarrollar la parte cliente de una aplicación web utilizando el framework **Angular** o cualquier otro entorno visto en la empresa.

Este documento especifica los requisitos mínimos que deben cumplirse y los requisitos adicionales para obtener una calificación superior.

* * * * *

**2\. Requisitos Mínimos**

--------------------------

### **2.1. Estructura y Configuración del Proyecto**

-   Se debe usar **Angular CLI 16+**.

-   Se empleará el **sistema de construcción propio de Angular** (esbuild o webpack según la versión).

### **2.2. Gestión de Rutas y Navegación**

-   Uso del **módulo de routing** (`RouterModule`) con navegación entre componentes.

-   **No es necesario implementar lazy loading**, ya que no se ha visto en clase.

### **2.3. Comunicación entre Componentes**

-   Se recomienda el uso de **Observables**, pero en función del tipo de comunicación, se podrán emplear **decoradores (`@Input()`, `@Output()`)**.

### **2.4. Consumo de API REST**

-   Uso de **HttpClientModule** para realizar peticiones a la API.

-   El consumo de API debe permitir **rellenar automáticamente los contenidos de la aplicación** para facilitar su prueba.

### **2.5. Almacenamiento y persistencia de datos**

-   Uso de **LocalStorage y SessionStorage** para la gestión del acceso mediante **tokens de autenticación**.

-   Implementación de **IndexedDB** con la librería **idx** si se requiere almacenamiento estructurado adicional.

-   **Conexión con API implementada en PHP o Flask (Python)** para la gestión de datos en una **base de datos MySQL**.

### **2.6. Despliegue y Documentación**

-   El **cliente** se desplegará en **GitHub Pages o Netlify**, conectándose a la API mediante **HttpClient** en una arquitectura **CSR (Client Side Rendering)**.

* * * * *

**3\. Requisitos Adicionales (Para un Desarrollo en Angular Moderno 17, 18, 19)**

---------------------------------------------------------------------------------

### **3.1. Uso de Angular Moderno**

-   Se permite el uso de **Angular 17, 18 o 19**, aunque **no se ha visto en clase**.

-   Se recomendó un curso con un **CRUD de personajes de Marvel**, similar al realizado en clase con **Dragon Ball Z**.

### **3.2. Optimización de Estado y Reactividad**

-   Se han visto **Decoradores (`@Input`, `@Output`) y Observables**.

-   Se podrá optar por **Señales (Signals)** en Angular 17+ para optimizar el código.

### **3.3. Uso de Material Design o Componentes UI Avanzados**

-   En clase se ha usado **Bootstrap**.

-   Se recomienda investigar **Material Design o PrimeNG** para mejorar la interfaz gráfica.

### **3.4. Persistencia y Seguridad Avanzadas**

-   Se han trabajado **Cookies, LocalStorage, SessionStorage e IndexedDB**.

-   Se ha implementado **conexión con API en PHP o Flask (Python)** para gestionar una **base de datos MySQL**.