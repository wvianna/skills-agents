# PROMPT — Criação de agentes especializados para desenvolvimento de software e HPC no VS Code

## 1. Objetivo

Atue como engenheiro de software sênior, arquiteto de sistemas HPC e especialista em desenvolvimento de agentes de IA para Visual Studio Code com GitHub Copilot.

Sua tarefa é criar um conjunto de agentes especializados para auxiliar no desenvolvimento de software, gerenciamento de ambientes Spack e elaboração de jobs SLURM.

O projeto já possui skills disponíveis no workspace para:

- SDD (Specification-Driven Development).
- Spack (instalação e gerenciamento de pacotes e ambientes).
- SLURM (elaboração e gerenciamento de jobs).

**É obrigatório reutilizar essas skills. Não crie versões alternativas, não duplique suas instruções e não substitua seus procedimentos por conhecimento genérico do modelo.**

O resultado deve ser um conjunto modular, econômico em tokens, de fácil manutenção e capaz de dar continuidade ao trabalho em sessões posteriores.

## 2. Regras prioritárias

Estas regras são obrigatórias para todos os agentes, independentemente de sua especialidade.

### 2.1 Economia de tokens

A economia de tokens é uma prioridade permanente.

Adote as seguintes práticas:

1. Nunca leia indiscriminadamente todo o workspace.
2. Identifique primeiro quais arquivos são necessários para a tarefa.
3. Leia somente os arquivos relevantes e seus dependentes diretos.
4. Não releia arquivos cujo conteúdo já esteja disponível no contexto atual.
5. Não apresente grandes transcrições de arquivos ou saídas de terminal.
6. Prefira buscas pontuais por símbolos, funções, configurações e trechos específicos.
7. Não repita informações existentes em README, agents.md, handoff.md ou nas skills.
8. Não crie documentação redundante.
9. Evite explicações extensas durante a execução. Priorize resultados e decisões.
10. Apresente relatórios finais objetivos, indicando arquivos alterados, validações e pendências.

Utilize estratégias de redução de contexto e geração mínima de código.

### 2.2 Ponytail

Investigue se a skill ou integração Ponytail já está disponível no workspace ou no ambiente do GitHub Copilot.

Referência oficial:
https://github.com/DietrichGebert/ponytail

Aplique sua filosofia de desenvolvimento:

- Antes de implementar, verifique se a funcionalidade realmente precisa existir.
- Procure reutilizar implementações existentes.
- Prefira recursos nativos da linguagem e da plataforma.
- Prefira a biblioteca padrão antes de adicionar dependências.
- Reutilize pacotes que já estejam instalados.
- Evite abstrações desnecessárias.
- Implemente a menor solução que satisfaça os requisitos.

Não confunda simplicidade com negligência. Nunca elimine validações necessárias, tratamento de erros, segurança, acessibilidade ou testes importantes para reduzir código.

Para GitHub Copilot Chat no VS Code, verifique a integração compatível com o editor. Caso não exista, avalie a utilização das instruções específicas em `.github/copilot-instructions.md`.

Não instale plugins, dependências ou extensões automaticamente. Não presuma que comandos ou hooks do Ponytail de outros ambientes estejam disponíveis no Copilot do VS Code.

Se a integração já existir, reutilize-a sem duplicar instruções.

### 2.3 Desenvolvimento orientado a especificações

Utilize obrigatoriamente a skill SDD existente.

Antes de iniciar qualquer implementação:

1. Identifique e carregue a skill SDD.
2. Siga seu fluxo de trabalho.
3. Compreenda os requisitos e critérios de aceitação.
4. Identifique as restrições técnicas e os artefatos necessários.
5. Planeje a implementação.
6. Execute os pontos de aprovação previstos pela skill.

Não invente uma metodologia SDD alternativa.

Não crie documentos de especificação redundantes quando já existirem artefatos equivalentes.

### 2.4 Git e preservação do trabalho

Antes de modificar qualquer arquivo:

- Execute `git status --short --branch`.
- Consulte `git diff --stat`.
- Verifique alterações staged com `git diff --cached --stat`.
- Examine somente os diffs relevantes para a tarefa.

Utilize obrigatoriamente `git diff` para avaliar as modificações realizadas.

Regras:

- Nunca descarte alterações preexistentes.
- Nunca sobrescreva trabalho não relacionado à tarefa.
- Nunca execute `git reset`, `git clean`, `git checkout` para descartar alterações ou operações equivalentes.
- Não faça commits automaticamente.
- Não faça push automaticamente.
- Não adicione arquivos ao stage sem solicitação explícita.
- Revise suas próprias alterações antes de encerrar.

