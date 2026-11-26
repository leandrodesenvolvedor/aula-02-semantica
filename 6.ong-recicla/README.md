# ONG Recicla Bairro — página institucional e a árvore dela

## Estrutura de pastas

```
ong-recicla/
├── index.html       ← a página (HTML puro, sem CSS)
├── arvore-dom.svg   ← desenho da árvore completa (abre no navegador, dá zoom sem perder qualidade)
├── arvore-dom.png   ← o mesmo desenho em imagem
└── README.md
```

## Como abrir

- **Página:** dê dois cliques em `index.html` (ou, no VS Code, botão direito → *Open with Live Server*).
- **Árvore:** abra `arvore-dom.svg` no navegador ou `arvore-dom.png` em qualquer visualizador de imagens.

## Conteúdo da página

| Parte pedida | Onde está no código |
|---|---|
| Missão da ONG | `<section id="missao">` |
| Como ajudar | `<section id="como-ajudar">` (lista com 3 formas) |
| Dois depoimentos de voluntários | `<section id="depoimentos">` com dois `<article>` (Ana e Carlos) |
| Parceiros | `<section id="parceiros">` (lista com 3 parceiros) |

Extras: `<header>` com o `<h1>` e um menu (`<nav>`) que leva a cada seção, e `<footer>` com o contato.

## A árvore

Vai do `<html>` até cada título (`h1`, `h2`, `h3`) e todos os outros elementos (`p`, `ul`, `li`, `a`).
Os nós de texto não foram desenhados, só os elementos.

```
html
├── head
│   ├── meta
│   └── title
└── body
    ├── header
    │   ├── h1
    │   └── nav
    │       └── ul
    │           └── li ×4 → a
    ├── main
    │   ├── section#missao
    │   │   ├── h2
    │   │   └── p
    │   ├── section#como-ajudar
    │   │   ├── h2
    │   │   └── ul → li ×3
    │   ├── section#depoimentos
    │   │   ├── h2
    │   │   ├── article
    │   │   │   ├── h3
    │   │   │   └── p
    │   │   └── article
    │   │       ├── h3
    │   │       └── p
    │   └── section#parceiros
    │       ├── h2
    │       └── ul → li ×3
    └── footer
        └── p
```

## Checklist do "Confira"

- [x] **Um pai e os filhos dele** (azul → verde): `<section#depoimentos>` é pai de `<h2>`, `<article>` e `<article>`.
- [x] **Três irmãos** (roxo): `<header>`, `<main>` e `<footer>` — os três são filhos do mesmo pai, `<body>`.
- [x] **Um descendente do `<main>` que não é filho direto** (laranja): o `<h3>` do primeiro depoimento.
  Caminho: `main › section#depoimentos › article › h3` — é bisneto do `<main>`, não filho.
