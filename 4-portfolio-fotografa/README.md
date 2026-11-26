# Fotógrafa Lia Campos — portfólio

Portfólio de uma fotógrafa de casamentos, feito só com HTML semântico (sem CSS).

## Estrutura de pastas

```
portfolio-fotografa/
├── index.html
└── README.md
```

## Como abrir

Abra o arquivo `index.html` em qualquer navegador (duplo clique ou arrastar para a janela do navegador).
As fotos da galeria são carregadas do [Unsplash](https://unsplash.com), então é preciso estar conectado à internet para vê-las. Sem conexão, aparece o texto alternativo (`alt`) de cada imagem.

## Conteúdo da página

| Parte         | Elemento                     | O que mostra                                                 |
|---------------|------------------------------|--------------------------------------------------------------|
| Cabeçalho     | `<header>`                   | Nome (`<h1>`) e menu (`<nav>`)                               |
| Apresentação  | `<section id="sobre">`       | Quem é a Lia e como ela trabalha                             |
| Galeria       | `<section id="galeria">`     | Fotos em `<figure>` + `<figcaption>`, agrupadas em Casamentos, Ensaios e Eventos (`<h3>`) |
| Serviços      | `<section id="servicos">`    | Um `<article>` para cada serviço: casamento, ensaio e evento |
| Contato       | `<section id="contato">`     | E-mail, WhatsApp e Instagram dentro de `<address>`           |
| Rodapé        | `<footer>`                   | Direitos autorais e crédito das fotos                        |

O menu do `<nav>` leva a cada seção pelos links `#sobre`, `#galeria`, `#servicos` e `#contato`.

## A `description`

```html
<meta name="description" content="Fotógrafa de casamentos em Pouso Alegre. Lia Campos registra cada emoção do seu grande dia com leveza e naturalidade. Veja o portfólio e peça orçamento!">
```

Tem 152 caracteres. Diz o que ela faz e onde, mostra o diferencial (leveza e naturalidade) e termina com uma chamada para ação, para convencer quem acabou de ver o resultado no Google a clicar.

## Checklist

- [x] Cada parte do site é uma `<section>` com título (`<h2>`) e `id`
- [x] O menu leva a cada parte
- [x] `description` com até 155 caracteres (152)
- [x] Todas as `<img>` têm `alt`, `width` e `height`
- [ ] Validador sem erros: conferir em https://validator.w3.org (aba "Validate by File Upload")

## Observação

A fotógrafa, os clientes e os contatos são fictícios, criados para o exercício. As fotos são do Unsplash, de uso livre.
