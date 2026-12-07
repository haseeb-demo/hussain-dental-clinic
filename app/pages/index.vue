<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
const clean = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const safeArray = (val: unknown) => (Array.isArray(val) ? val : [])

const businessName = computed(() => clean(b.value?.title) || 'Dental Clinic')
const businessCategory = computed(() => clean(b.value?.category) || 'Dental Clinic')
const businessAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return clean(b.value?.address)
  return [addr.street, addr.borough, addr.city].filter(Boolean).join(', ')
})

// Metadata & SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${businessName.value} | ${businessCategory.value} in Karachi`
})

useSeoMeta({
  title: `${businessName.value} | ${businessCategory.value} in Karachi`,
  description: `Professional dental services in Korangi, Karachi. Visit ${businessName.value} for quality care.`,
  ogTitle: `${businessName.value} | ${businessCategory.value}`,
  ogDescription: `Professional dental services in Korangi, Karachi.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value}`,
  twitterDescription: `Professional dental services in Korangi, Karachi.`
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// UI State
const mobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'success'>('idle')

const submitForm = () => {
  if (contactForm.value.website) return // Honeypot
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name}`)
  const body = encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${contactForm.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900 font-sans" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 p-4 bg-white border rounded">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <span class="font-bold text-xl text-gray-950">{{ businessName }}</span>
        
        <nav class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </nav>

        <a href="#contact" class="hidden md:block bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-lg text-sm transition-colors">Book Appointment</a>
        
        <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden p-2" aria-label="Menu" aria-expanded="mobileMenuOpen">
          <i-lucide-menu class="size-6" />
        </button>
      </div>
    </header>

    <main id="main">
      <section class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 text-center space-y-6">
          <h1 class="text-4xl md:text-6xl font-extrabold text-gray-950 text-balance">{{ businessName }}</h1>
          <p class="text-lg text-gray-700 max-w-2xl mx-auto">Providing gentle, professional dental care in Karachi.</p>
          <div class="flex gap-4 justify-center">
            <a href="#contact" class="bg-(--brand) text-white px-8 py-3.5 rounded-lg font-semibold hover:bg-(--brand-dark)">Contact Us</a>
            <a :href="`tel:${b?.phone}`" class="bg-white border text-gray-900 px-8 py-3.5 rounded-lg font-semibold hover:bg-gray-50">Call {{ b?.phone }}</a>
          </div>
        </div>
      </section>

      <section id="about" class="py-20 px-4 max-w-3xl mx-auto text-center">
        <h2 class="text-3xl font-bold mb-6">Expert Dental Care</h2>
        <p class="text-gray-600 leading-relaxed text-pretty">
          At {{ businessName }}, we are committed to providing a comfortable and gentle experience for all our patients. Conveniently located in Korangi, we provide professional dental services tailored to your needs.
        </p>
      </section>

      <section id="reviews" class="py-20 bg-gray-50 px-4">
        <div class="max-w-5xl mx-auto">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in safeArray(b?.user_reviews).slice(0, 4)" :key="review.review_id" class="bg-white p-6 rounded-xl border border-gray-100 shadow-sm">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div class="font-semibold">{{ review.Name }}</div>
              </div>
              <p class="text-gray-600 italic">"{{ review.text_original || review.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 px-4 max-w-7xl mx-auto">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="text-gray-600 mb-8">Ready for a check-up? Use the form to send us an enquiry or call us directly.</p>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><i-lucide-map-pin class="text-(--brand)" /> {{ businessAddress }}</p>
              <p class="flex items-center gap-3"><i-lucide-phone class="text-(--brand)" /> {{ b?.phone }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-gray-50 p-8 rounded-2xl space-y-4">
            <div v-if="formStatus === 'success'" class="p-4 bg-green-100 text-green-800 rounded-lg">
              Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || 'our clinic' }}.
            </div>
            <template v-else>
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="contactForm.name" required class="w-full p-3 border rounded-lg" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="contactForm.email" type="email" required class="w-full p-3 border rounded-lg" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="contactForm.message" required rows="4" class="w-full p-3 border rounded-lg"></textarea>
              </div>
              <input type="text" v-model="contactForm.website" class="hidden" tabindex="-1" aria-hidden="true" />
              <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-lg font-bold hover:bg-(--brand-dark)">Send Enquiry</button>
              <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
            </template>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 bg-gray-900 text-gray-400 text-center text-sm">
      <p>&copy; {{ currentYear }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)] z-40">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-(--brand) text-white py-3 rounded-lg text-center font-bold">Call Now</a>
      <a :href="b?.link" target="_blank" class="flex-1 border text-center py-3 rounded-lg font-bold">Directions</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
