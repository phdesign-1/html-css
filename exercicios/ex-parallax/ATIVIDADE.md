# Exercício de fixação: "Diário de Viagem" (parallax)

**Objetivo:** criar uma página de uma viagem (real ou imaginária) que alterna seções de texto com seções de foto em parallax.

Baseado no desafio d012 (Cordel Moderno).

Estrutura desta pasta:
```
index.html
estilo/style.css
imagens/   (3 fotos de paisagem; o Unsplash e o Pexels têm fotos grátis)
```

## Parte 1: estrutura (HTML)

1. Um `<header>` com o nome da viagem e uma frase curta.
2. **Cinco seções intercaladas:** texto → foto → texto → foto → foto.
3. Um `<footer>` com o seu nome e um link.
4. Use **uma classe para o tipo** de seção (`texto` ou `foto`) e **um id para cada foto** (`praia`, `montanha`, `cidade`...).

## Parte 2: estilo base (CSS)

5. Escolha **duas fontes do Google Fonts** e guarde-as em variáveis no `:root`.
6. Um `section` geral com o que vale para todas as seções (fonte, espaçamento).
7. Um `section.foto` com o que é comum a todas as seções com foto: `background-size`, `background-attachment: fixed`, `background-position`.
8. Um `#praia`, `#montanha` etc. contendo **apenas** o `background-image`.

## Parte 3: a caixa de texto sobre a foto

9. Dentro de cada seção com foto, um `<p>` com fundo semitransparente, **sem `width` fixo em px**. Ele deve ficar do tamanho do texto.
10. Use `clamp()` no `font-size` para o texto ficar legível no celular e não gigante em tela cheia.

## Parte 4: desafios novos

- **A)** Faça a caixa de texto de **uma** seção ficar **centralizada** e a de outra **alinhada à direita**. Dica: o `inline-block` se comporta como texto, então o que alinha texto no elemento pai também alinha ele.
- **B)** Faça uma seção com foto ter **exatamente a altura da tela**, com `100vh`.
- **C)** Coloque `border-radius` e `padding` na caixa de texto e compare: o `padding` aumenta a caixa ou espreme o texto?
- **D)** Para pesquisar: teste a página no celular. O `background-attachment: fixed` costuma **não funcionar no iOS**. O que acontece com a foto?

## Checklist de autoavaliação

- [x] Redimensionei a janela do navegador do tamanho de celular até tela cheia, e os versos nunca quebraram de forma estranha.
- [x] Nenhuma propriedade se repete entre `#praia`, `#montanha` e `#cidade`.
- [x] Se eu apagar o id de uma seção, ela continua com o visual de "seção de foto", só que sem imagem.
- [x] Consigo explicar com as minhas palavras por que o fundo da foto "fica parado" enquanto o texto rola.

Quando terminar, peça ao Claude para revisar o código ou o link do GitHub Pages. Se travar em algum desafio, peça uma dica antes da resposta pronta.
