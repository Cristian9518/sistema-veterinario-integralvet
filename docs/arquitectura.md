# Arquitectura

**Veterinaria Demo — arquitectura técnica de referencia**

Este documento describe cómo está construido el sistema, qué decisiones sostienen su operación y qué debe resolverse antes de llevarlo a producción. Está pensado para lectores técnicos y para propietarios que quieran entender el nivel de ingeniería detrás del proyecto.

> El repositorio no contiene código fuente. Las rutas internas, credenciales, variables de entorno y detalles de infraestructura del cliente no se publican.

---

## 1. Vista general

Veterinaria Demo es un **monolito Laravel** con frontend Inertia/Vue. Una sola aplicación sirve dos experiencias:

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
│  Servidor MCP (Streamable HTTP + Bearer Token)               │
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
| Backend | Laravel | 13.46 |
| Lenguaje | PHP | 8.3+ |
| Frontend | Inertia.js | 3 |
| UI | Vue | 3.5 |
| Tipado | TypeScript | 6 |
| Estilos | Tailwind CSS | 4 |
| Build | Vite | 8 |
| Base de datos | MySQL | 8 |
| Autenticación | Sesiones Laravel + CSRF | Framework |
| Roles y permisos | `spatie/laravel-permission` | 8 |
| MCP | `laravel/mcp` | 1.4 |
| Código de barras | `picqer/php-barcode-generator` | 3 |
| Iconografía | Lucide + SVG propios | — |
| Tipografía | Figtree e Inter, self-hosted | Fontsource |
| Pruebas | PHPUnit | 12 |
| PWA | Manifest + service worker propios | — |

---

## 3. Principios de diseño

1. **Una sola aplicación.** Web, panel, POS, reportes y MCP comparten autenticación, reglas y datos.
2. **Reglas de negocio en el servidor.** La interfaz facilita la operación, pero no es la autoridad.
3. **Acciones de dominio.** Vender, abonar, reembolsar, anular, abrir caja o ajustar inventario se ejecutan con acciones reutilizables, no con lógica duplicada en controladores.
4. **Transacciones.** Las operaciones que afectan varias tablas se ejecutan dentro de una transacción.
5. **Idempotencia.** Una venta, un abono, un reembolso o una confirmación MCP no deben duplicarse por reintentos.
6. **Historia inmutable.** Los precios y costos aplicados a una venta no se recalculan cuando cambia el catálogo.
7. **Permisos en el servidor.** Cada endpoint y cada herramienta MCP vuelve a comprobar permisos.
8. **Auditoría transversal.** Las operaciones sensibles dejan rastro de usuario, fecha y valores.
9. **Privacidad por diseño en la PWA.** El service worker no cachea respuestas autenticadas ni datos de negocio.
10. **Simplicidad operativa.** Sin microservicios ni colas para el alcance actual.

---

## 4. Backend

### 4.1 Capas

- **Rutas:** separadas por experiencia (pública, autenticación, administrativa y MCP).
- **Controladores:** preparan datos para Inertia o responden JSON para el POS.
- **Form Requests:** validación y autorización de entrada.
- **Acciones de dominio:** transacciones de ventas, pagos, abonos, reembolsos, anulaciones, caja e inventario.
- **Servicios:** reportes y cálculos financieros.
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
| Ajustar inventario | Registrar entrada, salida o ajuste con trazabilidad. |
| Guardar producto | Crear o editar producto y registrar el movimiento de stock inicial o el ajuste. |

Las acciones de venta se comparten entre el POS y MCP. Esto evita que una venta creada por IA tenga reglas distintas de una venta creada por un cajero.

### 4.3 Dinero y cantidades

- Las operaciones internas usan **centavos enteros** para evitar errores de punto flotante.
- En base de datos, los importes se guardan como `decimal(15,2)`.
- Las cantidades son enteras para unidades de conteo.
- Se permiten decimales para kg, g, l y ml.
- Los formularios de precio y costo usan un componente de entrada monetaria.

