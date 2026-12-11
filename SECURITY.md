# Segurança | Kadron Tech

## Comunicação de vulnerabilidades

Comunique problemas de segurança de forma privada ao responsável pelo projeto. Não publique credenciais, dados pessoais ou detalhes exploráveis em issues públicas.

## Checklist de revisão

- Trocar imediatamente credenciais administrativas iniciais caso estejam em uso; revogar sessões e rotacionar segredos eventualmente expostos.
- O seed SQL ainda cria uma conta padrão: substituir por provisionamento individual seguro e validar primeiro acesso em banco de teste antes de aplicar.
- Remover credenciais do histórico público mediante procedimento coordenado; apagar do README não elimina commits antigos.
- Validar autorização no backend (não confiar em rota obscura), CORS, JWT, upload e limites de requisições.
- Auditar dependências em backend e frontend e validar builds com dados fictícios.

## Publicação

As mudanças devem passar por revisão e testes em ambiente isolado antes de integrar à branch `main`. Não usar dados ou segredos de produção em ambientes de preview. Este documento não certifica a segurança do sistema.
