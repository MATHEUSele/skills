---
name: portabilidade
description: Cria e adapta skills, regras e workflows para Claude Code, Cursor, Antigravity, Gemini CLI e Codex sem misturar APIs específicas. Use com "/portabilidade" ao compartilhar automações entre agentes.
---

# /portabilidade

Use esta skill para manter uma fonte comum e gerar adaptações específicas por host.

## 1. Separe as camadas

Mantenha no núcleo compartilhado:

- objetivo e critérios de aceite;
- regras de segurança;
- fluxo de trabalho;
- contratos de entrada e saída;
- comandos conceituais e checks;
- referências e exemplos neutros.

Coloque em adaptadores:

- comandos slash;
- nomes de ferramentas;
- hooks;
- manifests;
- permissões;
- caminhos de configuração;
- sintaxe específica do host.

## 2. Formato de skill

Prefira uma pasta com:

```text
nome-da-skill/
├── SKILL.md
├── scripts/       # somente se necessário
├── references/    # documentação complementar
└── assets/        # somente se necessário
```

Use frontmatter simples (`name` e `description`), instruções claras e scripts portáveis. Não presuma que hooks, subagentes ou ferramentas de um host existam em outro.

## 3. Matriz de compatibilidade

Para cada skill, registre:

| Capacidade | Claude | Cursor | Antigravity | Gemini | Codex |
|---|---|---|---|---|---|

Marque `nativo`, `adaptado`, `manual` ou `indisponível`. Teste pelo menos o caminho principal e o comportamento quando uma ferramenta não existir.

## 4. Regras de implementação

- Use `AGENTS.md` e documentação comum para princípios do projeto.
- Use `CLAUDE.md`, `.cursor/rules/`, `.agents/` e equivalentes apenas como adaptadores.
- Use MCP para integração de ferramentas; mantenha a configuração separada por host.
- Não copie credenciais, políticas ou permissões entre hosts sem revisar.
- Fixe versões e documente divergências conhecidas.

Entregue os arquivos compartilhados, os adaptadores, a matriz atualizada e as limitações observadas. Portabilidade significa comportamento verificável, não apenas arquivos com o mesmo nome.
