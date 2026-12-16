# Amigo secreto da família 🎁

Site simples de amigo secreto: cada participante abre o link, digita o próprio nome e descobre quem tirou.

**Acesse:** https://lhama-prog.github.io/amigoSecreto/

## Como funciona

- O sorteio já vem feito dentro da página, embaralhado, para não dar pra ler o resultado olhando o código.
- Ninguém tira o próprio nome, e cada pessoa é tirada uma única vez.
- A pessoa digita o nome (maiúsculas e acentos não importam), confirma e abre o presente para ver quem tirou.
- O celular fica guardado com aquele nome: ao abrir o link de novo, aparece direto só quem a pessoa tirou.

## Tecnologias

- HTML, CSS e JavaScript puro, em um único arquivo (`index.html`)
- `localStorage` para lembrar quem já abriu em cada aparelho
- Hospedado no GitHub Pages

## Limitações

- Funciona na confiança: o aparelho é lembrado só naquele navegador. Em outro celular, dá para digitar outro nome.
- Duas pessoas que usam o mesmo celular precisam abrir em navegadores diferentes.
