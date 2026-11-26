# Blog Panela de Pressão — receitas

Blog de receitas rápidas, feito só com HTML semântico (sem CSS).

## Estrutura de pastas

```
blog-receitas/
├── index.html
└── README.md
```

## Como abrir

Abra o arquivo `index.html` em qualquer navegador (duplo clique ou arrastar para a janela do navegador).

## Conteúdo da página

| Parte              | Elemento    | O que mostra                                                     |
|--------------------|-------------|------------------------------------------------------------------|
| Cabeçalho          | `<header>`  | Nome do blog (`<h1>`) e menu (`<nav>`): Início, Receitas, Sobre  |
| Receitas           | `<main>`    | Três `<article>`, cada um com o nome da receita (`<h2>`) e o tempo de preparo (`<p>`) |
| Receita da semana  | `<aside>`   | Título (`<h2>`) e descrição (`<p>`)                              |
| Rodapé             | `<footer>`  | Nome de quem escreve o blog                                      |

## Árvore do documento

```
body
├── header
│   ├── h1  Panela de Pressão
│   └── nav
├── main
│   ├── article → h2 + p   Feijão na Pressão
│   ├── article → h2 + p   Arroz Soltinho
│   └── article → h2 + p   Carne de Panela
├── aside
│   ├── h2  Receita da semana
│   └── p
└── footer
```

## Por que `<article>` nas receitas?

Cada receita faz sentido sozinha: se fosse copiada para outro site, continuaria completa, com nome e tempo de preparo. Conteúdo independente assim é `<article>`, não `<section>`.

## Por que o `<aside>` fica fora do `<main>`?

O `<main>` guarda só o conteúdo principal da página (as receitas). A "Receita da semana" é um destaque complementar, então fica no `<aside>`, como irmão do `<main>` dentro do `<body>`.

## Checklist

- [x] `<header>` com o nome do blog e `<nav>` com Início, Receitas e Sobre
- [x] `<main>` com três `<article>`, cada um com `<h2>` e `<p>`
- [x] `<aside>` "Receita da semana" com `<h2>` e `<p>`, fora do `<main>`
- [x] `<footer>` com o nome de quem escreve o blog

## Observação

As receitas e os tempos de preparo são fictícios, criados para o exercício.
