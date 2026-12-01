# Missão 04 — Formulário de sugestões

## Como funciona

No Projeto Integrador Web, cada cartão recebe um título e uma descrição. Quando alguém marca interesse, o cartão avisa o `App.vue` e o botão fica desabilitado. Cada cartão pode ser marcado uma vez.

O formulário pede um título de 5 a 60 caracteres e uma descrição de 15 a 300. Antes de validar, ele tira os espaços do começo e do fim. Se houver erro, o campo mostra uma mensagem e mantém o texto digitado.

Quando os dois campos estão corretos, o formulário envia o evento `sugestao` e limpa os campos. O `App.vue` mostra a última sugestão e soma um ao total de sugestões. O botão **Limpar** só apaga os campos e as mensagens. O total de interesses é separado e os dois totais voltam a zero ao recarregar a página.

## Testes

Os 16 testes do verificador passaram no commit `ce6603e`. O teste T13 também conferiu que marcar interesse nos cartões e registrar sugestões são ações independentes. [Resultado dos testes](checker-04.json)

Para repetir, execute `npm ci` e `npm run dev` na pasta do projeto. Com o ambiente do verificador preparado, abra outro terminal na mesma pasta e execute `node course/runner.mjs check 04`.
