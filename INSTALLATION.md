# 🚀 SaaS de Cobrança Recorrente - Guia Completo de Instalação

## 📋 Pré-requisitos

### Ferramentas Necessárias:
- **Node.js** (v18+) - [Download](https://nodejs.org/)
- **Docker Desktop** - [Download](https://www.docker.com/products/docker-desktop/)
- **Git** - [Download](https://git-scm.com/)
- **Visual Studio Code** - [Download](https://code.visualstudio.com/)

### Contas Necessárias:
- **Stripe** - [Cadastre-se](https://stripe.com) (para pagamentos)
- **PayPal Developer** - [Cadastre-se](https://developer.paypal.com)
- **Google Cloud Console** - [Cadastre-se](https://console.cloud.google.com) (OAuth)
- **Facebook Developers** - [Cadastre-se](https://developers.facebook.com) (OAuth)

---

## ⚡ Instalação Rápida

### 1. Clone e Setup Inicial
```bash
git clone <repository-url>
cd novo-saas

# Instalar dependências do backend
cd backend
npm install

# Instalar dependências do frontend
cd ../frontend
npm install
```

### 2. Configurar Banco de Dados

#### Opção A: Com Docker (Recomendado)
```bash
# Na raiz do projeto
docker compose up -d
```

#### Opção B: PostgreSQL Local
- Instale PostgreSQL localmente
- Crie um banco chamado `billing_saas`
- Usuario: `postgres`, Senha: `postgres123`

### 3. Configurar Variáveis de Ambiente

#### Backend (.env)
```bash
cd backend
cp .env.example .env
# Edite o arquivo .env com suas configurações
```

**Configurações Mínimas Necessárias:**
```env
DATABASE_URL="postgresql://postgres:postgres123@localhost:5432/billing_saas"
JWT_SECRET=seu-jwt-secret-super-seguro
STRIPE_SECRET_KEY=sk_test_seu_stripe_key
```

#### Frontend (.env.local)
```bash
cd frontend
cp .env.local.example .env.local
# Edite o arquivo .env.local
```

### 4. Executar Migrations e Seed
```bash
cd backend
npx prisma migrate dev
npx prisma db seed
```

### 5. Iniciar os Serviços

#### Terminal 1 - Backend
```bash
cd backend
npm run start:dev
```

#### Terminal 2 - Frontend
```bash
cd frontend
npm run dev
```

---

## 🔧 Configurações Detalhadas

### Stripe
1. Acesse [Stripe Dashboard](https://dashboard.stripe.com)
2. Vá em **Developers > API Keys**
3. Copie a **Secret Key** e **Publishable Key**
4. Configure webhooks em **Developers > Webhooks**

### PayPal
1. Acesse [PayPal Developer](https://developer.paypal.com)
2. Crie uma aplicação
3. Copie **Client ID** e **Client Secret**

### Google OAuth
1. Acesse [Google Cloud Console](https://console.cloud.google.com)
2. Crie um projeto ou use existente
3. Ative a **Google+ API**
4. Crie credenciais OAuth 2.0
5. Configure URIs de redirecionamento

### Facebook OAuth
1. Acesse [Facebook Developers](https://developers.facebook.com)
2. Crie uma aplicação
3. Configure **Facebook Login**
4. Copie **App ID** e **App Secret**

---

## 🌐 Deploy em Produção

### Backend - Railway
1. Acesse [Railway.app](https://railway.app)
2. Conecte seu repositório GitHub
3. Configure as variáveis de ambiente
4. Deploy automático

### Frontend - Vercel
1. Acesse [Vercel.com](https://vercel.com)
2. Conecte seu repositório GitHub
3. Configure as variáveis de ambiente
4. Deploy automático

### Database - Neon
1. Acesse [Neon.tech](https://neon.tech)
2. Crie um novo projeto PostgreSQL
3. Copie a CONNECTION_STRING
4. Execute migrations em produção

---

## 📊 Funcionalidades Implementadas

### ✅ Core Features
- **Autenticação completa** (JWT + OAuth)
- **CRUD de usuários** com roles
- **Gestão de clientes** 
- **Sistema de faturas** com recorrência
- **Dashboard responsivo**
- **Integração Stripe** (preparada)
- **Sistema de emails** (templates)

### ✅ Estrutura Técnica
- **Backend**: NestJS + TypeScript + Prisma
- **Frontend**: Next.js 14 + TailwindCSS + ShadCN/UI
- **Database**: PostgreSQL com migrations
- **Auth**: JWT + Refresh Token + OAuth
- **Security**: Helmet, CORS, Rate Limiting
- **Validation**: Zod + Class Validator

### 🔄 Em Desenvolvimento
- Interface de clientes e faturas
- Integração completa dos pagamentos
- Automação de emails
- Relatórios e analytics
- Testes E2E

---

## 🧪 Comandos Úteis

### Backend
```bash
npm run start:dev     # Desenvolvimento
npm run build         # Build
npm run test          # Testes
npm run db:studio     # Prisma Studio
npm run db:migrate    # Executar migrations
```

### Frontend
```bash
npm run dev           # Desenvolvimento
npm run build         # Build
npm run start         # Produção
npm run lint          # Linting
```

---

## 📝 Usuários de Teste

Após executar o seed:

**Admin:**
- Email: `admin@billing-saas.com`
- Senha: `admin123`

**Demo User:**
- Email: `demo@billing-saas.com`  
- Senha: `demo123`

---

## 🆘 Troubleshooting

### Problema: Docker não encontrado
**Solução:** Instale Docker Desktop

### Problema: Erro de conexão com banco
**Solução:** Verifique se PostgreSQL está rodando na porta 5432

### Problema: Erro de importação React
**Solução:** Execute `npm install` novamente

### Problema: Prisma Client não encontrado
**Solução:** Execute `npx prisma generate`

---

## 📞 Suporte

- **Documentação**: Ver pasta `/docs`
- **API Docs**: `http://localhost:3001/api/docs`
- **Issues**: GitHub Issues
- **Email**: suporte@billing-saas.com

---

**🎉 Parabéns! Seu SaaS de cobrança recorrente está pronto para uso!**

Acesse: `http://localhost:3000` (Frontend) e `http://localhost:3001` (Backend)
