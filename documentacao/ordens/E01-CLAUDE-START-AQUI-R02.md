# TERPORT · E01-R02 — MANUAL DE ENTRADA Y ORDEN COMPLETA PARA CLAUDE (SIN CONTEXTO PREVIO)

**Corte verificado:** 01/12/2026. **Cliente:** TERPORT. **Responsable del proyecto:** PROCEIT. **Estado:** incorporación y desarrollo E01 acotado cuando el responsable remita esta orden; NO es autorización de acceso o modificación del servidor, DB1, despliegue o merge. **Lee este documento completo antes de actuar.**

## DECISIÓN ACTUALIZADA DEL RESPONSABLE — 01/12/2026 — SUSTITUCIÓN COMPLETA DE PHP POR NODE

**La PHP será retirada y sólo Node.js + React debe funcionar en la solución final.** Toda funcionalidad PHP legada debe ser inventariada, preservada como conocimiento y sustituida en Node.js conforme se migran los módulos. E01 debe entregar **Login + Agenda Comercial R10 operativos SIN PHP**, incluidas **todas las dependencias automáticas del `index.php` que afecten a esa Agenda**. La pregunta D-04 sobre vencimientos queda **DECIDIDA: OPCIÓN B, migrar a Node**. La recomendación anterior de dejar ese job exclusivamente en PHP está **REVOCADA** para la entrega final.

**Referencia vinculante de detalle:** [E01-D04 — Migración total PHP a Node](E01-D04-DECISAO-MIGRACAO-TOTAL-PHP-PARA-NODE-R01.md). El job `index.php:191–249` debe convertirse en proceso autónomo de Node, sin depender de visitas al sistema, con protección de ejecución única y transacciones para evitar duplicaciones, usando las **tablas y columnas existentes**. El job PHP **no puede continuar** al desactivar PHP. No encender ambos en paralelo contra la misma BD. No inventar frecuencia, esquema ni credenciales.

**Importante para el cronograma:** no afirmar que *todo TERPORT* puede apagar su PHP mientras existan módulos legados necesarios todavía sin sustituir; cada módulo se corta sólo después de la cobertura/validación Node. La E01 puede eliminar dependencia PHP de **Login y Agenda** una vez homologados todos sus flujos, job y reportes, no implica que los demás 50 requisitos estén desarrollados.

**Restricciones intactas:** PR Draft; sin merge, SQL productivo, DDL, deploy ni corte sin autorización expresa del responsable. Claude debe entregar primero diseño/matriz del D-04 dentro de C01 y solicitar auditoría.

## DECISIÓN DEL RESPONSABLE — E01: MISMAS TABLAS Y CAMPOS DEL PHP R10 (01/12/2026)

**Respuesta obligatoria a la decisión "¿Contra cuál banco la E01 debe grabar la Agenda?": Opción A — Legado, vía COPIA FIEL de homologación.**

1. **La E01 reutilizará EXACTAMENTE las tablas y columnas existentes que la Agenda Comercial PHP R10 utiliza**, preservando nombres, tipos reales, relaciones, comportamiento de lectura/escritura y las reglas de negocio. **No crear tablas, campos, columnas nuevas, renombrar, reestructurar, alterar tipos, añadir constraints ni ejecutar migraciones para la E01 sin autorización explícita del responsable**.
2. Para homologación, usar sólo una **copia fiel y autorizada del esquema/datos de prueba del DB1 legado**, no una BD de diseño nuevo. Reproducir los mismos objetos de la versión operativa del PHP y validar la integridad de la copia antes de probar escrituras. **Claude no está autorizado a copiar, leer o escribir DB1 por su cuenta**.
3. **En producción**, sólo tras homologación y aprobación expresa del responsable, la aplicación Node deberá trabajar con las **mismas tablas existentes en el DB1** que la PHP R10 utilizaba; no escribir directamente en DB1 durante el desarrollo.
4. Si una columna/tabla indicada en el código PHP no existe en la BD de homologación, o su tipo/clave no está confirmado, marcar **PENDIENTE — divergencia PHP R10 × DB1**, indicar archivo/línea/SQL afectado y **parar la función dependiente**. No suponer, crear, sustituir por equivalente ni inventar una solución.
5. Para login, utilizar el mecanismo de identidad autorizado por TERPORT. **No inventar tabla de usuarios/campos de autenticación en DB1** ni basarse en `mockUsers` como login real. Si la autenticación real requiere un almacén adicional, proponerlo en la revisión técnica y **pedir decisión** antes de implementarlo.
6. Esta decisión **NO cambia el plan F02** de un SQL Server nuevo para el sistema completo. E01 es una entrega incremental sobre el **esquema legado intacto**. La pregunta de Claude no autoriza aplicar ahora el diseño V2 (opción C) ni conectarse directamente a producción sin homologación (opción B).
7. Conservar el layout React/Next.js existente. Cambiar backend de PHP a Node.js **no implica modificar la base ni perder funciones**. Para cada una de las 24 acciones, entregar matriz `acción R10 → SQL exacto → tabla.columna existente → servicio Node → evidencia en homologación`.

