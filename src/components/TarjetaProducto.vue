<template>
  <div 
    class="tarjeta-producto" 
    :class="{ 'sin-stock': !stockDisponible, 'con-oferta': tieneOferta }"
    @click="verDetalle"
  >
    <div class="imagen-container">
      <img :src="imagen" :alt="nombre" class="imagen-producto" @error="imagenPorDefecto">
      <div class="overlay-imagen">
        <span class="ver-detalle">👁️ Ver detalles</span>
      </div>
    </div>
    
    <div class="info-producto">
      <h3 class="nombre">{{ nombre }}</h3>
      <p class="descripcion">{{ descripcion }}</p>
      
      <div class="precio-container">
        <p class="precio">${{ precio }}</p>
        <p v-if="tieneOferta" class="precio-original">${{ precio * 1.2 }}</p>
      </div>
      
      <p class="stock" :class="claseStock">
        {{ stockDisponible ? `📦 Stock: ${stock}` : '😔 SIN STOCK' }}
      </p>
      
      
      <div class="slot-content">
        <slot name="extra"></slot>
      </div>
      
      <button 
        @click.stop="agregarAlCarrito"
        :disabled="!stockDisponible"
        class="btn-agregar"
        :class="{ 'btn-deshabilitado': !stockDisponible }"
      >
        {{ stockDisponible ? '🛒 Agregar al Carrito' : 'Sin Stock' }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TarjetaProducto',
  props: {
    id: {
      type: Number,
      required: true
    },
    nombre: {
      type: String,
      required: true
    },
    precio: {
      type: Number,
      required: true
    },
    imagen: {
      type: String,
      required: true,
      default: 'https://images.unsplash.com/photo-1560472354-b33ff0c44a43?w=400&h=300&fit=crop'
    },
    stock: {
      type: Number,
      required: true
    },
    descripcion: {
      type: String,
      required: true
    }
  },
  computed: {
    stockDisponible() {
      return this.stock > 0
    },
    tieneOferta() {
      return this.precio < 1000 
    },
    claseStock() {
      return {
        'stock-disponible': this.stockDisponible,
        'stock-agotado': !this.stockDisponible,
        'stock-bajo': this.stock > 0 && this.stock < 5
      }
    }
  },
  
  created() {
    console.log(`✅ Componente TarjetaProducto CREADO - Producto: ${this.nombre}`)
  },
  mounted() {
    console.log(`📦 Componente TarjetaProducto MONTADO en el DOM - Producto: ${this.nombre}`)
  },
  beforeUnmount() {
    console.log(`🗑️ Componente TarjetaProducto a punto de DESMONTARSE - Producto: ${this.nombre}`)
  },
  methods: {
    agregarAlCarrito() {
      if (this.stockDisponible) {
        this.$emit('agregar-carrito', this.id)
      }
    },
    verDetalle() {
      this.$emit('ver-detalle', this.id)
    },
    imagenPorDefecto(event) {
      
      event.target.src = 'https://images.unsplash.com/photo-1560472354-b33ff0c44a43?w=400&h=300&fit=crop'
    }
  }
}
</script>

<style scoped>

.imagen-container {
  position: relative;
  overflow: hidden;
  border-radius: 8px;
}

.overlay-imagen {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.tarjeta-producto:hover .overlay-imagen {
  opacity: 1;
}

.ver-detalle {
  color: white;
  font-weight: bold;
}

.precio-container {
  display: flex;
  align-items: center;
  gap: 10px;
}

.precio-original {
  text-decoration: line-through;
  color: #999;
  font-size: 0.9em;
}
</style>