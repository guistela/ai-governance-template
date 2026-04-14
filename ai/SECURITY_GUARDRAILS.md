# Regras de Segurança para Agentes

Agentes nunca devem:
- expor segredos ou tokens
- registrar credenciais em logs
- desabilitar autenticação
- ignorar validações de autorização
- introduzir dependências inseguras

# Entrada não confiável

Toda entrada externa deve ser tratada como não confiável.

Validar sempre:
- dados de usuário
- parâmetros de API
- conteúdo de arquivos

# Dependências

Novas dependências devem ser avaliadas quanto a:
- manutenção
- histórico de vulnerabilidades
- necessidade real
