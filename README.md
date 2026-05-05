# Gestor de Gastos Personales

Este repositorio contiene la base para una aplicación web de gestión de gastos personales utilizando Supabase como backend (PostgreSQL) y un frontend en Angular.

Estructura principal
- migrations/: scripts SQL de migración para crear/alterar el esquema de la base de datos.
- webpage/: proyecto Angular (frontend) para la aplicación.
- TASK.md: listado de tareas para el desarrollo, en formato específico que solicitaste.

Decisiones clave ya acordadas
- Multiusuario: un usuario puede tener varias cuentas; las cuentas no pueden ser compartidas entre usuarios.
- Moneda: MXN por defecto; currency_code se guarda por cuenta.
- Zona horaria: America/Mexico_City, configurable a nivel de app.
- Recurrencias: se fusionan en una sola tabla recurring_transactions y se crean transacciones en transactions cuando corresponda. La categoría es obligatoria para todas las transacciones (incluidas las recurrentes).
- Reporting: por ahora se gestiona en la página (no se crean vistas/funciones de DB); se pueden añadir más adelante si se desea.

Migraciones iniciales
- migrations/001_create_accounts.sql
- migrations/002_create_categories.sql
- migrations/003_create_transactions.sql
- migrations/004_create_recurring_transactions.sql
- migrations/005_create_readme_placeholder.sql (placeholder para mantener la secuencia)

Cómo empezar (alto nivel)
- Instalar dependencias de la parte frontend (Angular) y del backend (Supabase).
- Configurar el proyecto de Supabase (DB, Auth) y ejecutar las migraciones en la base de datos de pruebas o de producción.
- Desarrollar el frontend en la carpeta webpage y conectarlo con Supabase mediante su cliente JS.

Notas
- Este README es un punto de partida. Se recomienda expandir con instrucciones de desarrollo, pruebas y despliegue cuando el proyecto avance.