---

## 5. Modelo de datos

El modelo se organiza en dominios:

| Dominio | Entidades principales |
|---|---|
| Catálogo | Categorías, productos, movimientos de inventario |
| Ventas | Ventas, líneas de venta, pagos, reembolsos y líneas de reembolso |
| Cartera | Pagos de cuentas por cobrar |
| Caja | Tiendas, cajas registradoras, turnos y movimientos de caja |
| Clientes | Clientes y su información de crédito |
| Seguridad | Usuarios, roles, permisos, auditoría, configuración y secuencias |
| MCP | Credenciales, confirmaciones y llamadas de herramientas |

### 5.1 Relaciones clave

- Una **venta** pertenece a un cliente opcional y a un usuario.
- Una venta tiene muchas **líneas** y muchos **pagos**.
- Cada línea conserva producto, descripción, cantidad, precio, costo y descuento.
- Un **pago** pertenece a un método de pago y puede afectar caja.
- Un **abono** pertenece a una venta y actualiza su saldo.
- Un **movimiento de inventario** registra cantidad anterior, cantidad nueva, tipo, usuario y referencia.
- Un **movimiento de caja** registra importe firmado, tipo, usuario y referencia.
- Una **credencial MCP** pertenece a un usuario y tiene herramientas permitidas, expiración y revocación.

### 5.2 Datos históricos

La línea de venta guarda una **copia** del precio y del costo aplicados. Cambiar el catálogo hoy no altera la venta de ayer. Si un producto no tiene costo, la utilidad se marca como **N/D** y se excluye del cálculo de margen; no se asume un 100 %.

### 5.3 Borrado lógico

Productos y clientes con historial usan borrado lógico. No se eliminan físicamente registros que participan en ventas, pagos, abonos o movimientos.

---

## 6. Transacciones, concurrencia e idempotencia

### 6.1 Transacciones

Una venta afecta, como mínimo:

1. La venta.
2. Las líneas.
3. Los pagos.
4. Los movimientos de caja.
5. Los movimientos de inventario.
6. La secuencia del número de venta.
7. La auditoría.

Todo se ejecuta dentro de una transacción. Si falla un paso, no queda una venta a medias.

### 6.2 Bloqueo de filas

- Los productos se bloquean al validar y descontar stock.
- La apertura de caja se protege para evitar dos turnos abiertos simultáneos.
- El editor masivo calcula la diferencia contra el stock actual y bloquea las filas relevantes.
- Los reembolsos y anulaciones bloquean la venta y los productos involucrados.

### 6.3 Idempotencia

- Ventas, abonos, reembolsos y confirmaciones MCP usan una clave única.
- Reintentar la misma operación devuelve el resultado existente en lugar de crear un duplicado.
- La confirmación de una venta MCP usa un token de un solo uso, ligado al usuario y a la credencial, con expiración.

---

## 7. Seguridad

### 7.1 Autenticación y sesiones

- Autenticación por sesión de Laravel.
- Contraseñas hasheadas.
- Protección CSRF en formularios.
- Rate limiting en login, contacto y MCP.
- Usuarios activos/inactivos.
- Cambio de contraseña con confirmación de la actual.

### 7.2 Roles y permisos

Dos roles operativos:

- **Administrador:** configuración, usuarios, auditoría, reembolsos, anulaciones, crédito y descuentos altos.
- **Operador:** operación diaria según permisos: POS, ventas, caja, productos, inventario, clientes, cartera y reportes.

Los permisos se evalúan en el servidor. La interfaz oculta acciones, pero la decisión final siempre está en el backend.

### 7.3 Auditoría

Se auditan, entre otras:

- Ventas, pagos, abonos, reembolsos y anulaciones.
- Apertura y cierre de caja.
- Movimientos de inventario.
- Cambios de productos y costos.
- Cambios de clientes.
- Usuarios, roles y configuración.
- Credenciales MCP creadas, actualizadas y revocadas.

