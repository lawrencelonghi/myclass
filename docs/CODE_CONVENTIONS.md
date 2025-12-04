# Convenções de Código - Myclass

## Git Commits
Formato: `tipo(escopo): mensagem`

Tipos:
- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Documentação
- `style`: Formatação
- `refactor`: Refatoração
- `test`: Testes
- `chore`: Manutenção

Exemplos:
```
feat(auth): implementar login com JWT
fix(alunos): corrigir validação de email
docs(readme): atualizar instruções de setup
```

## Nomenclatura

### Arquivos
- Componentes React: `PascalCase.tsx` (ex: `AlunoCard.tsx`)
- Utilities: `camelCase.ts` (ex: `formatDate.ts`)
- Routes: `kebab-case.ts` (ex: `aluno.routes.ts`)

### Variáveis e Funções
```typescript
// camelCase para variáveis, funções e types
const userName = 'João';
function getUserById() {}
type aluno =

// PascalCase para classes, componentes e interfaces
class AlunoService {}
function AlunoCard() {}
interface Aulas {}

// UPPERCASE para constantes
const API_URL = 'https://api.myclass.com';
```

### Banco de Dados
- Tabelas: `PascalCase` (ex: `Professor`, `Aluno`)
- Colunas: `camelCase` (ex: `nomeCompleto`, `createdAt`)

## Estrutura de Arquivos

### Controller
```typescript
export class AlunoController {
  async listar(req, res, next) {}
  async criar(req, res, next) {}
  async buscarPorId(req, res, next) {}
  async atualizar(req, res, next) {}
  async deletar(req, res, next) {}
}
```

### Service
```typescript
export class AlunoService {
  async listarPorProfessor(professorId) {}
  async criar(dados) {}
  async buscarPorId(id, professorId) {}
  async atualizar(id, dados, professorId) {}
  async deletar(id, professorId) {}
}
```