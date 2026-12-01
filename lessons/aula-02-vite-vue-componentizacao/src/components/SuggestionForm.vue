<script setup>
import { ref } from 'vue'

const emit = defineEmits(['sugestao'])
const titulo = ref('')
const descricao = ref('')
const erroTitulo = ref('')
const erroDescricao = ref('')
const sucesso = ref(false)

function validar(texto, minimo, maximo, campo) {
  if (!texto) return `Informe ${campo}.`
  if (texto.length < minimo || texto.length > maximo) {
    return `Use de ${minimo} a ${maximo} caracteres.`
  }
  return ''
}

function limpar() {
  titulo.value = ''
  descricao.value = ''
  erroTitulo.value = ''
  erroDescricao.value = ''
  sucesso.value = false
}

function registrar() {
  const sugestao = { titulo: titulo.value.trim(), descricao: descricao.value.trim() }
  sucesso.value = false
  erroTitulo.value = validar(sugestao.titulo, 5, 60, 'o título')
  erroDescricao.value = validar(sugestao.descricao, 15, 300, 'a descrição')
  if (erroTitulo.value || erroDescricao.value) return

  emit('sugestao', sugestao)
  limpar()
  sucesso.value = true
}
</script>

<template>
  <section aria-labelledby="sugestao-titulo">
    <h2 id="sugestao-titulo">Sugira uma melhoria</h2>
    <form data-testid="suggestion-form" @submit.prevent="registrar">
      <label for="titulo">Título (5 a 60 caracteres)</label>
      <input
        id="titulo"
        v-model="titulo"
        data-testid="title-input"
        type="text"
        aria-required="true"
        :aria-invalid="Boolean(erroTitulo)"
        :aria-describedby="erroTitulo ? 'erro-titulo' : undefined"
        @input="erroTitulo = ''; sucesso = false"
      />
      <p v-if="erroTitulo" id="erro-titulo" class="erro" data-testid="title-error" role="alert">{{ erroTitulo }}</p>

      <label for="descricao">Descrição (15 a 300 caracteres)</label>
      <textarea
        id="descricao"
        v-model="descricao"
        data-testid="description-input"
        rows="4"
        aria-required="true"
        :aria-invalid="Boolean(erroDescricao)"
        :aria-describedby="erroDescricao ? 'erro-descricao' : undefined"
        @input="erroDescricao = ''; sucesso = false"
      ></textarea>
      <p v-if="erroDescricao" id="erro-descricao" class="erro" data-testid="description-error" role="alert">{{ erroDescricao }}</p>

      <div class="acoes">
        <button type="submit" data-testid="submit-suggestion">Registrar</button>
        <button type="button" data-testid="clear-suggestion" @click="limpar">Limpar</button>
      </div>
      <p v-if="sucesso" data-testid="suggestion-success" role="status">Sugestão registrada nesta sessão.</p>
    </form>
  </section>
</template>

<style scoped>
form {
  display: grid;
  gap: 0.6rem;
  max-width: 38rem;
}

label {
  font-weight: 700;
}

input,
textarea,
button {
  font: inherit;
  padding: 0.6rem;
}

:focus-visible {
  outline: 3px solid #005c2e;
  outline-offset: 3px;
}

.erro {
  color: #9a2020;
  margin: 0 0 0.4rem;
}

.acoes {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
}
</style>
