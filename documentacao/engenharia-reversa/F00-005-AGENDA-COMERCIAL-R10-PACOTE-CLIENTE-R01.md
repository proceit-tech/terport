# TERPORT · F00-005 — Agenda Comercial V2 R10 · Pacote de referência informado como último enviado ao cliente (R01)

**Data de registro:** 2026-12-01. **Origem:** arquivo anexado nesta conversa pelo responsável PROCEIT: `TERPORT_AGENDA_COMERCIAL_V2_R10_MENU_CORRIGIDO_PHP52(1).zip`.  
**Situação da versão (atualizada 01/12/2026):** **R10 identificada pelo responsável como última versão enviada ao cliente e que funcionou para eles.** Captura de remessa via WhatsApp apresentada; não há validação independente dos arquivos instalados, das 24 operações em execução ou do ambiente de produção. Ver seção 0.
**Tratamento de segurança:** este repositório permanece público; **não adicionar o ZIP, PHP real, scripts de ativação, arquivos de configuração, credenciais, dados do cliente ou históricos operacionais**. Publicar somente inventário e análise de diferenças.

## 0. Complemento de evidência — envio e funcionamento relatado (01/12/2026)

**Nova evidência apresentada pelo responsável:** captura de conversa do WhatsApp enviada nesta conversa. A imagem apresenta o envio de um **ZIP da Agenda Comercial V2 R10 Menu Corrigido**, indicado como **49 KB**, e mensagens subsequentes:

- `tools\\ACTIVAR_MENU_V2.cmd solamente este archivo fue ajustado`
- `C:\\xampp\\htdocs\\terportv2\\`

**Declaração explícita do responsável:** “esta é a versão que mandei para o cliente que para eles funcionou”.

**Conclusão atualizada, sem extrapolação:**
1. A R10 passa de “última versão enviada segundo o responsável” para **“último pacote cuja remessa ao cliente é sustentada pela captura apresentada, e que o responsável informa ter funcionado para eles”**. A imagem mostra uma remessa pelo WhatsApp e o nome de arquivo truncado; a correspondência com o ZIP completo anexado foi **identificada pelo responsável**, não provada por hash do anexo do WhatsApp.
2. A mensagem indica que **somente `tools/ACTIVAR_MENU_V2.cmd` teria sido ajustado em relação a uma versão de referência não especificada na conversa**. Isso **não invalida** a comparação binária R10 × ZIP geral: nela há **14 arquivos diferentes** e 5 iguais. Não sabemos qual era exatamente a versão imediatamente anterior à remessa WhatsApp.
3. O caminho `C:\\xampp\\htdocs\\terportv2\\` aparece na conversa como **diretório informado para a atualização**; não constitui comprovação de que os 19 arquivos tenham sido implantados ali ou de que esse seja o diretório atualmente ativo.
4. **Funcionamento:** há **relato positivo do responsável sobre o resultado obtido pelo cliente**; não houve teste independente por ChatGPT, coleta de log, comparação de hash no servidor, comprovação de qual PHP/SQLSRV foi utilizado nem homologação abrangente de todas as 24 ações.
5. O arquivo R10 nesta conversa tem **50.146 bytes (49 KB arredondados)**, coerente com o tamanho exibido na captura; sua identidade local é assegurada pelo SHA-256 registrado abaixo. Tamanho e nome truncado não equivalem a comparação criptográfica do anexo de WhatsApp.
6. **Sem Gmail:** o registro usa apenas a captura fornecida e a declaração do responsável. A imagem não será subida ao repositório público por precaução com informações de conversa.

**Baseline da Entrega E01:** **R10 validada em uso pelo cliente segundo o responsável**, diferentemente de mera versão candidata; mesmo assim, para integrar no React é obrigatório identificar quais arquivos estão efetivamente instalados e conciliar o `index.php` do host, porque o ZIP geral contém versão diferente do roteador.

## 1. Identidade e integridade da fonte

| Campo | Valor apurado |
|---|---|
| Nome do upload | TERPORT_AGENDA_COMERCIAL_V2_R10_MENU_CORRIGIDO_PHP52(1).zip |
| SHA-256 do ZIP (completo) | `d2c33ff63e600fde8072a4701df68ab186fa1f5e701ed6563b35ab60637481ad` |
| Arquivos incluídos | **19** (sem diretórios independentes) |
| Tipo de pacote | **Atualização focal da Agenda Comercial V2**, não distribuição integral do TERPORT |
| Código-alvo declarado | **PHP 5.2.9** (comentários internos; compatibilidade de execução ainda não ensaiada) |
| Identidade anterior para comparação | ZIP `terport.zip` / `terport(1).zip` hash SHA256 `3e89b3e3d92549ff38990cc8296075ad3eb7788553fb5641246fc2eb6fd506a6` |
| Arquivos comuns entre R10 e ZIP geral | 19/19 |
| Idênticos (SHA por membro) | **5** |
| Diferentes (SHA por membro) | **14** |
| Inspeção realizada | Comparação binária por caminho, tamanho, linhas, nomes de funções e leitura estática dirigida de rotas/autorização/API |
| Testes de execução/DB/servidor | **Não executados** |

