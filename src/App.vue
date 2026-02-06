<template>
  <main class="container">
    <section class="card">
      <h1>Calculadora Aritmética</h1>

      <div class="form">
        <input
          type="number"
          placeholder="Primeiro número"
          v-model.number="num1"
        />

        <select v-model="operacao">
          <option value="+">+</option>
          <option value="-">−</option>
          <option value="*">×</option>
          <option value="/">÷</option>
        </select>

        <input
          type="number"
          placeholder="Segundo número"
          v-model.number="num2"
        />
      </div>

      <div class="resultado">
        Resultado: {{ resultado }}
      </div>
    </section>
  </main>
</template>

<script setup>
import { ref, computed } from 'vue'

const num1 = ref(null)
const num2 = ref(null)
const operacao = ref('+')

const resultado = computed(() => {
  if (num1.value === null || num2.value === null) return '—'

  switch (operacao.value) {
    case '+':
      return num1.value + num2.value
    case '-':
      return num1.value - num2.value
    case '*':
      return num1.value * num2.value
    case '/':
      return num2.value === 0 ? 'Erro' : num1.value / num2.value
    default:
      return '—'
  }
})
</script>

<style scoped>
.container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #121212;
  font-family: Arial, Helvetica, sans-serif;
}

.card {
  background: #1e1e1e;
  padding: 24px;
  border-radius: 12px;
  width: 340px;
  text-align: center;
}

h1 {
  margin-bottom: 20px;
}

.form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input,
select {
  flex: 1;
  padding: 8px;
  font-size: 16px;
}

.resultado {
  font-size: 18px;
  font-weight: bold;
}
</style>
