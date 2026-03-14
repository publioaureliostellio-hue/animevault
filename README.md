# AnimeVault — Guida pubblicazione su Play Store

## File da caricare su GitHub

```
animevault/
├── index.html
├── manifest.json
├── sw.js
└── icons/
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-144.png
    ├── icon-152.png
    ├── icon-192.png
    ├── icon-384.png
    └── icon-512.png
```

---

## Step 1 — Crea le icone

Hai bisogno di un'icona quadrata dell'app in 8 dimensioni.
Usa **realfavicongenerator.net** o **pwabuilder.com/imageGenerator**:
- Carica un'immagine quadrata almeno 512x512 (il logo hanko rosso di AnimeVault va benissimo)
- Scarica il pacchetto e metti i file nella cartella `icons/`

---

## Step 2 — Carica su GitHub Pages

1. Crea account su github.com (gratis)
2. **New repository** → nome: `animevault` → Public
3. Carica tutti i file (index.html, manifest.json, sw.js, cartella icons/)
4. **Settings → Pages → Source: main branch → Save**
5. Dopo 1-2 minuti l'app sarà live su:
   `https://TUONOME.github.io/animevault/`

---

## Step 3 — PWABuilder

1. Vai su **pwabuilder.com**
2. Incolla l'URL GitHub Pages
3. Clicca **Start** — analizza il manifest e il service worker
4. Se tutto è verde → **Package for stores → Google Play**
5. Scarica il pacchetto `.zip` che contiene l'AAB firmato

---

## Step 4 — Google Play Console

1. Crea account su **play.google.com/console** (25$ una tantum)
2. **Crea app** → nome AnimeVault → categoria Intrattenimento
3. Carica l'AAB in **Produzione** o prima in **Test interno**
4. Compila: descrizione, screenshot (almeno 2), icona 512x512
5. **Revisione** → Google approva in genere entro 24-48h

---

## Note

- Il `localStorage` funziona normalmente nella WebView di PWABuilder
- Il service worker garantisce funzionamento **offline** dopo il primo caricamento
- Per aggiornamenti: modifica i file su GitHub, PWABuilder genera un nuovo AAB
