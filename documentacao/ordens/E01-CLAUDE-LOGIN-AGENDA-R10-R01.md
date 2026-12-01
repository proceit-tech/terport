# TERPORT · E01-R01 — ORDEN COMPLETA PARA CLAUDE — Login real + Agenda Comercial R10 en React/Node

> **01/12/2026 — ESTE TEXTO R01 FOI CONSOLIDADO EM [E01-R02 — START AQUI PARA CLAUDE](E01-CLAUDE-START-AQUI-R02.md).** Para um Claude sem contexto anterior, começar pela R02, que inclui a ordem R01 na íntegra, o estado verificado dos dois repositórios, 50 RF no Linear, conflitos de instruções antigas e bloqueios de infraestrutura. R01 preservada para histórico.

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
