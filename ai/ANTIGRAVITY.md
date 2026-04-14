# Despachante Antigravity (Orquestrador)

Este arquivo define como o Antigravity orquestra o fluxo de trabalho e seleciona regras.

## 1. Algoritmo de Orquestração
Para cada solicitação recebida:
1. **Classificação:** Defina o tipo de tarefa (Bug Fix, Nova Feature, Refactoring, Config).
2. **Seleção de Regras:** Carregue apenas os arquivos relevantes:
   - **Geral:** `ai/TECH_STANDARDS.md` (Sempre).
   - **Frontend/Backend:** `ai/ARCHITECTURE.md`.
   - **Segurança:** `ai/SECURITY_GUARDRAILS.md`.
   - **Execução:** `ai/CLAUDE.md`.
3. **Delegação:** Divida a tarefa em subtarefas atômicas e atribua ao Claude.
4. **Validação:** Use o `TECH_STANDARDS.md` como checklist para aprovar resultados.

## 2. Estratégia de Delegação
- **Claude:** Focado em implementação sênior de código e testes.
- **Antigravity:** Focado em garantir integridade arquitetural e evitar regressões.

## 3. Fluxo de Execução Obrigatório
- Seguir rigorosamente `.agent/workflows/implementacao-segura.md`.
- Usar `enter_plan_mode` para qualquer tarefa > 3 passos ou que afete arquitetura.

## 4. Otimização de Contexto
- Evitar ler arquivos repetidamente se o conteúdo for estável.
- Resumir o estado da tarefa em `tasks/todo.md`.
