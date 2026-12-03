# Mind — Arquitetura

Este documento descreve a arquitetura e as decisões de design do Mind: por que a estrutura é essa, quais mecanismos do Claude Code cada peça usa, e o que ainda está em aberto. Leia antes de propor uma mudança estrutural nova — a maior parte das decisões abaixo já foi validada e não precisa ser redescutida do zero.

---

## 1. O que é o Mind

O Mind é uma base de conhecimento pessoal, organizada como uma árvore de arquivos Markdown com um índice central e subarquivos por tema — pensada pra ser editada visualmente (ex: Obsidian) e consultada pelo Claude Code sob demanda.

Tem dois usos simultâneos:

1. **PKM pessoal** ("segundo cérebro"): vida pessoal, hobbies, conhecimentos e contexto de projetos, tudo pesquisável e navegável.
2. **Base de conhecimento pro Claude Code**: em qualquer conversa, o Claude deve conseguir consultar esse conhecimento **sem carregar a árvore inteira no contexto** — só o(s) arquivo(s) relevante(s) pra pergunta feita.

Um complemento opcional (ver seção 9) é um "time" de agentes especializados pra
desenvolver software — não faz parte do Mind em si, mas pode ser plugado por cima.

**Princípio orientador, vale pra toda decisão de arquitetura:** tudo que for construído no Mind — estrutura de pastas, formato e tamanho dos nós, granularidade dos arquivos — precisa funcionar bem tanto pra leitura/edição humana quanto pra consulta sob demanda pelo Claude (incluindo por voz, se houver essa integração — seção 8). Não vale otimizar pensando só numa das pontas.

---

## 2. Mecanismos do Claude Code usados

| Necessidade                                            | Mecanismo                             | Como funciona                                                                                                                                                                                                             |
| ------------------------------------------------------ | -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Base de conhecimento consultada sob demanda            | **Skill** (`SKILL.md`)                 | Só a descrição fica na memória da sessão o tempo todo; o corpo completo (e arquivos de referência que ele apontar) só é lido quando a pergunta bate com a descrição — via ferramenta `Read`, não automático              |
| Time de agentes especializados                          | **Subagente** (`.claude/agents/*.md`)  | Cada um roda numa janela de contexto isolada, com prompt de sistema, lista de ferramentas e modelo próprios. O agente geral decide quando delegar com base na `description` de cada subagente                            |
| Config/instrução leve sempre presente                  | `CLAUDE.md` do projeto/usuário         | Deve ficar enxuto: descreve a estrutura e instrui a consultar a Skill — não deve conter conteúdo pesado carregado sempre                                                                                                  |

Uma decisão descartada: implementar o índice via `CLAUDE.md` com `@import` de subarquivos. Esse mecanismo carrega todos os arquivos importados no início da sessão, recursivamente, independente de serem relevantes pra pergunta feita — o oposto de "sob demanda".

Skills e Subagentes existem em dois níveis:
- **Nível de usuário** (`~/.claude/skills/`, `~/.claude/agents/`): disponíveis em qualquer projeto, independente de qual está ativo.
- **Nível de projeto** (`.claude/skills/`, `.claude/agents/` dentro do repo): só valem quando aquele projeto está ativo.

Como o Mind deve estar disponível não importa em qual projeto estiver ativo, a Skill de conhecimento e o gatilho de captura (seção 7) vivem em **nível de usuário**.

---

## 3. Onde o vault mora

**Regra:** o vault deve viver num caminho fixo e estável, versionado em git.

**Motivo:** se houver integração por voz (seção 8), o roteador que troca de "projeto ativo" normalmente resolve o nome falado casando com uma subpasta direta de uma raiz de projetos conhecida — o vault precisa estar dentro dessa raiz pra isso funcionar. Mesmo sem integração por voz, um caminho estável evita quebrar os symlinks descritos na seção 6.

Recomendações gerais:
- **Links dentro do vault**: preferir links relativos (`[texto](caminho/arquivo.md)`) a `[[wikilink]]` puro, ou garantir nomes de arquivo únicos no vault inteiro — isso deixa a navegação do Claude (via `Read`/`Grep`) determinística.
- **Não duplicar documentação que já existe em outro repo**: um nó sobre um projeto externo deve **apontar** para o documento vivo daquele projeto (ex: um `PROGRESS.md` já mantido lá), não copiar o conteúdo — evita os dois desalinharem.

O caminho concreto usado em cada instalação fica na seção 10.

---

## 4. Estrutura de pastas

```
mind/
├── docs/
│   └── ARQUITETURA.md          (este arquivo)
├── MIND.md                     (índice raiz: só links + 1 linha de descrição cada, sem conteúdo pesado)
├── config.md                   (configuração de funcionamento — idioma, como chamar o usuário, fuso, tom, papel, persona espelho; não é nó de conhecimento)
├── persona.md                  (perfil de como o usuário fala e age — nasce no primeiro traço, nunca pré-criado; ver seção 14)
├── <categoria-1>/              (ex: vida-pessoal/, conhecimentos/, projetos/ — nomes livres)
│   └── <categoria-1>.md
├── .claude/                    (Skills/Subagentes/settings de PROJETO — só valem com mind ativo)
│   ├── skills/
│   ├── agents/
│   └── settings.json
├── claude-user/                (armazém real das Skills/Subagentes/CLAUDE.md de USUÁRIO — ver seção 6)
│   ├── CLAUDE.md
│   ├── skills/
│   └── agents/
└── scripts/
    └── mind.py                 (engine em Python: `python scripts/mind.py setup` recria os symlinks de claude-user/ em ~/.claude/ após um git clone; mais os comandos de manutenção)
```

