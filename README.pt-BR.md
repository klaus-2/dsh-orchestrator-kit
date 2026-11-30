# dsh-orchestrator-kit

Painel de controle de roteamento de modelos para times de agentes de IA — atribua provider, modelo e esforço de raciocínio por papel de um pipeline dev-flow de 20 papéis, a partir de uma página de configurações.

> **Idioma:** [English](README.md) · Português (BR) · [简体中文](README.zh-CN.md)

[![npm version](https://img.shields.io/npm/v/dsh-orchestrator-kit?style=flat)](https://www.npmjs.com/package/dsh-orchestrator-kit)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat)](LICENSE)
[![node >= 22](https://img.shields.io/badge/node-%3E%3D22-brightgreen.svg?style=flat)](#instalacao-dsh)
[![CI](https://img.shields.io/github/actions/workflow/status/klaus-2/dsh-orchestrator-kit/ci.yml?style=flat)](https://github.com/klaus-2/dsh-orchestrator-kit/actions/workflows/ci.yml)
[![Plugin DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-plugin-orange.svg?style=flat)](#instalacao-dsh)

![Demonstração do dsh-orchestrator-kit](assets/demo.gif)

> Vídeo em Full HD: [assets/demo.mp4](assets/demo.mp4) · Diagrama animado do fluxo Craft: [docs/showcase.svg](docs/showcase.svg)

## Por que usar

- **Configuração em zero passos** — a ativação instala os 20 cards de papel e a skill dev-flow automaticamente (sem sobrescrever), e a página de configurações traz as duas únicas escolhas pontuais: o preset default e o padrão do Agent Teams para novas sessões.
- **Roteamento por papel** — cada papel do pipeline dev-flow Craft (descoberta, planejamento, execução, verificação) pode rodar em seu próprio provider, modelo e esforço de raciocínio.
- **Despacho resiliente a quota** — configure uma rota de fallback por papel; quando o modelo fixado esgota quota, sofre rate limits ou fica indisponível, o Lead repete o papel uma vez no fallback — ou no default da sessão quando nada está configurado — em vez de perder o despacho.
- **Ajuste de custo e qualidade** — gaste capacidade de raciocínio profundo só onde compensa (arquitetura, revisão de plano) e deixe papéis de busca rodarem em rotas mais baratas.
- **Configuração validada fail-closed** — um salvamento que citar papel, modelo ou esforço desconhecido é rejeitado com 409; catálogo indisponível devolve 503. Nenhuma rota morta é escrita.
- **Sem lock-in de provider** — o painel não embute providers; os selects são alimentados pelo catálogo do próprio harness em execução.

## Como funciona

```mermaid
graph TD
    A["Agente líder"] -->|abre| B["Configurações → Orchestrator"]
    B -->|GET roles, catalog, efforts| C["Rotas HTTP"]
    B -->|POST route| C
    C -->|validação fail-closed| D["Escrita atômica com file lock"]
    D -->|reescreve o frontmatter| E["Cards de papel em ~/.agents/agents"]
    A -->|dispatch subagent_role| E
    E -->|próximo turno| F["Subagente roda no provider, modelo e esforço roteados"]
```

A página **Configurações → Orchestrator** mostra os 20 papéis do pipeline agrupados nas três fases Craft. Cada card de papel guarda a rota escolhida no seu frontmatter; o próximo dispatch de `subagent_role` (próximo turno) a assume.

## Instalação (DSH)

Requisitos: **Node.js >= 22** e uma **instância DSH com Agent Teams** ativado. Despachar papéis Craft por uma ferramenta `subagent_role` exige também o plugin que a fornece (por exemplo o pacote de marketplace de plugins de Agent Teams); sem ela, o pipeline degrada automaticamente para despacho por subagent simples carregando o corpo do card de cada papel — nenhum gate é pulado em silêncio.

1. Clone ou baixe este repositório (publicado no npm como `dsh-orchestrator-kit` v0.1.0 — sem instalação global).
2. No DSH, abra **Plugins → Add plugin** e aponte para a pasta baixada, **ou** instale com `install_bundle`.
3. Pronto. Na ativação, o plugin instala a persona Orchestrator com o preset, copia os 20 cards de papel para `~/.agents/agents/` (ou `$DSH_AGENTS_HOME/agents/`) e a skill dev-flow com seus playbooks para `~/.agents/skills/dev-flow/` — sempre sem sobrescrever, então suas edições e arquivos pré-existentes nunca são substituídos.

Duas escolhas pontuais continuam suas, e a página de configurações lembra as duas:

- **Tornar o Orchestrator o default de novos chats** — no menu de modelos de qualquer chat (ou nas configurações de Agent presets), escolha **Orchestrator** e pressione **Set as new task default**. O plugin nunca muda essa escolha por você.
- **Modo Team para novas sessões** — a página de configurações traz um checkbox que inicia toda nova sessão em modo Agent Teams (desligado por padrão, igual ao harness). O toggle **Use Agent Teams** do menu de modelos continua valendo por sessão, e sessões existentes mantêm o modo salvo.

### Atualizações

O painel mantém o plugin atualizado. Cerca de 15 segundos após cada inicialização, ele verifica as releases do GitHub em busca de uma versão mais nova — uma verificação somente leitura, sem credenciais — e mostra o resultado em uma linha de atualizações na página de configurações. Nada é instalado automaticamente: a atualização passa pelo gerenciador de plugins do harness apenas quando você pressiona o botão de atualizar da linha, e a linha avisa quando o harness precisa ser reiniciado para terminar. Depois que uma versão é instalada, um diálogo de novidades mostra as notas de release no idioma do painel, uma vez por versão. Cópias que não foram instaladas pelo npm (pastas renomeadas ou vinculadas) aceitam apenas atualização manual: a linha informa a nova versão, mas a atualização é feita por Configurações → Plugins.

## Limites de subagents

O pipeline dev-flow aninha subagents (Lead → run-conductor → especialista → scout) e abre até quatro lanes de escrita, cada uma com scouts em paralelo. Duas configurações do plugin `@deepseek-ai/dsh-subagent` do DeepSeek Harness limitam isso, em **Configurações → Plugins**:

| Configuração | Padrão do Harness | Recomendado para o orchestrator |
| --- | --- | --- |
| Profundidade máxima de recursão (`maxDepth`) | 25 | 8 ou mais |
| Limite de paralelismo de subagents (`maxActiveSubagents`) | 8 | 16 ou mais |

O cartão **Limites de subagents** no painel do Orchestrator mostra os valores atuais. Quando algum está abaixo do recomendado, **Aplicar limites recomendados** aumenta só os campos baixos depois de uma confirmação e nunca diminui um valor; **Restaurar padrões do Harness** remove as sobrescritas. Os dois gravam na mesma camada de patch do usuário que a página de Configurações edita, então o cartão e a página ficam sincronizados. Os limites são globais: valem para todo plugin que cria subagents.

## Bundle do pipeline Craft

`craft/` entrega o pipeline como arquivos simples e portáteis, instalados automaticamente na ativação do plugin:

- `craft/agents/*` → instalados em `~/.agents/agents/` (ou `$DSH_AGENTS_HOME/agents/` quando a variável estiver definida) — os 20 cards de papel.
- `craft/skills/dev-flow` → instalado em `~/.agents/skills/dev-flow` — a skill dev-flow com seus playbooks.

A instalação é skip-existing: arquivos que você já tem (ou editou) ficam intocados, e o diagnóstico de cards instalados do painel reporta qualquer papel ainda ausente ou divergente do bundle. Para gerenciar o bundle manualmente — ou rodar de novo após apagar arquivos — use `node scripts/install-craft.js [--dry-run]`, que aplica a mesma regra de nunca sobrescrever. Defina `autoInstallCraft: false` na linha de config do plugin para desativar a instalação automática. Papéis não configurados usam `model: inherit` — seguem o roteamento do chat. Sobrescreva apenas os papéis que você realmente quer fixar em um modelo.
A skill dev-flow também é espelhada em `skills/dev-flow/` para o ecossistema Agent Skills: `npx skills add klaus-2/dsh-orchestrator-kit` a instala no Claude Code, Cursor, Codex e outros agentes compatíveis.

## Configurar por papel

| Controle | Comportamento |
| --- | --- |
| **Disabled** | Remove o papel do despacho: a ferramenta de papéis o tira do catálogo e recusa uma chamada direta. Não altera a rota. |
| **Provider** | Seleção do catálogo do harness. |
| **Model** | Seleção do catálogo do harness. |
| **Reasoning effort** | Opções carregam de forma lazy por combinação provider + modelo. |
| **Temperatura** | Temperatura de amostragem de 0 a 2; vazio mantém o padrão do provedor. |
| **Rota de fallback** | Rota de retry única quando o modelo do papel esgota quota, sofre rate limits ou fica indisponível; vazio repete no default da sessão. |
| **Save** | Valida fail-closed e escreve atomicamente. |
| **Reset — Padrão do chat (herdar)** | Devolve o papel para `model: inherit`. |

A temperatura é um ajuste de amostragem, não uma chave de rota: ela vale nas requisições do próprio papel, tanto quando o papel está fixado em uma rota quanto quando ainda herda o padrão do chat, e sobrevive a uma mudança ou a um reset de rota. Ela é aplicada quando o harness monta a requisição do subagente do papel, então entra em vigor no próximo despacho desse papel.

O painel organiza os papéis em uma grade responsiva de cartões. Um filtro segmentado no topo alterna entre All roles, as três fases Craft e Other (as setas do teclado navegam entre as abas), e cada aba mostra sua distribuição roteado / herdado / desativado ao lado da contagem da aba. Uma linha de controles de visualização abaixo da legenda adiciona uma caixa de busca (corresponde a nomes ou descrições de papéis), um filtro de status (Todos os status, Roteado, Herdado do chat, Desativado), um select de ordenação (por nome, roteados primeiro, herdados primeiro — aplicada dentro de cada seção) e um select de densidade (cartões ou lista compacta de linhas) — tudo compõe com as abas de fase. Uma legenda recolhível explica o que cada controle faz, cada cartão traz um selo de status (Routed, Inherits chat ou Disabled) e o cabeçalho resume as contagens salvas. Papéis que herdam mostram a rota padrão do chat no cartão quando o catálogo do harness expõe um padrão do chat, e os cartões no modo padrão reservam seu espaço de layout (`content-visibility`) para a rolagem continuar suave.

O painel segue o idioma do harness por padrão: English, Português (BR) e 简体中文 têm tradução completa, e outros idiomas do host usam o inglês como fallback para os textos do painel. Um select no cabeçalho alterna o painel entre Automático (idioma do host), English, Português (BR) e 简体中文 — muda apenas o painel, nunca o idioma do harness. A escolha é lembrada para a sessão do navegador via `localStorage` em modo best-effort; no Desktop a porta da origem local pode mudar entre reinícios do aplicativo, então a sobrescrita pode não sobreviver a um reinício do app. Se o armazenamento estiver indisponível, o painel segue silenciosamente o idioma do host. Aba escolhida, estado da legenda e densidade persistem para a sessão do navegador pelo mesmo `localStorage` best-effort; busca e ordenação são transientes.

Salvar configurações idênticas às que já estão no card é um no-op: o painel responde "Already up to date" e nada é escrito. Cards com frontmatter inválido são listados em um banner de aviso e não podem ser editados aqui até o frontmatter ser corrigido.

Toda edição é protegida contra perda de trabalho. Alterar um card o marca como não salvo — o card ganha uma borda âmbar e o nome do papel ganha o sufixo “ (não salvo)” — e sair da página com edições não salvas dispara a confirmação de saída do navegador. Ctrl+S / Cmd+S salva o card em foco (no-op quando nada está em foco). Rascunhos não salvos sobrevivem à troca de abas e à reabertura da seção de configurações: eles são mantidos enquanto o estado do card no servidor ainda corresponde ao estado em que o rascunho se baseou, e uma mudança externa no disco descarta o rascunho obsoleto. O botão Refresh comum reseta os rascunhos; a ação de conflito abaixo é o caminho que preserva rascunhos. Cada salvamento oferece Desfazer: um nível por card, apenas para a sessão do navegador, nunca persistido — ele restaura as configurações anteriores àquele salvamento. Quando um salvamento ou desfazer falha com `409` porque o card mudou por baixo, a mensagem oferece “Recarregar estado salvo, manter edições”, que relê o estado salvo e reaplica o rascunho sem jamais reenviar o `mtimeMs` obsoleto; um `409` em um salvamento que definiu um esforço de raciocínio também aponta para o select de Esforço de raciocínio. Uma região aria-live polite anuncia o resultado do último salvamento ou desfazer, e um card salvo mantém uma borda verde até a próxima alteração.

O painel fala com oito rotas: `GET /api/dsh-orchestrator-kit.roles`, `GET /api/dsh-orchestrator-kit.catalog`, `GET /api/dsh-orchestrator-kit.efforts`, `GET /api/dsh-orchestrator-kit.events`, `GET /api/dsh-orchestrator-kit.settings`, `GET /api/dsh-orchestrator-kit.diagnostics`, `GET /api/dsh-orchestrator-kit.update` e `POST /api/dsh-orchestrator-kit.route`. Respostas bem-sucedidas trazem um cabeçalho `Server-Timing` (apenas durações) quando uma métrica de tempo foi medida — leituras de roles, leituras de catalog, validação de rota e escritas; um salvamento sem alteração que não executou validação de rota não traz nenhum. A legenda mostra os tempos do último carregamento.

Cada salvamento é protegido de ponta a ponta:

- **Validação fail-closed** — papel, modelo, esforço ou fallback desconhecido retorna `409`; catálogo indisponível retorna `503`. Nada é escrito às cegas.
- **Escritas atômicas** — um file lock serializa os escritores, uma guarda TOCTOU com revalidação pós-escrita confirma o card, e o `mtimeMs` esperado é conferido para que um editor concorrente nunca seja sobrescrito em silêncio.
- **Escritor único** — o painel é o único escritor dessas rotas, e uma rota salva vale a partir do próximo turno.
- **Gate estrito de escrita do frontmatter** — anchors, aliases e tags YAML customizadas são recusados, e o frontmatter é limitado a 65536 bytes com um limite de aninhamento. Cards com anchors, tags ou aninhamento profundo continuam listados, mas somente leitura (toda escrita retorna `400`) até serem limpos; cards com aliases ou acima do limite de bytes falham até no parse tolerante da listagem e aparecem apenas no banner de aviso de cards inválidos, não na grade.
- **Limites de requisição** — corpos de salvamento de rota são limitados a 65536 bytes (`413` acima disso, antes de qualquer leitura de disco) e apenas campos conhecidos são aceitos (campos desconhecidos retornam `400`).
- **Orientação no lock ocupado** — quando outro escritor segura o lock do card, o salvamento retorna `503` com o nome do lock e orientação de nova tentativa; arquivos de lock nunca são removidos automaticamente.
- **Ocultação de segredos** — formas conhecidas de segredos e caminhos do diretório pessoal do usuário em corpos de erro e logs são substituídos pelos marcadores `[redacted]` e `[home]`, mantendo códigos de erro e contexto intactos.
- **Modo somente leitura** — defina `DSH_ORCHESTRATOR_READONLY=1` (ou `true`) e o servidor responde a cada salvamento com `403` antes de ler o corpo ou tocar no disco; o painel espelha o flag vindo do bootstrap de roles e desativa todos os controles de escrita, exibindo um aviso de somente leitura. A exportação continua disponível — ela apenas lê.

## Aplicar em lote, perfis, histórico e diagnóstico

- **Aplicar em lote por fase** — em uma aba de fase (nunca na aba "All roles"), o cabeçalho de cada seção traz um botão **Aplicar à fase**. Ele copia a rota/esforço em rascunho do card de origem (o primeiro card com rascunho sujo) para todos os outros cards da seção, enviando um salvamento por card com seu próprio `mtimeMs` esperado. Os resultados são por card: um conflito `409` mantém o loop e reporta naquele card, uma falha que não seja 409 (por exemplo, o lock ocupado `503`) interrompe a execução e reporta o que foi aplicado, e o botão Cancelar para depois do card em andamento. Aplicar em lote nunca é atômico — é uma sequência de salvamentos validados comuns.
- **Perfis de roteamento** — **Exportar perfil** grava as rotas salvas de todos os papéis em um JSON versionado (`version: 1`, `generator`, `roles` chaveado por id de papel; nenhum `mtimeMs` em lugar algum). **Importar perfil** valida todas as entradas primeiro — versão não suportada, rotas escritas pela metade ou ids malformados rejeitam o arquivo inteiro e nada é gravado; ids desconhecidos nesta máquina são ignorados com contagem. Depois que a validação passa, o painel recarrega a lista de cards (mtimes novos) e aplica cada entrada como um salvamento comum; entradas com falha são reportadas e nada é sobrescrito em silêncio.
- **Alterações recentes** — cada salvamento bem-sucedido acrescenta um registro a um arquivo JSONL append-only ao lado dos cards (`.orchestrator-audit.jsonl`): hora, id do papel, rota anterior/seguinte, origem. Ele não guarda segredos nem caminhos absolutos, e é best-effort — uma falha ao gravar a auditoria nunca faz o salvamento falhar ou ser revertido. A seção **Alterações recentes** do painel (dentro da legenda) mostra os últimos 50 registros e é carregada sob demanda, nunca em cache.
- **Diagnóstico dos cartões instalados** — uma seção somente leitura (dentro da legenda) reporta papéis ausentes no conjunto instalado em relação às origens em `craft/`, cards com frontmatter inválido, rotas (fixadas ou de fallback) que citam um modelo ausente do catálogo ao vivo e cards cujo corpo difere da origem em craft/ (o frontmatter diverge legitimamente; os corpos são comparados). Calculado sob demanda, nunca em cache; degrada graciosamente quando `craft/` está ausente.

## Instalar o bundle Craft com o script

Em vez de copiar `craft/` à mão:

```
node scripts/install-craft.js [--dry-run]
```

O script copia os 20 cards de papel para a raiz de agentes (`$DSH_AGENTS_HOME/agents/` quando a variável estiver definida, caso contrário `~/.agents/agents/`) e a árvore da skill dev-flow para `<raiz de agentes>/skills/dev-flow/`. Ele **sempre ignora arquivos existentes** — sem modo de sobrescrita, sem backups —, então um card editado pelo usuário nunca é sobrescrito; apague o arquivo para reinstalá-lo. Um lock de escrita retido produz a orientação documentada de nova tentativa/operação e o script sai com código 1. `--dry-run` reporta o que seria copiado sem escrever nada.

## Os 20 papéis

**Discovery & Advisory**

| Papel | Função |
| --- | --- |
| `repo-scout` | Busca local no codebase: localizar código, padrões e fatos. |
| `docs-scout` | Pesquisa de documentação externa e exemplos OSS. |
| `media-analyst` | Ler PDFs, imagens e screenshots. |
| `arch-advisor` | Decisões de arquitetura e revisão profunda. |

**Planning & Execution**

| Papel | Função |
| --- | --- |
| `scope-analyst` | Análise de lacunas e ambiguidades antes do plano. |
| `planner` | Escrever planos em `.devflow/plans/*.md`. |
| `plan-auditor` | Auditar planos quanto a clareza e verificabilidade (gate `OKAY`/`REJECT`). |
| `run-conductor` | Orquestração de plano em um salto e congelamento de contrato. |
| `implementer` | Escritas de código e configuração com escopo. |
| `debugger` | Reprodução de causa raiz e correções cirúrgicas. |

**Verification, QA & Docs**

| Papel | Função |
| --- | --- |
| `diff-reviewer` | Revisão final de prontidão para merge. |
| `test-auditor` | Suficiência de testes e classificação de lacunas. |
| `test-writer` | Testes que reproduzem falhas e checagens anti-flake. |
| `browser-qa` | QA ao vivo de navegador e UI. |
| `error-auditor` | Auditoria de falhas silenciosas e caminhos de erro. |
| `security-auditor` | Revisão de segurança do modelo de confiança. |
| `perf-auditor` | Revisão de latência, N+1 e vazamentos de memória/processo. |
| `debt-auditor` | Auditoria de manutenibilidade e caminhos mortos. |
| `docs-sync` | Reconciliação imediata de documentação. |
| `tech-writer` | Documentação durável: README, arquitetura e APIs. |

## Perguntas frequentes

**Por que recebo 409 ao salvar um modelo?**
O painel valida cada salvamento contra o catálogo do harness em execução. Um 409 significa que o papel, modelo ou esforço escolhido não existe lá — escolha uma entrada válida em vez de contornar a checagem.

**Por que recebo um erro 503 "busy" ao salvar?**
Outro escritor está com o lock do card. Tente novamente em instantes. Se o lock ficou órfão porque o processo dono falhou, um operador deve remover o arquivo `<card>.md.lock` ao lado do card — o plugin nunca remove locks automaticamente.

**O que significa "Already up to date"?**
O salvamento foi um no-op: as configurações são idênticas às do card, então nada foi escrito e nenhum lock foi adquirido. A validação ainda roda antes — um card alterado no disco continua retornando `409`. O catálogo só é consultado quando o salvamento define uma rota explícita: um salvamento idêntico de rota continua retornando `503` quando o catálogo está indisponível, enquanto salvamentos idênticos apenas de disabled ou de esforço de raciocínio (e resets para inherit) nunca consultam o catálogo.

**Onde ficam os cards de papel?**
Em `$DSH_AGENTS_HOME/agents/` quando a variável estiver definida, caso contrário em `~/.agents/agents/`. O painel é o único escritor do frontmatter de rotas.

**Como resetar um papel?**
Use o controle de reset do papel ("Padrão do chat (herdar)"); ele define `model: inherit` e o papel volta a seguir o roteamento do chat.

**Como funciona o Desfazer?**
Cada salvamento bem-sucedido oferece um botão Desfazer naquele card. O Desfazer restaura as configurações de imediatamente antes daquele salvamento — um nível por card, apenas para a sessão do navegador, nunca persistido, e não encadeia (desfazer não cria novo snapshot, então não há nada para refazer). A requisição de desfazer carrega as configurações pré-salvamento e o `mtimeMs` pós-salvamento registrado, então um card que mudou no disco nesse intervalo responde `409` com a mensagem de conflito.

**O que significam os números ao lado das abas?**
Cada aba mostra uma distribuição `roteado / herdado / desativado` dos seus papéis no estado salvo, independentemente de busca ou filtro ativos. Esses três números são mutuamente exclusivos e somam a contagem da aba; o resumo do cabeçalho conta papéis roteados e desativados separadamente, então esses valores podem se sobrepor.

**Funciona sem Agent Teams?**
Não. As rotas são aplicadas quando o DSH despacha membros por `subagent_role`, que exige Agent Teams.

**Como aplico uma rota a uma fase inteira?**
Troque para a aba dessa fase, defina no card de origem a rota/esforço desejado (ele fica não salvo) e pressione o botão **Aplicar à fase** no cabeçalho da seção. Todos os outros cards da seção recebem essa rota como seu próprio salvamento validado; o resumo conta papéis aplicados, conflitos e falhas, e o botão Cancelar para depois do card em andamento.

**Como levo meu roteamento para outra máquina?**
Use **Exportar perfil** para baixar um JSON versionado de todas as rotas salvas, e **Importar perfil** na outra máquina. A importação valida o arquivo inteiro antes de gravar qualquer coisa, ignora ids de papéis que não existem localmente e aplica cada entrada com um `mtimeMs` lido de novo — nunca confiando nos mtimes carregados pelo arquivo (não há nenhum).

**Onde fica o histórico de alterações?**
Em um arquivo JSONL append-only ao lado dos cards de papel: `$DSH_AGENTS_HOME/agents/.orchestrator-audit.jsonl` quando a variável estiver definida, caso contrário `~/.agents/agents/.orchestrator-audit.jsonl`. Uma linha por salvamento bem-sucedido; a seção Alterações recentes do painel mostra os últimos 50. O arquivo cresce por design — apare-o manualmente se não quiser o histórico.

**Preciso de chaves de provider?**
Não. O kit não embute providers — os selects listam o que o catálogo do harness já oferece, com as credenciais que o próprio harness guarda.

**Quais idiomas o painel suporta?**
English, Português (BR) e 简体中文 (en/pt-BR/zh). O painel segue o idioma do harness por padrão, e o select no cabeçalho troca o idioma do painel manualmente sem tocar no idioma do harness. Enquanto o plugin estiver ativo, Português (BR) também fica disponível como idioma do harness (removido ao desativar o plugin), e o português genérico (`pt`) resolve para o dicionário pt-BR. Nomes de papéis, conteúdo dos cards, nomes de provider/modelo/esforço e contagens são dados e permanecem como estão.

**Como adicionar ou corrigir uma tradução?**
Edite o objeto `panel` em `locale/<lang>.json` e replique a alteração de forma idêntica no `PANEL_DICTS` em `client.js`. A suíte de testes exige paridade — conjuntos de chaves idênticos entre os três arquivos de locale e dicionários registrados idênticos às seções `panel` do JSON —, então qualquer divergência quebra a suíte.

## Contributing

PRs pequenos, Conventional Commits e `node scripts/test.mjs` verde três vezes antes de enviar — veja [CONTRIBUTING.md](CONTRIBUTING.md).

A verificação também aplica um gate de cobertura nativo (70% de statements / 60% de functions) e um limite versionado de bytes para `client.js`; a documentação de referência fica em `docs/`. Veja [CONTRIBUTING.md](CONTRIBUTING.md) para os comandos e o glossário.

```bash
NODE_V8_COVERAGE=$(node -p "require('node:os').tmpdir()")/dsh-coverage node scripts/test.mjs
NODE_V8_COVERAGE=$(node -p "require('node:os').tmpdir()")/dsh-coverage-report node scripts/test.mjs --coverage-report --coverage-dir=$(node -p "require('node:os').tmpdir()")/dsh-coverage
```

Ambos os diretórios de cobertura devem ficar FORA do checkout: o verificador de higiene varre a árvore do repositório e as URLs absolutas de npm embutidas no JSON do V8 fariam a checagem falhar. Limpe o diretório de dados antes de uma nova medição: o V8 mantém arquivos JSON com nomes únicos, e reutilizar o diretório mistura intervalos antigos com a execução atual.

## Segurança

Sem superfície de execução remota: o kit serve rotas HTTP locais, escreve frontmatter de cards de papel, e seu único tráfego de saída é a verificação de atualização somente leitura contra GitHub e npm — sem credenciais; a instalação passa pelo gerenciador de plugins do harness. O histórico de alterações registra apenas ids de papéis e valores de rota — nunca segredos, caminhos absolutos ou conteúdo dos cards — e o modo somente leitura e o script de instalação estão documentados em [SECURITY.md](SECURITY.md). Reporte vulnerabilidades em privado conforme [SECURITY.md](SECURITY.md).

## Licença

[MIT](LICENSE). Mudanças são rastreadas em [CHANGELOG.md](CHANGELOG.md).
