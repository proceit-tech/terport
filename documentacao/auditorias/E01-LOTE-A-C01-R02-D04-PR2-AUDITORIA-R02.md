# TERPORT — E01 · Auditoría de C01-R02 / D-04 R03 · PR Draft #2 (R02)

**Corte:** 2026-12-01. **Proyecto:** E01 Login real + Agenda Comercial PHP R10 → Node/React. **Revisión:** análisis estático del commit **`a3fc8885d489336945dd9af8a98ed958dfd9b99c`**, en el PR **https://github.com/proceit-tech/terportV2/pull/2**, base `pro-364-import-prototype-ui`, **Draft**.

**Dictamen:** **ACEPTADA LA CORRECCIÓN C01-R02 COMO CONTRATO/MATRIZ Y BASE PARA AUDITORÍA POSTERIOR**. **NO se aprueba el worker operativo, el login real, la paridad SQL, el Lote B/C/C5, merge, deploy ni corte del PHP**. Hay dependencias de negocio/TI e integración sin resolver. No se ejecutó código, PHP, tests o SQL por ChatGPT.

## 1. Evidencias revisadas

- Comentario oficial de **10 puntos de entrega**: https://github.com/proceit-tech/terportV2/pull/2#issuecomment-7320214903
- **Matriz D-04 R03**: https://github.com/proceit-tech/terportV2/pull/2#issuecomment-7319400225
- Comparación exacta `c36a1bd…a3fc888`: **2 commits, 7 archivos, +504 / −27** (no interpretar el PR completo de 24 archivos como alcance de esta corrección).
- Nuevos: `prototype-ui/lib/server/jobs/vencimientos.ts`, `lib/server/db/applock.ts`, `tests/server/vencimientos.test.ts`.
- Modificados: `lib/server/r10/schema-inventory.ts`, `lib/server/db/client.ts`, `scripts/verificar-esquema-r10.ts`, `tests/server/statements.test.ts`.
- **48 funciones de prueba `test(...)`** confirmadas directamente: `contracts.test.ts` **13**, `infra.test.ts` **10**, `statements.test.ts` **6**, `validation.test.ts` **9**, `vencimientos.test.ts` **10**. Comando declarado en `package.json`: `tsx --test "tests/**/*.test.ts"`.
- Claude **reporta** `npm test` 48/48, `typecheck` y `build` correctos, y generación del SQL de verificación sin ejecutarlo. **No hay GitHub Actions/CI/status asociado al HEAD**. ChatGPT **NO corrió** estas pruebas.
- La fuente PHP R10 fue reabierta: `reference/agenda-r10-php52/extracted/index.php` **L191–249**. La comparación de reglas SQL y flujo con el contrato Node es estática; no se confrontó DB1.
- Documento y política vinculante: `documentacao/ordens/E01-D04-DECISAO-MIGRACAO-TOTAL-PHP-PARA-NODE-R01.md` del repositorio de análisis.

## 2. Matriz de cumplimiento de los 10 ítems

| Ítem | Resultado de la auditoría | Estado |
|---|---|---|
| 1. Commit | HEAD `a3fc8885d489336945dd9af8a98ed958dfd9b99c` y antecesor `59bdab3` confirmados | **Conforme** |
| 2. Archivos | Diferencias Git: 7 rutas exactas; contratos de SQL, app lock, fuente, pruebas | **Conforme** |
| 3. Matriz D-04 R03 | J1–J8, dependencias, corte/rollback, decisiones y contrato Node expuestos en comentario | **Conforme documentalmente** |
| 4. Cuatro pendencias | TTL 10 h histórico; vendedor inactivo preservado pero sin decisión; IDENTITY aclarado; app lock limitado como propuesta | **Conforme documentalmente; 3 decisiones/validaciones abiertas** |
| 5. Tablas y columnas | Nombres declarados en `JOB_VENCIMIENTOS_TABLES` coherentes con la fuente PHP examinada; no se agregan objetos por DDL | **Observado en fuente, NO DDL real** |
| 6. Idempotencia | Diseño con `sp_getapplock` + `UPDLOCK/HOLDLOCK` + transacciones por tarifa; preserva N gerentes | **Contrato, NO ejecución** |
| 7. Decisiones | Vendedor inactivo, periodicidad/instalación, aprobación de app lock, ventana de corte; D-02 login y copia fiel pendientes | **Abiertas y visibles** |
| 8. Pruebas | 48 definiciones de test localizadas, Claude afirma ejecución exitosa; no hay CI comprobable | **Código confirmado, ejecución reportada** |
| 9. PR | Draft abierto, sin merge declarado y observado | **Conforme** |
| 10. No DB/DDL/Deploy | No aparecen DDL/migrations ni ejecutor de worker en los cambios; no hay evidencia de SQL/despliegue por herramientas consultadas | **No se observó ejecución; afirmación de Claude no validada en ambiente** |

## 3. Paridad funcional confirmada por lectura estática

| Regla PHP R10 index.php | Contrato Node de C01-R02 | Parecer |
|---|---|---|
| TTL `CACHE_TIME_FILES_LONG=36000` del ZIP completo, revisado por petición HTTP | `CACHE_TIME_FILES_LONG_HISTORICO_S=36000`, `FRECUENCIA_OPERATIVA_NODE=null` | Correcto **no confundir TTL con scheduling** |
| `DATEDIFF(day,GETDATE(),FecVcto)<60` y `NOT IN` notifications, incluso tarifas ya vencidas | `TARIFAS_POR_VENCER` | Texto semántico preservado, no ejecutado |
| `INNER JOIN VENDEDOR` | Igual en consulta | Preservado |
| Vendedor `USUARIO_ID` con consulta sin `ESTADO='ACTIVO'`; fallback a gerentes activos si no hay usuario | `RESPONSABLE_VENDEDOR`, `GERENCIA_COMERCIAL`, `ramaResponsable()` | Comportamiento heredado preservado, cambio funcional pendiente |
| Una agenda/notificación por responsable comercial | `planTarifa()`, `INSERTAR_AGENDA` y `INSERTAR_NOTIFICACION` | Modelo preservado, **no hay worker** |
| Próximo viernes posterior, incluso si hoy es viernes | `proximoViernes()` | Tests de días y cambio de año |
| `SCOPE_IDENTITY()` del driver legado para `AGENDA_ID` | `OUTPUT INSERTED.ID`, `insertReturning()` | Intención preservada; compatibilidad con triggers pendiente |
| Cache de archivos para disparo/log | Propuesta de worker autónomo/log estructurado | Decisión correcta; no implementado |

