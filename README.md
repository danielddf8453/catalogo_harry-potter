# Catálogo de Livros — Harry Potter

Aplicação React (Vite) que consome a [PotterAPI](https://github.com/fedeperin/potterapi),
lista os livros (título e ano) e mostra um card de detalhes com capa ao selecionar um deles.

## Como executar

```bash
npm install
npm run dev
```

## Estrutura

- `src/App.jsx`: estados compartilhados (`books`, `selectedBook`, `loading`, `error`, `searched`) e função `buscarLivros`
- `src/components/BookList`: lista com `map()`, recebe `books` e `onSelectBook` por props
- `src/components/BookItem`: item clicável (somente título e ano)
- `src/components/BookDetails`: card com título, ano, descrição, páginas e capa (com alternativa sem capa)
- `src/utils/getYear.js`: extrai o ano de `releaseDate` (formato `"Jun 26, 1997"`)


##ALUNO: Daniel Dantas de Farias