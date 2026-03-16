# ⚙️ Como Funciona o CI Automático

> Este guia explica o que acontece nos bastidores quando você abre um Pull Request.

---

## O que é CI?

**CI (Continuous Integration)** é um sistema que roda verificações automáticas no seu código sempre que você abre ou atualiza um PR. No bootcamp, usamos **GitHub Actions** para isso.

Quando você abre um PR, o GitHub automaticamente executa uma série de checks e mostra o resultado assim:

```
✅ Conventional Commits
✅ Estrutura do Projeto
❌ Testes Automatizados → clique para ver o erro
✅ Deploy Online
```

**PR com ❌ não avança para peer review.** Corrija, faça push, o CI roda novamente.

---

## O que cada fase verifica

### Todas as fases
- **Conventional Commits** — todos os commits do PR seguem o padrão?
- **PROGRESSO.md preenchido** — seu nome está lá?

### Fase 1 — Fundamentos
| Check | O que faz |
|---|---|
| Estrutura de arquivos | Verifica `index.html`, `css/`, `js/`, `README.md` |
| HTML Válido | Roda o `html-validate` na sua página |
| ESLint | Verifica qualidade do JS (se usar npm) |
| Deploy online | Faz uma requisição HTTP para a URL no PROGRESSO.md |

### Fase 2 — Backend
| Check | O que faz |
|---|---|
| Segurança | Verifica se `.env` foi commitado (bloqueante) |
| Detecção de stack | Identifica se é Node ou Python automaticamente |
| Testes | Roda `npm test` ou `pytest` com banco de dados real |
| Smoke test | Sobe o servidor e testa: rotas básicas respondem? Rotas protegidas retornam 401? |

### Fase 3 — Qualidade
| Check | O que faz |
|---|---|
| Arquitetura | Verifica se existem as pastas `controllers/`, `services/`, `repositories/` |
| Código limpo | Conta console.logs esquecidos, código comentado |
| Coverage | Roda testes com `--coverage` e exige ≥ 60% |
| Lint rigoroso | ESLint com máx. 5 warnings (mais restrito que a Fase 1) |

### Fase 4 — DevOps
| Check | O que faz |
|---|---|
| Dockerfile lint | Usa Hadolint para verificar boas práticas |
| Docker build | Constrói a imagem do zero e verifica o tamanho |
| Docker Compose | Valida a sintaxe e boas práticas do compose |
| Pipeline CI/CD | Verifica se você criou um workflow no seu próprio projeto |
| Deploy | Verifica se a URL pública está respondendo |

### Challenge Final
| Check | O que faz |
|---|---|
| Distribuição de commits | Verifica se nenhum membro tem mais de 60% dos commits |
| Segurança | Verifica `.env` e tokens reais no código |
| Testes | Roda os testes do projeto do time |
| Deploy | Verifica todas as URLs no PROGRESSO.md |

---

## Erros comuns e como resolver

### ❌ "Commit não segue Conventional Commits"

```bash
# Errado
git commit -m "arrumei o bug"
git commit -m "update"

# Certo
git commit -m "fix(auth): correct token expiration validation"
git commit -m "feat(tasks): add priority filter endpoint"
```

Se você já fez commits errados, pode corrigi-los com:
```bash
git rebase -i HEAD~3  # reescrever os últimos 3 commits
# Mude 'pick' para 'reword' nos commits que quer renomear
```

---

### ❌ ".env encontrado no repositório"

```bash
# Remover o .env do tracking do git
git rm --cached .env
echo ".env" >> .gitignore
git commit -m "chore: remove .env from tracking"
```

---

### ❌ "Testes falhando"

Rode os testes localmente primeiro:
```bash
npm test           # Node.js
pytest -v          # Python
```

Leia o erro com atenção — geralmente é uma variável de ambiente faltando ou banco não configurado.

---

### ❌ "Deploy não responde"

- Verifique se a URL no `PROGRESSO.md` está correta
- Acesse a URL manualmente no navegador
- Verifique nos logs do Vercel/Railway se o deploy completou

---

## Dica importante

O CI é seu aliado, não seu inimigo. Ele te diz exatamente o que está errado antes de qualquer pessoa ver seu código — o que é muito melhor do que descobrir isso no review.

Quando o CI fica todo verde ✅, significa que você cumpriu os critérios objetivos da fase. O peer review e o review técnico focam no que o CI não consegue avaliar: decisões de arquitetura, qualidade do pensamento, oportunidades de aprendizado.