**Esta es una decisión de alcance del responsable, no una simple preferencia del asistente. No reabrirla como pregunta genérica A/B/C.**

## 0. Qué es este proyecto y qué problema resolvemos

TERPORT es una operación portuaria con sistema de gestión tarifaria y comercial histórico **PHP + SQL Server**, y un **prototipo React/Next.js** de interfaz aprobado visualmente. PROCEIT está realizando la ingeniería reversa del legado antes de construir un **sistema nuevo** en React/Node.js/SQL Server. El plan total contempla **50 requisitos de negocio RF-01…RF-50**, que existen como tareas separadas en Linear.

**Cambio de prioridad aprobado por el responsable:** en vez de esperar que todos los módulos estén terminados, adelantar la **Entrega 01 (E01)** con (a) login real y (b) **Agenda Comercial completa**, usando exactamente las reglas y el comportamiento de una versión PHP R10 que PROCEIT envió al cliente y **que el cliente comunicó como funcional**. La auditoría histórica completa y los 50 RF continúan en paralelo; no se cancelan ni se considera que E01 equivale al sistema completo.

**Objetivo estricto:** NO copiar el diseño PHP; CONSERVAR el diseño/navegación/componentes del prototipo React e implementar **en Node.js** las funciones y reglas de la Agenda PHP R10, con autenticación real e integración segura a SQL Server cuando el responsable autorice la conexión. Una regla no documentada no se inventa.

## 1. Identidad de cada repositorio y branch — verificado en GitHub

### Aplicación nueva (PRIVADO): `proceit-tech/terportV2`
- `main` HEAD `1c8a18328939cc8b2e0d30fc24ae566cbda89522`: **sólo documentación antigua; NO usar como punto de partida del código React**.
- `pro-364-import-prototype-ui` HEAD `538b6d53f0552731d987074b14e0b54c1396be55`: **PROTOTIPO REACT, UI aprobada**, en `prototype-ui/`, ~149 archivos de prototipo. **ESTA es la rama BASE para crear `feature/e01-login-agenda-r10`**; PR #1 Draft de importación.
- `reference/agenda-r10-php52-20261201` HEAD `599d1a3d7d7c7d5ea3242562af002ca867530254`: **FUENTE PHP R10**, guardada como evidencia **sin fusionar** con el prototipo. Carpeta `reference/agenda-r10-php52/` contiene ZIP original de 50.146 bytes, 19 archivos extraídos y manifiesto. Esta branch es **sólo lectura**, no se hace merge de ella a una rama React.
- En un checkout local de trabajo de Claude: obtener las dos ramas por Git y leer cada árbol en su branch o mediante `git show`/worktrees separadas. **No esperar que un solo checkout incluya los dos conjuntos**.
- El acceso GitHub de Claude a este repo privado debe estar autorizado por el responsable; los enlaces no conceden permisos automáticamente.

