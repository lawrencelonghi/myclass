# Myclass 🎓

Sistema completo de gerenciamento de aulas para professores particulares.

## 📋 Sobre o Projeto

**Myclass** é uma aplicação web moderna que permite professores particulares organizarem suas aulas de forma eficiente, gerenciarem informações detalhadas de alunos e automatizarem a comunicação com responsáveis através de mensagens personalizadas.

### Problema que resolve

Professores particulares frequentemente enfrentam dificuldades para:
- Manter registro organizado de múltiplos alunos
- Lembrar o que foi ensinado em cada aula
- Comunicar progresso aos responsáveis de forma consistente

**Myclass centraliza tudo em uma única plataforma.**

## ✨ Funcionalidades

### MVP (Versão 1.0)

- 🔐 **Autenticação Segura**
  - Registro e login de professores
  - Autenticação JWT
  - Recuperação de senha

- 👥 **Gestão de Alunos**
  - Cadastro completo com dados de contato
  - Informações de responsáveis
  - Endereço para aulas presenciais
  - Link para aulas onlines
  - Duração personalizada por aluno
  - Suporte para aulas online e presenciais

- 📚 **Registro de Aulas**
  - Resumo detalhado do conteúdo trabalhado
  - Tarefas e material de estudo para a semana
  - Histórico completo por aluno
  - Status de aula (agendada/realizada/cancelada)

- 📱 **Comunicação Automatizada**
  - Geração automática de mensagens personalizadas
  - Export para WhatsApp
  - Envio de email
  - Preview antes de enviar
  - Copy to clipboard

- 📊 **Dashboard**
  - Visão geral de todos os alunos
  - Agenda de aulas

### 🚀 Roadmap Futuro

- 📅 Calendário interativo de aulas
- 💰 Sistema de pagamentos e faturas
- 📈 Relatórios e analytics
- 🔔 Notificações automáticas
- 📱 Aplicativo mobile
- 🌍 Suporte multilíngue
- 📄 Exportação de relatórios em PDF

## 🛠️ Stack Tecnológica

## Backend
- **Runtime**: Node.js 24+
- **Framework**: Express.js 5+
- **Linguagem**: TypeScript 5+
- **Banco de Dados**: PostgreSQL 15+
- **ORM**: Prisma 5+
- **Autenticação**: JWT (jsonwebtoken)
- **Validação**: Zod
- **Email**: Nodemailer
- **Rate Limiting**: express-rate-limit

## Frontend
- **Framework**: Next.js 15+ (App Router)
- **Linguagem**: TypeScript 5+
- **Estilização**: Tailwind CSS
- **Componentes**: shadcn/ui
- **Forms**: React Hook Form + Zod
- **State Management**: TanStack Query
- **HTTP Client**: Axios
- **Ícones**: Lucide React

### DevOps & Tools
- **Controle de Versão**: Git + GitHub
- **Backend Deploy**: Digital Ocean
- **Frontend Deploy**: Vercel
- **Database Hosting**: Neon / Supabase
- **CI/CD**: GitHub Actions
- **API Testing**: Thunder Client / Postman
- **Database Client**: Prisma Studio

## 📁 Estrutura do Projeto

