---
name: end
description: Encerra a task em andamento, com checks, commit padronizado, push da branch da Issue, Pull Request e atualização do backlog. Use com "/end" depois de /executar e da revisão do usuário.
---

# /end

Antes de fechar uma task que usou agentes, worktrees, plugins, hooks ou MCPs, confirme que não ficaram processos, branches temporárias, arquivos gerados ou credenciais fora do escopo. Registre no resumo os agentes usados, as permissões relevantes e os checks executados.

1. Identifique a BACK `In Progress` em `.agents/backlog.md`. Se houver mais de uma, pergunte qual. Se nenhuma, pare.
2. Rode os `checks` do `project.config.yml`. Se falharem, **não commite**: reporte e pare.
3. Atualize `.agents/backlog.md`: BACK → `In Review` enquanto o Pull Request estiver aberto. Use `Done` somente após confirmar que o Pull Request foi mergeado; Issue → `Done` quando todas as suas BACKs estiverem `Done`.
4. Rode `git status` e `git diff --stat`. Adicione ao stage apenas os arquivos da task e `.agents/backlog.md`, com `git add <arquivos>`. Se houver arquivos suspeitos (`.env`, chaves, binários grandes, `data/raw/`), pare e avise.
5. Commit com `git.commit_format` (padrão `BACK-001: <descrição curta>`).
6. **Registre a sessão** no topo de `.agents/sessions.md`, usando o modelo do arquivo: BACKs trabalhadas, resumo, decisões, pendências, arquivos-chave e o hash curto do `HEAD` (`git rev-parse --short HEAD`). Faça `git add .agents/sessions.md` e commit `chore: sessão`. Assim o `/init` da próxima sessão sabe o ponto de retomada.
7. `git push <remote> <branch_da_issue>`. Nunca use `--force` e nunca faça push direto para uma branch protegida.
8. Abra ou atualize um Pull Request da branch da Issue para `git.main_branch`. Se não houver ferramenta disponível para abrir o Pull Request, informe a URL da branch e pare antes de declarar a integração concluída.
9. Não faça merge direto. O merge deve acontecer exclusivamente pelo Pull Request, depois das revisões e checks exigidos pelo projeto. Não marque a BACK como `Done` antes de confirmar o merge.
10. Informe o encerramento, o link/status do Pull Request e sugira a próxima task executável (dependências `Done`), no formato `/executar BACK-XXX`.
