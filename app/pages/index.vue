<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: computed(() => `${b.value?.title || 'GlamZone'} | Beauty Salon in Islamabad`),
  description: 'Premium beauty salon in Islamabad offering expert haircuts, facials, and grooming services. Highly recommended for quality and professional care.',
  ogTitle: computed(() => `${b.value?.title || 'GlamZone'} | Beauty Salon in Islamabad`),
  ogDescription: 'Experience top-tier beauty and hair services at GlamZone. Expert stylists and professional care in the heart of Islamabad.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: computed(() => b.value?.title || 'GlamZone'),
  twitterDescription: 'Top-rated beauty salon in Islamabad.'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMobileMenuOpen = ref(false)

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-gray-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    <nav class="sticky top-0 z-50 border-b border-gray-100 bg-white/95 backdrop-blur-sm">
      <div class="mx-auto flex max-w-7xl items-center justify-between p-4">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="text-xl font-bold tracking-tight text-(--brand)">{{ b?.title || 'GlamZone' }}</span>
        
        <div class="hidden md:flex items-center gap-6">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
          <UButton :to="`tel:${b?.phone}`" variant="solid" color="rose">Call Now</UButton>
        </div>
        
        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-expanded="false" aria-controls="mobile-menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>
      
      <div v-if="isMobileMenuOpen" id="mobile-menu" class="border-t p-4 md:hidden flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMobileMenuOpen = false">{{ link.name }}</a>
      </div>
    </nav>

    <main id="skip">
      <section class="relative flex min-h-[60vh] items-center bg-(--brand-soft) px-4">
        <div class="mx-auto grid max-w-7xl gap-8 md:grid-cols-2">
          <div class="flex flex-col justify-center gap-6">
            <h1 class="text-5xl font-extrabold tracking-tighter text-gray-900">{{ b?.title || 'Beauty Salon' }}</h1>
            <p class="text-xl text-gray-600">Expert beauty, hair, and grooming services in Islamabad.</p>
            <div class="flex items-center gap-4">
              <UButton to="#contact" variant="solid" size="lg" color="rose">Book Appointment</UButton>
              <div v-if="b?.review_rating" class="flex items-center gap-1">
                <UIcon name="i-lucide-star" class="text-yellow-400" />
                <span class="font-bold">{{ b.review_rating }}</span>
                <span class="text-gray-500">({{ b.review_count }} reviews)</span>
              </div>
            </div>
          </div>
          <div v-if="b?.thumbnail" class="hidden md:block overflow-hidden rounded-2xl bg-gray-200">
            <img :src="b.thumbnail" alt="Salon" class="h-full w-full object-cover" width="600" height="400" loading="eager" fetchpriority="high">
          </div>
        </div>
      </section>

      <section id="about" class="mx-auto max-w-3xl p-8 text-center">
        <h2 class="mb-4 text-3xl font-bold">About Us</h2>
        <p class="text-gray-600">GlamZone by Sonia Imran is a premier beauty destination in Islamabad, dedicated to providing professional hair, skin, and wellness services. We pride ourselves on creating a relaxing atmosphere where skilled stylists ensure every client leaves feeling refreshed.</p>
      </section>

      <section id="reviews" class="bg-gray-50 p-8">
        <div class="mx-auto max-w-7xl">
          <h2 class="mb-8 text-center text-3xl font-bold">Selected Reviews</h2>
          <div class="grid gap-6 md:grid-cols-3">
            <div v-for="(review, i) in (b?.user_reviews || []).slice(0, 3)" :key="i" class="rounded-xl border bg-white p-6 shadow-sm">
              <div class="mb-4 flex items-center gap-3">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" />
                <div>
                  <p class="font-semibold">{{ review.Name }}</p>
                  <div class="flex">
                    <UIcon v-for="n in review.Rating" :key="n" name="i-lucide-star" class="size-4 text-yellow-400" />
                  </div>
                </div>
              </div>
              <p class="text-sm text-gray-600 line-clamp-4">{{ review.Description || review.text_original }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="p-8">
        <div class="mx-auto grid max-w-7xl gap-12 md:grid-cols-2">
          <div>
            <h2 class="mb-6 text-3xl font-bold">Get In Touch</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
            </div>
          </div>
          <form class="flex flex-col gap-4 rounded-xl border bg-white p-6" @submit.prevent>
            <label class="block">
              <span class="text-sm font-medium">Name</span>
              <input type="text" required class="mt-1 block w-full rounded-md border p-2">
            </label>
            <label class="block">
              <span class="text-sm font-medium">Email</span>
              <input type="email" required class="mt-1 block w-full rounded-md border p-2">
            </label>
            <label class="block">
              <span class="text-sm font-medium">Message</span>
              <textarea required class="mt-1 block w-full rounded-md border p-2"></textarea>
            </label>
            <UButton type="submit" variant="solid" color="rose">Send Message</UButton>
            <p class="text-xs text-gray-500">This form opens your email app to send us an enquiry.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t bg-gray-900 p-8 text-white">
      <div class="mx-auto max-w-7xl text-center">
        <p class="font-bold">{{ b?.title }}</p>
        <p class="text-sm text-gray-400">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <div class="fixed bottom-0 left-0 right-0 z-40 border-t bg-white p-4 md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-4">
        <UButton :to="`tel:${b?.phone}`" class="flex-1" variant="solid" color="rose">Call</UButton>
        <UButton :to="b?.link" target="_blank" class="flex-1" variant="outline" color="gray">Directions</UButton>
      </div>
    </div>
  </div>
</template>
