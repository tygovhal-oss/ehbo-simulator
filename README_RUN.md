# EHBO Simulator - Klaar om te draaien (instructies)

Ik heb de bestanden uit je upload gecontroleerd. Dit project is een web-app gebouwd met Vite + React + TypeScript. Hieronder staan stapsgewijze instructies om de game **lokaal** te spelen.

## Benodigdheden
- Node.js (aanbevolen LTS-versie, bijv. 18.x of 20.x). Je kunt het installeren via https://nodejs.org/
- Terminal / Command Prompt

## Ontwikkelomgeving (snelle manier)
1. Open een terminal in de map `EHBO_simulator_extracted` (deze map zit in de zip die je net hebt gekregen).
2. Installeer dependencies:
   ```bash
   npm install
   ```
   of, als je `npm` niet vertrouwt, gebruik:
   ```bash
   npm ci
   ```
3. Start de ontwikkelserver:
   ```bash
   npm run dev
   ```
4. Open je browser en ga naar: `http://localhost:5173/` (of het adres dat in de terminal verschijnt).

## Productie (builden en lokaal bekijken)
1. Bouw de productieversie:
   ```bash
   npm run build
   ```
2. Bekijk de build lokaal (Vite's preview):
   ```bash
   npm run preview
   ```
   of serveer de map `dist/` met een statische server (zoals `serve` of `http-server`).

## Als je geen Node.js wilt installeren
- Je kunt het project op een online host plaatsen (bijv. Netlify, Vercel, GitHub Pages) — dat vereist wel dat je het bouwproces uitvoert in het platform.
- Als je wilt, kan ik je begeleiden bij het deployen naar Netlify/Vercel of een kant-en-klare `dist/` build maken als je me toestaat Node.js-commando's lokaal hier te laten uitvoeren (nu is dat niet mogelijk).

## Problemen / Fouten
- Als `npm install` fouten geeft: zorg dat je Node versie recent is (>=18), en kopieer de foutmelding naar mij zodat ik help.
- Als poort 5173 al in gebruik is: zoek de alternatieve URL in de terminal of stop de andere service.

Als je wilt, kan ik:
- Stap-voor-stap screenshots of een korte handleiding maken.
- Helpen deployen naar Vercel/Netlify (ik kan de exacte commando's en instellingen geven).
- Controleren of er een `dist/`-map in het zip staat (nu niet), of proberen lokaal te bouwen (hiervoor heb ik toestemming en de mogelijkheid om Node te gebruiken — vraag maar).

Succes! 