**Não concluir cronologia** a partir de diferenças binárias: o ZIP geral pode conter componentes de outros momentos; a ordem “R10 última enviada” foi comunicada pelo responsável, não inferida de hashes.

## 2. Manifesto do pacote R10 — comparação exata com ZIP geral

| Arquivo relativo dentro do R10 | Linhas | SHA-256 do membro (prefixo 16) | vs ZIP geral |
|---|---:|---|---|
| `assets/css/comercial_v2.css` | 52 | `dabc0a59880704bb` | Idêntico |
| `assets/js/comercial_v2/agenda.js` | 54 | `e9eb02c8ba2bc440` | Idêntico |
| `assets/js/comercial_v2/detalle.js` | 226 | `f984f87dfaf50af4` | Idêntico |
| `comercial_v2/agenda_escritura.php` | 220 | `f522086adfb8ee07` | Diferente |
| `comercial_v2/agenda_servicio.php` | 132 | `41d5f28037f62eef` | Diferente |
| `comercial_v2/api.php` | 76 | `0441ad9b827d68dd` | Diferente |
| `comercial_v2/catalogos_servicio.php` | 61 | `d8f1e096f455f1e7` | Diferente |
| `comercial_v2/cierre_servicio.php` | 107 | `bd298125b93ef3e5` | Diferente |
| `comercial_v2/conexion.php` | 52 | `c1ca2e1e8118fc3e` | Diferente |
| `comercial_v2/cotizaciones_servicio.php` | 229 | `2e63e48aa85d7660` | Diferente |
| `comercial_v2/reporte.php` | 63 | `1f30ac2acfc92b41` | Diferente |
| `comercial_v2/seguridad.php` | 96 | `df26d5fdc118afe8` | Diferente |
| `index.php` | 439 | `c0ae8ee8e4ebaab2` | Diferente |
| `templates/agenda_comercial_detalle_v2.edu.php` | 147 | `aeae6f6063dfbc9e` | Diferente |
| `templates/agenda_comercial_v2.edu.php` | 98 | `91625a1005383a9b` | Diferente |
| `tools/ACTIVAR_MENU_V2.cmd` | 12 | `829690307b6cd2ac` | Idêntico |
| `tools/DESACTIVAR_MENU_V2.cmd` | 11 | `c56a2fbda05de65` | Idêntico |
| `tools/activar_menu_comercial_v2.php` | 90 | `756119d4c24977f4` | Diferente |
| `tools/desactivar_menu_comercial_v2.php` | 20 | `54f96732d1c58797` | Diferente |

**Integridade:** os hashes dos membros são prefixos, adequados para inventário; o hash SHA-256 completo do ZIP identifica inequivocamente o pacote recebido. O ZIP original continua como anexo restrito da conversa; não é distribuído pelo repositório público.

## 3. Diferenças relevantes para qualquer integração

### 3.1 Rotas e menu
- `index.php` R10 contém **439 linhas**, contra **714 linhas** do `index.php` presente no ZIP geral. É um **arquivo completo alternativo**, não apenas uma alteração de duas linhas. **Não substituir cegamente** o roteador do servidor do cliente: precisa haver diff contextual contra o `index.php` efetivamente instalado e preservação dos outros menus/rotas.
- O R10 traz fluxo isolado para as páginas `adm/comercial/agenda_comercial_v2` (somente GET) e `adm/comercial/agenda_comercial_detalle_v2` (somente POST); exige sessão e `roles` na matriz de módulos, depois inclui o template correspondente. Esses caminhos coexistem com o roteador legado.
- `tools/activar_menu_comercial_v2.php` mudou (90 linhas R10 versus 64 no ZIP geral). Trabalha **em CLI** com `configs/modules.edu.php` (arquivo de dependência **não incluído no R10**). Primeiro procura permissões da Agenda anterior nos módulos `comercial` e `sistema`; se não encontra, tenta o papel do módulo Comercial. Se o menu V2 já existir com parâmetros diferentes, interrompe sem sobrescrever. Salva backup da matriz antes de alterar, depois verifica escrita.
- `tools/desactivar_menu_comercial_v2.php` remove entradas V2 da matriz serializada, preserva os arquivos de aplicação, e cria cópia antes da alteração. **Nenhum script de ativação ou rollback foi executado nesta auditoria.**

