# Aldeias Palace Hotel — Protótipo de site

Protótipo navegável (Fase Presentation do framework DXA) do futuro site do
Aldeias Palace Hotel — Tucumã, PA.

## O que é este arquivo

`index.html` é um site estático de página única (HTML + CSS + JS, sem build
step). Reproduz a estrutura real que o site final teria: hero, diagnóstico,
cultura local, estrutura do hotel, exemplos de animação, localização (mapa
real do Google Maps), avaliações, estratégia de engajamento, checklist de
configuração, processo do projeto e contato.

Serve para validar com o cliente antes de entrar na Fase Development.

## Como publicar no Vercel

1. Suba este repositório para o GitHub (veja abaixo).
2. Em https://vercel.com, clique em "Add New Project" e importe o
   repositório.
3. Framework preset: "Other" — não há build step, é HTML estático.
4. Output directory: raiz do projeto (deixe em branco ou `.`).
5. Deploy. O Vercel serve `index.html` automaticamente na raiz do domínio.

## Como subir para o GitHub

```bash
cd aldeias-palace-site
git init
git add .
git commit -m "Prototipo inicial do site"
git branch -M main
git remote add origin https://github.com/jsramos009/Projeto-Alfa-Palace.git
git push -u origin main
```

antes (sem README) em https://github.com/new.

## Status do projeto (framework DXA)

Discovery, Strategy, Architecture, Experience, Design e Presentation
concluídos. Próximas fases: Development (site em produção) e Growth
(otimização contínua pós-lançamento).

## Placeholders a substituir na Fase Development

- Logo: monograma provisório em SVG — substituir pela identidade visual
  definitiva da Fase Design.
- Fotos: imagens ilustrativas do Unsplash — substituir por fotografia real
  do hotel e da região.
- Textos: copy de venda para validação — refinar com o cliente na Fase
  Strategy/Experience.
