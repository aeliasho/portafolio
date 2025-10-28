<template>
  <div class="catalogo">
    <header class="header">
      <h1>🛍️ Catálogo de Productos</h1>
      <p>Descubre nuestros productos increíbles</p>
    </header>
    

    <CarritoCompra 
      :carrito="carrito"
      @eliminar-producto="eliminarDelCarrito"
      @vaciar-carrito="vaciarCarrito"
    />
    
  
    <DetalleProducto 
      v-if="productoSeleccionado"
      :producto="productoSeleccionado"
      @cerrar="productoSeleccionado = null"
      @agregar-carrito="agregarAlCarrito"
    />
    
   
    <div class="grid-productos">
      <TarjetaProducto
        v-for="producto in productos"
        :key="producto.id"
        :id="producto.id"
        :nombre="producto.nombre"
        :precio="producto.precio"
        :imagen="producto.imagen"
        :stock="producto.stock"
        :descripcion="producto.descripcion"
        @agregar-carrito="agregarAlCarrito"
        @ver-detalle="seleccionarProducto"
      >
        
        <template v-slot:extra>
          <span v-if="producto.oferta" class="etiqueta etiqueta-oferta">🔥 OFERTA ESPECIAL</span>
          <span v-else-if="producto.stock < 5" class="etiqueta etiqueta-stock-bajo">⚠️ Últimas unidades</span>
          <span v-if="producto.nuevo" class="etiqueta etiqueta-nuevo">🆕 NUEVO</span>
        </template>
      </TarjetaProducto>
    </div>
  </div>
</template>

<script>
import TarjetaProducto from './TarjetaProducto.vue'
import DetalleProducto from './DetalleProducto.vue'
import CarritoCompra from './CarritoCompra.vue'

export default {
  name: 'CatalogoProductos',
  components: {
    TarjetaProducto,
    DetalleProducto,
    CarritoCompra
  },
  data() {
    return {
      productos: [
        {
          id: 1,
          nombre: 'Laptop Gaming Pro',
          precio: 1299,
          imagen: 'https://images.unsplash.com/photo-1603302576837-37561b2e2302?w=400&h=300&fit=crop',
          stock: 5,
          descripcion: 'Laptop potente para gaming con RTX 4060',
          oferta: true,
          nuevo: false
        },
        {
          id: 2,
          nombre: 'iPhone 15 Pro',
          precio: 999,
          imagen: 'https://images.unsplash.com/photo-1592750475338-74b7b21085ab?w=400&h=300&fit=crop',
          stock: 15,
          descripcion: 'Teléfono inteligente de última generación',
          oferta: false,
          nuevo: true
        },
        {
          id: 3,
          nombre: 'iPad Air',
          precio: 599,
          imagen: 'https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?w=400&h=300&fit=crop',
          stock: 0,
          descripcion: 'Tablet para trabajo y entretenimiento',
          oferta: true,
          nuevo: false
        },
        {
          id: 4,
          nombre: 'AirPods Pro',
          precio: 249,
          imagen: 'https://images.unsplash.com/photo-1606220945770-b5b6c2c55bf1?w=400&h=300&fit=crop',
          stock: 3,
          descripcion: 'Auriculares con cancelación activa de ruido',
          oferta: false,
          nuevo: true
        },
        {
          id: 5,
          nombre: 'Smart Watch',
          precio: 349,
          imagen: 'https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400&h=300&fit=crop',
          stock: 8,
          descripcion: 'Reloj inteligente con monitor de salud',
          oferta: true,
          nuevo: false
        },
        {
          id: 6,
          nombre: 'Cámara DSLR',
          precio: 899,
          imagen: 'https://images.unsplash.com/photo-1502920917128-1aa500764cbd?w=400&h=300&fit=crop',
          stock: 12,
          descripcion: 'Cámara profesional para fotografía',
          oferta: false,
          nuevo: true
        }
      ],
      carrito: [],
      productoSeleccionado: null
    }
  },
  methods: {
    agregarAlCarrito(idProducto) {
      const producto = this.productos.find(p => p.id === idProducto)
      if (producto && producto.stock > 0) {
        this.carrito.push({...producto})
        console.log(`✅ Producto agregado: ${producto.nombre}`)
        
        
        this.mostrarNotificacion(`${producto.nombre} agregado al carrito`)
      }
    },
    
    eliminarDelCarrito(index) {
      this.carrito.splice(index, 1)
    },
    
    vaciarCarrito() {
      this.carrito = []
      this.mostrarNotificacion('Carrito vaciado')
    },
    
    seleccionarProducto(idProducto) {
      this.productoSeleccionado = this.productos.find(p => p.id === idProducto)
    },
    
    mostrarNotificacion(mensaje) {
      
      console.log(`📢 ${mensaje}`)
    }
  }
}
</script>

<style scoped>
.catalogo {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  min-height: 100vh;
}

.header {
  text-align: center;
  margin-bottom: 40px;
  padding: 40px 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 12px;
  margin-top: 20px;
}

.header h1 {
  margin: 0 0 10px 0;
  font-size: 2.5em;
}

.header p {
  margin: 0;
  opacity: 0.9;
  font-size: 1.1em;
}

.grid-productos {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 25px;
  margin: 40px 0;
}

.etiqueta {
  display: inline-block;
  padding: 6px 12px;
  border-radius: 20px;
  font-size: 0.8em;
  font-weight: bold;
  margin: 2px;
}

.etiqueta-oferta {
  background: linear-gradient(135deg, #ff6b6b, #ee5a24);
  color: white;
}

.etiqueta-stock-bajo {
  background: linear-gradient(135deg, #ff9ff3, #f368e0);
  color: white;
}

.etiqueta-nuevo {
  background: linear-gradient(135deg, #48dbfb, #0abde3);
  color: white;
}


@media (max-width: 768px) {
  .header h1 {
    font-size: 2em;
  }
  
  .grid-productos {
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 20px;
  }
}
</style>