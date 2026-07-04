# hugo-duality

Two-voice personal site theme for Hugo. One narrow editorial column, hairline
rules, no shadows. Two axes:

- **Theme**: light / dark / auto (☀ toggle, persisted in `localStorage`)
- **Mode**: product / hacker persona flip on the homepage (the star)

Skins are the two locked palettes from the shiv.me Design System — warm paper
light, midnight dark — with a green terminal register in hacker mode.

## Install

```bash
git submodule add https://github.com/shiva/hugo-duality themes/hugo-duality
```

```yaml
# hugo.yaml / config.yml
theme: [hugo-duality]
outputs:
  home: [HTML, RSS, JSON]   # JSON = search index
```

## Configuration

```yaml
params:
  wordmark: shiv.me          # nav wordmark (defaults to site title)
  footerTag: "Vancouver, BC" # right side of footer
  ogImage: /og.png
  twitter: shiva
  mainSections: [posts]

  duality:
    enable: true             # false = plain landing page from _index.md
    product:
      label: Product
      tag: "Vancouver, BC · Microsoft"
      heading: 'I ship products<br>that scale<span class="dot">.</span>'
      lede: '<b>Shiva.</b> Product leader…'
      flip: "flip the switch ▸ see the code"
    hacker:
      label: Hacker
      tag: "~/shiva · while(alive){ build(); }"
      heading: 'I build things<br>that must exist<span class="dot">_</span>'
      lede: "<b>$ whoami</b> — Shiva…"
      flip: "◂ flip back ▸ the product side"
    impact:
      label: "// impact"
      title: Track record
      ladder:
        - co: Microsoft
          ro: "Product leader on the <a class='lk' href='…'>Schema Registry</a>…"
      cta: { text: "Full résumé / CV →", url: /cv/ }
    systems:
      label: "// systems"
      title: What I build
      intro: "Side work at <a class='lk' href='https://friedsilicon.com/'>FriedSilicon</a>…"
      cards:
        - { name: st, badge: "23★ · C", url: "https://github.com/shiva/st", desc: "suckless terminal, my patch set." }
    operate: { label: "// how i lead", title: How I operate, body: "…" }
    why:     { label: "// why i build", title: Why I build,  body: "…" }
    recent:  { enable: true, section: posts, count: 5 }
    elsewhere:
      - { name: X, handle: "@shiva", url: "https://x.com/shiva", rel: me }

menu:
  main:
    - { name: writing,  url: /posts/,   weight: 10 }
    - { name: projects, url: /projects/, weight: 20 }
    - { name: photos,   url: /photos/,  weight: 30 }
    - { name: reading,  url: /reading/, weight: 40 }
```

## Templates

- `index.html` — duality homepage (params-driven; both voices server-rendered, JS flips)
- `_default/list.html` — section lists; supports `lede` and `cards` front matter
- `_default/single.html` — article page with meta, tags, prev/next
- `_default/archives.html` — year-grouped archive (`layout: archives`)
- `_default/search.html` — dependency-free client search (`layout: search`) over `/index.json`
- `_default/terms.html`, `taxonomy.html` — tag pills / tag lists
- `404.html`

## Code highlighting

Set `pygmentsUseClasses: true` (or `markup.highlight.noClasses: false`).
Chroma palette ships in the stylesheet and follows the active theme.
