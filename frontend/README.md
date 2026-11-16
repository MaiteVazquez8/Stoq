# Stoq · Frontend

Stoq es un sistema de gestión de stock para pequeños emprendimientos. Esta aplicación permite administrar productos y categorías con datos reales persistidos en Supabase, registrar entradas y salidas de mercadería de forma atómica y consultar el historial de movimientos.

## Objetivo

Centralizar la información del inventario, mantener actualizadas las existencias y simplificar el registro de entradas y salidas de mercadería. Está diseñado para reducir errores de registros manuales y brindar información confiable para la toma de decisiones.

## Tecnologías utilizadas

- [Vue.js 3](https://vuejs.org/) — Framework progresivo de interfaces.
- [Vite](https://vitejs.dev/) — Herramienta de construcción y servidor de desarrollo.
- [Vue Router](https://router.vuejs.org/) — Navegación entre vistas.
- [@supabase/supabase-js](https://github.com/supabase/supabase-js) — Cliente de Supabase (Auth, PostgREST, RPC).
- JavaScript (estándar del proyecto).
- CSS (estilos globales con variables de diseño, tipografía Roboto y tema claro/oscuro).
- [Vitest](https://vitest.dev/) — Pruebas unitarias.

## Cómo instalar las dependencias

Desde la carpeta `frontend`:

```bash
npm install
```

## Configuración del entorno

Copiá `.env.example` a `.env` (o creá `.env`) con las credenciales **públicas** del proyecto Supabase cliente:

```
VITE_SUPABASE_URL=https://<proyecto>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_...
```

Solo se usan las credenciales públicas del cliente. Nunca se guardan la `service_role` ni contraseñas en este archivo.

## Migración de la base de datos

Los scripts viven en `frontend/scripts/`:

| Script | Qué hace |
|--------|----------|
| `db.sql` | Migración inicial: tablas, índices, RLS, triggers (perfil automático al registrarse en Auth, `updated_at`, protección de categorías con productos), RPC públicas con control de permisos (`registrar_movimiento`, `desactivar_producto`, `activar_producto`) y vistas. |
| `proveedores.sql` | Migración 2 (RF13): tablas `proveedores`, `reposiciones` y `reposicion_productos`, RLS solo admin, RPC fail-safe `eliminar_proveedor` y vista `vw_reposiciones_detalle`. |
| `seed.sql` | Datos de prueba coherentes con el catálogo «Casa Nube». Requiere que existan las cuentas de Auth. |
| `verificar.mjs` | Verificación de integración (RLS, RPC atómica, unicidad de SKU, historial). |

Orden de aplicación:

1. Aplicar `db.sql` (por ejemplo, pegándolo en el SQL Editor de Supabase con la base vacía).
2. Crear las cuentas de prueba en Supabase Auth (Authentication → Users → Add user):
   - `lucia@casanube.com.ar` — metadata `{ "nombre": "Lucía Ríos", "id_rol": 1 }` (Administrador)
   - `martin@casanube.com.ar` — metadata `{ "nombre": "Martín Sosa", "id_rol": 2 }` (Operador)

   El trigger `handle_new_user` crea los perfiles en `public.usuarios` automáticamente, con rol y estado activo.
3. Aplicar `seed.sql`.

## Cómo iniciar el proyecto en desarrollo

Desde la carpeta `frontend`:

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:5173` (o el puerto que indique Vite).

Para construir la versión de producción:

```bash
npm run build
```

Para previsualizar la build de producción:

```bash
npm run preview
```

## Pruebas

Pruebas unitarias (validaciones y cálculos derivados):

```bash
npm test
```

Verificación de integración contra la base real (requiere las cuentas de prueba):

```bash
set STOQ_ADMIN_EMAIL=lucia@casanube.com.ar
set STOQ_ADMIN_PASSWORD=<contraseña de prueba del administrador>
set STOQ_OPERADOR_EMAIL=martin@casanube.com.ar
set STOQ_OPERADOR_PASSWORD=<contraseña de prueba del operador>
node scripts/verificar.mjs
```

## Estructura de carpetas

| Carpeta | Finalidad |
|---------|-----------|
| `src/views/` | Vistas principales del sistema (inicio, login, panel, productos, movimientos, inventario, categorías). |
| `src/components/` | Componentes reutilizables separados por responsabilidades (`common/`, `layout/`, `products/`, `inventory/`). |
| `src/router/` | Configuración de Vue Router con las rutas y guardas por rol. |
| `src/data/` | Datos estáticos de marca (`business.js`). Ya no hay catálogos ni usuarios de prueba: viven en Supabase. |
| `src/assets/styles/` | Estilos globales, variables de color, tipografía y reglas compartidas. |
| `src/services/` | Capa de acceso a Supabase: `supabase.js` (cliente), `auth.js`, `products.js`, `categories.js`, `movements.js`, `analytics.js`, `store.js` (sesión, catálogos compartidos y tema). |
| `src/utils/` | Funciones de utilidad (validación de formularios, formato de fechas y cantidades, detección de móvil). |
| `test/` | Pruebas unitarias con Vitest. |
| `scripts/` | Migración, seed y verificación de integración. |

Las vistas consumen los servicios y el store; los componentes reciben props y emiten eventos; la comunicación con Supabase está centralizada en `src/services/`.

## Vistas implementadas

- **Inicio público (`/`)**: Presentación del producto, beneficios, vista previa ilustrativa y acceso al ingreso.
- **Inicio de sesión (`/ingresar`)**: Formulario con correo y contraseña, validaciones y recuperación de contraseña.
- **Panel principal (`/panel`)**: Resumen del inventario, indicadores (productos, unidades, stock bajo, agotados), gráficos de evolución y últimos movimientos.
- **Productos (`/productos`)**: Listado con búsqueda, filtros por categoría, estado de stock y estado del producto, ordenamiento configurable, paginación y acciones por producto.
- **Nuevo producto (`/productos/nuevo`)**: Formulario de alta con validación (solo administrador).
- **Editar producto (`/productos/:id/editar`)**: Formulario de edición con validación (solo administrador).
- **Detalle de producto (`/productos/:id`)**: Información del producto, stock, estado, evolución de existencias, movimientos recientes y baja lógica del producto (solo administrador).
- **Categorías (`/categorias`)**: Alta, edición, desactivación/reactivación y eliminación de categorías con control de productos asociados (solo administrador).
- **Proveedores (`/proveedores`)**: Alta, edición y eliminación de proveedores, con prevención de duplicados en la búsqueda de nombre (solo administrador).
- **Reposiciones (`/reposiciones`)**: Creación y seguimiento de reposiciones a proveedores, con detalle de productos esperados, edición mientras estén pendientes y marcado como recibidas (solo administrador).
- **Informes (`/informes`)**: KPIs del período (presets Hoy / 7 / 30 / 90 días / rango personalizado), gráfico entradas/salidas por día, productos y categorías con más movimiento, existencias por categoría con valor estimado e inventario total (solo administrador).
- **Registrar movimiento (`/movimientos/registrar`)**: Formulario para entradas y salidas con confirmación, validación de stock y previsualización.
- **Historial de movimientos (`/movimientos`)**: Listado con búsqueda, filtros por tipo, período (últimos 7 días, todo el historial o rango personalizado), responsable y orden, totales y paginación.
- **Seguimiento del inventario (`/inventario`)**: Existencias por categoría, productos que necesitan atención y evolución del stock.


## Componentes reutilizables

Se crearon los componentes reutilizables de la Etapa 4, entre los principales:

- `StatCard` — Tarjeta de indicador con etiqueta, valor y contexto.
- `PageHeader` — Encabezado de página con título, subtítulo y acciones.
- `Alert` — Mensaje de estado (info, éxito, error).
- `Button` — Botón con variantes, estado de carga y bloqueo.
- `Input` — Campo de formulario con etiqueta, error, ayuda y soporte para texto, select y textarea.
- `EmptyState` — Estado vacío con ícono, título, texto y acciones opcionales.
- `LoadingState` — Indicador de carga accesible para las vistas que consultan datos.
- `ConfirmModal` — Modal de confirmación con acciones de aceptar y cancelar.
- `Icon` — Familia única de íconos SVG de trazo.
- `Badge` — Etiqueta de estado de stock (suficiente, bajo, agotado).
- `Pagination` — Paginación de listados.
- `MovementTable` / `ProductTable` — Tablas de movimientos y productos (adaptables a móvil).
- `ProductRowActions` — Menú de acciones por fila de producto.
- `LineChart` / `BarChart` — Gráficos SVG de evolución y entradas/salidas.
- `AppLayout`, `AppSidebar`, `AppTopbar`, `AppMobileNav`, `AppFooter` — Estructura de navegación compartida.

## Roles y permisos

| Acción | Administrador | Operador |
|--------|---------------|----------|
| Iniciar/cerrar sesión | Sí | Sí |
| Consultar productos y existencias | Sí | Sí |
| Buscar y filtrar productos | Sí | Sí |
| Registrar productos | Sí | No |
| Modificar productos | Sí | No |
| Activar/desactivar productos | Sí | No |
| Administrar categorías | Sí | No |
| Administrar proveedores y reposiciones | Sí | No |
| Consultar informes y métricas | Sí | No |
| Registrar entradas y salidas | Sí | Sí |
| Definir stock mínimo | Sí (al guardar el producto) | No |
| Consultar historial | Sí | Sí |

La interfaz oculta las acciones restringidas según el rol, y Supabase las hace cumplir con políticas RLS: un operador no puede crear productos, modificar categorías ni ejecutar operaciones exclusivas del administrador, aun accediendo directamente a la API. El registro de movimientos solo es posible mediante el RPC `registrar_movimiento`, que valida en una única transacción que el stock alcance, actualiza existencias e inserta el movimiento.

## Reglas de negocio aplicadas

- Las cantidades de movimiento son enteros positivos (RN04).
- Las salidas no pueden superar el stock disponible: se validan en el cliente, en la RPC y por constraint (`stock_actual >= 0`) (RN05).
- El stock solo se modifica mediante movimientos; editar un producto nunca toca `stock_actual` (RN07).
- La actualización de stock y el registro del movimiento son atómicos (una sola transacción dentro del RPC) (RN08).
- Los movimientos confirmados son inmutables desde la aplicación (RN10).
- Si el stock queda por debajo del mínimo configurado, el sistema lo señala como «Stock bajo» (o «Agotado» en 0) (RN11).
- Los campos obligatorios se validan en el cliente y en la base (RN03, RN12).
- Los productos con movimientos no se eliminan físicamente: se desactivan (baja lógica) (RN10).

## Métricas y rendimiento

Las operaciones habituales se apoyan en la vista `vw_productos_resumen` (productos con categoría y estado de stock) y la vista `vw_movimientos_detalle` (movimientos con producto, responsable y saldo resultante), por lo que no hay joins desde el cliente. Los listados filtran del lado del servidor cuando el conjunto puede crecer (historial), y del lado del cliente para catálogos acotados.

## Diseño en Figma

El diseño visual de referencia está disponible en:

[Ver diseño de Stoq en Figma](https://www.figma.com/design/iSDtsI47gxIwEYSYyJwwHt/Stoq?node-id=0-1&t=I7LeXXKhbwu6eyKQ-1)

## Licencia

Proyecto académico — Sistema de gestión de stock Stoq.