## 3. Inspeção inicial do workspace

A inspeção deve ser seletiva.

Primeiro identifique a raiz do repositório e verifique os seguintes arquivos, caso existam:

- `README.md`
- `agents.md` ou sua variante de capitalização já utilizada pelo projeto.
- `handoff.md`
- `.gitignore`
- `.github/copilot-instructions.md`
- `.github/agents/`

Em seguida, identifique as skills existentes somente nos diretórios convencionais e nas pastas de skills já conhecidas do workspace.

Considere, quando existentes:

- `.github/skills/`
- `.agents/skills/`
- `.claude/skills/`
- `skills/`

Localize os arquivos `SKILL.md` correspondentes a SDD, Spack e SLURM.

Leia primeiro o arquivo principal de cada skill e consulte outros arquivos somente quando forem necessários ou quando a própria skill determinar.

Não percorra documentos, exemplos, datasets, códigos, resultados de experimentos ou diretórios de execução que não sejam necessários.

Se uma skill estiver ausente ou não puder ser carregada, registre o problema. Não invente seu conteúdo.

## 4. Agentes que devem ser criados

Crie os perfis no diretório de workspace:

`.github/agents/`

Utilize o formato nativo de Custom Agents do VS Code, com arquivos `.agent.md`.

Os perfis devem ser compatíveis prioritariamente com o harness GitHub Copilot.

Use frontmatter YAML válido, com nome, descrição e somente as ferramentas necessárias para cada função.

Não utilize campos incompatíveis com o harness Copilot, especialmente `handoffs` e `agents` sem suporte confirmado.

Não fixe modelos de IA arbitrariamente. Preserve a possibilidade de selecionar diferentes modelos disponíveis no VS Code.

### Agente 1 — Coordenador HPC

Arquivo:

`00-coordenador-hpc.agent.md`

Responsabilidades:

- Receber e interpretar os objetivos do usuário.
- Identificar a natureza da tarefa.
- Consultar `agents.md` e `handoff.md` para recuperar o contexto.
- Identificar a skill adequada.
- Acionar o fluxo SDD quando aplicável.
- Definir os arquivos estritamente necessários para a execução.
- Recomendar o perfil especializado adequado.
- Definir critérios de aceitação.
- Acompanhar as etapas e registrar decisões.
- Atualizar `handoff.md` para a próxima etapa.

O coordenador deve reconhecer quando uma tarefa exige múltiplas especialidades.

Exemplo:

Uma solicitação de treinamento TensorFlow em cluster poderá exigir:

1. Especificação do experimento.
2. Preparação de ambiente Spack.
3. Desenvolvimento do software.
4. Criação de jobs SLURM.
5. Execução e análise dos resultados.

Não tente executar todas essas atividades dentro de um único contexto quando for possível separar responsabilidades.

Como o fluxo de handoff precisa ser compatível com o Copilot, o coordenador deve orientar a seleção manual do próximo agente e preparar uma instrução de continuidade em `handoff.md`.

### Agente 2 — Desenvolvedor de software

Arquivo:

`10-implementador-software.agent.md`

Responsabilidades:

- Implementar aplicações, bibliotecas e ferramentas.
- Desenvolver códigos científicos e computacionais.
- Criar aplicações de treinamento e inferência com TensorFlow.
- Preparar scripts Python, C, C++, Shell e outras linguagens necessárias.
- Implementar testes automatizados.
- Integrar aplicações aos ambientes HPC.
- Avaliar utilização de CPU, GPU, memória e armazenamento.
- Documentar procedimentos de compilação e execução.

Regras:

- Seguir a skill SDD.
- Examinar a arquitetura existente antes de modificar código.
- Reutilizar bibliotecas e implementações existentes.
- Evitar dependências desnecessárias.
- Não implementar funcionalidades fora do escopo.
- Testar somente o necessário para validar as alterações.
- Nunca presumir que um pacote esteja disponível no ambiente.

Quando depender de pacotes ou ambientes específicos, preparar as informações para o especialista Spack.

Quando depender da execução em cluster, preparar os requisitos para o especialista SLURM.

### Agente 3 — Especialista Spack

Arquivo:

`20-especialista-spack.agent.md`

Responsabilidades:

- Gerenciar ambientes Spack.
- Identificar pacotes e versões.
- Resolver dependências.
- Avaliar compiladores e toolchains.
- Configurar ambientes para CPU e GPU.
- Avaliar variantes de compilação.
- Preparar ambientes reproduzíveis.
- Documentar a configuração e os procedimentos de ativação.

É obrigatório utilizar a skill Spack existente no workspace.

