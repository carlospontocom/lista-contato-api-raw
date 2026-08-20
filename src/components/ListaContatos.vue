<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Contato {
  id: number
  name: string
  email: string
  phone: string
}

const contatos = ref<Contato[]>([])

onMounted(async () => {
  try {
    const response = await fetch("https://raw.githubusercontent.com/carlospontocom/lista-contatos/main/contatos.json")
    contatos.value = await response.json() as Contato[]
  } catch (error) {
    console.error("Erro ao carregar contatos:", error)
  }
})
</script>

<template>
  <div>
    <h1>Lista de Contatos</h1>
    <ul class="crachas">
      <li v-for="contato in contatos" :key="contato.id" class="cracha">
        <strong>{{ contato.name }}</strong><br>
        Email: {{ contato.email }}<br>
        Telefone: {{ contato.phone }}
      </li>
    </ul>
  </div>
</template>


<style scoped>
* {
  padding: 0;
  margin: 0;
  box-sizing: border-box;
}

h1{
  text-align: center;
  padding: 20px 0 10px;
}

li {
  list-style: none;
}

.crachas {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

.cracha {
  border-radius: 10px;
  border: 1px solid #ccc;
  padding: 20px;
}

@media (min-width:568px) {
  .crachas {
    grid-template-columns: 1fr 1fr;
    max-width: 992px;
    margin: 0 auto;
  }
}
</style>
