<script setup lang="ts">
import { ref, computed } from 'vue'

const business = {
  title: 'GlamZone by Sonia Imran',
  category: 'Beauty salon',
  categories: ['Beauty salon'],
  address: "near Domino's, Main Markaz G 13/1 G-13, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: 'Main Markaz G 13/1 G-13',
    street: "near Domino's",
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  phone: '+92 51 8319743',
  web_site: '',
  review_count: 537,
  review_rating: 4.8,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLdGUx2h7tR1XpEPP5kL4UU57QGplu2NINg9W68heyC8qw87MsdCGYOgjkiymgSM6Zhjr6XoN5tvos_8adK1T_qvfpeJm_mDzceIzWoWO93g7Bzf5OROHIJr_NPFP2WZOoQbj5rN=w408-h409-k-no',
  open_hours: {
    Monday: ['10:30 AM–8:30 PM'],
    Tuesday: ['10:30 AM–8:30 PM'],
    Wednesday: ['10:30 AM–8:30 PM'],
    Thursday: ['10:30 AM–8:30 PM'],
    Friday: ['10:30 AM–8:30 PM'],
    Saturday: ['10:30 AM–8:30 PM'],
    Sunday: ['10:30 AM–8:30 PM']
  },
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [{ name: 'Wheelchair accessible parking lot', enabled: true }]
    }
  ],
  owner: {
    name: 'GlamZone by Sonia Imran (Owner)'
  },
  user_reviews: [
    {
      Name: 'Hamna aaa',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVMhLp-MezpWQXrBDT7U2vthGtKilr9vvMGUdP8TVcXcwRhQZ9oGw=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: '10/10 experience. Love my haircut and blow dry. Hairstylist Rabia is just the sweetest and so talented. I always prefer going to glam zone for especially the haircuts and I get lucky to always stumble upon her. I got layers done last time and I got complimented a lot and this time I got wolf cut done and it was exactly how I wanted. Love love love ittttt.',
      When: 'a month ago',
      Images: ['https://lh3.googleusercontent.com/grass-cs/AABkmLdrKat1ZUiBhR7PQnU4erKvFXLabhQgL_nbHBp7WCUTCoFmGKULznVTMqdZtUCBiDC6Ok0kVa74HyYusb21hjCx-RfxbA6qBizvEvv2bk14cJZY6cY8rRztr4_C_bE9bb-e3Um-hr4WYBEQ=k-no']
    },
    {
      Name: 'sara tanvir',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKeumprthXKAJIvp_Pg93IjfsqAOjfh8XurRMMvITRmDPejCA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Today I had an amazing experience at Glam Zone! Their services are truly excellent. Sumiya did my facial and it was wonderful - my skin feels so fresh and glowing. Saima did my hair treatment and hair dye, she applied the color very neatly and cleanly with great results. And Noor, Sumera & Samia did my mani-pedi, it was the best. All the staff is very professional and skilled.',
      When: '2 months ago'
    },
    {
      Name: 'Salma Rizwan Wyne',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKaPOi1cgIPmtQkGyzhDQWW1w5naZLV5sBIXvtblNnDtCTi=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I had such a wonderful experience at Glamzone by Sania Imran in Islamabad! The entire team was warm, welcoming, and professional, and the overall atmosphere of the salon was lovely. A special appreciation for Iqra, who took such great care of me during my facial and protein treatment.',
      When: '2 months ago'
    },
    {
      Name: 'Sabiha Syed',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKMZB2VYqtSftjUEAiXlv3o7tzZyJs6EefROs5__Uf_e47Gjg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Went to glamzone on my friend\'s recommendation and I am so glad I did. Really great services. I availed their haircut, Mani pedi and massage services which were exceptionally good. Every single person of the staff was extremely friendly and accommodated us in every way possible.',
      When: '3 months ago'
    }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: 'Experience premium beauty care, expert hairstyling, refreshing facials, and luxurious mani-pedis at GlamZone by Sonia Imran in G-13, Islamabad.',
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: 'Experience professional beauty treatments, haircuts, facials, and more at GlamZone by Sonia Imran in Islamabad.',
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

const mobileMenuOpen = ref(false)

const services = [
  {
    name: 'Expert Hairstyling & Cuts',
    description: 'From precision layers to modern wolf cuts and professional blow drying tailored to your unique style.',
    icon: 'i-lucide-scissors'
  },
  {
    name: 'Luxurious Facials & Skincare',
    description: 'Rejuvenate your skin with our professional facials designed to leave your face fresh, glowing, and deeply nourished.',
    icon: 'i-lucide-sparkles'
  },
  {
    name: 'Hair Treatments & Coloring',
    description: 'Expert hair dyeing, protein treatments, and color care executed cleanly and meticulously by senior stylists.',
    icon: 'i-lucide-palette'
  },
  {
    name: 'Mani-Pedi & Nail Care',
    description: 'Indulge in relaxing, meticulous manicures and pedicures that melt away stress and leave your hands and feet immaculate.',
    icon: 'i-lucide-hand-metal'
  },
  {
    name: 'Relaxing Massages',
    description: 'Unwind and relieve daily tension with our specialized therapeutic massage services.',
    icon: 'i-lucide-heart-handshake'
  },
  {
    name: 'Bridal & Party Glam',
    description: 'Look your absolute best for special occasions with personalized styling and professional makeup application.',
    icon: 'i-lucide-crown'
  }
]

const galleryImages = [
  business.thumbnail,
  'https://lh3.googleusercontent.com/grass-cs/AABkmLdrKat1ZUiBhR7PQnU4erKvFXLabhQgL_nbHBp7WCUTCoFmGKULznVTMqdZtUCBiDC6Ok0kVa74HyYusb21hjCx-RfxbA6qBizvEvv2bk14cJZY6cY8rRztr4_C_bE9bb-e3Um-hr4WYBEQ=k-no'
]
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-white text-gray-900 font-sans selection:ferenz-pink selection:bg-pink-100">
      
      <!-- Sticky Navigation Header -->
      <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <div class="flex items-center space-x-3">
            <div class="w-10 h-10 rounded-full bg-pink-50 flex items-center justify-center text-pink-600 font-bold text-lg border border-pink-100 shadow-sm">
              G
            </div>
            <div>
              <span class="font-serif text-xl font-bold tracking-tight text-gray-900 block leading-tight">{{ business.title }}</span>
              <span class="text-xs text-gray-500 font-medium tracking-wide uppercase">{{ business.category }}</span>
            </div>
          </div>

          <!-- Desktop Navigation Links -->
          <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-pink-600 transition-colors">About</a>
            <a href="#services" class="hover:text-pink-600 transition-colors">Services</a>
            <a href="#gallery" class="hover:text-pink-600 transition-colors">Gallery</a>
            <a href="#reviews" class="hover:text-pink-600 transition-colors">Reviews</a>
            <a href="#contact" class="hover:text-pink-600 transition-colors">Contact</a>
          </nav>

          <!-- Right Action -->
          <div class="hidden md:flex items-center space-x-4">
            <a 
              :href="`tel:${business.phone}`" 
              class="inline-flex items-center justify-center px-5 py-2.5 rounded-full text-sm font-medium text-white bg-pink-600 hover:bg-pink-700 shadow-sm hover:shadow transition-all duration-200"
            >
              <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
              Book Appointment
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <button 
            @click="mobileMenuOpen = !mobileMenuOpen"
            class="md:hidden p-2 rounded-lg text-gray-600 hover:text-gray-900 hover:bg-gray-100 focus:outline-none"
            aria-label="Toggle menu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
          </button>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div v-if="mobileMenuOpen" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
          <a @click="mobileMenuOpen = false" href="#about" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-pink-600 hover:bg-gray-50">About</a>
          <a @click="mobileMenuOpen = false" href="#services" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-pink-600 hover:bg-gray-50">Services</a>
          <a @click="mobileMenuOpen = false" href="#gallery" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-pink-600 hover:bg-gray-50">Gallery</a>
          <a @click="mobileMenuOpen = false" href="#reviews" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-pink-600 hover:bg-gray-50">Reviews</a>
          <a @click="mobileMenuOpen = false" href="#contact" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:text-pink-600 hover:bg-gray-50">Contact</a>
          <div class="pt-2">
            <a 
              :href="`tel:${business.phone}`" 
              class="w-full flex items-center justify-center px-4 py-3 rounded-xl text-sm font-medium text-white bg-pink-600 hover:bg-pink-700 shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
              Call Now
            </a>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-pink-50/50 via-white to-white py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Hero Text Content -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center space-x-2 px-3 py-1.5 rounded-full bg-pink-100/80 text-pink-700 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-pink-500 text-pink-500" />
                <span>{{ business.review_rating }} Star Rating ({{ business.review_count }}+ Reviews)</span>
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-gray-900 leading-[1.15]">
                Elevate Your Beauty at <span class="text-pink-600 italic">GlamZone</span>
              </h1>

              <p class="text-lg text-gray-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                Welcome to Islamabad's premier beauty destination. Founded and personally monitored by Sonia Imran, we provide exceptional hairstyling, rejuvenating facials, professional nail care, and bespoke beauty treatments in a warm, welcoming environment.
              </p>

              <!-- Actions -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a 
                  :href="`tel:${business.phone}`"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 rounded-full text-base font-medium text-white bg-pink-600 hover:bg-pink-700 shadow-md hover:shadow-lg transition-all duration-200"
                >
                  <UIcon name="i-lucide-calendar" class="w-5 h-5 mr-2" />
                  Book Your Visit
                </a>
                <a 
                  href="#services"
                  class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 rounded-full text-base font-medium text-gray-700 bg-white hover:bg-gray-50 border border-gray-200 shadow-sm transition-all duration-200"
                >
                  Explore Services
                </a>
              </div>

              <!-- Location Tag -->
              <div class="pt-6 flex items-center justify-center lg:justify-start space-x-2 text-sm text-gray-500">
                <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-pink-600" />
                <span>{{ business.complete_address.borough }}, {{ business.complete_address.city }}</span>
              </div>
            </div>

            <!-- Hero Image Preview -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-tr from-pink-200 to-pink-50 rounded-3xl blur-2xl opacity-70 -z-10"></div>
                <div class="rounded-2xl overflow-hidden shadow-2xl border border-gray-100 bg-white aspect-square">
                  <img 
                    :src="business.thumbnail" 
                    :alt="business.title"
                    class="w-full h-full object-cover hover:scale-105 transition-transform duration-700"
                    loading="lazy"
                  />
                </div>
                <!-- Floating badge -->
                <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-2xl shadow-xl border border-gray-100 flex items-center space-x-3 hidden sm:flex">
                  <div class="w-12 h-12 rounded-xl bg-pink-50 flex items-center justify-center text-pink-600 font-bold">
                    5★
                  </div>
                  <div>
                    <p class="text-xs text-gray-500 font-medium">Trusted by hundreds</p>
                    <p class="text-sm font-bold text-gray-900">Top Rated in G-13</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Trust & Highlights Bar -->
      <section class="border-y border-gray-100 bg-gray-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-pink-600">4.8</p>
              <p class="text-sm font-medium text-gray-600">Google Review Rating</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-pink-600">537+</p>
              <p class="text-sm font-medium text-gray-600">Verified Client Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-pink-600">100%</p>
              <p class="text-sm font-medium text-gray-600">Professional Staff</p>
            </div>
            <div class="space-y-1">
              <p class="text-3xl font-serif font-bold text-pink-600">G-13</p>
              <p class="text-sm font-medium text-gray-600">Prime Islamabad Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center space-x-2 text-pink-600 text-sm font-semibold tracking-wider uppercase">
                <span>About The Salon</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900 leading-tight">
                Personalized Care & Exceptional Quality Monitored by Sonia Imran
              </h2>
              <p class="text-gray-600 leading-relaxed">
                At GlamZone, we believe every client deserves a tailored salon experience that leaves them looking and feeling radiant. Sonia Imran personally monitors service quality to ensure that every haircut, facial, hair treatment, and mani-pedi meets our highest standards of excellence.
              </p>
              <p class="text-gray-600 leading-relaxed">
                Our warm, welcoming environment and highly skilled team of professionals are dedicated to accommodating you, making every visit relaxing, comfortable, and thoroughly satisfying even during peak hours.
              </p>
              
              <!-- Features checklist -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-center space-x-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 flex items-center justify-center text-pink-600 flex-shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-gray-800">Skilled & Friendly Staff</span>
                </div>
                <div class="flex items-center space-x-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 flex items-center justify-center text-pink-600 flex-shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-gray-800">Wheelchair Accessible</span>
                </div>
                <div class="flex items-center space-x-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 flex items-center justify-center text-pink-600 flex-shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-gray-800">Premium Products</span>
                </div>
                <div class="flex items-center space-x-3">
                  <div class="w-6 h-6 rounded-full bg-pink-100 flex items-center justify-center text-pink-600 flex-shrink-0">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium text-gray-800">Affordable Luxury</span>
                </div>
              </div>
            </div>

            <!-- About Image Grid -->
            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="rounded-2xl overflow-hidden shadow-lg aspect-[4/5] bg-gray-100">
                  <img :src="business.thumbnail" alt="GlamZone Salon Interior" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" loading="lazy" />
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="rounded-2xl overflow-hidden shadow-lg aspect-[4/5] bg-gray-100">
                  <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLdrKat1ZUiBhR7PQnU4erKvFXLabhQgL_nbHBp7WCUTCoFmGKULznVTMqdZtUCBiDC6Ok0kVa74HyYusb21hjCx-RfxbA6qBizvEvv2bk14cJZY6cY8rRztr4_C_bE9bb-e3Um-hr4WYBEQ=k-no" alt="GlamZone Styling" class="w-full h-full object-cover hover:scale-105 transition-transform duration-500" loading="lazy" />
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-gray-50/50 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-pink-600 text-sm font-semibold tracking-wider uppercase">Our Offerings</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Professional Beauty Services Crafted For You
            </h2>
            <p class="text-gray-600">
              Discover our wide range of salon treatments designed to bring out your natural beauty and provide ultimate relaxation.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(service, index) in services" 
              :key="index"
              class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-md transition-shadow duration-300 flex flex-col justify-between group"
            >
              <div class="space-y-4">
                <div class="w-12 h-12 rounded-xl bg-pink-50 text-pink-600 flex items-center justify-center group-hover:bg-pink-600 group-hover:text-white transition-colors duration-300">
                  <UIcon :name="service.icon" class="w-6 h-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-gray-900">{{ service.name }}</h3>
                <p class="text-gray-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-gray-50 flex items-center justify-between">
                <span class="text-xs font-semibold text-pink-600 tracking-wide uppercase">Available Daily</span>
                <a :href="`tel:${business.phone}`" class="text-sm font-medium text-gray-900 hover:text-pink-600 inline-flex items-center">
                  Book Service <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Image Gallery Section -->
      <section id="gallery" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-pink-600 text-sm font-semibold tracking-wider uppercase">Visual Showcase</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              A Glimpse Into Our Salon
            </h2>
            <p class="text-gray-600">
              Take a look at our clean, elegant spaces and recent styling transformations.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 max-w-4xl mx-auto">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="rounded-2xl overflow-hidden shadow-sm border border-gray-100 aspect-[4/3] bg-gray-100 group"
            >
              <img 
                :src="img" 
                :alt="`${business.title} gallery image ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews / Testimonials -->
      <section id="reviews" class="py-24 bg-pink-50/30 border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-pink-600 text-sm font-semibold tracking-wider uppercase">Client Testimonials</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-gray-900">
              Loved By Our Clients
            </h2>
            <p class="text-gray-600">
              Read what our valued customers have to say about their experiences at GlamZone.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(review, index) in business.user_reviews" 
              :key="index"
              class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center space-x-1 text-amber-400">
                  <UIcon v-for="star in review.Rating" :key="star" name="i-lucide-star" class="w-4 h-4 fill-amber-400" />
                </div>
                <p class="text-gray-700 italic text-sm sm:text-base leading-relaxed">
                  "{{ review.Description }}"
                </p>
              </div>
              <div class="flex items-center justify-between pt-6 mt-6 border-t border-gray-50">
                <div class="flex items-center space-x-3">
                  <img 
                    :src="review.ProfilePicture" 
                    :alt="review.Name"
                    class="w-10 h-10 rounded-full object-cover border border-gray-100"
                    loading="lazy"
                  />
                  <div>
                    <h4 class="font-bold text-sm text-gray-900">{{ review.Name }}</h4>
                    <p class="text-xs text-gray-500">{{ review.When }}</p>
                  </div>
                </div>
                <span class="text-xs font-semibold text-gray-400">Google Review</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="contact" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Opening Hours -->
            <div class="lg:col-span-6 space-y-8">
              <div>
                <span class="text-pink-600 text-sm font-semibold tracking-wider uppercase">Schedule</span>
                <h2 class="font-serif text-3xl font-bold tracking-tight text-gray-900 mt-2">
                  Opening Hours
                </h2>
                <p class="text-gray-600 text-sm mt-2">
                  We are open 7 days a week to serve you at your convenience.
                </p>
              </div>

              <div class="bg-gray-50 rounded-2xl p-6 sm:p-8 border border-gray-100 space-y-4">
                <div 
                  v-for="(hours, day) in business.open_hours" 
                  :key="day"
                  class="flex items-center justify-between py-2 border-b border-gray-200/60 last:border-b-0 text-sm"
                >
                  <span class="font-medium text-gray-900">{{ day }}</span>
                  <span class="text-pink-600 font-semibold">{{ hours[0] }}</span>
                </div>
              </div>
            </div>

            <!-- Location & Contact -->
            <div class="lg:col-span-6 space-y-8">
              <div>
                <span class="text-pink-600 text-sm font-semibold tracking-wider uppercase">Visit Us</span>
                <h2 class="font-serif text-3xl font-bold tracking-tight text-gray-900 mt-2">
                  Location & Contact
                </h2>
                <p class="text-gray-600 text-sm mt-2">
                  Drop by our salon in G-13 or reach out to us by phone to book your appointment.
                </p>
              </div>

              <div class="bg-gray-50 rounded-2xl p-6 sm:p-8 border border-gray-100 space-y-6">
                <div class="flex items-start space-x-4">
                  <div class="w-10 h-10 rounded-xl bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900 text-base">Address</h3>
                    <p class="text-gray-600 text-sm mt-1 leading-relaxed">{{ business.address }}</p>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="w-10 h-10 rounded-xl bg-pink-100 text-pink-600 flex items-center justify-center flex-shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-gray-900 text-base">Phone Number</h3>
                    <a :href="`tel:${business.phone}`" class="text-pink-600 hover:text-pink-700 text-sm font-semibold mt-1 block">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="pt-4 flex flex-col sm:flex-row gap-4">
                  <a 
                    :href="`tel:${business.phone}`"
                    class="flex-1 inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-sm font-medium text-white bg-pink-600 hover:bg-pink-700 shadow-sm transition-colors"
                  >
                    <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                    Call Now
                  </a>
                  <a 
                    :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(business.address)}`"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex-1 inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-sm font-medium text-gray-700 bg-white hover:bg-gray-100 border border-gray-200 shadow-sm transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="w-4 h-4 mr-2" />
                    Get Directions
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-gray-900 text-gray-400 py-16 border-t border-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
            
            <div class="md:col-span-2 space-y-4">
              <div class="flex items-center space-x-3">
                <div class="w-10 h-10 rounded-full bg-pink-600 flex items-center justify-center text-white font-bold text-lg">
                  G
                </div>
                <span class="font-serif text-xl font-bold text-white">{{ business.title }}</span>
              </div>
              <p class="text-sm text-gray-400 max-w-sm leading-relaxed">
                Islamabad's trusted beauty destination offering expert hair styling, refreshing facials, and premium nail care services under the personal supervision of Sonia Imran.
              </p>
            </div>

            <div class="space-y-4">
              <h3 class="text-white font-bold text-sm tracking-wider uppercase">Quick Links</h3>
              <ul class="space-y-2 text-sm">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
                <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
                <li><a href="#contact" class="hover:text-white transition-colors">Contact & Hours</a></li>
              </ul>
            </div>

            <div class="space-y-4">
              <h3 class="text-white font-bold text-sm tracking-wider uppercase">Contact Information</h3>
              <p class="text-sm text-gray-400 leading-relaxed">{{ business.address }}</p>
              <p class="text-sm text-pink-400 font-semibold">{{ business.phone }}</p>
            </div>

          </div>

          <div class="pt-8 border-t border-gray-800 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500">
            <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
            <p class="mt-4 sm:mt-0">Powered by Nuxt & Tailwind CSS</p>
          </div>
        </div>
      </footer>

    </div>
  </UApp>
</template>