```
myclass/
├── docs/                        # 📚 Documentação completa
│   ├── PRD.md                  # Product Requirements Document
│   ├── USER_STORIES.md         # User Stories
│   ├── DATABASE_SCHEMA.md      # Schema do banco de dados
│   ├── ARCHITECTURE.md         # Arquitetura do sistema
│   ├── TECH_STACK.md          # Detalhes da stack
│   ├── ROADMAP.md             # Roadmap de desenvolvimento
│   ├── API.md                 # Documentação da API
│   ├── DEPLOYMENT.md          # Guia de deploy
│   ├── CODE_CONVENTIONS.md    # Convenções de código
│   └── DEFINITION_OF_DONE.md  # Critérios de conclusão
│
├── backend/                    # 🔧 API Express
│   ├── src/
│   │   ├── config/            # Configurações
│   │   ├── controllers/       # Controllers
│   │   ├── services/          # Business logic
│   │   ├── routes/            # Rotas da API
│   │   ├── middlewares/       # Middlewares
│   │   ├── validators/        # Schemas de validação
│   │   ├── utils/             # Utilitários
│   │   └── types/             # TypeScript types
│   ├── prisma/                # Schema Prisma
│   ├── .env.example           # Exemplo de variáveis
│   ├── package.json
│   └── README.md              # Docs específicas do backend
│
└── frontend/                   # 🎨 App Next.js
    ├── src/
    │   ├── app/               # App Router
    │   ├── components/        # Componentes React
    │   ├── lib/               # Utilitários
    │   ├── hooks/             # Custom hooks
    │   └── types/             # TypeScript types
    ├── public/                # Assets estáticos
    ├── .env.example           # Exemplo de variáveis
    ├── package.json
    └── README.md              # Docs específicas do frontend
```

## 🚀 Começando

### Pré-requisitos

Certifique-se de ter instalado:

- [Node.js](https://nodejs.org/) 24 ou superior
- [PostgreSQL](https://www.postgresql.org/) 15 ou superior
- [Git](https://git-scm.com/)
- npm (vem com Node.js)

### Instalação

#### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/myclass.git
cd myclass
```

#### 2. Configure o Backend

```bash
cd backend
npm install
```

Crie o arquivo `.env` baseado no `.env.example`:

```bash
cp .env.example .env
```

Configure suas variáveis de ambiente:

```env
# Database
DATABASE_URL="postgresql://usuario:senha@localhost:5432/myclass"

# JWT
JWT_SECRET="seu-secret-super-seguro-aqui"
JWT_EXPIRES_IN="7d"

# Server
PORT=3001
NODE_ENV="development"

# Email (Nodemailer)
SMTP_HOST="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="seu-email@gmail.com"
SMTP_PASS="sua-senha-de-app"
```

Execute as migrations do Prisma:

```bash
npx prisma migrate dev
npx prisma generate
```

Inicie o servidor:

```bash
npm run dev
```

O backend estará rodando em `http://localhost:3001`

#### 3. Configure o Frontend

Em outro terminal:

```bash
cd frontend
npm install
```

Crie o arquivo `.env.local`:

```bash
cp .env.example .env.local
```

Configure a URL da API:

```env
NEXT_PUBLIC_API_URL=http://localhost:3001
```

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

O frontend estará rodando em `http://localhost:3000`

### 🎉 Pronto!

Acesse `http://localhost:3000` e crie sua conta para começar a usar o Myclass.

## 📚 Documentação

### Documentação Completa

Toda a documentação detalhada está organizada na pasta [`docs/`](./docs):

| Documento | Descrição |
|-----------|-----------|
| [📋 PRD](./docs/PRD.md) | Product Requirements Document |
| [👤 User Stories](./docs/USER_STORIES.md) | Histórias de usuário e requisitos |
| [🗄️ Database Schema](./docs/DATABASE_SCHEMA.md) | Estrutura do banco de dados |
| [🏗️ Architecture](./docs/ARCHITECTURE.md) | Arquitetura do sistema |
| [🗺️ Roadmap](./docs/ROADMAP.md) | Roadmap de desenvolvimento |
| [📖 API Reference](./docs/API.md) | Documentação completa da API |
| [🚀 Deployment](./docs/DEPLOYMENT.md) | Guia de deploy em produção |
| [📝 Code Conventions](./docs/CODE_CONVENTIONS.md) | Padrões de código |

### Documentação Rápida

#### Backend
- Documentação específica: [`backend/README.md`](./backend/README.md)
- API rodando em: `http://localhost:3001`
- Prisma Studio: `npx prisma studio`

#### Frontend
- Documentação específica: [`frontend/README.md`](./frontend/README.md)
- App rodando em: `http://localhost:3000`
- Build de produção: `npm run build`

## 🧪 Testes

### Backend

```bash
cd backend
npm test                # Rodar todos os testes
npm run test:watch      # Watch mode
npm run test:coverage   # Gerar coverage
```

### Frontend

```bash
cd frontend
npm test                # Rodar todos os testes
npm run test:watch      # Watch mode
npm run test:coverage   # Gerar coverage
```

## 📦 Build e Deploy

### Backend

```bash
cd backend
npm run build          # Compila TypeScript
npm start              # Roda versão de produção
```

### Frontend

```bash
cd frontend
npm run build          # Build otimizado
npm start              # Roda versão de produção
```

Para instruções detalhadas de deploy, consulte [`docs/DEPLOYMENT.md`](./docs/DEPLOYMENT.md).

## 🤝 Contribuindo

Contribuições são sempre bem-vindas! Siga estes passos:

1. **Fork** o projeto
2. Crie uma **branch** para sua feature (`git checkout -b feature/MinhaNovaFuncionalidade`)
3. **Commit** suas mudanças (`git commit -m 'feat: adiciona nova funcionalidade X'`)
4. **Push** para a branch (`git push origin feature/MinhaNovaFuncionalidade`)
5. Abra um **Pull Request**

### Padrões de Commit

Seguimos o padrão [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Documentação
- `style:` Formatação de código
- `refactor:` Refatoração
- `test:` Testes
- `chore:` Manutenção

**Exemplos:**
```
feat(auth): implementar login com JWT
fix(alunos): corrigir validação de email
docs(readme): atualizar instruções de instalação
```

### Code Review

Todos os PRs passam por code review. Certifique-se de:
- ✅ Código segue as [convenções do projeto](./docs/CODE_CONVENTIONS.md)
- ✅ Testes passando
- ✅ Sem console.logs desnecessários
- ✅ TypeScript sem erros
- ✅ Documentação atualizada (se necessário)

## 🐛 Reportando Bugs

Encontrou um bug? Abra uma [issue](https://github.com/seu-usuario/myclass/issues) com:

- Descrição clara do problema
- Passos para reproduzir
- Comportamento esperado vs atual
- Screenshots (se aplicável)
- Ambiente (OS, versão do Node, etc.)

## 💡 Solicitando Features

Tem uma ideia? Abra uma [issue](https://github.com/seu-usuario/myclass/issues) com a tag `enhancement`:

- Descrição da feature
- Problema que resolve
- Benefícios esperados
- Mockups/exemplos (opcional)

## 📝 Licença

Este projeto está sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👨‍💻 Autor

**Seu Nome**

- GitHub: [@seu-usuario](https://github.com/seu-usuario)
- LinkedIn: [Seu Nome](https://linkedin.com/in/seu-perfil)
- Email: seu.email@exemplo.com



## 📊 Status do Projeto

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Version](https://img.shields.io/badge/version-0.1.0-blue)

### Progresso do MVP

- [ ] Setup inicial do projeto
- [x] Estrutura de documentação
- [ ] Backend: Autenticação (Sprint 1)
- [ ] Frontend: Telas de auth (Sprint 1)
- [ ] Backend: CRUD Alunos (Sprint 2)
- [ ] Frontend: Gestão de Alunos (Sprint 2)
- [ ] Backend: Sistema de Aulas (Sprint 3)
- [ ] Frontend: Registro de Aulas (Sprint 3)
- [ ] Backend: Comunicação (Sprint 4)
- [ ] Frontend: Geração de Mensagens (Sprint 4)


---

<div align="center">

**[⬆ Voltar ao topo](#myclass-)**

Desenvolvido por [Lawrence Longhi](https://github.com/lawrencelonghi)

⭐ **Se este projeto te ajudou, considere dar uma estrela!** ⭐

</div>