**Importante:** las 24 acciones R10, el reporte, el login, los demás jobs y módulos PHP están fuera de la corrección C01-R02 de D-04; no declarar que funcionan en Node a partir de estos contratos.

## 4. Observaciones y condicionantes que deben conservarse

### E01-R02-OBS-01 — INSERT OUTPUT y triggers de INSERT (ALTA para homologación)

`lib/server/jobs/vencimientos.ts` utiliza `INSERT ... OUTPUT INSERTED.ID` **sin `INTO`**, y `db/client.ts` lo exige para `insertReturning`. **SQL Server no permite ese patrón si la tabla destino posee un trigger habilitado para el evento correspondiente** (documentación Microsoft: https://learn.microsoft.com/en-us/sql/t-sql/queries/output-clause-transact-sql/). El verificador de esquema genera una consulta de triggers, pero **no se ha ejecutado**. **No afirmar que AGENDA_COMERCIAL tenga triggers**: es riesgo condicionado, no fallo reproducido.

**Condición:** antes de implementar/homologar C5, confirmar triggers reales de `AGENDA_COMERCIAL` en copia fiel autorizada y adaptar la recuperación del ID a un método compatible, conservando la misma conexión/transacción y sin tabla/campo nuevo. Probar que el ID de la notificación es el real y que se hace rollback en fallos.

### E01-R02-OBS-02 — Excepción app lock: allowlist definida, pero NO integrada

`db/applock.ts` define dos sentencias fijas, objetos de `ALLOWLIST` por identidad y `interpretarApplock`. **No existe ejecutor ni interfaz del driver que adquiera/libere el bloqueo de sesión**. Eso es correcto para un contrato previo al Lote C5, pero **no equivale a protección operativa contra duplicados**.

**Condición:** en implementación futura usar conexión física dedicada única, `finally`, manejar códigos de retorno, cierre de sesión y falla de liberación. La `withTransaction()` existente obtiene pool y no constituye por sí misma el contexto de sesión necesario para el app lock. No liberar `EXEC` arbitrario.

### E01-R02-OBS-03 — Idempotencia y concurrencia aún no probadas

`BLOQUEAR_TARIFA` con `UPDLOCK/HOLDLOCK` es una **declaración** de consulta, no una transacción en funcionamiento. El lock de aplicación sólo coordina instancias que piden el mismo recurso en la misma base/principal de bloqueo; el PHP no lo pide. Se requiere prueba autorizada con 2 ejecuciones, N gerentes, fallo intermedio y rollback, sin crear estructura nueva. La ausencia de un índice UNIQUE/estructura física del DB1 impide asegurar aislamiento por predicado sólo por lectura de código.

### E01-R02-OBS-04 — Precisión de alcance y pendientes de negocio

- El vendedor inactivo mantiene por ahora la lógica PHP **para el contrato**, pero la regla nueva propuesta de excluirlo/reasignar **NO fue aprobada**; no introducir cambios no autorizados.
- 10 horas está **documentado en el ZIP**, no en la configuración productiva real. `FRECUENCIA_OPERATIVA_NODE=null`: falta frecuencia operativa y modo de arranque (Task Scheduler o worker) autorizado.
- Corte y rollback PHP/Node requieren ventana, orden de desactivación/activación y verificación sin solapamiento. No establecer fecha por cuenta propia.
- Falta autenticación real, verificación de esquema de DB1 en copia de homologación, permisos para `sp_getapplock` y paridad de zona horaria.
- El verificador SQL `verificar-esquema-r10.ts` imprime metadatos sin alterarlos; se debe usar sólo en homologación autorizada. No se ha comprobado su comportamiento en DB1.

### E01-R02-OBS-05 — Pruebas 48/48 ≠ homologación

Los tests actuales validan contratos, consultas definidas, reglas de fecha, plan puro, objetos allowlisted e `insertReturning` con adaptador simulado. **No prueban ejecución real de app lock, disparo autónomo, commits/rollbacks, triggers, SQL ni conexión**. El 48/48 es afirmación de Claude sin CI verificable. No denominar funcional ni aprobado para producción.

## 5. Parecer y próximo passo

**Aprobar el cierre de C01-R02 únicamente como definición documental y contratos unitarios del job**, sin nuevas alteraciones requeridas por lectura estática del alcance comprometido. **Rechazar cualquier inferencia de que D-04 ya está ejecutado o de que Lotes B/C/C5 pueden iniciarse automáticamente**.

Las decisiones de PROCEIT sobre inactivos, periodicidad y excepción app lock deben ser expresas antes de concluir implementación del worker. El día/hora de corte se decide después de homologación y evidencia. La cuestión de `OUTPUT INSERTED` con triggers es **bloqueante potencial de C5** y debe verificarse en la copia real antes de declarar compatibilidad.

**Se mantiene PR #2 en Draft, sin merge, deploy ni SQL en DB1.** La auditoría F00 y los 50 RF continúan; ninguna función legada se descarta.
