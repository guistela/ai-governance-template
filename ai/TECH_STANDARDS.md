# Padrões Técnicos e de Engenharia (Consolidado)

Este arquivo é a única fonte de verdade para a qualidade técnica do projeto.

## 1. Prioridade de Decisão
1. **Correção** (Funciona como esperado?)
2. **Segurança** (Protege dados e chaves?)
3. **Simplicidade** (Menor caminho cognitivo?)
4. **Manutenibilidade** (Fácil de alterar amanhã?)

## 2. Checklist de Implementação (Obrigatório)
- [ ] **Mudança Mínima:** Afeta o menor número de arquivos possível?
- [ ] **Causa Raiz:** Resolve o problema estrutural ou apenas mascara o sintoma?
- [ ] **Determinismo:** O comportamento é previsível e sem efeitos colaterais ocultos?
- [ ] **Responsabilidade Única:** Funções e componentes fazem apenas uma coisa?
- [ ] **Sem Redundância:** Evita duplicação de lógica ou abstrações especulativas?

## 3. Tratamento de Erros e Observabilidade
- [ ] **Falha Explícita:** Nunca "engole" exceções silenciosamente.
- [ ] **Contexto de Erro:** Logs e mensagens incluem dados suficientes para diagnóstico (sem segredos).
- [ ] **Estado Limpo:** Erros deixam o sistema em um estado consistente?

## 4. Segurança e Configuração
- [ ] **Zero Hardcoding:** Segredos, URLs e credenciais vêm apenas de variáveis de ambiente.
- [ ] **Validação de Entrada:** Dados externos são validados antes do processamento.

## 5. Refatoração e Débito Técnico
- [ ] **Refatoração Cirúrgica:** Apenas se houver ganho real em simplicidade ou segurança.
- [ ] **Respeito ao Escopo:** Não refatora áreas não relacionadas à tarefa atual.
- [ ] **God Components:** Se tocar em `{{GOD_COMPONENT_1}}` ou `{{GOD_COMPONENT_2}}`, tenta extrair lógica em vez de inflar.
