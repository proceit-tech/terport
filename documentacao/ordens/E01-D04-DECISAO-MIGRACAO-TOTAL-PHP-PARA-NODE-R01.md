# TERPORT — E01 · Decisão D-04: substituição do PHP por Node.js (R01)

**Decisão expressa do responsável PROCEIT — 01/12/2026.** Substituição **definitiva** da aplicação PHP por React/Next.js + Node.js, preservando regras funcionais do legado. **A opção A (“job somente em PHP”) está REJEITADA para a solução final. A opção aprovada é B (“migrar o job para Node”), com conclusão anterior à desativação de PHP.**

## 1. Regras de escopo

1. **Não existe PHP como dependência do produto final.** Toda função PHP relevante do sistema anterior — menus, APIs, login, validações, processos em background, relatórios, e-mails, cálculos, estados, históricos e integrações — deve ser inventariada e migrada em entregas controladas para Node.js, preservando o layout React aprovado.
2. A **primeira entrega E01** é **login real + Agenda Comercial R10 completa**, **incluindo todos os efeitos e dependências PHP necessários para funcionar sem o PHP**. Os demais módulos do TERPORT serão migrados posteriormente, conforme auditoria histórica e confronto com os 50 requisitos; não serão esquecidos nem simulados como operacionais.
3. **Desligar PHP integralmente já na E01 só será possível se todos os serviços antigos que os usuários ainda precisam forem substituídos no Node**. Caso existam outros módulos ainda em produção e não migrados, seu corte depende de um plano de substituição desses módulos. Não declarar que PHP pode ser removido de todo o sistema enquanto houver funções indispensáveis sem correspondente Node.
4. **Não modificar o banco legado nesta E01.** Node utiliza os nomes de tabelas e colunas que existem no PHP R10 e que forem comprovados na cópia fiel de homologação. Não criar campos, colunas, tabelas, migrations, DDL, novos estados ou regras sem decisão expressa do responsável. R10 é o baseline funcional da Agenda e o ZIP geral do TERPORT conserva a cobertura histórica.
5. **Não manter o PHP executando jobs como solução permanente**. Durante eventual transição, apenas **um** processo poderá gerar registros automáticos; proibir execução concorrente entre PHP e Node na mesma base.

## 2. D-04 — Job de vencimento de tarifas: o que o R10 faz

**Fonte comprovável:** `terportV2`, branch `reference/agenda-r10-php52-20261201`, arquivo `reference/agenda-r10-php52/extracted/index.php`, linhas **191–249**.

- **Disparo legado:** o bloco roda quando o cache `cache/vencimientos` não existe ou supera `CACHE_TIME_FILES_LONG`; é acionado pela execução da rota `index.php`, não por um serviço autônomo agendado.
- **Critério SQL:** `TARIFA_CLIENTES_ARTICULOS.FecVcto` com `DATEDIFF(day,GETDATE(),FecVcto)<60` e tarifa sem entrada em `AGENDA_COMERCIAL_NOTIFICACIONES.TARIFA_ARTICULO`. Utiliza `CLIENTES` e `VENDEDOR` para identificar o responsável.
- **Destinatário:** vendedor com `VENDEDOR.USUARIO_ID` quando cadastrado; do contrário, `MIEMBROS_COMERCIAL` em rol `Gerencia Comercial` e `SYS_USUARIO.ESTADO='ACTIVO'`. Registrar cuidadosamente as condições da consulta e os possíveis destinatários múltiplos.
- **Efeito:** insere agendamento `PENDIENTE` em `AGENDA_COMERCIAL`, `TIPO_CONTACTO='Llamada'`, motivo começando por `Vencimiento Tarifa`, e data de contato calculada pelo PHP como **a próxima sexta-feira**; em seguida grava a associação em `AGENDA_COMERCIAL_NOTIFICACIONES` com `TARIFA_ARTICULO`, `AGENDA_ID` e `FECHA_CREACION`.
- **Observação de risco do legado:** o cache/consulta `NOT IN` por si só não garante ausência de duplicação sob concorrência; as duas inserções em comandos separados podem deixar agenda sem notificação se falhar o segundo. Não reproduzir essas fragilidades no Node.