Cada evento registra usuario, fecha, acción y valores relevantes. Las ventas con origen MCP se identifican como tales.

### 7.4 Protección de la caja y el inventario

- La caja se calcula desde movimientos, no desde un saldo editable.
- El cierre guarda conteo, esperado y diferencia.
- El inventario cambia mediante movimientos con antes/después.
- Los servicios no generan movimientos.
- Los reembolsos y anulaciones restauran stock de forma controlada.
- El stock negativo está bloqueado por defecto.

### 7.5 Credenciales MCP

- El token completo se muestra una sola vez.
- En base de datos solo se guarda el hash SHA-256.
- La credencial tiene prefijo identificable, expiración opcional, último uso y revocación.
- Los permisos efectivos son la intersección entre el usuario y la credencial.
- Una credencial de solo lectura no ve herramientas de venta.
- Los argumentos sensibles no se guardan completos; se registra un hash y los nombres de campos.
- La integración desactivada responde `503`.

### 7.6 PWA

- El service worker tiene alcance `/app`.
- No cachea HTML autenticado ni respuestas con datos de clientes, ventas, comprobantes, reportes, caja o MCP.
- Solo cachea recursos estáticos y la pantalla offline.
- Las escrituras y operaciones financieras requieren conexión.
- La autenticación y los permisos existentes se conservan.

### 7.7 Medidas pendientes antes de producción

| Medida | Estado |
|---|---|
| HTTPS y certificado válido | Pendiente de configuración |
| Copias de seguridad automáticas | Pendiente |
| Restauración probada y plan de recuperación | Pendiente |
| Gestión de secretos y variables de entorno | Pendiente en el servidor |
| Monitoreo, alertas y retención de logs | Pendiente |
| Política de tratamiento de datos personales | Pendiente de autorización legal |
| 2FA para administradores | No implementado |
| CSP estricta | No implementada |
| Cifrado en reposo | Depende de la infraestructura |
| Pruebas de carga y concurrencia en producción | Pendientes |
| Validación de impresora, lector y cajón | Pendiente |
| Facturación electrónica DIAN | No implementada |

> La aplicación está diseñada con controles de seguridad, pero un sistema en producción también depende de la infraestructura, los respaldos, el monitoreo y los procedimientos humanos.

---

## 8. Integración MCP

### 8.1 Componentes

- **Servidor MCP nativo** en Laravel.
- **Transporte:** Streamable HTTP.
- **Autenticación:** Bearer Token propio.
- **Credenciales:** creadas desde el panel, asociadas a un usuario.
- **Herramientas:** catálogo explícito, con permisos por herramienta.
- **Confirmaciones:** token de un solo uso para operaciones financieras.
- **Auditoría:** registro de cada llamada.

No se usa OAuth, Passport, n8n, servicios intermediarios ni una API de IA dentro de Laravel. El modelo de lenguaje vive en el cliente (Codex); el servidor solo expone herramientas.

### 8.2 Flujo de una venta asistida

```text
Usuario: "Prepara una venta de dos unidades pagada en efectivo"
   │
   ▼
Codex → prepare_sale
   │
   ├── Valida permisos, stock, caja, precios, descuentos y pagos
   ├── Devuelve resumen legible + token de confirmación
   ▼
Codex muestra el resumen y pide confirmación
   │
   ▼
Usuario confirma
   │
   ▼
Codex → confirm_sale
   │
   ├── Verifica token, vigencia, usuario y credencial
   ├── Registra la venta con la misma lógica del POS
   ├── Crea movimientos de caja e inventario
   └── Devuelve número y enlace al comprobante interno
```

Preparar una venta no es vender. Sin confirmación explícita, la venta no existe.

### 8.3 Catálogo de herramientas

- **14 consultas:** perfil, productos, stock, clientes, cartera, ventas, caja, rentabilidad, comparación de períodos, comprobantes y métodos de pago.
- **2 escrituras opt-in:** preparar y confirmar venta.
- **Implementadas y probadas, pero deshabilitadas:** abonos, creación de clientes y entradas de inventario.
- **No disponibles:** chatbot embebido, chat convencional de ChatGPT, PDF, DIAN y escrituras autónomas.

