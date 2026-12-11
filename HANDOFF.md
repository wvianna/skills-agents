# HANDOFF — skills-agents

> Última atualização: **2026-12-11 11:05**
> Estado geral: repositório apenas com skills; documentação básica recém-criada e ainda **não commitada**.
> Sessão/agente: GitHub Copilot · Nó de trabalho: `vaio`

## 1. Identificação

- Repositório: `skills-agents` — https://github.com/wvianna/skills-agents
- Diretório local: `/home/william/git/skills-agents`
- Branch: `master` (1 commit: `ce3585d primeiro commit`)
- Responsável: William da Silva Vianna

## 2. Objetivo do usuário

Manter uma coleção de skills de agentes (Copilot/Claude Code) organizada, documentada e licenciada.

## 3. Requisitos originais

| ID | Requisito | Status |
|---|---|---|
| R-001 | Criar `.gitignore` adequado ao conteúdo do repo | CONCLUÍDO (não commitado) |
| R-002 | Criar `README.md` descrevendo estrutura e skills | CONCLUÍDO (não commitado) |
| R-003 | Definir licença MIT | CONCLUÍDO (não commitado) |
| R-004 | Documentar a diferença entre `.github/` e `.agents/` | CONCLUÍDO (no README) |

## 4. Estrutura do repositório

```
.github/skills/   # 4 skills: sdd-software, artigo-cientifico-latex,
                  #             monografia-engenharia-latex,
                  #             ai-prompt-engineering-safety-review
.agents/skills/   # 2 skills: spack-hpc-environment, convert-documents-to-markdown
```

Formato: cada skill é uma pasta com `SKILL.md` (frontmatter `name` + `description`) e, opcionalmente, `references/`, `rules/`, `templates/`, `workflows/`, `scripts/`, `profiles/`.

## 5. Arquivos criados nesta sessão

| Arquivo | Papel |
|---|---|
| `.gitignore` | ignora lixo de SO/editor, `.copilot/`, `.claude/`, artefatos LaTeX, `__pycache__`, `node_modules`, restos de build Spack |
| `README.md` | propósito, estrutura, comparação `.github/` vs `.agents/`, tabela das 6 skills, como instalar (projeto e usuário), convenções, licença |
| `LICENSE` | texto MIT, copyright 2026 William da Silva Vianna |
| `HANDOFF.md` | este arquivo |

## 6. Pendências

| ID | Pendência | Observação |
|---|---|---|
| P-001 | `git add` + commit dos 4 arquivos | `git status` mostra `?? .gitignore`, `?? LICENSE`, `?? README.md`, `?? HANDOFF.md` |
| P-002 | Enviar o commit (`git push`) | branch `master` está sincronizada com `origin/master` antes do commit |
| P-003 | Adicionar cabeçalho de licença nos `SKILL.md` | opcional, não solicitado |
| P-004 | Definir licença dos templates de terceiros, se houver | não verificada a origem de cada skill |

## 7. Notas para quem continuar

- Não existe `package.json`, Makefile ou CI — é repositório de conteúdo (Markdown + scripts shell), sem build.
- Os scripts em `.agents/skills/spack-hpc-environment/scripts/` não foram executados/validados nesta sessão.
- A divisão `.github/` vs `.agents/` é apenas de **onde o cliente procura**: mesma skill precisa ser duplicada ou linkada para ser visível nos dois.
- Idioma do repositório: português (pt-BR).

## 8. Verificação rápida do estado

```bash
git status --short
git log --oneline -3
```
