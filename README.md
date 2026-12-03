# Site 8P Gestão & Negócios

Site em **Jekyll** (compilado automaticamente pelo GitHub Pages) hospedado em `https://8pqualidade.com.br`.
Home focada em **Assistência Técnica e Pós-Vendas**; demais conteúdos em páginas próprias; blog com editor
(Decap CMS + DecapBridge) e versão em inglês em `/en/`.

## Estrutura

```
index.html                  Home (assistência técnica)          → /
sobre/ solucoes/ cases/ contato/                                 → páginas institucionais
segmentos/ (+12 páginas)    Um segmento por página (lista e ordem em _data/segments.yml)
marcelo-alberico/           Trajetória do fundador: escopo de trabalho e currículo (SEO de pessoa)
noticias/  _posts/  _guias/ Blog, artigos e guias para download (editados pelo CMS em /admin/)
en/                         Versão em inglês de todas as páginas acima (blog continua em PT)
landing.html                Landing de anúncios (noindex, HTML puro, não passa pelo Jekyll)
_layouts/ _includes/        Layouts, menu, rodapé, formulário, ícones, player de vídeo
_data/ui.yml                Menu e textos do rodapé (PT e EN)
_data/form.yml              Textos do formulário (PT e EN)
_data/segments.yml          Segmentos: menu, home, índice e escopo na página do fundador
_data/clients.yml           Logos dos clientes
assets/css/                 style.css (base), noticias.css (blog), pages.css (novas páginas)
_legacy/index-v1.html       Home antiga (referência para rollback; não é publicada)
```

## Como editar

- **Menu/rodapé:** `_data/ui.yml` (cada idioma tem a sua lista).
- **Texto de uma página:** editar o `index.html` da pasta correspondente (PT) e o espelho em `en/`.
- **Segmentos:** cada página tem os textos no cabeçalho (front matter) do arquivo; o layout é `_layouts/segmento.html`.
  Para incluir ou reordenar segmentos, editar também `_data/segments.yml`.
- **Cores:** azul-marinho, branco e laranja; as variáveis estão no topo de `assets/css/style.css` e as do modo escuro (botão no cabeçalho) no fim do arquivo.
- **Vídeo da home:** `_includes/yt-lite.html` (ID do YouTube na chamada dentro de `index.html` e `en/index.html`).
  O YouTube só é carregado quando a pessoa clica no player.
- **Notícias e guias:** pelo editor em `/admin/` (login pela DecapBridge).

## SEO e idioma

- `<head>` central em `_includes/head-meta.html`: título, descrição, canonical, hreflang (PT/EN), Open Graph e dados
  estruturados da organização (`Organization`, `WebSite`). Páginas específicas trazem `Service`, `VideoObject`,
  `ProfilePage/Person`, `BlogPosting`.
- Cada página define `seo_title`, `description`, `lang` e `alt_url` (versão no outro idioma) no front matter.
- `sitemap.xml` e `feed.xml` são gerados automaticamente (plugins `jekyll-sitemap` e `jekyll-feed`).
- Ícones do navegador/Google: `favicon.ico` e `assets/img/icon-*.png` (monograma em fundo preto).

## Rollback (voltar para a home institucional anterior)

A reestruturação foi entregue em **um único merge** na `main`, e a versão anterior está marcada com a tag
`v1-site-institucional`. Os posts publicados pelo editor (commits do Tauã) **não são afetados** pelo rollback.

Desfazer só a reestruturação (recomendado):

```
git fetch --tags
git revert -m 1 <SHA-do-merge>    # o SHA está na tag v2-nova-home: git rev-parse v2-nova-home
git push
```

Voltar o site inteiro ao estado antigo (descarta tudo que veio depois, inclusive novos posts):

```
git checkout main
git reset --hard v1-site-institucional
git push --force-with-lease
```

Depois do push, o GitHub Pages republica em 1–2 minutos.

## Analytics e anúncios

GTM (`GTM-PCXPNQ3J`), GA4 (`G-EH4SXFGJJ1`) e Google Ads (`AW-18413909620`) estão em `_includes/head-meta.html`
(páginas do Jekyll) e em `landing.html`. Atenção: GA4 e Ads carregam por `gtag.js` **e** o container do GTM pode
ter as mesmas tags — evitar configurar a mesma tag nos dois lugares (contagem em dobro).

## Formulário de leads

Envia direto para o WhatsApp da 8P (+55 11 99473-3883) com os dados preenchidos (`assets/js/main.js`).
Nas páginas em inglês a mensagem sai em inglês.

## Créditos

Ícones lineares: conjunto Feather (licença MIT).
