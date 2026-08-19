<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

const clientes = ref([])

const obtenerClientes = async () => {
    try {
        const response = await axios.get('https://cafedelsur-production.up.railway.app/api/clientes')
        clientes.value = response.data
    } catch (error) {
        console.error("Hubo un error al conectar con la API de clientes:", error)
    }
}

const eliminar = async (id) => {
    const confirmar = confirm("¿Estás seguro de eliminar este cliente?")
    if (confirmar) {
        try {
            await axios.delete(`https://cafedelsur-production.up.railway.app/api/clientes/${id}`)
            alert("Cliente eliminado correctamente")
            obtenerClientes()
        } catch (error) {
            console.error("Error al eliminar:", error)
            alert("No se pudo eliminar el cliente.")
        }
    }
}

onMounted(() => {
    obtenerClientes()
})

defineExpose({ obtenerClientes })
defineEmits(['editar-cliente'])
</script>

<template>
    <div class="tabla-container">
        <h2>Directorio de Clientes</h2>

        <table class="tabla-cafe">
            <thead>
                <tr>
                    <th>Nombre Completo</th>
                    <th>Email</th>
                    <th>Teléfono</th>
                    <th>Dirección</th>
                    <th>Acciones</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="cliente in clientes" :key="cliente.idCliente">
                    <td>{{ cliente.nombre }} {{ cliente.apellido }}</td>
                    <td>{{ cliente.email }}</td>
                    <td>{{ cliente.telefono || 'N/A' }}</td>
                    <td>{{ cliente.direccion || 'N/A' }}</td>
                    <td>
                        <button class="btn-edit" @click="$emit('editar-cliente', cliente)">
                            <i class="fa-solid fa-pen-to-square"></i>
                        </button>
                        <button class="btn-delete" @click="eliminar(cliente.idCliente)">
                            <i class="fa-solid fa-trash-can"></i>
                        </button>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>
</template>

<style scoped>
.tabla-container {
    background-color: white;
    padding: 32px;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
}

h2 {
    margin-bottom: 40px;
    text-align: center;
    color: #4b3621;
}

.tabla-cafe {
    width: 100%;
    border-collapse: collapse;
    margin-top: 15px;
}

.tabla-cafe th {
    background-color: transparent;
    border-bottom: 2px solid #f8f5f2;
    padding-bottom: 15px;
    text-align: left;
    color: #4b3621;
}

.tabla-cafe td {
    padding: 20px 15px;
}

.tabla-cafe tr:hover {
    background-color: #fafafa;
}

.btn-edit,
.btn-delete {
    border: none;
    background: none;
    cursor: pointer;
    font-size: 1.1rem;
    margin-right: 5px;
    transition: transform 0.2s;
}

.btn-edit {
    color: #f59e0b;
}

.btn-delete {
    color: #dc2626;
}

.btn-edit:hover,
.btn-delete:hover {
    transform: scale(1.1);
    filter: brightness(1.2);
}
</style>