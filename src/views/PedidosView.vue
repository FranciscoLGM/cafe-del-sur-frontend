<script setup>
import { ref, onMounted, computed } from 'vue'
import axios from 'axios'

const pedidos = ref([])
const clientes = ref([])
const productos = ref([])
const mostrarModal = ref(false)
const editando = ref(false)

const nuevoPedido = ref({
    idPedido: null,
    cliente: { idCliente: null },
    estado: 'Pendiente',
    fechaPedido: '',
    detalles: []
})

const productoSeleccionadoId = ref(null)
const cantidadSeleccionada = ref(1)

const totalPedido = computed(() => {
    return nuevoPedido.value.detalles.reduce((suma, item) => suma + item.subtotal, 0)
})

const formularioValido = computed(() => {
    return nuevoPedido.value.cliente.idCliente !== null && nuevoPedido.value.detalles.length > 0
})

const cargarDatos = async () => {
    try {
        const [resPedidos, resClientes, resProductos] = await Promise.all([
            axios.get('https://cafedelsur-production.up.railway.app/api/pedidos'),
            axios.get('https://cafedelsur-production.up.railway.app/api/clientes'),
            axios.get('https://cafedelsur-production.up.railway.app/api/productos')
        ])
        pedidos.value = resPedidos.data
        clientes.value = resClientes.data
        productos.value = resProductos.data
    } catch (error) {
        console.error("Error al cargar los datos:", error)
    }
}

const abrirModal = async () => {
    try {
        const [resClientes, resProductos] = await Promise.all([
            axios.get('https://cafedelsur-production.up.railway.app/api/clientes'),
            axios.get('https://cafedelsur-production.up.railway.app/api/productos')
        ])
        clientes.value = resClientes.data
        productos.value = resProductos.data
        editando.value = false
        nuevoPedido.value = { cliente: { idCliente: null }, estado: 'Pendiente', detalles: [] }
        mostrarModal.value = true
    } catch (e) {
        console.error("Error al actualizar catálogos", e)
    }
}

const abrirEditarModal = async (pedido) => {
    try {
        const [resClientes, resProductos] = await Promise.all([
            axios.get('https://cafedelsur-production.up.railway.app/api/clientes'),
            axios.get('https://cafedelsur-production.up.railway.app/api/productos')
        ])
        clientes.value = resClientes.data
        productos.value = resProductos.data
        editando.value = true

        nuevoPedido.value = {
            idPedido: pedido.idPedido,
            cliente: { idCliente: pedido.cliente?.idCliente || null },
            estado: pedido.estado || 'Pendiente',
            fechaPedido: pedido.fechaPedido,
            detalles: pedido.detalles ? pedido.detalles.map(d => ({
                idDetalle: d.idDetalle,
                cantidad: d.cantidad,
                precioUnitario: d.precioUnitario,
                subtotal: d.subtotal,
                producto: { idProducto: d.producto?.idProducto, nombre: d.producto?.nombre }
            })) : []
        }
        mostrarModal.value = true
    } catch (e) {
        console.error("Error al cargar datos para edición", e)
    }
}

onMounted(() => {
    cargarDatos()
})

const agregarProducto = () => {
    if (!productoSeleccionadoId.value || cantidadSeleccionada.value <= 0) return

    const prod = productos.value.find(p => p.idProducto === productoSeleccionadoId.value)
    if (!prod) return

    const detalleExistente = nuevoPedido.value.detalles.find(d => d.producto.idProducto === prod.idProducto)

    if (detalleExistente) {
        detalleExistente.cantidad += cantidadSeleccionada.value
        detalleExistente.subtotal = detalleExistente.cantidad * detalleExistente.precioUnitario
    } else {
        nuevoPedido.value.detalles.push({
            cantidad: cantidadSeleccionada.value,
            precioUnitario: prod.precio,
            subtotal: cantidadSeleccionada.value * prod.precio,
            producto: { idProducto: prod.idProducto, nombre: prod.nombre }
        })
    }
    productoSeleccionadoId.value = null
    cantidadSeleccionada.value = 1
}

