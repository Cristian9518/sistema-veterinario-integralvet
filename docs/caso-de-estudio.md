# Caso de estudio: IntegralVet

## De una operación dispersa a un sistema a medida

IntegralVet es un sistema de gestión y punto de venta para una clínica veterinaria colombiana, construido a medida alrededor de su operación real. Este documento resume el contexto, las decisiones técnicas y los resultados verificables.

> **Nota de privacidad:** el nombre legal, logotipo, fotografías, datos de contacto y la información real de la operación fueron anonimizados. Las capturas y cifras de este documento corresponden a un entorno de demostración con datos ficticios. La clínica autorizó presentar el proyecto con el nombre **IntegralVet**. El código fuente no se publica.

---

## 1. Contexto y problema

La clínica operaba con una web en WordPress/WooCommerce y un punto de venta heredado pensado para restaurantes. El negocio vende servicios veterinarios y productos de farmacia, pet shop y concentrados; cobra en efectivo, tarjeta y transferencia; otorga crédito a clientes conocidos; y necesita controlar caja, inventario, cartera y pacientes.

Dolores principales:

- Operación fragmentada entre web, catálogo, POS, caja y reportes.
- Permisos demasiado amplios para cajeros.
- Cierres de caja poco confiables y saldos acumulados.
- Inventario sin trazabilidad de cada cambio.
- Crédito informal disperso entre ventas y cuadernos.
- Costos históricos alterados al actualizar el catálogo.
- Historia clínica y fórmulas en otra herramienta, con datos repetidos al cobrar.
- Dependencia del computador del mostrador.

---

## 2. Alcance de la solución

IntegralVet reúne en una sola aplicación Laravel:

- **Web pública:** servicios, especialidades, equipo, reseñas públicas de Google, preguntas frecuentes, ubicación y contacto; sin carrito ni checkout.
- **Panel administrativo:** acceso rápido a POS, pacientes, cuentas abiertas, historial, caja, clientes, cartera, productos y reportes.
- **POS:** búsqueda por nombre/SKU/código de barras, carrito, precios editables con permisos, descuentos, pagos mixtos, crédito, cuentas abiertas y comprobantes internos.
- **Caja:** apertura, movimientos, arqueo, cierre e historial.
- **Cartera:** saldos, antigüedad, abonos y comprobantes.
- **Catálogo e inventario:** productos y servicios, categorías, stock, mínimos, valorización, movimientos auditados y edición masiva.
- **Clientes y pacientes:** ficha, crédito, saldos, mascotas y última visita.
- **Cuentas abiertas:** hospitalización, cirugía y hospitalización diurna con cargos y anticipos.
- **Recorvet (solo lectura):** sincronización de tutores y pacientes cada 5 minutos, consulta de eventos por cobrar y última fórmula.
- **Reportes:** ventas, ticket promedio, costo conocido, ganancia bruta, margen, categorías, usuarios, métodos de pago y exportación CSV.
- **PWA:** instalable, adaptable, con pantalla offline y bloqueo de escrituras sin conexión.
- **MCP con OAuth 2.0:** consultas y registro asistido desde ChatGPT con permisos, confirmación y auditoría.

---

## 3. Decisiones técnicas destacadas

### 3.1 Monolito Laravel con Inertia/Vue

Una sola aplicación sirve la web pública y el panel administrativo. Comparte autenticación, reglas y base de datos; evita microservicios y una API SPA adicional para un equipo pequeño.

### 3.2 Reglas de negocio en acciones de dominio

Vender, abonar, reembolsar, anular, abrir/cerrar caja, ajustar inventario y cargar cuentas abiertas se implementaron como acciones transaccionales. El POS y MCP usan las mismas acciones, evitando reglas duplicadas.

### 3.3 Dinero en centavos y costos históricos

Las operaciones internas usan centavos enteros. Cada línea de venta conserva precio y costo aplicados; cambiar el catálogo hoy no altera la rentabilidad de ayer. Si un artículo no tiene costo, la ganancia se excluye y se informa (N/D) en lugar de asumir 100 % de margen.

### 3.4 Concurrencia e idempotencia

Ventas y abonos usan transacciones, bloqueo de filas y claves únicas. Reintentar una operación devuelve el resultado existente. En caja se evita abrir dos turnos simultáneos y en edición masiva se detectan cambios concurrentes de stock.

