---
name: auditar-agente
description: Audita skills, plugins, agentes, hooks e servidores MCP antes da instalação ou execução, avaliando origem, permissões, código executável e riscos. Use com "/auditar-agente <caminho ou URL>".
---

# /auditar-agente <caminho ou URL>

Faça uma auditoria somente leitura antes de instalar ou executar qualquer componente de terceiros.

## 1. Identidade e manutenção

Verifique e registre:

- URL canônica e organização proprietária;
- licença, versão, release e atividade recente;
- mantenedores, contributors e histórico de mudanças;
- issues e advisories de segurança;
- compatibilidade declarada com Claude Code, Cursor, Antigravity, Gemini CLI, Codex ou outro host.

Popularidade e estrelas são sinais de interesse, não selo de segurança.

## 2. Superfície executável

Leia antes de instalar:

- `SKILL.md`, `README.md` e manifests;
- `plugin.json`, `.cursor-plugin/plugin.json` ou equivalentes;
- hooks e scripts de `scripts/`, `bin/` e `hooks/`;
- dependências e comandos de instalação;
- `.mcp.json`, `mcp.json` e configurações de agentes.

Procure por shell arbitrário, download dinâmico, telemetria, exfiltração, alteração de configurações, acesso a tokens, escrita fora do workspace e chamadas de rede não explicadas.

## 3. Permissões e isolamento

Classifique cada acesso como necessário, opcional ou excessivo:

- filesystem;
- shell/processos;
- rede e URLs;
- GitHub, cloud, banco e APIs;
- segredos e variáveis de ambiente;
- escrita em produção;
- execução automática por hook ou evento.

Prefira sandbox, worktree, credenciais somente leitura, allowlists e versões fixadas por tag ou commit.

## 4. Veredito

Entregue:

| Item | Evidência | Risco | Ação |
|---|---|---|---|

Use um dos vereditos: `APROVADO`, `APROVADO COM RESTRIÇÕES` ou `REJEITADO`.

Rejeite se houver código ofuscado, origem não verificável, segredo hardcoded, permissão incompatível com o objetivo ou comportamento executável sem justificativa. Nunca instale o componente durante a auditoria.
