<script setup>
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import { RouterLink, RouterView } from 'vue-router'

</script>

<template>
  <Header/>
  <main class="mt-20">
    <RouterView />
  </main>
  <Footer/>
</template>

<style scoped>

</style>
