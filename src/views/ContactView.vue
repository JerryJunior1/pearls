<template>
  <section id="contact">
    <div class="mx-auto max-w-7xl px-4 py-16 sm:px-6 lg:px-8 lg:py-20">
      <div class="mb-6 text-center">
        
        <h2 class="font-heading mb-4 text-4xl font-bold tracking-tight text-black sm:text-5xl">
          Entrer en contact
        </h2>
        <p class="mx-auto max-w-2xl text-lg text-black">
          N'hésitez pas à nous envoyer un message. Nous vous répondrons dans les plus brefs délais.
        </p>
      </div>

      <div class="grid grid-cols-1 gap-10 md:grid-cols-2">
       
        <div class="space-y-6">
          <p class="text-lg text-black">
            Pour toute question ou demande de renseignements, veuillez utiliser les informations ci-dessous ou nous envoyer un message directement via le formulaire.
          </p>

          <ul class="space-y-6">
            <li class="flex items-start">
              <div class="flex h-10 w-10 items-center justify-center rounded-full bg-blue-800 text-white">
                📍
              </div>
              <div class="ml-4">
                <h3 class="text-lg font-medium text-black">Adresse</h3>
                <p class="text-black">123 Rue Exemplar, Paris, France</p>
              </div>
            </li>
            <li class="flex items-start">
              <div class="flex h-10 w-10 items-center justify-center rounded-full bg-blue-800 text-white">
                📞
              </div>
              <div class="ml-4">
                <h3 class="text-lg font-medium text-black">Téléphone</h3>
                <p class="text-black"> 6 12 34 56 78</p>
              </div>
            </li>
            <li class="flex items-start">
              <div class="flex h-10 w-10 items-center justify-center rounded-full bg-blue-800 text-white">
                📧
              </div>
              <div class="ml-4">
                <h3 class="text-lg font-medium text-black">Email</h3>
                <p class="text-black">contact@exemple.com</p>
              </div>
            </li>
            <li class="flex items-start">
              <div class="flex h-10 w-10 items-center justify-center rounded-full bg-blue-800 text-white">
                🕒
              </div>
              <div class="ml-4">
                <h3 class="text-lg font-medium text-black">Horaires</h3>
                <p class="text-black">Lun - Ven : 9h00 - 17h00</p>
              </div>
            </li>
          </ul>
        </div>

        <div class="rounded-lg bg-white p-8 shadow-lg">
          <h2 class="mb-6 text-2xl font-semibold text-black">Prêt à nous écrire ?</h2>
          <form @submit.prevent="sendMessage">
            <div class="mb-4">
              <label for="name" class="block text-sm font-medium text-black">Nom</label>
              <input
                type="text"
                id="name"
                v-model="form.name"
                placeholder="Votre nom"
                class="mt-1 w-full rounded-md border border-gray-300 p-2 shadow-sm focus:border-blue-500 focus:ring-blue-500"
              />
            </div>

            <div class="mb-4">
              <label for="email" class="block text-sm font-medium text-black">Email</label>
              <input
                type="email"
                id="email"
                v-model="form.email"
                placeholder="Votre adresse email"
                class="mt-1 w-full rounded-md border border-gray-300 p-2 shadow-sm focus:border-blue-500 focus:ring-blue-500"
              />
            </div>

            <div class="mb-4">
              <label for="message" class="block text-sm font-medium text-black">Message</label>
              <textarea
                id="message"
                v-model="form.message"
                rows="5"
                placeholder="Écrivez votre message..."
                class="mt-1 w-full rounded-md border border-gray-300 p-2 shadow-sm focus:border-blue-500 focus:ring-blue-500"
              ></textarea>
            </div>

            <button
              type="submit"
              class="w-full rounded-md bg-blue-800 px-4 py-2 text-white hover:bg-blue-900 transition-colors duration-300"
            >
              Envoyer le message
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  message: ''
})

function sendMessage() {
  if (form.value.name && form.value.email && form.value.message) {
    alert(`Merci ${form.value.name}, votre message a bien été envoyé.`)
    form.value = { name: '', email: '', message: '' }
  } else {
    alert('Veuillez remplir tous les champs.')
  }
}
</script>