### Auditoría/órdenes (PUBLICO temporalmente): `proceit-tech/terport`
- Branch documental `pro-366-inventario-legado-f00`, PR #2 **Draft**. Aquí están las fichas F00, hashes, inventario, matriz de menú y las órdenes internas de PROCEIT sin secretos.
- La rama `main` de este repo contiene material histórico/prototipo y **no es la base de desarrollo de E01**.
- **No publicar** el ZIP PHP, conexiones, secretos, estructura confidencial o datos de cliente en este repo público.

### Orden de lectura obligatoria
1. **Este documento E01-R02**, que reemplaza E01-R01 como guía de primera entrada. La R01 queda preservada como histórico.
2. Registro de última entrega PHP `F00-005-AGENDA-COMERCIAL-R10-PACOTE-CLIENTE-R01.md` en `terport`.
3. Auditoría `LEG-MEN-001-AGENDA-COMERCIAL-V2-R01.md`, recordando que **se basó en ZIP general anterior**; hay 14 diferencias de archivo con la R10.
4. Política `F00-004-PRESERVACAO-VERSOES-REGRAS-REQUISITOS-R01.md`: ningún cambio de versión elimina automáticamente una regla histórica.
5. Leer **completo** el prototipo React en su branch y **los 19 archivos completos** de R10 en su branch. Después estudiar el contrato real API y SQL, sin ejecutar herramientas de activación del menú.

## 2. ATENCIÓN: documentación `CLAUDE.md`, `AGENTS.md`, `README.md` desactualizada

El `terportV2/main` de 23/11 contiene instrucciones previas que dicen equivocadamente que `terport` es sólo el prototipo y que `terportV2` todavía no tiene fuentes PHP; también dicen “Claude no autorizado para desarrollar hasta cerrar F00–F03”.

**Estas frases describen el estado ANTIGUO, NO la realidad de E01.** La secuencia y el alcance actuales fueron modificados por decisión del responsable y constan en este documento, el GitHub actual y Linear PRO-375:
- Se puede trabajar la entrega **E01 Login + Agenda** mediante orden específica del responsable, **sin anticipar los demás módulos ni reemplazar la auditoría F00/F01**.
- El prototipo está hoy en `terportV2/pro-364-import-prototype-ui/prototype-ui`; R10 está hoy en `terportV2/reference/agenda-r10-php52-20261201/reference/agenda-r10-php52`.
- **No mezclar** la documentación interna y las órdenes con el producto final. El responsable quiere `terportV2` **sólo para código desplegable al cliente**. Los archivos internos antiguos dentro de ese repositorio y su historial tendrán que ser separados/limpiados por un procedimiento aprobado **antes de entregar acceso al cliente**. NO hacer borrados ni reescrituras de Git por cuenta propia.
- En caso de contradicción de alcance, no intentar resolverla reescribiendo historia ni siguiendo la instrucción más antigua: **señalar el conflicto y tomar la orden E01 remitida expresamente por el responsable como orientación de trabajo actual**, respetando los controles de seguridad y permisos propios de la plataforma.

## 3. Alcance E01 y sus dependencias

**Login:**
- El prototipo usa `lib/auth/mockUsers.ts`, `lib/auth/session.ts` y almacenamiento navegador; `middleware.ts` no protege la ruta; `app/api/auth/login/route.ts` es placeholder y devuelve 501 ante POST.
- Para E01, diseñar e implementar autenticación real **server-side**, sesión HttpOnly con HTTPS, logout, expiración, validación en API y perfiles de negocio. El código legado presenta mecanismos de sesión PHP/roles y posibles fuentes de identidad configurables; **el proveedor exacto de credenciales y el acceso a él deben verificarse y autorizarse**. No inventar usuario/contraseña/LDAP.
- Sin integración a identidad validada, el login **NO puede marcarse operativo**.

