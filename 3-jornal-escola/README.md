# Jornal da Escola — a página de notícias

Jornal on-line do grêmio estudantil, feito só com HTML semântico (sem CSS).

## Estrutura de pastas

```
jornal-escola/
├── index.html
└── README.md
```

## Como abrir

Abra o arquivo `index.html` em qualquer navegador (duplo clique ou arrastar para a janela do navegador).

## Conteúdo da página

| Parte             | Elemento    | O que mostra                                                        |
|-------------------|-------------|---------------------------------------------------------------------|
| Cabeçalho         | `<header>`  | Nome do jornal (`<h1>`) e menu (`<nav>`): Notícias, Esportes, Eventos |
| Últimas notícias  | `<main>` → `<section>` | Título da seção (`<h2>`) e três notícias, cada uma num `<article>` com título (`<h3>`) e resumo (`<p>`) |
| Agenda da semana  | `<aside>`   | Título (`<h2>`) e lista (`<ul>`) com os eventos da semana            |
| Rodapé            | `<footer>`  | "Grêmio Estudantil — 2026"                                          |

## Árvore do documento

```
body
├── header
│   ├── h1  Jornal da Escola
│   └── nav
├── main
│   └── section
│       ├── h2  Últimas notícias
│       ├── article → h3 + p
│       ├── article → h3 + p
│       └── article → h3 + p
├── aside
│   ├── h2  Agenda da semana
│   └── ul
└── footer
```

## Checklist

- [x] Os três `<article>` são filhos da `<section>`
- [x] Hierarquia de títulos: `<h1>` no topo, `<h2>` na seção, `<h3>` nas notícias
- [x] `<aside>` "Agenda da semana" fora do `<main>`
- [x] `<footer>` com "Grêmio Estudantil — 2026"

## Observação

As notícias e a agenda são fictícias, criadas para o exercício.
