# TERPORT — E01 · Auditoría de preparabilidad para desarrollo PHP R10 → Node/React (R01)

**Fecha:** 01/12/2026. **Responsable:** PROCEIT. **Estado:** **DESARROLLO AISLADO POSIBLE**, **HOMOLOGACIÓN/PRODUCCIÓN AÚN BLOQUEADAS**. Esta auditoría **no autoriza SQL en DB1, DDL, merge, deploy, desactivación PHP ni inserción de credenciales en Git**.

## 1. Evidencias revisadas

1. **Fuente PHP R10 entregada al cliente:** repo PRIVADO `proceit-tech/terportV2`, branch `reference/agenda-r10-php52-20261201`, commit `599d1a3d7d7c7d5ea3242562af002ca867530254`; ZIP de 19 archivos SHA256 `d2c33ff63e600fde8072a4701df68ab186fa1f5e701ed6563b35ab60637481ad`. Se leyeron las fuentes `api.php`, `seguridad.php`, `conexion.php`, `agenda_servicio.php`, `agenda_escritura.php`, `cotizaciones_servicio.php`, `catalogos_servicio.php`, `cierre_servicio.php`, `reporte.php`, plantillas y JavaScript, además de `index.php` (job L191–249).
2. **Referencia login legado sanitizada** en repo PRIVADO, branch `reference/e01-login-sanitizado-20261201`, commit `36c1ac991d3db58b3d1110dc67ab8cb0b112f948`. Contiene muestras **sin secretos** de `login.edu.php`, `startup.edu.php` y `functions.edu.php`. No demuestra que sea el login instalado actualmente.
3. **Aplicación React/Node:** PR Draft #2 https://github.com/proceit-tech/terportV2/pull/2 , head **`a3fc8885d489336945dd9af8a98ed958dfd9b99c`**, base `pro-364-import-prototype-ui`. Código Next.js en `prototype-ui/` incluyendo `lib/server/agenda/contracts.ts`, inventario `lib/server/r10/schema-inventory.ts`, driver/guards `lib/server/db/*` y contrato D-04 `lib/server/jobs/vencimientos.ts`.
4. **Linear:** proyecto TERPORT — Sistema Tarifario con **50 issues RF-01…RF-50**. E01 PRO-375; D-04 PRO-376; F00 PRO-356/366; F01 PRO-358. Se inspeccionaron descripciones de los RF relacionados con Agenda, identidad, reportes, cotizaciones y vencimientos.
5. **Pruebas:** 48 funciones `test()` localizadas en 5 archivos del PR; Claude afirma que 48/48, typecheck y build pasaron; **no se observó CI ni ChatGPT ejecutó pruebas**. No hay homologación DB.

## 2. Conclusión ejecutiva

**SÍ:** Claude dispone de fuentes suficientes para construir de forma incremental, en branch aislada/PR Draft, el backend Node y los componentes React de la **Agenda PHP R10** y sus pruebas unitarias con dobles de infraestructura. El equipo puede trabajar **sin contacto con DB1** en SQL fijo, contratos, respuestas, validaciones, permisos verificables y UI fiel, dejando el login real **fail-closed** y el worker **deshabilitado** hasta aprobación.

**NO:** Los contratos actuales **NO significan** 24 endpoints funcionales. No se han implementado los servicios SQL de las 16 lecturas y 8 escrituras ni el reporte real; `appointments`, `contact-reports` y login siguen mostrando mocks, datos fijos o endpoints 501. D-04 tiene solo SQL/funciones puras/allowlist, **no ejecutor**. No se puede afirmar paridad SQL ni apagar PHP.

**ALCANCE:** la E01 = login real + Agenda Comercial R10 funcional SIN PHP, incluidas notificaciones, reportes y job de vencimientos. **TODO TERPORT** requiere además migrar las funcionalidades de otros menús PHP y evaluar RF-01…RF-50 (F00/F01); la R10 de 19 archivos no es el sistema legado completo.

## 3. Matriz de cobertura: 25 operaciones PHP R10

`Lxx` = lectura, `Exx` = escritura, `R01` = reporte independiente. **Estado común a todas en este momento: contrato/parsers documentados, servicio Node y conexión React real PENDIENTES.** Se deben conservar permisos, visibilidad, mensajes, paginación, transacciones y efectos secundarios.

