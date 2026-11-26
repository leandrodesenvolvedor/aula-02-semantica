# Semana de Tecnologia do SENAC — página do evento

Página de um evento de três dias com palestras, feita só com HTML semântico (sem CSS).

## Estrutura de pastas

```
semana-tecnologia/
├── index.html
└── README.md
```

## Como abrir

Abra o arquivo `index.html` em qualquer navegador (duplo clique ou arrastar para a janela do navegador).

## Conteúdo da página

| Parte         | Elemento                      | O que mostra                                        |
|---------------|-------------------------------|-----------------------------------------------------|
| Cabeçalho     | `<header>`                    | Nome do evento (`<h1>`), datas e menu (`<nav>`)     |
| Programação   | `<section id="programacao">`  | Tabela com dia, horário e palestra                  |
| Palestrantes  | `<section id="palestrantes">` | Um `<article>` por palestrante, com nome e tema     |
| Inscrição     | `<section id="inscricao">`    | Formulário com nome, e-mail e dia de interesse      |
| Local         | `<section id="local">`        | Endereço dentro de `<address>`                      |
| Rodapé        | `<footer>`                    | Créditos do evento                                  |

O menu do `<nav>` leva a cada seção pelos links `#programacao`, `#palestrantes`, `#inscricao` e `#local`.

## Por que `<article>` nos palestrantes?

Cada palestrante é um bloco independente: nome, tema e descrição fazem sentido sozinhos e poderiam ser compartilhados separadamente (numa rede social, por exemplo). Por isso cada um é um `<article>`, todos dentro da seção de palestrantes.

## Checklist

- [x] Cada palestrante é um `<article>` dentro da seção de palestrantes
- [x] Há um único `<main>`
- [x] Há um único `<h1>`
- [x] Hierarquia de títulos: `<h1>` no topo, `<h2>` nas seções, `<h3>` nos palestrantes
- [x] Campos do formulário com `<label>` ligado pelo atributo `for`
- [x] `meta description` com até 155 caracteres (146)

## Observação

Nomes dos palestrantes, datas e endereço são fictícios, criados para o exercício.