const eliminarProductoDelDetalle = (index) => {
    nuevoPedido.value.detalles.splice(index, 1)
}

const guardarPedido = async () => {
    try {
        nuevoPedido.value.total = totalPedido.value

        if (editando.value) {
            await axios.put(`https://cafedelsur-production.up.railway.app/api/pedidos/${nuevoPedido.value.idPedido}`, {
                idPedido: nuevoPedido.value.idPedido,
                fechaPedido: nuevoPedido.value.fechaPedido,
                total: nuevoPedido.value.total,
                estado: nuevoPedido.value.estado,
                cliente: { idCliente: nuevoPedido.value.cliente.idCliente }
            })

            const nuevosDetalles = nuevoPedido.value.detalles.filter(d => !d.idDetalle)
            if (nuevosDetalles.length > 0) {
                const promesasDetalles = nuevosDetalles.map(detalle => {
                    return axios.post('https://cafedelsur-production.up.railway.app/api/detalle-pedidos', {
                        cantidad: detalle.cantidad,
                        precioUnitario: detalle.precioUnitario,
                        subtotal: detalle.subtotal,
                        pedido: { idPedido: nuevoPedido.value.idPedido },
                        producto: { idProducto: detalle.producto.idProducto }
                    })
                })
                await Promise.all(promesasDetalles)
            }
            alert("¡Pedido actualizado con éxito!")
        } else {
            nuevoPedido.value.fechaPedido = new Date().toISOString()
            const respuestaPedido = await axios.post('https://cafedelsur-production.up.railway.app/api/pedidos', {
                fechaPedido: nuevoPedido.value.fechaPedido,
                total: nuevoPedido.value.total,
                estado: nuevoPedido.value.estado,
                cliente: { idCliente: nuevoPedido.value.cliente.idCliente }
            })

            const pedidoGuardado = respuestaPedido.data
            const promesasDetalles = nuevoPedido.value.detalles.map(detalle => {
                return axios.post('https://cafedelsur-production.up.railway.app/api/detalle-pedidos', {
                    cantidad: detalle.cantidad,
                    precioUnitario: detalle.precioUnitario,
                    subtotal: detalle.subtotal,
                    pedido: { idPedido: pedidoGuardado.idPedido },
                    producto: { idProducto: detalle.producto.idProducto }
                })
            })
            await Promise.all(promesasDetalles)
            alert("¡Pedido registrado con éxito en Café del Sur!")
        }
        cerrarModal()
        await cargarDatos()
    } catch (error) {
        console.error(error)
        alert("Hubo un fallo al procesar el pedido.")
    }
}

const cerrarModal = () => {
    mostrarModal.value = false
    editando.value = false
    nuevoPedido.value = { idPedido: null, cliente: { idCliente: null }, estado: 'Pendiente', detalles: [] }
    productoSeleccionadoId.value = null
    cantidadSeleccionada.value = 1
}

const eliminarPedidoCompleto = async (id) => {
    if (confirm("¿Estás seguro de eliminar este registro de pedido?")) {
        try {
            await axios.delete(`https://cafedelsur-production.up.railway.app/api/pedidos/${id}`)
            alert("Pedido removido.")
            cargarDatos()
        } catch (error) {
            console.error(error)
        }
    }
}
</script>

