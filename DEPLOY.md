# 🚀 EHBO Simulator - Online zetten via Vercel

Dit project is helemaal klaar om online te zetten via **Vercel**.

## 🔧 Wat je nodig hebt
- Een (gratis) Vercel-account: [https://vercel.com/signup](https://vercel.com/signup)
- Geen installatie nodig — alles gebeurt online.

## 📦 Stappen
1. Ga naar [https://vercel.com/dashboard](https://vercel.com/dashboard)
2. Klik op **“Add New Project” → “Import Project”**
3. Kies **“Upload Folder”**
4. Upload de volledige map of het ZIP-bestand `ehbo-simulator-vercel-ready.zip`
5. Vercel herkent automatisch:
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Framework Preset: **Vite**
6. Klik op **Deploy** 🎉

Binnen enkele seconden verschijnt je site live, bijvoorbeeld op:
```
https://ehbo-simulator.vercel.app
```

## 🧩 Problemen oplossen
- Als Vercel vraagt om een framework: kies **Vite**.
- Als de build mislukt: controleer of `vite.config.ts` aanwezig is (die zit hier al bij).
- Je kunt later een eigen domeinnaam koppelen via Vercel (gratis subdomein inbegrepen).

Veel succes met je online EHBO-game! 💪
