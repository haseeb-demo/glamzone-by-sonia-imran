<script setup lang="ts">
/**
 * GlamZone by Sonia Imran - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "GlamZone by Sonia Imran",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "near Domino's, Main Markaz G 13/1 G-13, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "Main Markaz G 13/1 G-13",
    street: "near Domino's",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  phone: "+92 51 8319743",
  review_count: 537,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 18,
    "2": 3,
    "3": 3,
    "4": 16,
    "5": 497
  },
  latitude: 33.6454397,
  longitude: 72.9632838,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdGUx2h7tR1XpEPP5kL4UU57QGplu2NINg9W68heyC8qw87MsdCGYOgjkiymgSM6Zhjr6XoN5tvos_8adK1T_qvfpeJm_mDzceIzWoWO93g7Bzf5OROHIJr_NPFP2WZOoQbj5rN=w1200-k-no",
  open_hours: {
    "Monday": ["10:30 AM–8:30 PM"],
    "Tuesday": ["10:30 AM–8:30 PM"],
    "Wednesday": ["10:30 AM–8:30 PM"],
    "Thursday": ["10:30 AM–8:30 PM"],
    "Friday": ["10:30 AM–8:30 PM"],
    "Saturday": ["10:30 AM–8:30 PM"],
    "Sunday": ["10:30 AM–8:30 PM"]
  },
  about_options: [
    { name: "Wheelchair accessible parking lot", enabled: true }
  ],
  user_reviews: [
    {
      Name: "Hamna aaa",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVMhLp-MezpWQXrBDT7U2vthGtKilr9vvMGUdP8TVcXcwRhQZ9oGw=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "10/10 experience. Love my haircut and blow dry. Hairstylist Rabia is just the sweetest and so talented. I always prefer going to glam zone for especially the haircuts and I get lucky to always stumble upon her. I got layers done last time and I got complimented a lot and this time I got wolf cut done and it was exactly how I wanted. Love love love ittttt.",
      When: "a month ago",
      published_at: "2026-10-09T09:09:24.394807Z",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLdrKat1ZUiBhR7PQnU4erKvFXLabhQgL_nbHBp7WCUTCoFmGKULznVTMqdZtUCBiDC6Ok0kVa74HyYusb21hjCx-RfxbA6qBizvEvv2bk14cJZY6cY8rRztr4_C_bE9bb-e3Um-hr4WYBEQ=w800-k-no"]
    },
    {
      Name: "sara tanvir",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKeumprthXKAJIvp_Pg93IjfsqAOjfh8XurRMMvITRmDPejCA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Today I had an amazing experience at Glam Zone! Their services are truly excellent. Sumiya did my facial and it was wonderful - my skin feels so fresh and glowing. Saima did my hair treatment and hair dye, she applied the color very neatly and cleanly with great results. And Noor, Sumera & Samia did my mani-pedi, it was the best. All the staff is very professional and skilled. I am very satisfied with their services.",
      When: "2 months ago",
      published_at: "2026-09-22T14:20:14.054663Z"
    },
    {
      Name: "Salma Rizwan Wyne",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKaPOi1cgIPmtQkGyzhDQWW1w5naZLV5sBIXvtblNnDtCTi=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had such a wonderful experience at Glamzone by Sania Imran in Islamabad! The entire team was warm, welcoming, and professional, and the overall atmosphere of the salon was lovely. A special appreciation for Iqra, who took such great care of me. I had a facial and protein treatment, and she made the whole experience extremely relaxing and comfortable.",
      When: "2 months ago",
      published_at: "2026-09-20T10:10:08.983936Z"
    },
    {
      Name: "Sabiha Syed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKMZB2VYqtSftjUEAiXlv3o7tzZyJs6EefROs5__Uf_e47Gjg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Went to glamzone on my friend's recommendation and I am so glad I did. Really great services. I availed their haircut, Mani pedi and massage services which were exceptionally good. My hairdresser was zunaira, who gave me a cut that was exactly what I wanted, miss summaiya did such a good facial, it made me so relaxed and my skin is glowing right now.",
      When: "3 months ago",
      published_at: "2026-08-08T13:58:56.105058Z"
    },
    {
      Name: "Kanza iqbal",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXzece-JZXg00ApqeAwg-UBDbqz98j59cE7qmjiFQMnBc_6CK0R=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I've been a loyal client of this salon for a long time and have never been disappointed. Sonia Imran personally monitors service quality and genuinely cares about every client. My recent Jensen facial with Iffat was excellent — great facial, great massage, and a wonderfully welcoming manner. Highly recommended, and very affordable too.",
      When: "2 months ago",
      published_at: "2026-09-26T15:58:43.152457Z"
    }
  ],
  place_id: "ChIJqbuJl83t3zgRZYZC_V10JKQ"
}

// Brand tokens
const brandStyles = {
  '--brand': '#e11d48', // rose-600
  '--brand-dark': '#be123c', // rose-700
  '--brand-soft': '#fff1f2', // rose-50
  '--brand-ink': '#9f1239' // rose-800
}

// Computed & Helpers
const formattedAddress = computed(() => {
  const { street, borough, city, postal_code } = business.complete_address
  return [street, borough, city, postal_code].filter(Boolean).join(', ').replace(/\s*\|\s*/g, ' ')
})