<template>
    <main class="main-container">
        <header class="header-section">
            <h1>Historial de Pedidos</h1>
            <button @click="abrirModal" class="btn-primary">
                <i class="fa-solid fa-receipt"></i> Registrar Venta / Pedido
            </button>
        </header>

        <div class="tabla-container">
            <table class="tabla-cafe">
                <thead>
                    <tr>
                        <th>ID Pedido</th>
                        <th>Fecha</th>
                        <th>Cliente</th>
                        <th>Estado</th>
                        <th>Total</th>
                        <th>Acciones</th>
                    </tr>
                </thead>
                <tbody>
                    <tr v-for="ped in pedidos" :key="ped.idPedido">
                        <td>#{{ ped.idPedido }}</td>
                        <td>{{ ped.fechaPedido ? new Date(ped.fechaPedido).toLocaleString() : 'N/A' }}</td>
                        <td>{{ ped.cliente ? `${ped.cliente.nombre} ${ped.cliente.apellido}` : 'Sin Cliente' }}</td>
                        <td>
                            <span :class="'badge-' + ped.estado?.toLowerCase()">
                                {{ ped.estado }}
                            </span>
                        </td>
                        <td>${{ ped.total?.toLocaleString() }}</td>
                        <td>
                            <button class="btn-edit" @click="abrirEditarModal(ped)" title="Editar Pedido">
                                <i class="fa-solid fa-pen-to-square"></i>
                            </button>
                            <button class="btn-delete" @click="eliminarPedidoCompleto(ped.idPedido)"
                                title="Eliminar Pedido">
                                <i class="fa-solid fa-trash-can"></i>
                            </button>
                        </td>
                    </tr>
                    <tr v-if="pedidos.length === 0">
                        <td colspan="6" style="text-align: center; color: var(--text-muted); padding: 30px;">
                            No hay pedidos registrados.
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>

        <Transition name="fade">
            <div v-if="mostrarModal" class="modal-overlay" @click.self="cerrarModal">
                <div class="card-form modal-grande">
                    <h3>{{ editando ? `Editar Pedido #${nuevoPedido.idPedido}` : 'Nueva Venta (Pedido)' }}</h3>

                    <div class="form-group">
                        <label>Cliente que realiza el pedido</label>
                        <select v-model="nuevoPedido.cliente.idCliente">
                            <option :value="null" disabled>-- Seleccione un Cliente --</option>
                            <option v-for="cli in clientes" :key="cli.idCliente" :value="cli.idCliente">
                                {{ cli.nombre }} {{ cli.apellido }} ({{ cli.email }})
                            </option>
                        </select>

                        <div v-if="editando" style="display: flex; flex-direction: column; gap: 16px;">
                            <label>Estado del Pedido</label>
                            <select v-model="nuevoPedido.estado">
                                <option value="Pendiente">Pendiente</option>
                                <option value="Completado">Completado</option>
                                <option value="Cancelado">Cancelado</option>
                            </select>
                        </div>

                        <hr class="divisor">

                        <h4>Agregar Productos al Pedido</h4>
                        <div class="agregar-producto-row">
                            <div class="col-select">
                                <label>Producto</label>
                                <select v-model="productoSeleccionadoId">
                                    <option :value="null" disabled>-- Seleccione Producto --</option>
                                    <option v-for="prod in productos" :key="prod.idProducto" :value="prod.idProducto"
                                        :disabled="prod.stock <= 0">
                                        {{ prod.nombre }} - ${{ prod.precio.toLocaleString() }} (Stock: {{ prod.stock
                                        }})
                                    </option>
                                </select>
                            </div>
                            <div class="col-cantidad">
                                <label>Cant.</label>
                                <input type="number" v-model.number="cantidadSeleccionada" min="1">
                            </div>
                            <button type="button" @click="agregarProducto" class="btn-add"
                                :disabled="!productoSeleccionadoId">
                                Añadir
                            </button>
                        </div>

                        <div class="detalle-tabla-wrapper">
                            <table class="tabla-detalle">
                                <thead>
                                    <tr>
                                        <th>Producto</th>
                                        <th>Precio U.</th>
                                        <th>Cantidad</th>
                                        <th>Subtotal</th>
                                        <th></th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr v-for="(item, index) in nuevoPedido.detalles" :key="index">
                                        <td>{{ item.producto.nombre }}</td>
                                        <td>${{ item.precioUnitario.toLocaleString() }}</td>
                                        <td>{{ item.cantidad }}</td>
                                        <td>${{ item.subtotal.toLocaleString() }}</td>
                                        <td>
                                            <button @click="eliminarProductoDelDetalle(index)"
                                                class="btn-remove-item">×</button>
                                        </td>
                                    </tr>
                                    <tr v-if="nuevoPedido.detalles.length === 0">
                                        <td colspan="5" class="tabla-vacia">Ningún producto agregado al pedido todavía.
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>

                        <div class="total-seccion">
                            <span>TOTAL GENERAL:</span>
                            <strong>${{ totalPedido.toLocaleString() }}</strong>
                        </div>

                        <button @click="guardarPedido" class="btn-save" :disabled="!formularioValido"
                            :class="{ 'btn-disabled': !formularioValido }">
                            Procesar y Guardar Pedido
                        </button>
                        <button @click="cerrarModal" class="btn-cancel">Cancelar</button>
                    </div>
                </div>
            </div>
        </Transition>
    </main>
