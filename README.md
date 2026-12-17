# skills-agents

[<img src="images/qrcode.png" alt="QR code para https://github.com/wvianna/skills-agents" width="160" align="right">](https://github.com/wvianna/skills-agents)

Coleção de **skills e agentes para agentes de IA** (GitHub Copilot, Claude Code e compatíveis com o formato `SKILL.md`). Cada skill empacota instruções, regras, templates e scripts para que o agente execute uma tarefa especializada com consistência. Os perfis em `.github/agents/` orquestram essas skills em tarefas de HPC com várias etapas.

Repositório: <https://github.com/wvianna/skills-agents>

## Começar um projeto novo

Use este repositório como base para um projeto novo: ele já traz as skills e os perfis de agentes prontos. Clone já com o nome do seu projeto:

```
git clone https://github.com/wvianna/skills-agents.git meu-projeto
cd meu-projeto
```

Se já clonou como `skills-agents`, renomeie o diretório:

```
mv skills-agents meu-projeto
```

Para iniciar o histórico do Git do zero (opcional; descarta os commits deste repositório):

```
rm -rf .git
git init
```

Para escrever o README do seu projeto (opcional; este conteúdo continua no repositório do
GitHub):

```
rm README.md
```

Para instalar as skills em um projeto que já existe, veja
[Instalar as skills](#instalar-as-skills).

## Estrutura

```
.github/skills/       # skills consumidas pelo GitHub Copilot (VS Code / GitHub)
.agents/skills/       # skills consumidas por agentes que leem .agents/skills
.github/agents/       # 8 perfis de agentes de HPC
.github/copilot-instructions.md   # regras comuns dos agentes
AGENTS.md             # catálogo dos perfis e regras de delegação
HANDOFF.md            # estado e continuidade entre sessões
docs/                 # memoriais de criação e relatório de implementação
images/               # imagens usadas neste README
```

Na raiz ficam também `README.md`, `LICENSE` (MIT) e `.gitignore`.

Cada skill é uma pasta com `SKILL.md` (frontmatter YAML com `name` e `description`) e, quando necessário, subpastas `references/`, `rules/`, `templates/`, `workflows/`, `scripts/` e `profiles/` carregadas sob demanda.

### Por que duas pastas?

O formato do conteúdo é o mesmo; muda apenas **onde cada cliente procura** a skill.

- **`.github/`** — pasta de convenção do ecossistema GitHub/Copilot. O VS Code descobre skills em `.github/skills/`, e a mesma pasta abriga as outras customizações do Copilot (`.github/prompts/`, `.github/instructions/`, `.github/agents/`, `.github/workflows/`).
- **`.agents/`** — convenção neutra de fornecedor, adotada por agentes que seguem o formato aberto de skills (Claude Code e similares). Não depende do GitHub.

| | `.github/skills/` | `.agents/skills/` |
|---|---|---|
| Quem lê | Copilot / VS Code | agentes genéricos (Claude Code etc.) |
| Formato | `SKILL.md` + frontmatter | idêntico |
| Outros usos da pasta | prompts, instructions, agents, workflows | só skills |

Consequência: uma skill em `.github/skills/` não é vista automaticamente por um agente que só olha `.agents/skills/`, e vice-versa. Para compartilhar, duplique a pasta ou crie um symlink.

## Skills disponíveis

### `.github/skills/`

| Skill | Para que serve |
|---|---|
| `sdd-software` | Especificar e implementar software (web, backend, APIs, serviços, apps) com Spec-Driven Development adaptativo; cobre features, endpoints, regras de negócio, schema, bugs e refatorações. |
| `artigo-cientifico-latex` | Produzir, revisar e compilar artigos científicos em LaTeX (BibTeX/BibLaTeX), com rigor metodológico, referências verificáveis, diagramas Mermaid e figuras ilustrativas do problema e da solução. |
| `monografia-engenharia-latex` | Produzir e revisar monografias de Engenharia: ABNT, evidências verificáveis, diagramas Mermaid e projeto LaTeX compilável para PDF. |
| `ai-prompt-engineering-safety-review` | Revisar prompts quanto a segurança, viés, vulnerabilidades e eficácia, com recomendações e metodologia de teste. |
| `slurm-job-assistant` | *symlink* para `.agents/skills/slurm-job-assistant`, para descoberta direta pelo Copilot. |
| `convert-documents-to-markdown` | *symlink* para `.agents/skills/convert-documents-to-markdown`, para descoberta direta pelo Copilot. |

### `.agents/skills/`

| Skill | Para que serve |
|---|---|
| `spack-hpc-environment` | Planejar, construir, validar e documentar ambientes Spack reprodutíveis em clusters HPC (Slurm, CUDA, MPI, BLAS, build cache, handoff). |
| `convert-documents-to-markdown` | Converter Word, PowerPoint, Excel, OpenDocument, RTF, EPUB, CSV e PDF para Markdown (GFM), usando a CLI `anydoc`; instalação dos conversores em `INSTALL.md` (Node 20+, PyPI, crate ou fallback `pandoc`/`libreoffice`). |
| `slurm-job-assistant` | Planejar, preparar, validar e documentar jobs HPC no Slurm: sbatch, GPU, MPI/OpenMP, arrays, diagnóstico e reprodutibilidade. |

## Skills de HPC em detalhe

As duas skills de HPC são complementares: o **Spack** entrega o ambiente reprodutível
(`spack.yaml` + `spack.lock`) e o **Slurm** entrega o job que executa nesse ambiente.
Ambas trabalham por gates de aprovação e não executam ação irreversível sem autorização
explícita do usuário.

### `spack-hpc-environment`

Transforma uma necessidade científica em ambiente declarável, com inventário do cluster,
validação e handoff que outro agente consegue retomar.

- **Modelo de três estados:** Desired State (o que se quer) → Observed State (o que
  existe, obtido por inventário somente leitura) → Reconciliation Plan (o que reutilizar,
  declarar como externo ou compilar).
- **Ordem de reconciliação:** reutilizar instalação Spack existente → declarar externos
  institucionais (CUDA, MPI, BLAS, compilador) → reaproveitar build cache → compilar
  apenas o que falta.
- **Fluxo em 7 fases (F0–F7)** com 5 gates de aprovação (A1–A5): planejamento,
  preparação, instalação, validação operacional e mudança de escopo.
- **Regras duras:** diagnóstico somente leitura, sem `sudo`, nunca escrever na árvore
  institucional, concretizar no nó de login, versionar `spack.yaml` e `spack.lock`.

```mermaid
flowchart TB
    D["Desired State<br/>objetivo, linguagens, bibliotecas"] --> O["Observed State<br/>inventario somente leitura"]
    O --> R["Reconciliation Plan<br/>reutilizar, externo, build cache, compilar"]
    R --> V["Validacao<br/>teste minimo por tecnologia"]
    V --> H["Handoff<br/>spack.yaml e spack.lock versionados"]
```

| Recurso | Conteúdo |
|---|---|
| `scripts/inspect-hpc.sh` | inventário de SO, CPU, memória, GPU e Slurm |
| `scripts/inspect-spack.sh` | inventário do Spack, compiladores, externos e árvore de instalação |
| `scripts/validate-environment.sh` | validação do ambiente instalado |
| `scripts/generate-report.sh` | geração de relatório a partir das evidências |
| `templates/` | `spack.yaml`, `CLUSTER-INVENTORY.md`, `VALIDATION-REPORT.md`, `INSTALLATION-LOG.md`, `PROJECT-STATUS.md`, `HANDOFF.md`, `README.md` e `.gitignore` |
| `references/` | descoberta de pacotes, compiladores e variantes, MPI/OpenMP/CUDA, integração com Slurm, validação, segurança e aprovação, reprodutibilidade, handoff |
| `profiles/` | perfis de cluster prontos (`generic-hpc`, `escola-de-sagres`) |

### `slurm-job-assistant`

Converte um requisito computacional em job reprodutível, validado e documentado, em uma
pasta de job com submissão em rascunho, decisões registradas, manifesto de execução e
handoff.

- **Classificação de informação:** VERIFICADO, FORNECIDO, ESTIMADO ou DESCONHECIDO —
  estimativa nunca vira fato por repetição.
- **Modelos de execução:** CPU single, OpenMP, MPI, MPI+OpenMP, CUDA, multi-GPU, Python,
  job array, dependência entre jobs e interativo.
- **Gates A0–A7:** requisitos, caracterização do cluster, plano de recursos, criação dos
  arquivos, alteração de arquivo existente, validação remota, `sbatch` e `scancel`.
- **Segurança:** nada de `sbatch`, `srun`, `scancel` ou remoção de arquivos sem
  autorização específica; proibido mascarar erro removendo `set -euo pipefail`.

```mermaid
flowchart TB
    C["F0 Contexto e requisitos"] --> P["F2 Perfil do cluster"]
    P --> M["F3 Modelo de execucao<br/>CPU, GPU, MPI, array"]
    M --> G["F4 sbatch.slurm em rascunho<br/>campos PREENCHER e hipoteses"]
    G --> S["F5 Validacao estatica<br/>sem submeter"]
    S --> X["F6 Execucao autorizada<br/>manifesto previsto vs medido"]
```

| Recurso | Conteúdo |
|---|---|
| `scripts/validate-sbatch.sh` | validação estática de diretivas; nunca executa `sbatch` |
| `scripts/inspect-job.sh` | inspeção somente leitura de job |
| `scripts/generate-manifest.py` | manifesto de execução a partir das evidências |
| `templates/` | `sbatch.slurm`, `README.md`, `STATUS.md`, `DECISIONS.md`, `HANDOFF.md`, `execution-manifest.md`, `.gitignore` e `cluster-profile/*.yaml` |
| `references/` | boas práticas de sbatch, descoberta de cluster, estimativa de recursos, CPU/GPU/MPI, armazenamento e cotas, diagnóstico, reprodutibilidade, job arrays, checkpoint e retomada |
| `tests/` | 11 cenários de aceitação (`cpu-single`, `cpu-openmp`, `mpi`, `gpu-cuda`, `job-array`, `python`, `handoff-continuity`, `safety-no-submit`, `incomplete-requirements`, `preexisting-workspace`, `unknown-cluster`) e testes de templates, sintaxe e `.gitignore` |

### Como as duas se encaixam

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as Agente
    participant SP as Spack
    participant SL as Slurm
    U->>A: objetivo cientifico e cluster
    A->>SP: inventario e plano de ambiente
    SP-->>A: spack.yaml e spack.lock
    A->>SL: job apontando para o ambiente do lock
    SL-->>A: JobID, tempo e memoria
    A-->>U: validacao, manifesto e handoff
```

O Spack resolve o "o quê roda" (bibliotecas, compilador, versões); o Slurm resolve o
"onde e como roda" (partição, recursos, tempo, paralelismo). O `spack.lock` é o contrato
entre os dois: o job carrega o ambiente fixado, não reconcilia dependências no nó de
cálculo.

## Agentes de IA para HPC

Os **agentes** são perfis declarados em `.github/agents/*.agent.md`. Cada um tem
responsabilidade delimitada, ferramentas restritas e a obrigação de carregar a skill da
sua área. Eles não substituem as skills: orquestram o uso delas em tarefas de várias
etapas (especificar → implementar → ambiente → job → revisar).

As regras comuns (economia de contexto, segurança no Git, autorização para `sbatch` e
`spack install`, proibição de inventar requisito ou dado — com pergunta ao usuário quando
o pedido é inconsistente ou incompleto — e atualização do `HANDOFF.md`) ficam em
`.github/copilot-instructions.md`, para não serem repetidas em cada perfil. O catálogo
resumido e as regras de delegação ficam em `AGENTS.md`.

### Perfis disponíveis

| Arquivo | Quando usar | Ferramentas |
|---|---|---|
| `00-orquestrador-hpc` | objetivo amplo ou que cruza áreas; decompõe, delega e controla gates | leitura, busca, edição (só `HANDOFF.md`), terminal, subagentes, tarefas, web |
| `10-planejador-sdd` | requisitos, escopo, critérios de aceitação e plano incremental | leitura, busca, edição, terminal, subagentes, tarefas, web |
| `20-especialista-spack` | compilador, dependência, variante, `spack.yaml` e `spack.lock` | leitura, busca, edição, terminal, subagentes, tarefas, web |
| `30-especialista-slurm` | `sbatch.slurm`, recursos, partição, GPU, MPI e diagnóstico de job | leitura, busca, edição, terminal, subagentes, tarefas, web |
| `40-desenvolvedor` | escrever ou alterar código Python, C, C++, Shell, TensorFlow | leitura, busca, edição, terminal, subagentes, tarefas, web |
| `50-testes-validacao` | testes unitários, de integração e de aceitação; evidências | leitura, busca, edição, terminal, subagentes, tarefas, web |
| `60-documentador-tecnico` | README, documentação técnica e diagramas | leitura, busca, edição, terminal, subagentes, tarefas, web |
| `70-revisor-seguranca` | revisar código, ambiente, job ou documentação via `git diff` | leitura, busca, terminal, subagentes, tarefas, web (sem edição) |

### Fluxo de uma tarefa

```mermaid
flowchart TB
    U["Pedido do usuario"] --> O["00 Orquestrador HPC<br/>le HANDOFF e define criterios"]
    O --> Q{"Qual perfil a etapa exige?"}
    Q -->|requisitos e escopo| P["10 Planejador SDD"]
    Q -->|codigo| D["40 Desenvolvedor"]
    Q -->|ambiente| S["20 Especialista Spack"]
    Q -->|execucao| L["30 Especialista Slurm"]
    Q -->|evidencias| T["50 Testes e Validacao"]
    Q -->|documentacao| C["60 Documentador Tecnico"]
    Q -->|revisao| R["70 Revisor de Seguranca"]
    P --> E["Retorno em 5 campos<br/>resultado, arquivos, verificacoes,<br/>pendencias, proxima acao"]
    D --> E
    S --> E
    L --> E
    T --> E
    C --> E
    R --> E
    E --> G{"A acao exige<br/>aprovacao explicita?"}
    G -->|sim| A["Aguarda o usuario aprovar"]
    G -->|nao| X["Registra em HANDOFF.md<br/>e passa para a proxima etapa"]
    A --> X
```

O orquestrador entrega uma etapa por vez e convoca só o perfil necessário. Quem
implementa registra os requisitos de ambiente; quem monta o ambiente entrega o comando
de ativação; quem escreve o job parte do `spack.lock`; quem valida exige evidência;
quem revisa não altera nada.

### Gates de aprovação

Operação de impacto não passa por delegação automática: o orquestrador para e pede
autorização explícita do usuário.

```mermaid
flowchart TB
    T["Etapa do especialista"] --> G{"Operacao de impacto?"}
    G -->|nao| OK["Segue o fluxo normal"]
    G -->|sim| R["Alterar arquitetura, instalar em ambiente compartilhado,<br/>comando no cluster, sbatch ou scancel,<br/>apagar ou sobrescrever dados, config global"]
    R --> A["Pergunta ao usuario"]
    A -->|aprovado| OK
    A -->|negado| STOP["Registra a negativa no HANDOFF.md<br/>e para a etapa"]
```

### Continuidade entre sessões

A conversa anterior não é fonte de contexto. O estado vive em `HANDOFF.md`.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant C as Orquestrador
    participant E as Especialista
    participant H as HANDOFF
    U->>C: objetivo da tarefa
    C->>H: le estado, pendencias e proxima acao
    C->>E: escopo, arquivos e criterio de aceitacao
    E->>H: grava etapa concluida, validacao e proximo agente
    H-->>U: retomada na sessao seguinte
```

Regra prática: se a informação não estiver no `HANDOFF.md`, ela se perde.

### Como selecionar um agente no VS Code

1. Abra o chat do Copilot e escolha o seletor de agente no campo de mensagem.
2. Selecione `00 Orquestrador HPC` para começar; os demais aparecem na mesma lista.
3. Descreva o objetivo; o coordenador indica o próximo perfil, ou selecione-o direto.

Os perfis vivem no workspace (`.github/agents/`), então são compartilhados pelo time ao
versionar o repositório.

## Instalar as skills

**Em um projeto:** copie (ou crie um symlink de) a pasta da skill para uma destas localizações:

```
<projeto>/.github/skills/<nome-da-skill>/   # Copilot
<projeto>/.agents/skills/<nome-da-skill>/   # agentes que leem .agents/
```

**Nível de usuário** (disponível em todos os projetos):

```
~/.copilot/skills/<nome-da-skill>/
~/.agents/skills/<nome-da-skill>/
~/.claude/skills/<nome-da-skill>/
```

O agente seleciona a skill pela `description` do frontmatter — descrições devem listar os gatilhos (palavras e situações) em que a skill deve ser acionada.

**Agentes:** os perfis de `.github/agents/` são específicos deste repositório. Para levar o mesmo fluxo a outro projeto, copie `.github/agents/`, `.github/copilot-instructions.md` e `AGENTS.md` junto com as skills que eles referenciam.

## Documentação

O diretório `docs/` guarda o histórico de criação, não instruções de uso:

| Arquivo | Conteúdo |
|---|---|
| `docs/memorial-equipe-agentes-hpc.md` | prompt de criação da equipe de 8 perfis em `.github/agents/` |
| `docs/memorial-criacao-skill-spack.md` | memorial de criação da skill `spack-hpc-environment` |
| `docs/memorial-skill.md` | memorial de criação da skill `slurm-job-assistant` |
| `docs/SKILL_IMPLEMENTATION_REPORT.md` | relatório de implementação da `slurm-job-assistant` |

O estado corrente do trabalho e a próxima ação ficam em `HANDOFF.md`, não em `docs/`.

## Convenções

- Idioma: português (pt-BR) em instruções e documentação.
- `SKILL.md` é o núcleo; conteúdo volumoso vai para `references/` e é lido sob demanda.
- Skills de documentação **não inventam dados, resultados ou referências**: informações ausentes são marcadas explicitamente.
- Scripts e templates devem ser executáveis/compiláveis como estão.

## Licença

[MIT](LICENSE) © 2026 William da Silva Vianna.
