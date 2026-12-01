# FantAnalytics — deploy statico

## File
- `index.html`: sito statico
- `listone_serie_a_2026_27.csv`: dataset listone caricato automaticamente

## Pubblicazione su Vercel
1. Crea un repository GitHub e carica questi due file nella root.
2. In Vercel scegli **Add New → Project**, importa il repository GitHub.
3. Framework preset: **Other**; Build Command vuoto; Output Directory `.`.
4. Premi Deploy.

Il sito carica automaticamente il CSV dalla stessa cartella. Per aggiornare il listone, sostituisci il CSV e fai commit/push.
