# 🎵 SONIC DNA — Analizzatore Musicale AI

## Perché serve un server?
I browser bloccano le chiamate dirette all'API Anthropic per sicurezza (CORS).
Questo progetto include un server Node.js che fa da proxy: l'HTML chiama `/api/analyze`
sul tuo server, e il server chiama Anthropic con la tua API key.

---

## 🚀 Deploy su Railway (CONSIGLIATO — gratis)

1. Vai su [railway.app](https://railway.app) e accedi con GitHub
2. Clicca **New Project → Deploy from GitHub repo**
3. Carica questa cartella su GitHub oppure usa **Deploy from local** trascinando lo zip
4. Nella sezione **Variables** aggiungi:
   ```
   ANTHROPIC_API_KEY = sk-ant-xxxxxxxxxxxxxxxxxxxx
   ```
5. Railway avvierà automaticamente il server → ottieni un URL pubblico ✅

---

## 🚀 Deploy su Render (gratis)

1. Vai su [render.com](https://render.com) e accedi con GitHub
2. **New → Web Service → Connect repository**
3. Impostazioni:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
4. Nella sezione **Environment Variables** aggiungi:
   ```
   ANTHROPIC_API_KEY = sk-ant-xxxxxxxxxxxxxxxxxxxx
   ```
5. Clicca **Create Web Service** → ottieni un URL pubblico ✅

---

## 🚀 Deploy su Heroku

```bash
heroku create sonic-dna-app
heroku config:set ANTHROPIC_API_KEY=sk-ant-xxxxxxxxxxxxxxxxxxxx
git push heroku main
```

---

## 💻 Sviluppo locale

```bash
npm install
ANTHROPIC_API_KEY=sk-ant-xxx node server.js
# oppure su Windows:
set ANTHROPIC_API_KEY=sk-ant-xxx && node server.js
```

Apri http://localhost:3000

---

## 📁 Struttura

```
sonic-dna/
├── server.js          ← Server Node.js (proxy per Anthropic)
├── package.json       ← Dipendenze
├── public/
│   └── index.html     ← Frontend (chiama /api/analyze)
└── README.md
```

## 🔑 Dove trovo la API key?
Vai su https://console.anthropic.com → API Keys → Create Key
