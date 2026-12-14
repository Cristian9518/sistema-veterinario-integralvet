# Caso de estudio

## Veterinaria Demo: de una operación dispersa a un sistema a medida

**Sector:** clínica veterinaria  
**País:** Colombia  
**Tipo de solución:** aplicación de gestión, punto de venta, PWA e integración con IA  
**Rol:** relevamiento, diseño de producto, desarrollo full-stack, pruebas y documentación  
**Stack:** Laravel 13, Inertia.js 3, Vue 3.5, TypeScript 6, Tailwind CSS 4, MySQL 8  
**Estado:** implementado y validado en entorno local con datos de demostración

> **Nota de privacidad:** el nombre del cliente, su logotipo, sus fotografías, sus datos de contacto y la información real de su operación fueron anonimizados. La identidad **Veterinaria Demo** y todas las cifras de este documento son ficticias o de demostración. El código fuente no se publica.

---

## 1. El punto de partida

La clínica atendía consulta, imágenes diagnósticas, laboratorio, cirugía, hospitalización diurna, vacunación y procedimientos. Además, vendía productos de farmacia, concentrados, accesorios y pet shop. Era un negocio con dos naturalezas al mismo tiempo: **servicios veterinarios** y **venta de mostrador**.

Su operación digital estaba repartida:

- Una web institucional construida sobre WordPress.
- Una tienda WooCommerce que la clínica no utilizaba para vender en línea.
- Un punto de venta heredado, con una interfaz y funciones pensadas para restaurantes.
- Caja, inventario, crédito y reportes que dependían de procesos manuales o de la memoria del equipo.

La clínica no necesitaba “otra página web” ni “otro POS genérico”. Necesitaba una herramienta que entendiera su forma real de vender, cobrar, inventariar y otorgar crédito.

---

## 2. El reto

El encargo se podía resumir en una frase:

> **Construir un sistema propio que reemplace la dependencia operativa de WordPress, WooCommerce y el POS heredado, sin convertir el proyecto en un ERP sobredimensionado.**

Eso implicaba resolver varias tensiones:

### 2.1 Vender rápido sin perder control

El mostrador necesita velocidad. Pero la velocidad no puede significar saltarse reglas de stock, caja, permisos o precios. El reto era diseñar un POS ágil con controles fuertes detrás.

### 2.2 Cobrar como ocurre en la vida real

Una venta puede pagarse con efectivo y tarjeta, con transferencia, con un pago parcial o a crédito. El sistema anterior no representaba bien esa realidad. Había que permitir **pagos mixtos** sin inventar ventas separadas.

### 2.3 Controlar la caja

Los cierres no eran claros y los saldos se acumulaban. El sistema debía calcular el efectivo esperado desde los movimientos, compararlo con el conteo y dejar registro de la diferencia.

### 2.4 Ordenar el inventario

Las existencias no reflejaban la realidad. Cada cambio debía tener una causa, un usuario y una cantidad anterior y nueva. Los servicios no debían afectar inventario.

### 2.5 Gestionar el crédito

El fiado informal necesitaba un flujo: cliente autorizado, permiso, saldo, abono y antigüedad. Un abono no es una venta nueva; es un pago de cartera.

### 2.6 Conservar la historia

Actualizar un precio o un costo no podía distorsionar la rentabilidad de una venta anterior. Cada línea de venta debía guardar una copia del precio y del costo aplicados.

### 2.7 Separar responsabilidades

Todos los usuarios no podían hacerlo todo. La operación diaria y las decisiones sensibles —precios, descuentos altos, reembolsos, anulaciones, usuarios, configuración— debían quedar separadas.

### 2.8 Trabajar desde cualquier dispositivo

El equipo necesitaba acceso desde el computador del mostrador, una tablet o un celular. Instalar un sistema pesado no era una opción.

---

## 3. El diagnóstico

Antes de escribir código se revisó la operación y se identificaron decisiones que cambiarían el producto:

- **La tienda en línea era un lastre.** WooCommerce agregaba carrito, checkout, cuentas de cliente y cientos de productos indexados que la clínica no vendía por internet.
- **El POS heredado no hablaba el idioma de la clínica.** Tenía funciones de restaurante y una interfaz que no facilitaba la venta veterinaria.
- **Los permisos eran demasiado amplios.** En la práctica, los cajeros podían actuar como administradores.
- **La caja no era el centro.** Los cierres no se trataban como un ritual operativo.
- **El inventario no tenía historia.** No había una respuesta confiable a “¿por qué cambió esta existencia?”.
- **El crédito estaba fuera del sistema.**
- **La web no comunicaba la calidad del servicio.** Mezclaba estilos, datos de contacto inconsistentes y una tienda que confundía.
- **No existía una capa de consulta en lenguaje natural.** Todo requería navegar el panel o pedir un reporte.

