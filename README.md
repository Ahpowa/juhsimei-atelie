# Juh Simei Ateliê — Site Portfólio

Site estático em HTML puro (sem build, sem dependências) com a galeria de trabalhos do ateliê.

## Como publicar no GitHub Pages

1. Crie um repositório novo em github.com/new (ex: `juhsimei-atelie`), público.
2. Faça upload de **todos** os arquivos desta pasta (`index.html`, `README.md` e a pasta `images/` inteira, mantendo os arquivos dentro dela) usando **Add file → Upload files**. Arraste a pasta `images` junto — o GitHub preserva a estrutura de pastas.
3. Confirme o commit.
4. Vá em **Settings → Pages**.
5. Em **Branch**, selecione `main` e a pasta `/ (root)` → **Save**.
6. Em 1–2 minutos o site estará no ar em:
   `https://SEU-USUARIO.github.io/juhsimei-atelie/`

## Estrutura

```
index.html      → site inteiro (HTML + CSS + JS)
images/          → 20 fotos reais dos trabalhos + logo
```

## Atualizar depois

Para trocar ou adicionar fotos: suba o novo arquivo em `images/` e referencie o nome dele dentro do `index.html`, nas seções `hero-collage`, `about-photo` ou `gallery-grid`.
