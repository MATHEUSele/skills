# Catálogo de arquiteturas

O `/setup-projeto` deve pedir uma escolha explícita de arquitetura e registrar a opção em `.agents/project.config.yml`.

Opções suportadas:

- `monolito`: uma aplicação implantável, com módulos internos bem separados.
- `monolito-modular`: uma aplicação implantável com fronteiras de domínio e dependências entre módulos controladas.
- `microservicos`: serviços implantáveis separadamente, usados quando houver necessidade real de escala, isolamento ou autonomia operacional.
- `event-driven`: componentes integrados principalmente por eventos e mensageria assíncrona.
- `serverless`: funções e serviços gerenciados, sem servidor de aplicação persistente sob responsabilidade do projeto.
- `pipeline`: etapas de processamento encadeadas, apropriada para dados, ETL/ELT e jobs reproduzíveis.

A escolha deve ser justificada em `.agents/01_system_architecture.md`, incluindo limites dos componentes, comunicação, implantação e consequências operacionais. Se o usuário não escolher uma opção, o setup deve parar e perguntar; não assumir uma arquitetura.
