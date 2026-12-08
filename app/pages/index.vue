<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

const title = computed(() => b.value?.title || 'Dental Clinic')
const category = computed(() => b.value?.category || 'Dental Clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const phone = computed(() => b.value?.phone || '')

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care services at ${title.value} in ${city.value}. Providing quality dental health solutions for our patients.`,
  ogTitle: `${title.value} | ${category.value} in ${city.value}`,
  ogDescription: `Professional dental care services at ${title.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Professional dental care services at ${title.value}.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const navOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitContact = () => {
  if (contactForm.value.website) return // Honeypot
  
  const { name, email, phone, message } = contactForm.value
  if (!name || !email || !message) return

  const mailto = `mailto:${encodeURIComponent(b.value?.emails?.[0] || 'info@example.com')}?subject=${encodeURIComponent('Enquiry from ' + name + ' via the website')}&body=${encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)}`
  
  window.location.href = mailto
  formStatus.value = 'success'
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900 font-sans" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #0f766e;">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold text-(--brand-ink)">{{ title }}</div>
        
        <nav class="hidden md:flex items-center gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand-ink)">About</a>
          <a href="#hours" class="hover:text-(--brand-ink)">Hours</a>
          <a href="#contact" class="hover:text-(--brand-ink)">Contact</a>
          <UButton :to="`tel:${phone}`" color="teal" variant="solid">Call Now</UButton>
        </nav>

        <button @click="navOpen = !navOpen" class="md:hidden p-2" aria-label="Menu" :aria-expanded="navOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>

      <div v-if="navOpen" class="md:hidden border-t p-4 flex flex-col gap-2">
        <a href="#about" @click="navOpen = false" class="p-2">About</a>
        <a href="#hours" @click="navOpen = false" class="p-2">Hours</a>
        <a href="#contact" @click="navOpen = false" class="p-2">Contact</a>
      </div>
    </header>

    <main id="main">
      <section class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 text-center">
          <h1 class="text-4xl sm:text-6xl font-extrabold mb-6 text-gray-900">{{ title }}</h1>
          <p class="text-xl text-gray-600 mb-8 max-w-2xl mx-auto">Providing professional dental care and health solutions in {{ city }}.</p>
          <div class="flex flex-wrap gap-4 justify-center">
            <UButton :to="`tel:${phone}`" size="xl" variant="solid" color="teal">Call for Appointment</UButton>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 max-w-3xl mx-auto px-4 text-center">
        <h2 class="text-3xl font-bold mb-6">Quality Dental Care</h2>
        <p class="text-lg text-gray-600 leading-relaxed">
          {{ title }} is a dedicated dental clinic serving the {{ city }} community. We focus on providing professional dental health services in a comfortable environment. Whether you are looking for routine check-ups or specific dental treatments, our team is here to help you maintain a healthy smile.
        </p>
      </section>

      <section id="hours" class="py-20 bg-gray-50">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-10 text-center">Opening Hours</h2>
          <div class="grid gap-2 text-lg">
            <div v-for="(times, day) in b?.open_hours" :key="day" class="flex justify-between py-2 border-b">
              <span class="font-medium">{{ day }}</span>
              <span>{{ times.join(', ') }}</span>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 max-w-5xl mx-auto px-4">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get In Touch</h2>
            <p class="mb-8">Have questions? Contact us to schedule your visit or enquire about our services.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand-ink)" />
                <span>{{ phone }}</span>
              </div>
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand-ink)" />
                <span>{{ b?.address }}</span>
              </div>
            </div>
          </div>

          <form @submit.prevent="submitContact" class="bg-white p-6 border rounded-xl shadow-sm">
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="contactForm.name" required class="w-full p-2 border rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="contactForm.email" type="email" required class="w-full p-2 border rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contactForm.message" required class="w-full p-2 border rounded-md" rows="4"></textarea>
            </div>
            <input v-model="contactForm.website" type="text" tabindex="-1" aria-hidden="true" class="hidden" />
            <UButton type="submit" block color="teal">Submit Enquiry</UButton>
            <p class="text-xs text-gray-400 mt-4">This form opens your email app with your message ready to send.</p>
            <p v-if="formStatus === 'success'" class="mt-4 text-green-600 text-sm">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 border-t bg-gray-900 text-gray-400 text-sm text-center">
      <p>&copy; {{ currentYear }} {{ title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)] z-40">
      <UButton :to="`tel:${phone}`" block color="teal" variant="solid">Call Clinic</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
