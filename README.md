# Ficha do canal · Regra 3-3-3

Página única (HTML, CSS e JavaScript num arquivo só) que acompanha o vídeo "Como eu criaria um canal no YouTube do zero em 2027".

## Como subir

- É um site estático: não tem build, nem dependências pra instalar.
- Na Vercel: importe o repositório, escolha o framework "Other" e deixe os comandos de build e instalação vazios. O `index.html` na raiz é servido como está.
- Depois é só apontar o domínio no painel da Vercel (por exemplo, `ficha.curious.com.br`).

## O que a página usa de fora

- Fonte Roboto, do Google Fonts.
- jsPDF 2.5.1, do cdnjs, carregado só quando a pessoa clica em "Baixar PDF".

## Dados

- As respostas ficam salvas só no navegador de quem preenche (`localStorage`, chave `ficha-canal-333-v6`). Nada é enviado pra servidor.
- A página não captura e-mail. Se quiser gerar leads, dá pra colocar um formulário antes do botão "Ver minha ficha".

## Links que vale conferir

- O link d'O Plano aparece em vários pontos e está na constante `PLANO`: `https://curious.com.br/oplano`. Se quiser medir de onde vêm as vendas, troque por um link com UTM.

## Observação

O código tem trechos que só funcionam dentro do claude.ai (`window.claude`). Fora dele, esses trechos são ignorados e os downloads de PDF e imagem usam o download normal do navegador.
