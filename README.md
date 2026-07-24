# Disc Golf LATAM — sitio (público)

Esta carpeta es el contenido completo del sitio: la edición en vivo (`index.html`), las 5 ediciones de archivo (2021–2025) y la página que las conecta (`archivo.html`). Todo enlazado correctamente entre sí — no hay que tocar nada más antes de subir.

## Subir por primera vez (repo nuevo bajo tu organización DesdeLaLinea)

```bash
cd sitio
git init
git add .
git commit -m "Primera versión: edición en vivo + archivo 2021-2025"
git branch -M main
git remote add origin https://github.com/DesdeLaLinea/disc-golf-latam.git
git push -u origin main
```

(Si el repo `disc-golf-latam` todavía no existe en la organización, creálo primero en github.com — vacío, sin README ni licencia, para que no choque con este `git push`.)

## Activar GitHub Pages

1. En el repo → **Settings → Pages**.
2. En "Build and deployment" → Source: **Deploy from a branch**.
3. Branch: **main**, carpeta: **/ (root)**.
4. Guardar. La URL queda como `https://desdelalinea.github.io/disc-golf-latam/` (tarda 1-2 minutos en activarse la primera vez).

## Actualizar cada mes

```bash
cd sitio
# editá el objeto EDICION dentro de index.html con los datos del mes
git add index.html
git commit -m "Edición de [mes] [año]"
git push
```

## Si más adelante querés dominio propio

En Settings → Pages hay un campo "Custom domain" — ahí se apunta el DNS de `disgolflatam.com` (o el dominio que elijas) al `desdelalinea.github.io`. No hace falta tocar nada de este código para eso.