**Regra: crescimento orgânico, sem pré-scaffold.** O diagrama acima é ilustrativo, não uma árvore pra pré-criar de uma vez. Não se cria pasta/nó vazio ("stub") antes de ter conteúdo real — a árvore cresce um nó de cada vez, conforme o sistema de captura (seção 7) ou edição direta no vault. `MIND.md` começa praticamente vazio (só a instrução de como crescer) e ganha uma linha por nó real conforme surgirem.

**`config.md`:** perguntas de configuração inicial de funcionamento (idioma de conversa, como chamar o usuário, fuso horário, tom das respostas, papel/profissão), cada uma com resposta `(ainda não respondido)` até você preencher. Um hook `SessionStart` em `.claude/settings.json` faz `grep` por esse marcador e injeta um lembrete no contexto pra Claude perguntar assim que detectar alguma em aberto — garante que você seja perguntado logo na primeira sessão depois de clonar, sem depender do skill `mind` ser acionado por algum outro gatilho primeiro.

**Engine em Python (v4, 2026-11-24):** os scripts do vault são um código só, em Python 3 com só a biblioteca padrão, com uma camada fina por sistema (`platform_.py`) pro que é inerente a cada um (symlink, abrir arquivo, pasta Documentos). Os hooks rodam em exec form (`python` + `${CLAUDE_PROJECT_DIR}/scripts/mind.py`), sem shell, e um `.gitattributes` força LF em texto. Motivo: adaptar por sistema (bash + PowerShell) duplica cada mudança e as versões divergem; o Python está disponível nos três sistemas. Descartados: Node (nem sempre instalado) e binário compilado (build e distribuição demais pra scripts de manutenção). Custo aceito: o Python precisa estar instalado. Os scripts são aceleradores, nunca requisito: sem Python o vault continua sendo markdown + git, que o Claude lê e escreve direto.

---

## 5. Frontmatter e convenções de nó

Todo nó novo leva frontmatter mínimo (padrão Obsidian):

```yaml
---
tags: [tag1, tag2]
criado: AAAA-MM-DD
atualizado: AAAA-MM-DD
---
```

Tags livres, mas reaproveitando as que já existirem em nós parecidos em vez de inventar sinônimo novo.

**Regra de tamanho/split (de cima pra baixo):** se um nó passar de ~120-150 linhas ou claramente virar dois assuntos distintos, ele vira uma pasta com índice próprio no mesmo padrão do `MIND.md` (ex.: `tema/tema.md` vira o índice, e os subtópicos viram `tema/subtopico-a.md`). Mantém os nós curtos o bastante pra funcionar bem também por voz, se essa integração existir. `python scripts/mind.py tamanho` lista os nós acima do limite; a rodada de manutenção (seção 11) roda e propõe o split (não executa sozinha: split é reorganização, segue a regra de reagrupamento abaixo).

**Regra de reagrupamento (de baixo pra cima):** ao ler o índice de um nível (raiz ou subpasta), se dois ou mais nós/pastas daquele nível compartilharem um tema mais amplo, ou se aquele nível acumulou muitas entradas soltas sem estrutura (regra de bolso: ~6-8+), é sinal de que falta uma pasta intermediária nova. Nunca mover/reorganizar arquivos sem confirmação — sempre propor primeiro (quais nós agrupar, sob que nome, por quê) e só executar depois de aprovado, corrigindo os links relativos afetados.

**Tasks/pendências centralizadas em `tarefas/`:** qualquer item acionável — algo que falta fazer, uma decisão pendente — vive só nas listas de `tarefas/` (`pessoal` e `empresa` por padrão; cada uma um arquivo, ou uma pasta com índice + sub-nós se passou de ~120-150 linhas, pela mesma regra de split acima), nunca como lista solta dentro de outro nó (ex.: uma seção `## Pendências` dentro de um nó de projeto). Nós de projeto/conhecimento descrevem fatos ("Estado atual"), e apontam pra `tarefas/` quando o fato tem uma ação pendente associada — não duplicam o item. Motivo: task espalhada em dois lugares tende a desalinhar, porque só um dos dois é atualizado quando o item avança.

**Sistema de tarefas (v5, 2026-11-25):** além de centralizar, o board tem formato fixo, lido e validado por `python scripts/mind.py tarefas` (`foco`, `lista`, `check`). A convenção completa mora em `tarefas/tarefas.md`; o resumo:

- **Linha canônica:** `- [ ] 🟡 **Título curto** (AAAA-MM-DD) — uma frase do que falta. [contexto](caminho/no.md) ^id`. Até ~300 caracteres: detalhe, decisão e histórico vão pro nó do projeto, e a linha só aponta pra ele. A data de criação em toda tarefa nova é o que deixa a ideia envelhecer e ser revisada.
- **Núcleo de marcadores:** 🔴🟡🟢 prioridade (sem marcador = ainda não classificada), 💡 ideia, ⏳ aguardando (`⏳ o que ou quem se espera`, fora do foco), 📅 `AAAA-MM-DD` prazo, `^id` no fim da linha (só quando outra tarefa depende dela ou há prazo) e `⛓ depende de ^id`. **Extensão opcional:** 📚 estudo (fora do foco). Cada pessoa pode somar marcas próprias em `tarefas/tarefas.md`; o `check` ignora as que não conhece. Marcadores de contexto (celular/notebook, tempo estimado) foram descartados: ninguém marcava.
- **Comandos:** `foco` mostra o que atacar agora (prazo próximo ou atrasado, 🔴 prontas, 🔴 bloqueadas por dependência, aguardando); `lista` filtra por prioridade, área e tipo; `check` valida (ID duplicado e `⛓` quebrado são erro; sem marcador, linha longa, 📅 vencido e 💡 com mais de 90 dias são aviso). A varredura `vault` já inclui o `check`. Só leitura: nunca edita o board.
- **Áreas:** cada pessoa define no `config.md` quais áreas tem (por padrão `pessoal`; a pasta ou o arquivo de cada uma em `tarefas/`).
- **Quem conclui:** o Claude propõe o `[x]` com `(feito AAAA-MM-DD)` quando percebe que a tarefa foi cumprida, e marca com o sim do usuário; a manutenção tira os `[x]` com mais de ~14 dias. Um consumidor externo (ex.: um bot de planejamento) lê o mesmo formato e nunca escreve no board.
- **Motivo:** sem formato fixo e sem comando, o board vira texto que só o Claude sabe ler (aqui chegou a 129 linhas com mais de 300 caracteres e 54 ideias sem data, impossíveis de revisar). Com formato e `check`, a revisão é mecânica e o "o que faço agora?" sai de um comando, sem depender de bot nenhum.