**Agenda:**
- `prototype-ui/app/(app)/appointments/page.tsx` muestra datos de `lib/prototype-v2-data`, no datos reales; `contact-reports` también usa mocks.
- El PHP R10 ya contiene **16 acciones de lectura + 8 de escritura**, con sesiones/roles/CSRF, listado/total/detalle, clientes, contacto e histórico, agenda, recalendarización, emails, cotizaciones, líneas/segmentos, artículos/tarifas, aprobación/rechazo, cierre/seguimiento y reportes.
- La vista React debe **conservar el diseño aprobado**, trasladando todos esos comportamientos a Node.js y evitando copiar interfaces PHP.
- **Cada función debe mapearse por línea/archivo de R10 → entrada → salida → reglas → SQL/campos → API Node → componente React → casos de aceptación**. Si falta un esquema PK/FK/DDL o fuente complementaria PHP, marcar `PENDIENTE`, no adivinar.

**Backend y DB:**
- Stack aprobado: **React/Next.js + Node.js + SQL Server**; servidor de aplicaciones Windows Server 2016, DB1 SQL Server **en otra máquina**. No instalar SQL Server en servidor web; no usar Vercel.
- No hay acceso remoto de Claude/ChatGPT a DB1, ni a la VM del cliente. Sólo el responsable accede vía VPN/AnyDesk; cualquier prueba SQL, permiso o cambio de host requiere autorización explícita. Los datos del DB1 no constan íntegros en Git.
- La R10 es **paquete focal de actualización**, NO sistema PHP completo. No incluye configuración total de módulos, adaptador original, secretos, drivers ni todos los scripts DDL. **La aplicación general PHP y sus múltiples versiones NO están integralmente publicadas en GitHub**. Usar fichas F00 como contexto sin atribuirles certeza del entorno productivo.

## 4. Infraestructura real — no confundir rutas

- **Servidor Node:** el responsable clonó la branch del prototipo en `C:\\TERPORT\\terportV2`; existe una versión local de `prototype-ui/package.json` y `package-lock.json` actualizada por el responsable a **Next 16.4.6**, todavía **no reconciliada/publishada** en la branch del GitHub. Registro histórico: Node v26.13.1/npm11.20.0/Git2.56.1; build/typecheck sin errores informados; login visible localmente en `127.0.0.1:3001`. Ninguna prueba de Agenda/DB1 está demostrada.
- **Ruta PHP indicada en mensaje de envío al cliente:** `C:\\xampp\\htdocs\\terportv2\\` — **ruta distinta**, aparece en captura de WhatsApp; instalación actual **no comprobada**.
- No hacer `git pull/reset/checkout/clean` ni instalación o servicio en `C:\\TERPORT\\terportV2` sin que el responsable compare y preserve cambios locales. Desarrollar en clon/ambiente de Claude aislado y PR Draft.
- SQL Server real: esquema, permisos de escritura, drivers Node, credenciales, condiciones de red, datos de prueba y procedimientos de homologación **pendientes**. Preparar contratos e implementación hasta donde la fuente lo sustente; marcar dependencias bloqueantes.

## 5. Fases e instrucciones de autorización

| Etapa | Finalidad | Situación |
|---|---|---|
| F00/PRO-356 | Auditar histórico PHP/SQL menú por menú | En curso. No suspender |
| **E01/PRO-375** | **Primera entrega React/Node — Login y Agenda R10** | **Adelantada por decisión del responsable;** Claude recibe alcance específico ahora |
| F01/PRO-358 | Confrontar legado y todas las versiones con **50 RF** y prototipo | Pendiente |
| F02/PRO-359 | Diseño de base SQL Server V2 nueva, mapeo y migración | Pendiente |
| F03/PRO-360 | Arquitectura completa, módulos y backlog futuro | Pendiente |

**No diseñar ni implementar el resto de los 50 RF como parte de E01.** En el Linear del proyecto TERPORT — Sistema Tarifario hay **50 tareas cuyos títulos empiezan RF-01…RF-50**, pero **sus descripciones completas están en Linear**, no en un archivo integral verificado en Git. No afirmar cobertura ni inventar requisitos; Claude debe tener acceso autorizado a Linear o recibir exportación controlada antes de trabajar la F01.

## 6. Lectura, secuencia y aceptación para un agente nuevo

