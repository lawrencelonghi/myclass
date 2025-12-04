# Arquitetura do Sistema

## Diagrama de Alto Nível
```
┌─────────────┐
│   Browser   │
│  (Next.js)  │
└──────┬──────┘
       │ HTTPS
       │ (axios)
       ▼
┌─────────────┐
│  Express    │
│  API        │
│  (Node.js)  │
└──────┬──────┘
       │
       ├──────► PostgreSQL (Prisma)
       │
       ├──────► Email Service (Nodemailer)
       │
       └──────► WhatsApp API 
```

## Fluxo de Autenticação
```
1. Usuário (professor) faz login
2. Backend valida credenciais
3. Backend gera JWT token
4. Frontend armazena token
5. Frontend envia token em todas requisições
6. Middleware valida token em cada request
```

## Camadas da API
```
Request → Middleware (Auth) → Middleware (Validation) 
  → Controller → Service → Prisma → Database
    → Response
```