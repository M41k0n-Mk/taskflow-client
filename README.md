# TaskFlow Client

[![Status](https://img.shields.io/badge/status-development-yellow)]()
[![React](https://img.shields.io/badge/react-18+-blue)]()
[![TypeScript](https://img.shields.io/badge/typescript-5+-blue)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()

**Cliente TypeScript/React para consumir a TaskFlow API com exemplos de integração moderna.**

## 🎯 Objetivo

Demonstrar capacidades em:
- ✅ React com TypeScript
- ✅ Consumo de APIs REST
- ✅ Autenticação JWT/OAuth2
- ✅ State management (Context API / Redux)
- ✅ Componentes reutilizáveis
- ✅ Tratamento de erros
- ✅ Performance otimizada

## 🏗️ Stack Técnico

| Componente | Tecnologia |
|-----------|-----------|
| Framework | React 18 |
| Linguagem | TypeScript 5 |
| Build | Vite 5 |
| HTTP Client | Axios |
| State Management | React Context |
| Form Handling | React Hook Form |
| UI Components | Tailwind CSS |
| Testing | Vitest + React Testing Library |
| Environment | .env com validação |

## 🚀 Quick Start

### Pré-requisitos
- Node.js 18+
- npm ou pnpm
- TaskFlow API rodando em http://localhost:8080

### Setup Local

```bash
# Clone o repositório
git clone https://github.com/M41k0n-Mk/taskflow-client.git
cd taskflow-client

# Instale dependências
npm install

# Configure as variáveis de ambiente
cp .env.example .env.local

# Inicie o servidor de desenvolvimento
npm run dev

# Acesse http://localhost:5173
```

### Build para Produção

```bash
npm run build
npm run preview
```

## 📋 Funcionalidades

### Autenticação
- ✅ Login com JWT
- ✅ Social login (Google OAuth2)
- ✅ Refresh token automático
- ✅ Logout seguro

### Dashboard
- ✅ Visualização de tarefas
- ✅ Filtros por status/prioridade
- ✅ Busca em tempo real
- ✅ Paginação

### Gerenciamento de Tarefas
- ✅ Criar/editar/deletar tarefas
- ✅ Atribuir a usuários
- ✅ Comentários
- ✅ Histórico de mudanças

### Integração com API
- ✅ Chamadas HTTP com Axios
- ✅ Interceptors para JWT
- ✅ Tratamento de erros
- ✅ Rate limit feedback
- ✅ Suporte a múltiplas versões de API

## 📁 Estrutura do Projeto

```
taskflow-client/
├── src/
│   ├── components/
│   │   ├── Auth/
│   │   ├── TaskList/
│   │   ├── TaskForm/
│   │   └── Common/
│   ├── services/
│   │   ├── api.ts              # API client configurado
│   │   └── auth.ts
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   └── useTasks.ts
│   ├── context/
│   │   └── AuthContext.tsx
│   ├── pages/
│   │   ├── LoginPage.tsx
│   │   ├── DashboardPage.tsx
│   │   └── TaskDetailPage.tsx
│   ├── types/
│   │   └── index.ts            # TypeScript interfaces
│   ├── utils/
│   │   └── api-client.ts
│   ├── App.tsx
│   └── main.tsx
├── .env.example
├── vite.config.ts
├── tailwind.config.js
└── package.json
```

## 🔐 Configuração de Variáveis de Ambiente

```env
# .env.local
VITE_API_URL=http://localhost:8080
VITE_API_VERSION=v2
VITE_OAUTH_CLIENT_ID=seu-google-client-id
VITE_OAUTH_REDIRECT_URI=http://localhost:5173/callback
```

## 🧪 Testes

```bash
# Testes unitários
npm run test

# Cobertura
npm run test:coverage

# Watch mode
npm run test:watch
```

## 📊 Exemplo de Uso da API

```typescript
import { apiClient } from "./services/api";

// Login
const { token } = await apiClient.post("/api/v2/auth/login", {
  email: "user@company.com",
  password: "senha123"
});

// Listar tarefas
const tasks = await apiClient.get("/api/v2/tasks", {
  params: {
    status: "IN_PROGRESS",
    sort: "priority:desc"
  }
});

// Criar tarefa
const newTask = await apiClient.post("/api/v2/tasks", {
  title: "Nova tarefa",
  description: "Descrição",
  priority: "HIGH",
  assignedTo: "user@company.com"
});
```

## 🔗 Integração com TaskFlow API

- Versiona endpoints (v1, v2)
- Interceptores para adicionar JWT
- Tratamento centralizado de erros
- Retry automático em falhas
- Rate limit feedback ao usuário

## 📈 Roadmap

- **Fase 1**: Setup Vite, estrutura base
- **Fase 2**: Autenticação JWT/OAuth2
- **Fase 3**: CRUD de tarefas
- **Fase 4**: Dashboard com gráficos
- **Fase 5**: Testes e otimizações

## 🎨 Design System

Usando Tailwind CSS com componentes customizados reutilizáveis.

## 🤝 Como Contribuir

Este projeto é um portfolio técnico. Sinta-se livre para fork e adaptar!

## 📝 Licença

MIT License - veja LICENSE para detalhes

---

**Criado com ❤️ para demonstrar desenvolvimento frontend moderno com React e TypeScript**

