<template>
  <div id="app">
    <GraphView />
  </div>
</template>

<script>
import GraphView from './components/GraphView.vue'

export default {
  name: 'App',
  components: { GraphView }
}
</script>

<style>
#app { height: 100vh; margin: 0; }
</style>
