<script setup>
import BurgerMeny from './components/BurgerMeny.vue'
import { ref } from 'vue'

const menuActive = ref(false)
</script>

<template>
  <BurgerMeny @toggle-menu="menuActive = !menuActive" :active="menuActive" />

  <RouterView />
</template>

<style scoped></style>
