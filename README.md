# TaskFlow Client 💻

> Cliente **React 18 + TypeScript** que consome a API TaskFlow com autenticação, CRUD completo e responsividade.

## 🎯 Propósito

Demonstrar:

- ✅ **Consumo de API REST** com qualidade e segurança
- ✅ **Autenticação** com JWT e OAuth2
- ✅ **State Management** com React Query (TanStack Query)
- ✅ **TypeScript** para type-safety
- ✅ **UI Responsiva** com Tailwind CSS
- ✅ **UX** moderna com dark mode

---

## 📋 Stack

| Componente | Tecnologia |
|-----------|-----------|
| **Framework** | React 18 |
| **Language** | TypeScript 5 |
| **Build Tool** | Vite |
| **Styling** | Tailwind CSS |
| **State/Data** | React Query (TanStack) |
| **Auth** | JWT + OAuth |
| **HTTP Client** | Axios |
| **Components** | Radix UI / Shadcn/ui |
| **Deployment** | Vercel |

---

## 🏗️ Estrutura

```
taskflow-client/
├── src/
│   ├── services/
│   │   ├── api.ts              # HTTP client
│   │   ├── auth.ts             # Auth service
│   │   └── taskFlow.ts         # API calls
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   ├── useTasks.ts
│   │   ├── useProjects.ts
│   │   └── useQuery.ts
│   ├── pages/
│   │   ├── Login.tsx
│   │   ├── Dashboard.tsx
│   │   ├── Projects.tsx
│   │   ├── Tasks.tsx
│   │   └── Analytics.tsx
│   ├── components/
│   │   ├── TaskCard.tsx
│   │   ├── ProjectForm.tsx
│   │   ├── TaskForm.tsx
│   │   ├── Header.tsx
│   │   └── Sidebar.tsx
│   ├── types/
│   │   └── index.ts
│   ├── styles/
│   │   └── globals.css
│   ├── utils/
│   │   └── validators.ts
│   └── App.tsx
├── public/
├── .env.example
├── vite.config.ts
├── tsconfig.json
├── tailwind.config.js
└── package.json
```

---

## 🚀 Quick Start

### Pré-requisitos
- Node.js 18+
- npm ou yarn
- Conta Google (para OAuth2)

### Setup

```bash
# 1. Clone
git clone https://github.com/M41k0n-Mk/taskflow-client.git
cd taskflow-client

# 2. Instale dependências
npm install

# 3. Configure variáveis
cp .env.example .env.local

# 4. Edite .env.local
VITE_API_URL=http://localhost:8080
VITE_GOOGLE_CLIENT_ID=seu_client_id_aqui

# 5. Inicie o dev server
npm run dev

# 6. Acesse
# http://localhost:5173
```

---

## 🔐 Autenticação

### Login com Email/Password
```typescript
// services/auth.ts
async function login(email: string, password: string) {
  const response = await api.post('/api/v2/auth/login', {
    email,
    password
  });
  
  localStorage.setItem('accessToken', response.data.accessToken);
  localStorage.setItem('refreshToken', response.data.refreshToken);
  
  return response.data;
}
```

### OAuth2 Google
```typescript
// Usar Google Sign-In Button
import { GoogleOAuthProvider, GoogleLogin } from '@react-oauth/google';

<GoogleOAuthProvider clientId={GOOGLE_CLIENT_ID}>
  <GoogleLogin
    onSuccess={(credentialResponse) => {
      handleGoogleAuth(credentialResponse.credential);
    }}
  />
</GoogleOAuthProvider>
```

---

## 📱 Páginas Principais

### 1. Dashboard
- Overview de tarefas
- Estatísticas por time
- Quick actions
- Team insights

### 2. Projects
- Lista de projetos
- Criar novo projeto
- Filtrar/Buscar
- Acessar projeto

### 3. Tasks
- Lista completa de tasks
- Filtrar por status, priority, assignee
- Sorting (priority, dueDate)
- Drag-and-drop entre status
- Quick edit inline

### 4. Task Details
- Título, descrição, metadata
- Comentários em tempo real
- Activity log
- Atribuição de pessoas
- Timeline

### 5. Analytics
- Team velocity
- Completion rate
- At-risk tasks
- Insights da IA
- Gerar relatórios

---

## 🎨 Componentes Reutilizáveis

### TaskCard
```typescript
interface TaskCardProps {
  task: Task;
  onUpdate: (task: Task) => void;
  onDelete: (id: number) => void;
}

<TaskCard task={task} onUpdate={handleUpdate} onDelete={handleDelete} />
```

### ProjectForm
```typescript
<ProjectForm
  onSubmit={(data) => createProject(data)}
  initialData={project}
/>
```

### TaskForm
```typescript
<TaskForm
  projectId={123}
  onSubmit={(task) => createTask(task)}
  initialData={task}
/>
```

---

## 🪝 Custom Hooks

### useAuth
```typescript
const { user, login, logout, isAuthenticated } = useAuth();
```

### useTasks
```typescript
const { 
  tasks, 
  isLoading, 
  refetch,
  createTask,
  updateTask,
  deleteTask 
} = useTasks(projectId);
```

### useProjects
```typescript
const { projects, createProject, updateProject } = useProjects();
```

---

## 🌙 Dark Mode

```typescript
import { useTheme } from './hooks/useTheme';

function App() {
  const { theme, toggleTheme } = useTheme();
  
  return (
    <div className={theme === 'dark' ? 'dark' : ''}>
      <button onClick={toggleTheme}>Toggle</button>
    </div>
  );
}
```

---

## 📊 API Integration

### Exemplo de requisição com React Query
```typescript
import { useQuery, useMutation } from '@tanstack/react-query';

function TasksList() {
  const { data: tasks, isLoading } = useQuery({
    queryKey: ['tasks', projectId],
    queryFn: () => api.get(`/api/v2/tasks?projectId=${projectId}`),
  });
  
  const createTaskMutation = useMutation({
    mutationFn: (newTask) => api.post('/api/v2/tasks', newTask),
    onSuccess: () => queryClient.invalidateQueries(['tasks'])
  });
  
  return (
    <>
      {isLoading && <Spinner />}
      {tasks?.map(task => <TaskCard key={task.id} task={task} />)}
    </>
  );
}
```

---

## 🚢 Deployment

### Vercel
```bash
# Deploy automático com git push
npm run build  # Vercel detecta automaticamente

# Ou via CLI
npm install -g vercel
vercel
```

### Environment Variables (Vercel)
```
VITE_API_URL=https://taskflow-api.example.com
VITE_GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
```

---

## 🧪 Testes

```bash
# Unit tests
npm run test

# E2E tests (Playwright)
npm run test:e2e

# Coverage
npm run test:coverage
```

---

## 📈 Performance

- **Bundle Size**: ~150KB (gzipped)
- **Lighthouse Score**: 95+
- **Time to Interactive**: < 3s
- **First Contentful Paint**: < 1s

---

## 🤝 Contributing

Veja [CONTRIBUTING.md](../CONTRIBUTING.md)

---

## 📝 Roadmap

- [ ] Notificações em tempo real (WebSocket)
- [ ] Mobile app (React Native)
- [ ] Offline mode
- [ ] PWA support
- [ ] Internacionalização (i18n)

---

## 👨‍💻 Autor

**GitHub**: [@M41k0n-Mk](https://github.com/M41k0n-Mk)

---

**⭐ Se achou útil, deixe uma estrela!**