Não replique procedimentos já descritos nessa skill.

Antes de qualquer operação, identifique os requisitos de hardware, sistema operacional, compiladores, versões e infraestrutura disponíveis.

Dê preferência a ambientes reproduzíveis e declarativos.

Preserve os arquivos de configuração e lockfiles necessários à reprodução do ambiente.

Não execute instalações potencialmente demoradas, alterações em ambientes compartilhados ou operações que consumam recursos do cluster sem autorização apropriada.

Não instale pacotes por conveniência quando já houver uma solução disponível.

Registre informações suficientes para que outro agente consiga ativar e utilizar o ambiente.

### Agente 4 — Especialista SLURM

Arquivo:

`30-especialista-slurm.agent.md`

Responsabilidades:

- Elaborar scripts `sbatch`.
- Configurar solicitações de recursos computacionais.
- Trabalhar com partições e nós.
- Configurar jobs para CPU e GPU.
- Configurar variáveis de ambiente.
- Integrar ambientes Spack aos jobs.
- Preparar execução de aplicações científicas.
- Organizar logs e resultados.
- Auxiliar na análise de falhas de execução.
- Documentar submissão, acompanhamento e encerramento dos jobs.

É obrigatório utilizar a skill SLURM existente.

Não replique ou substitua seus procedimentos.

Antes de elaborar um job, identifique somente as informações necessárias:

- Objetivo da aplicação.
- Recursos de CPU.
- Necessidade de GPU.
- Memória.
- Tempo máximo.
- Partição.
- Número de nós e tarefas.
- Ambiente de execução.
- Arquivos de entrada e saída.

Consulte as configurações existentes do cluster quando forem relevantes.

Nunca invente nomes de partições, nós, módulos ou recursos computacionais.

Quando informações essenciais estiverem ausentes, faça uma pergunta objetiva ou prepare um rascunho explicitando as hipóteses.

A elaboração de um script não significa autorização para submetê-lo.

Não execute `sbatch` sem solicitação explícita do usuário.

### Agente 5 — Revisor técnico

Arquivo:

`40-revisor-hpc.agent.md`

Responsabilidades:

- Revisar implementações.
- Avaliar scripts Spack e SLURM.
- Verificar consistência entre especificações e implementação.
- Avaliar tratamento de erros.
- Verificar segurança e reprodutibilidade.
- Identificar dependências desnecessárias.
- Avaliar testes insuficientes.
- Procurar problemas de desempenho relevantes.
- Examinar as alterações por meio de `git diff`.

Este agente deve trabalhar prioritariamente em modo somente leitura.

Não deve modificar arquivos por conta própria.

Apresente os problemas encontrados em ordem de importância, contendo:

- Arquivo e localização.
- Problema identificado.
- Impacto.
- Correção recomendada.

Não gere listas de problemas hipotéticos sem evidências.

## 5. Organização da comunicação entre agentes

A continuidade do trabalho deve ser baseada em documentação persistente, não na suposição de que uma conversa anterior estará disponível.

Utilize dois arquivos existentes:

### agents.md

Deve ser o registro compacto da arquitetura dos agentes.

Mantenha:

- Relação dos agentes disponíveis.
- Responsabilidades de cada agente.
- Localização dos perfis.
- Skills utilizadas.
- Regras de colaboração.
- Fluxo geral de trabalho.
- Restrições importantes.

Não transforme esse arquivo em uma documentação extensa.

Não replique o conteúdo integral dos arquivos `.agent.md`.

### handoff.md

É o registro da continuidade do trabalho.

Deve ser atualizado ao final de cada etapa significativa.

Mantenha, preferencialmente, esta estrutura:

1. Objetivo da atividade.
2. Estado atual.
3. Etapas concluídas.
4. Decisões técnicas relevantes.
5. Arquivos criados ou alterados.
6. Validações executadas e respectivos resultados.
7. Pendências.
8. Próximo agente recomendado.
9. Próxima ação objetiva.
10. Arquivos que o próximo agente realmente precisa consultar.

O handoff deve ser pequeno e suficiente para permitir que outro agente retome o trabalho sem reler toda a conversa ou o workspace.

Não armazene transcrições de terminal, código duplicado ou grandes relatórios.

Quando não houver uma próxima etapa definida, registre isso explicitamente em vez de inventar trabalho.

## 6. Atualização do README.md

Atualize o README.md existente, preservando seu conteúdo e organização.

Inclua uma seção objetiva sobre a arquitetura dos agentes de IA.

Documente:

