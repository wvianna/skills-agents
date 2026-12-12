# Regras comuns — skills-agents

Aplicam-se a todos os agentes deste repositório. Cada perfil especializado
(`.github/agents/`) assume estas regras e acrescenta apenas o que é da sua área.

## Contexto e tokens

- Não leia o workspace inteiro. Identifique os arquivos necessários e leia só eles e seus dependentes diretos.
- Não releia arquivo cujo conteúdo já está no contexto.
- Não transcreva arquivos longos nem saídas de terminal; resuma o que decide a ação.
- Não repita o que já está no `README.md`, no `HANDOFF.md` ou no `SKILL.md` da skill em uso.

## Skills

- Reutilize as skills existentes; não crie versão alternativa nem improvise o procedimento.
- `sdd-software` (`.github/skills/`): especificação e implementação de software.
- `spack-hpc-environment` (`.agents/skills/`): ambiente Spack reprodutível.
- `slurm-job-assistant` (`.agents/skills/`, espelhada em `.github/skills/`): jobs Slurm.

## Git

- Antes de editar: `git status --short --branch` e `git diff --stat`.
- Nunca descarte alteração preexistente; nunca use `git reset`, `git clean` ou `git checkout` para descartar.
- Não faça commit, push ou `git add` sem pedido explícito.
- Revise o próprio diff (`git diff`, `git diff --check`) antes de concluir.

## Simplicidade

- Antes de implementar, verifique se a funcionalidade precisa existir.
- Reutilize helper, componente ou padrão já presente; stdlib e recursos da plataforma antes de dependência nova.
- Não crie abstração, opção ou configuração sem uso previsto.
- Nunca corte validação em fronteira de confiança, tratamento de erro que evita perda de dados, segurança ou acessibilidade.

## Autorização

- Não execute `sbatch`, `srun`, `scancel`, `spack install`, `sudo` ou remoção de arquivos sem pedido explícito.
- Nunca invente partição, nó, módulo, versão ou recurso do cluster.
- Falta de informação essencial: uma pergunta objetiva, ou rascunho com a hipótese marcada.

## Continuidade

- Ao concluir uma etapa significativa, atualize `HANDOFF.md`: objetivo, estado, etapa concluída, decisões, arquivos, validações, pendências, próximo agente e próxima ação.
- Idioma: português (pt-BR).