La conclusión fue clara: **no había que replicar WooCommerce ni el POS anterior. Había que diseñar un producto para la clínica.**

---

## 4. El enfoque

El proyecto se abordó como un producto, no como una lista de pantallas:

1. **Entender el flujo real:** venta, cobro, caja, inventario, cartera y reportes.
2. **Definir reglas de negocio explícitas:** qué se puede hacer, quién puede hacerlo y qué queda registrado.
3. **Construir un núcleo transaccional:** acciones reutilizables para vender, abonar, reembolsar, anular, abrir caja y ajustar inventario.
4. **Diseñar dos experiencias:** web pública y panel administrativo, con una sola autenticación.
5. **Preparar el sistema para crecer:** PWA, MCP y una arquitectura que permita añadir módulos sin reescribir el POS.
6. **No sobreprometer:** cada funcionalidad se clasificó como implementada, pendiente de validación o ampliación futura.

---

## 5. La solución

### 5.1 Una sola aplicación

**Veterinaria Demo** reúne en un monolito Laravel:

- Web pública.
- Panel administrativo.
- POS.
- Historial de ventas.
- Caja.
- Cuentas por cobrar.
- Productos, servicios y categorías.
- Inventario.
- Edición masiva.
- Clientes.
- Reportes.
- Configuración.
- Usuarios, permisos y auditoría.
- PWA.
- Servidor MCP.

La web pública y el panel comparten autenticación y reglas, pero tienen experiencias separadas. No hay una API SPA intermedia ni microservicios.

### 5.2 Punto de venta

El POS se diseñó para el mostrador:

- Búsqueda por nombre, SKU o código de barras.
- Atajos `F2`, `F4`, `/` y `Enter`.
- Carrito lateral que no se borra al cerrarlo.
- Precio editable con permiso y trazabilidad.
- Descuentos por línea con motivo.
- Pagos mixtos.
- Crédito con cliente autorizado.
- Comprobante interno de 58 mm u 80 mm.
- Actualización automática de inventario y caja.

Una venta típica se completa con pocos pasos y sin cambiar de aplicación.

### 5.3 Caja y cartera

La caja se calcula desde movimientos: fondo inicial, ingresos, retiros, ajustes, pagos y abonos. El cierre compara el efectivo esperado con el conteo y guarda la diferencia.

La cartera muestra saldos por venta y cliente, antigüedad de la deuda y abonos. Un abono actualiza el saldo, el estado de pago y, cuando corresponde, la caja del día.

### 5.4 Inventario y edición masiva

Cada cambio de stock genera un movimiento con usuario, cantidad anterior, cantidad nueva y origen. Los servicios no afectan inventario. Los reembolsos y anulaciones restauran stock de forma controlada.

El **editor masivo** fue una de las piezas más valoradas del proyecto: una tabla tipo hoja de cálculo para actualizar precios, costos, categorías, estado y stock. Permite pegar bloques desde Excel o Google Sheets, aplicar ajustes porcentuales y guardar todo en una sola operación transaccional. Si una fila falla, no se guarda el lote completo.

### 5.5 Reportes

Los reportes muestran ventas, costos, ganancia bruta, margen, cobertura de costos, productos, categorías, usuarios, métodos de pago, devoluciones y serie diaria. Si falta el costo de un artículo, la ganancia se muestra como **N/D** y se excluye del cálculo; no se asume un margen del 100 %.

La ganancia es **bruta**, no utilidad neta del negocio. Esa distinción se documentó explícitamente para no generar expectativas incorrectas.

### 5.6 PWA

El panel administrativo se puede instalar como aplicación en Windows, Android, iPhone y iPad. Incluye manifest, service worker, iconos, pantalla offline, aviso de actualización y bloqueo de escrituras cuando no hay conexión.

La PWA **no es un POS offline**. Su objetivo es dar acceso directo y una degradación segura. No cachea clientes, ventas, comprobantes, reportes, caja ni datos de MCP.

### 5.7 Integración con IA mediante MCP

El sistema expone un servidor MCP nativo con transporte Streamable HTTP y autenticación Bearer Token. Codex, dentro de ChatGPT Desktop, puede consultar la operación y preparar ventas.

Ejemplos de consultas:

- “¿Cuánto vendimos hoy?”
- “¿Cuánto dinero tenemos en caja?”
- “¿Cuál fue la rentabilidad de este mes?”
- “¿Qué productos están próximos a agotarse?”
- “¿Qué clientes tienen cuentas pendientes?”
- “Compara las ventas de este mes con las del anterior.”

Para una venta, el flujo es reversible por diseño:

