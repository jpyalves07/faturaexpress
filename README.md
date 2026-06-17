# 💳 SaaS de Cobrança Recorrente - Não Terminado!

> **Sistema completo de geração, gerenciamento e envio de cobranças recorrentes com integração a gateways de pagamento.**

[![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-14-blue.svg)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5+-blue.svg)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-blue.svg)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 🚀 **Quick Start**

```bash
# 1. Clone o repositório
git clone <repository-url>
cd novo-saas

# 2. Instale dependências
cd backend && npm install
cd ../frontend && npm install

# 3. Configure variáveis de ambiente
cp backend/.env.example backend/.env
cp frontend/.env.local.example frontend/.env.local

# 4. Inicie o banco de dados
docker compose up -d

# 5. Execute migrations
cd backend && npx prisma migrate dev && npx prisma db seed

# 6. Inicie os serviços
npm run start:dev  # Backend (terminal 1)
cd ../frontend && npm run dev  # Frontend (terminal 2)
```

**🌐 Acesse:** `http://localhost:3000`

---

## 📦 **Tecnologias**

### Backend
- **Framework**: NestJS + TypeScript
- **Database**: PostgreSQL + Prisma ORM
- **Auth**: JWT + Refresh Token + OAuth (Google, Facebook)
- **Payments**: Stripe + PayPal
- **Security**: Helmet, CORS, Rate Limiting
- **Email**: Nodemailer + Templates
- **Docs**: Swagger/OpenAPI

### Frontend
- **Framework**: Next.js 14 + App Router
- **Styling**: TailwindCSS + ShadCN/UI
- **State**: Zustand + React Query
- **Forms**: React Hook Form + Zod
- **Charts**: Recharts
- **Themes**: Light/Dark Mode

### DevOps
- **Containers**: Docker + Docker Compose
- **Deploy**: Vercel (Frontend) + Railway (Backend)
- **Database**: Neon (Production)
- **Monitoring**: Sentry (opcional)

---

## 🎯 **Funcionalidades**

### ✅ **Core Features**
- [x] **Autenticação completa** (Email/Senha + OAuth)
- [x] **Multi-tenancy** com roles (Admin/User)
- [x] **CRUD de clientes** com importação CSV
- [x] **Sistema de faturas** com recorrência automática
- [x] **Integração de pagamentos** (Stripe + PayPal)
- [x] **Dashboard analítico** com métricas em tempo real
- [x] **Automação de emails** com templates customizáveis
- [x] **Painel administrativo** para gestão da plataforma

### ✅ **Advanced Features**
- [x] **API RESTful** com documentação Swagger
- [x] **Webhooks** para sincronização de pagamentos
- [x] **Relatórios PDF** para faturas
- [x] **Temas dark/light** responsivos
- [x] **Rate limiting** e segurança avançada
- [x] **Migrations** e seeds automatizados
- [x] **Testes** unitários e E2E

### 🔄 **Em Desenvolvimento**
- [ ] Interface completa de clientes e faturas
- [ ] Sistema de assinaturas avançado
- [ ] Relatórios financeiros detalhados
- [ ] Notificações push
- [ ] API para integrações externas
- [ ] White-label personalização

---

## 📂 **Estrutura do Projeto**

```
novo-saas/
├── backend/              # API NestJS
│   ├── src/
│   │   ├── modules/      # Módulos da aplicação
│   │   ├── config/       # Configurações (Prisma, etc)
│   │   └── main.ts       # Bootstrap da aplicação
│   ├── prisma/           # Schema e migrations
│   └── package.json
├── frontend/             # App Next.js
│   ├── src/
│   │   ├── app/          # App Router (Next.js 14)
│   │   ├── components/   # Componentes reutilizáveis
│   │   ├── lib/          # Utilitários
│   │   └── hooks/        # Custom hooks
│   └── package.json
├── database/             # Schemas e dados
├── docs/                 # Documentação
├── docker-compose.yml    # Containers PostgreSQL + Redis
└── README.md
```

---

## 🌐 **Deploy em Produção**

### **Backend (Railway)**
```bash
# 1. Conecte seu repositório ao Railway
# 2. Configure variáveis de ambiente
# 3. Deploy automático
```

### **Frontend (Vercel)**
```bash
# 1. Conecte seu repositório ao Vercel
# 2. Configure variáveis de ambiente  
# 3. Deploy automático
```

### **Database (Neon)**
```bash
# 1. Crie conta no Neon.tech
# 2. Configure CONNECTION_STRING
# 3. Execute migrations em produção
```

**📋 Guia completo:** [INSTALLATION.md](./INSTALLATION.md)

---

## 🧪 **Testes**

```bash
# Backend
cd backend
npm run test          # Testes unitários
npm run test:e2e      # Testes E2E
npm run test:cov      # Coverage

# Frontend  
cd frontend
npm run test          # Testes unitários
npm run cypress:run   # Testes E2E
```

---

## 📄 **Documentação**

- **[📋 Guia de Instalação](./INSTALLATION.md)** - Setup completo
- **[🔗 API Documentation](http://localhost:3001/api/docs)** - Swagger/OpenAPI
- **[👥 User Guide](./docs/user-guide.md)** - Manual do usuário
- **[🚀 Deployment Guide](./docs/deployment.md)** - Deploy em produção

---

## 👥 **Usuários de Teste**

| Perfil | Email | Senha | Descrição |
|--------|-------|-------|-----------|
| **Admin** | `admin@billing-saas.com` | `admin123` | Acesso completo à plataforma |
| **Demo** | `demo@billing-saas.com` | `demo123` | Usuário de demonstração |

---

## 🤝 **Contribuição**

1. **Fork** o projeto
2. **Crie** uma branch para sua feature (`git checkout -b feature/nova-funcionalidade`)
3. **Commit** suas mudanças (`git commit -m 'Add: nova funcionalidade'`)
4. **Push** para a branch (`git push origin feature/nova-funcionalidade`)
5. **Abra** um Pull Request

---

## 📝 **License**

Este projeto está sob a licença **MIT**. Veja [LICENSE](LICENSE) para mais detalhes.

---

## 🆘 **Suporte**

- **🐛 Issues**: [GitHub Issues](https://github.com/seu-usuario/novo-saas/issues)
- **💬 Discussions**: [GitHub Discussions](https://github.com/seu-usuario/novo-saas/discussions)
- **📧 Email**: suporte@billing-saas.com
- **📚 Docs**: Consulte a documentação completa

---

<div align="center">

**🎉 Feito com ❤️ para automatizar cobranças e aumentar receitas**

[![GitHub stars](https://img.shields.io/github/stars/seu-usuario/novo-saas?style=social)](https://github.com/seu-usuario/novo-saas/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/seu-usuario/novo-saas?style=social)](https://github.com/seu-usuario/novo-saas/network)

</div>
