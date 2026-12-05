<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// SEO & Metadata
const businessTitle = computed(() => cleanString(b.value?.title) || 'GlamZone by Sonia Imran')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Beauty salon')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const pageTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${city.value}`)
const pageDescription = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc
  return `Welcome to ${businessTitle.value}, a premier ${businessCategory.value.toLowerCase()} located in ${city.value}. Offering exceptional haircuts, facials, hair treatments, mani-pedi, and relaxing massage services with professional care.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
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

useSchemaOrg([
  defineWebPage({
    name: pageTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || undefined,
      addressLocality: city.value,
      postalCode: b.value?.complete_address?.postal_code || undefined,
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    priceRange: b.value?.price_range || undefined,
    openingHoursSpecification: formatOpeningHoursSchema(b.value?.open_hours)
  })
])

// Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function formatOpeningHoursSchema(hours: unknown) {
  if (!hours || typeof hours !== 'object') return undefined
  const daysMap: Record<string, string> = {
    Monday: 'Mo',
    Tuesday: 'Tu',
    Wednesday: 'We',
    Thursday: 'Th',
    Friday: 'Fr',
    Saturday: 'Sa',
    Sunday: 'Su'
  }
  const specs = []
  for (const [day, times] of Object.entries(hours)) {
    if (Array.isArray(times) && times.length > 0 && daysMap[day]) {
      specs.push({
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: daysMap[day],
        opens: '10:30',
        closes: '20:30'
      })
    }
  }
  return specs
}

// Navigation State
const mobileMenuOpen = ref(false)
const currentYear = new Date().getFullYear()

// Today's opening hours state
const todayName = ref('')
const todayHoursStr = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  const name = days[todayIndex]
  todayName.value = name
  const hoursObj = b.value?.open_hours
  if (hoursObj && typeof hoursObj === 'object' && name in hoursObj) {
    const times = (hoursObj as Record<string, unknown>)[name]
    if (Array.isArray(times) && times.length > 0) {
      todayHoursStr.value = String(times[0])
    }
  }
})

// Gallery Images
const galleryImages = computed(() => {
  const imgs: string[] = []
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) imgs.push(thumb)
  const list = safeArray(b.value?.images)
  for (const img of list) {
    if (typeof img === 'string' && img.trim()) {
      imgs.push(img.trim())
    }
  }
  const reviews = safeArray(b.value?.user_reviews)
  for (const rev of reviews) {
    const revImgs = safeArray((rev as Record<string, unknown>)?.Images)
    for (const ri of revImgs) {
      if (typeof ri === 'string' && ri.trim()) {
        imgs.push(ri.trim())
      }
    }
  }
  return Array.from(new Set(imgs)).slice(0, 9)
})

// Reviews
const allReviews = computed(() => {
  const base = safeArray(b.value?.user_reviews)
  const ext = safeArray(b.value?.user_reviews_extended)
  const combined = [...base, ...ext]
  const map = new Map<string, Record<string, unknown>>()
  for (const r of combined) {
    if (r && typeof r === 'object') {
      const id = String((r as Record<string, unknown>).review_id || (r as Record<string, unknown>).Name || Math.random())
      if (!map.has(id)) {
        map.set(id, r as Record<string, unknown>)
      }
    }
  }
  return Array.from(map.values()).filter(r => {
    const desc = cleanString(r.Description || r.text_original || r.text_translated)
    return desc.length > 0
  }).slice(0, 6)
})

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website.trim() !== '') {
    // Honeypot triggered
    formStatus.value = 'success'
    formMessage.value = 'Your message has been noted.'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields correctly.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const businessEmail = safeArray(b.value?.emails)[0] || 'info@glamzone.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone) || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoLink = `mailto:${businessEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened with your message ready to send. If it did not, contact us directly at ${businessEmail}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = `Unable to open email application. Please reach us at ${businessEmail}.`
  }
}