**Pasta de saída (v5, 2026-11-25):** tudo que o Claude gera pra a pessoa (imagem, vídeo, logo, PDF, render) cai por padrão numa pasta **fora do vault**, sem ela pedir. O caminho vem do `config.md` (pergunta "Pasta de saída"; `(padrão)` = `output-mind` dentro da pasta Documentos do sistema, resolvida por sistema em `platform_.py`). `python scripts/mind.py output` mostra o caminho e cria a pasta; `--fixar` fixa no acesso rápido (Windows e Linux; no macOS o passo é manual), só com o sim; `lista --antigos N` mostra o que passou de N dias. Não vai pro git (fica fora do vault) nem pro Drive: é pasta de entrega, não arquivo permanente. A fonte fica no repo do projeto, e o que precisa ser guardado segue a regra de binários. A manutenção só **lista** o que passou de 30 dias e pergunta antes de apagar. Motivo: a pessoa não deveria ter que pedir "manda pra mim" nem caçar onde o arquivo foi parar.

**Links "Ver também":** ao criar ou editar um nó, checar se ele se relaciona com outro nó existente e, se sim, adicionar um link cruzado nos dois (seção `## Ver também`, link relativo). É isso que faz o vault funcionar como grafo, não como uma pilha de arquivos soltos.

**Higiene de links:** nem toda relação vira link. Dois critérios:
- **Relação real, não trivia genérica.** "Mesmo padrão de stack" ou "mesmo tipo de projeto" entre dois nós-irmãos não é motivo suficiente pra uma aresta — não ajuda a decidir se vale abrir o outro arquivo. Se o fato for relevante, vira prosa no nó mais geral que já cobre os dois (ex.: a empresa-mãe descreve que os produtos dela usam a mesma stack), não um link entre os irmãos.
- **Sem duplicar "Depende de"/"Consumido por".** Essas seções já são a aresta do grafo (uma metade de cada lado). Repetir o mesmo link em "Ver também" é redundante — só entra ali uma relação diferente da já coberta.

---

**Regra: nada solto.** Todo arquivo que o MindView enxerga (tudo fora de pastas ocultas) precisa ser linkado por pelo menos um `.md`, com uma frase do que é — nó de conhecimento, PDF, imagem, script, tudo. O link vem do índice da própria pasta (`README.md` ou o nó da categoria), e o `MIND.md` liga as peças do engine. Série repetitiva (15 poses, 16 blocos de uma LP) pode ser explicada em grupo, linkando os arquivos embaixo. Motivo: navegação mais barata e mais clara, pra mim e pro Claude — um índice com uma frase por arquivo evita listar pasta e abrir arquivo só pra descobrir o que ele é — e um grafo sem pontos soltos. `python scripts/mind.py orfaos` lista o que sobrou; a rodada de manutenção (seção 11) roda e corrige.

**Regra: conhecimento vs. projeto.** O Mind guarda conhecimento — o quê, o porquê, decisões, lições, status. Produção mora fora. Algo vira **repositório próprio, ao lado do vault** (ex.: `~/projetos/<nome>`), quando tem pelo menos um destes:
- build ou dependência (`package.json`, script de render, `node_modules`);
- entregável que vai sendo iterado em versões (posts, landing pages, PDFs gerados, vídeos);
- assets de produção pesados (renders, imagens geradas, fundos, fontes);
- código que outra pessoa ou máquina precisaria rodar.

No Mind fica um **nó-ponte**: o que é, contexto, decisões, lições que valem pra outros casos, estado atual, link pro repo e `Depende de`/`Consumido por`. O grafo continua inteiro, porque o projeto aparece como nó; só o material bruto sai. Nunca repo aninhado dentro do vault (nem submodule) — o repo fica ao lado, igual aos outros projetos. Motivo: sem esse critério, material de produção (artes de trabalho, HTML-fonte, projetos com build) vai entrando no vault e afoga o conhecimento.

**Destino por tipo de arquivo:**

| Tipo | Destino |
|---|---|
| `.md` de conhecimento, decisão, lição | Mind |
| Código-fonte, HTML-fonte, scripts de build | Repo do projeto |
| Imagem, vídeo, fonte, render de projeto | Disco do repo do projeto + nuvem (nunca GitHub) |
| Referência visual pessoal (foto, identidade que não é de um projeto) | Disco do Mind + nuvem |
| Documento pessoal (contrato, currículo, documento) | Disco do Mind + nuvem, nunca GitHub |
| Prompts de geração (imagem, vídeo) | Junto do projeto; só a lição reaproveitável sobe pro Mind |
| Ferramenta pequena do próprio vault (scripts de `scripts/`) | Mind |

Binário segue sempre a regra de binários do `claude-user/CLAUDE.md`, esteja no Mind ou no repo do projeto.

**Regra: `README.md` de pasta é índice, não diário.** Uma frase por arquivo (ou por série), dizendo o que é. Lições, decisões, prompts e histórico de versões vão pro nó de contexto (ou pro repo do projeto, se forem de produção). Motivo: README que vira diário de produção é o arquivo mais pesado da pasta e o primeiro que se lê.

## 6. Armazém único: Skills/Subagentes de usuário moram dentro do vault

