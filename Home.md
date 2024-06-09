# Bienvenido a LinkLearn

Esta API ha sido desarrollada en Spring Boot para una aplicación Android. Proporciona funcionalidades para ver los anuncios de clases particulares, hacer operaciones CRUD con ellos, buscar entre todos los existentes y autenticación.

## Descripción General
- **Operaciones CRUD**: Cada usuario puede tanto crear como modificar o eliminar en la base de datos sus propios anuncios de clases particulares.
- **Visualización de anuncios**: Cada usuario puede visualizar todos los anuncios de clases particulares que se encuentran en la base de datos.
- **Búsqueda**: Cuenta con un método para que cada usuario pueda buscar los anuncios relacionadas con la temática deseada.
- **Autenticación**: Implementa autenticación basada en JWT (JSON Web Tokens) para asegurar que solo usuarios autenticados puedan acceder a ciertas funcionalidades. Además, proporciona mecanismos para el registro y login de usuarios.

## Tecnologías Utilizadas
- **Spring Boot**: Framework utilizado para construir la api. Proporciona un desarrollo rápido y sencillo de aplicaciones Java.
- **Hibernate/JPA**: Utilizado para la persistencia de datos y el manejo de la base de datos MySql.
- **JWT (JSON Web Tokens)**: Usado para la autenticación segura de los usuarios.
- **Maven**: Herramienta de gestión de proyectos y dependencias.

## Arquitectura

La arquitectura de esta API sigue el patrón de diseño de capas, lo que mejora la modularidad y facilita el mantenimiento del código. Las principales capas son:

- **Controladores**: Gestionan las solicitudes HTTP y responden con datos JSON.
- **Servicios**: Contienen la lógica de negocio y coordinan las operaciones entre los controladores y los repositorios.
- **Repositorios**: Interactúan directamente con la base de datos para realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar).

## Uso Esperado

Esta API está destinada a ser consumida por la aplicación móvil de mi TFG, que requiere de un backend robusto para poder gestionar todo lo relacionado con los anuncios de clases particulares. La integración con la App se realiza a través de solicitudes HTTP estándar utilizando JSON como formato de intercambio de datos.

