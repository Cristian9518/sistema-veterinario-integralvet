# Funcionalidades de IntegralVet

Inventario funcional del sistema con datos de demostración. Todas las pantallas y funciones descritas existen en la aplicación actual; las ampliaciones no implementadas se indican al final.

---

## 1. Web pública

- Inicio, servicios, especialidades, equipo, instalaciones, reseñas públicas de Google con atribución, preguntas frecuentes y contacto.
- Ubicación con mapa y horarios; llamados a la acción a WhatsApp y mapa.
- Formulario de contacto con consentimiento y política de privacidad.
- **No incluye** carrito, checkout ni cuentas de cliente.

## 2. Panel de inicio

- Accesos directos a punto de venta, pacientes, cuentas abiertas, historial de ventas, caja, clientes, cartera y productos.
- Estado de la conexión con Recorvet y estado del turno de caja.
- Pacientes actualmente en la clínica (hospitalización, cirugía, hospitalización diurna) y últimas ventas.

## 3. Punto de venta

- Búsqueda por nombre, SKU o código de barras; filtros por categoría.
- Atajos `F2` (buscar) y `F4` (cobrar); carrito lateral siempre visible.
- Precio editable con permiso y trazabilidad del precio original, aplicado y usuario.
- Descuentos por línea y por venta con motivo; descuentos altos requieren permiso de administrador.
- Venta de contado, pago parcial, crédito con cliente autorizado y cargos a cuentas abiertas.
- Cobro con uno o varios métodos: efectivo, tarjeta, transferencia u otro.
- Efectivo con importe aplicado, recibido y cambio; transferencia con referencia cuando el método lo exige.
- Traer pacientes, eventos y fórmulas desde Recorvet para cobrar sin volver a escribir datos.
- Comprobante interno térmico 58/80 mm y envío por correo si la clínica configura SMTP.
- **Los comprobantes son internos; no son facturas electrónicas DIAN.**

## 4. Ventas, reembolsos y anulaciones

- Historial con filtros por período, cliente, estado, origen y método de pago.
- Detalle de venta, pagos, saldo, comprobante, reimpresión y envío por correo.
- Reembolsos y anulaciones controlados por permisos, con ajuste de caja, cartera e inventario.
- Conservación del costo y precio históricos de cada línea.
- Origen de la venta identificable (POS o MCP).

## 5. Caja

- Apertura de turno con fondo inicial.
- Ingresos, retiros y ajustes de efectivo.
- Efectivo esperado calculado desde movimientos.
- Cierre con conteo, diferencia y responsable; historial de turnos.
- Reflejo de pagos en efectivo y abonos en efectivo.

## 6. Cartera

- Saldos por venta y por cliente.
- Antigüedad 0–30, 31–60, 61–90 y más de 90 días.
- Abonos registrados como pagos de cartera, con comprobante independiente y actualización de caja cuando es en efectivo.
- Exportación CSV.

## 7. Productos, servicios y categorías

- Catálogo único de productos y servicios con categoría, SKU, código de barras, precio, costo, impuesto, stock, stock mínimo, unidad, imagen y estado.
- Alertas de agotados, existencias bajas, productos sin costo e inactivos.
- Categorías con reasignación masiva y reportes por categoría.
- Archivo lógico de productos con ventas históricas.

## 8. Edición masiva

- Tabla editable tipo hoja de cálculo con columnas configurables.
- Edición de precios, costos, categorías, tipo, estado, stock y stock mínimo.
- Pegado desde Excel o Google Sheets y ajustes fijos o porcentuales.
- Resaltado de cambios, guardado transaccional y protección ante concurrencia.
- Movimiento de inventario auditado por cada producto cuyo stock cambie.

## 9. Inventario

- Existencias, mínimos y valorización.
- Entradas, compras, ajustes, salidas por venta, cargos a cuentas abiertas, reembolsos y anulaciones.
- Movimientos con usuario, fecha, cantidad anterior, cantidad nueva, origen y referencia.
- Bloqueo de stock negativo salvo regla configurada.

## 10. Clientes y pacientes

