# Arkam Horizon Capital — sito web

Sito ufficiale di Arkam Horizon Capital L.L.C-FZ, Dubai.
Tutto il sito è in un unico file: `index.html` (immagini, logo e testi IT/EN inclusi).

## Pubblicazione con GitHub Pages
1. Carica `index.html`, `.nojekyll` e questo README nella radice del repository.
2. Settings → Pages → Source: **Deploy from a branch** → Branch: **main** / **(root)** → Save.
3. Settings → Pages → Custom domain: inserisci il dominio (es. `www.tuodominio.com`) → Save.
4. Quando il certificato è pronto, spunta **Enforce HTTPS**.

## DNS da impostare presso il registrar del dominio
| Tipo  | Nome | Valore |
|-------|------|--------|
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |
| CNAME | www  | sxcproject.github.io |

Sito pubblicato su: https://sxcproject.github.io/arkam-horizon-site/  
La propagazione DNS può richiedere da pochi minuti a 24 ore.

## Aggiornare il sito
Sostituisci `index.html` con la nuova versione e fai commit: il sito si aggiorna in 1–2 minuti.
