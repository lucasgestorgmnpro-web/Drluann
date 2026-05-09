# Dr. Luan Navarro — SPA (Vite + React Router) para Vercel

Versão estática (SPA) do site, pronta para deploy na Vercel.
Mesma UI, animações Framer Motion e Tailwind preservados.

## Rodar localmente

```bash
npm install
npm run dev
```

## Deploy na Vercel

1. Crie um repositório novo no GitHub e suba este projeto.
2. Em vercel.com → **Add New… → Project** → importe o repo.
3. Framework Preset: **Vite** (auto-detectado).
   - Build Command: `npm run build`
   - Output Directory: `dist`
4. Deploy. O `vercel.json` já cuida do roteamento SPA (rewrite para `index.html`).

Pronto. Sem variáveis de ambiente necessárias.

## Estrutura

- `src/pages/Home.tsx` — página única (portada de `routes/index.tsx`).
- `src/components/` — componentes (Logo, BeforeAfterSlider, FloatingWhatsApp, Reveal, ui/*).
- `src/assets/` — imagens `.webp`.
- `src/styles.css` — Tailwind v4 + tokens de design.
