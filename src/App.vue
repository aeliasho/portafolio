<template>
  <div id="app">
    <CatalogoProductos />
  </div>
</template>

<script>
import CatalogoProductos from './components/CatalogoProductos.vue'

export default {
  name: 'App',
  components: {
    CatalogoProductos
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Arial', sans-serif;
  background-color: #f5f5f5;
}

#app {
  min-height: 100vh;
}
</style>