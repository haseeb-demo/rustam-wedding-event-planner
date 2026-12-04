<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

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

const business = {
  title: "Rustam Wedding & Event planner",
  category: "Event planner",
  categories: ["Event planner"],
  address: "Shop#10,Flower Market, F-10 Markaz F 10/3 F-10, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "F-10 Markaz F 10/3 F-10",
    street: "Shop#10,Flower Market",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  phone: "+92 300 5067870",
  web_site: "",
  latitude: 33.695325,
  longitude: 73.0128998,
  review_count: 5,
  review_rating: 4.2,
  reviews_per_rating: { "1": 1, "2": 0, "3": 0, "4": 0, "5": 4 },
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcOB-tc1wkt_j1kf_bzCjrbYehQOICsmx2E-k_F39zTi2asLnsmMqc_0XdfXGPrBcxyJ5THWeST2GQ_nKPfRp0xP4L2hYRfI8jLnLgZSCipVy_VZcHFPdB-npNjk38BbnNmefeb=w426-h240-k-no",
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  user_reviews: [
    {
      Name: "Asad Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjX3X22Tg7s48pXdd2gn4Rrw65WnU4j-B9IkayTfvy1ooVwzAILNdw=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Very cooperative professional and creative members",
      published_at: "2022-06-17T12:08:40.914269Z"
    },
    {
      Name: "Hafiz Suraish",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI0E6AruTH6qLl3aE9kJmv04RF4XhyI4R5Sl2Bk3QDdBZoQeg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Great work and professional",
      published_at: "2022-07-21T12:06:06.185483Z"
    },
    {
      Name: "Bilal Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJpJLJyPnOCl1cp1tDmPqRaAyzVKCbnJUo_w8a1wIkc9tXdAg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Great work",
      published_at: "2022-08-15T05:24:01.434824Z"
    },
    {
      Name: "Sulman Sulmankhan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLiUk5333dyc_tXrnK21_FIVdLRwmcGXQk90gLnlW9J3iHc_Q=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Salman Khan",
      published_at: "2026-11-03T23:43:46.517909Z"
    },
    {
      Name: "Obaidabbasi Abbasi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJN6GTwNQKhvAsE_6P1Ij76TzmBzsd9zQ3CAdrcWyyj1Q_vLQ=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "",
      published_at: "2024-09-28T17:12:59.027875Z"
    }
  ]
}

const brandColors = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#134e4a'
}

const mobileMenuOpen = ref(false)
const currentDay = ref<string | null>(null)

onMounted(() => {
  try {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
  } catch {
    currentDay.value = null
  }
})

const cleanAddress = computed(() => {
  const p = business.complete_address
  const parts = [p.street, p.borough, p.city, p.postal_code].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address
})

const telHref = computed(() => `tel:${business.phone.replace(/[^\+\d]/g, '')}`)
const directionsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`)
const mapEmbedUrl = computed(() => `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`)

const validReviews = computed(() => business.user_reviews.filter(r => r.Description && r.Description.trim().length > 0))

const formattedHours = computed(() => {
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return order.map(day => ({
    day,
    times: business.open_hours[day as keyof typeof business.open_hours] || ['Closed']
  }))
})

const expandedReviews = ref<Record<number, boolean>>({})
const toggleReview = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional event planning services in F-10 Markaz, Islamabad. Rated 4.2 out of 5 stars by clients for weddings and special events.`
})
</script>

