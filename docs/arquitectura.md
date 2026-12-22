# Arquitectura de IntegralVet

**Documento técnico de referencia del caso de estudio.**

Describe cómo está construido IntegralVet, qué decisiones sostienen su operación y qué queda pendiente de validar. Está pensado para lectores técnicos y para propietarios que quieran entender el nivel de ingeniería detrás del proyecto.

> El repositorio no contiene código fuente. Las rutas internas, credenciales, variables de entorno y detalles de infraestructura no se publican. Las capturas usan datos de demostración anonimizados.

---

## 1. Vista general

IntegralVet es un **monolito Laravel** con frontend Inertia/Vue. Una sola aplicación sirve dos experiencias:

- La **web pública** de la clínica.
- El **panel administrativo y el POS**, accesible en `/app`.

No hay una API SPA separada, microservicios, colas obligatorias ni una base de datos adicional para reportes. Esa simplicidad es deliberada: una clínica pequeña o mediana no necesita la complejidad operativa de una arquitectura distribuida.

```text
┌──────────────────────────────────────────────────────────────┐
│ Navegador / PWA                                              │
│                                                              │
│  Web pública          Panel administrativo / POS             │
│  Inertia + Vue        Inertia + Vue + TypeScript             │
│                                                              │
│  Service Worker: estáticos + pantalla offline                │
└──────────────────────────────┬───────────────────────────────┘
                               │ HTTPS
┌──────────────────────────────▼───────────────────────────────┐
│ Laravel 13 · PHP 8.3                                          │
│                                                              │
│  Rutas web y administrativas                                 │
│  Controladores + Form Requests                               │
│  Acciones de dominio transaccionales                         │
│  Permisos (Spatie) + Auditoría                               │
│  Integración de solo lectura con Recorvet                    │
│  Servidor MCP (Streamable HTTP + OAuth 2.0)                  │
│  Comprobantes internos                                       │
└──────────────────────────────┬───────────────────────────────┘
                               │
┌──────────────────────────────▼───────────────────────────────┐
│ MySQL 8 + almacenamiento de imágenes                         │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. Stack

| Capa | Tecnología | Versión de referencia |
|---|---|---|
| Backend | Laravel | 13 |
| Lenguaje | PHP | 8.3+ |
| Frontend | Inertia.js | 3 |
| UI | Vue | 3.5 |
| Tipado | TypeScript | 6 |
| Estilos | Tailwind CSS | 4 |
| Build | Vite | 8 |
| Base de datos | MySQL | 8 |
| Autenticación web | Sesiones Laravel + CSRF | Framework |
| OAuth para MCP | Laravel Passport | 13 |
| Roles y permisos | `spatie/laravel-permission` | 8 |
| MCP | `laravel/mcp` | 1.4 |
| Código de barras | `picqer/php-barcode-generator` | 3 |
| Iconografía | Lucide + SVG propios | — |
| Tipografía | Figtree e Inter, self-hosted | Fontsource |
| Pruebas | PHPUnit | 12 |
| PWA | Manifest + service worker propios | — |

---

## 3. Principios de diseño

1. **Una sola aplicación.** Web, panel, POS, pacientes, reportes y MCP comparten autenticación, reglas y datos.
2. **Reglas de negocio en el servidor.** La interfaz facilita la operación, pero no es la autoridad.
3. **Acciones de dominio.** Vender, abonar, reembolsar, anular, abrir caja, ajustar inventario o cargar una cuenta abierta se ejecutan con acciones reutilizables, no con lógica duplicada en controladores.
4. **Transacciones.** Las operaciones que afectan varias tablas se ejecutan dentro de una transacción.
5. **Idempotencia.** Una venta, un abono, un reembolso o una confirmación MCP no deben duplicarse por reintentos.
6. **Historia inmutable.** Los precios y costos aplicados a una venta no se recalculan cuando cambia el catálogo.
7. **Permisos en el servidor.** Cada endpoint y cada herramienta MCP vuelven a comprobar permisos.
8. **Auditoría transversal.** Las operaciones sensibles dejan rastro de usuario, fecha, acción y valores relevantes.
9. **Privacidad por diseño en la PWA.** El service worker no cachea respuestas autenticadas ni datos de negocio.
10. **Integración externa acotada.** Con Recorvet la relación es de solo lectura; con asistentes de IA se exponen herramientas concretas, nunca SQL libre.
11. **Simplicidad operativa.** Sin microservicios ni colas para el alcance actual.

---

## 4. Backend

### 4.1 Capas

- **Rutas:** separadas por experiencia (pública, autenticación, administrativa y MCP).
- **Controladores:** preparan datos para Inertia o responden JSON para el POS.
- **Form Requests:** validación y autorización de entrada.
- **Acciones de dominio:** transacciones de ventas, pagos, abonos, reembolsos, anulaciones, caja, inventario y cuentas abiertas.
- **Servicios:** reportes, cálculos financieros, importación/sincronización con Recorvet.
- **Modelos Eloquent:** relaciones, scopes y acceso a datos.
- **Soporte:** dinero en centavos, auditoría, reglas del negocio y configuración centralizada.

### 4.2 Acciones principales

| Acción | Responsabilidad |
|---|---|
| Preparar venta | Validar productos, precios, stock, cliente, pagos y caja sin registrar la venta. |
| Crear venta | Registrar venta, líneas, pagos, movimientos de caja e inventario en una transacción. |
| Reembolsar venta | Ajustar saldo, caja y stock según el alcance del reembolso. |
| Anular venta | Reembolsar lo pendiente, restaurar stock y marcar la venta como anulada. |
| Registrar abono | Actualizar cartera, estado de pago y caja cuando corresponde. |
| Abrir/cerrar caja | Controlar turno, movimientos, conteo y diferencia. |
| Ajustar inventario | Registrar entrada, salida, compra o ajuste con trazabilidad. |
| Guardar producto | Crear o editar producto y registrar el movimiento de stock inicial o el ajuste. |
| Cuenta abierta | Acumular cargos de hospitalización/cirugía, registrar anticipos y cerrar cobrando el saldo. |

Las acciones de venta y abono se comparten entre el POS y MCP. Esto evita que una venta creada por IA tenga reglas distintas de una venta creada por un cajero.

### 4.3 Dinero y cantidades

- Las operaciones internas usan **centavos enteros** para evitar errores de punto flotante.
- En base de datos, los importes se guardan como `decimal(15,2)`.
- Las cantidades son enteras para unidades de conteo y permiten decimales para kg, g, l y ml.

---

## 5. Modelo de datos

| Dominio | Entidades principales |
|---|---|
| Catálogo | Categorías, productos, ofertas, movimientos de inventario |
| Ventas | Ventas, líneas de venta, pagos, reembolsos y líneas de reembolso |
| Cartera | Pagos de cuentas por cobrar |
| Caja | Tiendas, cajas registradoras, turnos y movimientos de caja |
| Clientes y pacientes | Clientes, mascotas/pacientes y datos de crédito |
| Cuentas abiertas | Cuentas, cargos, anticipos |
| Recorvet | Conexión cifrada, enlaces de productos y datos importados de pacientes/tutores |
| Seguridad | Usuarios, roles, permisos, auditoría, configuración y secuencias |
| MCP | Conexiones OAuth, confirmaciones y llamadas a herramientas |

Relaciones clave:

- Una **venta** pertenece a un cliente opcional y a un usuario; tiene muchas **líneas** y muchos **pagos**.
- Cada línea conserva producto, descripción, cantidad, precio, costo y descuento históricos.
- Un **pago** pertenece a un método de pago y puede afectar caja.
- Un **abono** pertenece a una venta y actualiza su saldo.
- Un **movimiento de inventario** registra cantidad anterior, cantidad nueva, tipo, usuario y referencia.
- Un **movimiento de caja** registra importe firmado, tipo, usuario y referencia.
- Una **cuenta abierta** agrupa cargos y anticipos de un paciente.
- Productos y clientes con historial usan borrado lógico; no se eliminan físicamente registros que participan en ventas, pagos, abonos o movimientos.

Si un producto no tiene costo, la utilidad se marca como **N/D** y se excluye del cálculo de margen; no se asume un 100 %.

---

## 6. Transacciones, concurrencia e idempotencia

Una venta afecta como mínimo: venta, líneas, pagos, movimientos de caja, movimientos de inventario, secuencia del número de venta y auditoría. Todo se ejecuta dentro de una transacción: si falla un paso, no queda una venta a medias.

- Los productos se bloquean al validar y descontar stock.
- La apertura de caja se protege para evitar dos turnos abiertos simultáneos.
- El editor masivo calcula la diferencia contra el stock actual y bloquea las filas relevantes.
- Los reembolsos y anulaciones bloquean la venta y los productos involucrados.
- Ventas, abonos, reembolsos y confirmaciones MCP usan claves únicas; reintentar devuelve el resultado existente.
- La confirmación de una venta o abono MCP usa un token de un solo uso, ligado al usuario y a la credencial, con expiración.

---

## 7. Seguridad

### 7.1 Autenticación y sesiones

- Autenticación por sesión de Laravel, contraseñas hasheadas y protección CSRF.
- Usuarios activos/inactivos y cambio de contraseña con confirmación de la actual.
- Rate limiting en login, contacto y MCP.

### 7.2 Roles y permisos

Dos roles operativos:

- **Administrador:** configuración, usuarios, auditoría, reembolsos, anulaciones, crédito, descuentos altos y gestión de la integración MCP.
- **Operador:** operación diaria según permisos: POS, ventas, caja, productos, inventario, clientes, pacientes, cartera, reportes e integración MCP con su propia cuenta.

Los permisos se evalúan en el servidor. La interfaz oculta acciones, pero la decisión final siempre está en el backend.

### 7.3 Auditoría

Se auditan, entre otras: ventas, pagos, abonos, reembolsos, anulaciones, apertura y cierre de caja, movimientos de inventario, cambios de productos y costos, clientes, usuarios, roles, configuración y llamadas MCP. Las ventas con origen MCP se identifican como tales.

### 7.4 Protección de caja e inventario

- La caja se calcula desde movimientos, no desde un saldo editable.
- El cierre guarda conteo, esperado y diferencia.
- El inventario cambia mediante movimientos con antes/después.
- Los servicios no generan movimientos.
- El stock negativo está bloqueado por defecto.

### 7.5 Integración con Recorvet

- La conexión es de **solo lectura** hacia la historia clínica de la clínica.
- Las credenciales se guardan cifradas y nunca se muestran de vuelta completas.
- Si la sesión vence o Recorvet rechaza el inicio, la interfaz pide reconectar sin exponer la contraseña.
- La sincronización de tutores y pacientes se programa cada 5 minutos y una pasada diaria refresca estados y última visita.
- IntegralVet nunca crea ni modifica registros en Recorvet.

### 7.6 PWA

- El service worker tiene alcance `/app`.
- No cachea HTML autenticado ni respuestas con datos de clientes, ventas, comprobantes, reportes, caja, pacientes o MCP.
- Solo cachea recursos estáticos y la pantalla offline.
- Las escrituras y operaciones financieras requieren conexión.

### 7.7 Medidas por validar o documentar

| Medida | Estado |
|---|---|
| HTTPS y certificado válido | Pendiente de configuración |
| Copias de seguridad automáticas y restauración probada | Pendiente |
| Gestión de secretos y variables de entorno | Pendiente en el servidor |
| Monitoreo, alertas y retención de logs | Pendiente |
| Política de tratamiento de datos personales | Pendiente de autorización legal |
| 2FA para administradores | No implementado |
| CSP estricta | No implementada |
| Pruebas de carga y concurrencia en producción | Pendientes |
| Validación de impresora, lector y cajón | Pendiente |
| Facturación electrónica DIAN | No implementada |

---

## 8. Integración MCP

### 8.1 Componentes

- **Servidor MCP nativo** en Laravel (`laravel/mcp`).
- **Transporte:** Streamable HTTP en `/mcp/integralvet`.
- **Autenticación:** OAuth 2.0 con Laravel Passport.
- **Clientes OAuth permitidos:** dominios de `chatgpt.com`, `chat.openai.com` y `platform.openai.com`.
- **Vinculación:** cada persona autoriza con su propio usuario de IntegralVet.
- **Herramientas:** 18 de consulta y hasta 11 de registro, filtradas por rol y configuración.
- **Confirmaciones:** tokens de un solo uso para ventas y abonos.
- **Auditoría:** tabla `mcp_tool_calls` y auditoría general con origen `mcp`.

No se usa una API de IA dentro de Laravel ni acceso directo a MySQL. El modelo de lenguaje vive en el cliente (ChatGPT); el servidor solo expone herramientas.

### 8.2 Control de acceso

1. El administrador activa o desactiva la integración. Si está desactivada, el endpoint responde `503`.
2. En producción se exige HTTPS.
3. El middleware comprueba usuario activo y permiso `mcp.use`; si falla, responde `403`.
4. El catálogo efectivo de herramientas es la intersección entre las herramientas disponibles y los permisos del rol.
5. Cada herramienta vuelve a comprobar su permiso específico.
6. Se registran usuario, herramienta, estado, duración, hash de la entrada y nombres de campos; no se guardan valores sensibles completos.
7. Al desconectar una cuenta se revocan sus tokens OAuth; las llamadas posteriores responden `401`.

### 8.3 Flujo de una venta asistida

```text
Usuario: "Prepárame una venta de dos unidades pagada en efectivo"
   │
   ▼
