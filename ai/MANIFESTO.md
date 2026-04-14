# Manifesto de Governança IA

Este repositório utiliza o sistema Antigravity para orquestração de IAs.

## 1. Agentes
- **Antigravity:** Orquestrador (`ai/ANTIGRAVITY.md`).
- **Claude:** Executor Sênior (`ai/CLAUDE.md`).

## 2. Regras de Ouro
1. **Sempre** consulte `ai/TECH_STANDARDS.md` para qualquer mudança de código.
2. **Nunca** permita falhas silenciosas.
3. **Respeite** o workflow em `.agent/workflows/implementacao-segura.md`.

## 3. Diretório /ai (Mapa de Conhecimento)
- `ANTIGRAVITY.md`: Orquestração e despacho de tarefas.
- `CLAUDE.md`: Procedimentos operacionais e ferramentas.
- `TECH_STANDARDS.md`: Núcleo de qualidade (Padrões de Engenharia e Código).
- `ARCHITECTURE.md`: Visão técnica e estrutural do projeto.
- `SECURITY_GUARDRAILS.md`: Proteção contra vazamentos e acessos indevidos.
- `DEPENDENCY_POLICY.md`: Gestão de bibliotecas e versões.

## 4. Contexto Local
Sempre leia `.agent/rules/project-context.md` para entender a stack e os desafios locais (ex: God Components).
