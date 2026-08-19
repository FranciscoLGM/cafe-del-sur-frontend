<script setup>
import { ref, onMounted, watch, computed, nextTick } from 'vue'
import axios from 'axios'

const props = defineProps(['clienteAEditar'])
const emit = defineEmits(['cliente-guardado', 'cerrar'])

const nuevoCliente = ref({
    nombre: '',
    apellido: '',
    email: '',
    telefono: '',
    direccion: ''
})

const inputNombre = ref(null)

const formularioValido = computed(() => {
    const c = nuevoCliente.value
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    const soloLetras = /^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]+$/

    return (
        c.nombre.trim() !== '' && soloLetras.test(c.nombre) &&
        c.apellido.trim() !== '' && soloLetras.test(c.apellido) &&
        emailRegex.test(c.email)
    )
})

watch(() => props.clienteAEditar, (nuevoValor) => {
    if (nuevoValor) {
        nuevoCliente.value = JSON.parse(JSON.stringify(nuevoValor))
    } else {
        nuevoCliente.value = { nombre: '', apellido: '', email: '', telefono: '', direccion: '' }
    }
}, { immediate: true, deep: true })

onMounted(async () => {
    await nextTick()
    inputNombre.value?.focus()
})

const guardar = async () => {
    const esEdicion = nuevoCliente.value.idCliente != null
    const url = esEdicion
        ? `https://cafedelsur-production.up.railway.app/api/clientes/${nuevoCliente.value.idCliente}`
        : 'https://cafedelsur-production.up.railway.app/api/clientes'

    try {
        if (esEdicion) {
            await axios.put(url, nuevoCliente.value)
        } else {
            await axios.post(url, nuevoCliente.value)
        }

        alert(esEdicion ? "¡Cliente actualizado!" : "¡Cliente registrado!")
        emit('cliente-guardado')
        nuevoCliente.value = { nombre: '', apellido: '', email: '', telefono: '', direccion: '' }
    } catch (error) {
        console.error("Error al guardar el cliente:", error)
        alert("Error en la operación.")
    }
}
</script>

<template>
    <div class="modal-overlay" @click.self="$emit('cerrar')">
        <div class="card-form">
            <h3>{{ nuevoCliente.idCliente ? 'Editar Cliente' : 'Registrar Nuevo Cliente' }}</h3>

            <div class="form-group">
                <label>Nombre</label>
                <input ref="inputNombre" v-model="nuevoCliente.nombre" placeholder="Ej. Juan" />

                <label>Apellido</label>
                <input v-model="nuevoCliente.apellido" placeholder="Ej. Pérez" />

                <label>Email</label>
                <input v-model="nuevoCliente.email" placeholder="Ej. juan.perez@email.com" type="email" />

                <label>Teléfono</label>
                <input v-model="nuevoCliente.telefono" placeholder="Ej. 3001234567" />

                <label>Dirección</label>
                <input v-model="nuevoCliente.direccion" placeholder="Ej. Calle 10 #20-30" />

                <button @click="guardar" class="btn-save" :disabled="!formularioValido"
                    :class="{ 'btn-disabled': !formularioValido }">
                    Confirmar
                </button>
                <button @click="$emit('cerrar')" class="btn-cancel">Cancelar</button>
            </div>
        </div>
    </div>
</template>

<style scoped>
.modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(75, 54, 33, 0.2);
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 1000;
}

.card-form {
    background: white;
    padding: 30px;
    border-radius: 16px;
    width: 90%;
    max-width: 450px;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
}

.form-group {
    display: flex;
    flex-direction: column;
    gap: 15px;
}

label {
    font-weight: bold;
    color: #4b3621;
    font-size: 0.9rem;
    margin-bottom: -10px;
}

input {
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 8px;
    outline: none;
}

input:focus {
    border-color: #4b3621;
}

.btn-disabled {
    background-color: #a6a6a6 !important;
    cursor: not-allowed;
    opacity: 0.7;
}

.btn-save {
    background-color: #4b3621;
    color: white;
    border: none;
    padding: 14px;
    border-radius: 8px;
    cursor: pointer;
    font-weight: bold;
    margin-top: 10px;
}

.btn-cancel {
    background: transparent;
    border: 1px solid #d1d5db;
    color: #4b5563;
    padding: 12px;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    transition: background-color 0.2s;
}

.btn-cancel:hover {
    background-color: #f3f4f6;
}
</style>