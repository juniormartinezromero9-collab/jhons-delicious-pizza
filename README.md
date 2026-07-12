# John's Delicious Pizza — Sitio Web

Sitio web interactivo de una sola página (HTML/CSS/JS puro, sin dependencias de build) para John's Delicious Pizza, ubicado en Factory Rd, St. John's, Antigua.

## Contenido
- `index.html` — sitio completo (menú interactivo, carrito, galería, reseñas, mapa y formulario de contacto).
- `vercel.json` — configuración mínima para desplegar como sitio estático en Vercel.

## Publicar en Vercel
1. Sube este repositorio a GitHub (ver pasos abajo).
2. Entra a https://vercel.com → "Add New Project".
3. Selecciona el repositorio `jhons-delicious-pizza`.
4. Framework Preset: **Other** (sitio estático). No requiere Build Command ni Output Directory.
5. Haz clic en **Deploy**.

## Subir a GitHub manualmente
```bash
git init
git remote add origin https://github.com/juniormartinezromero9-collab/jhons-delicious-pizza.git
git add .
git commit -m "Sitio web John's Delicious Pizza"
git branch -M main
git push -u origin main
```
