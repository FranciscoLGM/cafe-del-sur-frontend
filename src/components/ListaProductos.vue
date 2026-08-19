<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

// Aquí guardaremos nuestros productos 
const productos = ref([])

// Función para traer datos de Spring Boot
const obtenerProductos = async () => {
  try {
    const response = await axios.get('https://cafedelsur-production.up.railway.app/api/productos')
    productos.value = response.data
  } catch (error) {
    console.error("Hubo un error al conectar con la API:", error)
  }
}

const eliminar = async (id) => {
  const confirmar = confirm("¿Estás seguro de eliminar este producto?")

  if (confirmar) {
    try {
      // Enviamos la petición DELETE a la URL con el ID específico
      await axios.delete(`https://cafedelsur-production.up.railway.app/api/productos/${id}`)

      alert("Producto eliminado correctamente")

      // Recargar la lista para que desaparezca de la tabla
      obtenerProductos()
    } catch (error) {
      console.error("Error al eliminar:", error)
      alert("No se pudo eliminar el producto.")
    }
  }
}

// Se ejecuta cuando el componente se carga en pantalla
onMounted(() => {
  obtenerProductos()
})

defineExpose({
  obtenerProductos
})

defineEmits(['editar-producto']) 
</script>

<template>
  <div class="tabla-container">
    <h2>Inventario Detallado</h2>

    <table class="tabla-cafe">
      <thead>
        <tr>
          <th>Nombre</th>
          <th>Precio</th>
          <th>Stock</th>
          <th>Categoría</th>
          <th>Estado</th>
          <th>Acciones</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="producto in productos" :key="producto.idProducto">
          <td>{{ producto.nombre }}</td>
          <td>${{ producto.precio.toLocaleString() }}</td>
          <td>{{ producto.stock }}</td>
          <td>{{ producto.categoria?.nombre || 'Sin categoría' }}</td>
          <td>
            <span :class="producto.activo ? 'badge-activo' : 'badge-inactivo'">
              {{ producto.activo ? 'Activo' : 'Inactivo' }}
            </span>
          </td>
          <td>
            <button class="btn-edit" @click="$emit('editar-producto', producto)">
              <i class="fa-solid fa-pen-to-square"></i>
            </button>
            <button class="btn-delete" @click="eliminar(producto.idProducto)">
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
}

.tabla-cafe td {
  padding: 20px 15px;
}

/* Efecto hover para las filas */
.tabla-cafe tr:hover {
  background-color: #fafafa;
}

/* Estilos para los estados (Badges) */
.badge-activo {
  background-color: #d4edda;
  color: #155724;
  padding: 4px 8px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: bold;
}

.badge-inactivo {
  background-color: #f8d7da;
  color: #721c24;
  padding: 4px 8px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: bold;
}

/* Botones de acción */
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
  /* Un ámbar suave para editar */
}

.btn-delete {
  color: #dc2626;
  /* Un rojo elegante para eliminar */
}

.btn-edit:hover,
.btn-delete:hover {
  transform: scale(1.1);
  filter: brightness(1.2);
  /* Brilla un poco al pasar el mouse */
}
</style>