---
name: setup-ia
description: Prepara um repositório para agentes de IA sem exigir o setup completo do projeto. Cria ou atualiza um contexto técnico mínimo, detecta o Graphify e registra como consultar o mapa do código. Use com "/setup-ia" antes, depois ou independentemente de "/setup-projeto".
---
# /setup-ia

Prepara somente o contexto necessário para agentes navegarem pelo repositório. Esta
skill é opcional e pode ser executada antes, depois ou sem o `/setup-projeto`.

## Princípios

- Não substitua `AGENTS.md`, `.agents/` ou decisões documentadas pelo usuário.
- Não trate o `README.md` como fonte única da verdade; use-o como visão humana.
- Não instale Graphify, MCPs, plugins ou dependências sem consentimento explícito.
- Não grave tokens, chaves ou credenciais nos arquivos gerados.
- Seja idempotente: preserve blocos manuais e atualize somente a seção gerenciada pela skill.
- Se o repositório não tiver informação suficiente, registre `N/A — não identificado` em vez de inventar.

## Fluxo

1. **Inspeção.** Leia `AGENTS.md`, `CLAUDE.md`, `.agents/` quando existirem, o
   `README.md`, os manifests de dependência, a árvore de diretórios e os arquivos de
   configuração relevantes. Não leia recursivamente dependências, caches, artefatos de
   build ou dados brutos sem necessidade.
2. **Contexto mínimo.** Crie ou atualize `.agents/ai-context.md` somente se o usuário
   autorizar a criação de arquivos. O arquivo deve conter, em linguagem factual:
   - objetivo e tipo do projeto;
   - entradas, saídas e pontos de entrada identificados;
   - módulos ou serviços principais e suas fronteiras;
   - comandos confirmados de instalação, teste, lint e build;
   - regras e arquivos que o agente deve ler antes de editar;
   - limitações, integrações e riscos observados.
3. **Graphify.** Verifique se o comando `graphify` está disponível e se o projeto já
   possui uma configuração ou saída do Graphify. Se estiver disponível, execute apenas
   a operação de mapeamento documentada pelo próprio Graphify e registre o caminho da
   saída em `.agents/ai-context.md`. Se não estiver disponível, explique que o mapa não
   foi gerado e mostre o procedimento oficial de instalação, sem instalar nada sozinho.
4. **Instrução de consulta.** Acrescente ao contexto uma seção curta que diga ao agente
   para consultar o mapa antes de abrir muitos arquivos, verificar dependências e
   confirmar o impacto de alterações. O Graphify é uma fonte de navegação, não substitui
   testes, documentação ou revisão.
5. **Integração opcional.** Se `.agents/` já estiver configurado pelo `/setup-projeto`,
   faça referência ao `ai-context.md` a partir das guidelines apenas com aprovação do
   usuário. Não reescreva backlog, arquitetura ou documentos técnicos nesta skill.
6. **Validação.** Confirme que os arquivos referenciados existem, que nenhum segredo foi
   escrito e que o contexto distingue fatos verificados de lacunas. Mostre a árvore
   criada e os comandos que foram ou não executados.

## Modos

- `/setup-ia` — inspeção e preparação interativa.
- `/setup-ia --map-only` — gera ou atualiza somente o mapa do Graphify, se disponível.
- `/setup-ia --context-only` — cria ou atualiza somente `.agents/ai-context.md`.
- `/setup-ia --check` — verifica o contexto existente e informa o que está desatualizado,
  sem alterar arquivos.

Ao finalizar, informe se o Graphify foi encontrado, se o mapa foi gerado e quais arquivos
foram alterados. Nunca apresente um mapa ausente como se tivesse sido criado.