### 3.5 Privacidad y permisos en el servidor

Roles Administrador y Operador con permisos por acción. La interfaz oculta opciones, pero el servidor decide. La auditoría registra cambios sensibles. La PWA no cachea respuestas autenticadas ni datos de negocio. La conexión con Recorvet es de solo lectura y sus credenciales se guardan cifradas.

### 3.6 IA acotada mediante MCP

No se entregó a la IA acceso libre a MySQL ni una API de lenguaje dentro de Laravel. Se expusieron **29 herramientas concretas** (18 de consulta y 11 de registro) mediante un servidor MCP con OAuth 2.0, permisos por rol, confirmación de un solo uso en ventas y abonos, auditoría y posibilidad de desactivar la integración.

---

## 4. Integración MCP en detalle

- **Transporte:** Streamable HTTP en `/mcp/integralvet`.
- **Autenticación:** OAuth 2.0 con Laravel Passport; clientes OAuth restringidos a dominios de ChatGPT.
- **Identidad:** cada persona conecta ChatGPT autorizando con su usuario de IntegralVet; las herramientas se ejecutan con sus permisos.
- **Consulta (18):** perfil, productos, stock, clientes, pacientes, cuentas abiertas, cartera, ventas, caja, comparación de períodos, existencias bajas, rentabilidad, comprobantes, métodos de pago, eventos y fórmulas de Recorvet (solo lectura).
- **Registro (11):** venta y abono en dos pasos (`prepare_*` → `confirm_*` con token de un solo uso), compras/entradas de inventario, ajustes de stock, cambios de precios, creación/edición de productos, creación de clientes y cargos a cuentas abiertas.
- **Control:** interruptor de integración (`503` al desactivar), HTTPS en producción, usuario activo, permiso `mcp.use`, permisos por herramienta, configuración de exposición, revocación de tokens y auditoría de cada llamada.
- **Límites:** sin herramientas para anular/devolver ventas, cerrar caja, borrar, gestionar usuarios/configuración ni escribir en Recorvet.

---

## 5. Resultados verificables

| Área | Resultado |
|---|---|
| Aplicación funcional en entorno local | Web pública, panel, POS, pacientes, cuentas abiertas, caja, inventario, cartera, reportes, PWA y MCP |
| Pruebas automatizadas | 144 pruebas, 1076 aserciones, sin fallos |
| POS y caja | Ventas mixtas, crédito, abonos, reembolsos, anulaciones, costos históricos e idempotencia |
| Catálogo | Búsqueda, categorías, stock, mínimos, valorización, edición masiva y movimientos auditados |
| Recorvet | Sincronización de pacientes/tutores y consulta de eventos y fórmulas en modo solo lectura |
| PWA | Manifest, service worker, offline, actualización e instalabilidad verificados en navegador/emulación |
| MCP | OAuth 2.0, permisos, ventas/abonos con confirmación, idempotencia, expiración, revocación, `503` y auditoría |

No se incluyen porcentajes de ahorro ni testimonios porque no se han medido formalmente.

---

## 6. Límites y aprendizajes

**Pendiente antes de producción:** HTTPS, copias de seguridad y restauración probadas, gestión de secretos, monitoreo, autorización de datos personales, pruebas de carga, validación de impresora/lector/cajón, migración conciliada y decisión sobre facturación electrónica DIAN.

**No implementado:** agenda de citas, historia clínica propia, carné de vacunación, WhatsApp automatizado, facturación DIAN, contabilidad, equipos médicos, multi-sede, portal del cliente y fidelización.

**Aprendizajes:**

1. Un sistema a medida vale cuando se diseña alrededor del flujo real de trabajo, no cuando replica una plantilla genérica.
2. La trazabilidad de caja, inventario y costos es tan importante como la velocidad del POS.
3. La IA resulta útil cuando sus herramientas son acotadas, los permisos se verifican en el servidor y las operaciones financieras exigen confirmación.
4. La integración con sistemas existentes debe tener límites claros: Recorvet aporta datos de solo lectura sin convertirse en un riesgo de escritura.
5. La privacidad se sostiene con datos de demostración, anonimización y ausencia de código y credenciales en el repositorio.

---

**Volver al [README](../README.md)** · **Ver [arquitectura](arquitectura.md)** · **Ver [funcionalidades](funcionalidades.md)**
