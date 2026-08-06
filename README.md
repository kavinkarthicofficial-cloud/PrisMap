<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Firebase-Backend-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Konva.js-Canvas-FF6B6B?style=for-the-badge" alt="Konva.js" />
</p>

# 🎨 PrisMap

PrisMap — Infinite collaborative canvas built with Next.js, React, Konva.js and Firebase. Interactive editor with auto-save, shareable canvas URLs, high-res export, and a polished glassmorphism UI.


---

## Live demo

Live demo: https://<your-vercel-domain>.vercel.app  (replace with production URL after deploy)


---

## Quick highlights

- Real-time persistence: debounced auto-save to Firestore and image storage in Firebase Storage.
- Infinite pan & zoom canvas with undo/redo, layer management, and performant rendering via Konva.
- Google Sign-In (Firebase Auth) + per-user dashboard and shareable canvas links.
- Export to high-resolution PNG/JPEG.


---

## Quick demo for reviewers (1–2 minutes)

1) Sign in with Google → Dashboard → Create New Canvas
2) Use Pen / Text / Image Upload → Export as PNG to verify export & persistence
3) (Optional) Inspect Firestore console to view saved canvas documents in `canvases` collection


---

## Install & run locally

1) Clone

```bash
git clone https://github.com/kavinkarthicofficial-cloud/PrisMap.git
cd PrisMap
```

2) Install dependencies

```bash
npm ci
```

3) Create `.env.local` with your Firebase config (example below)

4) Run

```bash
npm run dev
```

5) Open http://localhost:3000 and sign in with Google


---

## Example `.env.local` (do NOT commit)

```
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
```


---

## Vercel deployment (recommended)

- Create a Vercel project and connect your GitHub repo.
- Set the environment variables (the same `NEXT_PUBLIC_*` keys) in the Vercel project settings.
- Framework preset: Next.js. Build command: `npm run build`. Output: default.
- Deploy from the branch `polish/readme-deploy` (or `main`) and paste the production URL into this README Live demo field after deployment.


### Vercel CLI quick deploy (optional)

1) `npm i -g vercel`
2) `vercel login`
3) `vercel --prod` (follow prompts; set environment variables in the Vercel dashboard or via `vercel env`)


---

## How to evaluate quickly (for reviewers)

1) Sign in with Google → Dashboard → Create New Canvas
2) Draw shapes, add text, upload an image, then export as PNG to verify persistence + export
3) Check Firestore `canvases` documents to inspect stored elements (if reviewing with access to the same Firebase project)


---

## Full documentation

For full technical documentation, architecture diagrams, UML and detailed feature list see the original project documentation in this repository (below). The full README contains detailed architecture diagrams, sequence diagrams, and the project structure.


---

## License

This project is available under the MIT License — see the LICENSE file.


---

<p align="center">
  <sub>Built with ❤️ by the PrisMap Team</sub>
</p>
