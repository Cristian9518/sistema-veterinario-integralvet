# Veterinaria Demo · Software de gestión para clínicas veterinarias

**Caso de estudio de un sistema a medida: punto de venta, caja, inventario, cartera, PWA e integración con IA.**

> **Repositorio de presentación.** Aquí se documenta el problema, la solución, la arquitectura y las capturas del sistema. **No se publica el código fuente.**
>
> El nombre del cliente, su logotipo, sus fotografías y sus datos de contacto fueron anonimizados. La identidad **Veterinaria Demo** es ficticia y todas las cifras que aparecen en las capturas pertenecen a un entorno de demostración.

<p align="center">
  <img alt="Laravel" src="https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white">
  <img alt="Vue" src="https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vuedotjs&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white">
  <img alt="Inertia.js" src="https://img.shields.io/badge/Inertia.js-3-9553E9">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white">
  <img alt="PWA" src="https://img.shields.io/badge/PWA-instalable-5A0FC8">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-Streamable_HTTP-0B1736">
  <img alt="PHPUnit" src="https://img.shields.io/badge/PHPUnit-71_tests_%7C_517_assertions-2EA44F?logo=phpunit&logoColor=white">
</p>

<p align="center">
  <img src="screenshots/desktop/02-dashboard.webp" alt="Panel de inicio de Veterinaria Demo" width="100%">
</p>

<p align="center"><em>Panel de inicio. Datos de demostración, identidad anonimizada.</em></p>

---

## Índice