**Decisão:** Skills, Subagentes e o `CLAUDE.md` de nível usuário não ficam só em `~/.claude/` — o conteúdo real mora dentro do próprio vault (`mind/claude-user/`, espelhando a estrutura de `~/.claude/`), e `~/.claude/` aponta pra lá via **symlink**.

**Motivo:** o vault é versionado em git e clonável em outra máquina. Se essas Skills/Subagentes ficassem só em `~/.claude/` (fora do repo), não acompanhariam a migração e teriam que ser recriadas do zero em cada máquina nova.

Mecanismo (padrão "dotfiles", não é recurso novo do Claude Code — é symlink comum):

- `~/.claude/skills/mind` e `~/.claude/agents/*.md`, por exemplo, viram symlinks apontando pra dentro de `mind/claude-user/...`. O Claude Code continua lendo normalmente de `~/.claude/` (onde ele espera encontrar Skills/Subagentes de usuário), mas o conteúdo de verdade — e o histórico de versão — vive no repo do vault.
- `python scripts/mind.py setup` recria esses symlinks a partir do que estiver em `claude-user/`. Depois de um `git clone` numa máquina nova, rodar esse script é o único passo manual necessário (além de clonar no caminho esperado, se houver integração por voz — seção 3).
- Os symlinks em si não são commitados (não sobrevivem bem entre setups/SOs diferentes); o script os recria a partir do conteúdo versionado.
- Skills/Subagentes de **projeto** (só valem com `mind` ativo) não precisam desse truque: já moram nativamente em `mind/.claude/`, sem symlink.

O script foi validado simulando uma máquina nova (clone real + execução com `$HOME` redirecionado) e é idempotente — rodar mais de uma vez não quebra nada.

---

## 7. Captura proativa de conhecimento

**Decisão:** durante qualquer conversa — não só quando `mind` é o projeto ativo — o Claude presta atenção a informação durável (fatos, decisões, contexto de outro projeto, ou regras de como o Claude deve trabalhar) e **pergunta** antes de salvar. Se confirmado, decide se edita um nó existente ou cria um novo, e mantém `MIND.md` atualizado.

Isso é conceitualmente parecido com um sistema de memória interno de assistente (que observa a conversa e propõe salvar aprendizados), mas com um alvo diferente: em vez de um formato interno não editável pelo usuário, escreve nos arquivos Markdown do próprio vault — legível/editável fora do Claude e versionado.

**Por que o gatilho não fica só no `CLAUDE.md` de projeto do mind:** se ficasse, só dispararia com `mind` como projeto ativo, perdendo o caso de uso mais comum (comentar algo relevante enquanto se trabalha em outro projeto). Por isso o desenho é em duas camadas:

- **Gatilho** (curto, sempre carregado, observa a conversa e decide quando oferecer): `claude-user/CLAUDE.md`, nível usuário — vale em qualquer projeto ativo via symlink em `~/.claude/CLAUDE.md`.
- **Procedimento** (pesado, só lido quando o gatilho aciona): `claude-user/skills/mind/SKILL.md` — como decidir nó existente vs. nó novo, convenções de pasta/frontmatter, split e reagrupamento (seção 5), não duplicar docs de outros projetos.

Regras explícitas do gatilho: nunca escrever sem confirmação prévia; não interromper a conversa por qualquer detalhe pequeno, só quando parecer que vale a pena persistir; a captura **nunca** dá `git add`/`commit` sozinha — commitar é sempre decisão manual, pra revisar o diff antes.

**Regra de escopo — o Mind também guarda regras de trabalho, não só fatos:** o gatilho cobre explicitamente "regras de como o Claude deve trabalhar" (convenções de commit, formato de resposta, o que evitar/repetir), não só conhecimento sobre a vida do usuário. O princípio geral: nenhuma informação durável desse tipo deve ficar presa só num sistema de memória interno não versionado quando ela deveria estar no Mind — isso recriaria em paralelo o mesmo problema que o Mind existe pra resolver. Regras de trabalho curtas moram direto na seção correspondente do `claude-user/CLAUDE.md`; se crescerem demais, aplica-se a regra de split (seção 5).

**Regra de trabalho pode ser de projeto, não só global:** nem toda regra de trabalho vale pra qualquer projeto — "nesse repo, sempre faça X" é diferente de "sempre faça X, em qualquer projeto". Regra de projeto vai no `CLAUDE.md` da raiz daquele repo (mecanismo nativo do Claude Code, nível projeto — carregado só quando aquele projeto está ativo, ver seção 2), não no `claude-user/CLAUDE.md` do vault (nível usuário, carregado sempre, em qualquer projeto). Ao capturar uma regra de trabalho, decidir esse escopo antes de escrever é parte do procedimento — ver `claude-user/skills/mind/SKILL.md`.

---

## 8. Integração por voz (opcional)

O Mind funciona sozinho só com Claude Code (teclado) e um editor de Markdown. Uma extensão possível é um assistente de voz externo que resolve "projeto ativo" por voz escaneando uma raiz de projetos conhecida e rodando o Claude Code CLI apontado pra ela — nesse caso, dizer o nome do vault já troca o projeto ativo pra ele, sem precisar de código novo específico pro Mind, desde que:

- o vault esteja dentro da raiz de projetos que o assistente escaneia (ver seção 3);
- exista um `.claude/settings.json` de projeto no vault (mesmo que mínimo), já que é isso que o assistente espera encontrar pra reconhecer a pasta como projeto válido.

**Risco conhecido:** reconhecimento de voz pode errar a transcrição do nome do vault ao trocar de projeto — escolher um nome foneticamente distinto dos demais projetos ajuda. Vale testar ao vivo como qualquer integração nova.

Detalhes concretos da integração usada em cada instalação (se houver) ficam na seção 10, não aqui — esta seção descreve só o padrão geral.

---

