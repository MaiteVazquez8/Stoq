# Stoq

Sistema de gestión de stock diseñado para facilitar la administración y el control de productos de un negocio. Su objetivo es centralizar la información del inventario, mantener actualizadas las existencias y simplificar el registro de entradas y salidas de mercadería.

El sistema busca reducir los errores de los registros manuales, mejorar la organización de los productos y brindar información confiable para facilitar la toma de decisiones.

## Tecnologías

- Vue.js 3
- Vite
- Vue Router
- JavaScript
- CSS
- Supabase (PostgreSQL, Auth, RLS, funciones RPC)

El frontend está desarrollado con Vue.js 3 y Vite y consume datos reales de Supabase.

## Documentación de etapas

- `docs/documentacion/Stoq-Etapa 1.pdf` / `.docx` — Definición del sistema
- `docs/documentacion/Stoq-Etapa 2.pdf` / `.docx` — Requerimientos funcionales y no funcionales
- `docs/documentacion/Stoq-Etapa 3.docx` — Reglas de negocio, entidades y procesos
- `docs/documentacion/Stoq-Etapa 4.pdf` / `.docx` — Diseño, mapa de navegación e identidad visual
- `docs/documentacion/Stoq-Etapa 5.md` — Integración con Supabase, pruebas y seguimiento (esta etapa)

## Manual de marca y logotipos

- `docs/marketing/Stoq - Manual de marca.pdf`
- `docs/marketing/logos/` — Variantes del logotipo de Stoq.

## Mocks de pantalla

- `Mocks/` — Capturas de referencia de las pantallas diseñadas (inicio, login, panel, productos, movimientos, inventario, etc.).

## Estructura del repositorio

| Carpeta | Finalidad |
|---------|-----------|
| `frontend/` | Aplicación frontend con Vue.js 3, Vite y Vue Router. Véase `frontend/README.md` para instrucciones de instalación y uso. |
| `frontend/scripts/` | Migración inicial de la base de datos (`db.sql`), datos de prueba (`seed.sql`) y verificación de integración (`verificar.mjs`). |
| `docs/documentacion/` | Documentación de las etapas del proyecto. |
| `docs/marketing/` | Manual de marca y recursos del logotipo. |
| `Mocks/` | Capturas de referencia de las interfaces. |

## Cómo poner en marcha el frontend

Desde la carpeta `frontend`:

```bash
npm install
npm run dev
```

La aplicación estará disponible en `http://localhost:5173` (o el puerto que indique Vite).

Para correr las pruebas unitarias:

```bash
npm test
```

## Configuración de Supabase

1. El esquema completo (tablas, RLS, triggers, funciones RPC y vistas) vive en `frontend/scripts/db.sql`.
2. Los datos de prueba del catálogo «Casa Nube» viven en `frontend/scripts/seed.sql`.
3. El frontend usa un archivo `frontend/.env` (no se versiona) con:

   ```
   VITE_SUPABASE_URL=https://<proyecto>.supabase.co
   VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...
   ```

4. Las credenciales de acceso pertenecen a Supabase Auth. La app nunca maneja contraseñas en sus propias tablas.

Instrucciones completas, incluida la creación de las cuentas de prueba y la verificación de integración, están en `frontend/README.md` y en `docs/documentacion/Stoq-Etapa 5.md`.

## Datos de prueba

El catálogo sembrado (`frontend/scripts/seed.sql`) corresponde al negocio ficticio «Casa Nube»: 8 productos, 4 categorías y 14 movimientos históricos coherentes con las existencias. Existen dos cuentas de prueba en Supabase Auth (administradora y operadora); sus contraseñas no se versionan y se entregan por separado.

## Estado verificado

- `npm test` — 26/26 pruebas unitarias aprobadas.
- `node scripts/verificar.mjs` — 10/10 comprobaciones de integración superadas contra Supabase (RLS, RPC atómica, unicidad, historial).
- `npm run build` — build de producción correcto.
- Procesos de entrada y salida de mercadería verificados end-to-end desde la interfaz.
- Informes (RF12) y proveedores/reposiciones (RF13) verificados en vivo: permisos admin-only, reglas de negocio (no se puede eliminar proveedor con reposiciones), y widget de existencias con valor estimado.
- 0 errores de consola en las nuevas vistas; la sesión del operador no accede a rutas admin.


## Diseño en Figma

Podés consultar el diseño y la interfaz del sistema en el siguiente enlace:

[Ver diseño de Stoq en Figma](https://www.figma.com/design/iSDtsI47gxIwEYSYyJwwHt/Stoq?node-id=0-1&t=I7LeXXKhbwu6eyKQ-1)

## Objetivo

Ofrecer una herramienta sencilla, organizada y eficiente para gestionar inventarios de manera digital.