1. Codex llama a `prepare_sale`.
2. El servidor valida stock, caja, permisos, precios, descuentos y pagos.
3. Devuelve un resumen y un token de confirmación de un solo uso.
4. El usuario confirma.
5. Solo entonces Codex ejecuta `confirm_sale`.

Preparar una venta no es vender. La confirmación es explícita y la operación es idempotente.

---

## 6. Decisiones técnicas que marcaron el proyecto

### 6.1 Acciones de dominio, no controladores gordos

Vender, abonar, reembolsar, anular, abrir caja y ajustar inventario se implementaron como acciones transaccionales. El POS y MCP usan las mismas acciones. Eso evita reglas duplicadas y garantiza que una venta creada por IA cumpla exactamente las mismas validaciones que una venta creada por un cajero.

### 6.2 Dinero en centavos

Las operaciones internas usan centavos enteros. En base de datos, los importes son `decimal(15,2)`. Los formularios usan un componente monetario. Es una decisión simple que evita una clase completa de errores.

### 6.3 Idempotencia desde el inicio

Ventas, abonos, reembolsos y confirmaciones MCP tienen claves únicas. Reintentar una operación devuelve el resultado existente, no un duplicado. En un POS, un doble clic o una reconexión no pueden convertirse en dos ventas.

### 6.4 Costos históricos

Cada línea de venta guarda el precio y el costo aplicados. Cambiar el catálogo hoy no altera la rentabilidad de ayer. Es una regla contable básica que muchos sistemas pequeños pasan por alto.

### 6.5 Auditoría como producto

La auditoría no se agregó al final. Se diseñó como parte de la operación: quién cambió qué, cuándo y con qué valores. Es la base para soporte, control interno y confianza.

### 6.6 PWA con caché mínima

La tentación era cachear todo para que la app “funcione offline”. Se decidió lo contrario: cachear solo estáticos y la pantalla offline. Los datos de negocio no se guardan en el dispositivo. Es más seguro y más honesto.

### 6.7 IA con herramientas acotadas

No se le dio a la IA acceso libre a MySQL ni una API de lenguaje dentro de Laravel. Se expusieron herramientas concretas, con permisos, confirmación y auditoría. El modelo vive en Codex; el servidor solo ejecuta operaciones autorizadas.

---

## 7. Resultados verificables

No se inventaron porcentajes de ahorro, incrementos de productividad ni testimonios. Los resultados que se pueden verificar son funcionales y técnicos:

| Resultado | Evidencia |
|---|---|
| Aplicación funcional en entorno local | Web pública, panel, POS, caja, inventario, cartera, reportes, PWA y MCP |
| Suite automatizada | **71 pruebas, 517 aserciones**, todas pasando |
| Calidad de código | Pint y `vue-tsc --noEmit` sin errores |
| Validación en navegador | Chrome/Edge, Android emulado, WebKit iPhone/iPad; 1366×768, 1440×900, 768×1024 y 390×844 |
| MCP real | Conexión con Codex Desktop, venta de prueba con origen MCP, revocación, expiración y auditoría |
| PWA | Manifest, service worker, offline, actualización e instalabilidad en navegador |
| Datos de demostración | 58 productos, 11 categorías, 15 clientes, 191 ventas, 8 carteras, 215 pagos, 6 abonos, 254 movimientos de inventario y 1 turno de caja abierto |

> Las cifras de demostración no representan la operación real de una clínica. Se incluyen para mostrar que el sistema fue probado con un volumen razonable de datos.

### Lo que se validó con MCP

- `tools/list` con 14 consultas y, en una credencial habilitada, `prepare_sale` y `confirm_sale`.
- Una credencial de solo lectura no ve las herramientas de venta.
- Token inválido, revocado, vencido y usuario inactivo rechazados.
- Restricción por lista de herramientas permitidas.
- Confirmación con token de un solo uso y expiración.
- Venta real de prueba **VTA-000191** en el entorno de demostración, con movimiento de inventario, movimiento de caja y comprobante interno.
- Auditoría de llamadas.
- Integración desactivada con respuesta `503`.

---

## 8. Lo que quedó fuera (a propósito)

Un proyecto de software también se define por lo que no incluye. En esta fase no se implementaron:

- Agenda de citas.
- Gestión de pacientes veterinarios.
- Historia clínica.
- Carnés de vacunación.
- Seguimiento de tratamientos.
- WhatsApp automatizado.
- Facturación electrónica DIAN.
- Integración contable.
- Integración con equipos médicos.
- Multi-sede operativa.
- Compras y proveedores.
- Portal del cliente.
- Ventas offline.
- Copias de seguridad automáticas desde la aplicación.
- 2FA y CSP estricta.

