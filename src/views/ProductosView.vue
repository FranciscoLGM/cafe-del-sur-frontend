<script setup>
import { ref } from 'vue'
import FormularioProducto from '../components/FormularioProducto.vue'
import ListaProductos from '../components/ListaProductos.vue'

const listaRef = ref(null)
const mostrarModal = ref(false)
const productoSeleccionado = ref(null)

const abrirNuevo = () => {
    productoSeleccionado.value = null
    mostrarModal.value = true
}

const abrirEditar = (producto) => {
    productoSeleccionado.value = producto
    mostrarModal.value = true
}

const cerrarModal = () => {
    mostrarModal.value = false
    productoSeleccionado.value = null
}

const refrescarInventario = () => {
    if (listaRef.value) {
        listaRef.value.obtenerProductos()
    }
    cerrarModal()
}
</script>

<template>
    <main class="main-container">
        <header class="header-section">
            <h1>Café del Sur</h1>
            <button @click="abrirNuevo" class="btn-primary">
                <i class="fa-solid fa-plus"></i> Nuevo Producto
            </button>
        </header>

        <Transition name="fade">
            <FormularioProducto v-if="mostrarModal" :productoAEditar="productoSeleccionado"
                @producto-guardado="refrescarInventario" @cerrar="cerrarModal" />
        </Transition>

        <ListaProductos ref="listaRef" @editar-producto="abrirEditar" />
    </main>
</template>

<style scoped>
.main-container {
    max-width: 1100px;
    margin: 40px auto;
    padding: 0 24px;
    color: var(--espresso-dark);
}

.header-section {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 32px;
    padding-bottom: 16px;
    border-bottom: 1px solid var(--border-color);
}

h1 {
    font-size: 1.75rem;
    font-weight: 700;
    color: var(--espresso);
    margin: 0;
    letter-spacing: -0.5px;
}

.btn-primary {
    background-color: var(--espresso);
    color: white;
    border: none;
    padding: 12px 24px;
    border-radius: var(--radius-md);
    cursor: pointer;
    font-weight: 600;
    font-size: 0.95rem;
    box-shadow: var(--shadow-sm);
    transition: var(--transition);
    display: flex;
    align-items: center;
    gap: 8px;
}

.btn-primary:hover {
    background-color: var(--espresso-dark);
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(44, 30, 21, 0.15);
}

.btn-primary:active {
    transform: translateY(0);
}

.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.3s ease, transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.fade-enter-from,
.fade-leave-to {
    opacity: 0;
    transform: scale(0.96) translateY(-10px);
}

/* 🌟 Selector profundo para corregir alineaciones y textos negros rebeldes */
.main-container :deep(th) {
    text-align: left;
    /* Corrige el desfase alineando los nombres de las columnas a la izquierda */
}

.main-container :deep(td),
.main-container :deep(p),
.main-container :deep(span),
.main-container :deep(div),
.main-container :deep(label) {
    color: var(--espresso-dark);
}

.main-container :deep(h1),
.main-container :deep(h2),
.main-container :deep(h3),
.main-container :deep(h4) {
    color: var(--espresso);
    font-weight: 700;
}
</style>