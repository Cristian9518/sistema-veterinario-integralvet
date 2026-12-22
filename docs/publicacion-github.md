# Publicación y verificación en GitHub

El repositorio está publicado en **https://github.com/Cristian9518/sistema-veterinario-integralvet**. Este documento registra la configuración aplicada, la checklist de revisión y el procedimiento para futuras actualizaciones.

---

## 1. Datos del repositorio

| Campo | Valor |
|---|---|
| Nombre | `sistema-veterinario-integralvet` |
| Ruta publicada | `Cristian9518/sistema-veterinario-integralvet` |
| Visibilidad | Público |
| Estado | Publicado |
| Descripción | IntegralVet: caso de estudio de un sistema de gestión y punto de venta veterinario con Laravel, Vue, PWA e integración MCP con OAuth 2.0. Capturas y documentación; sin código fuente. |
| Sitio web | No asignado |
| Rama principal | `main` |

---

## 2. Topics configurados

```text
laravel php vue inertiajs typescript tailwindcss mysql mcp oauth2 pwa integralvet veterinaria punto-de-venta gestion-veterinaria caso-de-estudio
```

### Justificación

| Topic | Motivo |
|---|---|
| `laravel`, `php` | Backend y lenguaje principal. |
| `vue`, `inertiajs`, `typescript`, `tailwindcss` | Frontend y estilos. |
| `mysql` | Base de datos. |
| `mcp`, `oauth2` | Integración con asistentes mediante Model Context Protocol y autorización OAuth 2.0. |
| `pwa` | Aplicación instalable. |
| `integralvet` | Nombre autorizado del proyecto. |
| `veterinaria`, `gestion-veterinaria`, `punto-de-venta` | Propósito y sector. |
| `caso-de-estudio` | Naturaleza de portafolio del repositorio. |

No se usan etiquetas genéricas como `web`, `app`, `software` o `programming`.

---

## 3. Archivos del repositorio

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── assets/
│   └── integralvet-flujo-mcp.gif
├── docs/
│   ├── caso-de-estudio.md
│   ├── arquitectura.md
│   ├── funcionalidades.md
│   └── publicacion-github.md
├── demo/
│   └── README.md
└── screenshots/
    ├── desktop/
    │   ├── 01-dashboard.webp
    │   ├── 02-pos.webp
    │   ├── 03-pago-mixto.webp
    │   ├── 04-caja.webp
    │   ├── 05-cartera.webp
    │   ├── 06-productos.webp
    │   ├── 07-inventario.webp
    │   ├── 08-movimientos.webp
    │   ├── 09-clientes.webp
    │   ├── 10-cliente-detalle.webp
    │   ├── 11-reportes.webp
    │   ├── 12-pacientes.webp
    │   ├── 13-edicion-masiva.webp
    │   ├── 14-historial-ventas.webp
    │   ├── 15-mcp-conexion.webp
    │   └── 16-mcp-herramientas.webp
    └── mobile/
        ├── 01-dashboard.webp
        └── 02-pos.webp
```

**No contiene:** código fuente, `.env`, bases de datos, respaldos, credenciales, tokens, datos reales de clientes o pacientes, métricas reales ni rutas internas de producción.

---

## 4. Checklist de privacidad y calidad

- [x] Título, descripción y secciones en español.
- [x] Datos de demostración anonimizados: `Tutor Demo`, `Paciente Demo`, teléfonos y documentos ficticios.
- [x] Datos de contacto, nombre legal y cuenta de Recorvet sustituidos por valores de demostración.
- [x] Capturas actuales de la aplicación con la identidad autorizada IntegralVet.
- [x] Capturas antiguas con identidad anterior retiradas del repositorio.
- [x] GIF local optimizado (`assets/integralvet-flujo-mcp.gif`, ~174 KB) sin dependencias de servicios externos para animar.
- [x] Badges verificables de tecnologías, pruebas e integración MCP.
- [x] Enlaces al slug nuevo `sistema-veterinario-integralvet`.
- [x] Documentación alineada con el código actual: OAuth 2.0, 29 herramientas MCP (18 consulta + 11 registro), pacientes, cuentas abiertas y Recorvet de solo lectura.
- [x] Se aclara que los comprobantes son internos y no DIAN.
- [x] Se aclara que la clínica ya usa el sistema y que las capturas y pruebas publicadas son de un entorno local con datos ficticios.
- [x] No se prometen ahorros, productividad ni testimonios no medidos.
- [x] Sin código fuente, credenciales, tokens ni datos privados.

---

## 5. Verificación técnica realizada

- Suite completa: **144 pruebas, 1076 aserciones, sin fallos**.
- Conteo real del catálogo MCP: **29 herramientas** (18 de consulta y 11 de registro), con `register_inventory_entry` fuera de `tools/list`.
- Verificación de enlaces e imágenes mediante las URLs públicas de GitHub.
- Comprobación de que las animaciones y capturas cargan desde rutas relativas del repositorio.

---

## 6. Procedimiento para futuras actualizaciones

1. Actualizar capturas solo con datos de demostración y anonimizados.
2. Revisar que ningún nombre, teléfono, documento, correo o cifra real aparezca en imágenes o texto.
3. Mantener sincronizados README, docs y catálogo real de herramientas MCP.
4. Verificar que los enlaces apunten a `Cristian9518/sistema-veterinario-integralvet`.
5. Comprobar tamaño y carga del GIF antes de publicar.
6. Hacer commit en `main` y push a `origin`.

---

## 7. Mensaje de presentación

> Desarrollé **IntegralVet**, un sistema de gestión y punto de venta a medida para una clínica veterinaria: POS con pagos mixtos, caja, inventario, cartera, pacientes, cuentas abiertas, reportes, PWA instalable e integración MCP con ChatGPT mediante OAuth 2.0.
>
> Preparé un caso de estudio en español con capturas anonimizadas, arquitectura, decisiones técnicas y límites del proyecto. Incluye una explicación visual de cómo la IA consulta información y asiste ventas con permisos, confirmación y auditoría. El código fuente no se publica.

---

**Volver al [README](../README.md)** · **Ver [caso de estudio](caso-de-estudio.md)**