- [El contexto](#el-contexto)
- [La solución](#la-solución)
- [Qué lo hace diferente](#qué-lo-hace-diferente)
- [Funcionalidades principales](#funcionalidades-principales)
- [Punto de venta y pagos mixtos](#punto-de-venta-y-pagos-mixtos)
- [Caja y cuentas por cobrar](#caja-y-cuentas-por-cobrar)
- [Catálogo, inventario y edición masiva](#catálogo-inventario-y-edición-masiva)
- [Clientes y reportes](#clientes-y-reportes)
- [Web pública](#web-pública)
- [Aplicación instalable PWA](#aplicación-instalable-pwa)
- [Inteligencia artificial mediante MCP](#inteligencia-artificial-mediante-mcp)
- [Arquitectura y tecnologías](#arquitectura-y-tecnologías)
- [Calidad y pruebas](#calidad-y-pruebas)
- [Estado actual y límites](#estado-actual-y-límites)
- [Personalización para otras clínicas](#personalización-para-otras-clínicas)
- [Contacto y demostración](#contacto-y-demostración)
- [English summary](#english-summary)

---

## El contexto

Una clínica veterinaria colombiana necesitaba reemplazar una operación dispersa entre una web construida sobre WordPress y WooCommerce y un punto de venta heredado que no se ajustaba a su forma real de trabajar.

El negocio vendía servicios veterinarios y productos de farmacia, pet shop y concentrados; cobraba en efectivo, tarjeta y transferencia; otorgaba crédito a clientes conocidos; y necesitaba controlar caja, inventario y cartera sin depender de hojas de cálculo.

Los problemas principales eran:

- **Operación fragmentada:** la web, el catálogo, el POS, la caja y los reportes vivían en plataformas distintas.
- **POS heredado:** una interfaz pensada para restaurantes, con funciones que no aplicaban a una clínica.
- **Permisos demasiado amplios:** en la práctica, los cajeros podían modificar precios, descuentos y configuración.
- **Caja poco confiable:** los cierres no eran claros y los saldos se acumulaban.
- **Inventario desactualizado:** no existía una historia confiable de por qué cambiaba cada existencia.
- **Crédito informal:** los saldos pendientes se dispersaban entre ventas, cuadernos y memoria del equipo.
- **Costos históricos alterados:** actualizar un precio o un costo podía distorsionar la rentabilidad de ventas anteriores.
- **Sin acceso cómodo desde móvil:** el equipo dependía del computador del mostrador.

> **Privacidad:** no se publica el nombre del cliente, su logotipo, sus fotografías, sus datos de contacto ni información real de clientes o de la operación. Las capturas usan una identidad y unos datos de demostración.

---

## La solución

**Veterinaria Demo** es una aplicación de gestión construida a medida para la operación diaria de una clínica veterinaria. Reúne en un solo sistema:

- La **web pública** de la clínica.
- El **panel administrativo** con indicadores y alertas.
- El **punto de venta** con pagos mixtos, crédito y comprobantes internos.
- La **caja** con apertura, movimientos, arqueo y cierre.
- El **inventario** con movimientos auditables y edición masiva.
- La **cartera** con abonos y antigüedad de saldos.
- Los **reportes** de ventas, costos, ganancia bruta y márgenes.
- La **PWA instalable** para computador, tablet y celular.
- La **integración MCP** para consultar la operación y preparar ventas con lenguaje natural desde Codex.

No es un ERP genérico ni una tienda en línea. Es una herramienta enfocada en la operación real de una clínica pequeña o mediana, con una base que puede adaptarse a otros negocios del sector.

### Cuatro pilares

| Pilar | Qué resuelve |
|---|---|
| **Vender** | Búsqueda rápida, carrito, precios editables con trazabilidad, descuentos, pagos mixtos, crédito y comprobante interno. |
| **Controlar** | Caja con arqueo, inventario con movimientos, cartera con abonos y costos históricos por venta. |
| **Administrar** | Productos, servicios, categorías, clientes, usuarios, permisos, configuración y auditoría. |
| **Extender** | PWA instalable, diseño adaptable y servidor MCP para conectar asistentes de IA de forma controlada. |

---

## Qué lo hace diferente

- **Desarrollo a medida, no una plantilla genérica.** El sistema se construyó alrededor de la operación real de una clínica veterinaria.
- **Una sola aplicación para web, POS, caja, inventario y cartera.** Menos sistemas, menos duplicidad y menos cambio de contexto.
- **POS rápido y táctil.** Búsqueda, atajos, carrito lateral, pagos mixtos y comprobantes.
- **Control financiero real.** Caja con arqueo, cartera con abonos, costos históricos y reportes de margen.
- **Inventario con trazabilidad.** Movimientos con usuario, cantidad anterior, cantidad nueva y origen.
- **Edición masiva de productos.** Una herramienta familiar para quienes vienen de WooCommerce o de hojas de cálculo, con validación y auditoría.
- **Aplicación instalable.** Se siente como software de escritorio o app móvil, sin tienda de aplicaciones.
- **Integración con IA mediante MCP.** Consultas en lenguaje natural y preparación de ventas con confirmación.
- **Permisos y auditoría.** Separación entre administración y operación.
- **Base ampliable.** Agenda, historia clínica, WhatsApp, DIAN, contabilidad o equipos médicos pueden añadirse después.
- **Independencia de WordPress y plugins.** Menos dependencia de actualizaciones, licencias y estructuras ajenas.
- **Documentación y pruebas.** Suite automatizada y documentación técnica para mantenimiento.

No se incluyen porcentajes de ahorro, incrementos de productividad ni testimonios porque no se han medido formalmente. Los beneficios descritos son funcionales y verificables en el sistema.

---

## Funcionalidades principales

| Módulo | Qué hace |
|---|---|
| **Web pública** | Presenta servicios, especialidades, equipo, instalaciones, reseñas, preguntas frecuentes, ubicación y contacto. Sin carrito ni checkout. |
| **Panel de inicio** | Resume ventas del día, cartera, caja, existencias bajas y ventas recientes. |
| **Punto de venta** | Busca por nombre, SKU o código de barras; arma el carrito; cobra con uno o varios métodos; genera comprobante. |
| **Historial de ventas** | Consulta ventas, pagos, saldos, comprobantes, reembolsos y anulaciones según permisos. |
| **Caja** | Abre y cierra turnos, registra ingresos, retiros y ajustes, calcula el efectivo esperado y guarda la diferencia. |
| **Cuentas por cobrar** | Saldos por venta y cliente, antigüedad 0–30/31–60/61–90/90+ días, abonos y comprobante de abono. |
| **Productos y servicios** | Catálogo con precio, costo, impuesto, stock, stock mínimo, unidad, imagen y estado. |
| **Categorías** | Organización del catálogo, reasignación masiva y reportes por categoría. |
| **Inventario** | Entradas, ajustes, ventas y reembolsos con usuario, cantidad anterior, cantidad nueva y origen. |
| **Edición masiva** | Tabla tipo hoja de cálculo para actualizar precios, costos, categorías, estado y stock en una sola operación. |
| **Clientes** | Contacto, crédito, saldo, compras, ventas pendientes y abonos. |
| **Reportes** | Ventas, promedio, saldo pendiente, costo conocido, ganancia bruta, margen, productos, categorías, usuarios, pagos y exportación CSV. |
| **Configuración** | Datos del negocio, contacto, comprobantes, métodos de pago, reglas de venta, integraciones, usuarios y auditoría. |
| **Usuarios y permisos** | Roles **Administrador** y **Operador**, con permisos por acción y validación en el servidor. |
| **Auditoría** | Registro de cambios sensibles con usuario, fecha y valores anteriores/nuevos. |
| **MCP** | Consultas en lenguaje natural y preparación/confirmación de ventas desde Codex. |
| **PWA** | Instalación como aplicación, pantalla offline, aviso de actualización y bloqueo de escrituras sin conexión. |

El inventario completo, con el problema y el beneficio de cada módulo, está en **[docs/funcionalidades.md](docs/funcionalidades.md)**.

---

## Punto de venta y pagos mixtos

El POS está diseñado para que una venta típica se complete con pocos pasos y sin perder el contexto de caja, cliente e inventario.

<p align="center">
  <img src="screenshots/desktop/03-pos.webp" alt="Punto de venta con catálogo y búsqueda" width="49%">
  <img src="screenshots/desktop/04-carrito.webp" alt="Carrito de venta con productos y totales" width="49%">
</p>

- Búsqueda por nombre, SKU o código de barras, con lector compatible.
- Atajos: `F2` enfoca la búsqueda, `F4` abre el cobro, `/` enfoca la búsqueda y `Enter` agrega el producto cuando el código coincide.
- Carrito lateral con totales siempre visibles; cerrarlo no borra la venta.
- Precio editable durante la venta, con permiso y registro del precio original, el aplicado y el usuario.
- Descuentos por línea y por venta, con motivo; los descuentos altos requieren permiso de administrador.
- Uno o varios métodos de pago en la misma venta.
- Efectivo con importe aplicado, recibido y cambio.
- Transferencia con referencia cuando el método lo exige.
- Venta de contado, pago parcial o crédito con cliente autorizado.
- Comprobante interno en formato térmico de 58 mm u 80 mm.

<p align="center">
  <img src="screenshots/desktop/05-pago-mixto.webp" alt="Cobro mixto con efectivo y tarjeta" width="72%">
</p>

<p align="center"><em>Cobro mixto: efectivo + tarjeta en una sola venta. Datos de demostración.</em></p>

### Comprobantes: internos, no DIAN

Los comprobantes actuales son **documentos internos de venta**. No son facturas electrónicas ni constituyen facturación ante la **DIAN**. Cualquier implementación fiscal requiere una decisión del cliente, definir el régimen tributario, contratar un proveedor autorizado y configurar el proceso correspondiente.

### Inventario y caja automáticos

Al confirmar una venta, el sistema:

- Descuenta stock solo de los productos que controlan inventario.
- No crea movimientos de inventario para servicios.
- Registra un movimiento por producto con cantidad anterior, cantidad nueva, usuario y venta de referencia.
- Crea un movimiento de caja por cada pago en efectivo.
- Conserva el costo unitario y el costo total históricos de cada línea.
- Bloquea la venta si no hay stock suficiente, salvo que la regla de existencias negativas esté habilitada.

---

## Caja y cuentas por cobrar

<p align="center">
  <img src="screenshots/desktop/07-caja.webp" alt="Gestión de caja con fondo, efectivo esperado y movimientos" width="49%">
  <img src="screenshots/desktop/08-cartera.webp" alt="Cuentas por cobrar con antigüedad y abonos" width="49%">
</p>

### Caja

- Apertura con fondo inicial.
- Ingresos, retiros y ajustes.
- Efectivo esperado calculado desde los movimientos, no desde un saldo editado a mano.
- Cierre con conteo, diferencia y responsable.
- Historial de turnos.
- Cada pago en efectivo y cada abono en efectivo quedan reflejados en la caja del día.

### Cartera

- Saldo pendiente por venta y por cliente.
- Antigüedad de la deuda por rangos.
- Abonos registrados como pagos de cartera, no como ventas nuevas.
- Comprobante independiente de abono.
- Actualización del saldo, estado de pago y caja cuando corresponde.

<p align="center">
  <img src="screenshots/desktop/06-ventas.webp" alt="Historial de ventas con estados, métodos y saldos" width="100%">
</p>

---

## Catálogo, inventario y edición masiva

<p align="center">
  <img src="screenshots/desktop/09-productos.webp" alt="Catálogo de productos y servicios" width="100%">
</p>

- Productos y servicios en un mismo catálogo, con tipologías y categorías.
- SKU y código de barras únicos.
- Precio, costo, impuesto, stock mínimo y unidad.
- Los productos con ventas históricas se archivan; no se borran físicamente.
- Los servicios no afectan inventario.

### Edición masiva

<p align="center">
  <img src="screenshots/desktop/10-editor-masivo.webp" alt="Editor masivo de productos tipo hoja de cálculo" width="100%">
</p>

Una herramienta pensada para quienes vienen de WooCommerce o de hojas de cálculo:

- Tabla editable con columnas configurables.
- Edición de precios, costos, categorías, tipo, estado, stock y stock mínimo.
- Pegado de bloques desde Excel o Google Sheets.
- Ajustes de precio fijos o porcentuales sobre varios productos.
- Navegación con `Tab` y `Enter`.
- Resaltado de cambios antes de guardar.
- Guardado transaccional: si una fila falla, no se guarda el lote completo.
- Cálculo de la diferencia contra el stock actual y protección ante movimientos concurrentes.
- Un movimiento de inventario auditado por cada producto cuyo stock cambie.

### Inventario

<p align="center">
  <img src="screenshots/desktop/11-inventario.webp" alt="Inventario con existencias, mínimos y valorización" width="100%">
</p>

- Existencias, mínimos y valorización del inventario.
- Entradas y ajustes con trazabilidad.
- Alertas de existencias bajas y agotados.
- Movimientos asociados a ventas, reembolsos y anulaciones.

---

## Clientes y reportes

<p align="center">
  <img src="screenshots/desktop/12-clientes.webp" alt="Clientes, crédito y saldos" width="49%">
  <img src="screenshots/desktop/13-reportes.webp" alt="Reportes financieros y margen" width="49%">
</p>

### Clientes

- Búsqueda por nombre, documento o teléfono.
- Datos de contacto, crédito habilitado y límite.
- Saldo, compras y ventas pendientes.
- Registro de abonos desde la ficha del cliente.

### Reportes

- Filtro por período.
- Ventas, promedio, saldo pendiente y cantidad de ventas.
- Costo conocido, ganancia bruta y margen.
- Cobertura de costos: si falta el costo de un artículo, la ganancia se muestra como **N/D** y se excluye del cálculo; no se asume un margen del 100 %.
- Ventas por producto o servicio, categoría, usuario y método de pago.
- Devoluciones y serie diaria.
- Exportación CSV.

---

## Web pública

<p align="center">
  <img src="screenshots/desktop/01-web-publica.webp" alt="Web pública anonimizada de Veterinaria Demo" width="100%">
</p>

<p align="center"><em>Las fotografías originales del cliente fueron sustituidas por gráficos neutrales por privacidad.</em></p>

La web pública forma parte de la misma aplicación, pero tiene su propia experiencia y no incluye carrito, checkout ni cuentas de cliente. Incluye:

- Presentación de la clínica, servicios y especialidades.
- Historia, equipo e instalaciones.
- Reseñas públicas de Google con atribución.
- Preguntas frecuentes.
- Ubicación con mapa y horarios.
- Formulario de contacto con consentimiento y política de privacidad.
- Llamados a la acción a WhatsApp y al mapa.

El contenido institucional, las fotografías y la identidad visual se configuran para cada clínica.

---

## Aplicación instalable PWA

<p align="center">
  <img src="screenshots/mobile/01-dashboard.webp" alt="Panel administrativo en móvil" width="24%">
  <img src="screenshots/mobile/02-pos-carrito.webp" alt="Carrito de venta en móvil" width="24%">
  <img src="screenshots/mobile/03-instalacion-pwa.webp" alt="Instrucciones para instalar la PWA en iPhone o iPad" width="24%">
</p>

El panel administrativo puede instalarse como una aplicación independiente:

- **Windows:** Chrome o Edge → **Instalar aplicación**.
- **Android:** Chrome → **Instalar aplicación** o **Añadir a pantalla de inicio**.
- **iPhone y iPad:** Safari → **Compartir** → **Añadir a pantalla de inicio**.

Ventajas:

- Acceso directo desde el escritorio o la pantalla de inicio.
- Ventana independiente, sin la barra del navegador.
- Diseño adaptable a computador, tablet y celular.
- Actualizaciones centralizadas: no hay que reinstalar.
- Aviso de nueva versión con opción de actualizar ahora o más tarde.
- Pantalla de desconexión cuando el servidor no está disponible.
- Bloqueo de escrituras y operaciones financieras sin conexión.
- Caché limitada a recursos estáticos y a la pantalla offline. **No se cachean clientes, ventas, comprobantes, reportes, caja ni datos de MCP.**

> **Validación:** manifest, service worker, navegación, modo offline, actualización e instalabilidad se verificaron en navegadores y emuladores. La instalación en dispositivos físicos y la validación de impresoras, lectores o cajones quedan pendientes antes de producción.

---

## Inteligencia artificial mediante MCP

<p align="center">
  <img src="screenshots/desktop/14-mcp-conexion.webp" alt="Configuración de la integración MCP sin exponer tokens" width="100%">
</p>

MCP (**Model Context Protocol**) es un estándar que permite que un asistente de IA se conecte a un sistema de forma controlada. En lugar de darle acceso libre a la base de datos, el sistema expone **herramientas concretas** que el asistente puede ejecutar con los permisos de un usuario.

La integración se validó con **Codex dentro de la aplicación de escritorio de ChatGPT**. No se presenta como disponible una integración con el chat convencional de ChatGPT que todavía no se haya validado.

### Cómo funciona

1. El administrador crea una credencial MCP para un usuario.
2. El token completo se muestra una sola vez; en la base solo se guarda su **hash SHA-256**.
3. La credencial define qué herramientas puede usar y puede revocarse de inmediato.
4. Codex se conecta por **Streamable HTTP** con `Authorization: Bearer ...`.
5. Cada herramienta vuelve a comprobar permisos en el servidor.
6. Cada llamada queda auditada.

### Consultas verificadas

| Pregunta en lenguaje natural | Herramienta |
|---|---|
| ¿Cuánto vendimos hoy? | `sales_today` |
| ¿Cuánto dinero tenemos en caja? | `cash_status` |
| ¿Cuál fue la rentabilidad de este mes? | `profit_report` |
| ¿Qué productos están próximos a agotarse? | `low_stock` |
| ¿Qué clientes tienen cuentas pendientes? | `list_receivables`, `get_customer` |
| Compara las ventas de este mes con las del anterior | `compare_sales_periods` |
| ¿Qué productos o servicios tenemos? | `search_products` |
| ¿Cuánto cuesta y cuánto stock queda de este producto? | `get_product_stock` |
| Muéstrame el comprobante de una venta | `get_receipt` |
| ¿Qué métodos de pago están activos? | `list_payment_methods` |
| Genera un informe financiero del mes | `profit_report` + ventas (resumen conversacional) |

El informe financiero solicitado por lenguaje natural es un **resumen conversacional** basado en los datos del período. No genera un PDF, un archivo contable ni una factura electrónica.

También se puede pedir una **venta asistida**:

> «Prepárame una venta de dos unidades de este producto pagada en efectivo.»

El sistema valida stock, caja, permisos, precios, descuentos y pagos; devuelve un resumen y un token de confirmación de un solo uso. **Preparar una venta no es vender.** La venta solo existe cuando el usuario confirma y Codex ejecuta `confirm_sale`.

### Estado de las herramientas

- **14 herramientas de consulta** disponibles.
- **`prepare_sale` y `confirm_sale`** habilitadas de forma opt-in por credencial.
- **Abonos, clientes y entradas de inventario:** implementadas y probadas, pero deshabilitadas en la configuración actual. No aparecen en `tools/list`.
- **No disponible:** chatbot embebido, integración con el chat convencional de ChatGPT, generación de PDF o facturas electrónicas, escrituras autónomas sin confirmación.

<p align="center">
  <img src="screenshots/desktop/15-mcp-herramientas.webp" alt="Herramientas MCP expuestas" width="100%">
</p>

> **Verificación real:** conexión con Codex Desktop mediante Bearer Token, venta de prueba con origen MCP en el entorno de demostración, movimiento de inventario y caja, revocación de tokens, expiración de confirmaciones y auditoría. La integración desactivada responde `503`.

---

## Arquitectura y tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Laravel 13.46, PHP 8.3+ |
| Frontend | Inertia.js 3, Vue 3.5, TypeScript 6 |
| Estilos | Tailwind CSS 4 |
| Build | Vite 8 |
| Base de datos | MySQL 8 |
| Autenticación | Sesiones Laravel + CSRF |
| Roles y permisos | `spatie/laravel-permission` 8 |
| MCP | `laravel/mcp` 1.4, Streamable HTTP, Bearer Token |
| Código de barras | `picqer/php-barcode-generator` |
| Iconografía | Lucide + SVG propios para WhatsApp, Instagram y Google |
| Tipografía | Figtree e Inter, self-hosted con Fontsource |
| Pruebas | PHPUnit 12 |
| PWA | Manifest, service worker e iconos propios |

```text
Navegador / PWA
   │
   ├── Web pública
   ├── Panel administrativo / POS
   └── Service Worker (estáticos + offline)
   │
   ▼
Laravel 13 (PHP 8.3)
   ├── Rutas y controladores
   ├── Acciones transaccionales
   ├── Permisos y auditoría
   ├── Servidor MCP
   └── Comprobantes
   │
   ▼
MySQL 8 + almacenamiento de imágenes
```

Es un **monolito Laravel** con Inertia/Vue: una sola aplicación, una sola autenticación y dos experiencias (pública y administrativa), sin una API SPA separada ni microservicios.

Decisiones relevantes:

- **Acciones de dominio** para ventas, reembolsos, anulaciones, caja e inventario, reutilizadas por el POS y por MCP.
- **Transacciones y bloqueo de filas** para evitar ventas simultáneas con stock inconsistente.
- **Idempotencia** en ventas, abonos, reembolsos y confirmaciones MCP.
- **Copia histórica de costo y precio** en cada línea de venta.
- **Permisos evaluados en el servidor**, no solo en la interfaz.
- **Auditoría transversal** de operaciones sensibles.
- **PWA sin caché de respuestas autenticadas.**
- **MCP sin duplicar la lógica del POS.**

Más detalle en **[docs/arquitectura.md](docs/arquitectura.md)**.

---

## Calidad y pruebas

| Verificación | Resultado |
|---|---|
| Pruebas automatizadas | **71 pruebas, 517 aserciones**, todas pasando |
| Formato PHP | Pint sin errores |
| Tipado del frontend | `vue-tsc --noEmit` sin errores |
| Navegadores | Chrome/Edge, emulación Android y WebKit iPhone/iPad |
| Resoluciones | 1366×768, 1440×900, 768×1024 y 390×844 |
| PWA | Manifest, service worker, offline, actualización e instalabilidad en navegador |
| MCP | Conexión real con Codex Desktop, permisos, confirmaciones, revocación y auditoría |

La suite cubre ventas mixtas, crédito, abonos, caja, costos históricos, servicios sin inventario, reembolsos, anulaciones, idempotencia, precio editable, concurrencia de caja, CRUD de catálogo y clientes, roles, configuración, MCP y edición masiva.

**No hay porcentajes de ahorro, incrementos de productividad ni testimonios inventados.** Los resultados que se muestran son funcionales y verificables en el sistema.

---

## Estado actual y límites

### Implementado y verificado

Web pública, panel, POS, carrito, precios editables, descuentos, pagos mixtos, crédito, abonos, caja, arqueo, productos, servicios, categorías, inventario, movimientos, edición masiva, clientes, reportes, configuración, métodos de pago, roles, auditoría, reembolsos, anulaciones, MCP de consulta, ventas MCP opt-in y PWA (manifest, service worker, offline, actualización e instalabilidad en navegador).

### Implementado, pendiente de validación

- Instalación de la PWA en dispositivos físicos Windows, Android e iOS.
- Impresión térmica en hardware real.
- Lector de códigos y cajón de dinero.
- Migración de datos reales.
- Copias de seguridad y restauración.
- Despliegue con HTTPS y uso prolongado con volumen real.

### Pendiente antes de producción

- HTTPS y certificado válido.
- Variables de entorno y gestión de secretos.
- Copias de seguridad automáticas de base de datos y almacenamiento.
- Restauración probada y plan de recuperación.
- Monitoreo, alertas y retención de logs.
- Autorización para el tratamiento de datos personales.
- Pruebas de carga y concurrencia en producción.
- Validación de hardware y capacitación final.
- Decisión sobre facturación electrónica DIAN.

### Ampliaciones futuras (no implementadas)

Agenda de citas, pacientes veterinarios, historia clínica, carnés de vacunación, seguimiento de tratamientos, WhatsApp automatizado, recordatorios, facturación electrónica DIAN, integración contable, integración con equipos médicos, multi-sede, compras y proveedores, portal del cliente, fidelización y más herramientas MCP.

> **Importante:** el proyecto está desarrollado y validado en un entorno local con datos ficticios. La puesta en producción requiere una fase de implementación, configuración, migración y validación con el cliente.

---

## Personalización para otras clínicas

Este proyecto puede utilizarse como **base de desarrollo** para otras clínicas veterinarias. El valor no está en vender un software cerrado idéntico, sino en adaptar un núcleo probado a cada operación.

### Funcionalidades reutilizables

POS, pagos mixtos, crédito, caja, inventario, productos y servicios, categorías, clientes, cartera, reportes, roles, auditoría, PWA y servidor MCP.

### Componentes adaptables

- Identidad visual: logotipo, colores, tipografía y textos.
- Datos del negocio, contacto, horarios y notas legales.
- Catálogo, categorías, servicios, unidades y códigos.
- Métodos de pago y reglas de caja.
- Descuentos, crédito y límites.
- Reportes y métricas relevantes.
- Roles y permisos.
- Flujos de venta y comprobantes.
- Integraciones con sistemas existentes.

### Proceso de trabajo

1. **Descubrimiento:** entender cómo vende, cobra, compra, inventaría y atiende la clínica.
2. **Alcance:** decidir qué módulos necesita y cuáles quedan para una segunda fase.
3. **Prototipo:** validar pantallas y flujos con el equipo.
4. **Configuración y desarrollo:** adaptar identidad, catálogo, reglas, reportes e integraciones.
5. **Migración:** importar productos, clientes, ventas, saldos y abonos con simulación y conciliación.
6. **Capacitación:** entrenar al equipo en el flujo diario.
7. **Acompañamiento:** corregir, ajustar y ampliar según el uso real.

### Migración desde otras plataformas

Es posible migrar desde WooCommerce/WordPress, un POS heredado, Excel o Google Sheets, u otro sistema con exportación CSV. La migración debe incluir mapeo de datos, validación de SKU y precios, reconstrucción de saldos y abonos, conciliación de caja e inventario, simulación, autorización para tratar datos personales y un plan de corte y reversión.

---

## Contacto y demostración

¿Quieres una solución como esta para tu clínica o tu empresa?

- **GitHub:** [@Cristian9518](https://github.com/Cristian9518)
- **Demostración:** abre un [issue en este repositorio](https://github.com/Cristian9518/veterinary-pos-showcase/issues) con el asunto **“Demostración”** y cuéntame brevemente cómo opera tu clínica.
- **Video comercial:** la carpeta [`demo/`](demo/) está preparada para incorporar el recorrido en video. El guion está documentado en [`demo/README.md`](demo/README.md).

Puedo preparar una demostración guiada de 20 minutos y una propuesta por fases. El código fuente no se distribuye públicamente.

---

## Documentación

- **[Caso de estudio](docs/caso-de-estudio.md)** — contexto, decisiones, resultados verificables y aprendizajes.
- **[Arquitectura](docs/arquitectura.md)** — stack, modelo de datos, seguridad, MCP, PWA y despliegue.
- **[Funcionalidades](docs/funcionalidades.md)** — inventario completo de módulos y su utilidad práctica.
- **[Publicación en GitHub](docs/publicacion-github.md)** — descripción, topics y checklist previo a la publicación.

---

## English summary

**Veterinary Demo** is a case study of a custom management system for a veterinary clinic in Colombia. It combines a public website, a point-of-sale, cash control, inventory, receivables, financial reports, an installable PWA and an MCP server for natural-language queries and confirmation-based sales through Codex. The stack is Laravel 13, Inertia.js 3, Vue 3.5, TypeScript 6, Tailwind CSS 4 and MySQL 8, with 71 automated tests. This repository contains anonymized screenshots and documentation only; the source code is not public. Receipts are internal documents, not DIAN electronic invoices. Production deployment requires an implementation phase.

---

## Privacidad y licencia

- Los nombres de clientes y usuarios, las cifras y el contenido operativo son ficticios o de demostración.
- Las fotografías, el logotipo, el nombre comercial y los datos de contacto del cliente fueron sustituidos.
- Las marcas de productos y de terceros pertenecen a sus titulares.
- El contenido de este repositorio se publica únicamente con fines de presentación. Consulta **[LICENSE](LICENSE)** antes de reutilizarlo.