1. Confirmar que puede leer ambas branches de `terportV2` y la orden del repo `terport`. Reportar SHAs, no asumir acceso.
2. Leer todo R10 y prototipo; comprobar que no hay interfaz/API que quede fuera del mapeo. **Primera salida requerida:** matriz de 24 operaciones, diferencias de UI, reglas, SQL y dependencias de login; entregarla al responsable.
3. Crear trabajo en branch nueva **`feature/e01-login-agenda-r10` a partir de `pro-364-import-prototype-ui`** cuando esté autorizado a avanzar. No hacer merge de branch PHP.
4. Priorizar login/seguridad y Agenda completa en lotes separados y auditables. Implementar consultas parametrizadas, transacciones y control server-side; no trasladar vulnerabilidades PHP, secretos ni hacks de PHP 5.2.
5. No ejecutar SQL en DB1, no modificar esquema, no tocar el servidor, no hacer deploy ni merge. Tests locales sólo dentro de alcance expresamente autorizado. Reportar pruebas realmente realizadas/no realizadas.
6. Abrir PR **Draft** para revisión ChatGPT/PROCEIT, con commits, archivos, matriz, casos, bloqueos y STOP antes de merge o despliegue.

## 7. Ligações canônicas

- **GitHub app privado:** https://github.com/proceit-tech/terportV2
- **React aprovado (branch):** https://github.com/proceit-tech/terportV2/tree/pro-364-import-prototype-ui/prototype-ui
- **R10 (branch de referência):** https://github.com/proceit-tech/terportV2/tree/reference/agenda-r10-php52-20261201/reference/agenda-r10-php52
- **GitHub análise:** https://github.com/proceit-tech/terport/pull/2
- **Linear E01:** https://linear.app/proceit/issue/PRO-375
- **Linear F00:** https://linear.app/proceit/issue/PRO-356
- **Linear LEG-MEN-001:** https://linear.app/proceit/issue/PRO-366
- **Linear infraestrutura:** https://linear.app/proceit/issue/PRO-364
- **Linear 50 RF (projeto):** https://linear.app/proceit/project/terport-sistema-tarifario-efdb20557714
- **Linear plano mestre:** https://linear.app/proceit/document/terport-v2-plan-maestro-de-ingenieria-inversa-y-documentacion-r01-6daa727bebd7

---

## 8. ORDEN DETALLADA DE TRABAJO E01-R01 (ANEXO ÍNTEGRO)

El siguiente texto preserva íntegramente el alcance funcional, los contratos de 24 acciones, el plan por lotes y los criterios de aceptación preparados para el equipo. **En caso de diferencias de nomenclatura o estado de repositorios, prevalece el encabezado actualizado E01-R02 y los hechos verificados**.

# TERPORT · E01-R01 — ORDEN COMPLETA PARA CLAUDE — Login real + Agenda Comercial R10 en React/Node

**Fecha:** 01/12/2026. **Responsable:** PROCEIT. **Estatus:** orden preparada para ejecución por Claude tras el envío por el responsable. No equivale a merge, despliegue ni acceso a base productiva.
**Linear:** PRO-375 (Entrega 01); PRO-366 (Agenda PHP); PRO-364 (prototipo/servidor); PRO-356 (auditoría histórica, que sigue independiente).

## Repositorios y versiones obligatorias

- **ÚNICO REPOSITORIO DE CÓDIGO NUEVO:** `proceit-tech/terportV2` (**PRIVADO**). El prototipo aprobado está en branch `pro-364-import-prototype-ui`, HEAD comprobado `538b6d53f0552731d987074b14e0b54c1396be55`, raíz `prototype-ui/`. El código nuevo se desarrollará sobre este prototipo, sin rediseño de UI.
- **FUENTE PHP R10, EXACTAMENTE LA ENVIADA Y REPORTADA FUNCIONAL AL CLIENTE:** mismo repo privado, branch de referencia **AISLADA** `reference/agenda-r10-php52-20261201`, commit `599d1a3d7d7c7d5ea3242562af002ca867530254`, raíz `reference/agenda-r10-php52/`.
  - ZIP inmutable: `reference/agenda-r10-php52/ORIGINAL_R10_MENU_CORRIGIDO_PHP52.zip`.
  - **19 archivos legibles uno a uno** en `reference/agenda-r10-php52/extracted/`.
  - Manifest de integridad: `reference/agenda-r10-php52/MANIFEST.json`.
  - SHA-256 original: `d2c33ff63e600fde8072a4701df68ab186fa1f5e701ed6563b35ab60637481ad`, tamaño 50.146 bytes.
  - La fuente PHP es **REFERENCIA para análisis/portabilidad**, no artefacto de despliegue React/Node; **NO MERGEAR ESTA BRANCH**.
