# 📋 Sistema de Avaliação — EDGE Bootcamp

> Este documento explica como funciona a avaliação ao longo do bootcamp, para alunos e avaliadores.

---

## 🔄 As Três Camadas de Avaliação

Cada fase possui três níveis de avaliação que acontecem em sequência:

```
1. Checklist Automático  →  2. Peer Review  →  3. Review Técnico
     (imediato)               (1–2 dias)         (3–5 dias)
```

---

## 1️⃣ Checklist Automático

Ao abrir o PR, o aluno marca um checklist de critérios objetivos:

```markdown
- [ ] Código roda sem erros
- [ ] Segui o padrão de Conventional Commits
- [ ] Fiz peer review de pelo menos 1 colega
- [ ] PROGRESSO.md atualizado
```

**Regra:** PR com checklist incompleto não avança para as próximas camadas. O aluno deve completar e atualizar.

**Quem faz:** o próprio aluno — não requer intervenção da equipe técnica.

---

## 2️⃣ Peer Review

Um colega trainee revisa o código antes do veterano. Isso:
- Alivia a carga da equipe técnica
- Desenvolve o olhar crítico dos trainees
- Distribui o conhecimento dentro da turma

### Como é atribuído
- O próprio aluno escolhe 1 colega que já concluiu a mesma fase
- Ou o coordenador atribui aleatoriamente se o aluno não escolher em 24h

### O que o peer reviewer verifica
Use o template em `avaliacao/peer-review-template.md`

### Prazo
O peer reviewer tem **2 dias úteis** para concluir o review.

---

## 3️⃣ Review Técnico

Um veterano do EDGE ou ex-aluno do Academy avalia o entregável principal.

### Foco do review técnico
- Arquitetura e decisões de design
- Qualidade e legibilidade do código
- Segurança e boas práticas
- Feedback construtivo para o próximo nível

### Prazo
O reviewer técnico tem **5 dias úteis** a partir do peer review aprovado.

### Resultado possível
- ✅ **Aprovado** — fase concluída, badge desbloqueado
- 🔄 **Aprovado com ajustes** — aprovado, mas com pontos de melhoria documentados
- ❌ **Requer revisão** — aluno recebe feedback e reabre o PR com as correções

---

## 📋 Templates

### Para Peer Reviewers
Ver `avaliacao/peer-review-template.md`

### Para Reviewers Técnicos
Ver `avaliacao/review-tecnico-template.md`

---

## 📊 Notificações e Acompanhamento

### Quando um aluno começa uma fase
O aluno cria uma Issue com o título `[Fase X] Em progresso — Nome` e a etiqueta `in-progress`.

### Quando abre o PR
A Issue é fechada automaticamente se o PR mencionar `closes #numero-da-issue`.

### Quando o PR é aprovado
O coordenador atualiza a planilha de acompanhamento e comenta no PR parabenizando.

---

## ⏰ SLA de Resposta

| Etapa | Prazo máximo |
|---|---|
| Aluno responde ao feedback do peer review | 3 dias úteis |
| Aluno responde ao feedback do review técnico | 5 dias úteis |
| Peer reviewer conclui o review | 2 dias úteis |
| Reviewer técnico conclui o review | 5 dias úteis |

Se o SLA for estourado sem comunicação, o coordenador entra em contato.

---

## 🚫 Critérios de Reprovação Imediata

Um PR é reprovado sem review técnico se:
- Código copiado de outro aluno sem referência
- Projeto não roda do zero seguindo o README
- Histórico de git com apenas 1–2 commits para um projeto inteiro
- Credenciais, tokens ou senhas reais commitadas no código

---

## 📈 Leaderboard

O progresso de todos os trainees é visível publicamente na planilha de acompanhamento (link no canal do bootcamp). Isso inclui:
- Fases concluídas
- Badges obtidos
- Atividades bônus concluídas

> O leaderboard é motivacional, não competitivo. Não há penalidade por estar "atrás" — cada um tem seu ritmo.
