# Raio X — www.casadebolos.com.br (página inicial)

**Negócio:** Casa de Bolos (franquia de bolos caseiros, com loja na cidade)
**Data da investigação:** 26/11/2026
**Ferramenta:** Chrome DevTools, aba *Elements* (F12)
**Plataforma do site:** WordPress, montado com o construtor visual WPBakery Page Builder.
Pistas: os arquivos ficam em `/wp-content/` e a meta tag `generator` diz "Powered by WPBakery Page Builder".

---

## 1. Ele usa `<header>`, `<nav>`, `<main>` e `<footer>`?

> ⚠️ **Preencher com o resultado do comando da seção 5** (rodado no Console do DevTools).

| Tag | Quantidade | Observação |
|---|---|---|
| `<header>` | ___ | |
| `<nav>` | ___ | |
| `<main>` | ___ | |
| `<footer>` | ___ | |
| `<section>` | ___ | |
| `<article>` | ___ | |
| `<div>` | ___ | |

## 2. Quantos `<h1>`?

**Pelo menos 2**, e nenhum deles é o nome da loja:
1. "Avisos da Casa"
2. "Próximas inaugurações"

> ⚠️ Confirme o número exato com o comando da seção 5 (o logo, por exemplo, pode estar dentro de mais um `h1`).

O problema: o `h1` é o título principal da página, então deveria existir só um, e ele deveria dizer de que site se trata.
Aqui, dois avisos de seção viraram `h1`. Em "Próximas inaugurações" a hierarquia também pula de nível: depois do `h1`
vem direto um `h3` ("Confira:"), sem nenhum `h2` entre os dois.

## 3. Onde usa `<div>` (ou outra coisa) num lugar que poderia ter significado?

| # | Lugar na página | Como está | Como deveria ser |
|---|---|---|---|
| 1 | Divisor entre blocos | Uma **imagem** usada como linha divisória | `<hr>` (quebra de tema) |
| 2 | Bloco de números (110 sabores, 70 mil bolos/dia, 611 lojas, 250 cidades) | Texto solto em caixas, provavelmente `div` do WPBakery | `<section>` com título + `<ul>` |
| 3 | Blocos "Avisos da Casa", "Próximas inaugurações", "Sabor caseiro..." | Linhas e colunas do construtor (`div.vc_row` › `div.wpb_column` › `div.wpb_wrapper`) | `<section>` com `<h2>` |
| 4 | Menu | Aparece **duas vezes** no código (versão desktop e versão celular) | Um `<nav>` só, que o CSS adapta ao tamanho da tela |
| 5 | Logo | A imagem do logo aparece **5 vezes** | Uma vez, dentro do `<header>` |
| 6 | Links "CLIQUE AQUI" / "Clique aqui" | Texto que não diz para onde o link vai | "Conheça o bolo de morango com castanha", "Conheça os modelos de franquia" |
| 7 | Link de menu sem texto (`#`) | O leitor de tela anuncia só "link" | Um `<button>` com nome ("Abrir menu") |

> ⚠️ As linhas 2 e 3 são o padrão de sites feitos no WPBakery. **Confirme no DevTools** clicando com o botão
> direito no número "110" → *Inspecionar*, e veja quantas `div` existem em volta dele (use isso na Captura 2).

## 4. Capturas do DevTools

- **Captura 1 — `capturas/01-topo-e-menu.png`:** o topo da árvore na aba *Elements*, com o `<body>` aberto,
  mostrando se o logo e o menu estão dentro de `<header>`/`<nav>` ou de `<div>`.
- **Captura 2 — `capturas/02-sopa-de-div.png`:** o número "110" inspecionado, com as `div` que o envolvem
  visíveis no painel.

## 5. Comando para os números (Console do DevTools)

No Console, o Chrome pode pedir que você digite `allow pasting` antes de deixar colar. Depois cole e aperte Enter:

```js
const c = s => document.querySelectorAll(s).length;
console.table({ header: c("header"), nav: c("nav"), main: c("main"), footer: c("footer"),
  section: c("section"), article: c("article"), aside: c("aside"), h1: c("h1"), div: c("div") });
[...document.querySelectorAll("h1")].map(h => h.textContent.trim());
```



## 6. Conclusão

> ⚠️ Escreva depois de preencher a tabela. Modelo:

O site funciona e é bonito, mas foi montado num construtor visual que gera ___ `div` e só ___ tags semânticas.
Para o leitor de tela, isso significa ___ `h1` sem relação com o nome da loja, menu e logo repetidos e links "clique aqui"
que não dizem nada. Na minha versão (`index.html`), a página tem um `header`, um `nav`, um `main` com seções tituladas
em `h2` e um `footer`, com um único `h1` e nenhuma `div`.


