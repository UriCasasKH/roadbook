# Roadbook futboler ⚽

Planificador i quadern de viatge per a rutes de futbol: partits (triats i candidats), tours d'estadi, vols, hotels per nit, càlcul de viabilitat entre desplaçaments, despeses compartides estil Tricount i seguiment d'entrades.

## Com fer-lo servir online (GitHub Pages)

1. Puja aquest contingut al repositori.
2. Al repositori: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / carpeta `/ (root)` → Save**.
3. Al cap d'un parell de minuts tindràs l'app a `https://<usuari>.github.io/<repositori>/`.
4. Comparteix aquest enllaç amb els companys de viatge.

## Important: com es desen les dades

- `index.html` és **autònom** (tot el codi va inclòs). Les dades es desen al **navegador de cada persona** (`localStorage`): cadascú té la seva còpia i **no se sincronitzen soles** entre dispositius.
- Per compartir dades: botó **Exporta** (descarrega un `roadbook.json`) → envia'l al grup → els altres fan **Importa**.
- El "Radar d'entrades" (cerca web via Claude) només funciona dins de l'artefacte de Claude; en aquesta versió web queda desactivat.

## Estructura

- `index.html` — app llesta per publicar (compilada i minificada)
- `src/roadbook.jsx` — codi font del component
- `src/entry.jsx` — punt d'entrada i adaptador d'emmagatzematge
- Per recompilar: `npm install && npx esbuild src/entry.jsx --bundle --minify --loader:.jsx=jsx --define:process.env.NODE_ENV='"production"' --outfile=bundle.js` i regenera `index.html` incrustant `bundle.js`.