| ID | Acción PHP | Fuente R10 | Pantalla prevista; condición de paridad |
|---|---|---|---|
| L01 | `agenda.listar` | `agenda_servicio.php:6–69` | `/appointments`: semanas ISO, paginación 28, propiedad del usuario, excluir “Vencimiento Tarifa”, vencido/hoy por fecha |
| L02 | `agenda.total` | `agenda_servicio.php:70–75` | Total histórico real, no KPI fijado a mano |
| L03 | `agenda.detalle` | `agenda_servicio.php:76–87` | Detalle por agenda y propietario: cliente, contacto, email/teléfono |
| L04 | `agenda.historial` | `agenda_servicio.php:88–119` | Histórico entre agendas **del cliente autorizado**, no acceso global sin permiso; búsquedas, paginación |
| L05 | `agenda.contactos` | `agenda_servicio.php:120–132` | Contactos/consignatarios autorizados de cliente desde catálogo existente |
| L06 | `agenda.clientes` | `agenda_escritura.php:49–57` | Buscador real cliente; requiere 2+ caracteres |
| L07 | `agenda.motivos` | `agenda_escritura.php:103–105` | Motivos desde tabla existente |
| L08 | `agenda.contacto` | `agenda_escritura.php:106–125` | Contacto, histórico, campo SOLO_LECTURA para agenda distinta |
| L09 | `agenda.email.leer` | `agenda_escritura.php:174–180` | HTML original + hash SHA-256 de versión |
| L10 | `agenda.cotizaciones` | `cotizaciones_servicio.php:66–76` | Listado por contacto, estados y datos del legado |
| L11 | `agenda.catalogos` | `catalogos_servicio.php:14–20` | Segmentos **autorizados por usuario** y líneas desde `AGENCIAS_MARTIMAS` |
| L12 | `agenda.indicadores` | `catalogos_servicio.php:35–56` | Saldos/facturación real del cliente; sin números hardcodeados |
| L13 | `agenda.permisos.aprobacion` | `catalogos_servicio.php:57–61` | Solo gerencia permitida autoriza cotizaciones |
| L14 | `agenda.cotizaciones.catalogo` | `cotizaciones_servicio.php:26–65` | Catálogo filtrado por segmento, cotizados y búsqueda |
| L15 | `agenda.articulos` | `cotizaciones_servicio.php:13–25` | Artículos con puerto/segmento/facturable autorizados |
| L16 | `agenda.tarifas` | `cotizaciones_servicio.php:152–188` | Tarifas vigentes `APROBADO`, pendientes `PROVISORIO`; no equiparar |
| E01 | `agenda.crear` | `agenda_escritura.php:58–83` | Fecha, cliente, motivo, `Visita`/`Llamada`, propietario de sesión; sin columnas nuevas |
| E02 | `agenda.recalendarizar` | `agenda_escritura.php:84–102` | Próximo lunes permitido, propiedad, estado, transacción y conflicto |
| E03 | `agenda.contacto.guardar` | `agenda_escritura.php:126–173` | 17 campos existentes, validación segmento/línea, secuencia por cliente, borrador y bloqueo |
| E04 | `agenda.email.guardar` | `agenda_escritura.php:181–220` | Preservar HTML literal, SHA-256 optimistic locking, transacción, no editar cerrado |
| E05 | `agenda.contacto.cerrar` | `cierre_servicio.php:65–107` | Cierre atómico, estado completo, próximas acciones, seguimiento, SMTP **después del COMMIT** y error de correo diferenciado |
| E06 | `agenda.cotizacion.guardar` | `cotizaciones_servicio.php:84–131` | Validar articulo/segmento/puerto, moneda/operación, alta/edición y estados |
| E07 | `agenda.cotizacion.rechazar` | `cotizaciones_servicio.php:137–151` | Solo gerencia, justificar rechazo, permitir solo NO APLICADO, concurrencia |
| E08 | `agenda.cotizacion.aprobar` | `cotizaciones_servicio.php:189–229` | Solo gerencia, transacción que crea tarifa **PROVISORIO** e históricos, no APROBADO |
| R01 | `reporte.php` | `reporte.php:1–63` | Ficha HTML imprimible y descarga XLSX, autorización usuario/cliente y filtro opcional contacto |

