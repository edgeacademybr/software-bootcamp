# 🏗️ Projeto Final — Fase 4

**Entregável:** Projeto fullstack público com deploy real  
**Prazo:** Final da semana 14

---

## 🎯 O que entregar

O projeto das fases anteriores agora:
- Rodando em containers Docker
- Com pipeline CI/CD no GitHub Actions
- Deployado e acessível por URL pública

---

## 📐 Checklist de Entrega

### Docker
- [ ] `Dockerfile` do backend com boas práticas (Alpine, non-root, cache de layers)
- [ ] `docker-compose.yml` subindo app + banco com um comando
- [ ] `.dockerignore` configurado
- [ ] `docker compose up --build` funciona do zero numa máquina limpa

### CI/CD
- [ ] GitHub Actions rodando a cada push na main e em PRs
- [ ] Pipeline executa os testes automaticamente
- [ ] Badge de status do CI no README do projeto
- [ ] Deploy automático ao merge na main

### Produção
- [ ] Aplicação acessível por URL pública
- [ ] Variáveis de ambiente configuradas no serviço de deploy (não no código)
- [ ] HTTPS funcionando (a maioria dos serviços oferece automaticamente)

---

## 🌐 Serviços de Deploy Recomendados

| Serviço | Melhor para | Free tier |
|---|---|---|
| [Railway](https://railway.app/) | Backend + banco | ✅ |
| [Render](https://render.com/) | Backend | ✅ |
| [Fly.io](https://fly.io/) | Docker nativo | ✅ |
| [Vercel](https://vercel.com/) | Frontend | ✅ |
| [Supabase](https://supabase.com/) | PostgreSQL | ✅ |

---

## 🎯 Critérios de Avaliação

| Critério | Peso |
|---|---|
| Docker funcionando corretamente | 35% |
| Pipeline CI/CD configurado e verde | 35% |
| Deploy público acessível | 20% |
| Documentação de deploy no README | 10% |
