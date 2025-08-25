<script setup lang="ts">
import { ref } from 'vue';

const currentYear = new Date().getFullYear();
const email = ref('');
const isSubscribed = ref(false);

const handleSubscribe = (e: Event) => {
  e.preventDefault();
  if (email.value) {
    isSubscribed.value = true;
    email.value = '';
    
    // Reset subscription status after 5 seconds
    setTimeout(() => {
      isSubscribed.value = false;
    }, 5000);
  }
};
</script>

<template>
  <footer class="bg-gray-900 text-white pt-16 pb-8">
    <div class="container-custom">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-12">
        <div>
          <h4 class="text-xl font-bold mb-4">
            <span class="text-accent-500">D</span>reams<span class="text-primary-500">Pearls</span>
          </h4>
          <p class="text-gray-400 mb-6">
            Découvrez nos perles artisanales pour tous vos projets créatifs. Des matériaux de qualité pour la fabrication de beaux bijoux.
          </p>
          <div class="flex space-x-4">
            <a href="#" class="text-gray-400 hover:text-white transition">
              <span class="sr-only">Facebook</span>
              <svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                <path fill-rule="evenodd" d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z" clip-rule="evenodd"></path>
              </svg>
            </a>
            <a href="#" class="text-gray-400 hover:text-white transition">
              <span class="sr-only">Instagram</span>
              <svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                <path fill-rule="evenodd" d="M12.315 2c2.43 0 2.784.013 3.808.06 1.064.049 1.791.218 2.427.465a4.902 4.902 0 011.772 1.153 4.902 4.902 0 011.153 1.772c.247.636.416 1.363.465 2.427.048 1.067.06 1.407.06 4.123v.08c0 2.643-.012 2.987-.06 4.043-.049 1.064-.218 1.791-.465 2.427a4.902 4.902 0 01-1.153 1.772 4.902 4.902 0 01-1.772 1.153c-.636.247-1.363.416-2.427.465-1.067.048-1.407.06-4.123.06h-.08c-2.643 0-2.987-.012-4.043-.06-1.064-.049-1.791-.218-2.427-.465a4.902 4.902 0 01-1.772-1.153 4.902 4.902 0 01-1.153-1.772c-.247-.636-.416-1.363-.465-2.427-.047-1.024-.06-1.379-.06-3.808v-.63c0-2.43.013-2.784.06-3.808.049-1.064.218-1.791.465-2.427a4.902 4.902 0 011.153-1.772A4.902 4.902 0 015.45 2.525c.636-.247 1.363-.416 2.427-.465C8.901 2.013 9.256 2 11.685 2h.63zm-.081 1.802h-.468c-2.456 0-2.784.011-3.807.058-.975.045-1.504.207-1.857.344-.467.182-.8.398-1.15.748-.35.35-.566.683-.748 1.15-.137.353-.3.882-.344 1.857-.047 1.023-.058 1.351-.058 3.807v.468c0 2.456.011 2.784.058 3.807.045.975.207 1.504.344 1.857.182.466.399.8.748 1.15.35.35.683.566 1.15.748.353.137.882.3 1.857.344 1.054.048 1.37.058 4.041.058h.08c2.597 0 2.917-.01 3.96-.058.976-.045 1.505-.207 1.858-.344.466-.182.8-.398 1.15-.748.35-.35.566-.683.748-1.15.137-.353.3-.882.344-1.857.048-1.055.058-1.37.058-4.041v-.08c0-2.597-.01-2.917-.058-3.96-.045-.976-.207-1.505-.344-1.858a3.097 3.097 0 00-.748-1.15 3.098 3.098 0 00-1.15-.748c-.353-.137-.882-.3-1.857-.344-1.023-.047-1.351-.058-3.807-.058zM12 6.865a5.135 5.135 0 110 10.27 5.135 5.135 0 010-10.27zm0 1.802a3.333 3.333 0 100 6.666 3.333 3.333 0 000-6.666zm5.338-3.205a1.2 1.2 0 110 2.4 1.2 1.2 0 010-2.4z" clip-rule="evenodd"></path>
              </svg>
            </a>
            <a href="#" class="text-gray-400 hover:text-white transition">
              <span class="sr-only">Twitter</span>
              <svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                <path d="M8.29 20.251c7.547 0 11.675-6.253 11.675-11.675 0-.178 0-.355-.012-.53A8.348 8.348 0 0022 5.92a8.19 8.19 0 01-2.357.646 4.118 4.118 0 001.804-2.27 8.224 8.224 0 01-2.605.996 4.107 4.107 0 00-6.993 3.743 11.65 11.65 0 01-8.457-4.287 4.106 4.106 0 001.27 5.477A4.072 4.072 0 012.8 9.713v.052a4.105 4.105 0 003.292 4.022 4.095 4.095 0 01-1.853.07 4.108 4.108 0 003.834 2.85A8.233 8.233 0 012 18.407a11.616 11.616 0 006.29 1.84"></path>
              </svg>
            </a>
            <a href="#" class="text-gray-400 hover:text-white transition">
              <span class="sr-only">Pinterest</span>
              <svg class="h-6 w-6" fill="currentColor" viewBox="0 0 24 24" aria-hidden="true">
                <path d="M12 0a12 12 0 00-4.373 23.294c-.067-.591-.132-1.496.025-2.14.143-.591.917-3.763.917-3.763s-.234-.471-.234-1.168c0-1.096.633-1.913 1.422-1.913.67 0 .995.503.995 1.107 0 .676-.429 1.685-.652 2.62-.185.782.392 1.42 1.162 1.42 1.393 0 2.466-1.471 2.466-3.586 0-1.874-1.35-3.182-3.269-3.182-2.23 0-3.542 1.675-3.542 3.404 0 .675.259 1.398.583 1.793.064.077.074.144.055.222-.06.252-.195.795-.222.906-.034.145-.115.177-.267.107-1-.467-1.624-1.926-1.624-3.099 0-2.537 1.84-4.857 5.3-4.857 2.783 0 4.945 1.982 4.945 4.629 0 2.758-1.743 4.975-4.164 4.975-.811 0-1.573-.421-1.834-.92l-.498 1.902c-.18.695-.667 1.566-.995 2.097A12 12 0 0012 0z"></path>
              </svg>
            </a>
          </div>
        </div>
        
        <div>
          <h4 class="text-lg font-semibold mb-4">Liens rapides</h4>
          <ul class="space-y-2">
            <li><router-link to="/" class="text-gray-400 hover:text-white transition">Accueil</router-link></li>
            <li><router-link to="/products" class="text-gray-400 hover:text-white transition">Produit</router-link></li>
            <li><router-link to="/about" class="text-gray-400 hover:text-white transition">À propos</router-link></li>
            <li><router-link to="/panier" class="text-gray-400 hover:text-white transition">Panier</router-link></li>
            <li><router-link to="/contact" class="text-gray-400 hover:text-white transition">Contact</router-link></li>
          </ul>
        </div>
        
        <div>
          <h4 class="text-lg font-semibold mb-4">Service clientèle</h4>
          <ul class="space-y-2">
            <li><a href="#" class="text-gray-400 hover:text-white transition">Politique d'expédition</a></li>
            <li><a href="#" class="text-gray-400 hover:text-white transition">Politique de retour</a></li>
            <li><a href="#" class="text-gray-400 hover:text-white transition">FAQ</a></li>
            <li><a href="#" class="text-gray-400 hover:text-white transition">Politique de confidentialité</a></li>
          </ul>
        </div>
        
        <div>
          <h4 class="text-lg font-semibold mb-4">S'abonner</h4>
          <p class="text-gray-400 mb-4">
            Inscrivez-vous à notre lettre d'information pour recevoir des mises à jour et des offres exclusives.
          </p>
          <form @submit="handleSubscribe" class="space-y-2">
            <div v-if="!isSubscribed">
              <input 
                type="email" 
                v-model="email"
                required
                placeholder="Votre email"
                class="w-full px-4 py-2 text-gray-900 bg-white rounded-md focus:outline-none focus:ring-2 focus:ring-primary-500"
              />
              <button 
                type="submit"
                class="w-full mt-2 bg-primary-500 hover:bg-primary-600 text-white px-4 py-2 rounded-md transition"
              >
                S'abonner
              </button>
            </div>
            <div v-else class="text-accent-400 animate-pulse-slow">
             Merci de vous être abonner
            </div>
          </form>
        </div>
      </div>
      
      <div class="border-t border-gray-800 pt-8">
        <p class="text-center text-gray-500">
          &copy; {{ currentYear }} DreamsPearls. All rights reserved.
        </p>
      </div>
    </div>
  </footer>
</template>