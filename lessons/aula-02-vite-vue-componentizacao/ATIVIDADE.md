# Laboratório guiado — Componentização com Vue 3

Trabalhe em dupla. O objetivo é reconhecer responsabilidades, criar componentes e explicar a composição da interface.

> **Antes de começar:** não execute `npm create vite@latest`. O projeto já está configurado. A saída de versão do Vite mostrada nos slides é ilustrativa; neste material são usados Node.js `24.19.0` LTS e Vite `8.2.1`.

## 1. Escolher a rota de execução

Marque a opção usada pela dupla:

- [x] **Rota A — npm:** desenvolvimento completo, com recompilação e HMR;
- [ ] **Rota B — Python:** visualização do build pronto em `dist/`.

### Rota A — npm

```powershell
npm ci
npm run dev
```

Abra a URL exibida e mantenha o terminal do Vite ativo.

### Rota B — Python 3

```powershell
py -m http.server 8000 --directory dist
```

Se `py` não for reconhecido:

```powershell
python -m http.server 8000 --directory dist
```

Abra `http://localhost:8000` ou a URL exibida. Não remova `--directory dist`.

**Limite da rota Python:** ela apresenta a versão já compilada e não recompila arquivos `.vue`. O estudante sem npm participa da leitura, da divisão de responsabilidades e da edição do código-fonte. A dupla valida as mudanças em uma máquina com npm ou solicita ao professor que execute `npm run build`.

## 2. Localizar o fluxo principal

Siga esta ordem no editor:

1. `index.html` — localize `#app`;
2. `src/main.js` — identifique os três imports e o `mount`;
3. `src/App.vue` — localize imports e tags dos componentes;
4. `src/components/` — relacione cada arquivo à região correspondente da tela.

## 3. Comparar antes e depois

O arquivo [`docs/App-monolitico.vue`](./docs/App-monolitico.vue) reúne cabeçalho, card e rodapé em um único componente. Compare-o com o `src/App.vue` atual e responda:

1. Quais responsabilidades foram separadas?
2. Que arquivos podem ser compreendidos isoladamente?
3. Em que situação criar componentes demais também poderia atrapalhar?

### Reconstrução guiada — rota npm

Esta etapa é obrigatória para quem estiver usando npm:

1. mantenha uma cópia de `src/App.vue` aberta para consulta;
2. copie o conteúdo de `docs/App-monolitico.vue` para `src/App.vue`;
3. salve e confirme que a página continua funcionando como um componente único;
4. reconecte progressivamente:

   1. `AppHeader.vue`;
   2. `ProjectCard.vue`;
   3. `AppFooter.vue`;
   4. imports e uso das três tags em `App.vue`.

5. a cada componente conectado, remova de `App.vue` o trecho monolítico correspondente;
6. personalize pelo menos um texto de cada componente;
7. confirme que `App.vue` possui os três imports, incluindo:

   ```javascript
   import ProjectCard from './components/ProjectCard.vue'
   ```

### Percurso equivalente — rota Python

Quem estiver apenas com Python deve:

1. abrir a versão pronta em `dist/`;
2. comparar `docs/App-monolitico.vue` com `src/App.vue`;
3. identificar, por escrito, qual trecho foi transferido para cada componente;
4. personalizar pelo menos um texto em cada arquivo de `src/components/`;
5. solicitar ao professor ou a uma dupla com npm a execução de `npm run build` para validar as alterações.

## 4. Observar a anatomia de um SFC

Em cada arquivo `.vue`, localize:

- `<template>`: estrutura apresentada;
- `<script setup>`: imports usados por `App.vue`;
- `<style scoped>`: estilos limitados ao componente.

Nem todo componente precisa conter as três regiões. Nesta versão, apenas `App.vue` precisa do bloco de script.

## 5. Validar a alteração conforme a rota

### Com npm: verificar HMR

1. altere uma frase em `AppHeader.vue`;
2. salve o arquivo;
3. observe a atualização automática no navegador;
4. confirme que o Console continua sem erros;
5. desfaça a alteração ou adapte o texto ao projeto da equipe.