### 8.4 Validación

La conexión se validó con **Codex en ChatGPT Desktop**. Se probaron:

- `tools/list` con 14 consultas y, en una credencial habilitada, las dos herramientas de venta.
- Una credencial de solo lectura sin acceso a ventas.
- Token inválido, revocado, vencido y usuario inactivo.
- Restricción por lista de herramientas permitidas.
- Expiración y reutilización del token de confirmación.
- Venta real de prueba con origen MCP, movimiento de inventario y caja.
- Auditoría de herramientas.
- Integración desactivada con respuesta `503`.

---

## 9. PWA

### 9.1 Componentes

- `manifest.webmanifest` con nombre, iconos, color y modo standalone.
- Service worker con alcance `/app`.
- Pantalla offline.
- Aviso de actualización.
- Detección de modo standalone.
- Bloqueo de escrituras sin conexión.

### 9.2 Estrategia de caché

| Recurso | ¿Se cachea? |
|---|---|
| Assets estáticos del build | Sí |
| Iconos y pantalla offline | Sí |
| HTML autenticado | No |
| Clientes, ventas, comprobantes | No |
| Reportes, caja, inventario | No |
| Respuestas MCP | No |

La PWA no pretende ser una aplicación offline. Su objetivo es dar acceso directo, experiencia de app y una degradación segura cuando no hay conexión.

### 9.3 Actualizaciones

- Se detecta una nueva versión comparando recursos del build y el service worker en espera.
- Se muestra un aviso con **Actualizar** y **Más tarde**.
- La actualización se bloquea si hay una venta en curso, un checkout abierto o cambios pendientes en el editor masivo.
- No se recarga automáticamente una operación en curso.

### 9.4 Compatibilidad validada

| Plataforma | Validación | Estado |
|---|---|---|
| Chrome/Edge escritorio | Manifest, service worker, instalabilidad, diseños 1366×768 y 1440×900 | Verificado en navegador |
| Android | Viewport, táctil, instalabilidad, sin desbordamiento | Verificado en emulación |
| iPhone/iPad | WebKit, viewport, instrucciones, PWA y offline | Verificado en emulación |
| Modo standalone | Detección de `display-mode` y `navigator.standalone` | Verificado por emulación |
| Instalación física | Instalar y abrir desde un dispositivo real | Pendiente |
| Impresoras y periféricos | Impresión térmica 58/80 mm y hardware | Pendiente |

---

## 10. Frontend y experiencia

- **Inertia.js** conecta controladores Laravel con páginas Vue sin construir una API SPA separada.
- **TypeScript** tipa props, formularios y componentes.
- **Tailwind CSS 4** define tokens, superficies y tipografía.
- **Lucide** se usa para iconografía de interfaz.
- **SVG propios** para WhatsApp, Instagram y Google.
- **Figtree** para títulos e **Inter** para interfaz, self-hosted.
- **Diseño adaptable:** escritorio, tablet y móvil.
- **POS keyboard-first:** atajos, búsqueda, carrito lateral y checkout guiado.
- **Formularios con validación compartida:** las reglas críticas se repiten en el servidor.

---

## 11. Despliegue e infraestructura

### 11.1 Requisitos

- Servidor Linux o hosting con PHP 8.3+ y extensiones requeridas.
- MySQL 8.
- Composer para dependencias PHP.
- Node.js solo para compilar assets.
- Servidor web con HTTPS.
- Almacenamiento persistente para imágenes y documentos.
- Variables de entorno y secretos fuera del repositorio.
- Copias de seguridad automáticas de base de datos y almacenamiento.
- Monitoreo de logs y disponibilidad.

No se requieren colas, Redis ni microservicios para el alcance actual.

### 11.2 Flujo de despliegue recomendado

