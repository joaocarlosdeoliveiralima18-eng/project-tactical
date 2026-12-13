# Project Tactical

FPS tático 5v5 (CT x TR, carga nos sites A/B) que roda direto no navegador do celular.
Site estático: um único `index.html` (usa Three.js r128 via CDN).

## Publicar no GitHub + Vercel
1. GitHub: crie um repositório novo (ex.: `project-tactical`) e envie estes arquivos (Add file > Upload files).
2. Vercel (vercel.com, entre com o GitHub): Add New > Project > escolha o repositório > Deploy.
   - Framework Preset: **Other**. Build Command e Output Directory: deixe vazios.
3. A Vercel dá um link `https://seu-projeto.vercel.app`. Abra no celular (modo paisagem).
Cada vez que você atualizar o `index.html` no GitHub, a Vercel publica de novo sozinha.

Dados do jogador (nível, pontos, skins) ficam salvos no próprio aparelho (localStorage).
Multiplayer online ainda não existe.
