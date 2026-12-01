# TERPORT — E01-R03 · Orden de entrada a desarrollo para Claude

## ACTUALIZACIÓN DE AUDITORÍA — P0 CERRADO 01/12/2026

**PRO-377 / P0 fue revisada y aceptada SOLO como matriz documental (Done en Linear). NO REHACER P0.** Revisión y decisiones en el [comentario del PR privado](https://github.com/proceit-tech/terportV2/pull/2#issuecomment-7321128233). HEAD de código sigue `a3fc8885d489336945dd9af8a98ed958dfd9b99c`; no se cambió código en P0.

- L10 `agenda.cotizaciones` existe en la API PHP R10 y debe migrarse al servicio Node; JS R10 no la consume: **sin pantalla nueva por defecto**.
- Los destinatarios SMTP al cierre **no tienen filtro ACTIVO** en PHP; paridad registrada, cambio sujeto a decisión humana.
- **Matriz histórica de roles hallada** en `terport/configs/modules.edu.php` del ZIP completo: `agenda_comercial_v2` y `agenda_comercial_detalle_v2` autorizan `ADMINISTRADOR` y `COMERCIAL`. Referencia de extracción **sin archivo crudo** en el [README privado de login](https://github.com/proceit-tech/terportV2/blob/reference/e01-login-sanitizado-20261201/reference/login-legado-sanitizado/README.md). Aún falta confirmar versión instalada y proveedor de contraseña.
- Seis parsers sin prueba directa: `parseAgendaId`, `parseBuscarArticulos`, `parseObtenerContacto`, `parseContactoId`, `parseCatalogoCotizaciones`, `parseAprobarCotizacion`; cubrir en sus respectivos lotes B/C.
- Biblioteca Node para XLSX: **pendiente propuesta y evaluación**; PHPExcel no se copia a Node. OBS-01 triggers sigue abierto para homologación.
- **Lotes B / PRO-378, C1 / PRO-379, C2-C3 / PRO-380, C5 / PRO-376 permanecen Todo y NO AUTORIZADOS por cierre automático de P0**. La siguiente orden debe indicar explícitamente el lote permitido. Ningún SQL/DDL, merge, deploy, acceso al DB1 o corte PHP permitido.

El texto original de esta orden se conserva debajo como antecedente de P0 y planeamiento de lotes, **pero su acción P0 ya está concluida**.


**PROCEIT — 01/12/2026.** La E01 **puede desarrollarse en ambiente aislado** sobre el prototipo aprobado, con PHP R10 como referencia y SQL Server legado SIN cambios de esquema. **No** hay autorización de SQL real/DDL, merge, deploy, alteraciones al servidor ni corte PHP.

## Fuentes obligatorias (leer antes de trabajar)

- **Auditoría exhaustiva R10 × React × Node:** [E01-R01 — Preparación de desarrollo](../auditorias/E01-R01-PREPARACION-DESARROLLO-AGENDA-R10-REACT.md). Incluye **matriz 16 lecturas + 8 escrituras + reporte**, divergencias UI/SQL, RF superpuestos, dependencias y aceptación.
- **Orden general:** `documentacao/ordens/E01-CLAUDE-START-AQUI-R02.md`. Ignorar instrucciones antiguas y contradictorias en `terportV2/main`.
- **Código en GitHub PRIVADO:** `proceit-tech/terportV2`, PR Draft #2, branch `feature/e01-login-agenda-r10`, base `pro-364-import-prototype-ui`, HEAD auditado `a3fc8885d489336945dd9af8a98ed958dfd9b99c`. **Antes de escribir, confirmar HEAD actual; nunca reescribir cambios de otros**.
- **PHP R10 de referencia:** branch `reference/agenda-r10-php52-20261201`, carpeta `reference/agenda-r10-php52/extracted`. **No mergear esa branch**.
- **Login PHP sanitizado:** `reference/e01-login-sanitizado-20261201` (flujo histórico, no prueba del mecanismo de TI productivo).
- **Decisión D-04:** [PHP total → Node](E01-D04-DECISAO-MIGRACAO-TOTAL-PHP-PARA-NODE-R01.md), PRO-376. El job todavía NO existe como ejecutor.

## Restricciones estrictas

1. **Producto final SIN PHP:** React/Next.js + Node.js + SQL Server legado. Preservar todas las funcionalidades PHP a lo largo de la migración por módulos, sin descartar los otros 50 RF. E01 = login + Agenda R10: 16 lecturas, 8 escrituras, reporte, 6 áreas del detalle, efectos secundarios, notificaciones y job.
2. **NO inventar tablas/columnas/tipos/estados/reglas ni migraciones.** Los identificadores proceden del PHP y deben verificarse en copia fiel; sin DB homologada, no afirmar compatibilidad física.
3. **Prototipo aprobado = diseño, no modelo de datos:** `/appointments/new` muestra Hora/Representante/Objetivo y Reunión/WhatsApp/Correo **que el alta PHP no acepta**. R10 usa fecha, cliente, motivo y sólo Visita/Llamada; responsable viene de sesión. KPI 84/72/7/5 y Contact Reports genérico son mock, no valores/visibilidad de DB1. Mantener diseño, adaptar componentes sin inventar campos y sin ampliar permisos RF-24.
4. **No olvidar:** rol/puerto/segmentos, cliente autorizado, históricos de otras agendas del mismo cliente, contacto borrador/cerrado, HTML exacto + hash versión, cotización PROVISORIO + históricos, cierre con siguiente agenda y SMTP **después del COMMIT**, reporte HTML imprimible/XLSX.
5. D-04 debe ser proceso autónomo de Node independiente de HTTP, sin jobs PHP en paralelo. Vendedor inactivo, cadencia, app lock y ventana de corte siguen dependientes de decisiones, sin cambios silenciosos. `OUTPUT INSERTED.ID` requiere confirmar triggers INSERT reales antes de homologar.
6. Login React hoy usa mockUsers/localStorage, endpoints 501 y middleware abierto. No presentar autenticación activa mientras no esté validada por TI. No usar MD5 ni bypass histórico. Credenciales nunca en Git, Linear ni PR.
7. No conectar ni probar DB1. Windows del cliente contiene cambios locales de Next; no operar sobre su working tree. No usar Vercel.

## Secuencia y entregables

**A. AHORA — PRO-377 / P0, un solo entregable de trazabilidad, sin desarrollo nuevo de B/C:** reutilizar `contracts.ts`, `schema-inventory.ts` y los informes existentes. Entregar **UNA matriz maestra** por operación: PHP archivo/línea → reglas y permisos → tabla.columna → servicio/API Node → pantalla/componente React → error, concurrencia, test y estado. Cubrir además SMTP, reporte, 6 áreas del detalle y job; registrar divergencias de campos React y RF frente al PHP. **No crear 25 archivos duplicados ni extender los 50 RF sin aprobación**. Poner resultado en el hilo del PR Draft #2, actualizar PRO-377 y **STOP para auditoría PROCEIT**.

**B. SIGUIENTES LOTES, SÓLO TRAS AUTORIZACIÓN EXPRESA:**
- **PRO-378 / B:** Login, sesión, permisos, csrf y rutas protegidas, adapter de identidad fail-closed hasta que TI confirme proveedor real.
- **PRO-379 / C1:** 16 consultas Node SQL estático y conexión React sin falsos datos; tests con fake runner, sin DB.
- **PRO-380 / C2/C3:** 8 escrituras, concurrencia, cotizaciones, informes HTML/XLSX, e-mail con SMTP post-COMMIT y detalle React preservado; tests sin DB.
- **PRO-376 / C5:** Worker autónomo de vencimientos con app lock limitado, transacción, idempotencia, programación y homologación sólo tras decisiones/autorizaciones.

**Aceptación por lote:** commits, archivos, tabla de operaciones cubiertas, evidencia testeada/no testeada, divergencias, bloqueo TI/DB1, PR Draft y **STOP antes de pasar al siguiente lote**. Nunca confundir test unitario/mock de infraestructura con operación real homologada.

**Evaluación:** Claude TIENE fuentes para desarrollar la E01 por etapas. NO tiene todavía los datos/evidencias necesarios para certificar login real, DDL físico, SQL Server, SMTP ni retirar PHP. El resto del sistema seguirá la F00/F01 (PRO-356/PRO-358).
