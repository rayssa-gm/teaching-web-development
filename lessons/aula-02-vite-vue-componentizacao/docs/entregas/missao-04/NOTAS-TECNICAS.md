# Missão 04 — Notas técnicas

## Projeto analisado

Projeto Integrador Web, em `lessons/aula-02-vite-vue-componentizacao`. O commit que contém este arquivo identifica a versão analisada.

- `ProjectCard.vue` recebe título e descrição, controla a marcação local e emite `interesse` uma vez por cartão.
- `SuggestionForm.vue` recebe os dois campos, remove espaços externos e mostra erros associados aos campos. Quando a entrada é válida, emite `sugestao` com `{ titulo, descricao }` e limpa os campos.
- `App.vue` recebe os eventos e mantém os totais de interesse e sugestão separados. O resumo da última sugestão é reiniciado ao recarregar.

## Verificação

O arquivo [checker-04.json](checker-04.json) registra as entradas, os resultados esperados e observados e a versão do ambiente. O cenário T13 cobre a integração com os dois cartões da Aula 3.

Para repetir, abra o app com `npm ci` e `npm run dev`. Em outro terminal na pasta do projeto, com o ambiente de verificação preparado, execute `node course/runner.mjs check 04`.

## Ficha e demonstração individual

O ChatGPT foi usado na implementação, na verificação técnica e neste registro. Para a ficha individual, informe a versão entregue, os testes que você própria executar e os limites do que observou. Exporte a ficha pelo portal e use o canal indicado pelo professor.

Na demonstração, acompanhe o evento `sugestao` do formulário até a atualização do resumo no App. Para demonstrar uma alteração de regra, ajuste o mínimo do título na validação e no rótulo e compare o comportamento na fronteira.
