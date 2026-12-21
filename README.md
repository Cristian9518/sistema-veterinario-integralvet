<h1 align="center">IntegralVet</h1>

<p align="center">
  <strong>Sistema de gestión y punto de venta para clínica veterinaria</strong><br>
  POS con pagos mixtos · caja · inventario · cartera · pacientes · reportes · PWA · integración MCP con IA
</p>

<p align="center">
  <img alt="Laravel 13" src="https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white">
  <img alt="PHP 8.3" src="https://img.shields.io/badge/PHP-8.3-777BB4?logo=php&logoColor=white">
  <img alt="Vue 3.5" src="https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vuedotjs&logoColor=white">
  <img alt="TypeScript 6" src="https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white">
  <img alt="Inertia.js 3" src="https://img.shields.io/badge/Inertia.js-3-9553E9">
  <img alt="Tailwind CSS 4" src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="MySQL 8" src="https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white">
  <img alt="PWA instalable" src="https://img.shields.io/badge/PWA-instalable-5A0FC8">
  <img alt="MCP con OAuth 2.0" src="https://img.shields.io/badge/MCP-OAuth_2.0-0B1736">
  <img alt="PHPUnit 144 pruebas" src="https://img.shields.io/badge/PHPUnit-144_pruebas_%7C_1076_aserciones-2EA44F?logo=phpunit&logoColor=white">
</p>

> **Repositorio de presentación.** Aquí se documenta el problema, la solución, la arquitectura, capturas y la integración MCP del sistema. **No se publica el código fuente ni datos operativos.**
>
> La clínica autorizó presentar el proyecto con el nombre **IntegralVet**. Las capturas usan únicamente datos ficticios y anonimizados de demostración (`Tutor Demo`, `Paciente Demo`, teléfonos y documentos de prueba). Las cifras no corresponden a la operación real.

<p align="center">
  <img src="assets/integralvet-flujo-mcp.gif" alt="Animación: la operación de la clínica pasa por IntegralVet, se expone mediante un servidor MCP con OAuth 2.0 y llega a ChatGPT con permisos, confirmación y auditoría." width="900">
</p>

<p align="center"><em>Recorrido visual: operación → IntegralVet → servidor MCP → asistente. La animación es un GIF local incluido en el repositorio.</em></p>

---

## Índice

