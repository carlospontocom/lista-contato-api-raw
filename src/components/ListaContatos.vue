<script setup lang="ts">
import { ref, onMounted, computed } from 'vue'
import axios from 'axios'

interface Contato {
  id: number
  name: string
  email: string
  phone: string
}

const contatos = ref<Contato[]>([])
const filtro = ref('')

// Campos do formulário
const name = ref('')
const email = ref('')
const phone = ref('')

// Controle do modal de edição
const showModal = ref(false)
const contatoEditando = ref<Contato | null>(null)

// Carregar contatos
onMounted(async () => {
  try {
    const response = await axios.get("http://localhost:3000/contatos")
    contatos.value = response.data as Contato[]
  } catch (error) {
    console.error("Erro ao carregar contatos:", error)
  }
})

// Adicionar novo contato
async function adicionarContato() {
  const novoContato: Omit<Contato, 'id'> = {
    name: name.value,
    email: email.value,
    phone: phone.value
  }

  try {
    const response = await axios.post("http://localhost:3000/contatos", novoContato)
    contatos.value.push(response.data)

    name.value = ''
    email.value = ''
    phone.value = ''
  } catch (error) {
    console.error("Erro ao adicionar contato:", error)
  }
}

// Deletar contato
async function deletarContato(id: number) {
  try {
    await axios.delete(`http://localhost:3000/contatos/${id}`)
    contatos.value = contatos.value.filter(c => c.id !== id)
  } catch (error) {
    console.error("Erro ao deletar contato:", error)
  }
}

// Abrir modal de edição
function abrirModal(contato: Contato) {
  contatoEditando.value = { ...contato }
  showModal.value = true
}

// Salvar edição
async function salvarEdicao() {
  if (!contatoEditando.value) return
  try {
    const response = await axios.put(
      `http://localhost:3000/contatos/${contatoEditando.value.id}`,
      contatoEditando.value
    )
    const index = contatos.value.findIndex(c => c.id === contatoEditando.value!.id)
    contatos.value[index] = response.data
    showModal.value = false
    contatoEditando.value = null
  } catch (error) {
    console.error("Erro ao editar contato:", error)
  }
}

// Filtrar contatos
const contatosFiltrados = computed(() =>
  contatos.value.filter(c =>
    c.name.toLowerCase().includes(filtro.value.toLowerCase()) ||
    c.email.toLowerCase().includes(filtro.value.toLowerCase())
  )
)
</script>

<template>
  <div>
    <h1>Lista de Contatos</h1>

    <!-- Barra de pesquisa -->
    <input v-model="filtro" type="text" placeholder="Pesquisar por nome ou email" class="pesquisa" />

    <!-- Formulário -->
    <form @submit.prevent="adicionarContato" class="formulario">
      <div class="campo">
        <label>Nome</label>
        <input v-model="name" type="text" required />
      </div>
      <div class="campo">
        <label>Email</label>
        <input v-model="email" type="email" required />
      </div>
      <div class="campo">
        <label>Telefone</label>
        <input v-model="phone" type="text" required />
      </div>
      <button type="submit">Adicionar</button>
    </form>

    <!-- Lista -->
    <ul class="crachas">
      <li v-for="contato in contatosFiltrados" :key="contato.id" class="cracha">
        <strong>{{ contato.name }}</strong><br>
        Email: {{ contato.email }}<br>
        Telefone: {{ contato.phone }}<br>
        <button @click="abrirModal(contato)">Editar</button>
        <button @click="deletarContato(contato.id)">Excluir</button>
      </li>
    </ul>

    <!-- Modal de edição -->
    <div v-if="showModal" class="modal">
      <div class="modal-content">
        <h2>Editar Contato</h2>
        <div class="campo">
          <label>Nome</label>
          <input v-model="contatoEditando!.name" type="text" />
        </div>
        <div class="campo">
          <label>Email</label>
          <input v-model="contatoEditando!.email" type="email" />
        </div>
        <div class="campo">
          <label>Telefone</label>
          <input v-model="contatoEditando!.phone" type="text" />
        </div>
        <button @click="salvarEdicao">Salvar</button>
        <button @click="showModal=false">Cancelar</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
h1 {
  text-align: center;
  padding: 20px 0 10px;
}

.pesquisa {
  display: block;
  margin: 0 auto 20px;
  padding: 8px;
  width: 80%;
  max-width: 400px;
  border: 1px solid #ccc;
  border-radius: 6px;
}

.formulario {
  display: flex;
  flex-direction: column;
  gap: 12px;
  max-width: 400px;
  margin: 0 auto 20px;
  padding: 25px;
}

.campo {
  display: flex;
  flex-direction: column;
}

.campo label {
  margin-bottom: 4px;
  font-weight: bold;
}

.formulario input {
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 6px;
}

.formulario button {
  padding: 10px;
  border: none;
  background: #4caf50;
  color: #fff;
  border-radius: 6px;
  cursor: pointer;
}

.formulario button:hover {
  background: #45a049;
}

.crachas {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
  padding: 25px;
}

.cracha {
  border-radius: 10px;
  border: 1px solid #ccc;
  padding: 20px;
}

.cracha button {
  margin-top: 10px;
  margin-right: 8px;
  padding: 6px 12px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.cracha button:first-of-type {
  background: #2196f3;
  color: #fff;
}

.cracha button:last-of-type {
  background: #f44336;
  color: #fff;
}

.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-content {
  background: #fff;
  padding: 20px;
  border-radius: 10px;
  width: 300px;
}
</style>
