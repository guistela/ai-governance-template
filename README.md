# AI Agent Governance Framework

Este repositório contém um framework de governança projetado para otimizar a interação com agentes de IA (como **Antigravity**, **Claude Code**, **Codex**, etc.). O objetivo central é maximizar a eficiência técnica, reduzir o consumo de tokens e garantir a consistência arquitetural através de uma "constituição" centralizada para IAs.

## 🚀 O Problema que Resolvemos

Agentes de IA tendem a gastar tokens desnecessários com:
1.  **Ambiguidade:** Tentando adivinhar padrões de projeto.
2.  **Contexto Excessivo:** Lendo arquivos inteiros ou documentação irrelevante.
3.  **Ciclos de Erro:** Corrigindo bugs sem entender a causa raiz ou os padrões de segurança.

Este framework elimina esses gargalos fornecendo diretrizes explícitas que a IA consome em milissegundos.

## 📁 Estrutura do Framework

### 1. O Diretório `/ai` (A Constituição)
O "mapa de conhecimento" que define como a IA deve pensar e agir:
- **`MANIFESTO.md`**: Filosofia geral e guia de navegação para a IA.
- **`ANTIGRAVITY.md`**: Regras para o Orquestrador (despacho de tarefas e seleção de contexto).
- **`CLAUDE.md`**: Manual operacional para o executor (estratégia de debug e plano de ação).
- **`TECH_STANDARDS.md`**: O "Núcleo de Qualidade" (prioridade de decisão e checklists).
- **`ARCHITECTURE.md`**: Guardrails estruturais e padrões proibidos.
- **`SECURITY_GUARDRAILS.md`**: Proteção contra vazamentos e validação de entradas.
- **`DEPENDENCY_POLICY.md`**: Regras rígidas para adição de novas bibliotecas.

### 2. O Diretório `.agent` (O Contexto)
- **`rules/project-context.md`**: Injeção de contexto local (Stack, God Components, Regras de Ouro).
- **`workflows/implementacao-segura.md`**: O passo a passo obrigatório (Reproduzir -> Planejar -> Agir -> Validar).

## 🛠️ Como Usar

1.  **Clone este bundle** na raiz do seu projeto.
2.  **Preencha os placeholders** `{{PROJECT_NAME}}`, `{{TECH_STACK}}`, etc., no arquivo `.agent/rules/project-context.md`.
3.  **Instrua seu Agente** a ler o arquivo `ai/MANIFESTO.md` no início de cada sessão.
    - *Exemplo de prompt:* "Analise `ai/MANIFESTO.md` e siga as diretrizes de governança deste projeto."

## 🧠 Benefícios Técnicos

- **Eficiência de Tokens:** A IA carrega apenas o contexto necessário para a tarefa atual.
- **Implementação Cirúrgica:** Foco em mudanças mínimas e prevenção de "God Components".
- **Zero Falhas Silenciosas:** Exigência de logs claros e tratamento de erros explícito.
- **Consistência entre Agentes:** Diferentes IAs seguem o mesmo padrão técnico, evitando conflitos de estilo.

---
Desenvolvido para engenheiros que buscam escalar o desenvolvimento assistido por IA sem perder o controle da qualidade técnica.
