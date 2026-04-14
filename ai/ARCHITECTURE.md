# Arquitetura do Projeto

## Objetivo

Este arquivo define as guardrails arquiteturais do projeto.

## O que deve constar aqui no projeto real

- stack oficial
- camadas e responsabilidades
- padrões preferidos
- padrões proibidos
- estratégia de autenticação
- estratégia de configuração
- estratégia de observabilidade
- convenções de integração externa

## Regras arquiteturais

- Não misturar regra de negócio com código de transporte
- Não acessar serviços externos diretamente da camada de apresentação
- Não criar novas abstrações sem necessidade comprovada
- Reutilizar padrões existentes antes de introduzir novos
- Evitar acoplamento entre módulos que deveriam ser independentes

## Decisão de mudança

Antes de alterar arquitetura, o agente deve explicar:
- por que a mudança é necessária
- quais alternativas foram consideradas
- quais impactos colaterais existem
