# HANDOFF — skills-agents

> Última atualização: **2026-12-13**
> Estado geral: 7 skills + 5 agentes em `.github/agents/`; commit `7945403` com agentes e `docs/`; working tree com a regra "não inventar / perguntar" e a exposição da skill `convert-documents-to-markdown` em `.github/skills/` (symlink) + `INSTALL.md` local.
> Sessão/agente: GitHub Copilot · Nó de trabalho: `mgt1`

## 1. Identificação

- Repositório: `skills-agents` — https://github.com/wvianna/skills-agents
- Diretório local: `/home/william.vianna/spack/env-skill`
- Branch: `master` (HEAD `7945403`, 1 commit à frente de `origin/master`)
- Responsável: William da Silva Vianna

## 2. Objetivo do usuário

Manter uma coleção de skills de agentes (Copilot/Claude Code) organizada, documentada e licenciada.

## 3. Requisitos originais

| ID | Requisito | Status |
|---|---|---|
| R-001 | Criar `.gitignore` adequado ao conteúdo do repo | CONCLUÍDO |
| R-002 | Criar `README.md` descrevendo estrutura e skills | CONCLUÍDO |
| R-003 | Definir licença MIT | CONCLUÍDO |
| R-004 | Documentar a diferença entre `.github/` e `.agents/` | CONCLUÍDO (no README) |
| R-005 | Proibir agentes de inventar requisito/dado; perguntar ao usuário se o pedido for inconsistente ou incompleto | CONCLUÍDO (seção "Não inventar: perguntar" em `copilot-instructions.md` + regra em cada agente) |
| R-006 | Instalar no repo a skill `firecrawl/anydoc` (`convert-documents-to-markdown`) com instruções de instalação dos conversores | CONCLUÍDO — `SKILL.md` local já era idêntico ao upstream (verificado por `diff`) + linha local de ponteiro; novo symlink em `.github/skills/` e `INSTALL.md` local com as vias npx/npm/PyPI/cargo e fallback `pandoc`/`libreoffice` |

## 4. Estrutura do repositório

```
.github/skills/   # 4 skills + symlink slurm-job-assistant
                  #   sdd-software, artigo-cientifico-latex,
                  #   monografia-engenharia-latex, ai-prompt-engineering-safety-review
.agents/skills/   # 3 skills: spack-hpc-environment, convert-documents-to-markdown,
                  #             slurm-job-assistant
.github/agents/   # 5 perfis: 00 coordenador, 10 implementador, 20 Spack, 30 Slurm, 40 revisor
.github/copilot-instructions.md   # regras comuns dos agentes
docs/             # memoriais de criação e relatório de implementação
images/           # QR code usado no README
```

Formato: cada skill é uma pasta com `SKILL.md` (frontmatter `name` + `description`) e, opcionalmente, `references/`, `rules/`, `templates/`, `workflows/`, `scripts/`, `profiles/`.

## 5. Arquivos criados nesta sessão

| Arquivo | Papel |
|---|---|
| `.gitignore` | ignora lixo de SO/editor, `.copilot/`, `.claude/`, artefatos LaTeX, `__pycache__`, `node_modules`, restos de build Spack |
| `README.md` | propósito, estrutura, comparação `.github/` vs `.agents/`, tabelas das skills, instalação (projeto e usuário), agentes de HPC com diagramas, documentação interna, convenções, licença |
| `LICENSE` | texto MIT, copyright 2026 William da Silva Vianna |
| `HANDOFF.md` | este arquivo |
| `.agents/skills/slurm-job-assistant/` | skill de jobs Slurm (41 arquivos) |
| `.github/skills/slurm-job-assistant` | symlink para a skill em `.agents/` |
| `docs/memorial-skill.md` | especificação da skill (não commitado) |
| `docs/SKILL_IMPLEMENTATION_REPORT.md` | relatório de implementação |

## 6. Pendências

| ID | Pendência | Observação |
|---|---|---|
| P-001 | Commitar `README.md`, `HANDOFF.md`, `copilot-instructions.md`, os 5 agentes, o symlink de `convert-documents-to-markdown` e o `INSTALL.md` | alterações pendentes no working tree |
| P-002 | Enviar o commit (`git push`) | `master` está 1 commit à frente de `origin/master` |
| P-003 | Adicionar cabeçalho de licença nos `SKILL.md` | opcional, não solicitado |
| P-004 | Definir licença dos templates de terceiros, se houver | não verificada a origem de cada skill |
| P-005 | Executar os 11 cenários de `tests/scenarios/` | comportamento agêntico; nenhum executado |
| P-006 | Preencher perfil real em `profiles/` | depende de descoberta read-only autorizada |
| P-007 | Validar `sbatch --test-only` com autorização | Gate A5 |
| P-008 | Confirmar os 5 agentes no seletor do VS Code | `.github/agents/*.agent.md`; frontmatter validado por `yaml.safe_load` |
| P-009 | Registrar a arquitetura dos agentes em `agents.md` | CONCLUÍDO no README, seção "Agentes de IA para HPC"; não há `agents.md` separado |

## 7. Notas para quem continuar

- Não existe `package.json`, Makefile ou CI — é repositório de conteúdo (Markdown + scripts shell), sem build.
- Os scripts em `.agents/skills/spack-hpc-environment/scripts/` não foram executados/validados nesta sessão.
- A divisão `.github/` vs `.agents/` é apenas de **onde o cliente procura**: mesma skill precisa ser duplicada ou linkada para ser visível nos dois.
- `slurm-job-assistant` é canônica em `.agents/skills/` e exposta por symlink em `.github/skills/`.
- Tutorial de referência clonado em `~/spack/tutorial-slurm-benchmarks-cpuXgpu` (fora do repo); o `AGENTS.md` dele trata de ESP8266, não do tutorial Slurm.
- Os testes da skill usam `mktemp` e não escrevem no repositório.
- Idioma do repositório: português (pt-BR).
- Agentes: `.github/agents/` (00 coordenador, 10 implementador, 20 Spack, 30 Slurm, 40 revisor).
- Regras comuns dos agentes: `.github/copilot-instructions.md`; não duplicar nos perfis.
- Arquitetura e diagramas dos agentes: README, seção "Agentes de IA para HPC".
- `convert-documents-to-markdown`: `SKILL.md` é o upstream `firecrawl/anydoc` **mais uma linha local** apontando `INSTALL.md` (re-aplicar após resync com o upstream); `INSTALL.md` é local (instruções de conversor). Exposição ao Copilot por symlink, igual a `slurm-job-assistant`. Nenhum conversor foi instalado nem executado nesta sessão; a máquina já tem Node v26, `pandoc` e `libreoffice`.

## 8. Verificação rápida do estado

```bash
git status --short
git log --oneline -3
ls -l .github/skills
```