### Com Python: comparar fonte e build

1. localize no build a região produzida por `AppHeader.vue`;
2. altere a frase no arquivo-fonte `src/components/AppHeader.vue`;
3. explique por que a página aberta ainda não mudou;
4. peça a uma máquina com npm para executar `npm run build`;
5. reinicie ou recarregue o servidor Python e confirme a alteração.

## 6. Revisão por pares

Para cada componente, verifique:

- [x] nome coerente com a responsabilidade;
- [x] arquivo na pasta `src/components/`;
- [x] import correto em `App.vue`;
- [x] tag usada no template;
- [x] conteúdo visível no navegador;
- [x] ausência de erros no Console (verificação técnica de 01/12/2026).

## 7. Registrar o incremento

Depois de validar o projeto, registre o trabalho:

```powershell
git status
git add .
git commit -m "feat: componentiza prototipo web com vue"
git log -1 --oneline
```

## 8. Definição de pronto

### Critérios comuns

- [x] aplicação aberta por HTTP, usando Vite ou Python;
- [x] três componentes filhos em arquivos `.vue`;
- [x] `App.vue` importando e usando os três;
- [x] pelo menos um texto personalizado em cada componente;
- [x] interface renderizada corretamente;
- [x] árvore de componentes explicável pela dupla — confirmação informada pela estudante;
- [x] Console sem erros;
- [x] commit local visível no histórico.

### Evidência da rota npm

- [x] reconstrução iniciada a partir de `docs/App-monolitico.vue`;
- [x] HMR observado;
- [x] `npm run build` concluído sem erros.

### Evidência da rota Python (não aplicável — rota npm escolhida)

- [ ] build de referência servido a partir de `dist/`;
- [ ] diferença entre código-fonte e build explicada;
- [ ] alteração no fonte validada posteriormente por uma máquina com npm ou apresentada ao professor para validação.

### Registro da verificação técnica

Em 1º de dezembro de 2026, a versão da Aula 2 publicada no commit `43025ae` foi verificada em uma cópia da atividade. Os três componentes apareceram no Chromium via Vite, o Console ficou sem erros durante o teste e uma alteração temporária no cabeçalho foi aplicada por HMR sem recarregar a página. O comando `npm run build` concluiu com sucesso. A reconstrução foi verificada posteriormente em 02/12/2026; a explicação oral ao professor não foi verificada.

## Comparação dos componentes — revisão do código publicado

1. O cabeçalho apresenta a identidade do projeto; o cartão apresenta uma proposta e trata a interação; o rodapé encerra a página. O App coordena a composição e os totais.
2. AppHeader.vue, ProjectCard.vue e AppFooter.vue podem ser lidos separadamente, cada um com sua responsabilidade.
3. Dividir elementos muito pequenos sem necessidade pode aumentar a quantidade de imports e dificultar a leitura.

Árvore atual: App → AppHeader, ProjectCard (duas instâncias), SuggestionForm e AppFooter. A revisão do código não substitui a reconstrução prática nem a revisão por pares.

## 9. Ticket de saída

Responda individualmente em até quatro linhas:

1. Qual ferramenta é o framework e qual organiza o ambiente de desenvolvimento?
Vite organiza o ambiente de desenvolvimento e Vue é o framework usado para construir a interface.
2. Por que `AppHeader.vue` é um componente, e não apenas “mais um arquivo”?
AppHeader.vue é um componente porque reúne uma parte específica da interface e sua responsabilidade em um arquivo próprio.
3. Qual evidência mostra que o protótipo foi realmente componentizado?
A existência de AppHeader.vue, ProjectCard.vue e AppFooter.vue, importados e usados em App.vue, mostra que o protótipo foi componentizado.
4. Qual rota a dupla utilizou e qual limitação ela possui?
Utilizei a Rota A - npm, que permite recompilação, HMR e validação com npm run build. Essa rota depende do Node.js e das dependências instaladas.

