# 📐 Convenções do Bootcamp EDGE

---

## Conventional Commits

Todo commit deve seguir o padrão:

```
<tipo>(<escopo opcional>): <descrição curta>
```

### Tipos aceitos

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Documentação |
| `style` | Formatação (sem lógica) |
| `refactor` | Refatoração sem bug fix ou feat |
| `test` | Adição/correção de testes |
| `chore` | Tarefas de build, configs |

### Exemplos
```bash
feat(auth): add JWT token generation
fix(api): correct status code on empty response
docs(readme): update setup instructions
```

---

## Estrutura de Branches

```
main                   ← protegida, nunca commita direto
└── fase-1/atividade-1 ← sua branch de trabalho
└── fase-1/projeto-final
└── fase-2/...
```

Nomear branches sempre com: `fase-X/nome-da-atividade`

---

## Organização de Pastas

Cada projeto seu deve ter:

```
meu-projeto/
├── README.md       ← O que é, como rodar
├── src/            ← código fonte
├── docs/           ← documentação extra (se necessário)
└── .env.example    ← variáveis de ambiente (NUNCA o .env real)
```

---

## Code Style

**JavaScript/TypeScript:**
- Use `const` por padrão, `let` quando necessário, nunca `var`
- Nomes de variáveis em `camelCase`
- Nomes de componentes/classes em `PascalCase`
- Arquivos em `kebab-case`

**Python:**
- Siga o [PEP 8](https://pep8.org/)
- Nomes de variáveis e funções em `snake_case`
- Classes em `PascalCase`

---

## O que NUNCA commitar

Adicione ao `.gitignore`:

```
node_modules/
.env
__pycache__/
*.pyc
.DS_Store
dist/
build/
```