- [El contexto](#el-contexto)
- [La solución](#la-solución)
- [Recorrido visual del sistema](#recorrido-visual-del-sistema)
  - [Dashboard](#dashboard)
  - [Punto de venta y pagos mixtos](#punto-de-venta-y-pagos-mixtos)
  - [Caja y cartera](#caja-y-cartera)
  - [Productos, inventario y edición masiva](#productos-inventario-y-edición-masiva)
  - [Clientes, pacientes y cuentas abiertas](#clientes-pacientes-y-cuentas-abiertas)
  - [Historial de ventas y reportes](#historial-de-ventas-y-reportes)
  - [Web pública y PWA](#web-pública-y-pwa)
- [Integración MCP explicada](#integración-mcp-explicada)
  - [Cómo se conecta](#cómo-se-conecta)
  - [Cómo se controla el acceso](#cómo-se-controla-el-acceso)
  - [Qué puede consultar](#qué-puede-consultar)
  - [Qué puede registrar o asistir](#qué-puede-registrar-o-asistir)
  - [Lo que la integración no hace](#lo-que-la-integración-no-hace)
- [Arquitectura y tecnologías](#arquitectura-y-tecnologías)
- [Calidad y pruebas](#calidad-y-pruebas)
- [Estado actual y límites](#estado-actual-y-límites)
- [Personalización para otras clínicas](#personalización-para-otras-clínicas)
- [Contacto y documentación](#contacto-y-documentación)
- [Privacidad y licencia](#privacidad-y-licencia)

---

## El contexto

Una clínica veterinaria colombiana necesitaba reemplazar una operación dispersa entre una web en WordPress/WooCommerce y un punto de venta heredado que no se ajustaba a su forma real de trabajar.

El negocio vendía servicios veterinarios y productos de farmacia, pet shop y concentrados; cobraba en efectivo, tarjeta y transferencia; otorgaba crédito a clientes conocidos; y necesitaba controlar caja, inventario, cartera, pacientes y reportes sin depender de hojas de cálculo.

Problemas principales:

- **Operación fragmentada:** web, catálogo, POS, caja y reportes vivían en plataformas distintas.
- **POS heredado:** una interfaz pensada para restaurantes, con funciones que no aplicaban a una clínica.
- **Permisos demasiado amplios:** en la práctica, los cajeros podían modificar precios, descuentos y configuración.
- **Caja poco confiable:** cierres poco claros y saldos acumulados.
- **Inventario desactualizado:** sin una historia confiable de por qué cambiaba cada existencia.
- **Crédito informal:** saldos pendientes dispersos entre ventas, cuadernos y memoria del equipo.
- **Costos históricos alterados:** actualizar un precio o costo podía distorsionar la rentabilidad de ventas anteriores.
- **Pacientes y fórmulas separados del cobro:** la historia clínica vivía en otra herramienta y obligaba a repetir datos.
- **Sin acceso cómodo desde móvil:** el equipo dependía del computador del mostrador.

> **Privacidad:** no se publica el nombre legal, logotipo, fotografías, datos de contacto ni información real de clientes o pacientes. Las capturas usan una identidad y unos datos de demostración.

---

## La solución

**IntegralVet** es una aplicación de gestión construida a medida para la operación diaria de una clínica veterinaria. Reúne en un solo sistema:

- La **web pública** de la clínica.
- El **panel administrativo** con accesos rápidos e indicadores.
- El **punto de venta** con pagos mixtos, crédito, cuentas abiertas y comprobantes internos.
- La **caja** con apertura, movimientos, arqueo y cierre.
- El **inventario** con movimientos auditables y edición masiva.
- La **cartera** con abonos y antigüedad de saldos.
- Los **clientes, pacientes y cuentas abiertas** de hospitalización y cirugía.
- La **integración de solo lectura con Recorvet** para traer pacientes, tutores, fórmulas y eventos por cobrar.
- Los **reportes** de ventas, costos, ganancia bruta y márgenes.
- La **PWA instalable** para computador, tablet y celular.
- La **integración MCP con ChatGPT mediante OAuth 2.0** para consultar la operación y asistir el registro de ventas, abonos, inventario, precios y clientes.

### Cuatro pilares

| Pilar | Qué resuelve |
|---|---|
| **Vender** | Búsqueda rápida, carrito, precios editables con trazabilidad, descuentos, pagos mixtos, crédito, cuentas abiertas y comprobante interno. |
| **Controlar** | Caja con arqueo, inventario con movimientos, cartera con abonos y costos históricos por venta. |
| **Administrar** | Productos, servicios, categorías, clientes, pacientes, usuarios, permisos, configuración y auditoría. |
| **Extender** | PWA instalable, diseño adaptable, integración de lectura con Recorvet y servidor MCP con OAuth 2.0. |

---

## Recorrido visual del sistema

Todas las pantallas siguientes corresponden a la aplicación actual ejecutada con datos de demostración anonimizados.

### Dashboard

<p align="center">
  <img src="screenshots/desktop/01-dashboard.webp" alt="Panel de inicio de IntegralVet con accesos a POS, pacientes, cuentas abiertas, historial y caja" width="100%">
</p>

El inicio prioriza la operación diaria: accesos directos a punto de venta, pacientes, cuentas abiertas, historial de ventas, caja, clientes, cartera y productos. Muestra el estado de la conexión con Recorvet, los pacientes que están en la clínica, las últimas ventas y el estado del turno de caja.

### Punto de venta y pagos mixtos

<p align="center">
  <img src="screenshots/desktop/02-pos.webp" alt="Punto de venta con búsqueda, catálogo por categorías y carrito lateral" width="100%">
</p>

- Búsqueda por nombre, SKU o código de barras, con lector compatible.
- Atajos: `F2` enfoca la búsqueda, `F4` abre el cobro.
- Carrito lateral con totales siempre visibles; cerrarlo no borra la venta.
- Precio editable durante la venta, con permiso y registro del precio original, el aplicado y el usuario.
- Descuentos por línea y por venta, con motivo; los descuentos altos requieren permiso de administrador.
- Uno o varios métodos de pago en la misma venta.
- Efectivo con importe aplicado, recibido y cambio.
- Transferencia con referencia cuando el método lo exige.
- Venta de contado, pago parcial o crédito con cliente autorizado.
- Opción de traer pacientes, eventos y fórmulas desde Recorvet para cobrar sin volver a escribir los datos.
- Comprobante interno en formato térmico de 58 mm u 80 mm; también puede enviarse por correo si la clínica configura su SMTP.

<p align="center">
  <img src="screenshots/desktop/03-pago-mixto.webp" alt="Cobro mixto con efectivo y tarjeta en una misma venta, con cambio y saldo" width="100%">
</p>

<p align="center"><em>Cobro mixto: efectivo + tarjeta en una sola venta. Datos de demostración.</em></p>

> **Comprobantes internos, no DIAN.** Los comprobantes actuales son documentos internos de venta. No son facturas electrónicas ni constituyen facturación ante la DIAN.

Al confirmar una venta, el sistema descuenta stock solo de los productos que controlan inventario, registra movimientos de inventario con cantidad anterior y nueva, crea movimientos de caja por cada pago en efectivo y conserva el costo histórico de cada línea.

### Caja y cartera

<p align="center">
  <img src="screenshots/desktop/04-caja.webp" alt="Caja con fondo inicial, efectivo esperado, turnos y movimientos" width="49%">
  <img src="screenshots/desktop/05-cartera.webp" alt="Cuentas por cobrar con antigüedad de saldos y abonos" width="49%">
</p>

**Caja**

- Apertura con fondo inicial.
- Ingresos, retiros y ajustes.
- Efectivo esperado calculado desde los movimientos, no desde un saldo editado a mano.
- Cierre con conteo, diferencia y responsable.
- Historial de turnos y detalle de movimientos del turno.
- Cada pago en efectivo y cada abono en efectivo quedan reflejados en la caja.

**Cartera**

- Saldo pendiente por venta y por cliente.
- Antigüedad de la deuda en rangos 0–30, 31–60, 61–90 y más de 90 días.
- Abonos registrados como pagos de cartera, no como ventas nuevas.
- Comprobante independiente de abono.
- Exportación CSV y actualización del saldo, estado de pago y caja cuando corresponde.

### Productos, inventario y edición masiva

<p align="center">
  <img src="screenshots/desktop/06-productos.webp" alt="Catálogo de productos y servicios con precios, costos, margen y existencias" width="49%">
  <img src="screenshots/desktop/07-inventario.webp" alt="Inventario con existencias, mínimos, valorización y alertas" width="49%">
</p>

- Productos y servicios en un mismo catálogo, con tipologías y categorías.
- SKU y código de barras únicos; precio, costo, impuesto, stock mínimo y unidad.
- Los productos con ventas históricas se archivan; no se borran físicamente.
- Los servicios no afectan inventario.
- Existencias, mínimos y valorización del inventario.
- Entradas, ajustes, salidas por venta, cargos a cuentas abiertas, reembolsos y anulaciones con trazabilidad.

<p align="center">
  <img src="screenshots/desktop/08-movimientos.webp" alt="Movimientos de inventario con tipo, cantidad anterior, cantidad nueva y usuario" width="49%">
  <img src="screenshots/desktop/13-edicion-masiva.webp" alt="Editor masivo de productos tipo hoja de cálculo" width="49%">
</p>

**Edición masiva:** tabla editable con columnas configurables, pegado desde Excel o Google Sheets, ajustes de precio fijos o porcentuales, resaltado de cambios, guardado transaccional y movimiento de inventario auditado por cada producto cuyo stock cambie.

### Clientes, pacientes y cuentas abiertas

<p align="center">
  <img src="screenshots/desktop/09-clientes.webp" alt="Listado de clientes con pacientes, contacto, crédito, compras y saldo" width="49%">
  <img src="screenshots/desktop/10-cliente-detalle.webp" alt="Ficha de cliente con pacientes, ventas, saldo y abonos" width="49%">
</p>

- Búsqueda por nombre, documento, teléfono o paciente.
- Datos de contacto, crédito habilitado y límite; saldo, compras y ventas pendientes.
- Registro de abonos desde la ficha del cliente y envío de comprobantes por correo.
- Pacientes (mascotas) asociados al tutor, con especie, raza, edad, estado y última visita.

<p align="center">
  <img src="screenshots/desktop/12-pacientes.webp" alt="Pacientes de la clínica con tutor, especie, raza, estado y última visita" width="100%">
</p>

**Cuentas abiertas:** permiten acumular cargos de hospitalización, cirugía u hospitalización diurna, registrar anticipos y cobrar el saldo al cierre. La integración con **Recorvet** es de solo lectura: sincroniza tutores y pacientes cada 5 minutos y permite consultar consultas, cirugías, hospitalizaciones, eutanasias y la última fórmula de un paciente para cobrarlos desde IntegralVet. IntegralVet nunca crea ni modifica registros en Recorvet.

### Historial de ventas y reportes

<p align="center">
  <img src="screenshots/desktop/14-historial-ventas.webp" alt="Historial de ventas con filtros, estados, métodos de pago y saldos" width="100%">
</p>

<p align="center">
  <img src="screenshots/desktop/11-reportes.webp" alt="Reportes de ventas, ticket promedio, ganancia bruta, margen y ventas por día" width="100%">
</p>

- Filtros por período, cliente, estado, origen y método de pago.
- Ventas, ticket promedio, saldo pendiente, costo conocido, ganancia bruta y margen.
- **Cobertura de costos:** si falta el costo de un artículo, la ganancia se excluye del cálculo y se avisa; no se asume un margen del 100 %.
- Ventas por producto o servicio, categoría, usuario y método de pago.
- Devoluciones, anulaciones controladas por permiso, serie diaria y exportación CSV.

### Web pública y PWA

<p align="center">
  <img src="screenshots/mobile/01-dashboard.webp" alt="Panel de IntegralVet en móvil" width="30%">
  <img src="screenshots/mobile/02-pos.webp" alt="Punto de venta de IntegralVet en móvil" width="30%">
</p>

La aplicación incluye una **web pública** con servicios, especialidades, equipo, reseñas públicas de Google, preguntas frecuentes, ubicación y contacto; no tiene carrito ni checkout. El panel administrativo es una **PWA instalable** en Windows, Android, iPhone y iPad, con pantalla offline, aviso de actualización y bloqueo de escrituras sin conexión. El service worker solo cachea recursos estáticos y la pantalla offline: **no cachea clientes, ventas, comprobantes, reportes, caja ni datos de MCP**.

---

## Integración MCP explicada

MCP (**Model Context Protocol**) permite que un asistente de IA use herramientas concretas de IntegralVet sin recibir acceso libre a la base de datos. El servidor está implementado con `laravel/mcp` sobre **Streamable HTTP** y autenticación **OAuth 2.0** mediante Laravel Passport.

### Cómo se conecta

1. Un administrador activa la integración en **Configuración → Integraciones**.
2. Un usuario entra a ChatGPT desde el navegador de un computador, abre **Plugins → + → Add custom MCP server**, escribe el nombre `IntegralVet`, pega la dirección del servidor (`https://tu-dominio/mcp/integralvet`) y elige autenticación **OAuth**.
3. ChatGPT se registra como cliente OAuth (solo se permiten dominios de `chatgpt.com`, `chat.openai.com` y `platform.openai.com`) y redirige al usuario a IntegralVet.
4. La persona inicia sesión con su propio usuario de IntegralVet y pulsa **Autorizar**. El permiso queda asociado a su cuenta y a su rol.
5. Las herramientas se ejecutan en el servidor con esa identidad. El token puede revocarse desde **Cuentas conectadas** y la integración completa puede desactivarse.

> Requiere que IntegralVet esté publicado con HTTPS. Los menús y planes que permiten conectores personalizados los define ChatGPT. El flujo OAuth de registro, autorización, consulta, revocación y bloqueo está cubierto por pruebas automatizadas del proyecto.

<p align="center">
  <img src="screenshots/desktop/15-mcp-conexion.webp" alt="Configuración de la integración MCP con ChatGPT: activar, dirección del servidor, OAuth y cuentas conectadas" width="100%">
</p>

### Cómo se controla el acceso

| Control | Cómo funciona |
|---|---|
| **Interruptor de integración** | Si está desactivada, el endpoint responde `503`. El administrador puede activarla o desactivarla. |
| **HTTPS en producción** | En entorno de producción el servidor rechaza solicitudes sin HTTPS. |
| **Usuario activo y permiso `mcp.use`** | Un usuario inactivo o sin permiso recibe `403`, aunque tenga un token válido. |
| **Permisos por rol y herramienta** | Cada herramienta vuelve a comprobar permisos en el servidor. El catálogo efectivo es la intersección entre los permisos del usuario y las herramientas disponibles. |
| **Catálogo limitado** | Solo se exponen las herramientas implementadas. Las operaciones de anulación, devolución, cierre de caja, borrado, usuarios o configuración no tienen herramienta MCP. |
| **Ventas y abonos en dos pasos** | `prepare_sale` y `prepare_receivable_payment` validan y devuelven un resumen con un token de confirmación de un solo uso, ligado al usuario y a la credencial y con expiración. Sin confirmación no se registra nada. La confirmación es idempotente. |
| **Configuración explícita** | `MCP_EXPOSE_SALE_TOOLS` (activo por defecto) permite ocultar las herramientas de registro. Las herramientas de escritura no comerciales permanecen desactivadas por configuración. |
| **Auditoría** | Cada llamada a herramienta se registra en `mcp_tool_calls` con usuario, herramienta, estado, duración, hash de entrada y nombres de campos (no valores sensibles). Las operaciones de negocio dejan además rastro en la auditoría general con origen `mcp`. |
| **Revocación** | Al desconectar una cuenta desde la interfaz se revocan sus tokens OAuth; las llamadas posteriores responden `401`. |
| **Rate limiting** | Las rutas OAuth y el endpoint MCP tienen límites de solicitudes. |

### Qué puede consultar

El servidor expone **18 herramientas de consulta** (`tools/list`). Cada una respeta los permisos del usuario:

| Área | Herramientas | Permiso requerido |
|---|---|---|
| Perfil | `get_profile` | Usuario autenticado |
| Catálogo y stock | `search_products`, `get_product_stock` | POS, productos o inventario |
| Clientes y pacientes | `search_customers`, `get_customer`, `search_patients` | Ver clientes |
| Ventas y caja | `list_sales`, `sales_today`, `compare_sales_periods`, `cash_status`, `list_receivables`, `get_receipt` | Ventas, caja, cartera o comprobantes según la herramienta |
| Inventario y finanzas | `low_stock`, `profit_report` | Inventario/productos; reportes **y** costos |
| Cuentas abiertas | `list_open_accounts` | POS |
| Recorvet (solo lectura) | `recorvet_pending`, `recorvet_formula` | POS |
| Configuración de venta | `list_payment_methods` | POS o ventas |

Ejemplos de preguntas que responden estas herramientas:

- «¿Cuánto vendimos hoy?»
- «¿Cómo está la caja?»
- «¿Qué productos están por agotarse?»
- «¿Quién debe plata y hace cuántos días?»
- «Compara las ventas de este mes con las del anterior»
- «¿Cuál fue la rentabilidad del período?»
- «¿Qué pacientes hay hospitalizados y cuánto llevan?»
- «¿Qué consultas o cirugías de Recorvet están por cobrar?»
- «¿Cuál fue la última fórmula de este paciente?»

### Qué puede registrar o asistir

El servidor expone hasta **11 herramientas de registro**, siempre filtradas por el rol y por la configuración:

| Acción | Herramientas | Permiso | Confirmación |
|---|---|---|---|
| Venta (contado, mixta, crédito o mostrador) | `prepare_sale` → `confirm_sale` | POS | Token de un solo uso; la venta solo existe tras confirmar |
| Abono a cartera | `prepare_receivable_payment` → `confirm_receivable_payment` | Cobrar cartera | Token de un solo uso; el abono solo existe tras confirmar |
| Compra / entrada de inventario | `register_purchase` | Gestionar inventario | No; registra el movimiento y actualiza costo si se indica |
| Ajuste de existencias | `adjust_stock` | Gestionar inventario | No; registra movimiento auditado |
| Cambio de precios o costos | `change_prices` | Gestionar productos (costos requiere ver costos) | No |
| Crear o editar productos | `create_products`, `update_product` | Gestionar productos | No |
| Crear cliente | `create_customer` | Gestionar clientes | No |
| Cargos a cuenta abierta | `add_to_account` | POS | No cobra; suma cargos a la cuenta del paciente |

Las ventas asistidas reutilizan las mismas acciones de dominio del POS: validan stock, caja abierta, cliente, precios, descuentos, pagos y permisos, y quedan identificadas con origen `mcp`. Preparar una venta no vende: el asistente muestra el resumen y espera la confirmación explícita del usuario.

### Lo que la integración no hace

- No permite anular o devolver ventas, cerrar caja, borrar registros, gestionar usuarios ni cambiar configuración.
- No escribe en Recorvet: la integración con la historia clínica es de solo lectura.
- No genera PDF, archivos contables ni facturas electrónicas DIAN; el resumen financiero es conversacional.
- No expone un chatbot embebido ni da acceso directo a SQL.
- No incluye escrituras autónomas sin permisos ni confirmación en ventas y abonos.

<p align="center">
  <img src="screenshots/desktop/16-mcp-herramientas.webp" alt="Listado de herramientas de consulta MCP visibles en la configuración de IntegralVet" width="100%">
</p>

---

## Arquitectura y tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Laravel 13, PHP 8.3+ |
| Frontend | Inertia.js 3, Vue 3.5, TypeScript 6 |
| Estilos | Tailwind CSS 4 |
| Build | Vite 8 |
| Base de datos | MySQL 8 |
| Autenticación | Sesiones Laravel + CSRF; OAuth 2.0 con Laravel Passport para MCP |
| Roles y permisos | `spatie/laravel-permission` |
| MCP | `laravel/mcp`, Streamable HTTP |
| Código de barras | `picqer/php-barcode-generator` |
| Pruebas | PHPUnit 12 |
| PWA | Manifest, service worker e iconos propios |

```mermaid
flowchart LR
    subgraph Clinica["Operación de la clínica"]
        WEB["Web pública"]
        POS["POS y pagos mixtos"]
        CAJA["Caja y cartera"]
        INV["Productos e inventario"]
        PACI["Clientes, pacientes y cuentas abiertas"]
        REP["Reportes y auditoría"]
    end

    subgraph App["IntegralVet · Laravel 13 + MySQL 8"]
        CORE["Acciones de dominio y reglas de negocio"]
        MCP["Servidor MCP /mcp/integralvet"]
        AUTH["OAuth 2.0 + permisos por rol"]
    end

    subgraph Externo["Sistemas externos"]
        REC["Recorvet · solo lectura"]
        CHAT["ChatGPT (cliente MCP)"]
    end

    WEB --> App
    POS --> CORE
    CAJA --> CORE
    INV --> CORE
    PACI --> CORE
    REP --> CORE
    App <-->|"Lectura de pacientes, fórmulas y eventos"| REC
    CHAT <-->|"Streamable HTTP + OAuth 2.0"| MCP
    MCP --> AUTH
    MCP --> CORE
```

Decisiones relevantes:

- **Monolito Laravel con Inertia/Vue:** una sola aplicación, autenticación y base de datos para web, panel y POS.
- **Acciones de dominio transaccionales:** ventas, abonos, reembolsos, anulaciones, caja e inventario se comparten entre POS y MCP.
- **Transacciones y bloqueo de filas:** evitan ventas simultáneas con stock inconsistente.
- **Idempotencia:** ventas, abonos, reembolsos y confirmaciones MCP no se duplican por reintentos.
- **Copia histórica de costo y precio:** cambiar el catálogo hoy no altera la rentabilidad de ayer.
- **Permisos en el servidor:** la interfaz oculta acciones, pero el backend siempre decide.
- **Auditoría transversal:** cambios sensibles con usuario, fecha y valores relevantes.
- **PWA prudente:** sin caché de respuestas autenticadas ni datos de negocio.
- **Recorvet aislado:** sesión de solo lectura con credenciales cifradas; nunca modifica la historia clínica.

Más detalle en **[docs/arquitectura.md](docs/arquitectura.md)**.

---

## Calidad y pruebas

| Verificación | Resultado |
|---|---|
| Suite de pruebas automatizadas | **144 pruebas, 1076 aserciones**, sin fallos en el entorno de demostración |
| Cobertura funcional | Ventas mixtas, crédito, abonos, caja, costos históricos, servicios sin inventario, reembolsos, anulaciones, idempotencia, concurrencia de caja, catálogo, clientes, pacientes, cuentas abiertas, Recorvet, roles, MCP y edición masiva |
| Integración MCP | OAuth 2.0, permisos por rol, confirmación de ventas y abonos, idempotencia, expiración, revocación, integración desactivada (`503`) y auditoría |
| PWA | Manifest, service worker, pantalla offline, aviso de actualización y bloqueo de escrituras sin conexión verificados en navegador/emulación |

No hay porcentajes de ahorro, incrementos de productividad ni testimonios inventados. Los resultados presentados son funcionales y verificables en el proyecto.

---

## Estado actual y límites

### Implementado y verificado

Web pública, panel, POS, carrito, precios editables, descuentos, pagos mixtos, crédito, abonos, caja con arqueo, productos, servicios, categorías, inventario, movimientos, edición masiva, clientes, pacientes, cuentas abiertas, integración de lectura con Recorvet, reportes, configuración, métodos de pago, roles, auditoría, reembolsos, anulaciones, PWA e integración MCP con OAuth 2.0.

### Pendiente de validación o configuración antes de producción

- Instalación de la PWA en dispositivos físicos Windows, Android e iOS.
- Impresión térmica, lector de códigos y cajón de dinero en hardware real.
- Migración de datos reales desde el sistema anterior.
- Copias de seguridad automáticas, restauración probada y plan de recuperación.
- Despliegue con HTTPS, gestión de secretos, monitoreo y retención de logs.
- Pruebas de carga y concurrencia con volumen real.
- Autorización para el tratamiento de datos personales.
- Decisión sobre facturación electrónica DIAN.

> El proyecto se desarrolló y validó en un entorno local con datos ficticios. No se afirma que esta demostración esté en producción.

### Ampliaciones futuras (no implementadas)

Agenda de citas, historia clínica propia (la integración actual con Recorvet es solo de lectura), carnés de vacunación, seguimiento de tratamientos, WhatsApp automatizado, recordatorios, facturación electrónica DIAN, integración contable, equipos médicos, multi-sede, portal del cliente y fidelización.

---

## Personalización para otras clínicas

Este proyecto puede utilizarse como **base de desarrollo** para otras clínicas veterinarias. El valor está en adaptar un núcleo probado a cada operación.

- **Reutilizable:** POS, pagos mixtos, crédito, caja, inventario, catálogo, categorías, clientes, pacientes, cuentas abiertas, cartera, reportes, roles, auditoría, PWA y servidor MCP.
- **Adaptable:** identidad visual, datos de negocio, catálogo, métodos de pago, reglas de caja y crédito, reportes, permisos, comprobantes e integraciones.
- **Proceso sugerido:** descubrimiento → alcance → prototipo → configuración y desarrollo → migración y conciliación → capacitación → acompañamiento.

---

## Contacto y documentación

- **GitHub:** [@Cristian9518](https://github.com/Cristian9518)
- **Demostración:** abre un [issue en este repositorio](https://github.com/Cristian9518/sistema-veterinario-integralvet/issues) con el asunto **“Demostración”** y cuéntame brevemente cómo opera tu clínica.
- **Caso de estudio:** [docs/caso-de-estudio.md](docs/caso-de-estudio.md)
- **Arquitectura:** [docs/arquitectura.md](docs/arquitectura.md)
- **Funcionalidades:** [docs/funcionalidades.md](docs/funcionalidades.md)
- **Publicación y verificación:** [docs/publicacion-github.md](docs/publicacion-github.md)

El código fuente no se distribuye públicamente.

---

## Privacidad y licencia

- Los nombres de clientes, tutores, pacientes y usuarios, las cifras y el contenido operativo de las capturas son ficticios o de demostración.
- El nombre legal, logotipo, fotografías y datos de contacto del cliente fueron sustituidos o anonimizados.
- Las marcas de productos y de terceros pertenecen a sus respectivos titulares.
- El contenido de este repositorio se publica únicamente con fines de presentación. Consulta **[LICENSE](LICENSE)** antes de reutilizarlo.