## Próxima aula

O botão ainda é estático. Na Aula 3 investigaremos:

- como enviar dados diferentes para componentes;
- como comunicar que algo aconteceu;
- como guardar e atualizar valores da interface.

Até lá, **não** é necessário adicionar `props`, `emit`, `ref`, `reactive` ou `@click` a este projeto.


## Verificação local — 02/12/2026

Execução no Windows confirmada pela estudante por captura da aplicação: cabeçalho, dois cartões, contador de dois interesses, formulário com uma sugestão registrada, campos limpos e rodapé. O comando `npm run build` retornou sucesso com Vite 8.2.1, 21 módulos transformados e compilação em 521 ms, sem erros apresentados. A estudante confirmou a realização do checklist de revisão junto com outra dupla. A reconstrução prática foi realizada posteriormente, conforme registro abaixo.


## Conclusão da reconstrução — 02/12/2026

Em uma cópia separada do projeto, a estudante restaurou `docs/App-monolitico.vue`, confirmou a renderização inicial por captura de tela e executou comandos guiados para reconectar AppHeader, ProjectCard e AppFooter progressivamente, removendo os trechos monolíticos correspondentes. Personalizou os textos e confirmou a renderização dos três componentes por captura de tela. O primeiro build processou 18 módulos em 454 ms. Após corrigir a codificação dos textos do cabeçalho e rodapé, o build final processou 18 módulos em 330 ms, sem erros apresentados. A captura final confirmou o cabeçalho, cartão e rodapé personalizados, com caracteres especiais exibidos corretamente. A estudante confirmou revisão junto com outra dupla. A explicação oral ao professor não foi verificada. O código principal das aulas posteriores foi preservado.

A revisão por pares foi confirmada pela estudante. A árvore de componentes está documentada acima; a explicação oral não foi observada nesta conferência. A rota Python não se aplica à dupla, que utilizou npm.

## Guia de compreensão da Aula 02

### Fluxo de execução

O `index.html` contém o elemento `#app`. O `src/main.js` inicializa a aplicação Vue e monta o componente principal nesse elemento. O `App.vue` importa e organiza os componentes filhos; cada arquivo em `src/components/` representa uma parte da interface.

### Árvore da reconstrução prática

```text
App.vue
├── AppHeader.vue — cabeçalho e identidade
├── ProjectCard.vue — proposta do projeto
└── AppFooter.vue — rodapé
```

No projeto atual, as aulas seguintes acrescentam duas instâncias do cartão e o formulário SuggestionForm. A separação facilita a manutenção e a reutilização sem concentrar todas as responsabilidades no componente principal.

### Anatomia de um SFC

- `template`: estrutura visual do componente.
- `script setup`: lógica e imports, quando necessários.
- `style scoped`: estilos limitados ao componente.

A explicação escrita serve de apoio à dupla; não constitui comprovação de uma apresentação ou avaliação oral. A reconstrução, revisão por pares, HMR, compilação e conferência visual estão registradas nas seções anteriores.

### Confirmação final da dupla

A estudante confirmou que a dupla consegue explicar a árvore de componentes. O registro corresponde à confirmação da estudante, não a uma avaliação oral observada pelo professor. Todos os critérios aplicáveis da definição de pronto da rota npm estão marcados.

## Identificação da dupla

- **Rayssa Gabriela Morais** — [GitHub: rayssa-gm](https://github.com/rayssa-gm)
- **Kêmilly Beatriz Castro dos Santos** — [GitHub: kemilly-creator](https://github.com/kemilly-creator)

A Aula 02 foi realizada em dupla, conforme identificação informada por Rayssa. O repositório individual de Desenvolvimento Web de Kêmilly é [kemilly-creator/teaching-web-development](https://github.com/kemilly-creator/teaching-web-development). A identificação é um registro de participação na equipe, não uma alteração retroativa da autoria de commits e não substitui a conferência da entrega individual da colega.
