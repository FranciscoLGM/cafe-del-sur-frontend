<script setup>
import { ref, onMounted, watch, computed, nextTick } from 'vue'
import axios from 'axios'

// 1. Definimos las Props y Emits al principio 
const props = defineProps(['productoAEditar'])
const emit = defineEmits(['producto-guardado'])

// 2. Variables de estado
const categorias = ref([])
const nuevoProducto = ref({
  nombre: '',
  precio: '',
  stock: '',
  activo: true,
  categoria: { idCategoria: 1 }
})
const inputNombre = ref(null)

const formularioValido = computed(() => {
  const p = nuevoProducto.value
  return (
    p.nombre.trim() !== '' &&
    p.precio > 0 &&
    // Verificamos que stock no sea una cadena vacía y sea >= 0
    p.stock !== '' &&
    p.stock !== null &&
    p.stock >= 0 &&
    p.categoria.idCategoria !== null
  )
})

// 3. Vigilante para la edición 
watch(() => props.productoAEditar, (nuevoValor) => {
  if (nuevoValor) {
    // Usamos JSON para asegurar una copia limpia y profunda
    nuevoProducto.value = JSON.parse(JSON.stringify(nuevoValor));
  } else {
    // Si no hay producto, reiniciamos al estado inicial
    nuevoProducto.value = {
      nombre: '',
      precio: '',
      stock: '',
      activo: true,
      categoria: { idCategoria: 1 }
    };
  }
}, { immediate: true, deep: true }); // 'immediate' es clave para la primera vez

// 4. Funciones de carga
const obtenerCategorias = async () => {
  try {
    const response = await axios.get('https://cafedelsur-production.up.railway.app/api/categorias')
    categorias.value = response.data
  } catch (error) {
    console.error("Error al traer categorías:", error)
  }
}

onMounted(async () => {
  obtenerCategorias()
  // Esperamos a que el DOM se procese y damos foco
  await nextTick()
  inputNombre.value?.focus()
})

// 5. Lógica de guardado (POST / PUT)
const guardar = async () => {
  const esEdicion = nuevoProducto.value.idProducto != null
  const url = esEdicion
    ? `https://cafedelsur-production.up.railway.app/api/productos/${nuevoProducto.value.idProducto}`
    : 'https://cafedelsur-production.up.railway.app/api/productos'

  try {
    if (esEdicion) {
      await axios.put(url, nuevoProducto.value)
    } else {
      await axios.post(url, nuevoProducto.value)
    }

    alert(esEdicion ? "¡Producto actualizado!" : "¡Producto registrado!")
    emit('producto-guardado')

    // Limpiar
    nuevoProducto.value = { nombre: '', precio: '', stock: '', activo: true, categoria: { idCategoria: 1 } }
  } catch (error) {
    console.error("Error al guardar:", error)
    alert("Error en la operación.")
  }
}
</script>

<template>
  <div class="modal-overlay" @click.self="$emit('cerrar')">
    <div class="card-form">
      <h3>{{ nuevoProducto.idProducto ? 'Editar Producto' : 'Registrar Nuevo' }}</h3>

      <div class="form-group">
        <label>Nombre</label>
        <input ref="inputNombre" v-model="nuevoProducto.nombre" placeholder="Ej. Café Espresso" />

        <label>Precio</label>
        <input v-model.number="nuevoProducto.precio" placeholder="Ej. 20000" type="number" />

        <label>Stock</label>
        <input v-model.number="nuevoProducto.stock" placeholder="Ej. 10" type="number" />

        <label>Categoría</label>
        <select v-model="nuevoProducto.categoria.idCategoria">
          <option v-for="cat in categorias" :key="cat.idCategoria" :value="cat.idCategoria">
            {{ cat.nombre }}
          </option>
        </select>

        <div class="checkbox-group">
          <input type="checkbox" id="estadoActivo" v-model="nuevoProducto.activo" />
          <label for="estadoActivo">Producto disponible (Activo)</label>
        </div>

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

input,
select {
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  outline: none;
}

input:focus {
  border-color: #4b3621;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 0;
  cursor: pointer;
}

.checkbox-group input {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.checkbox-group label {
  margin-bottom: 0;
  cursor: pointer;
  color: #4b3621;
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