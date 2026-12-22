# Postula

**Postula** es una aplicación web para organizar y dar seguimiento a una búsqueda de empleo de forma centralizada, permitiendo gestionar empresas, vacantes, postulaciones, entrevistas y notas en un solo lugar.

Estado: definiendo historias

## Problema que resuelve

Durante una búsqueda de empleo es fácil perder el control de a qué empresas te postulaste, en qué estado va cada proceso, cuándo son las entrevistas o qué apuntes tomaste cuando la información queda repartida entre hojas de cálculo, correos o notas sueltas. Postula reúne ese seguimiento para mantener la búsqueda ordenada y facilitar la preparación de entrevistas.

## Funcionalidades planeadas

### Definidas o en curso (con enlace al issue)

- [ ] [Registro de usuarios](https://github.com/ArqCary/postula/issues/1): Crear una cuenta en la plataforma e ingresar al sistema.
- [ ] [Inicio de sesión](https://github.com/ArqCary/postula/issues/2): Autenticarse con correo y contraseña para acceder a las funciones de usuario.
- [ ] [Recuperar contraseña](https://github.com/ArqCary/postula/issues/3): Solicitar recuperación de acceso mediante correo electrónico.
- [ ] [Restablecer contraseña](https://github.com/ArqCary/postula/issues/4): Definir una nueva contraseña desde el enlace de recuperación.
- [ ] [Épica — Módulo Dashboard de Postulaciones y Entrevistas](https://github.com/ArqCary/postula/issues/5): Centralizar seguimiento, agenda de entrevistas y métricas gráficas.
- [ ] [Dashboard — Acceso y estructura base](https://github.com/ArqCary/postula/issues/6): Ingresar al módulo y ver las secciones principales con estados de carga y error.
- [ ] [Dashboard — Agenda de entrevistas y detalle de postulación](https://github.com/ArqCary/postula/issues/7): Consultar entrevistas programadas y datos de la postulación asociada.
- [ ] [Dashboard — Sincronización con Google Calendar](https://github.com/ArqCary/postula/issues/8): Sincronizar los eventos de entrevista con Google Calendar.
- [ ] [Dashboard — Gráficos de búsquedas y postulaciones](https://github.com/ArqCary/postula/issues/9): Visualizar al menos tres tipos de gráficos con datos de búsquedas y postulaciones.

### Pendientes de crear o enlazar como issue

- [ ] Gestión de empresas (registrar y consultar empresas de interés)
- [ ] Gestión de vacantes (registrar vacantes y asociarlas a una empresa)
- [ ] Seguimiento de postulaciones y cambio de estado (registrar postulaciones y actualizar su avance)
- [ ] Notas de entrevistas (escribir y consultar apuntes de cada entrevista)

## Stack tecnológico

- **Lenguaje:** TypeScript
- **Frontend:** React
- **Backend:** Node.js, NestJS
- **Base de datos:** PostgreSQL

## Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.
