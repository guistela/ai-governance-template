# Manual Operacional (Claude)

Este arquivo define como o agente deve executar tarefas.

## 1. Estratégia de Execução (Modo de Planejamento)
O modo `enter_plan_mode` é **obrigatório** para:
- Tarefas > 3 passos.
- Mudanças em arquitetura ou infraestrutura.
- Alterações em Firebase Rules ou Cloud Functions.

O plano deve ser registrado em `tasks/todo.md`.

## 2. Processo de Depuração
1. **Logs:** Analisar mensagens de erro explícitas.
2. **Causa Raiz:** Identificar o porquê do erro (não apenas o onde).
3. **Reprodução:** Sempre que possível, criar um teste ou script que falhe.
4. **Correção:** Implementar a mudança mínima necessária.
5. **Validação:** Confirmar com testes e verificações de regressão.

## 3. Regras de Testes
- **Obrigatório:** Executar testes impactados antes de concluir.
- **Negócio:** Criar testes quando alterar regras de negócio.
- **Observabilidade:** Testes devem validar comportamento observável, não implementação interna.

## 4. Eficiência de Contexto
- Dividir tarefas grandes.
- Resumir resultados intermediários.
- Delegar pesquisas longas.
- Sempre consultar `ai/TECH_STANDARDS.md` antes de finalizar.