// Map URL
const mapEmbedUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng && typeof lat === 'number' && typeof lng === 'number') {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&z=15&output=embed`
  }
  return ''
})

const mapFallbackUrl = computed(() => {
  return cleanString(b.value?.link) || 'https://maps.google.com'
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans selection:bg-rose-100 selection:text-rose-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    
    <!-- Skip to content link for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-rose-600 shadow-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <span class="font-serif text-2xl font-bold tracking-tight text-stone-900 group-hover:text-(--brand) transition-colors">
            {{ businessTitle }}
          </span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Desktop Action -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`" 
            class="inline-flex items-center gap-2 text-sm font-medium text-stone-700 hover:text-(--brand) transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a 
            href="#contact" 
            class="inline-flex items-center justify-center px-4 py-2.5 rounded-full text-sm font-medium bg-(--brand) text-white hover:bg-(--brand-dark) shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:ring-offset-2"
          >
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-rose-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-3 pt-2 text-base font-medium text-stone-700">
          <a href="#about" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
          <a href="#services" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
          <a href="#gallery" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Gallery</a>
          <a href="#reviews" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
          <a href="#hours" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
          <a href="#contact" class="py-2 hover:text-(--brand)" @click="mobileMenuOpen = false">Contact</a>
        </nav>
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a 
            v-if="b?.phone" 
            :href="`tel:${b.phone}`" 
            class="flex items-center gap-2 text-sm font-medium text-stone-800 py-1"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <a 
            href="#contact" 
            class="w-full text-center py-3 rounded-xl font-medium bg-(--brand) text-white shadow-xs"
            @click="mobileMenuOpen = false"
          >
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-50 py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>{{ businessCategory }}</span>
              </div>
              
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ businessTitle }}
              </h1>
              
              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Experience expert beauty care, flawless styling, and relaxing rejuvenation tailored just for you in {{ city }}.
              </p>

              <!-- Rating badge -->
              <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-3 pt-2">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  <span class="ml-1.5 font-bold text-stone-900">{{ b.review_rating }}</span>
                </div>
                <span class="text-stone-300">|</span>
                <span class="text-sm text-stone-600">
                  Trusted by <span class="font-semibold text-stone-900">{{ b.review_count || 'hundreds of' }}</span> satisfied clients
                </span>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-full font-medium bg-(--brand) text-white hover:bg-(--brand-dark) shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:ring-offset-2"
                >
                  Book an Appointment
                </a>
                <a 
                  v-if="b?.phone" 
                  :href="`tel:${b.phone}`" 
                  class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-full font-medium bg-white text-stone-800 border border-stone-300 hover:bg-stone-50 transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
                  Call Now
                </a>
              </div>

              <!-- Quick Address -->
              <div v-if="b?.address" class="flex items-center justify-center lg:justify-start gap-2 text-sm text-stone-500 pt-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand) shrink-0" />
                <span>{{ b.address }}</span>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-stone-200 border-4 border-white">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="businessTitle" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-(--brand-soft) text-(--brand-ink) p-8 text-center">
                    <UIcon name="i-lucide-sparkles" class="size-16 mb-4" />
                    <span class="font-serif text-2xl font-bold">{{ businessTitle }}</span>
                    <span class="text-sm mt-2 opacity-80">Professional Beauty & Salon Services</span>
                  </div>
                </div>

                <!-- Floating badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-stone-100 hidden sm:flex items-center gap-3">
                  <div class="size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-heart" class="size-6 fill-current" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Customer Favorite</p>
                    <p class="text-sm font-bold text-stone-900">Top-Rated Services</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section class="border-y border-stone-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4">
              <div class="text-2xl lg:text-3xl font-bold text-stone-900 font-serif">
                {{ b?.review_rating ? `${b.review_rating} / 5` : '4.8+' }}
              </div>
              <p class="text-sm text-stone-600 mt-1">Overall Rating</p>
            </div>

            <div class="p-4">
              <div class="text-2xl lg:text-3xl font-bold text-stone-900 font-serif">
                {{ b?.review_count ? `${b.review_count}+` : '500+' }}
              </div>
              <p class="text-sm text-stone-600 mt-1">Verified Reviews</p>
            </div>

            <div class="p-4">
              <div class="text-2xl lg:text-3xl font-bold text-stone-900 font-serif">
                {{ todayHoursStr ? 'Open Today' : 'Daily' }}
              </div>
              <p class="text-sm text-stone-600 mt-1">{{ todayHoursStr || '10:30 AM – 8:30 PM' }}</p>
            </div>

            <div class="p-4">
              <div class="text-2xl lg:text-3xl font-bold text-stone-900 font-serif">
                {{ city }}
              </div>
              <p class="text-sm text-stone-600 mt-1">Convenient Location</p>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold tracking-wide uppercase text-(--brand)">
                <span>About Our Salon</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
                Dedicated to professional care and exceptional artistry
              </h2>
              <p class="text-stone-600 leading-relaxed">
                {{ cleanString(b?.description) || `Welcome to ${businessTitle}, your trusted destination for premium beauty treatments in ${city}. We pride ourselves on delivering outstanding haircut styling, rejuvenating facials, professional hair treatments, and exquisite nail care provided by our skilled and welcoming team.` }}
              </p>
              
              <div class="space-y-3 pt-2">
                <div class="flex items-center gap-3 text-stone-700">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium">Professional and highly trained stylists</span>
                </div>
                <div class="flex items-center gap-3 text-stone-700">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium">Warm, welcoming, and relaxing atmosphere</span>
                </div>
                <div class="flex items-center gap-3 text-stone-700">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium">Wheelchair accessible parking available</span>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  href="#contact" 
                  class="inline-flex items-center gap-2 text-sm font-bold text-(--brand) hover:text-(--brand-dark)"
                >
                  <span>Get in touch with us</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- About Image Grid / Features -->
            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-md bg-stone-100">
                  <img 
                    v-if="galleryImages[0]" 
                    :src="galleryImages[0]" 
                    alt="Salon ambiance" 
                    class="w-full h-full object-cover"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full bg-stone-200"></div>
                </div>
                <div class="aspect-square rounded-2xl overflow-hidden shadow-md bg-stone-100">
                  <img 
                    v-if="galleryImages[1]" 
                    :src="galleryImages[1]" 
                    alt="Beauty service" 
                    class="w-full h-full object-cover"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full bg-stone-100"></div>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="aspect-square rounded-2xl overflow-hidden shadow-md bg-stone-100">
                  <img 
                    v-if="galleryImages[2]" 
                    :src="galleryImages[2]" 
                    alt="Hair styling" 
                    class="w-full h-full object-cover"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full bg-stone-100"></div>
                </div>
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-md bg-stone-100">
                  <img 
                    v-if="galleryImages[3]" 
                    :src="galleryImages[3]" 
                    alt="Salon treatment" 
                    class="w-full h-full object-cover"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full bg-stone-200"></div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-24 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wide uppercase text-(--brand)">Our Offerings</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Professional Beauty & Care Services
            </h2>
            <p class="text-stone-600">
              Frequently praised by our clients for precision, care, and outstanding results.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200 flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-scissors" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Hair Styling & Cuts</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Expert haircuts, layers, wolf cuts, and professional blow-drys delivered by talented and attentive stylists.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Popular Service</span>
                <a href="#contact" class="text-sm font-bold text-(--brand) hover:underline">Book Now</a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200 flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Facials & Skin Treatments</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Revitalizing facials and treatments including Jensen facials designed to leave your skin fresh, glowing, and relaxed.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Rejuvenating</span>
                <a href="#contact" class="text-sm font-bold text-(--brand) hover:underline">Book Now</a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-stone-200 flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-heart-handshake" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-stone-900 mb-3">Mani-Pedi & Massage</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Immaculate manicure and pedicure services alongside relaxing massage treatments to melt away your daily stress.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-stone-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Relaxing</span>
                <a href="#contact" class="text-sm font-bold text-(--brand) hover:underline">Book Now</a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wide uppercase text-(--brand)">Visual Showcase</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Gallery & Recent Work
            </h2>
            <p class="text-stone-600">
              A glimpse into our salon atmosphere and client transformations.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="aspect-square rounded-2xl overflow-hidden shadow-sm bg-stone-100 group"
            >
              <img 
                :src="img" 
                :alt="`${businessTitle} work sample ${idx + 1}`" 
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section class="py-24 bg-stone-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wide uppercase text-rose-400">Why Our Clients Choose Us</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-white">
                Consistently rated 4.8 stars by hundreds of happy clients
              </h2>
              <p class="text-stone-300 leading-relaxed">
                Our dedication to meticulous quality, personal supervision by management, and a genuinely warm environment sets us apart in {{ city }}.
              </p>
              <div class="pt-2">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center px-6 py-3 rounded-full text-sm font-medium bg-rose-600 text-white hover:bg-rose-700 transition-colors"
                >
                  Experience the Difference
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="bg-stone-800/80 p-6 rounded-2xl border border-stone-700">
                <div class="size-10 rounded-xl bg-rose-500/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-bold text-white mb-2">Personal Oversight</h3>
                <p class="text-sm text-stone-300 leading-relaxed">
                  Service quality is personally monitored to ensure every client receives exceptional care and attention.
                </p>
              </div>

              <div class="bg-stone-800/80 p-6 rounded-2xl border border-stone-700">
                <div class="size-10 rounded-xl bg-rose-500/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-sparkle" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-bold text-white mb-2">Skilled Specialists</h3>
                <p class="text-sm text-stone-300 leading-relaxed">
                  Our professional team of stylists and aestheticians deliver precise haircuts, coloring, and facials.
                </p>
              </div>

              <div class="bg-stone-800/80 p-6 rounded-2xl border border-stone-700">
                <div class="size-10 rounded-xl bg-rose-500/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-heart" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-bold text-white mb-2">Friendly Atmosphere</h3>
                <p class="text-sm text-stone-300 leading-relaxed">
                  Customers frequently mention the warm, welcoming, and relaxing environment even during peak hours.
                </p>
              </div>

              <div class="bg-stone-800/80 p-6 rounded-2xl border border-stone-700">
                <div class="size-10 rounded-xl bg-rose-500/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-serif text-lg font-bold text-white mb-2">Convenient Schedule</h3>
                <p class="text-sm text-stone-300 leading-relaxed">
                  Open seven days a week from 10:30 AM to 8:30 PM to fit conveniently into your busy routine.
                </p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wide uppercase text-(--brand)">Testimonials</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Selected Reviews
            </h2>
            <p class="text-stone-600">
              Read what our valued clients have to say about their experiences.
            </p>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in allReviews" 
              :key="idx" 
              class="bg-stone-50 p-8 rounded-2xl border border-stone-200 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ cleanString(rev.Description || rev.text_original || rev.text_translated) }}"
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-stone-200 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-full bg-stone-200 overflow-hidden flex items-center justify-center font-bold text-stone-600 text-sm">
                    <img 
                      v-if="rev.ProfilePicture" 
                      :src="String(rev.ProfilePicture)" 
                      :alt="String(rev.Name || 'Reviewer')" 
                      class="w-full h-full object-cover"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <span v-else>{{ String(rev.Name || 'C').charAt(0) }}</span>
                  </div>
                  <div>
                    <p class="text-sm font-bold text-stone-900">{{ cleanString(rev.Name) || 'Valued Client' }}</p>
                    <p class="text-xs text-stone-500">{{ cleanString(rev.When) || 'Verified Google Review' }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-stone-500 py-12">
            Reviews loading or unavailable at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wide uppercase text-(--brand)">Schedule</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600">
              We are open every day of the week to serve you.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200 shadow-xs overflow-hidden">
            <div 
              v-for="(hoursList, dayName) in (b?.open_hours || {})" 
              :key="dayName"
              class="px-6 py-4 flex items-center justify-between border-b border-stone-100 last:border-b-0 text-sm"
              :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': dayName === todayName }"
            >
              <span class="text-stone-900 flex items-center gap-2">
                <span>{{ dayName }}</span>
                <span v-if="dayName === todayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
              </span>
              <span class="text-stone-600">
                {{ Array.isArray(hoursList) && hoursList[0] ? hoursList[0] : 'Closed' }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="mapEmbedUrl || b?.address" id="location" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wide uppercase text-(--brand)">Find Us</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
                Visit Our Salon
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Conveniently located in {{ city }}, with easy access and parking available for our clients.
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="b?.address" class="flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Address</p>
                    <p class="text-sm font-semibold text-stone-900">{{ b.address }}</p>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-3">
                  <div class="size-8 rounded-lg bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500 font-medium">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-sm font-semibold text-stone-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="mapFallbackUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-full text-sm font-medium bg-stone-900 text-white hover:bg-stone-850 transition-colors"
                >
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/10 rounded-2xl overflow-hidden shadow-md border border-stone-200 bg-stone-100">
                <iframe 
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Salon location map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-stone-400">
                  Map unavailable
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <span class="text-xs font-semibold tracking-wide uppercase text-(--brand)">FAQ</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600">
              Find quick answers about our services, timings, and location.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="group bg-white rounded-2xl border border-stone-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-medium text-stone-950 list-none">
                <span>What are your opening hours?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are open every day from Monday through Sunday, 10:30 AM to 8:30 PM.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-medium text-stone-950 list-none">
                <span>Where is the salon located?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are located at {{ b?.address || 'Main Markaz G 13/1 G-13, Islamabad' }}. Wheelchair accessible parking is available.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-medium text-stone-950 list-none">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can easily contact us directly via phone at {{ b?.phone || '+92 51 8319743' }} or by using our online contact form below.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-medium text-stone-950 list-none">
                <span>What services do you offer?</span>
                <span class="transition-transform group-open:rotate-180 text-stone-500">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We offer professional haircuts, blow-drys, facials, hair treatments, hair dyeing, manicure, pedicure, and soothing massage services.
              </p>
            </details>

          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wide uppercase text-(--brand)">Get In Touch</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
                Contact & Bookings
              </h2>
              <p class="text-stone-600 leading-relaxed">
                Have questions or ready to schedule your next beauty session? Reach out to us directly or send us a message.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500">Call Us</p>
                    <a :href="`tel:${b.phone}`" class="text-sm font-semibold text-stone-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="b?.address" class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-stone-500">Location</p>
                    <p class="text-sm font-semibold text-stone-900">{{ b.address }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-stone-50 p-8 sm:p-10 rounded-3xl border border-stone-200">
              <h3 class="font-serif text-2xl font-bold text-stone-900 mb-2">Send Us a Message</h3>
              <p class="text-sm text-stone-600 mb-8">
                Fill out the form below and your email application will open with your message ready to send.
              </p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input id="website-field" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider">
                      Your Name <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="contact-name"
                      v-model="contactForm.name"
                      type="text" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Sarah Khan"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="contact-email"
                      v-model="contactForm.email"
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="sarah@example.com"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider">
                    Phone Number (Optional)
                  </label>
                  <input 
                    id="contact-phone"
                    v-model="contactForm.phone"
                    type="tel" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-xs font-semibold text-stone-700 uppercase tracking-wider">
                    Message <span class="text-rose-600">*</span>
                  </label>
                  <textarea 
                    id="contact-message"
                    v-model="contactForm.message"
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Please let us know which service you are interested in and your preferred date/time..."
                    class="w-full px-4 py-3 rounded-xl bg-white border border-stone-300 text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-rose-500 resize-y"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit"
                    class="w-full py-4 rounded-xl font-medium bg-(--brand) text-white hover:bg-(--brand-dark) shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:ring-offset-2 flex items-center justify-center gap-2"
                  >
                    <span>Send Enquiry via Email App</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                </div>

                <div v-if="formMessage" aria-live="polite" class="text-sm p-4 rounded-xl" :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'">
                  {{ formMessage }}
                </div>

                <p class="text-xs text-stone-500 text-center">
                  This form opens your email app with your message ready to send. We do not store submissions on external servers.
                </p>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 pb-12 border-b border-stone-800">
          
          <div class="md:col-span-2 space-y-4">
            <span class="font-serif text-2xl font-bold text-white tracking-tight">{{ businessTitle }}</span>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Premier beauty salon in {{ city }} providing exceptional haircuts, styling, facials, and personal care.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-xs font-semibold text-white uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-xs font-semibold text-white uppercase tracking-wider">Contact Info</h4>
            <div class="space-y-2 text-sm text-stone-400">
              <p v-if="b?.address">{{ b.address }}</p>
              <p v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a>
              </p>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <p>&copy; {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <div class="mt-4 sm:mt-0 flex gap-6">
            <a href="#main-content" class="hover:text-stone-400">Back to top</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 py-3 rounded-xl font-medium bg-stone-100 text-stone-900 text-center text-sm flex items-center justify-center gap-2 border border-stone-200"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 py-3 rounded-xl font-medium bg-(--brand) text-white text-center text-sm shadow-xs flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Appointment</span>
      </a>
    </div>

  </div>
</template>