ChatGPT → prepare_sale
   │
   ├── Valida permisos, stock, caja, precios, descuentos y pagos
   ├── Devuelve resumen legible + token de confirmación
   ▼
ChatGPT muestra el resumen y pide confirmación
   │
   ▼
Usuario confirma
   │
   ▼
ChatGPT → confirm_sale
   │
   ├── Verifica token, vigencia, usuario y credencial
   ├── Registra la venta con la misma lógica del POS (idempotente)
   ├── Crea movimientos de caja e inventario
   └── Devuelve número y enlace al comprobante interno
```

Preparar una venta no es vender. Sin confirmación explícita, la venta no existe. El mismo patrón aplica a los abonos de cartera.

### 8.4 Catálogo de herramientas

**Consulta (18):** `get_profile`, `search_products`, `get_product_stock`, `search_customers`, `get_customer`, `search_patients`, `list_open_accounts`, `recorvet_pending`, `recorvet_formula`, `list_receivables`, `list_sales`, `compare_sales_periods`, `sales_today`, `cash_status`, `low_stock`, `profit_report`, `get_receipt`, `list_payment_methods`.

**Registro (11):** `prepare_sale`, `confirm_sale`, `prepare_receivable_payment`, `confirm_receivable_payment`, `create_customer`, `register_purchase`, `adjust_stock`, `change_prices`, `create_products`, `update_product`, `add_to_account`.

- `MCP_EXPOSE_SALE_TOOLS` (activo por defecto) permite ocultar las 11 herramientas de registro.
- `register_inventory_entry` existe en el código heredado, pero **no** está registrada en el servidor MCP actual ni aparece en `tools/list`.
- No existen herramientas para anular o devolver ventas, cerrar caja, borrar, gestionar usuarios o cambiar configuración.
- Recorvet se consulta en modo lectura; no hay herramientas que escriban en la historia clínica.

### 8.5 Validación

La suite automatizada cubre:

- Registro OAuth, autorización, intercambio de código, consulta con token y desconexión.
- Rechazo de dominios de redirección distintos de los permitidos.
- Usuario inactivo, usuario sin permiso e integración desactivada.
- Listado de herramientas y permisos por rol.
- Venta y abono con preparación y confirmación, token ligado al usuario, expiración, idempotencia y auditoría.
- Herramientas no expuestas ausentes de `tools/list`.

La interfaz de configuración recuerda que los menús y planes que permiten conectores personalizados los define ChatGPT.

---

## 9. PWA

- `manifest.webmanifest` con nombre, iconos, color y modo standalone.
- Service worker con alcance `/app`, pantalla offline, aviso de actualización y bloqueo de escrituras sin conexión.
- Estrategia de caché: solo assets estáticos, iconos y pantalla offline. Nada de HTML autenticado ni datos de negocio.
- Validada en navegador y emulación; la instalación en dispositivos físicos y la validación de hardware quedan pendientes.

---

## 10. Pruebas y calidad

| Verificación | Resultado |
|---|---|
| Suite completa (`php artisan test`) | 144 pruebas, 1076 aserciones, sin fallos |
| Cobertura | Ventas mixtas, crédito, abonos, caja, costos históricos, servicios sin inventario, reembolsos, anulaciones, idempotencia, concurrencia de caja, catálogo, clientes, pacientes, cuentas abiertas, Recorvet, roles, MCP y edición masiva |

---

## 11. Límites y puntos por validar

La clínica ya usa IntegralVet. Las pruebas documentadas aquí se hicieron en un entorno local con datos ficticios; quedan por validar o documentar: HTTPS, variables de entorno y secretos, copias de seguridad y restauración probadas, monitoreo, autorización de tratamiento de datos, pruebas de carga, validación de hardware (impresora térmica, lector, cajón), migración conciliada de datos y decisión sobre facturación electrónica DIAN.

No están implementados: agenda de citas, historia clínica propia (Recorvet es solo lectura), carné de vacunación, WhatsApp automatizado, facturación electrónica DIAN, contabilidad, multi-sede, portal del cliente ni fidelización.

---

**Volver al [README](../README.md)** · **Ver [funcionalidades](funcionalidades.md)** · **Ver [caso de estudio](caso-de-estudio.md)**
