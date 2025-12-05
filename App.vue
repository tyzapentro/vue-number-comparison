<template>
  <div class="app">
    <CompareNumbers />
  </div>
</template>

<script>
import CompareNumbers from './components/CompareNumbers.vue'

export default {
  name: 'App',
  components: {
    CompareNumbers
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
  font-family: Arial, sans-serif;
  background: #f0f0f0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.app {
  width: 100%;
  max-width: 500px;
  padding: 20px;
}
</style>