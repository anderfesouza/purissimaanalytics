# Puríssima Analytics — Demo (protótipo)

Protótipo navegável gerado no Claude Design, pronto para publicação estática (GitHub Pages, Vercel, Netlify).

## Conteúdo
- `index.html` — o protótipo (6 telas, tema claro/escuro).
- `support.js` — runtime que renderiza o protótipo.
- `assets/` — logotipo e unicórnio da Puríssima.
- `.nojekyll` — garante que o GitHub Pages sirva todos os arquivos.

## Como funciona
O `support.js` carrega o React (18.3.1) do unpkg.com e inicializa o protótipo automaticamente.
➜ Precisa estar **publicado em HTTP(S) e com internet** para renderizar (não abre via `file://`).

## Publicar no GitHub Pages
1. Crie um repositório **vazio** chamado `purissimaanalytics` em github.com (sem README).
2. No terminal, dentro desta pasta:
   ```bash
   git remote add origin https://github.com/SEU-USUARIO/purissimaanalytics.git
   git push -u origin main
   ```
3. No GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)`**.
4. Em ~1 min o demo fica em: `https://SEU-USUARIO.github.io/purissimaanalytics/`

> Observação: no plano gratuito, o Pages exige repositório **público**. O protótipo usa apenas **dados de exemplo** (fictícios).