</template>

<style scoped>
.main-container {
    max-width: 1150px;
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

h1,
h3,
h4 {
    color: var(--espresso);
    font-weight: 700;
    margin: 0;
}

h1 {
    font-size: 1.75rem;
    letter-spacing: -0.5px;
}

h3 {
    font-size: 1.4rem;
    margin-bottom: 20px;
}

h4 {
    font-size: 1.05rem;
    margin-bottom: 12px;
    color: var(--latte);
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
    transition: var(--transition);
    display: flex;
    align-items: center;
    gap: 8px;
}

.btn-primary:hover {
    background-color: var(--espresso-dark);
    transform: translateY(-1px);
    box-shadow: 0 5px 15px rgba(75, 54, 33, 0.2);
}

.tabla-container {
    background-color: var(--cream-card);
    padding: 24px;
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-md);
    border: 1px solid var(--border-light);
    overflow-x: auto;
}

.tabla-cafe {
    width: 100%;
    border-collapse: separate;
    border-spacing: 0;
}

.tabla-cafe th {
    background-color: var(--cream-bg);
    padding: 14px 16px;
    text-align: left;
    color: var(--espresso);
    font-weight: 700;
    font-size: 0.88rem;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    border-bottom: 2px solid var(--border-color);
}

.tabla-cafe td {
    padding: 16px;
    border-bottom: 1px solid var(--border-light);
    color: var(--espresso-dark);
    font-size: 0.95rem;
    font-weight: 600;
    /* 🔥 Grosor unificado (se veía muy delgado) */
}

.tabla-cafe tbody tr:hover {
    background-color: #fefdfb;
}

.btn-edit,
.btn-delete {
    border: none;
    background: none;
    cursor: pointer;
    font-size: 1.15rem;
    transition: var(--transition);
    padding: 6px;
    border-radius: 6px;
}

/* 🌟 Lápiz Amarillo/Caramelo Seguro (Evita volverse crema) */
.btn-edit,
.btn-edit i {
    color: var(--caramel) !important;
}

.btn-edit {
    margin-right: 8px;
}

.btn-edit:hover,
.btn-edit:hover i {
    color: var(--espresso) !important;
}

.btn-edit:hover {
    background-color: var(--cream-bg);
}

.btn-delete {
    color: var(--danger-text);
}

.btn-delete:hover {
    background-color: var(--danger-bg);
    color: #991b1b;
}

.modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(44, 30, 21, 0.4);
    backdrop-filter: blur(10px);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 1000;
    padding: 20px;
}

.card-form {
    background: var(--cream-card);
    padding: 32px;
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-lg);
    border: 1px solid rgba(255, 255, 255, 0.7);
    max-height: 90vh;
    overflow-y: auto;
}

.modal-grande {
    max-width: 700px;
    width: 100%;
}

.form-group {
    display: flex;
    flex-direction: column;
    gap: 16px;
}

label {
    font-size: 0.88rem;
    font-weight: 600;
    color: var(--espresso);
    margin-bottom: -4px;
}

input,
select {
    padding: 11px 14px;
    border: 1px solid var(--border-color);
    border-radius: var(--radius-md);
    background-color: #fff;
    color: var(--espresso-dark);
    font-size: 0.95rem;
    transition: var(--transition);
    outline: none;
}

