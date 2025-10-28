<template>
  <div class="overlay" @click.self="cerrar">
    <div class="detalle-producto">
      <button class="btn-cerrar" @click="cerrar">×</button>
      
      <div class="detalle-contenido">
        <div class="detalle-imagen">
          <img :src="producto.imagen" :alt="producto.nombre">
        </div>
        
        <div class="detalle-info">
          <h2>{{ producto.nombre }}</h2>
          <p class="precio">${{ producto.precio }}</p>
          <p class="descripcion">{{ producto.descripcion }}</p>
          <p class="stock" :class="claseStock">
            {{ producto.stock > 0 ? `Stock disponible: ${producto.stock}` : 'Producto agotado' }}
          </p>
          
          <button 
            @click="agregarAlCarrito"
            :disabled="producto.stock === 0"
            class="btn-comprar"
          >
            {{ producto.stock > 0 ? 'Agregar al Carrito' : 'Sin Stock' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DetalleProducto',
  props: {
    producto: {
      type: Object,
      required: true
    }
  },
  computed: {
    claseStock() {
      return {
        'disponible': this.producto.stock > 0,
        'agotado': this.producto.stock === 0
      }
    }
  },
  methods: {
    cerrar() {
      this.$emit('cerrar')
    },
    agregarAlCarrito() {
      
      console.log(`Agregando ${this.producto.nombre} desde detalle`)
    }
  }
}
</script>

<style scoped>
.overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.detalle-producto {
  background-color: white;
  border-radius: 12px;
  padding: 30px;
  max-width: 600px;
  width: 90%;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
}

.btn-cerrar {
  position: absolute;
  top: 15px;
  right: 15px;
  background: none;
  border: none;
  font-size: 24px;
  cursor: pointer;
  color: #666;
}

.btn-cerrar:hover {
  color: #333;
}

.detalle-contenido {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  align-items: start;
}

.detalle-imagen img {
  width: 100%;
  border-radius: 8px;
}

.detalle-info h2 {
  margin-top: 0;
  color: #333;
}

.precio {
  font-size: 1.5em;
  font-weight: bold;
  color: #2c5aa0;
}

.descripcion {
  color: #666;
  line-height: 1.5;
}

.stock {
  padding: 8px 12px;
  border-radius: 4px;
  font-weight: bold;
}

.stock.disponible {
  background-color: #e8f5e8;
  color: #2e7d32;
}

.stock.agotado {
  background-color: #ffebee;
  color: #c62828;
}

.btn-comprar {
  background-color: #4CAF50;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1em;
  font-weight: bold;
  width: 100%;
  margin-top: 20px;
}

.btn-comprar:disabled {
  background-color: #cccccc;
  cursor: not-allowed;
}

.btn-comprar:hover:not(:disabled) {
  background-color: #45a049;
}

@media (max-width: 768px) {
  .detalle-contenido {
    grid-template-columns: 1fr;
  }
}
</style>