# Cantina da Vó Nena — da "sopa de div" à semântica

## Estrutura de pastas

```
cantina/
├── index.html                 ← versão semântica (a entrega do exercício)
├── original-sopa-de-div.html  ← código original, só com div (para comparar)
└── README.md
```

## Como abrir

Dê dois cliques em `index.html` (ou, no VS Code, botão direito → *Open with Live Server*).
Para comparar, abra também `original-sopa-de-div.html`. As duas páginas ficam parecidas
na tela, porque a diferença está no significado das tags, não na aparência.

## O que virou o quê

| Original (`div`)            | Versão semântica                         | Por quê |
|-----------------------------|------------------------------------------|---------|
| `div.topo`                  | `<header>`                               | Cabeçalho do site |
| `div.logo`                  | `<h1>`                                   | Nome do site = título principal |
| `div.menu`                  | `<nav>`                                  | Bloco de links de navegação |
| `div.conteudo`              | `<main>`                                 | Conteúdo principal da página |
| `div.bloco` (×2)            | `<section>`                              | Cada bloco é uma seção com título próprio |
| `div.titulo` (×2)           | `<h2>`                                   | Título de cada seção, abaixo do `h1` |
| `div.texto` (×2)            | `<p>`                                    | Parágrafo de texto |
| `div.rodape`                | `<footer>` com `<p>`                     | Rodapé do site |

O texto é exatamente o mesmo. Fiz só um ajuste: os links do menu, que no original
apontavam para `#` (lugar nenhum), agora levam às seções `#cardapio` e `#encomendas`.
Cada `<section>` recebeu `aria-labelledby` ligado ao seu `<h2>`. Assim o leitor de
tela anuncia a seção pelo nome dela.

## Checklist do "Confira"

- [x] **Nenhuma `<div>` sobrou** onde existe tag com significado (`grep -c "<div" index.html` → 0).
- [x] **O validador não mostra erros**: testado no Nu Html Checker (o mesmo validador do validator.w3.org), 0 erros e 0 avisos.
- [x] **Três linhas sobre o leitor de tela:**

1. Agora o leitor anuncia as regiões da página: banner (cabeçalho), navegação, principal e informações de conteúdo (rodapé). Com isso dá para pular direto para o menu ou para o conteúdo. No original, tudo era texto solto, sem nenhuma região.
2. Agora ele anuncia "Cantina da Vó Nena, título nível 1" e "Cardápio do dia / Encomendas, título nível 2". Dá para navegar de título em título (tecla H). No original, esses títulos eram lidos como texto comum, sem hierarquia.
3. Agora ele anuncia cada bloco como uma região com nome ("região Cardápio do dia") e o texto como parágrafo. Também informa "navegação, 2 links" no menu. No original, nada indicava onde um bloco começava ou terminava.
