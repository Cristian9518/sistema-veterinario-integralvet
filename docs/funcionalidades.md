# Funcionalidades

**Veterinaria Demo — inventario funcional del sistema**

Este documento describe qué hace cada módulo, qué problema resuelve y cómo beneficia la operación diaria de una clínica veterinaria. Está basado en el sistema construido y validado en un entorno local con datos de demostración.

> El nombre del cliente, su identidad visual y sus datos fueron anonimizados. Las cifras y los nombres que aparecen en las capturas son ficticios.

---

## Índice

1. [Web pública](#1-web-pública)
2. [Panel de inicio](#2-panel-de-inicio)
3. [Punto de venta](#3-punto-de-venta)
4. [Historial de ventas](#4-historial-de-ventas)
5. [Pagos mixtos](#5-pagos-mixtos)
6. [Ventas a crédito](#6-ventas-a-crédito)
7. [Cuentas por cobrar y abonos](#7-cuentas-por-cobrar-y-abonos)
8. [Caja](#8-caja)
9. [Productos y servicios](#9-productos-y-servicios)
10. [Categorías](#10-categorías)
11. [Inventario y movimientos](#11-inventario-y-movimientos)
12. [Edición masiva](#12-edición-masiva)
13. [Clientes](#13-clientes)
14. [Reportes financieros](#14-reportes-financieros)
15. [Configuración del negocio](#15-configuración-del-negocio)
16. [Métodos de pago](#16-métodos-de-pago)
17. [Usuarios y permisos](#17-usuarios-y-permisos)
18. [Auditoría](#18-auditoría)
19. [Reembolsos y anulaciones](#19-reembolsos-y-anulaciones)
20. [Perfil del usuario](#20-perfil-del-usuario)
21. [Integración MCP](#21-integración-mcp)
22. [Aplicación instalable PWA](#22-aplicación-instalable-pwa)
23. [Lo que no está implementado](#23-lo-que-no-está-implementado)

---

## 1. Web pública

**Qué hace:** presenta la clínica, sus servicios, especialidades, historia, equipo, instalaciones, convenios, reseñas públicas de Google, preguntas frecuentes, ubicación con mapa, horarios y canales de contacto. Incluye formulario de contacto con consentimiento y política de privacidad.

**Problema que resuelve:** la web anterior mezclaba estilos, conservaba una tienda que la clínica no utilizaba y no comunicaba con claridad la propuesta de valor.

**Beneficio:** una presencia digital coherente con la calidad del servicio, sin carrito ni checkout innecesarios, con llamados a la acción directos a WhatsApp y al mapa.

**Nota:** la web pública no forma parte de la PWA administrativa y no incluye manifest, service worker ni instalación.

---

## 2. Panel de inicio

**Qué hace:** reúne indicadores del día, ventas recientes, métodos de pago, cartera pendiente, existencias bajas y estado de la caja.

**Problema que resuelve:** el equipo no tenía una vista única para saber cómo iba la operación.

**Beneficio:** el propietario o administrador entiende el estado del negocio en segundos y puede entrar a la acción correspondiente.

---

## 3. Punto de venta

**Qué hace:** permite buscar productos o servicios por nombre, SKU o código de barras, agregar al carrito, ajustar cantidades, editar precio cuando está permitido, aplicar descuentos, seleccionar cliente, cobrar con uno o varios métodos y generar un comprobante interno.

**Problema que resuelve:** el POS anterior era lento, heredado y con funciones que no aplicaban a la clínica.

**Beneficio:** venta más rápida, menos errores de captura y una experiencia consistente para el cajero.

**Detalles:**

- Búsqueda por nombre, SKU o código de barras.
- `F2` enfoca la búsqueda; `F4` abre el cobro; `/` enfoca la búsqueda; `Enter` agrega el producto cuando el código coincide.
- Carrito lateral con totales siempre visibles; cerrarlo no borra la venta.
- El carrito se abre automáticamente al agregar un producto.
- Precio editable con permiso, sin modificar el precio del catálogo.
- Descuento por línea con motivo.
- Selección de cliente o venta de mostrador.
- Cobro con uno o varios métodos.
- Comprobante interno de 58 mm u 80 mm.
- Actualización automática de inventario y caja.

---

## 4. Historial de ventas

**Qué hace:** lista ventas por fecha, cliente, estado, forma de pago y origen; permite abrir el detalle, reimprimir el comprobante, registrar reembolsos y anular ventas según permisos.

**Problema que resuelve:** el historial anterior estaba atrapado en una plataforma pesada y poco transparente.

**Beneficio:** consulta rápida para atención al cliente, control de caja y resolución de novedades.

**Detalles:**

- Filtros por texto, estado de pago y rango de fechas.
- Estado de pago: pagado, parcial o pendiente.
- Origen de la venta, incluido el origen MCP.
- Reimpresión del comprobante interno.
- Detalle de pagos, cliente, cajero y saldo.
- Reembolsos y anulaciones con trazabilidad.

---

## 5. Pagos mixtos

**Qué hace:** una sola venta puede tener varios pagos: efectivo, tarjeta, transferencia u otro. El efectivo registra importe aplicado, recibido y cambio; la transferencia puede exigir referencia.

**Problema que resuelve:** la operación real no siempre se paga con un solo método, y el sistema anterior no lo representaba con comodidad.

**Beneficio:** el cajero cobra como el cliente paga, sin inventar ventas separadas ni perder el detalle por método.

**Detalles:**

- Varios métodos en una misma venta.
- Cada pago queda registrado por separado.
- Solo los métodos que afectan caja generan movimiento de caja.
- El comprobante muestra el desglose por método.
- El sistema valida que los importes aplicados no superen el total.

---

## 6. Ventas a crédito

**Qué hace:** permite dejar saldo pendiente cuando hay cliente autorizado y permiso de crédito. La venta queda con estado de pago parcial o pendiente.

**Problema que resuelve:** el fiado o crédito informal no tenía un flujo claro ni un control centralizado.

**Beneficio:** la cartera nace desde la venta y queda asociada al cliente, con reglas y permisos.

**Detalles:**

- Requiere cliente y permiso `sales.credit`.
- Puede convivir con un pago inicial.
- Respeta el límite de crédito del cliente cuando la regla está habilitada.
- El saldo se cobra después mediante abonos.

---

## 7. Cuentas por cobrar y abonos

**Qué hace:** muestra saldos por venta y por cliente, antigüedad 0–30/31–60/61–90/90+ días, historial de abonos y comprobante de abono.

**Problema que resuelve:** los saldos pendientes se dispersaban y era difícil saber quién debía y desde cuándo.

**Beneficio:** seguimiento de cartera, cobro más ordenado y conciliación entre venta, abono y caja.

**Detalles:**

- Los abonos son pagos de cartera, no ventas nuevas.
- Actualizan saldo, total pagado y estado de pago.
- Generan movimiento de caja cuando el método afecta efectivo.
- Tienen comprobante independiente.
- Se pueden registrar desde la ficha del cliente o desde cartera.

---

## 8. Caja

**Qué hace:** abre y cierra turnos, registra ingresos, retiros y ajustes, calcula el efectivo esperado desde los movimientos, compara con el conteo y guarda la diferencia.

**Problema que resuelve:** los cierres no eran claros y los saldos se acumulaban.

**Beneficio:** arqueo ordenado, responsabilidad por turno y base confiable para la conciliación diaria.

**Detalles:**

- Apertura con fondo inicial.
- Ingresos, retiros y ajustes.
- Efectivo esperado = fondo inicial + movimientos.
- Cierre con conteo, diferencia y responsable.
- Historial de turnos.
- Solo una caja abierta por operación; la apertura concurrente está protegida.
- Los pagos y abonos en efectivo se reflejan en el turno correspondiente.

---

## 9. Productos y servicios

**Qué hace:** crea y edita nombre, tipo (producto o servicio), categoría, SKU, código de barras, descripción, precio, costo, impuesto, control de inventario, stock, stock mínimo, unidad, imagen y estado.

**Problema que resuelve:** el catálogo anterior estaba mezclado con la lógica de la tienda y no distinguía con claridad productos y servicios.

**Beneficio:** un catálogo único para el POS, con historial y sin perder productos que ya tienen ventas.

**Detalles:**

- SKU y código de barras únicos.
- Los servicios no controlan inventario ni generan movimientos.
- Los productos con ventas históricas se archivan; no se borran físicamente.
- El costo es opcional; si falta, la ganancia se muestra como **N/D**.
- El precio y el costo se copian a la línea de venta al momento de vender.
- Búsqueda por nombre, SKU o código de barras.

---

## 10. Categorías

**Qué hace:** crea, edita, activa y organiza categorías; muestra productos asociados y permite reasignarlos de forma masiva.

**Problema que resuelve:** el catálogo crecía sin una estructura clara para navegar o reportar.

**Beneficio:** mejor organización del POS, reportes por categoría y mantenimiento más sencillo.

**Detalles:**

- Categorías de productos y servicios.
- Reasignación masiva antes de eliminar una categoría.
- Reportes agrupados por categoría.

---

## 11. Inventario y movimientos

**Qué hace:** registra entradas, ajustes, ventas, reembolsos y cambios de stock con usuario, cantidad anterior, cantidad nueva, tipo, notas y origen.

**Problema que resuelve:** el inventario estaba desactualizado y no había una historia confiable de por qué cambiaba.

**Beneficio:** trazabilidad, reposición más informada y posibilidad de auditar diferencias.

**Detalles:**

- Existencias, mínimos y valorización.
- Alertas de existencias bajas y agotados.
- Stock negativo bloqueado por defecto; se puede habilitar con una regla.
- Los servicios no afectan inventario.
- Los reembolsos y anulaciones restauran stock cuando corresponde.
- Cada movimiento conserva el usuario y la referencia de la operación.

---

## 12. Edición masiva

**Qué hace:** presenta una tabla tipo hoja de cálculo con columnas configurables. Permite editar precios, costos, categorías, tipo, estado, stock y stock mínimo; navegar con Tab/Enter; pegar bloques desde Excel o Google Sheets; seleccionar varios productos; aplicar ajustes de precio fijos o porcentuales; crear filas; resaltar cambios y guardar todo en una sola operación transaccional.

**Problema que resuelve:** actualizar muchos precios o productos desde formularios individuales era lento; la clínica venía de un editor masivo de WooCommerce.

**Beneficio:** mantenimiento del catálogo mucho más rápido, con cálculo automático de diferencias de inventario y movimiento auditado por producto.

**Detalles:**

- 30 filas por página, con conservación de cambios al cambiar de página.
- Pegado de bloques desde hojas de cálculo.
- Ajuste de precio fijo o porcentual.
- Validación de precios negativos, referencias duplicadas y stock inválido.
- Si una fila falla, se revierte el lote completo.
- El stock se calcula contra la existencia actual para no sobrescribir movimientos concurrentes.
- Los cambios de stock no se guardan hasta pulsar Guardar.

---

## 13. Clientes

**Qué hace:** busca por nombre, teléfono o documento; muestra contacto, crédito, saldo, compras, ventas pendientes y abonos; permite crear clientes y registrar abonos desde la ficha.

**Problema que resuelve:** la información del cliente estaba repartida entre la venta, la cartera y la memoria del equipo.

**Beneficio:** atención más rápida, cartera contextual y mejor seguimiento comercial.

**Detalles:**

- Crédito habilitado y límite.
- Saldo y compras.
- Ventas pendientes y abonos.
- Los clientes con historial se archivan; no se borran físicamente.
- Búsqueda por documento o teléfono.

---

## 14. Reportes financieros

**Qué hace:** filtra por período y muestra ventas, promedio, saldo pendiente, costo conocido, ganancia bruta, margen, cobertura de costos, ventas por producto/servicio, categoría, usuario, métodos de pago, devoluciones y serie diaria. Exporta CSV.

**Problema que resuelve:** no había una lectura financiera clara y trazable de la operación.

**Beneficio:** el propietario puede revisar rentabilidad y mezcla de pagos sin depender de hojas de cálculo externas.

**Detalles:**

- Si un artículo no tiene costo, la ganancia se muestra como **N/D**, no como 100 %.
- La ganancia es **bruta**, no utilidad neta del negocio.
- Los costos y precios históricos no se recalculan.
- Exportación CSV.
- Filtro por rango de fechas.

---

## 15. Configuración del negocio

**Qué hace:** administra datos comerciales, contacto, comprobantes, métodos de pago, reglas de venta, integración MCP, usuarios y auditoría desde pestañas.

**Problema que resuelve:** los datos de la web, el POS y los recibos no siempre coincidían.

**Beneficio:** una fuente central para el nombre, logotipo, contacto, horario, notas legales y comportamiento del POS.

**Detalles:**

- Datos del negocio y contacto.
- Logotipo y comprobantes.
- Tamaño de papel 58/80 mm.
- Texto legal configurable.
- Reglas de venta: precio editable, descuentos, crédito, stock negativo.
- Integración MCP.
- Usuarios y auditoría.

---

## 16. Métodos de pago

**Qué hace:** crea y edita efectivo, tarjeta, transferencia y otros; define si requieren referencia y si afectan caja; protege el método Efectivo; permite desactivar métodos con historial sin borrar sus movimientos.

**Problema que resuelve:** los métodos de pago no estaban gobernados por reglas comunes.

**Beneficio:** cobros consistentes, reportes por método y conservación del historial.

**Detalles:**

- Efectivo no se puede eliminar.
- Los métodos con historial se desactivan, no se borran.
- Solo los métodos que afectan caja generan movimientos de caja.
- Algunos métodos pueden exigir referencia.

---

## 17. Usuarios y permisos

**Qué hace:** administra cuentas y roles **Administrador** y **Operador**. El administrador controla configuración, usuarios, auditoría, reembolsos, anulaciones, crédito y descuentos altos. El operador realiza la operación diaria según sus permisos.

**Problema que resuelve:** todos los cajeros tenían permisos de administrador.

**Beneficio:** menor riesgo operativo, responsabilidades claras y posibilidad de auditar acciones sensibles.

**Detalles:**

- Permisos por acción, evaluados en el servidor.
- El administrador puede gestionar usuarios, configuración y auditoría.
- El operador accede a POS, ventas, caja, productos, inventario, clientes, cartera y reportes según su rol.
- Los usuarios no se eliminan durante cambios de rol.
- Las acciones sensibles quedan auditadas.

---

## 18. Auditoría

**Qué hace:** registra cambios de productos, ventas, pagos, abonos, caja, inventario, clientes, usuarios, configuración y credenciales MCP. Presenta los eventos en lenguaje claro, con usuario y fecha.

**Problema que resuelve:** no había una historia central de quién cambió qué.

**Beneficio:** control interno, soporte y capacidad de reconstruir una operación.

**Detalles:**

- Valores anteriores y nuevos cuando corresponde.
- Origen de la operación, incluido MCP.
- Registro de credenciales creadas, actualizadas y revocadas.
- Solo el administrador accede a la auditoría.

---

## 19. Reembolsos y anulaciones

**Qué hace:** permite devolver total o parcialmente una venta, restaurar stock si corresponde y ajustar caja o saldo; la anulación conserva la venta y registra motivo, usuario e idempotencia.

**Problema que resuelve:** las devoluciones informales rompen el inventario y la caja.

**Beneficio:** correcciones controladas sin borrar historia.

**Detalles:**

- Reembolso total o parcial.
- Ajuste primero al saldo pendiente y luego a la caja, según corresponda.
- Restauración de stock cuando se solicita.
- Movimiento de caja negativo solo para devoluciones en efectivo.
- La venta nunca se elimina.
- La anulación usa una acción de dominio y conserva la trazabilidad.

---

## 20. Perfil del usuario

**Qué hace:** permite editar nombre, correo y fotografía, y cambiar la contraseña con confirmación de la actual.

**Problema que resuelve:** la gestión de la cuenta dependía del administrador.

**Beneficio:** autonomía del usuario sin alterar su rol ni sus permisos.

---

## 21. Integración MCP

**Qué hace:** conecta el sistema con Codex/ChatGPT Desktop mediante un servidor MCP nativo. Expone 14 herramientas de consulta y, de forma opt-in por credencial, `prepare_sale` y `confirm_sale`.

**Problema que resuelve:** consultar ventas, caja, inventario o cartera exigía navegar por el panel o pedir un reporte.

**Beneficio:** el usuario puede preguntar en lenguaje natural y recibir respuestas basadas en datos reales, con permisos, confirmación y auditoría.

**Detalles:**

- Transporte Streamable HTTP.
- Autenticación con Bearer Token.
- Token guardado solo como hash SHA-256.
- Permisos efectivos por intersección usuario/credencial.
- Confirmación de ventas con token de un solo uso y expiración.
- Auditoría de cada llamada.
- Revocación inmediata.
- Integración desactivada responde `503`.

**Consultas verificadas:** ventas del día, estado de caja, rentabilidad, stock bajo, cartera, comparación de períodos, productos, stock, comprobantes y métodos de pago.

**Escrituras habilitadas:** `prepare_sale` y `confirm_sale`, solo en credenciales configuradas para ello.

**Implementadas pero deshabilitadas:** abonos, creación de clientes y entradas de inventario.

**No disponible:** chatbot embebido, integración con el chat convencional de ChatGPT, generación de PDF o facturas electrónicas y escrituras autónomas sin confirmación.

---

## 22. Aplicación instalable PWA

**Qué hace:** permite instalar el panel administrativo como aplicación independiente en Windows, Android, iPhone y iPad. Incluye manifest, service worker, iconos, pantalla offline, aviso de actualización y bloqueo de escrituras cuando el servidor no está disponible.

**Problema que resuelve:** entrar cada vez al navegador y escribir la dirección resulta incómodo en la operación diaria.

**Beneficio:** acceso directo, experiencia de app, diseño adaptable y actualizaciones centralizadas sin reinstalar.

**Detalles:**

- Instalación desde Chrome, Edge o Safari.
- Manifest y service worker con alcance `/app`.
- Caché solo de recursos estáticos y pantalla offline.
- No cachea HTML autenticado, clientes, ventas, comprobantes, reportes, caja ni MCP.
- No hay ventas offline.
- Aviso de nueva versión.
- Actualización bloqueada durante una venta o cambios pendientes.
- La instalación física en dispositivos y la impresión térmica están pendientes de validación.

---

## 23. Lo que no está implementado

Las siguientes funcionalidades **no forman parte del estado actual**. Se mencionan como posibilidades de ampliación, no como características disponibles:

- Agenda de citas.
- Gestión de pacientes veterinarios.
- Historia clínica.
- Carnés de vacunación.
- Seguimiento de tratamientos.
- WhatsApp automatizado o recordatorios.
- Facturación electrónica DIAN.
- Integración contable.
- Integración con equipos médicos.
- Multi-sede operativa.
- Compras y proveedores.
- Portal del cliente.
- Fidelización.
- Ventas offline.
- Copias de seguridad automáticas desde la aplicación.
- 2FA y CSP estricta.

> Cualquier ampliación debe planificarse con la clínica según su operación, su presupuesto y sus prioridades, no por moda tecnológica.

---

**Volver al [README](../README.md)** · **Ver [arquitectura](arquitectura.md)** · **Ver [caso de estudio](caso-de-estudio.md)**
