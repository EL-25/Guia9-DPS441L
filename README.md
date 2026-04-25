# API REST - Sistema de Gestión de Usuarios (DPS441 Guía 9)

Esta es una API REST profesional desarrollada con **Node.js** y el framework **Express**, diseñada para gestionar la persistencia de usuarios en una base de datos **MySQL**. El proyecto implementa una arquitectura de capas clara (Controladores, Modelos, Rutas y Helpers) y aplica estándares modernos de seguridad para entornos de producción.

## 🛠️ Tecnologías y Herramientas

* **Entorno de ejecución:** [Node.js](https://nodejs.org/) (v20+).
* **Framework Web:** [Express 5](https://expressjs.com/).
* **Base de Datos:** [MySQL](https://www.mysql.com/) con el driver `mysql2`.
* **Seguridad y Middleware:**
    * **Helmet:** Configuración de cabeceras HTTP seguras.
    * **CORS:** Control de acceso de recursos cruzados.
    * **Express-rate-limit:** Protección contra ataques de fuerza bruta y DoS.
    * **Dotenv:** Gestión de variables de entorno para configuración segura.
    * **Morgan:** Logger de solicitudes HTTP para depuración.

## 🏗️ Arquitectura del Proyecto

El código está organizado siguiendo el patrón de diseño de **Separación de Responsabilidades**:

* **`/src/config`**: Gestión de la conexión centralizada a la base de datos y carga de variables de entorno.
* **`/src/controllers`**: Lógica de control de flujo, validación de parámetros y gestión de respuestas HTTP.
* **`/src/models`**: Abstracción de la base de datos y ejecución de consultas SQL (CRUD).
* **`/src/routes`**: Definición y versionamiento de los puntos de entrada (endpoints) de la API.
* **`/src/helpers`**: Estandarización de las respuestas del servidor para asegurar una estructura JSON consistente.

## 🔒 Seguridad e Integridad de Datos

* **Validación Robusta:** Implementación de validaciones en el controlador para asegurar que los datos de usuario cumplan con formatos específicos antes de interactuar con la base de datos.
* **Manejo de Errores:** Middleware global para la captura de excepciones y gestión de rutas no encontradas (404), evitando fugas de información del servidor.
* **Persistencia Atómica:** Estructura de tabla optimizada con campos para identificación única, nombres de usuario y contraseñas protegidas.
