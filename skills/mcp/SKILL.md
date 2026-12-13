---
name: mcp
description: Seleciona, configura e valida servidores MCP com descoberta, escopo mínimo, autenticação, transporte, testes e documentação. Use com "/mcp <necessidade>".
---

# /mcp <necessidade>

Use MCP como camada de ferramentas e dados para agentes, não como substituto de orquestração, testes ou controle de acesso.

## 1. Especificação da necessidade

Defina antes de escolher um servidor:

- ferramenta ou recurso necessário;
- operações somente leitura e operações com efeito colateral;
- host e ambiente de execução;
- transporte (`stdio` ou HTTP);
- autenticação e origem dos tokens;
- limites de tempo, tamanho e frequência;
- critérios de sucesso e fallback sem MCP.

## 2. Seleção e auditoria

Prefira, nesta ordem:

1. servidor oficial do fornecedor;
2. implementação mantida pelo projeto original;
3. servidor comunitário auditado e com release verificável;
4. catálogo comunitário apenas para descoberta.

Antes de instalar, use `/auditar-agente` e leia o código, manifest, dependências, permissões, hooks e documentação do servidor. Nunca trate um registro ou marketplace como auditoria de segurança.

## 3. Configuração mínima

- Conceda somente as ferramentas necessárias.
- Prefira credenciais somente leitura e escopos mínimos.
- Não grave tokens em `SKILL.md`, manifests ou commits.
- Restrinja diretórios, URLs, comandos e bancos permitidos.
- Use timeouts explícitos e trate indisponibilidade do servidor.
- Separe configuração local, CI e produção.
- Fixe versão ou commit quando o comportamento for crítico.

## 4. Validação

Teste:

1. inicialização e autenticação;
2. schema de cada ferramenta;
3. entradas inválidas e limites;
4. timeout, falha de rede e resposta parcial;
5. operação destrutiva com aprovação explícita;
6. logs sem segredos ou PII;
7. funcionamento nos hosts declarados.

Documente servidor, versão, transporte, ferramentas habilitadas, permissões, riscos, checks e procedimento de remoção. MCP conecta agentes; a coordenação continua em `/orquestrar` ou no runtime escolhido.
