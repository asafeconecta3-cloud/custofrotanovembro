# Custofrota Novembro — versão independente no GitHub

Dashboard Gerencial de Custos da Frota da **NC Transportes**, espelhado a partir da versão publicada em
`https://custofrotanovembro.lovable.app` para permitir edição e publicação **pelo GitHub, sem consumir créditos do Lovable**.

## O que está aqui

- `index.html` — HTML completo (SSR) da versão publicada, sem o selo/telemetria do Lovable, com todos os caminhos de mídia e estilos apontando para arquivos locais.
- `assets/` — CSS, bundles JS, favicon e imagem OG (tudo local, sem depender de `/__l5e/` do Lovable).
- `.github/workflows/pages.yml` — publicação automática via **GitHub Pages** a cada push em `main`.

## Como editar

1. Edite `index.html` (conteúdo, textos, metatags SEO, links) e `assets/styles-BOkM7Hyw.css` (visual).
2. Os dados da frota (custos, veículos, motoristas, km) estão embutidos no bundle `assets/routes-D3TsBpIF.js`.
3. Teste localmente: `npx serve .` ou `python -m http.server 8080`.
4. `git add . && git commit -m "..."` && `git push origin main`.

> Nota: este é o build publicado (HTML + CSS + JS), não o código-fonte TSX original do projeto Lovable.
> Para alterações estruturais profundas em React, vale migrar para um projeto Vite/React no GitHub.

## Publicação

Após o primeiro push em `main`, ative em **Settings → Pages → Build and deployment → Source: GitHub Actions**.
O site ficará disponível em `https://asafeconecta3-cloud.github.io/custofrotanovembro/`.