input:focus,
select:focus {
    border-color: var(--caramel);
    box-shadow: 0 0 0 3px rgba(198, 134, 66, 0.15);
}

.divisor {
    border: 0;
    border-top: 1px solid var(--border-color);
    margin: 12px 0;
}

.agregar-producto-row {
    display: flex;
    gap: 12px;
    align-items: flex-end;
    background-color: var(--cream-bg);
    padding: 16px;
    border-radius: var(--radius-md);
    border: 1px solid #f0e6db;
}

.col-select {
    flex: 2;
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.col-cantidad {
    flex: 0.6;
    display: flex;
    flex-direction: column;
    gap: 8px;
}

.btn-add {
    background-color: var(--latte);
    color: white;
    border: none;
    padding: 0 20px;
    border-radius: var(--radius-md);
    font-weight: 600;
    cursor: pointer;
    height: 44px;
    transition: var(--transition);
}

.btn-add:hover:not(:disabled) {
    background-color: var(--espresso);
}

.btn-add:disabled {
    background-color: #d1d5db;
    color: #9ca3af;
    cursor: not-allowed;
}

.detalle-tabla-wrapper {
    border: 1px solid var(--border-color);
    border-radius: var(--radius-md);
    overflow: hidden;
}

.tabla-detalle {
    width: 100%;
    border-collapse: collapse;
    font-size: 0.9rem;
}

.tabla-detalle th {
    background-color: #fbf9f6;
    padding: 12px;
    text-align: left;
    color: var(--espresso);
    font-weight: 600;
    border-bottom: 1px solid var(--border-color);
}

.tabla-detalle td {
    padding: 12px;
    border-bottom: 1px solid var(--border-light);
    background-color: #fff;
    color: var(--espresso-dark);
}

.btn-remove-item {
    background: transparent;
    border: none;
    color: var(--danger-text);
    font-size: 1.4rem;
    cursor: pointer;
    padding: 2px 8px;
    border-radius: 6px;
    transition: var(--transition);
}

.btn-remove-item:hover {
    background-color: var(--danger-bg);
}

.total-seccion {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: #fdfaf4;
    padding: 18px 20px;
    border-radius: var(--radius-md);
    border: 1px solid #f3e1cb;
}

.total-seccion span {
    font-weight: 700;
    color: var(--espresso);
    font-size: 0.9rem;
}

.total-seccion strong {
    font-size: 1.4rem;
    color: var(--espresso-dark);
    font-weight: 700;
}

.btn-save {
    background-color: var(--espresso);
    color: white;
    border: none;
    padding: 14px;
    border-radius: var(--radius-md);
    cursor: pointer;
    font-weight: 600;
    font-size: 1rem;
    margin-top: 10px;
    transition: var(--transition);
}

.btn-save:hover:not(.btn-disabled) {
    background-color: var(--espresso-dark);
}

.btn-disabled {
    background-color: #d1d5db !important;
    color: #9ca3af;
    cursor: not-allowed;
}

.btn-cancel {
    background: transparent;
    border: 1px solid var(--border-color);
    color: var(--espresso-dark);
    padding: 12px;
    border-radius: var(--radius-md);
    cursor: pointer;
    text-align: center;
    font-weight: 600;
    transition: var(--transition);
}

.btn-cancel:hover {
    background-color: var(--border-light);
}

[class^="badge-"] {
    padding: 6px 12px;
    border-radius: 50px;
    font-size: 0.8rem;
    font-weight: 700;
    display: inline-block;
    text-transform: uppercase;
}

.badge-pendiente {
    background-color: var(--warning-bg);
    color: var(--warning-text);
}

.badge-completado {
    background-color: var(--success-bg);
    color: var(--success-text);
}

.badge-cancelado {
    background-color: var(--danger-bg);
    color: var(--danger-text);
}

.fade-enter-active,
.fade-leave-active {
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.fade-enter-from,
.fade-leave-to {
    opacity: 0;
}

.fade-enter-from .card-form,
.fade-leave-to .card-form {
    transform: scale(0.95) translateY(-15px);
}
</style>