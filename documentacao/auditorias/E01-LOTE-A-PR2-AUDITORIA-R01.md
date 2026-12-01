# TERPORT — E01 · Auditoría estática Lote A · PR #2 (R01)

**Fecha:** 01/12/2026. **Estado:** C01 requerida antes de continuar a Lote B/C. **Sin autorización de merge, deploy, SQL en DB1 ni pruebas de ChatGPT.**

## Fuente y cobertura
- PR privado: https://github.com/proceit-tech/terportV2/pull/2
- HEAD: `c439c6855177ce18fffc6e6a685e839ad7d3a4ad`. Base: `pro-364-import-prototype-ui`.
- 18 archivos cambiados; contratos de 16 consultas, 8 escrituras y un reporte; inventario de 19 tablas de **Agenda**; infraestructura SQL Server, validaciones e identidad deshabilitada por defecto.
- 29 declaraciones unitarias de prueba identificadas (7 + 13 + 9). Claude reportó 29/29, typecheck y build; **no hay CI para este commit ni ejecución independiente verificada**.
- La Agenda React sigue simulada; no se han creado todavía servicios/rutas operativos SQL para las 24 acciones. No hay evidencia de conexión a homologación.

## Observaciones que requieren C01

| ID | Prioridad | Evidencia / decisión |
|---|---|---|
| AUD-01 | Alta | `lib/server/db/client.ts:64–89` ejecuta cadenas SQL recibidas; `r10/schema-inventory.ts:288+` define `assertR10Columns` pero la conexión no la utiliza automáticamente. Restringir SQL por servicio/acción y no afirmar protección automática por inventario. |
| AUD-02 | Alta | `lib/server/db/config.ts:38–42` interpreta configuración booleana desconocida como `false`. Fallar con error ante valores inválidos, especialmente `TERPORT_DB_ENCRYPT`. |
| AUD-03 | Alta | `scripts/verificar-esquema-r10.ts:34–35` coteja columnas por tabla sin incluir `TABLE_SCHEMA`; un mismo nombre en varios esquemas puede provocar falsos positivos. Confirmar esquema verdadero en homologación autorizada, no suponer `dbo`. |
| AUD-04 | Alta | `r10/schema-inventory.ts:272+` registra tarea automática de vencimientos en `index.php` de R10 como D-04 y la excluye de E01. La función genera agendas y notificaciones; decisión expresa pendiente para conservar su efecto y evitar duplicidades si PHP/Node conviven. |
| AUD-05 | Alta | El login histórico no faltaba totalmente: se recuperó del ZIP general. Revisión del flujo LDAP, usuario activo y puerto, con fuentes sanitizadas; el proveedor productivo sigue sin decisión de TI. La identidad de Login tiene dependencias SQL adicionales a las 19 tablas de Agenda, pero **ya existentes en PHP**. No inventar objetos nuevos. |
| AUD-06 | Media | `db/positional.ts` no trata `?` en comentarios SQL ni identificadores entre comillas dobles. Comprobar la familia exacta de consultas que Node emitirá y documentar límites; ampliar cobertura en caso necesario. |
| AUD-07 | Pendiente | `db/client.ts` utiliza último resultado de `rowsAffected`; confirmar con triggers y conteo real en homologación. |
| AUD-08 | Pendiente | Los tipos/PK/FK/triggers de DB1 siguen sin comprobarse. El inventario es **de campos observados en PHP**, no DDL físico homologado. El SQL del verificador no fue ejecutado. |
| AUD-09 | Pendiente | Paridad de zonas horarias, validación de correo y semántica de fechas frente al PHP/SQL Server real debe homologarse. |
| AUD-10 | Pendiente | Tests informados por Claude, no confirmados vía CI. No hay acceso de ChatGPT a servidor, DB1 ni copia de homologación. |

## Fuente histórica para D-02

El ZIP `terport(1).zip` contiene `templates/login.edu.php`, `classes/startup.edu.php` y `classes/functions.edu.php`. Se preparó copia sanitizada y no ejecutable en GitHub **privado**, branch `reference/e01-login-sanitizado-20261201`, commit `36c1ac991d3db58b3d1110dc67ab8cb0b112f948`:

https://github.com/proceit-tech/terportV2/tree/reference/e01-login-sanitizado-20261201/reference/login-legado-sanitizado

El login histórico valida perfil, usuario ACTIVO y porto mediante `SYS_USUARIO`, `PUERTOS_USUARIOS` y `PUERTOS`, y contempla dos modos de verificación de contraseña. **No está confirmado el modo realmente usado en producción**. No copiar mecanismos históricos inseguros ni configuración de desarrollo. La copia general no demuestra que los archivos coincidan con la instalación actual.

## Cópia fiel de homologación

**No disponible ni autorizada para Claude/ChatGPT.** El responsable/TI debe confirmar un entorno de SQL Server que replique las tablas/columnas existentes, con credenciales gestionadas fuera de Git/Linear y sin operar en DB1 real. El código de verificación sólo debe correr cuando se autorice. No realizar DDL ni alteraciones.

## Parecer

**Lote A documentado y bien estructurado, pero con correcciones C01 pendientes.** La revisión está registrada como `COMMENT` en PR #2; no es aprobación de merge, funcionalidad, Lote B/C ni producción. Mantener PR Draft y regresar para auditoría posterior a C01. La auditoría F00 y los 50 requisitos se preservan por separado.