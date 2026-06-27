<script setup>
import { ref } from 'vue'
import ProductosView from './views/ProductosView.vue'
import ClientesView from './views/ClientesView.vue'
import PedidosView from './views/PedidosView.vue'

const seccionActiva = ref('productos')
</script>

<template>
  <div class="app-layout">
    <header class="navbar-cafe">
      <div class="logo-section">
        <div class="logo-icon">
          <i class="fa-solid fa-mug-hot"></i>
        </div>
        <span>Café del Sur <small>Admin</small></span>
      </div>
      <nav class="menu-tabs">
        <button @click="seccionActiva = 'productos'" :class="{ 'tab-active': seccionActiva === 'productos' }">
          <i class="fa-solid fa-box"></i> Inventario
        </button>
        <button @click="seccionActiva = 'clientes'" :class="{ 'tab-active': seccionActiva === 'clientes' }">
          <i class="fa-solid fa-users"></i> Clientes
        </button>
        <button @click="seccionActiva = 'pedidos'" :class="{ 'tab-active': seccionActiva === 'pedidos' }">
          <i class="fa-solid fa-receipt"></i> Pedidos
        </button>
      </nav>
    </header>

    <div class="view-container">
      <KeepAlive>
        <component
          :is="seccionActiva === 'productos' ? ProductosView : seccionActiva === 'clientes' ? ClientesView : PedidosView" />
      </KeepAlive>
    </div>
  </div>
</template>

<style scoped>
.navbar-cafe {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: var(--espresso-dark);
  padding: 0 40px;
  height: 72px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  position: sticky;
  top: 0;
  z-index: 100;
}

.logo-section {
  display: flex;
  align-items: center;
  gap: 12px;
  color: #fff;
  font-size: 1.25rem;
  font-weight: 700;
  letter-spacing: -0.3px;
}

.logo-section small {
  font-weight: 400;
  color: var(--caramel);
  font-size: 0.85rem;
  background: rgba(198, 134, 66, 0.15);
  padding: 2px 8px;
  border-radius: 6px;
  margin-left: 4px;
}

.logo-icon {
  background: linear-gradient(135s, var(--caramel), var(--latte));
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 10px;
  color: white;
}

.menu-tabs {
  display: flex;
  height: 100%;
  gap: 8px;
}

.menu-tabs button {
  background: transparent;
  border: none;
  color: #a39589;
  padding: 0 20px;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.95rem;
  display: flex;
  align-items: center;
  gap: 10px;
  height: 100%;
  border-bottom: 3px solid transparent;
  transition: var(--transition);
}

.menu-tabs button:hover {
  color: #fff;
  background-color: rgba(255, 255, 255, 0.03);
}

.menu-tabs button.tab-active {
  color: #fff;
  border-bottom-color: var(--caramel);
  background: linear-gradient(to top, rgba(198, 134, 66, 0.08), transparent);
}

.view-container {
  padding: 20px 0;
  animation: fadeIn 0.3s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(4px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>