**Funciones indirectas obligatorias que no caben en los 25 contratos:** `seguridad.php` (roles por módulos, sesión, CSRF), `catalogos_servicio.php` (seguridad segmento/puerto), `cotizaciones_servicio.php` (validaciones y transacciones), `cierre_servicio.php` (SMTP), `index.php:191–249` (job vencimientos), y todas las reglas de interfaz JS/plantillas.

## 4. Diferencias REALMENTE detectadas en el prototipo React

1. `prototype-ui/app/(app)/appointments/new/page.tsx` tiene campos **Hora**, **Representante**, **Objetivo del contacto** y tipos **Reunión/WhatsApp/Correo** que **no forman parte del contrato de alta de R10**. En PHP `agenda.crear` obtiene `USUARIO_ID` de sesión y permite `Visita`/`Llamada`; no inventar `HORA`, `OBJETIVO`, nuevos tipos ni selección arbitraria de vendedor. Mantener diseño visual, pero adaptar inputs al contrato R10 o marcar como cambio RF pendiente aprobado.
2. `prototype-ui/app/(app)/appointments/page.tsx` importa `appointments` de `lib/prototype-v2-data`, tiene KPI de demostración **84/72/7/5** y filtros de representantes/estados que no equivalen por sí mismos a `agenda.listar`; R10 aplica **propiedad por usuario** y estados reales, no `Programado/Reagendado` necesariamente como valores de DB. No enviar datos falsos como reales.
3. `prototype-ui/app/(app)/contact-reports/page.tsx` usa `prototype-commercial-history` y muestra histórico compartido genérico; **R10 L04 exige un cliente obtenido a través de agenda autorizada**. RF-24 solicita visibilidad adicional para comerciales autorizados, pero está **Backlog** y debe tratarse como requerimiento NUEVO sujeto a control RF-25, no ampliar permisos tácitamente.
4. No hay todavía ruta de detalle de Agenda R10 `/appointments/[id]`; existen `/appointments`, `/appointments/new` y rutas de `/contact-reports`. Debe diseñarse la navegación funcional de las **6 áreas del detalle** (histórico, formulario, emails, cotización, tarifas, agenda) con los componentes/patrones de React aprobados, **sin copiar CSS antiguo de PHP ni sustituir prototipo**.
5. `prototype-ui/app/(auth)/login/page.tsx` llama `authenticateMockUser`/storage local, `middleware.ts` deja pasar, `app/api/auth/login/route.ts` responde 501 en POST y `me/logout` son placeholders. El nuevo backend existe solo como interfaz `identity.ts` **fail-closed**; aún no hay sesión real ni protección de APIs.
6. Evitar declarar completo un flujo sólo por tener `contracts.ts` y `schema-inventory.ts`. Cada campo API, transacción y resultado de UI necesitan implementación y prueba.

## 5. Cruce con RF-01…RF-50: distinguir legado R10 de alcance nuevo

El Linear contiene 50 RF. **No se autoriza implementarlos automáticamente ni modificar el DB por ellos en E01**. Hay solapamientos:
- `RF-21/22/23/25`: persistencia de contactos, agenda semanal, reagendamiento y permisos — alineados parcialmente con R10; validar diferencias de KPIs/visibilidad.
- `RF-24`: visibilidad de históricos entre comerciales — **más amplia** que la autorización por Agenda del PHP R10; requiere decisión de permisos antes de habilitar.
- `RF-27/28/29`: alertas de inactividad, consolidación de notificaciones, comentarios de dirección — **no equiparar** a job de tarifa, SMTP individual ni a campos existentes; mantener como RF futuros.
- `RF-33/34/35/36/38/39/40/41`: PDF de cotización, correo a Dirección, unicidad de cotización, vigencia configurable, agenda previa, reportes gerenciales, múltiples ejecutivos por segmento, aprobación PIN — **no afirmar implementados por los 8 writes R10**. La R10 puede tener una regla similar, pero cada RF requiere comparación F01 y aceptación separada.
- `RF-47`: secuencia de alertas y vencimientos de contratos — no es automáticamente el job de `index.php` que agenda tarifas; no mezclarlos.
- Conservación de información histórica: F00/PRO-356 y F01/PRO-358 permanecen abiertas. R10 es fuente de la **Agenda entregada**, no inventario exhaustivo de todo el PHP.

