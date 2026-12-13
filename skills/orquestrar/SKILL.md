---
name: orquestrar
description: Planeja e coordena trabalho paralelo entre agentes, subagentes e worktrees com escopo, dependências, limites e revisão. Use com "/orquestrar" ou quando uma task puder ser dividida entre múltiplos agentes.
---

# /orquestrar <objetivo>

Use esta skill para decompor uma entrega em unidades independentes e coordenar agentes sem criar conflitos ou fan-out desnecessário.

## 1. Diagnóstico

Antes de delegar:

1. Leia `AGENTS.md`, `.agents/project.config.yml`, os documentos técnicos relevantes e `.agents/backlog.md`.
2. Defina o resultado final, os critérios de aceite e o que não faz parte do escopo.
3. Identifique arquivos, módulos, ferramentas, credenciais e checks envolvidos.
4. Decida se a tarefa realmente se beneficia de paralelismo. Tarefas pequenas ou fortemente acopladas devem permanecer com um único agente.

## 2. Plano de delegação

Para cada agente, registre:

- objetivo único e verificável;
- arquivos permitidos para leitura e escrita;
- dependências e ordem de execução;
- modelo, skills e ferramentas necessárias;
- limite de tempo, tentativas e profundidade de subagentes;
- evidência exigida na entrega.

Prefira worktree ou branch isolada por agente. Nunca permita que dois agentes editem o mesmo arquivo simultaneamente sem uma etapa explícita de integração.

## 3. Execução segura

- Comece com pesquisa, planejamento ou revisão em paralelo; implemente depois que as interfaces estiverem claras.
- Limite o fan-out. Como padrão, use no máximo 3–5 agentes e nenhum subagente aninhado sem justificativa.
- Dê a cada agente somente o contexto necessário; não replique segredos ou prompts internos.
- Restrinja shell, filesystem, rede e MCPs ao mínimo necessário.
- Pare e replaneje se houver conflito de escopo, falha repetida, custo inesperado ou divergência de requisitos.

## 4. Integração e verificação

1. Colete o resultado de cada agente com arquivos alterados, comandos executados, falhas e suposições.
2. Faça uma revisão independente por outro agente ou em uma nova sessão.
3. Integre mudanças por ordem de dependência, resolvendo conflitos manualmente e preservando a intenção documentada.
4. Rode todos os `checks` de `.agents/project.config.yml` após a integração.
5. Apresente um mapa final: agente → escopo → resultado → evidência → pendência.

Subagentes aumentam capacidade, mas não substituem revisão humana, testes nem controle de permissões.