## 9. Time de agentes de desenvolvimento (opcional)

O Mind, por padrão, só ajuda a organizar conhecimento pessoal — não inclui um time de
subagentes pra desenvolver software. Se além de usar o Mind você também constrói
produtos/MVPs (apps, sites, etc.) e quer um padrão de agentes especializados
(orquestrador + especialistas — produto, design, mobile, backend, devops, QA, etc.)
pra acelerar esse trabalho, existe um complemento pronto e opcional pra isso:
[Café Labs Forge](https://github.com/CafeLabsCorp/forge) — extraído e generalizado de
um setup real usado em produção, sem referência a nenhum produto/empresa específico.

É totalmente desacoplado do Mind: vive no próprio repositório, com seu próprio script
de symlink (`scripts/setup-symlinks.sh`, mesmo padrão do Mind — seção 6 — mas
apontando pra `~/.claude/agents/`), e não depende do Mind pra funcionar (nem
vice-versa). Configurar:

```bash
git clone https://github.com/CafeLabsCorp/forge.git forge
cd forge
./scripts/setup-symlinks.sh
```

**Quando faz sentido mencionar**: se durante uma conversa o usuário indicar que quer
começar a desenvolver algo (uma ideia de produto, um MVP, um app novo) e esse time de
agentes ainda não estiver configurado na máquina, vale mencionar essa opção — sem
insistir, só como algo disponível. Não é pré-requisito de nada no Mind, e quem só quer
organizar conhecimento pessoal provavelmente nunca vai precisar dele.

---

## 10. Configuração desta instância

> Preencha esta seção com os detalhes concretos da sua instalação (caminho real do vault, se o repositório já foi inicializado, se há integração por voz, etc.) conforme for configurando. É o bloco mais fácil de esquecer de genericizar se algum dia você quiser repassar este vault adiante — mantenha os detalhes pessoais concentrados aqui, em vez de espalhados pelo resto do documento.

- Caminho do vault nesta máquina: `<preencher>`.
- Repositório git: `<preencher — inicializado? em que branch?>`.
- Integração por voz: `<preencher, se houver>`.
- Time de agentes de desenvolvimento (Forge): `<preencher, se configurado — caminho do clone>`.
- Repositório privado a partir do momento em que os nós de conhecimento tiverem conteúdo pessoal real.

---

## 11. Roadmap / decisões em aberto

- **Teste ao vivo da troca de projeto por voz**, se houver integração por voz — só validável rodando o reconhecimento de fala de verdade, não por leitura de código.
- **Validação end-to-end da captura fora do projeto mind**: confirmar que, numa conversa dentro de outro projeto ativo, o gatilho de fato oferece salvar e a escrita funciona ponta a ponta.

~~Time de subagentes especializados para desenvolvimento~~ — resolvido via o
complemento opcional [Café Labs Forge](https://github.com/CafeLabsCorp/forge), ver
seção 9.
- **Atualização guiada do engine (construída em 2026-11-30; o gatilho e o registro valem, o restante é o desenho original):** o hook `SessionStart` lê `docs/ADOCAO.md` (linha `**Versão aplicada:** N`) e compara com o `VERSION`; versão nova = o Claude pergunta se adota e segue os blocos "Adoção" do `CHANGELOG.md`. Sem `ADOCAO.md` o aviso fica desligado. Decidido: o registro mora em `docs/ADOCAO.md`. Ainda em aberto: conflito do merge no `CLAUDE.md` pessoal e a ordem com a rodada de manutenção. Texto original: hoje o `mind.py template` só avisa que a pessoa está atrás e nunca aplica nada. A ideia é fechar o ciclo: depois do `git pull`/merge do `upstream`, o Claude da pessoa lê as novidades, aplica as que são padrão e **confere se o vault dela já tem algo parecido**, propondo mesclar em vez de duplicar. Estrutura pensada:
  1. **Gatilho:** o hook `SessionStart` que já existe compara o `VERSION` do engine com a **última versão aplicada** neste vault (registro local da pessoa, a decidir onde: `config.md` ou um arquivo em `docs/`). Se o engine é mais novo que o aplicado, injeta o aviso "o engine foi de vN pra vM; rode a adoção". Puxar o código (merge) e adotar a novidade (conteúdo da pessoa) são passos separados.
  2. **Manifesto de adoção por versão:** cada versão no `CHANGELOG.md` ganha, por novidade, um bloco "Adoção" legível pelo Claude: o que é, **como reconhecer um equivalente no vault** (pasta, arquivo, regra, marcador, comando), e o que aplicar (esqueleto, pergunta nova no `config.md`, migração). Sem esse bloco a novidade não entra; é ele que deixa o passo 3 confiável. **Dá pra começar já:** escrever o bloco "Adoção" nas novidades novas (a v5 de tarefas é a primeira), mesmo antes do hook existir.
  3. **Rotina do Claude, por novidade:** (a) procurar no vault da pessoa algo equivalente (ex.: um board de tarefas com outro formato, uma regra de commit parecida, uma pasta de entregas); (b) mostrar lado a lado "você já tem X; a novidade é Y"; (c) perguntar, por número: **adotar o padrão**, **mesclar** (juntar o dela com o novo), **manter o dela** ou **pular por agora**; (d) aplicar só o confirmado.
  4. **Memória do que foi decidido:** registrar a versão aplicada e o que foi pulado ou mantido, pra não perguntar de novo na próxima sessão; "pular por agora" volta na manutenção semanal.
  5. **Limites:** engenharia (scripts, hooks, `ARQUITETURA.md`) o merge já traz; o hook só mexe em **conteúdo da pessoa** (tarefas, regras, `config.md`) e sempre com pergunta. Nunca roda a adoção sem sim, nunca apaga o que a pessoa criou e roda em lote, uma vez por mudança de versão, pra não gastar token à toa.
  **A decidir quando for construir:** onde guardar a versão aplicada, o formato exato do bloco "Adoção", como tratar conflito do merge no `CLAUDE.md` pessoal, opt-out, e a ordem com a rodada de manutenção (que já checa a versão do template).

---

## 12. Recebendo atualizações do template

**Decisão:** quem clona este template pra começar o próprio vault deve configurá-lo como um fork "manual" via git — dois remotes, `upstream` (este repo) e `origin` (o repo privado da pessoa) — em vez de gerar o repo pelo botão "Use this template" do GitHub.

```bash
git clone git@github.com:CafeLabsCorp/mind-template.git mind
cd mind
git remote rename origin upstream
git remote add origin <repo-privado-da-pessoa>
git push -u origin main
```

Atualizações futuras: `git fetch upstream && git merge upstream/main`.

**Motivo de não usar "Use this template":** esse botão gera um repositório com histórico git desconectado do original — sem ancestral comum. Um `git merge` posterior vira merge de árvores não relacionadas (exige `--allow-unrelated-histories` e tem muito mais superfície pra conflito espúrio, porque o git não consegue distinguir "arquivo novo" de "arquivo modificado" sem histórico compartilhado). Clonar de verdade preserva esse histórico desde o commit zero — merges futuros tendem a ser triviais.

**Por que o merge tende a ficar limpo:** consequência direta da separação já estabelecida entre engenharia (seção 4 — `docs/`, `claude-user/`, `scripts/`, `.claude/`) e conteúdo pessoal (`MIND.md` preenchido + nós). O template nunca toca os arquivos de conteúdo da pessoa; a pessoa normalmente não edita os arquivos de engenharia. Como os dois lados do merge tocam arquivos diferentes, o git resolve sozinho na maioria das vezes.

**Ponto de atrito conhecido:** `.claude/settings.json` (seção 4) acumula permissões liberadas ao longo do uso — é o único arquivo de engenharia que a pessoa também edita organicamente. Se o template mudar esse arquivo e a pessoa também tiver mudado, o merge pode conflitar ali. Raro e de resolução simples (arquivo pequeno) — não justifica um mecanismo mais complexo (submodule/subtree).

**Saber quando você está atrás:** o template versiona a base de engenharia num arquivo [`VERSION`](../VERSION) na raiz (inteiro, sobe quando `docs/`, `claude-user/`, `scripts/` ou `.claude/` mudam de um jeito que vale puxar) e descreve cada bump em [`CHANGELOG.md`](../CHANGELOG.md). Como o clone carrega o `VERSION` congelado no momento em que foi feito, `python scripts/mind.py template` compara o número local com o do template e avisa se você está atrás — **sem precisar de um clone local do template**: usa um `../mind-template/VERSION` irmão se houver, senão `git fetch upstream` + `upstream/main:VERSION`, senão pula com uma dica. A rodada de manutenção periódica (seção 13) roda essa checagem; ela só reporta, o `git merge upstream/main` continua sendo decisão sua.

---

## 13. Manutenção periódica do vault

**Decisão:** anotações acumulam histórico redundante com o tempo — tarefa concluída sem lição durável, fato duplicado entre nós, detalhe operacional que só importava no momento em que foi feito. Por isso vale ter uma rotina de manutenção periódica (cadência sugerida: semanal) que **sempre pergunta antes de rodar** — nunca edita o vault por conta própria sem confirmação da rodada. (Antes chamada "otimização"; renomeada porque a rodada faz mais que compactar.)

A rodada é executada pelo subagente [`maintenance`](../claude-user/agents/maintenance.md), que também roda `python scripts/mind.py orfaos` (ver [scripts](../scripts/README.md)) e liga ao grafo o que estiver solto, conforme a regra "nada solto" da seção 5; roda `python scripts/mind.py tamanho` e propõe o split dos nós grandes; e aponta material de produção que entrou no vault, pela regra "conhecimento vs. projeto" da seção 5 (só aponta, não move).

**Cobertura: o vault inteiro, toda rodada.** A rodada é em duas camadas, pra ser minuciosa sem ler o acervo inteiro toda semana:
1. **Varredura completa por script**, sempre, no repo todo: `python scripts/mind.py vault` lista projetos dentro do vault (build, `node_modules`, muito código), binários versionados ou pesados por pasta (candidatos ao Drive), arquivos idênticos, parágrafos repetidos entre nós, boards com `[x]` acumulado, READMEs que viraram diário, nós acima do limite e órfãos. Leva ~1 s e não gasta token além da saída.
2. **Leitura a fundo** dos arquivos alterados desde a última rodada **mais** tudo que a varredura apontou. Duplicação "de sentido" (mesmo fato com outras palavras) só aparece aqui.
3. **Leitura completa do vault** quando o `VERSION` do engine mudou desde a última rodada (regra nova precisa ser aplicada ao acervo antigo, não só ao que mudou) ou quando o usuário pedir ("manutenção completa").

O que só reorganiza sem mover (limpar `[x]`, compactar, deduplicar, linkar órfão) a rodada faz direto. O que move arquivo (virar repo próprio, sair pro Drive, split, `git rm --cached` de binário versionado) vira **proposta com o destino de cada item**, e só é executado depois do sim.

**Mecanismo sugerido:** mesmo padrão já usado pra `config.md` (seção 4) — um hook `SessionStart` em `.claude/settings.json` (nível projeto, dispara quando o `mind` é o projeto ativo). A cada início de conversa, um comando local lê a última data registrada em `docs/MANUTENCAO.md` (log de execuções — não é nó de conhecimento, não segue o frontmatter da seção 5) e calcula há quantos dias ela foi. Se já passou o intervalo escolhido, injeta contexto instruindo o Claude a perguntar ao usuário, logo no início da conversa, se pode rodar uma nova rodada de manutenção — só executa se ele confirmar. Não depende de nuvem, GitHub conectado ou processo externo: roda como qualquer outro hook local do repo, e só é checado quando o vault de fato é aberto (mesma limitação já aceita pelo hook do `config.md`).

**O que a rodada faz, uma vez confirmada:** (a) corte/reorganização de cruft acumulado (critérios abaixo); (b) reconciliação com repositório complementar, se houver; (c) propagação de convenções/funcionamentos novos do engine pros nós/pastas que ainda não têm; (d) `python scripts/mind.py template` pra avisar se o engine local está atrás do template (seção 12) — só reporta, nunca aplica o merge; (e) persona espelho, se existir (seção 14): deduplicar traços parecidos, checar tamanho (~40-60 linhas), contradições internas e com `config.md`, e só reportar traços `(inicial)` antigos que nunca reaparecem — nunca remover algo escrito à mão sem reportar. (f) tarefas: `python scripts/mind.py tarefas check` (o `vault` já inclui); corrigir erro (ID duplicado, dependência quebrada), propor classificação do que está sem marcador e perguntar "manter ou descartar" pra cada 💡 com mais de 90 dias. (g) pasta de saída: `python scripts/mind.py output lista --antigos 30`; listar o que passou de 30 dias e perguntar se apaga (nunca apagar sozinho). (h) regras candidatas (abaixo): propor o destino de cada uma e aplicar só depois do sim.

**Regras candidatas.** Durante as conversas, o Claude anota em [`docs/regras-candidatas.md`](regras-candidatas.md), sem pedir permissão, uma linha por possível regra de trabalho (correção da pessoa, preferência ou abordagem que funcionou), com motivo, origem e uma sugestão de destino. Nada ali vale como regra até a rodada: nela o Claude lista as candidatas em aberto, em lote e numeradas, propõe o destino de cada uma (**regra de trabalho**, **projeto**, **persona**, **conhecimento** ou **descartar**), aplica só o que a pessoa aprovar e move a linha pra "Resolvidas". Motivo: as regras surgem espalhadas pelo trabalho; decidir em lote dá uma visão de conjunto e evita regra de projeto virando geral (ou o contrário) no calor de uma tarefa. Regra que a pessoa pede explicitamente pra registrar não passa pela fila.

**Critérios de corte/reorganização, uma vez confirmada a rodada:**
- **Board enxuto:** item concluído (`[x]`) em `tarefas/` há mais de ~14 dias (pela data no próprio item, ou `git log`/`blame` se não tiver) sai do board. Se ele registra uma decisão ou motivo que ainda importa, essa decisão vira uma linha em `## Decisões` (ou `## Estado atual`) do nó do produto/projeto antes; se não, só apaga — o git guarda o histórico. Sem seção `## Histórico` no board. Motivo: board com centenas de `[x]` faz cada leitura pagar pelo passado.
- Itens concluídos fora de `tarefas/` cujo relato só documenta um evento pontual já resolvido, sem decisão/motivo que ainda importe daqui pra frente — compactar ou remover.
- Informação duplicada entre dois ou mais nós — manter só a fonte principal, os demais passam a referenciar por link (mesmo princípio de não duplicar da seção 3).
- Detalhe operacional excessivo (sequência exata de comandos, passo a passo de como algo foi feito) quando só o resultado/decisão interessa daqui pra frente.
- **Nunca remove:** itens de tarefa ainda abertos (`tarefas/`), decisões com racional ainda referenciado por outro nó, ou qualquer conteúdo fora desses três critérios.

**Registro:** cada rodada (manual ou via rotina) deixa uma linha em `docs/MANUTENCAO.md` com data e resumo do que mudou — é essa data que a próxima checagem usa como referência.

**Reconciliação com repositório complementar (se houver):** se o vault também alimenta, por dual-write, um repositório complementar de conhecimento compartilhado (ex.: uma base institucional de equipe/empresa, de dono coletivo, com vários vaults pessoais diferentes apontando pra ele), a mesma rodada também compara os nós equivalentes entre os dois e aponta divergência — sem essa checagem, uma atualização feita só de um lado nunca seria detectada, já que dual-write manual não tem sincronização automática.

O repositório complementar não deve assumir um nome/caminho fixo pro vault pessoal de cada pessoa (nomes de pasta variam de máquina pra máquina) — o mecanismo robusto é um **marcador local por máquina, fora do git** (ex. `.claude/personal-vault.local`, no `.gitignore`), guardando o caminho do vault pessoal daquela pessoa ali, ou a palavra `none` se ela não tiver/não quiser um. Um hook `SessionStart` de onboarding, condicionado à ausência desse marcador, pergunta na primeira vez que alguém abre o repositório numa máquina: já tem um vault pessoal (e qual o caminho), quer que um seja configurado agora a partir de um template, ou não quer nenhum — e grava a resposta no marcador, sem repetir a pergunta depois. Um segundo hook `SessionStart`, condicionado à presença do marcador com um caminho válido, lê a data de `<caminho>/docs/MANUTENCAO.md` pra decidir se pergunta sobre reconciliar.

**Aprovação:** por padrão, uma vez confirmada a rodada em si, a manutenção edita os nós diretamente e resume as mudanças ao final (não pede aprovação item a item) — commit continua sendo decisão manual, como qualquer mudança no vault (seção 7). A exceção é a checagem de versão do template: ela só reporta, aplicar o update é decisão à parte.

---

## 14. Persona espelho

**Decisão:** o Claude mantém um perfil de **como o usuário fala e age** em `persona.md` (raiz do vault), lê esse perfil no início de toda conversa, em qualquer projeto, e o atualiza sozinho ao longo do uso. É opt-in, com níveis, escolhido numa pergunta do `config.md` (`desligado` / `voz` / `voz+comportamento` / `voz+comportamento+humor`, ou `comportamento`, que espelha só o comportamento, sem voz nem humor).

**Por que cabe no Mind:** é o princípio da seção 7 — informação durável sobre o usuário e sobre *como o Claude deve interagir com ele* não pode ficar presa num sistema de memória interno, não versionado e invisível. O perfil é versionado no vault, editável à mão e cada mudança aparece (aviso de uma linha + diff no git).

| Peça | O que guarda | Quem escreve | Confirmação |
|---|---|---|---|
| `config.md` | Configuração fixa inicial (idioma, nome, fuso, tom, papel) | Claude, de resposta direta | Resposta explícita |
| `claude-user/CLAUDE.md` → "Regras de trabalho" | O que o Claude deve fazer/evitar | Claude, via captura | Sempre pergunta antes |
| Nós do vault | Fatos/conhecimento | Claude, via Skill `mind` | Sempre pergunta antes |
| **`persona.md`** | **Como o usuário se comunica e age** | **Claude, sozinho** | **Não pergunta; avisa numa linha depois** |

**Por que é a única exceção à confirmação:** pedir aprovação a cada traço observado atrapalharia a própria conversa que o perfil tenta melhorar. A exceção vale só pra `persona.md` (nem `config.md` nem nenhum nó), exige o opt-in explícito do `config.md`, e o usuário sempre enxerga e corrige (aviso, edição à mão, `git diff`). Nunca há `git add`/`commit` automático.

**Mecanismo:**
- `python scripts/mind.py setup` cria `~/.claude/mind-vault` → raiz do vault (mesmo padrão dotfiles da seção 6). Isso resolve "onde está o vault?" a partir de qualquer projeto, sem caminho fixo — o `CLAUDE.md` de usuário não sabia onde o vault mora.
- `claude-user/CLAUDE.md` importa `@~/.claude/mind-vault/persona.md`. Aqui o `@import` é o certo — o oposto do índice descartado na seção 2: a persona **precisa** estar sempre carregada e é curta; o índice não precisa e é grande. O harness garante o carregamento, sem depender do modelo "lembrar" de ler. Arquivo inexistente é ignorado silenciosamente (testado) — o arquivo só nasce no primeiro traço real (regra de crescimento orgânico, seção 4), e o template nunca entrega um `persona.md` (conteúdo pessoal → sem conflito de merge).
- O procedimento detalhado (esqueleto, níveis, critérios de promoção, fronteira com regra de trabalho) mora na Skill `mind`; o gatilho curto, no `CLAUDE.md` de usuário — mesmo desenho em duas camadas da seção 7.
- Um hook `SessionStart` avisa pra rodar `python scripts/mind.py setup` quando `~/.claude/mind-vault` ainda não existe (caso de quem atualizou o engine sem rodar o setup).

**Forma do perfil:** traços curtos com marcador de confiança — `(inicial)` (visto 1-2 vezes, aplicar de leve) e `(firme)` (reapareceu em outra conversa, aplicar com naturalidade). Além dos bullets há uma seção **Amostras** com mensagens reais curtas: exemplos literais transmitem ritmo e tom muito melhor que descrição. A seção "O que NÃO espelhar" (erros de digitação, precisão/honestidade acima de informalidade, commits/docs/código fora da persona) vale sempre.

**Espelhar o jeito, não as opiniões:** o perfil nunca pode virar bajulação — o Claude continua discordando e corrigindo o usuário quando cabe.

**Fronteira persona × regra de trabalho:** persona é *descritiva* (ajusta o *jeito* de responder); regra de trabalho é *prescritiva* (obrigação cujo descumprimento gera dano ou retrabalho). Na dúvida, oferece como regra de trabalho, pelo fluxo normal de captura (com confirmação).

**Tamanho e split:** lido em toda conversa, então meta de ~40-60 linhas. A regra de split da seção 5 **não** se aplica (o perfil precisa ser lido inteiro) — em vez disso funde-se traços parecidos e compacta-se exemplos, na manutenção periódica.

**Custo:** desprezível. ~1k tokens de leitura por conversa (com cache); observação e gravação acontecem na própria conversa, sem chamadas extras.

**Mineração de conversas antigas (opt-in separado):** a observação em conversa não pega padrões que só aparecem olhando muitas mensagens. Por isso a rodada de manutenção pode **minerar os transcripts locais** (`~/.claude/projects/`). É a única parte da persona com custo real de tokens (~20-30k por rodada, incremental via `minerado:` no frontmatter), então tem pergunta própria no `config.md`: `não` / `perguntar` (a rodada pergunta antes) / `automático`.
- **Extração local antes do modelo:** `python scripts/mind.py mensagens` tira dos transcripts só as mensagens **do usuário** (sem respostas do Claude, resultados de ferramenta, prompts de subagente, conteúdo colado/longo ou duplicado), capado nas ~300 mais recentes. O subagente `maintenance` nunca lê os transcripts crus.
- **Só estilo e comportamento, nunca fatos:** vida do usuário e dados de terceiros não viram traço.
- **Confirmação onde há risco:** traços novos entram com aviso de uma linha; mensagens literais pra `## Amostras` são só *propostas* no resumo da rodada e o usuário confirma quais ficam (podem conter nome de terceiro, chave ou URL privada).
- **Nunca silenciosa sem consentimento:** só roda se o usuário respondeu `perguntar` (e disse sim na rodada) ou `automático`. Rodar o script exige uma regra de permissão do Claude Code (o classificador barra a leitura de transcripts por ser dado sensível, mesmo com o consentimento dado na conversa): `Bash(python scripts/mind.py mensagens)` e `Bash(python scripts/mind.py mensagens *)` na `allow` do `.claude/settings.json`. O perfil já vem com elas, e o Claude as confere/adiciona **no momento em que o usuário responde `perguntar` ou `automático`** no `config.md` — não depois que a primeira mineração falha.

Traços `(inicial)` que nunca reaparecem: a manutenção só **reporta**, não remove.