Estas funcionalidades se presentan como **posibilidades de ampliación**, no como características disponibles. La prioridad debe definirse con cada clínica.

---

## 9. Aprendizajes

### 9.1 Las reglas de negocio son el producto

La interfaz se puede rediseñar. Las reglas de stock, caja, crédito, costos e idempotencia son lo que hace confiable al sistema. Diseñarlas antes de programar pantallas ahorra retrabajo.

### 9.2 La velocidad y el control no son opuestos

Un POS puede ser rápido y, al mismo tiempo, registrar cada pago, cada movimiento de caja y cada cambio de inventario. La clave está en que el usuario no tenga que pensar en la contabilidad mientras vende.

### 9.3 La IA necesita límites, no libertad

La integración MCP funcionó porque las herramientas eran acotadas, los permisos se verificaban en el servidor y las operaciones financieras requerían confirmación. La IA no reemplaza el criterio humano; lo asiste.

### 9.4 La PWA no es magia

Una PWA puede sentirse como una app y simplificar el acceso, pero no convierte un sistema transaccional en offline. Prometer ventas sin conexión sin resolver conflictos, stock y caja sería un error.

### 9.5 La privacidad también es diseño

Para presentar el caso sin autorización expresa, se anonimizaron nombre, logotipo, fotografías, contactos y datos de clientes. Las capturas se construyeron con datos de demostración. Un portafolio profesional también debe proteger al cliente.

---

## 10. Cómo se adapta a otra clínica

Este proyecto no se vende como un software cerrado idéntico. Se ofrece como **base de desarrollo**:

### Reutilizable

POS, pagos mixtos, crédito, caja, inventario, productos y servicios, categorías, clientes, cartera, reportes, roles, auditoría, PWA y MCP.

### Adaptable

- Identidad visual: logotipo, colores, tipografía y textos.
- Datos del negocio, contacto, horarios y notas legales.
- Catálogo, categorías, servicios, unidades y códigos.
- Métodos de pago y reglas de caja.
- Descuentos, crédito y límites.
- Reportes y métricas.
- Roles y permisos.
- Flujos de venta y comprobantes.
- Integraciones con sistemas existentes.

### Proceso

1. **Descubrimiento:** cómo vende, cobra, compra, inventaría y atiende.
2. **Alcance:** qué módulos necesita ahora y cuáles quedan para después.
3. **Prototipo:** validar pantallas y flujos con el equipo.
4. **Configuración y desarrollo:** identidad, catálogo, reglas, reportes e integraciones.
5. **Migración:** importar datos con simulación y conciliación.
6. **Capacitación:** entrenar al equipo.
7. **Acompañamiento:** ajustar según el uso real.

### Migración

Es posible migrar desde WooCommerce/WordPress, un POS heredado, Excel o Google Sheets, u otro sistema con exportación CSV. La migración debe incluir mapeo, validación de SKU y precios, reconstrucción de saldos y abonos, conciliación de caja e inventario, simulación, autorización para tratar datos personales y un plan de corte y reversión.

---

## 11. Próximos pasos antes de producción

- Configurar HTTPS y variables de entorno.
- Implementar copias de seguridad automáticas y probar la restauración.
- Configurar monitoreo, alertas y retención de logs.
- Validar la instalación de la PWA en dispositivos físicos.
- Validar impresora térmica, lector de códigos y cajón.
- Resolver la autorización legal para el tratamiento de datos personales.
- Ejecutar pruebas de carga y concurrencia.
- Capacitar al equipo.
- Decidir el alcance de una eventual facturación electrónica DIAN.

---

## 12. Conclusión

**Veterinaria Demo** demuestra que una clínica veterinaria puede tener un sistema propio, adaptado a su operación, sin depender de una tienda WordPress ni de un POS genérico.

El valor del proyecto no está solo en las pantallas. Está en las reglas que las sostienen: transacciones, idempotencia, permisos, auditoría, costos históricos, caja calculada desde movimientos y una integración con IA que confirma antes de actuar.

Es una base para seguir creciendo: agenda, historia clínica, WhatsApp, DIAN, contabilidad o nuevas herramientas MCP pueden añadirse cuando la clínica lo necesite.

---

## ¿Quieres una solución así?

Puedo preparar una demostración guiada y una propuesta por fases para tu clínica o tu empresa.

- **GitHub:** [@Cristian9518](https://github.com/Cristian9518)
- **Contacto:** abre un [issue en este repositorio](https://github.com/Cristian9518/veterinary-pos-showcase/issues) con el asunto **“Demostración”**.

**Volver al [README](../README.md)** · **Ver [funcionalidades](funcionalidades.md)** · **Ver [arquitectura](arquitectura.md)**