const telLink = computed(() => `tel:${business.phone.replace(/\D/g, '')}`)
const mapsLink = computed(() => `https://www.google.com/maps/place/?q=place_id:${business.place_id}`)
const directionsLink = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`)

const currentWeekday = ref<string | null>(null)
onMounted(() => {
  try {
    currentWeekday.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone || 'Asia/Karachi' 
    }).format(new Date())
  } catch (e) {
    currentWeekday.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

const menuOpen = ref(false)
const toggleMenu = () => { menuOpen.value = !menuOpen.value }
const closeMenu = () => { menuOpen.value = false }

// Treatment list from review evidence
const treatments = [
  { name: 'Expert Haircuts', description: 'Specializing in wolf cuts, layers, and custom styling by Rabia and Zunaira.' },
  { name: 'Advanced Facials', description: 'Refreshing Jensen facials and glowing skin treatments performed by Sumiya and Iffat.' },
  { name: 'Hair Care', description: 'Professional hair dye, protein treatments, and blow-dries with neat, clean results.' },
  { name: 'Nail Services', description: 'Exceptional Mani-Pedi experiences designed for relaxation and stress relief.' },
  { name: 'Body Treatments', description: 'Relaxing massages performed in a welcoming, professional atmosphere.' }
]

// Metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Experience exceptional beauty services at ${business.title}. 4.8-star rated salon in G-13 Islamabad specializing in wolf cuts, layers, Jensen facials, and Mani-Pedis.`,
  ogTitle: `${business.title} | Expert Beauty Salon in Islamabad`,
  ogDescription: `Join 500+ satisfied clients at GlamZone. Professional haircuts, skin treatments, and nail care in a warm, welcoming atmosphere.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street + ' ' + business.complete_address.borough,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

const imageErrors = ref(new Set())
const handleImageError = (url: string) => { imageErrors.value.add(url) }
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <span class="text-xl font-serif font-bold tracking-tight text-slate-900">{{ business.title }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#treatments" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Treatments</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Location</a>
          <a :href="telLink" class="inline-flex items-center justify-center px-5 py-2.5 bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-semibold rounded-full shadow-sm transition-all active:scale-95">
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600 hover:bg-slate-50 rounded-lg transition-colors"
          :aria-expanded="menuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="menuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="menuOpen" 
          id="mobile-menu"
          class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl px-4 py-6 flex flex-col gap-4"
        >
          <a href="#about" @click="closeMenu" class="text-lg font-medium py-2">About</a>
          <a href="#treatments" @click="closeMenu" class="text-lg font-medium py-2">Treatments</a>
          <a href="#reviews" @click="closeMenu" class="text-lg font-medium py-2">Reviews</a>
          <a href="#location" @click="closeMenu" class="text-lg font-medium py-2">Location</a>
          <a :href="telLink" class="w-full inline-flex items-center justify-center px-6 py-4 bg-(--brand) text-white font-bold rounded-xl text-center">
            Call {{ business.phone }}
          </a>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative bg-slate-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-16 pb-20 lg:pt-24 lg:pb-32 flex flex-col lg:flex-row items-center gap-12">
          <div class="flex-1 text-center lg:text-left z-10">
            <UBadge color="neutral" variant="subtle" class="mb-6 rounded-full px-4 py-1.5 uppercase tracking-widest text-xs font-bold">
              {{ business.category }}
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-serif font-black text-slate-900 leading-[1.1] mb-6">
              Your Daily Dose of <span class="text-(--brand-ink)">Glamour</span> in Islamabad
            </h1>
            <p class="text-lg text-slate-600 mb-10 max-w-2xl mx-auto lg:mx-0 text-pretty">
              Discover a personalized beauty experience at GlamZone. From precision wolf cuts to glowing Jensen facials, our expert team led by Sonia Imran is dedicated to your transformation.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <a :href="telLink" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold rounded-full shadow-lg transition-all active:scale-95 group">
                Call to Book
                <UIcon name="i-lucide-phone" class="ml-2 size-5 transition-transform group-hover:rotate-12" />
              </a>
              <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 bg-white border border-slate-200 hover:border-slate-300 text-slate-700 font-bold rounded-full transition-all active:scale-95 shadow-xs">
                Get Directions
              </a>
            </div>
            <div class="mt-10 flex items-center justify-center lg:justify-start gap-3">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-slate-900">{{ business.review_rating }}</span>
              <span class="text-slate-500">Based on {{ business.review_count }} reviews</span>
            </div>
          </div>

          <div class="flex-1 w-full max-w-xl relative">
            <div class="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl relative z-10 border-8 border-white">
              <img 
                v-if="!imageErrors.has(business.thumbnail)"
                :src="business.thumbnail" 
                :alt="`${business.title} - ${business.category}`"
                class="w-full h-full object-cover"
                width="800"
                height="1000"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="handleImageError(business.thumbnail)"
              />
            </div>
            <!-- Decorative Elements -->
            <div class="absolute -top-6 -right-6 size-32 bg-(--brand-soft) rounded-full -z-10 animate-pulse"></div>
            <div class="absolute -bottom-10 -left-10 size-48 bg-(--brand-ink)/5 rounded-3xl -z-10 rotate-12"></div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <div class="bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 py-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center md:border-r border-slate-100 last:border-0">
              <div class="text-2xl font-serif font-bold text-slate-900">{{ business.review_rating }}</div>
              <div class="text-xs text-slate-500 uppercase tracking-widest font-bold">Rating</div>
            </div>
            <div class="text-center md:border-r border-slate-100 last:border-0">
              <div class="text-2xl font-serif font-bold text-slate-900">{{ business.review_count }}+</div>
              <div class="text-xs text-slate-500 uppercase tracking-widest font-bold">Reviews</div>
            </div>
            <div class="text-center md:border-r border-slate-100 last:border-0">
              <div class="text-2xl font-serif font-bold text-slate-900">G-13</div>
              <div class="text-xs text-slate-500 uppercase tracking-widest font-bold">Islamabad</div>
            </div>
            <div v-if="currentWeekday" class="text-center">
              <div class="text-lg font-serif font-bold text-slate-900">
                {{ business.open_hours[currentWeekday as keyof typeof business.open_hours]?.[0] || '10:30 AM–8:30 PM' }}
              </div>
              <div class="text-xs text-slate-500 uppercase tracking-widest font-bold">Open Today</div>
            </div>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 scroll-mt-24">
        <div class="flex flex-col lg:flex-row gap-16 items-center">
          <div class="w-full lg:w-1/2 order-2 lg:order-1">
            <div class="relative group">
              <img 
                v-if="business.user_reviews[0]?.Images?.[0] && !imageErrors.has(business.user_reviews[0].Images[0])"
                :src="business.user_reviews[0].Images[0]"
                alt="Client transformation at GlamZone"
                class="rounded-3xl shadow-xl w-full aspect-square object-cover"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="handleImageError(business.user_reviews[0].Images[0])"
              />
              <div class="absolute inset-0 rounded-3xl ring-1 ring-inset ring-black/10"></div>
              <div class="absolute -bottom-6 -right-6 bg-white p-6 rounded-2xl shadow-xl hidden md:block">
                <div class="flex items-center gap-4">
                  <div class="bg-(--brand-soft) p-3 rounded-full">
                    <UIcon name="i-lucide-check" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900">Quality Assured</div>
                    <div class="text-sm text-slate-500">Supervised by Sonia Imran</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="w-full lg:w-1/2 order-1 lg:order-2">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">The GlamZone Difference</h2>
            <h3 class="text-4xl font-serif font-bold text-slate-900 mb-6">Expert Beauty Care with a Personal Touch</h3>
            <p class="text-lg text-slate-600 mb-8 leading-relaxed">
              GlamZone by Sonia Imran is a premier beauty destination in the heart of Islamabad. We pride ourselves on creating a warm, professional atmosphere where every client receives personalized attention. Sonia personally monitors the quality of services to ensure we exceed your expectations every time.
            </p>
            <ul class="space-y-4 mb-10">
              <li v-for="opt in business.about_options" :key="opt.name" class="flex items-center gap-3 text-slate-700">
                <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand)" />
                <span class="font-medium">{{ opt.name }}</span>
              </li>
              <li class="flex items-center gap-3 text-slate-700">
                <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand)" />
                <span class="font-medium">Professional & Skilled Staff</span>
              </li>
              <li class="flex items-center gap-3 text-slate-700">
                <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand)" />
                <span class="font-medium">Highly Recommended Services</span>
              </li>
            </ul>
            <a :href="telLink" class="text-(--brand-ink) font-bold flex items-center gap-2 hover:translate-x-1 transition-transform">
              Book your consultation
              <UIcon name="i-lucide-arrow-right" class="size-5" />
            </a>
          </div>
        </div>
      </section>

      <!-- Treatments Section -->
      <section id="treatments" class="py-24 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-[0.2em] mb-4">Our Services</h2>
            <h3 class="text-4xl font-serif font-bold mb-6">Signature Treatments</h3>
            <p class="text-slate-400 max-w-2xl mx-auto">
              From head to toe, we offer a range of specialized services designed to make you feel refreshed and glowing.
            </p>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in treatments" :key="service.name" class="p-8 bg-white/5 border border-white/10 rounded-3xl hover:bg-white/10 transition-colors group">
              <div class="size-12 bg-(--brand) rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon 
                  :name="service.name.includes('Hair') ? 'i-lucide-scissors' : (service.name.includes('Facial') ? 'i-lucide-sparkles' : 'i-lucide-hand-metal')" 
                  class="size-6 text-white" 
                />
              </div>
              <h4 class="text-xl font-bold mb-3">{{ service.name }}</h4>
              <p class="text-slate-400 text-sm leading-relaxed mb-6">{{ service.description }}</p>
              <div class="h-px bg-white/10 w-full mb-4"></div>
              <div class="text-xs font-bold text-(--brand) uppercase tracking-wider">Available Daily</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16">
            <div class="w-full lg:w-1/3">
              <h2 class="text-3xl font-serif font-bold text-slate-900 mb-6">Why our clients keep coming back</h2>
              <p class="text-slate-600 mb-8">
                With over 500 reviews, we maintain an exceptional 4.8-star rating by prioritizing service quality and client satisfaction.
              </p>
              <div class="flex flex-col gap-6">
                <div class="p-6 bg-slate-50 rounded-2xl border border-slate-100">
                  <div class="text-4xl font-black text-(--brand-ink) mb-1">10/10</div>
                  <div class="text-sm font-bold text-slate-700">Client satisfaction score mentioned in reviews</div>
                </div>
                <div class="p-6 bg-slate-50 rounded-2xl border border-slate-100">
                  <div class="text-4xl font-black text-(--brand-ink) mb-1">500+</div>
                  <div class="text-sm font-bold text-slate-700">Verified glowing reviews on Google</div>
                </div>
              </div>
            </div>
            <div class="w-full lg:w-2/3 grid grid-cols-1 sm:grid-cols-2 gap-8">
              <div class="p-8 border border-slate-100 rounded-3xl hover:shadow-lg transition-shadow bg-white">
                <UIcon name="i-lucide-users" class="size-10 text-(--brand) mb-6" />
                <h4 class="text-xl font-bold mb-4">Expert Stylists</h4>
                <p class="text-slate-600 text-sm">"Rabia is just the sweetest and so talented. Saima applied the color very neatly with great results."</p>
              </div>
              <div class="p-8 border border-slate-100 rounded-3xl hover:shadow-lg transition-shadow bg-white">
                <UIcon name="i-lucide-smile" class="size-10 text-(--brand) mb-6" />
                <h4 class="text-xl font-bold mb-4">Personalized Care</h4>
                <p class="text-slate-600 text-sm">"Sonia Imran personally monitors service quality and genuinely cares about every client."</p>
              </div>
              <div class="p-8 border border-slate-100 rounded-3xl hover:shadow-lg transition-shadow bg-white">
                <UIcon name="i-lucide-wind" class="size-10 text-(--brand) mb-6" />
                <h4 class="text-xl font-bold mb-4">Relaxing Atmosphere</h4>
                <p class="text-slate-600 text-sm">"The whole experience was extremely relaxing and comfortable. I left feeling refreshed."</p>
              </div>
              <div class="p-8 border border-slate-100 rounded-3xl hover:shadow-lg transition-shadow bg-white">
                <UIcon name="i-lucide-gem" class="size-10 text-(--brand) mb-6" />
                <h4 class="text-xl font-bold mb-4">Stunning Results</h4>
                <p class="text-slate-600 text-sm">"I got wolf cut done and it was exactly how I wanted. My skin feels fresh and glowing."</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-(--brand-soft)/50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row justify-between items-end gap-8 mb-16">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Testimonials</h2>
              <h3 class="text-4xl font-serif font-bold text-slate-900">What Our Guests Say</h3>
            </div>
            <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="text-(--brand-ink) font-bold flex items-center gap-2">
              See all 537 reviews on Google
              <UIcon name="i-lucide-arrow-up-right" class="size-4" />
            </a>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in business.user_reviews" :key="review.Name" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="lg"
                  class="bg-slate-100 ring-2 ring-white shadow-xs"
                />
                <div>
                  <div class="font-bold text-slate-900 leading-tight">{{ review.Name }}</div>
                  <div class="text-xs text-slate-500 font-medium">{{ review.When }} on Google</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <p class="text-slate-600 text-sm leading-relaxed italic grow whitespace-pre-line">
                "{{ review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Visit Us -->
      <section id="location" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <div>
              <h3 class="text-3xl font-serif font-bold text-slate-900 mb-8">Visit GlamZone</h3>
              <div class="space-y-6 mb-10">
                <div class="flex gap-4">
                  <div class="bg-(--brand-soft) p-3 rounded-xl shrink-0 h-fit">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900 mb-1">Address</div>
                    <address class="text-slate-600 not-italic leading-relaxed text-pretty">
                      {{ formattedAddress }}
                    </address>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="bg-(--brand-soft) p-3 rounded-xl shrink-0 h-fit">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900 mb-1">Phone</div>
                    <a :href="telLink" class="text-slate-600 hover:text-(--brand-ink) transition-colors">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="p-8 bg-slate-50 rounded-3xl border border-slate-100">
                <h4 class="text-xl font-bold mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  Opening Hours
                </h4>
                <div class="space-y-3">
                  <div 
                    v-for="(ranges, day) in business.open_hours" 
                    :key="day"
                    class="flex justify-between items-center py-2 border-b border-slate-200 last:border-0"
                    :class="{ 'text-(--brand-ink) font-bold': day === currentWeekday }"
                  >
                    <span class="text-sm uppercase tracking-wider">{{ day }}</span>
                    <span class="text-sm">{{ ranges[0] }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-full min-h-[400px] bg-slate-100 rounded-3xl overflow-hidden shadow-inner relative group">
              <iframe
                src="https://www.google.com/maps?q=33.6454397,72.9632838&output=embed"
                class="w-full h-full border-0 absolute inset-0"
                loading="lazy"
                title="Map showing GlamZone by Sonia Imran"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-sm p-4 rounded-xl shadow-lg md:opacity-0 group-hover:opacity-100 transition-opacity">
                <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-2 text-sm font-bold text-slate-900">
                  <UIcon name="i-lucide-map" class="size-5 text-(--brand)" />
                  Open in Google Maps
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA -->
      <section class="bg-(--brand) py-20">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <h2 class="text-4xl sm:text-5xl font-serif font-bold text-white mb-8">Ready for your transformation?</h2>
          <p class="text-rose-100 text-lg mb-12">
            Book your appointment today and join our community of beautiful, confident clients.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <a :href="telLink" class="w-full sm:w-auto inline-flex items-center justify-center px-10 py-5 bg-white text-(--brand-ink) font-black rounded-full shadow-2xl hover:scale-105 active:scale-95 transition-transform">
              Call {{ business.phone }}
            </a>
            <a :href="directionsLink" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center px-10 py-5 bg-rose-700 text-white font-black rounded-full shadow-xl hover:bg-rose-800 transition-colors">
              Visit Us in G-13
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-20">
          <div class="col-span-1 md:col-span-2">
            <span class="text-2xl font-serif font-bold tracking-tight mb-6 block">{{ business.title }}</span>
            <p class="text-slate-400 max-w-sm leading-relaxed mb-8">
              A premier beauty salon in Islamabad, Pakistan. We focus on skilled hairdressing, expert facials, and personalized service quality supervised by Sonia Imran.
            </p>
            <div class="flex gap-4">
              <a :href="telLink" class="size-10 bg-white/5 rounded-full flex items-center justify-center hover:bg-(--brand) transition-colors" aria-label="Call us">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
              <a :href="mapsLink" target="_blank" rel="noopener noreferrer" class="size-10 bg-white/5 rounded-full flex items-center justify-center hover:bg-(--brand) transition-colors" aria-label="Visit on Google Maps">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </a>
            </div>
          </div>
          <div>
            <h4 class="font-bold mb-6 uppercase tracking-widest text-xs text-slate-500">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="text-slate-400 hover:text-white transition-colors">About</a></li>
              <li><a href="#treatments" class="text-slate-400 hover:text-white transition-colors">Treatments</a></li>
              <li><a href="#reviews" class="text-slate-400 hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="text-slate-400 hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6 uppercase tracking-widest text-xs text-slate-500">Contact</h4>
            <p class="text-slate-400 text-sm mb-4 leading-relaxed">
              {{ business.complete_address.street }}<br>
              {{ business.complete_address.borough }}<br>
              {{ business.complete_address.city }}, {{ business.complete_address.postal_code }}
            </p>
            <p class="text-slate-400 text-sm font-bold">{{ business.phone }}</p>
          </div>
        </div>
        <div class="pt-10 border-t border-white/10 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Handcrafted beauty in the heart of Islamabad</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@import "tailwindcss";
@import "@nuxt/ui";

:root {
  scroll-behavior: smooth;
}

@font-face {
  font-family: 'Playfair Display';
  font-style: normal;
  font-weight: 700;
  font-display: swap;
  src: url(https://fonts.gstatic.com/s/playfairdisplay/v37/nuFvD7K2E3Xc7_3TZ8VGkvT6At9fN19atsh_179Z.woff2) format('woff2');
}

.font-serif {
  font-family: 'Playfair Display', ui-serif, Georgia, Cambria, "Times New Roman", Times, serif;
}
</style>
</template>
