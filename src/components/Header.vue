<script setup>
import { ref } from 'vue'
import { RouterLink } from 'vue-router'
import logo from '/Dreams_Pearls.png'

const isOpen = ref(false)

function toggleMenu() {
  isOpen.value = !isOpen.value
}

function closeMenu() {
  isOpen.value = false
}
</script>

<template>
  <header class="bg-white shadow-sm fixed top-0 w-full z-50">
    <nav class="container mx-auto px-4 py-3 flex items-center justify-between">
      
      <!-- Logo à gauche -->
      <RouterLink to="/" class="flex items-center space-x-2 text-blue-600 font-semibold">
        <img :src="logo" alt="Logo" class="logo" />
        <span class="text-lg">Dreams Pearls</span>
      </RouterLink>

      <!-- Menu centré -->
      <ul class="hidden md:flex space-x-6 text-sm text-gray-700 font-medium absolute left-1/2 transform -translate-x-1/2">
        <li><RouterLink to="/" class="hover:text-blue-600 transition">Accueil</RouterLink></li>
        <li><RouterLink to="/produits" class="hover:text-blue-600 transition">Produits</RouterLink></li>
        <li><RouterLink to="/about" class="hover:text-blue-600 transition">À propos</RouterLink></li>
        <li><RouterLink to="/contact" class="hover:text-blue-600 transition">Contact</RouterLink></li>
      </ul>

      <!-- Panier + Mobile menu -->
      <div class="flex items-center space-x-4">
        <!-- Panier -->
        <RouterLink to="/panier" class="text-gray-700 hover:text-blue-600 transition">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none"
               viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round"
                  d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13l-1.3 5.2a1 1 0 001 1.3h11.6a1 1 0 001-1.3L17 13M7 13L5.4 7M9 21a1 1 0 100-2 1 1 0 000 2zm6 0a1 1 0 100-2 1 1 0 000 2z"/>
          </svg>
        </RouterLink>

        <!-- Mobile menu toggle -->
        <button @click="toggleMenu" class="md:hidden focus:outline-none" aria-label="Toggle menu">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none"
               viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path v-if="!isOpen" stroke-linecap="round" stroke-linejoin="round"
                  d="M4 6h16M4 12h16M4 18h16" />
            <path v-else stroke-linecap="round" stroke-linejoin="round"
                  d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </nav>

    <!-- Menu mobile -->
    <transition name="fade">
      <div v-if="isOpen" class="md:hidden bg-white shadow-md px-4 py-4">
        <ul class="space-y-4 text-gray-700 font-medium">
          <li><RouterLink @click.native="closeMenu" to="/" class="block hover:text-blue-600">Accueil</RouterLink></li>
          <li><RouterLink @click.native="closeMenu" to="/produits" class="block hover:text-blue-600">Produits</RouterLink></li>
          <li><RouterLink @click.native="closeMenu" to="/about" class="block hover:text-blue-600">À propos</RouterLink></li>
          <li><RouterLink @click.native="closeMenu" to="/contact" class="block hover:text-blue-600">Contact</RouterLink></li>
          <li><RouterLink @click.native="closeMenu" to="/panier" class="block hover:text-blue-600">Panier</RouterLink></li>
        </ul>
      </div>
    </transition>
  </header>
</template>

<style scoped>
.logo {
  height: 3.5rem;
  width: auto;
  border-radius: 50%;
  filter: hue-rotate(180deg); /* logo en bleu */
  transition: transform 0.3s ease;
}

.logo:hover {
  transform: scale(1.05);
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>
