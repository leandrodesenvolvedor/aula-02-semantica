# Padaria Pão Quente — o esqueleto do site

Estrutura base do site da padaria (Aula 1), feita só com HTML semântico (sem CSS).

## Estrutura de pastas

```
padaria/
├── index.html
└── README.md
```

## Como abrir

Abra o arquivo `index.html` em qualquer navegador (duplo clique ou arrastar para a janela do navegador).
Para ver a árvore, aperte **F12** e abra a aba **Elements**.

## O `<head>`

| Elemento                                   | Para que serve                                       |
|--------------------------------------------|------------------------------------------------------|
| `<meta charset="UTF-8">`                   | Acentos e "ç" aparecem corretamente                  |
| `<meta name="viewport" ...>`               | A página se ajusta à largura do celular              |
| `<meta name="description" ...>`            | Texto que aparece no resultado do Google (143 caracteres) |
| `<title>`                                  | Nome na aba do navegador e no Google                 |

## Conteúdo da página

| Parte       | Elemento                       | O que mostra                              |
|-------------|--------------------------------|-------------------------------------------|
| Cabeçalho   | `<header>`                     | Nome da padaria (`<h1>`) e menu (`<nav>`) |
| Produtos    | `<section id="produtos">`      | Título (`<h2>`) e texto provisório        |
| Encomendas  | `<section id="encomendas">`    | Título (`<h2>`) e texto provisório        |
| Contato     | `<section id="contato">`       | Título (`<h2>`) e telefone                |
| Rodapé      | `<footer>`                     | Endereço dentro de `<address>`            |

Cada seção começa com um comentário de marcação, por exemplo `<!-- ===== PRODUTOS ===== -->`, para achar as partes rápido no código.
O menu leva a cada seção pelos links `#produtos`, `#encomendas` e `#contato`.

## Árvore do documento

```
body
├── header
│   ├── h1  Padaria Pão Quente
│   └── nav
├── main
│   ├── section#produtos   → h2 + p
│   ├── section#encomendas → h2 + p
│   └── section#contato    → h2 + p
└── footer
    └── address
```

`<header>`, `<main>` e `<footer>` são irmãos: todos filhos diretos do `<body>`.

## Checklist

- [x] `<head>` com `charset`, `viewport`, `description` e `title`
- [x] `<header>` com o nome da padaria e `<nav>` com Produtos, Encomendas e Contato
- [x] Três `<section>` (produtos, encomendas, contato), cada uma com comentário, `id` e `<h2>`
- [x] `<footer>` com o endereço
- [x] `<header>`, `<main>` e `<footer>` são irmãos
- [x] Nenhum `id` se repete (`produtos`, `encomendas`, `contato`)
- [ ] Validador sem erros: conferir em https://validator.w3.org (aba "Validate by File Upload")

## Observação

Telefone e endereço são fictícios, criados para o exercício.
