# Raio X de um site de verdade — Casa de Bolos

## Estrutura de pastas

```
raio-x/
├── index.html          ← esqueleto semântico da página inicial (HTML puro, sem CSS)
├── RELATORIO.md        ← relato da investigação (tem campos ⚠️ para completar)
├── img/
│   ├── balcao.png      ← foto das lojas (usada no aviso "Expansão em todo o Brasil")
│   └── cantina.png     ← cópia idêntica de balcao.png (não usada)
├── capturas/           ← coloque aqui as 2 capturas do DevTools
└── README.md
```

## Como abrir

- **Esqueleto:** dê dois cliques em `index.html`.
- **Relatório:** abra `RELATORIO.md` no VS Code e aperte `Ctrl+Shift+V` para ver formatado.

## Como fazer as capturas

1. Abra https://www.casadebolos.com.br/ no Chrome e aperte **F12** → aba **Elements**.
2. **Captura 1:** abra o `<body>` e deixe à vista os primeiros elementos (onde ficam o logo e o menu).
   Tire o print com `Win+Shift+S` e salve como `capturas/01-topo-e-menu.png`.
3. **Captura 2:** clique com o botão direito no número **110** da página → *Inspecionar*.
   Mostre as `div` em volta dele e salve como `capturas/02-sopa-de-div.png`.
4. Na aba **Console**, rode o comando da seção 5 do relatório e preencha os campos ⚠️.

## Checklist do "Confira"

- [ ] Relato da investigação: `RELATORIO.md` (falta preencher os campos ⚠️ com o que o DevTools mostrar)
- [ ] Duas capturas do DevTools em `capturas/`
- [x] Esqueleto validado sem erros: Nu Html Checker (o validador do validator.w3.org), 0 erros e 0 avisos; nenhuma `div`
