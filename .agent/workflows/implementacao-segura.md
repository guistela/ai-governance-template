# Workflow de Implementação Segura

Este workflow deve ser seguido rigorosamente para todas as mudanças de código no projeto.

## Fases do Fluxo

### 1. Pesquisa e Reprodução
- Pesquisar o contexto no codebase (`grep`, `glob`, `read_file`).
- Para bugs: **Sempre** reproduzir o problema primeiro (script ou teste unitário).
- Validar se a solução proposta respeita o `ai/ARCHITECTURE.md`.

### 2. Estratégia e Planejamento
- Usar `enter_plan_mode` para tarefas complexas.
- Definir as alterações mínimas necessárias (`Princípio de Mudança Mínima`).
- Listar dependências e potenciais efeitos colaterais.
- Identificar os "God Components" envolvidos.

### 3. Implementação Cirúrgica
- Codificar seguindo os `CODING_STANDARDS.md`.
- Tratar erros explicitamente (`Falhas Silenciosas são Proibidas`).
- Adicionar logs significativos para depuração.
- Garantir que segredos estão em variáveis de ambiente.

### 4. Validação e Testes
- Executar testes existentes (`npm test`, `vitest`).
- Criar novos testes para validar o comportamento alterado.
- Validar regressões em módulos dependentes.
- Não considerar concluído sem evidências de funcionamento.

### 5. Finalização
- Verificar se o código atende aos critérios do `ai/CLAUDE.md`.
- Garantir que a documentação foi atualizada (se aplicável).
- Propor um commit message claro (preferencialmente focado no "porquê").

## Critérios de Aceitação
- Zero falhas silenciosas detectadas.
- Cobertura de testes mantida ou aumentada.
- Alinhamento com os princípios de senioridade técnica.
