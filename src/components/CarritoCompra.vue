<template>
  <div class="carrito-container">
    
    <div class="carrito-icono" @click="toggleCarrito">
      <span class="icon">🛒</span>
      <span v-if="totalItems > 0" class="carrito-badge">{{ totalItems }}</span>
    </div>

    
    <div v-if="mostrarCarrito" class="carrito-panel">
      <div class="carrito-header">
        <h3>🛒 Tu Carrito</h3>
        <button @click="toggleCarrito" class="btn-cerrar">×</button>
      </div>

      <div class="carrito-body">
       
        <div v-if="carrito.length === 0" class="carrito-vacio">
          <p>😔 Tu carrito está vacío</p>
          <p class="texto-pequeno">Agrega algunos productos increíbles</p>
        </div>

        
        <div v-else class="lista-productos">
          <div 
            v-for="(producto, index) in carrito" 
            :key="producto.id + '-' + index"
            class="item-carrito"
          >
            <img :src="producto.imagen" :alt="producto.nombre" class="item-imagen">
            <div class="item-info">
              <h4>{{ producto.nombre }}</h4>
              <p class="item-precio">${{ producto.precio }}</p>
            </div>
            <button @click="eliminarProducto(index)" class="btn-eliminar">🗑️</button>
          </div>
        </div>
      </div>

     
      <div v-if="carrito.length > 0" class="carrito-footer">
        <div class="total">
          <span>Total:</span>
          <span class="total-precio">${{ totalCarrito }}</span>
        </div>
        <button class="btn-comprar" @click="realizarCompra">
          🚀 Finalizar Compra
        </button>
        <button class="btn-vaciar" @click="vaciarCarrito">
          🗑️ Vaciar Carrito
        </button>
      </div>
    </div>

    
    <div 
      v-if="mostrarCarrito" 
      class="overlay" 
      @click="toggleCarrito"
    ></div>
  </div>
</template>

<script>
export default {
  name: 'CarritoCompra',
  props: {
    carrito: {
      type: Array,
      required: true
    }
  },
  data() {
    return {
      mostrarCarrito: false
    }
  },
  computed: {
    totalItems() {
      return this.carrito.length
    },
    totalCarrito() {
      return this.carrito.reduce((total, producto) => total + producto.precio, 0)
    }
  },
  methods: {
    toggleCarrito() {
      this.mostrarCarrito = !this.mostrarCarrito
    },
    eliminarProducto(index) {
      this.$emit('eliminar-producto', index)
    },
    vaciarCarrito() {
      this.$emit('vaciar-carrito')
    },
    realizarCompra() {
      if (this.carrito.length > 0) {
        alert(`🎉 ¡Compra realizada! Total: $${this.totalCarrito}\nGracias por tu compra.`)
        this.$emit('vaciar-carrito')
        this.mostrarCarrito = false
      }
    }
  }
}
</script>

<style scoped>
.carrito-container {
  position: relative;
  display: inline-block;
}

.carrito-icono {
  position: fixed;
  top: 20px;
  right: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 15px;
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
  transition: all 0.3s ease;
  z-index: 1000;
}

.carrito-icono:hover {
  transform: scale(1.1);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
}

.carrito-icono .icon {
  font-size: 24px;
  display: block;
}

.carrito-badge {
  position: absolute;
  top: -5px;
  right: -5px;
  background: #ff4444;
  color: white;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  font-size: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.1); }
  100% { transform: scale(1); }
}

.carrito-panel {
  position: fixed;
  top: 0;
  right: 0;
  width: 400px;
  height: 100vh;
  background: white;
  box-shadow: -2px 0 15px rgba(0, 0, 0, 0.1);
  z-index: 1001;
  display: flex;
  flex-direction: column;
  animation: slideIn 0.3s ease;
}

@keyframes slideIn {
  from { transform: translateX(100%); }
  to { transform: translateX(0); }
}

.carrito-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.carrito-header h3 {
  margin: 0;
  font-size: 1.3em;
}

.btn-cerrar {
  background: none;
  border: none;
  color: white;
  font-size: 24px;
  cursor: pointer;
  padding: 0;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-cerrar:hover {
  background: rgba(255, 255, 255, 0.2);
}

.carrito-body {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
}

.carrito-vacio {
  text-align: center;
  padding: 40px 20px;
  color: #666;
}

.carrito-vacio p {
  margin: 10px 0;
}

.texto-pequeno {
  font-size: 0.9em;
  color: #999;
}

.lista-productos {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.item-carrito {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  background: #f8f9fa;
  border-radius: 8px;
  transition: background 0.3s ease;
}

.item-carrito:hover {
  background: #e9ecef;
}

.item-imagen {
  width: 50px;
  height: 50px;
  object-fit: cover;
  border-radius: 6px;
}

.item-info {
  flex: 1;
}

.item-info h4 {
  margin: 0 0 5px 0;
  font-size: 0.9em;
  color: #333;
}

.item-precio {
  margin: 0;
  font-weight: bold;
  color: #667eea;
  font-size: 0.9em;
}

.btn-eliminar {
  background: none;
  border: none;
  cursor: pointer;
  padding: 5px;
  border-radius: 4px;
  transition: background 0.3s ease;
}

.btn-eliminar:hover {
  background: #ffebee;
}

.carrito-footer {
  padding: 20px;
  border-top: 1px solid #eee;
  background: #f8f9fa;
}

.total {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
  font-size: 1.1em;
  font-weight: bold;
}

.total-precio {
  color: #667eea;
  font-size: 1.3em;
}

.btn-comprar {
  width: 100%;
  padding: 12px;
  background: linear-gradient(135deg, #4CAF50 0%, #45a049 100%);
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1em;
  font-weight: bold;
  cursor: pointer;
  margin-bottom: 10px;
  transition: all 0.3s ease;
}

.btn-comprar:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(76, 175, 80, 0.3);
}

.btn-vaciar {
  width: 100%;
  padding: 10px;
  background: #ff4444;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-vaciar:hover {
  background: #cc0000;
  transform: translateY(-1px);
}

.overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  z-index: 1000;
}

/* Responsive */
@media (max-width: 480px) {
  .carrito-panel {
    width: 100vw;
  }
}
</style>