<template>
  <div :style="brandColors" class="min-h-screen bg-stone-50 text-stone-900 font-sans selection:bg-(--brand) selection:text-white">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand)">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-xl sm:text-2xl font-medium tracking-tight text-stone-900">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center space-x-4">
          <a :href="telHref" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-full text-sm font-medium bg-(--brand-soft) text-(--brand-ink) hover:bg-(--brand)/20 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>
          <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-map-pin" class="size-4" />
            <span>Get Directions</span>
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          type="button" 
          class="md:hidden p-2 rounded-lg text-stone-600 hover:text-stone-900 hover:bg-stone-100"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium">Hours</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-stone-700 font-medium">Contact</a>
        <div class="pt-2 flex flex-col gap-2">
          <a :href="telHref" class="w-full text-center py-2.5 rounded-lg font-medium bg-(--brand-soft) text-(--brand-ink)">Call Now</a>
          <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full text-center py-2.5 rounded-lg font-medium text-white bg-(--brand)">Get Directions</a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-stone-900 text-white">
        <div class="absolute inset-0 opacity-45 mix-blend-overlay">
          <img 
            :src="business.thumbnail" 
            :alt="`${business.title} – ${business.category}`" 
            class="w-full h-full object-cover"
            width="1200"
            height="630"
            decoding="async"
            fetchpriority="high"
          />
        </div>
        <div class="absolute inset-0 bg-gradient-to-t from-stone-950 via-stone-950/70 to-transparent"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white/10 backdrop-blur-md border border-white/20 text-stone-200 text-xs sm:text-sm font-medium mb-6">
              <UIcon name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
              <span>{{ business.review_rating }} out of 5 · {{ business.review_count }} Google Reviews</span>
            </div>
            
            <h1 class="font-serif text-4xl sm:text-6xl lg:text-7xl font-normal tracking-tight text-white mb-6 text-balance">
              {{ business.title }}
            </h1>
            
            <p class="text-lg sm:text-xl text-stone-300 font-light mb-8 max-w-2xl leading-relaxed text-pretty">
              Professional event planning and cooperative coordination services located in F-10 Markaz, Islamabad. Bringing creativity and dedication to your weddings and special occasions.
            </p>

            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
              <a :href="telHref" class="inline-flex items-center justify-center gap-2 px-8 py-4 rounded-full text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-lg">
                <UIcon name="i-lucide-phone" class="size-5" />
                <span>Call {{ business.phone }}</span>
              </a>
              <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-8 py-4 rounded-full text-base font-medium text-stone-900 bg-white hover:bg-stone-100 transition-all">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                <span>Get Directions</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-white border-b border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-stone-100 [&:not(:first-child)]:border-l md:[&:not(:first-child)]:border-l-0">
            <div class="px-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Category</p>
              <p class="text-base sm:text-lg font-semibold text-stone-900">{{ business.category }}</p>
            </div>
            <div class="px-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Rating</p>
              <div class="inline-flex items-center gap-1 font-semibold text-stone-900 text-base sm:text-lg">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                <span>{{ business.review_rating }} / 5.0</span>
              </div>
            </div>
            <div class="px-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Location</p>
              <p class="text-base sm:text-lg font-semibold text-stone-900 truncate">Islamabad</p>
            </div>
            <div class="px-2">
              <p class="text-xs uppercase tracking-wider text-stone-500 font-medium mb-1">Availability</p>
              <p class="text-base sm:text-lg font-semibold text-emerald-700">Open 24 Hours</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">About the Planner</span>
              <h2 class="font-serif text-3xl sm:text-4xl text-stone-900 tracking-tight text-balance">
                Cooperative, professional, and creative event coordination in Islamabad
              </h2>
              <p class="text-stone-600 leading-relaxed text-base">
                Rustam Wedding & Event planner operates out of Shop #10 in the Flower Market, F-10 Markaz, Islamabad. Known for professional execution and cooperative planning, our team works closely with clients to deliver memorable weddings and special events.
              </p>
              <div class="pt-4 border-t border-stone-200 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-medium text-stone-900">Professional Team</h3>
                    <p class="text-sm text-stone-500">Experienced coordination</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-medium text-stone-900">Central Location</h3>
                    <p class="text-sm text-stone-500">F-10 Markaz Flower Market</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="relative rounded-2xl overflow-hidden shadow-xl bg-white p-2 border border-stone-200">
                <img 
                  :src="business.thumbnail" 
                  alt="Rustam Wedding & Event planner thumbnail" 
                  class="w-full h-80 sm:h-96 object-cover rounded-xl"
                  width="426"
                  height="240"
                  loading="lazy"
                  decoding="async"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Core Offerings</span>
            <h2 class="font-serif text-3xl sm:text-4xl text-stone-900 mt-2 mb-4">Event Planning Services</h2>
            <p class="text-stone-600">Specialized planning tailored to your celebration requirements.</p>
          </div>

          <div class="max-w-xl mx-auto bg-stone-50 border border-stone-200 rounded-2xl p-8 shadow-xs text-center">
            <div class="inline-flex p-3 rounded-xl bg-(--brand-soft) text-(--brand) mb-6">
              <UIcon name="i-lucide-star" class="size-8" />
            </div>
            <h3 class="text-xl font-semibold text-stone-900 mb-2">Wedding & Event Planning</h3>
            <p class="text-stone-600 mb-6 text-sm leading-relaxed">
              Comprehensive event planning services in Islamabad, noted by clients for creativity, professionalism, and cooperative support throughout your event journey.
            </p>
            <a :href="telHref" class="inline-flex items-center justify-center gap-2 w-full py-3 px-4 rounded-xl font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Inquire by Phone</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Client Feedback</span>
            <h2 class="font-serif text-3xl sm:text-4xl text-stone-900 mt-2 mb-4">Why Clients Recommend Us</h2>
            <p class="text-stone-600">Reflected directly in reviews shared by our clients on Google.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-1 text-amber-500 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <p class="text-stone-700 italic text-sm leading-relaxed mb-6">
                  "Very cooperative professional and creative members"
                </p>
              </div>
              <p class="text-xs font-semibold text-stone-900">— Asad Khan</p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-1 text-amber-500 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <p class="text-stone-700 italic text-sm leading-relaxed mb-6">
                  "Great work and professional"
                </p>
              </div>
              <p class="text-xs font-semibold text-stone-900">— Hafiz Suraish</p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-1 text-amber-500 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <p class="text-stone-700 italic text-sm leading-relaxed mb-6">
                  "Great work"
                </p>
              </div>
              <p class="text-xs font-semibold text-stone-900">— Bilal Khan</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">
            <div class="lg:col-span-4 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Verified Ratings</span>
              <h2 class="font-serif text-3xl sm:text-4xl text-stone-900 tracking-tight">Client Reviews</h2>
              <div class="flex items-center gap-4">
                <span class="text-5xl font-bold text-stone-900">{{ business.review_rating }}</span>
                <div>
                  <div class="flex items-center gap-1 text-amber-500 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <p class="text-sm text-stone-500">Based on {{ business.review_count }} Google reviews</p>
                </div>
              </div>

              <div class="space-y-2 pt-4 border-t border-stone-200">
                <div v-for="(count, stars) in business.reviews_per_rating" :key="stars" class="flex items-center gap-3 text-sm">
                  <span class="w-12 text-stone-600 font-medium">{{ stars }} star</span>
                  <div class="flex-1 h-2.5 bg-stone-100 rounded-full overflow-hidden">
                    <div 
                      class="h-full bg-amber-500 rounded-full"
                      :style="{ width: `${(Number(count) / business.review_count) * 100}%` }"
                    ></div>
                  </div>
                  <span class="w-6 text-right text-stone-500 font-medium">{{ count }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-8 space-y-6">
              <div class="flex items-center justify-between pb-4 border-b border-stone-200">
                <h3 class="text-lg font-semibold text-stone-900">Selected Reviews</h3>
                <span class="text-xs text-stone-500">From Google Business Profile</span>
              </div>

              <div class="space-y-6">
                <div v-for="(rev, idx) in validReviews" :key="idx" class="p-6 rounded-2xl bg-stone-50 border border-stone-200 space-y-4">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <img 
                        :src="rev.ProfilePicture" 
                        :alt="rev.Name" 
                        class="size-10 rounded-full object-cover bg-stone-200"
                        width="40"
                        height="40"
                        loading="lazy"
                        decoding="async"
                        @error="(e: Event) => { const target = e.target as HTMLImageElement; if (target) target.style.display = 'none'; }"
                      />
                      <div>
                        <h4 class="font-medium text-stone-900 text-sm">{{ rev.Name }}</h4>
                        <div class="flex items-center gap-1 text-amber-500">
                          <UIcon v-for="i in rev.Rating" :key="i" name="i-lucide-star" class="size-3 fill-amber-500" />
                        </div>
                      </div>
                    </div>
                    <span class="text-xs text-stone-400">Verified Google Review</span>
                  </div>
                  
                  <p class="text-stone-700 text-sm leading-relaxed whitespace-pre-line">
                    "{{ rev.Description }}"
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Schedule</span>
            <h2 class="font-serif text-3xl sm:text-4xl text-stone-900 mt-2 mb-4">Opening Hours</h2>
            <p class="text-stone-600">Available to coordinate your events around the clock.</p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200 shadow-xs overflow-hidden">
            <div class="divide-y divide-stone-100">
              <div 
                v-for="item in formattedHours" 
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between text-sm transition-colors"
                :class="{ 'bg-(--brand-soft)/60 font-medium': currentDay === item.day }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-stone-900">{{ item.day }}</span>
                  <span v-if="currentDay === item.day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white">Today</span>
                </div>
                <span class="text-stone-600 font-medium">
                  {{ item.times.join(', ') }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Map -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center mb-16">
            <span class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Location</span>
            <h2 class="font-serif text-3xl sm:text-4xl text-stone-900 mt-2 mb-4">Visit Our Office</h2>
            <p class="text-stone-600">Drop by our shop in the Flower Market in Islamabad.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-8">
              <div class="flex items-start gap-4">
                <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <div>
                  <h3 class="font-semibold text-stone-900 mb-1">Address</h3>
                  <p class="text-stone-600 text-sm leading-relaxed">{{ cleanAddress }}</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="p-3 rounded-xl bg-(--brand-soft) text-(--brand) shrink-0">
                  <UIcon name="i-lucide-phone" class="size-6" />
                </div>
                <div>
                  <h3 class="font-semibold text-stone-900 mb-1">Phone</h3>
                  <a :href="telHref" class="text-stone-600 hover:text-(--brand) text-sm transition-colors">{{ business.phone }}</a>
                </div>
              </div>

              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a :href="telHref" class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-full text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call Now</span>
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-full text-sm font-medium text-stone-700 bg-stone-100 hover:bg-stone-200 transition-colors">
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-stone-200 shadow-md h-96">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="md:col-span-2 space-y-4">
            <h3 class="font-serif text-xl font-medium text-white">{{ business.title }}</h3>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Professional event planning and wedding coordination services in Islamabad, Pakistan.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-stone-200">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-stone-200">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li><a :href="telHref" class="hover:text-white transition-colors">{{ business.phone }}</a></li>
              <li class="text-stone-400">{{ cleanAddress }}</li>
              <li>
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-(--brand-soft) hover:underline">
                  <span>View on Google Maps</span>
                  <UIcon name="i-lucide-globe" class="size-3.5" />
                </a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Powered by local professional service excellence.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
</script>