- Clientes con datos de contacto, crédito habilitado, límite, saldo, compras y ventas pendientes.
- Búsqueda por nombre, documento, teléfono o paciente.
- Abonos desde la ficha del cliente y envío de comprobantes.
- Pacientes (mascotas) con tutor, especie, raza, edad, estado y última visita.
- Sincronización de tutores y pacientes desde Recorvet.

## 11. Cuentas abiertas

- Cuentas de hospitalización, cirugía u hospitalización diurna.
- Cargos de productos o servicios, con descuento de inventario cuando corresponde.
- Anticipos y saldo a favor o pendiente.
- Cierre cobrando el saldo o cancelación controlada.
- Consulta de eventos pendientes de Recorvet (solo lectura).

## 12. Integración con Recorvet

- Conexión de solo lectura a la historia clínica de la clínica veterinaria.
- Sincronización de tutores y pacientes cada 5 minutos; pasada diaria de estados y última visita.
- Consulta de consultas, cirugías, hospitalizaciones, eutanasias y última fórmula de un paciente.
- Enlace de medicamentos de fórmula con productos de IntegralVet para cobrar más rápido.
- Credenciales cifradas y solicitud de reconexión si la sesión vence.
- **IntegralVet nunca crea ni modifica datos en Recorvet.**

## 13. Reportes

- Filtros por período (hoy, 7 días, 30 días, mes o fechas).
- Ventas, ticket promedio, saldo pendiente, costo conocido, ganancia bruta y margen.
- Exclusión explícita de artículos sin costo del cálculo de ganancia (N/D).
- Ventas por producto, categoría, usuario, método de pago, devoluciones y serie diaria.
- Exportación CSV.

## 14. Usuarios, permisos y auditoría

- Roles Administrador y Operador con permisos por acción evaluados en el servidor.
- Registro de auditoría con usuario, fecha y valores relevantes.
- Configuración de negocio, identidad visual, contacto, comprobantes, métodos de pago, reglas de venta, correo, integración MCP y usuarios.

## 15. PWA

- Instalación en Windows, Android, iPhone/iPad.
- Pantalla offline, aviso de actualización y bloqueo de escrituras sin conexión.
- Sin caché de clientes, ventas, comprobantes, reportes, caja, pacientes ni MCP.

## 16. Integración MCP con ChatGPT (OAuth 2.0)

- Servidor MCP nativo en `/mcp/integralvet`, transporte Streamable HTTP y OAuth 2.0 con Laravel Passport.
- Conexión desde ChatGPT con autorización de cada usuario de IntegralVet; solo dominios de ChatGPT permitidos como clientes OAuth.
- **18 herramientas de consulta:** perfil, productos, stock, clientes, pacientes, cuentas abiertas, cartera, ventas, caja, comparación de períodos, existencias bajas, rentabilidad, comprobantes, métodos de pago y consultas de solo lectura a Recorvet.
- **11 herramientas de registro** según rol y configuración: venta y abono en dos pasos con token de confirmación de un solo uso; compras/entradas de inventario, ajustes de stock, cambios de precios, creación/edición de productos, creación de clientes y cargos a cuentas abiertas.
- Control de acceso por integración activada, HTTPS, usuario activo, permiso `mcp.use`, permisos por herramienta, configuración de exposición y revocación de tokens.
- Ventas y abonos comparten las acciones del POS, son idempotentes y quedan auditados con origen `mcp`.
- No permite anular/devolver ventas, cerrar caja, borrar, gestionar usuarios/configuración ni escribir en Recorvet.

---

## 17. Pendiente de validación o no implementado

**Pendiente antes de producción:** instalación PWA en dispositivos físicos, impresora térmica, lector de códigos, cajón de dinero, migración de datos reales, copias de seguridad y restauración, HTTPS, monitoreo, pruebas de carga y decisión DIAN.

**No implementado:** agenda de citas, historia clínica propia, carné de vacunación, seguimiento de tratamientos, WhatsApp automatizado, recordatorios, facturación electrónica DIAN, contabilidad, equipos médicos, multi-sede, portal del cliente, fidelización.

---

**Volver al [README](../README.md)** · **Ver [arquitectura](arquitectura.md)**