- **Repositorio de documentación y auditoría:** `proceit-tech/terport` (público por decisión temporal; jamás subir secretos/fuentes PHP allí). Informes F00-005 y LEG-MEN-001, PR #2 Draft. No crear órdenes internas en `terportV2`.
- El Git del servidor del cliente dispone de deploy key **read-only**, por lo tanto no presuponer que puede publicar PR. No usar el servidor para generar commits ni modificar servicios.

## Objetivo exacto de esta primera entrega

Transformar el **prototipo React aprobado** en aplicación **real** en **React/Next.js + Node.js + SQL Server**, empezando únicamente por:
1. **Login real y sesión segura**, sin mockUsers, login de texto plano o storage cliente como fuente de autorización.
2. **Agenda Comercial completa**, usando todas las funciones y reglas entregadas en la **PHP R10 confirmada como funcional por el cliente**, con UI y navegación del prototipo React.
3. Datos reales sólo en ambiente/control de acceso autorizados; otros módulos del prototipo siguen sin integrar y no deben presentarse al cliente como operativos. **No desarrollar RF-01..RF-50 ahora**, ni borrar funcionalidades antiguas; la auditoría F00/F01 sigue.

**NO copiar pantallas HTML/CSS heredadas del PHP a la UI nueva.** PHP = especificación funcional a verificar. React existente = diseño visual y navegación de referencia. Backend de nueva aplicación = Node.js con consultas SQL Server correctas, parametrizadas y autorizadas.

## Revisión previa obligatoria — no programar antes de leer

### A. Prototipo
Examinar la branch `pro-364-import-prototype-ui` completa, especialmente:
- `prototype-ui/app/(auth)/login/page.tsx`
- `prototype-ui/lib/auth/session.ts`, `mockUsers.ts`, `roles.ts`
- `prototype-ui/middleware.ts` (actualmente permite cualquier acceso)
- `prototype-ui/app/api/auth/login/route.ts`, `me/route.ts`, `logout/route.ts` (placeholders)
- `prototype-ui/app/(app)/appointments/page.tsx` (Agenda de datos simulados)
- `prototype-ui/app/(app)/contact-reports/` (historias/contactos simulados)
- Componentes, menús y estilos existentes; rutas ya utilizadas; contrato del nuevo layout.
- `package.json` y lockfile de la branch. **OJO:** la máquina del cliente tiene cambios locales a Next.js 16.4.6 no publicados; NO hacer pull/reset/checkout/limpieza del working tree del servidor. Dejar plan de conciliación de versiones y que el responsable la ejecute/autorizada.

### B. PHP R10 exacto
Examinar **todos** los 19 archivos del paquete, no sólo el `api.php`. Orden de lectura funcional:
1. `extracted/comercial_v2/api.php`: **24 acciones** (16 lectura + 8 escritura).
2. `extracted/comercial_v2/seguridad.php`: sesión heredada, roles, CSRF y compatibilidad PHP 5.2.
3. `extracted/comercial_v2/conexion.php`: adaptador SQLSRV y contratos; no copiar secretos ni asumir DBA.
4. `extracted/comercial_v2/agenda_servicio.php`, `agenda_escritura.php`, `catalogos_servicio.php`, `cotizaciones_servicio.php`, `cierre_servicio.php`, `reporte.php`: SQL, validaciones, estados, cálculos, notificaciones, transacciones y formato de reportes.
5. `extracted/templates/agenda_comercial_v2.edu.php`, `agenda_comercial_detalle_v2.edu.php` y `extracted/assets/js/comercial_v2/agenda.js`, `detalle.js`, `assets/css/comercial_v2.css`: flujos/UX reales.
6. `extracted/index.php` y `extracted/tools/*`: rutas y activación de menú; **no ejecutar herramientas ni reemplazar index.php instalado**. El index del R10 (439 líneas) difiere del index del ZIP general (714).