**Não inventar o intervalo de agendamento** do novo processo: levantar o valor efetivo de `CACHE_TIME_FILES_LONG` e definir a frequência operacional explicitamente, com confirmação do responsável, sem depender de usuário abrir telas. Para evitar novas colunas, projetar mecanismo de execução única, concorrência e idempotência sobre as **tabelas existentes**, com transação SQL Server e proteção compatível com o esquema confirmado. Se o mecanismo demandar objeto/DDL não existente, apresentar como decisão, não criá-lo.

## 3. Ordem obrigatória ao Claude para C01/E01

1. **Atualizar D-04 de PENDENTE para DECIDIDO: migrar job integralmente para Node, não mantê-lo somente em PHP.** Não aceitar alternativa A como arquitetura final.
2. Antes de desenvolver, documentar a matriz `R10/index.php L191–249 → regras → tabelas/campos → função Node → disparo automático → transação/idempotência → casos de homologação`.
3. Incluir no escopo de entrega da **Agenda R10 funcional sem PHP** o novo job e o tratamento da sua execução, com lote técnico separado e auditável se necessário, **mas bloqueante para desativar PHP**.
4. Garantir que o **novo agendador funcione sem navegação web e sem processo PHP**, com logs de erro/execução e controle de instância única. Não migrar a mecânica de cache em arquivo como substituto de controle transacional.
5. No plano de corte, validar que o job PHP foi desabilitado/não roda no mesmo banco antes de habilitar Node; preservar caminho de rollback de operação sem duplicar a execução. **Nenhum desligamento real de PHP por Claude sem autorização**.
6. **Preservar tudo do PHP:** outras rotinas automáticas, scripts, relatórios, notificações e dependências descobertos na engenharia reversa F00 deverão ser listados na matriz de portabilidade, mesmo quando ficar para lote de módulo futuro. Não descartar tacitamente.
7. C01 pode registrar a decisão e arquitetura do job; **desenvolvimento/homologação ficam sujeitos ao processo de autorização do responsável**. Não executar SQL, DDL, testes em DB1, deploy ou merge como parte desta atualização.

## 4. Critérios de aceite da transição

- As **24 ações da API R10 + relatório + efeitos automáticos do index** necessários para Agenda estão cobertos por Node, sem telas mock apresentadas como reais.
- Login, sessão e controle de porto/perfil operam na fonte real de identidade confirmada pela TI; sem bypass ou hashing legado inseguro.
- Mapeamento SQL físico a **tabelas e colunas existentes** aprovado após conferência de cópia fiel de homologação.
- O job gera **um conjunto correto de agendamentos e notificações por tarifa/responsável**, preservando regras e evitando duplicações e gravações parciais.
- Node pode operar toda a **Agenda** sem PHP, comprovado em homologação autorizada. Nenhum outro módulo ainda dependente de PHP é desligado sem substituição.
- GitHub PR Draft, análise e aceite do responsável precedem merge/deploy/corte. Git `terportV2` continua código do produto; `terport` continua auditoria e ordens.

**Decisão registrada, sem execução nem alteração do código ou banco.**


## 5. Verificações das quatro pendências reportadas por Claude — R01-C01 (01/12/2026)

**Fonte PHP conferida no ZIP completo `terport(1).zip`**, SHA256 `3e89b3e3d92549ff38990cc8296075ad3eb7788553fb5641246fc2eb6fd506a6`; Agenda R10 ZIP SHA256 `d2c33ff63e600fde8072a4701df68ab186fa1f5e701ed6563b35ab60637481ad`. **Não houve execução de PHP ou SQL e a instalação atual não foi inspecionada.**

