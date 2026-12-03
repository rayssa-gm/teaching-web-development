# Desenvolvimento de Sistemas Web

IFMA — atividades de Desenvolvimento de Sistemas Web. Projeto: Conectando Ideias / Projeto Integrador Web.

## Entregas

| Aula | Registro |
| --- | --- |
| 01 — Primeira página | [Atividade](lessons/aula-01-primeira-pagina-web/ATIVIDADE.md), [backlog](lessons/aula-01-primeira-pagina-web/docs/backlog.md) e [diagnóstico](lessons/aula-01-primeira-pagina-web/docs/mapa-pre-requisitos.md) |
| 02 — Componentização | [Atividade e verificação](lessons/aula-02-vite-vue-componentizacao/ATIVIDADE.md) |
| 03 — Props, estado e eventos | [App.vue](lessons/aula-02-vite-vue-componentizacao/src/App.vue) e cartões de interesse |
| 04 — Formulários | [Ficha PDF](lessons/aula-02-vite-vue-componentizacao/docs/entregas/missao-04/web_missao_04_rayssa_gabriela_morais_v1.0.pdf), [checker](lessons/aula-02-vite-vue-componentizacao/docs/entregas/missao-04/checker-04.json) e [notas](lessons/aula-02-vite-vue-componentizacao/docs/entregas/missao-04/NOTAS-TECNICAS.md) |
| 05 — Laboratório Vivo | [Relatório PDF](docs/entregas/aula-05/relatorio-laboratorio-vivo.pdf): registra 14/14 missões e 100/100 XP; reflexões dispensadas pelo professor, conforme confirmação da estudante. |

## Executar

Na Aula 01, entre em `lessons/aula-01-primeira-pagina-web` e execute `py -m http.server 8000`. Abra http://localhost:8000.

Para o projeto Vue (Aulas 02–04):

```sh
cd lessons/aula-02-vite-vue-componentizacao
npm ci
npm run dev
```

Para compilar: `npm run build`. Com o servidor ativo e o ambiente do verificador preparado, execute `node course/runner.mjs check 04` em outro terminal.

## Conferência das evidências

O checker da Missão 04 registra 16 testes PASS em 01/12/2026. O relatório da Aula 05 registra conclusão formativa, não nota oficial. Em 02/12/2026, a estudante confirmou a revisão por pares e realizou a reconstrução guiada da Aula 02 em uma cópia separada, com build final de 18 módulos em 330 ms e conferência visual final. O projeto principal também foi compilado com sucesso (21 módulos em 521 ms). Conforme confirmação da estudante, o professor aceita a ficha da Aula 04 no GitHub e dispensou as duas reflexões da Aula 05. As entregas técnicas das cinco aulas estão registradas. A avaliação e eventual explicação oral permanecem a cargo do professor e da estudante; não há nota oficial inferida dos testes.

[Materiais oficiais](https://github.com/thalesvalente/teaching-web-development) · [Portal da disciplina](https://thalesvalente.github.io/teaching-web-development/)

## Dupla da Aula 02 — Vue e componentes

A atividade de componentização foi desenvolvida em dupla por **Rayssa Gabriela Morais** ([@rayssa-gm](https://github.com/rayssa-gm)) e **Kêmilly Beatriz Castro dos Santos** ([@kemilly-creator](https://github.com/kemilly-creator)). Registro da equipe associado à entrega da Aula 02 neste repositório. A identificação da colega não altera automaticamente o histórico de commits ou o repositório individual dela.
