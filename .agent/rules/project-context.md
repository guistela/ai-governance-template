# Contexto do Projeto - {{PROJECT_NAME}}

Este arquivo fornece o contexto essencial para todos os agentes de IA que operam neste repositório.

## Visão Geral
O **{{PROJECT_NAME}}** é uma plataforma de {{PROJECT_DESCRIPTION}} para {{ORGANIZATION_NAME}}. O sistema gerencia {{CORE_DOMAIN_OBJECTS}} e {{BUSINESS_PROCESSES}}.

## Stack Tecnológica
- **Frontend:** {{TECH_STACK_FRONTEND}}.
- **Backend/DB:** {{TECH_STACK_BACKEND}}.
- **Ambiente:** Node.js, npm.

## Estrutura de Governança (IA)
- Diretório `/ai/`: Contém a "constituição" técnica do projeto (`TECH_STANDARDS.md`, `ARCHITECTURE.md`, etc.).
- Agente Antigravity: Atua como orquestrador sênior, delegando tarefas e garantindo a integridade do fluxo.
- Agente Claude: Focado em implementação de engenharia de software sênior.

## Regras de Ouro
1. **Falhas Silenciosas:** Inaceitáveis. Logs devem ser claros e erros significativos.
2. **Qualidade:** Siga rigorosamente o `ai/TECH_STANDARDS.md`.
3. **Padrão de God Components:** O projeto possui componentes massivos (`{{GOD_COMPONENT_1}}`, `{{GOD_COMPONENT_2}}`). Evite aumentar sua complexidade e, sempre que possível, extraia lógica para componentes menores ou hooks.
4. **Segurança:** Nunca exponha segredos ou dados sensíveis. Siga o `ai/SECURITY_GUARDRAILS.md`.

## Workflow de Implementação
Sempre siga o fluxo definido em `.agent/workflows/implementacao-segura.md`.