**Limitación documentada:** R10 es un paquete de actualización, no toda la aplicación PHP. Dependencias como `classes/startup.edu.php`, `configs/modules.edu.php`, PHPMailer, catálogos y esquema completo DB1 **no están todos dentro del paquete R10**. Para una regla no sustentada por la fuente, documentar `PENDIENTE` y utilizar auditoría/ZIP general como contexto identificado; no inventar APIs/tablas/permisos.

### C. 24 acciones a cubrir

**16 lecturas:** `agenda.listar`, `agenda.total`, `agenda.detalle`, `agenda.historial`, `agenda.contactos`, `agenda.clientes`, `agenda.motivos`, `agenda.contacto`, `agenda.email.leer`, `agenda.cotizaciones`, `agenda.catalogos`, `agenda.indicadores`, `agenda.permisos.aprobacion`, `agenda.cotizaciones.catalogo`, `agenda.articulos`, `agenda.tarifas`.

**8 escrituras:** `agenda.crear`, `agenda.recalendarizar`, `agenda.contacto.guardar`, `agenda.email.guardar`, `agenda.contacto.cerrar`, `agenda.cotizacion.guardar`, `agenda.cotizacion.rechazar`, `agenda.cotizacion.aprobar`.

Para **cada** acción construir matriz `PHP acción → reglas y permisos → entradas/salidas → función Node → endpoint/servicio → pantalla/componente React → tablas/campos SQL → aceptación y errores`. No considerar concluida una acción porque existe solamente el botón. Respetar el control de borradores, historia entre agendas del mismo cliente, fechas ISO/semanas, niveles, tarifas, roles de aprobación y cierre con próxima agenda. No confundir `APLICADO` en cotización con `APROBADO` definitivo de tarifa: la fuente actual puede crear `PROVISORIO`.

## Implementación por lotes con auditoría

### Lote A — Auditoría de diferencias y arquitectura mínima
- Comparar directamente las 24 acciones PHP y contratos con las pantallas simuladas React.
- Definir rutas y tipos Node para mismos comportamientos (entrada, salida, errores, límites, concurrencia).
- Identificar tabla/columna real **sólo en fuentes**, marcar ausencia de DDL vivo; presentar tabla de trazabilidad y lista de bloqueos antes de cambios irreversibles.
- Preparar plan de login seguro con proveedor/validador de credenciales **real**, a confirmar según entorno del cliente (LDAP/identidad de TERPORT/SQL autorizado). No asumir que el `mockUsers.ts` es la fuente real ni crear contraseñas estáticas.

### Lote B — Login + protección del servidor
- Implementar autenticación real en backend Node mediante integración autorizada, validación server-side, sesión firmada o almacenada en servidor con cookie `HttpOnly`, `Secure` bajo HTTPS, `SameSite`, expiración y logout.
- Validar sesión/autorización en **todas** las APIs y páginas protegidas. Acesso de administrador/gerência/usuário conforme as regras efetivamente mapeadas, sem inventar exceções.
- Remover dependência operacional de `authenticateMockUser` e da sessão em `localStorage/sessionStorage`; dados simulados podem sobreviver apenas no contexto isolado de demo, nunca como auth de produção.
- Em caso de falta de configuração real de identidade, construir adaptador claramente incompleto, **não ativar login falso** nem declarar conclusão do Lote B.

