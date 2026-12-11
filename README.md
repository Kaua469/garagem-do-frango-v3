# Garagem do Frango | Sistema comercial

> Plataforma de pedidos e gestão comercial desenvolvida pela Kadron Tech.

![React](https://img.shields.io/badge/React-18-20232A?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Banco_de_dados-4169E1?logo=postgresql)

## Visão geral

Aplicação com frontend e API independentes, voltada a produtos, pedidos, gestão administrativa e notificações em tempo real.

## Arquitetura

| Diretório | Tecnologia e função |
| --- | --- |
| `frontend/` | React, Vite, interface e painel |
| `backend/` | Node.js, Express, Socket.IO e autenticação JWT |
| `backend/database.sql` | Estrutura PostgreSQL |
| `backend/.env.example` | Modelo de configuração do servidor |
| `frontend/.env.example` | Modelo de configuração do cliente |

## Configuração local

Use um banco PostgreSQL de desenvolvimento isolado. Revise o SQL e o procedimento de criação de conta administrativa antes da inicialização; não execute o script diretamente em produção.

Servidor:

```bash
cd backend
cp .env.example .env
npm ci
npm run dev
```

Preencha localmente `DATABASE_URL`, `JWT_SECRET`, `FRONTEND_URL` e, quando necessário, `BLOB_READ_WRITE_TOKEN`. Use um segredo JWT forte e exclusivo.

Em outro terminal:

```bash
cd frontend
cp .env.example .env
npm ci
npm run dev
```

Configure `VITE_API_URL` e `VITE_SOCKET_URL` para o backend de desenvolvimento. Variáveis Vite são públicas no navegador; nunca coloque segredos nelas.

## Publicação e validação

O frontend possui configuração Vercel e o backend possui configuração PM2. Confirme a infraestrutura efetivamente utilizada antes de publicar. Para validar o frontend, execute `npm run build` no diretório correspondente. Teste autenticação, autorização, pedidos, notificações e conexão ao banco em ambiente isolado.

O acesso administrativo deve ser provisionado por responsável autorizado. Não compartilhe credenciais iniciais ou detalhes de acesso restrito em documentação pública.

## Fluxo de desenvolvimento

- `main`: versão estável; não envie alterações diretamente sem revisão.
- `review/*` ou `feature/*`: desenvolvimento e revisão isolados.
- Antes de integrar, confira o diff, valide o ambiente de testes e a configuração de publicação.

## Segurança

Não versione credenciais, arquivos de ambiente reais ou dados de clientes. Consulte [SECURITY.md](SECURITY.md) para orientações de manutenção.

---

**Kadron Tech · Soluções Tecnológicas**