## 6. Dependencias reales que bloquean homologación, pero NO toda implementación aislada

| Dependencia | Situación | Qué puede hacer Claude antes |
|---|---|---|
| Identidad/LDAP/roles instalados | Archivos históricos de login sanitizados; proveedor y política productiva no confirmados por TI | Código seguro de sesión, validación, CSRF, puerto, perfiles y adapter fail-closed **sin iniciar sesión real** |
| Cópia fiel de homologación DB1 | No aprovisionada ni autorizada | Implementar SQL fijo desde R10 y tests de parser/contratos con fake runner **sin DB real** |
| Esquemas/PK/FK/triggers DB1 | No verificados | Generar checklist SQL de metadatos de solo lectura; **no ejecutarlo** |
| Driver Node vs SQL Server legado | Versión SQL Server, TLS, colación y compatibilidad del entorno no comprobadas | Preparar adapter `mssql`, documentar compatibilidad, no certificar conexión |
| SMTP y reglas de correo | Configuración y credenciales no verificadas | Adapter de entrega por correo deshabilitado, parse/HTML/recipient tests; sin enviar mensajes |
| D-04: inactivos / cadencia | Regla comercial y periodicidad operativa pendientes | Mantener lógica R10 como referencia, diseñar interface configurável desligada; não produzir registros |
| D-04: app lock | Contrato allowlist en PR; permiso no verificado | Auditoría del uso de conexión dedicada y unit tests, **no ejecutar job** |
| D-04: `OUTPUT INSERTED.ID` | Puede ser incompatible con trigger INSERT habilitado | Antes de implementación final confirmar triggers en homologación; si existe trigger, adaptar recuperación ID sin DDL |
| Corte PHP → Node | No hay ventana autorizada; otros módulos siguen legados | Preparar plan/rollback; **no apagar PHP** |
| Entrega al cliente de Git | `terportV2` contiene documentación interna antigua y branch de fuente PHP | No dar acceso al cliente hasta separar/sanitizar historia de entrega por procedimiento expresamente aprobado |

## 7. Plan ejecutable por Claude, con puntos de STOP

**Lote P0 — cerrar trazabilidad (sin código productivo):** revisar R10 fuente por fuente y pantallas React; entregar matriz de 25 acciones + dependencias indirectas, tablas/columnas y permisos. Evidenciar divergencias de React, formularios sin soporte y RF no autorizados. STOP auditoría.

**Lote B — login seguro (código aislado, sin activación real):** rutas `login/me/logout`, protección de páginas y APIs, sesión HttpOnly/expiración, rol/puerto, CSRF y tests; adaptador real de contraseña **bloqueado** hasta confirmación TI. No copiar MD5 ni bypass PHP. STOP auditoría.

**Lote C1 — 16 consultas/lecturas:** implementar servicios Node SQL Server con las consultas que constan en PHP, tests con fake runner, conexión React sin datos falsos; confirmar que no se amplía visibilidad sobre clientes. STOP.

**Lote C2 — 8 escrituras:** implementar servicios, SQL parametrizado, atomicidad, concurrencia y retornos de IDs; no habilitar operación real hasta prueba de esquema. STOP.

**Lote C3 — detalle, e-mail y reportes:** preservar HTML y versión, SMTP post-COMMIT, cotización provisoria/históricos, ficha HTML/XLSX y seis áreas del detalle React sin rediseño. STOP.

**Lote C5 / D-04 (PRO-376 ya existe):** contrato ya preparado, futuro ejecutor/worker independiente de página PHP, app lock, transacción por tarifa, múltiples gerentes y no duplicidad, todos deshabilitados hasta homologación de SQL/permissões/cadência. STOP.

**Homologación/corte:** TI provisiona cópia fiel, identidade SMTP/SQL em canais seguros; responsável aprova testes e cutover; nenhuma migração/schema/DDL, merge, deploy ou desligamento de PHP por Claude sem autorização.

**Conclusão de autorização técnica:** Claude **TEM COMO DESENVOLVER o código** por lotes e auditá-lo, mas **não tem como declarar integração real, funcionalidade operacional ou substituição completa de PHP** enquanto não houver homologação e os pontos acima decididos. Nunca considerar mocks de UI ou testes com fake runner como evidência de DB1 real.
