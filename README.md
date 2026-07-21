# 📋 Scheda di Sopralluogo ICT - WebApp

Applicazione web per la compilazione delle **Schede di Sopralluogo ICT** nelle scuole, basata sul formato IFEP.

## 🚀 Deploy Rapido

### Opzione 1: GitHub Pages (Gratis, consigliata)

1. Crea un nuovo repository su GitHub
2. Carica i 3 file (`index.html`, `manifest.json`, `sw.js`) nella root del repository
3. Vai su **Settings → Pages → Source**
4. Seleziona **Deploy from a branch → main → / (root)**
5. Clicca **Save**
6. L'app sarà raggiungibile su: `https://TUO-USERNAME.github.io/nome-repo/`

### Opzione 2: Netlify (Gratis)

1. Vai su [netlify.com](https://netlify.com) e accedi
2. Trascina la cartella contenente i 3 file nella dashboard
3. L'app sarà online in pochi secondi con un URL tipo `https://sopralluogo-ict-abc123.netlify.app`

### Opzione 3: Vercel (Gratis)

1. Vai su [vercel.com](https://vercel.com) e accedi con GitHub
2. Importa il repository
3. Clicca **Deploy**
4. L'app sarà online istantaneamente

### Opzione 4: Cloudflare Pages (Gratis)

1. Vai su [pages.cloudflare.com](https://pages.cloudflare.com)
2. Connetti il tuo account GitHub
3. Seleziona il repository
4. Clicca **Save and Deploy**

---

## 📁 Struttura File

```
sopralluogo-ict-webapp/
├── index.html      ← Applicazione completa (HTML + CSS + JS)
├── manifest.json   ← Configurazione PWA (icona, tema, nome)
├── sw.js           ← Service Worker per funzionamento offline
└── README.md       ← Questo file
```

---

## ✨ Funzionalità

| Feature | Descrizione |
|---------|-------------|
| 📊 **Dashboard** | Panoramica con contatori aule, PC, anomalie |
| 🖥️ **Rack** | Gestione rack e apparati di rete |
| 🌐 **Rete** | Modem, firewall, captive portal, filtri |
| 🗄️ **Server** | Specifiche tecniche, checkbox sicurezza |
| 💻 **PC Segreteria** | Inventario PC con toggle antivirus/crittografia |
| 🏫 **Aule** | 50 aule con LIM, monitor, problematiche |
| 🔬 **Laboratori** | Laboratori dinamici con postazioni |
| ✅ **Checklist** | 9 voci di verifica (AD, 2FA, crittografia...) |
| 💾 **Export JSON** | Esporta tutti i dati in JSON |
| 📄 **Report** | Genera report testuale riassuntivo |
| 🔄 **Auto-save** | Salvataggio automatico in localStorage |
| 📱 **PWA** | Installabile su telefono, funziona offline |

---

## 📱 Installazione su Telefono

### Android (Chrome)
1. Apri l'app nel browser
2. Clicca i **3 puntini → Aggiungi a schermata Home**
3. Conferma l'installazione

### iOS (Safari)
1. Apri l'app nel browser
2. Clicca il pulsante **Condividi → Aggiungi a Home**
3. Conferma l'installazione

---

## 🔒 Privacy

Tutti i dati vengono salvati **localmente** nel browser (localStorage). Nessun dato viene inviato a server esterni. L'app funziona completamente offline dopo il primo caricamento.

---

## 🛠️ Tecnologie

- HTML5 + CSS3 (nessun framework esterno)
- JavaScript vanilla (nessuna dipendenza)
- Service Worker per caching offline
- Web App Manifest per installazione PWA
- localStorage per persistenza dati

---

**IFEP - Soluzioni ICT, Manutenzione & Formazione**
Via Appia Snc, presso Centro commerciale "IL MOLINO" Ed. Business
3° Piano 80029 Sant'Antimo (NA)
Tel. 081.8958455 – 081.5050634
www.ifep.it – info@ifep.it
