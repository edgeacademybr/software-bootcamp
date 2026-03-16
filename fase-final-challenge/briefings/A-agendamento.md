# 📅 Briefing A — Sistema de Agendamento

**Complexidade:** ⭐⭐⭐

---

## 🧩 Contexto

Uma clínica de estética precisa de um sistema simples para seus clientes agendarem horários online, sem precisar ligar ou mandar mensagem.

---

## 👤 Usuários

- **Cliente:** agenda, cancela e visualiza seus agendamentos
- **Profissional:** visualiza sua agenda do dia/semana, confirma ou recusa agendamentos
- **Admin:** gerencia profissionais e serviços cadastrados

---

## ✅ Funcionalidades Core (obrigatórias)

- Cadastro e login de clientes e profissionais
- Cadastro de serviços (nome, duração, preço)
- Calendário de disponibilidade por profissional
- Agendamento: cliente escolhe serviço → profissional → data/hora disponível
- Visualização de agendamentos (cliente vê os seus, profissional vê os dele)
- Cancelamento com motivo

---

## 💡 Funcionalidades Extras (bônus)

- Notificação por e-mail ao agendar/cancelar (use Resend ou Nodemailer)
- Histórico de serviços realizados
- Avaliação após o serviço

---

## 🎨 Design

Crie o design vocês mesmos no Figma antes de implementar. O design conta na avaliação de UX.

---

## 🔧 Stack sugerida

- Backend: Node.js + Express ou Python + FastAPI
- Banco: PostgreSQL
- Frontend: HTML/CSS/JS ou React