| Questão Claude | Evidência já entregue | Decisão de tratamento / pendência real |
|---|---|---|
| **P-J3 — CACHE_TIME_FILES_LONG** | `terport/configs/config.edu.php:41`: `define('CACHE_TIME_FILES_LONG', 1 * 36000);` = **36.000 segundos = 10 horas**. R10 `index.php:192` utiliza essa constante para idade do cache, mas NÃO inclui a configuração no patch R10. | **Valor histórico encontrado, logo não é desconhecido em todas as fontes**; verificar se a configuração instalada no cliente usa o mesmo valor. **TTL de cache acionado pela navegação não é automaticamente periodicidade de worker**; a frequência de disparo autônomo Node requer decisão operacional e homologação. |
| **P-J1 — vendedores inativos** | R10 `index.php:215–218`: quando `VENDEDOR.USUARIO_ID` existe, `SYS_USUARIO` é consultada por ID **sem WHERE ESTADO='ACTIVO'**. O campo ESTADO é selecionado mas não utilizado para bloquear. L220–222: sem USUARIO_ID, fallback em `MIEMBROS_COMERCIAL`/SYS_USUARIO **com ESTADO='ACTIVO'**. | **Comportamento atual documentado**; não assumir que funcionário inativo vira gerente ou é ignorado. Para mudar a regra e não agendar a inativos, **requer decisão do responsável**. Recomenda-se impedir novos acompanhamentos para contas inativas e definir explicitamente destinatário alternativo, mas isto NÃO é paridade exata do PHP. Não implementar mudança silenciosa. |
| **P-J2 — AGENDA_ID** | O driver histórico **está disponível:** `terport/classes/mssql.edu.php:13–55`. L42–45: para INSERT com `SELECT SCOPE_IDENTITY()`, usa `sqlsrv_next_result` + `sqlsrv_get_field` e devolve `id_return` (L54). R10 `index.php:229–237` grava esse retorno na coluna `AGENDA_COMERCIAL_NOTIFICACIONES.AGENDA_ID`. DDL histórico `SCRIPTS-BBDD/estructura-tablas-comercial.sql:1–14` declara `AGENDA_COMERCIAL.ID INT IDENTITY`. | **Esclarecido por inspeção estática:** o PHP foi implementado para devolver o ID identity, não um contador genérico. Usar `OUTPUT INSERTED.ID` ou equivalente seguro no Node dentro da mesma transação e conexão; FK física e integridade de registros **permanecem pendentes da homologação**. Claude deve corrigir comentário “driver legado no disponible”, que se referia indevidamente a `classes/sqlsrv.edu.php` em vez de `classes/mssql.edu.php`. |
| **Exceção `sp_getapplock`** | É procedimento de sistema nativo SQL Server para lock de aplicação. Referência Microsoft: https://learn.microsoft.com/es-es/SQL/relational-databases/system-stored-procedures/sp-getapplock-transact-sql?view=sql-server-2016. Pode usar `@LockOwner='Transaction'` ou `'Session'`; não cria tabela/coluna/DDL. | **Proposta de exceção técnica estritamente nominada**, sujeita a revisão e homologação do ambiente/permissão: permitir somente `sys.sp_getapplock` (e liberação `sys.sp_releaseapplock` quando necessária) no serviço específico do job, sem desbloquear EXEC SQL arbitrário. Para lock de sessão, garantir mesma conexão física do começo ao fim e liberar em `finally`; para lock de transação, mesma transação ativa. Falha na obtenção → não executar job; registrar erro/código de retorno. Não habilitar sem auditoria. |

### Condições adicionais de integridade

1. O job PHP usa **`TCA.ID NOT IN (SELECT TARIFA_ARTICULO FROM AGENDA_COMERCIAL_NOTIFICACIONES)`** e insere agendamento/notificação em duas instruções. O objetivo Node é preservar a regra de negócio, **não reproduzir a possibilidade de registros parcialmente persistidos ou duplicados**.
2. O job R10 pode criar várias agendas/notificações por tarifa se existirem vários gerentes ativos; **não reduzir a uma agenda por tarifa sem decisão**. Idempotência deve impedir **segunda execução** para tarifa já notificada, mas preservar o resultado do primeiro processamento legítimo.
3. O `sp_getapplock` não protege o PHP legado porque o PHP não usa essa trava. **Impedir sobreposição PHP/Node pelo plano de corte**. Não afirmar que a trava elimina a disputa entre as duas aplicações.
4. Não alterar DDL nem inventar novas tabelas/colunas. O inventário atual é estático e pode não refletir produção. A homologação em cópia fiel autorizada continua necessária.
5. **Decisões ainda abertas:** conta inativa (regra de negócio), valor instalado de cache/periodicidade autônoma, execução/permissão efetiva de app lock, integridade real de `AGENDA_ID` no banco. As evidências de código P-J2 e valor de configuração histórica P-J3, porém, **já existem e não devem ser solicitadas novamente como ausentes**.