1. Aprovisionar servidor y base de datos.
2. Configurar HTTPS y variables de entorno.
3. Instalar dependencias PHP y compilar assets.
4. Ejecutar migraciones y seeders controlados.
5. Configurar almacenamiento y permisos.
6. Configurar copias de seguridad y monitoreo.
7. Validar login, POS, caja, inventario, reportes, PWA y MCP.
8. Capacitar al equipo y acompañar la puesta en marcha.

### 11.3 MCP en producción

- El endpoint debe viajar por HTTPS.
- No se debe exponer el servidor local sin cifrado.
- Si el cliente de IA está fuera de la red, se requiere un túnel seguro o una URL pública con TLS.
- Las credenciales deben rotarse y revocarse cuando corresponda.
- La integración puede desactivarse por completo desde el panel.

---

## 12. Escalabilidad y mantenimiento

### 12.1 Escalabilidad funcional

El núcleo está separado en acciones y módulos. Se pueden añadir agenda, pacientes, historia clínica, WhatsApp, DIAN, contabilidad o integraciones sin reescribir el POS.

### 12.2 Escalabilidad de datos

MySQL y Eloquent son suficientes para una clínica. El modelo incluye el concepto de tienda, pero la operación actual está diseñada para una sede. Multi-sede requeriría ampliar filtros, caja, reportes y permisos por sucursal.

### 12.3 Escalabilidad de infraestructura

Al ser un monolito, puede desplegarse en un VPS o en hosting administrado. Si el volumen crece, se pueden separar tareas pesadas o reportes, añadir caché o mover la generación de documentos a un proceso dedicado.

### 12.4 Mantenimiento

- Migraciones versionadas.
- Pruebas automatizadas.
- Acciones de dominio reutilizables.
- Documentación técnica.
- Auditoría para soporte.
- Dependencias estándar de Laravel y Vue, fáciles de encontrar en el mercado.

---

## 13. Pruebas y calidad

| Verificación | Resultado |
|---|---|
| PHPUnit | 71 pruebas, 517 aserciones |
| Formato | Pint sin errores |
| Tipado | `vue-tsc --noEmit` sin errores |
| Navegadores | Chrome/Edge, Android emulado, WebKit iPhone/iPad |
| Resoluciones | 1366×768, 1440×900, 768×1024, 390×844 |
| MCP | Conexión real, permisos, confirmaciones, revocación y auditoría |
| PWA | Manifest, service worker, offline, actualización e instalabilidad |

La suite cubre, entre otros:

- Ventas mixtas y pagos independientes.
- Crédito, abonos y cierre de caja.
- Costos históricos y utilidad.
- Servicios sin inventario.
- Reembolsos y anulaciones.
- Idempotencia.
- Precio editable.
- Concurrencia en caja.
- CRUD de catálogo y clientes.
- Roles y navegación.
- MCP de lectura, ventas, confirmaciones, expiración, revocación, allow-list y auditoría.
- Edición masiva: múltiples productos, stock, concurrencia, negativos, duplicados y costos históricos.

La PWA no tiene una suite PHP específica; se validó en navegador y emuladores.

---

## 14. Límites conocidos

- Entorno local de demostración, no producción.
- Datos ficticios.
- Comprobantes internos, no DIAN.
- Sin historia clínica, agenda, pacientes, vacunas ni tratamientos.
- Sin WhatsApp automatizado.
- Sin pagos en línea.
- Sin facturación electrónica ni integración contable.
- Sin multi-sede operativa.
- Sin ventas offline.
- Sin backups automáticos ni restauración probada desde la aplicación.
- Sin 2FA ni CSP estricta.
- Instalación PWA e impresión térmica pendientes en hardware físico.
- Migración de datos reales y validación legal de datos personales pendientes.
- MCP validado con Codex Desktop, no con el chat convencional de ChatGPT.

---

**Volver al [README](../README.md)** · **Ver [funcionalidades](funcionalidades.md)** · **Ver [caso de estudio](caso-de-estudio.md)**
