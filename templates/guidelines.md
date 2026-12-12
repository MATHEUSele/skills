# Guidelines do projeto

Estas orientações complementam as regras core e devem ser consultadas antes de qualquer alteração.

## Objetivo e escopo

- Mantenha cada mudança ligada a uma Issue e a uma BACK do backlog.
- Faça a menor alteração que resolva o problema e evite refatorações fora do escopo.
- Registre decisões que afetem arquitetura, dados, segurança, custo ou operação nos documentos de `.agents/`.

## Implementação

- Siga a arquitetura escolhida em `.agents/project.config.yml` e descrita em `.agents/01_system_architecture.md`.
- Preserve padrões, interfaces e convenções já existentes.
- Não adicione dependências, serviços ou integrações sem justificar a necessidade.
- Nunca inclua segredos, dados pessoais ou artefatos de produção no repositório.

## Qualidade

- Escreva ou atualize testes para mudanças de comportamento quando houver suíte de testes.
- Execute os comandos de `checks` antes de encerrar uma BACK.
- Atualize a documentação quando a mudança alterar contratos, configuração, operação ou decisões arquiteturais.

## Entrega

- Revise o diff e faça stage somente dos arquivos da tarefa.
- Use commits pequenos e descritivos no formato configurado.
- Entregue toda alteração por Pull Request; aguarde revisão e checks antes do merge.

## Pendências

- Registre aqui convenções específicas do projeto, decisões em aberto e riscos conhecidos.
- Se uma informação necessária não estiver definida, pare e peça uma decisão em vez de inventar um padrão.
