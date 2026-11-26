# Camisetas Estampa Livre — página de produto

## Estrutura de pastas

```
loja-camisetas/
├── index.html               ← página do produto (HTML puro, sem CSS)
├── img/
│   ├── cafe-com-codigo.svg  ← foto do produto principal
│   ├── montanhas.svg        ← sugestão 1
│   ├── gato-astronauta.svg  ← sugestão 2
│   └── ipe-amarelo.svg      ← sugestão 3
└── README.md
```

## Como abrir

Dê dois cliques em `index.html` (ou, no VS Code, botão direito → *Open with Live Server*).
Mantenha a pasta `img/` ao lado do `index.html`, senão as fotos não aparecem.

## Esqueleto da página

```
body
├── header ─ nome da loja + nav (menu)
├── main
│   ├── article ─ o produto
│   │   ├── h1 nome
│   │   ├── figure ─ img + figcaption (foto)
│   │   ├── div ─ preço (p) + form/fieldset (tamanhos e botão)
│   │   ├── section ─ Descrição (h2)
│   │   └── section ─ Avaliações (h2)
│   │       └── article ×3 ─ uma avaliação cada (h3)
│   └── aside ─ "Você também pode gostar" (h2)
│       └── article ×3 ─ uma camiseta cada (h3)
└── footer
```

## Checklist do "Confira": por que cada bloco usa essa tag

As perguntas, em ordem: **1.** faz sentido sozinho, fora da página? → `article`.
**2.** é conteúdo à parte, só relacionado ao principal? → `aside`.
**3.** é um tema da página, com título próprio? → `section`.
**4.** nenhuma das anteriores, só agrupa para estilo? → `div`.

| Bloco | Tag | Justificativa (uma linha) |
|---|---|---|
| Produto inteiro | `<article>` | Funciona sozinho: copiado para outro site, ainda é a página completa da camiseta. |
| Nome | `<h1>` | É o título principal da página, então não precisa de bloco. |
| Foto | `<figure>` | Imagem com legenda. Já existe tag própria, por isso nenhuma das quatro. |
| Preço + tamanhos | `<div>` | Não tem título nem tema próprio. Só agrupa para o CSS pôr ao lado da foto. |
| Tamanhos (dentro do div) | `<form>` + `<fieldset>` | É uma escolha do usuário. O `fieldset` com `legend` já dá nome ao grupo. |
| Descrição | `<section>` | É um tema da página do produto, com título "Descrição", e não faz sentido fora dela. |
| Avaliações (o bloco) | `<section>` | É um tema da página, com título, que reúne as avaliações. |
| Cada avaliação | `<article>` | Funciona sozinha: autor, nota, data e texto se entendem fora da página. |
| "Você também pode gostar" | `<aside>` | É conteúdo à parte: se for removido, a página do produto continua completa. |
| Cada camiseta sugerida | `<article>` | Cada card (nome, foto, preço, link) é independente e poderia aparecer em qualquer listagem. |
| Topo / menu / rodapé | `<header>`, `<nav>`, `<footer>` | Já têm tags próprias. Nenhuma das quatro seria a mais específica. |

- [x] Validado no Nu Html Checker (o validador do validator.w3.org): 0 erros, 0 avisos.
- [x] Todas as imagens têm `alt` descrevendo a estampa.
