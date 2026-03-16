# 🛠️ Configuração do Ambiente de Desenvolvimento

> Siga este guia **antes** de começar qualquer fase. Não pule etapas.

---

## 1. Git & GitHub

### Instalar o Git
- **Windows:** [git-scm.com/download/win](https://git-scm.com/download/win)
- **macOS:** `brew install git`
- **Linux:** `sudo apt install git`

### Configurar identidade
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

### Autenticar no GitHub via SSH
```bash
ssh-keygen -t ed25519 -C "seu@email.com"
cat ~/.ssh/id_ed25519.pub
# Cole a chave em: github.com → Settings → SSH Keys
```

---

## 2. Node.js via nvm

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
# Reabrir o terminal, depois:
nvm install 20
nvm use 20
node -v   # v20.x.x
```

---

## 3. Python via pyenv

```bash
curl https://pyenv.run | bash
pyenv install 3.12
pyenv global 3.12
python3 --version  # Python 3.12.x
```

---

## 4. VS Code + Extensões

Baixe em [code.visualstudio.com](https://code.visualstudio.com/)

Extensões recomendadas (instale pelo Ctrl+Shift+X):
- Prettier, ESLint, GitLens
- Python (Microsoft)
- Thunder Client
- Docker

---

## 5. Docker

- [docs.docker.com/get-docker](https://docs.docker.com/get-docker/)

```bash
docker --version
docker compose version
```

---

## 6. Fork & Clone

```bash
# Após fazer o fork pelo GitHub:
git clone git@github.com:SEU_USUARIO/edge-bootcamp.git
cd edge-bootcamp
git remote add upstream git@github.com:EDGE-org/edge-bootcamp.git
git remote -v
```

✅ **Pronto!** Vá para a [Fase 0 — Onboarding](../fase-0-onboarding/README.md).
