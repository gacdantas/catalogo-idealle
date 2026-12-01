# Catálogo Idealle — site independente do Canva

Site estático pronto para hospedagem no GitHub Pages. As imagens dos 44 produtos foram extraídas do catálogo Idealle 2023 fornecido e estão armazenadas localmente no repositório. O site não consulta mais o PDF externo nem usa PDF.js.

## Estrutura

```text
idealle-site/
├── index.html
├── README.md
└── assets/
    ├── logo-grupo-protazio.png
    └── produtos/
        ├── 20105.jpg
        ├── 20108.jpg
        └── ... (44 imagens)
```

## Publicar no GitHub Pages

1. Extraia o ZIP.
2. Envie todo o conteúdo da pasta `idealle-site` para a raiz do repositório GitHub (incluindo `assets`).
3. Abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
5. Aguarde a publicação e acesse o endereço indicado pelo GitHub.

## Independência

- Não depende do Canva nem de caminhos `_assets` do Canva.
- Logo e imagens dos produtos são arquivos locais.
- Não depende do PDF do fabricante em tempo de execução.
- Não usa PDF.js.
- As funções do catálogo, filtros, detalhes, orçamento e WhatsApp permanecem no `index.html`.

As fontes tipográficas podem ser solicitadas ao Google Fonts; se o visitante estiver offline, o navegador usará fontes de reserva. O funcionamento do catálogo e as imagens não dependem disso.
