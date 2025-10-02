<template>
  <div>
    <!-- Mostrando a mensagem associada à variável reativa -->
    <h1>{{ mensagem }}</h1>

    <!-- Contador usando interpolação com sintaxe de bigode -->
    <div class="contador">
      <p :class="{maior: contador > contador_dois}">Número: {{ contador }}</p>
      <button @click="incrementar">+1</button>
      <button @click="decrementar">-1</button>
    </div>
    <div class="contador">
      <p :class="{maior: contador_dois > contador}">Número: {{ contador_dois }}</p>
      <button @click="incrementar_dois">+1</button>
      <button @click="decrementar_dois">-1</button>
    </div>

    <p>Soma dos contadores: {{soma}}</p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Variável reativa para a mensagem
const mensagem = ref('Contador')

// Variável reativa para o contador
const contador = ref(0)

const contador_dois = ref(0)

const soma = computed (() => (contador.value + contador_dois.value))

// Função para incrementar o contador
function incrementar() {
  contador.value++  // Alterando o valor da variável reativa
}

function decrementar () {
  contador.value--
}

function incrementar_dois() {
  contador_dois.value++  
}

function decrementar_dois () {
  contador_dois.value--
}

</script>

<style scoped>
h1 {
  color: #a542b9ff;
  font-size: 2rem;
  text-align: center;
  margin-top: 50px;
}

.contador {
  margin-top: 5px;
  text-align: center;
}

p{
  text-align: center;
}

button {
  padding: 5px 10px;
  font-size: 1rem;
  cursor: pointer;
  margin: 10px 10px;
}

.maior{
  color: #a542b9ff;
}

</style>