### 3.2 Segurança e compatibilidade PHP 5.2.9
- `comercial_v2/seguridad.php` passou de 77 a 96 linhas e explicita compatibilidade PHP 5.2 (sem `session_status`/ `read_and_close`); implementa comparação de hash sem `hash_equals` e conferência de sessão herdada do sistema.
- O pacote prevê **validação de CSRF nas oito ações de escrita** e autenticação/roles na API. A chave do token deriva de configuração sensível da aplicação legado; **não copiar segredos para documentação nem reutilizar esse esquema como decisão final do login React**.
- O PHP novo mantém autenticação herdada: **NÃO traz servidor de login independente para React**. A versão HTML React continua usando mock login; integração de identidades é trabalho distinto.
- `conexion.php` trabalha com constantes de configuração do TERPORT e extensão `sqlsrv` (driver cuja instalação/compatibilidade no servidor real não foi comprovada). O pacote não inclui `classes/startup.edu.php`, `configs/modules.edu.php`, driver nem dependências do PHP original.

### 3.3 API e negócio
- `comercial_v2/api.php` R10 define **16 ações de leitura e 8 de escrita**, total **24**; mantém o contrato funcional identificado nas fichas anteriores.
- Os módulos de consulta/gravação de agenda, contatos, cotações, aprovações, relatórios e SQL possuem mudanças em 14 arquivos. **Mesmo com nomes de ações inalterados, não presumir equivalência de payloads, SQL ou regras** até uma leitura comparativa de cada função com a base instalada.
- O R10 contém dois templates, dois JS e um CSS da Agenda; os três assets CSS/JS comparados são **idênticos** aos do ZIP geral; as duas páginas HTML/PHP possuem diferenças binárias.
- `reporte.php` depende de outros componentes do TERPORT. Não inferir que o ZIP sozinho é instalável nem que atualiza todo o sistema tarifário.

## 4. Classificação formal de versão

| Afirmação | Estado documental |
|---|---|
| É um pacote nomeado R10/Menu Corrigido/PHP52 | **COMPROVADO pelo nome e conteúdo do arquivo** |
| O ZIP enviado agora está íntegro e tem 19 arquivos | **COMPROVADO pela leitura e SHA-256** |
| Difere de 14 componentes da cópia integral previamente analisada | **COMPROVADO por comparação binária** |
| É a **última versão enviada ao cliente** | **DECLARADO PELO RESPONSÁVEL E SUSTENTADO POR CAPTURA DE ENVIO VIA WHATSAPP**; identidade completa do anexo comprovada localmente, não por hash da conversa |
| O cliente recebeu/instalou exatamente esse ZIP | **ENVIO APRESENTADO EM CAPTURA E FUNCIONAMENTO RELATADO; arquivos efetivamente instalados NÃO VERIFICADOS INDEPENDENTEMENTE** |
| O PHP da Agenda R10 está operacional no servidor hoje | **FUNCIONAMENTO PARA O CLIENTE RELATADO PELO RESPONSÁVEL**; status *atual* do servidor NÃO VERIFICADO DIRETAMENTE |
| O R10 pode ser exposto via React sem adaptações | **NÃO VERIFICADO** |
| O servidor cliente usa PHP 5.2.9 e SQLSRV compatível | **NÃO VERIFICADO** |

## 5. Fonte de verdade para a Entrega E01

**A partir deste registro, a documentação de integração Login + Agenda deve partir da R10 informada como última enviada ao cliente**, e não assumir que o ZIP generalista anterior representa a versão final da Agenda. Os documentos LEG-MEN-001 e F00 anteriores permanecem como **histórico válido das fontes que efetivamente examinaram**; precisam de **revisão de divergências** com o R10 antes de qualquer ordem de implementação.

Para a E01, ainda se requer:
1. Inventário **somente de leitura** da instalação efetiva no servidor do cliente, confirmando hashes `index.php`, `comercial_v2/*.php`, templates e config de menus **sem imprimir credenciais**.
2. Confirmar execução suportada de PHP/SQLSRV, caminho de montagem, VPN e endpoint DB1; **não executar DB/instalador nesta etapa**.
3. Auditar contrato R10 (inputs, outputs, erros, sessões/roles, CSRF e 24 ações), confrontando o layout React de dados mock e o novo login real.
4. Preparar escopo técnico de **E01 Login + Agenda** para aprovação, com rollback e homologação, mantendo os demais 50 RF e auditorias F00.
5. Resolver histórico do repositório `terportV2` antes de entregar acesso Git ao cliente; documento interno permanece no `terport`, sem publicar código com segredos.

**Status desta entrega documental:** identificado, hasheado e classificado; sem executar PHP, SQL, testes, ativação, implantação, mudança no `terportV2`, uso do Claude ou merge. Sem consultar Gmail nem exigir confirmação externa de envio por e-mail.
