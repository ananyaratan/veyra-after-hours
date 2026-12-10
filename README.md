# Deed & Disorder • After Hours

Open-world three.js game in a single file (`index.html`, three.js is bundled inside).

## Run locally
With Node.js/npm installed, run this from the project folder:

```sh
npx serve . --listen 4173
```

Open <http://localhost:4173> in a desktop browser. Press `Ctrl+C` in the
terminal to stop the server. You can also open `index.html` directly.

## Deploy to Vercel
With Node.js/npm and a Vercel account available, run this from the project
folder:

```powershell
npx vercel --prod
```

On the first run, sign in if prompted and follow the prompts to create or link
the Vercel project. The site is static and needs no build step.

## Controls
- WASD move · Shift run · Space jump · Drag look · E interact · H phone · P pause
- Driving: W/S gas/reverse · A/D steer · Space brake · E exit
- Free roam: **T** steal any car · **E** at a sign to buy a home · **G** at the helipad to fly
- Helicopter: W/S forward/back · A/D turn · Space climb · Shift descend · G land (below 3 m)

Saves are stored in your browser (localStorage).
