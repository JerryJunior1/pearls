<template>
  <div class="font-playfair">
    
    <div class="relative w-full h-200 overflow-hidden">
      <div v-for="(slide, index) in slides" :key="index" class="absolute inset-0 transition-opacity duration-500"
        :class="{ 'opacity-100': currentSlide === index, 'opacity-0': currentSlide !== index }">
        <img :src="slide.image" :alt="slide.alt" class="w-full h-full object-cover" />
        
        <div class="absolute inset-0 flex items-center justify-center bg-black/30 px-4">
          
          <h2
            class="text-3xl font-bold text-center max-w-4xl break-words text-transparent bg-clip-text bg-gradient-to-r from-yellow-300 via-pink-400 to-purple-500 drop-shadow-[0_1px_2px_rgba(0,0,0,0.8)] animate-fade-in-up">
            {{ slide.caption }}
          </h2>

        </div>
      </div>

      
      <button @click="prevSlide"
        class="absolute left-4 top-1/2 transform -translate-y-1/2 bg-blue-600 text-white p-2 rounded-full hover:bg-blue-700">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
        </svg>
      </button>
      <button @click="nextSlide"
        class="absolute right-4 top-1/2 transform -translate-y-1/2 bg-blue-600 text-white p-2 rounded-full hover:bg-blue-700">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
        </svg>
      </button>
    </div>

    
    <section class="py-12 bg-gray-100">
      <div class="max-w-6xl mx-auto px-4">
        <h2 class="text-2xl font-bold mb-6 text-center">Nos meilleures ventes</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
          <ProductCard v-for="product in topProducts" :key="product.id" :product="product" />
        </div>
        <div class="text-center mt-8">
          <router-link to="/products" class="bg-black text-white px-6 py-2 rounded hover:bg-gray-800">Voir tous les
            produits</router-link>
        </div>
      </div>
    </section>

    
    <section class="py-12">
      <div class="max-w-6xl mx-auto px-4">
        <h2 class="text-2xl font-bold mb-6 text-center">Catégories</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6 text-center">
          <div class="bg-white p-6 rounded shadow hover:shadow-md cursor-pointer" v-for="cat in categories" :key="cat">
            {{ cat }}</div>
        </div>
      </div>
    </section>

  
    <section class="py-12 bg-gray-100">
      <div class="max-w-4xl mx-auto px-4 text-center">
        <h2 class="text-2xl font-bold mb-4">À propos de notre boutique</h2>
        <p>Passionnés par l'art et la culture, nous vous proposons des perles uniques confectionnées à la main.</p>
        <router-link to="/about" class="mt-6 inline-block bg-black text-white px-6 py-2 rounded hover:bg-gray-800">En
          savoir plus</router-link>
      </div>
    </section>

    <section class="py-12">
      <div class="max-w-6xl mx-auto px-4">
        <h2 class="text-2xl font-bold mb-6 text-center">Ils parlent de nous</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
          <div v-for="avis in avisClients" :key="avis.id" class="bg-white p-4 shadow rounded">
            <p>"{{ avis.message }}"</p>
            <p class="text-sm mt-2 text-gray-600">- {{ avis.nom }}</p>
          </div>
        </div>
      </div>
    </section>

   
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const slides = ref([
  {
    image: '/brillant.webp',
    alt: 'Perles Scintillantes',
    caption: 'Découvrez la magie de nos perles d’exception, conçues pour captiver les regards avec leur brillance et leur style intemporel.'
  },
  { image: '/bg.png', alt: 'Perles Naturelles', caption: 'Perles naturelles pour vos créations' },
  { image: '/couleurpeau.jpg', alt: 'Perles Colorées', caption: 'Ajoutez de la couleur à vos bijoux' },
  { image: '/quelle.jpg', alt: 'Perles Colorées', caption: 'Ajoutez de la couleur à vos bijoux' },
])

const currentSlide = ref(0)

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % slides.value.length
}

const prevSlide = () => {
  currentSlide.value = (currentSlide.value - 1 + slides.value.length) % slides.value.length
}

onMounted(() => {
  setInterval(() => {
    nextSlide()
  }, 5000)
})

const topProducts = ref([
  { id: 1, name: 'Bracelet perlé', price: 5000, image: 'braperles.webp' },
  { id: 2, name: 'Collier ethnique', price: 8000, image: 'collier.jpg' },
  { id: 3, name: 'Boucles perle', price: 3000, image: 'colierperlesss.webp' },
  { id: 4, name: 'Porte-clé artisanal', price: 2500, image: 'accesoirperl.jpg' },
])

const categories = ref(['Bracelets', 'Colliers', 'Accessoires'])

const avisClients = ref([
  { id: 1, nom: 'Aïcha', message: 'Magnifique qualité, je recommande !' },
  { id: 2, nom: 'Fatima', message: 'Livraison rapide et bijoux superbes !' },
  { id: 3, nom: 'Laura', message: 'Service client réactif, très contente.' },
])

const email = ref('')
function subscribe() {
  if (email.value.trim()) {
    alert(`Merci pour votre abonnement, ${email.value} !`)
    email.value = ''
  } else {
    alert('Veuillez entrer une adresse e-mail valide.')
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&display=swap');

.font-playfair {
  font-family: 'Playfair Display', serif;
}

@keyframes fade-in-up {
  0% {
    opacity: 0;
    transform: translateY(20px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in-up {
  animation: fade-in-up 1s ease-out both;
}

</style>