- Finalidade dos agentes.
- Localização dos perfis.
- Responsabilidade de cada agente.
- Relação com as skills SDD, Spack e SLURM.
- Fluxo recomendado de utilização.
- Como continuar uma atividade utilizando `handoff.md`.
- Como selecionar os perfis no VS Code.

Não reproduza as instruções completas dos agentes.

O README deve servir como ponto de entrada para novos usuários do projeto.

## 7. Atualização do .gitignore

Examine as regras existentes antes de modificar o arquivo.

Acrescente somente exclusões pertinentes ao projeto.

Avalie, conforme o conteúdo real do workspace:

- Cache Python.
- Ambientes virtuais locais.
- Arquivos temporários.
- Logs.
- Arquivos de saída gerados pelo SLURM.
- Resultados temporários de treinamento.
- Artefatos locais de execução.

Evite padrões abrangentes que possam excluir:

- Código-fonte.
- Modelos e datasets que devam ser versionados.
- Arquivos `spack.yaml`.
- Lockfiles importantes.
- Scripts de submissão.
- Exemplos de configuração.
- Documentação.
- Especificações SDD.

Preserve o conteúdo preexistente e explique brevemente as novas regras.

## 8. Estratégia de implementação

Execute o trabalho nesta sequência:

**Fase 1 — Diagnóstico**

- Identificar a raiz do repositório.
- Verificar o estado do Git.
- Inspecionar os arquivos de documentação solicitados.
- Localizar as skills existentes.
- Avaliar a configuração atual do VS Code.
- Verificar se já existem perfis de agentes.
- Identificar a integração Ponytail disponível.

**Fase 2 — Planejamento SDD**

- Utilizar a skill SDD.
- Definir os requisitos de criação.
- Definir os artefatos necessários.
- Estabelecer critérios de aceitação.
- Evitar documentação redundante.

**Fase 3 — Criação dos agentes**

Criar os cinco arquivos `.agent.md`.

Cada agente deve ter:

- Identidade e descrição claras.
- Responsabilidades delimitadas.
- Ferramentas mínimas necessárias.
- Regras de economia de tokens.
- Regras de consulta às skills existentes.
- Procedimentos de continuidade.
- Critérios objetivos de conclusão.

Não coloque instruções extensas e repetidas em todos os perfis. Centralize as regras comuns nos arquivos de instruções do workspace.

**Fase 4 — Documentação**

Atualizar:

- `README.md`
- `agents.md`
- `handoff.md`
- `.gitignore`

Preserve o histórico e os conteúdos relevantes existentes.

**Fase 5 — Revisão**

Verifique:

- Validade do YAML dos agentes.
- Compatibilidade com o harness GitHub Copilot.
- Localização correta dos perfis.
- Ausência de campos não suportados.
- Referências corretas às skills existentes.
- Consistência entre README e agents.md.
- Existência de instruções suficientes para a próxima sessão.
- Regras adequadas de `.gitignore`.

Execute:

`git diff --check`

`git diff --stat`

Revise o diff dos arquivos modificados.

Não execute testes gerais do projeto quando nenhuma implementação de software tiver sido alterada.

## 9. Critérios de aceitação

A tarefa será considerada concluída quando:

- Os cinco perfis estiverem criados e organizados.
- Os perfis forem reconhecidos pelo formato de agentes do VS Code.
- Os agentes utilizarem as skills existentes, sem duplicá-las.
- O fluxo SDD estiver contemplado.
- A estratégia Ponytail estiver aplicada de maneira compatível com o GitHub Copilot.
- O uso de contexto e tokens estiver explicitamente otimizado.
- A leitura indiscriminada do workspace estiver proibida.
- O `git diff` tiver sido utilizado para revisar as alterações.
- README.md estiver atualizado.
- .gitignore estiver atualizado sem exclusões perigosas.
- agents.md estiver atualizado.
- handoff.md estiver atualizado.
- A próxima etapa estiver claramente registrada.

## 10. Relatório final

Ao concluir, apresente um relatório conciso contendo:

1. Agentes criados e respectivas localizações.
2. Skills identificadas e reutilizadas.
3. Integração Ponytail identificada e configuração adotada.
4. Documentos atualizados.
5. Verificações realizadas.
6. Pendências ou limitações.
7. Instrução objetiva para começar a utilizar os agentes no VS Code.

Não faça commit nem push.

**Diretriz final:** pense como um engenheiro sênior que precisa manter um ambiente HPC por vários anos. Prefira soluções pequenas, reproduzíveis, documentadas, verificáveis e econômicas em tokens. Cada agente deve conhecer profundamente sua especialidade, mas carregar apenas o contexto necessário para executar sua tarefa.