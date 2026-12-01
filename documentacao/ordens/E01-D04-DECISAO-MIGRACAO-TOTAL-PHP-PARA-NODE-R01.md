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