### Lote C — Agenda real no layout aprovado
- Adaptar `/appointments` e páginas de detalhe/histórico já existentes para dados reais preservando layout, estilos, componentes, nomenclatura e navegação.
- Implementar 24 ações equivalentes via backend Node/SQL Server. Nenhuma conexão direta SQL a partir do browser; usar consultas parametrizadas, transações para alterações compostas, validações de negócio no servidor, bloqueio de alterações sem permissão, proteção CSRF.
- Cobrir: agenda semanal, pesquisa por cliente, total histórico, inclusão, reagendamento, detalhe, contato, motivos, histórico compartilhado, rascunho, emails HTML com controle de concorrência, segmentos/linhas/portos, artigos/tarifas, cotações, rejeição/aprovação, fechamento com seguimento e relatórios/Excel disponíveis na R10.
- Não implementar placeholders silenciosos nem hardcode de métricas; usar estados vazios e mensagens de erro reais. Preservar filtros/paginação e semântica de indicadores.

### Lote D — Integração e evidência de entrega
- Configuração via ambiente/secret manager autorizado; credenciais nunca em Git, bundle cliente, logs ou PR.
- Infra TERPORT é on-premise Windows com DB1 SQL Server em servidor separado; **não instalar SQL Server** no servidor web; **não usar Vercel**.
- Não modificar o PHP implantado, SQL/DDL de produção, VPN/firewall, Windows services nem o diretório do cliente sem aprovação do responsável.
- Plano de homologação autorizado com usuários/dados de teste, teste de carga/concorrência, SMTP, aprovações, relatório e rollback. Executar somente o que o responsável permitir.
- Outros módulos mock do protótipo devem permanecer visualmente não operacionais / indisponíveis para entrega, sem reescrever telas nem perder navegação.

## Fluxo Git e condições de parada

1. Criar branch de implementação **`feature/e01-login-agenda-r10` a partir de `pro-364-import-prototype-ui`** (não partir da branch PHP).
2. **Nunca mesclar** `reference/agenda-r10-php52-20261201` na branch do produto. Usar `git show`, worktree **separado** ou leitura GitHub para consultar R10. O ZIP é evidência, não código implantável.
3. Preservar todas as alterações do React e arquivos completos, sem criar segundo frontend, sem substituição de layout. Commits separados por lote.
4. Abrir **PR Draft** para auditoria do ChatGPT, referenciando PRO-375; indicar base e HEAD. Sem merge para main, sem deploy, sem commits em branch do servidor, sem force push.
5. Reportar arquivo completo alterado, matrizes, endpoints, estado dos 24 casos, riscos e diferenças. Não afirmar testes executados sem evidência. Tests/CI locais só no ambiente do Claude e conforme autorização; **nenhum SQL real no DB1**.
6. Se houver incerteza sobre a identidade real ou coluna SQL de DB1, continuar o que estiver comprovado e registrar o bloqueio em vez de inventar ou executar scripts.
7. **STOP antes de deploy e merge**: solicitar auditoria de ChatGPT e autorização expressa do responsável.

## Critérios de aceite da Entrega 01

- Layout React aprovado foi mantido visualmente; sem CSS PHP trazido como novo design.
- Login autentica **identidades reais** sem usuários mock, proteções server-side + logout e sessão coerentes.
- 24 ações da R10 rastreadas e cobertas ou com lacuna explicitamente documentada e aprovada, sem apresentar incompleto como operacional.
- Contatos, cotações, histórico, emails, aprovações, fechamento e seguimento realmente persistidos no SQL Server autorizado.
- Falhas de rede, sessão vencida, perfis, concorrência, SQL e SMTP tratadas sem perda silenciosa de dados.
- PR Draft com código para auditoria, migração/rollback documentados em local interno e nenhuma intervenção de produção.
- Os 50 RF restantes, versões anteriores PHP e a F00/F01 **não são descartados nem modificados**.

**Entregável imediato de Claude:** iniciar pela leitura integral das duas branches, reportar matriz de lacunas e plano de arquivos/lotes; desenvolver Lotes B/C depois de identificar dependências e sob as aprovações do responsável. Não apresentar trabalho não executado como concluído.
