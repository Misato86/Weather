<script setup>
import { ref } from 'vue'

const tid = ref(new Date().toLocaleString())
</script>

<template>
  <main>
    <p>
      När sidan laddas var klockan... <br />
      {{ tid }}
    </p>
  </main>
</template>
