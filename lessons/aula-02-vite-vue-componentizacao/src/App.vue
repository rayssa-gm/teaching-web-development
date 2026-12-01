<script setup>
import { ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import ProjectCard from './components/ProjectCard.vue'
import AppFooter from './components/AppFooter.vue'
import SuggestionForm from './components/SuggestionForm.vue'

const cartoes = [
  { titulo: 'Projetos dos estudantes', descricao: 'Como facilitar o acesso aos projetos desenvolvidos pelos estudantes?' },
  { titulo: 'Ideias da comunidade', descricao: 'Como aproximar a comunidade das ideias desenvolvidas no IFMA?' }
]
const totalInteresses = ref(0)
const totalSugestoes = ref(0)
const ultimaSugestao = ref(null)

function registrarInteresse() {
  totalInteresses.value++
}

function registrarSugestao(sugestao) {
  totalSugestoes.value++
  ultimaSugestao.value = sugestao
}
</script>

<template>
  <div class="page-shell">
    <AppHeader />
    <main>
      <section aria-labelledby="projetos-titulo">
        <h2 id="projetos-titulo">Conheça nossas propostas</h2>
        <div class="cartoes">
          <ProjectCard
            v-for="cartao in cartoes"
            :key="cartao.titulo"
            v-bind="cartao"
            @interesse="registrarInteresse"
          />
        </div>
        <p role="status">Interesses nesta sessão: <strong data-testid="interest-total">{{ totalInteresses }}</strong></p>
      </section>
      <SuggestionForm @sugestao="registrarSugestao" />
      <section aria-labelledby="resumo-titulo" aria-live="polite">
        <h2 id="resumo-titulo">Sugestões nesta sessão</h2>
        <p>Total registrado: <strong data-testid="suggestion-total">{{ totalSugestoes }}</strong></p>
        <div v-if="ultimaSugestao">
          <h3>Última sugestão</h3>
          <p class="texto-sugestao" data-testid="suggestion-last-title">{{ ultimaSugestao.titulo }}</p>
          <p class="texto-sugestao" data-testid="suggestion-last-description">{{ ultimaSugestao.descricao }}</p>
        </div>
      </section>
    </main>
    <AppFooter />
  </div>
</template>

<style scoped>
.cartoes {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: 1rem;
}

.texto-sugestao {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
</style>
