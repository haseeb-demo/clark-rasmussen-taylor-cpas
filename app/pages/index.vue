<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

useSeoMeta({
  title: 'Clark Rasmussen Taylor, CPAs | Certified Public Accountant in West Jordan',
  description: 'Expert certified public accountants and tax preparation services in West Jordan, UT. Professional bookkeeping, business consulting, and financial planning.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Clark Rasmussen Taylor, CPAs | Certified Public Accountant',
  twitterDescription: 'Expert certified public accountants and tax preparation services in West Jordan, UT.'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: 'Clark Rasmussen Taylor, CPAs',
    image: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcikUQFFhK3yr86OMcAbDfnpcJybxXPqla1eoaf-d62fzCqg9WAijBCn7_-bH9PrBLdMANsnBilbS2w-VjH6dTgA8JuOMfmddN4-ANIP3BFSrOkG726KCpdMTXqexPn-pfmnFY=w1200-k-no',
    telephone: '(801) 871-5661',
    address: {
      streetAddress: '3865 South Wasatch Boulevard Ste 100',
      addressLocality: 'West Jordan',
      addressRegion: 'UT',
      postalCode: '84088',
      addressCountry: 'US'
    },
    geo: {
      latitude: 40.591566,
      longitude: -111.936777
    },
    url: 'https://www.google.com/maps/place/Clark+Rasmussen+Taylor,+CPAs/data=!4m7!3m6!1s0x8752863cbcc52847:0xab0f2d24ded465ef!8m2!3d40.591566!4d-111.936777!16s%2Fg%2F11b706wqdc!19sChIJRyjFvDyGUocR72XU3iQtD6s',
    aggregateRating: {
      ratingValue: 5,
      reviewCount: 8
    }
  })
])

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
  title: 'Clark Rasmussen Taylor, CPAs',
  category: 'Certified public accountant',
  categories: [
    'Certified public accountant',
    'Accountant',
    'Bookkeeping service',
    'Business management consultant',
    'Financial planner',
    'Tax preparation',
    'Tax preparation service'
  ],
  address: '3865 South Wasatch Boulevard Ste 100, West Jordan, UT 84088',
  complete_address: {
    street: '3865 South Wasatch Boulevard Ste 100',
    city: 'West Jordan',
    state: 'Utah',
    postal_code: '84088',
    country: 'US'
  },
  phone: '(801) 871-5661',
  latitude: 40.591566,
  longitude: -111.936777,
  timezone: 'America/Denver',
  review_count: 8,
  review_rating: 5,
  reviews_per_rating: { '1': 0, '2': 0, '3': 0, '4': 0, '5': 8 },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLcikUQFFhK3yr86OMcAbDfnpcJybxXPqla1eoaf-d62fzCqg9WAijBCn7_-bH9PrBLdMANsnBilbS2w-VjH6dTgA8JuOMfmddN4-ANIP3BFSrOkG726KCpdMTXqexPn-pfmnFY=w568-h240-k-no',
  link: 'https://www.google.com/maps/place/Clark+Rasmussen+Taylor,+CPAs/data=!4m7!3m6!1s0x8752863cbcc52847:0xab0f2d24ded465ef!8m2!3d40.591566!4d-111.936777!16s%2Fg%2F11b706wqdc!19sChIJRyjFvDyGUocR72XU3iQtD6s',
  open_hours: {
    Monday: ['9 AM–5 PM'],
    Tuesday: ['9 AM–5 PM'],
    Wednesday: ['9 AM–5 PM'],
    Thursday: ['9 AM–5 PM'],
    Friday: ['9 AM–5 PM'],
    Saturday: ['Closed'],
    Sunday: ['Closed']
  },
  about: [
    {
      id: 'accessibility',
      name: 'Accessibility',
      options: [
        { name: 'Wheelchair accessible entrance', enabled: true },
        { name: 'Wheelchair accessible parking lot', enabled: true },
        { name: 'Wheelchair accessible restroom', enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: 'Jon Hunt',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLLDVKQkSQjkC2d9HIm9M2-quRNlHwVK_jQKnRQ9b2rgNB_vw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Merrill does our taxes every year and makes the process so smooth, easy, and financially beneficial. He is very educated and experienced and does everything possible to save us as much as he can. If we have a difficult question, he is organized and has a handbook he goes to and retrieves the answer in seconds. I highly recommend using him and his group.',
      published_at: '2018-03-30T21:29:05.893Z'
    },
    {
      Name: 'Skylar Blue Denison',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjVyjF1k2FIorDqTgHVgogUGuGED13FYBU9UUNbDXnRVIROi_Kro=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I’ve had such a pleasure working with Merrill Taylor on my business taxes. Being an owner of a small business I have been so grateful to have such an honest accountant who also helps guide on the smartest financial choices for my future. So glad my business associate referred him to me!',
      published_at: '2018-03-30T21:20:20.904Z'
    },
    {
      Name: 'Kirt Whitehead',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIUiOL7nXoA0azFd_LZ8PAbcXx7_lgbcEvs8OPbuIYpj5W4PA=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'I switched to Clark Rasmussen Taylor a few years ago after my previous accountant seriously messed up my taxes. Julie (Clark) corrected my previous CPA\'s errors quickly and at a very reasonable price; I\'ve used them ever since. My taxes have always been done quickly and accurately. I haven\'t had a single tax issue since I switched (6 years ago). My dad referred me to them, they have handled my dads business and personal taxes for years. I refer them any time I have the opportunity.',
      published_at: '2017-03-03T00:40:34.214Z'
    },
    {
      Name: 'clark brinton',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWq5iVFzbKO2VdShRQIhxXgXux5f40rD7Ks5d_kOQKL0Ig7PxeP=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Working with Shawna Rasmussen, CPA, for the last several years has been awesome. I had a complex mess left for her to sort out in my businesses from a previous CPA which she handled with no headaches for me. She is smart, straightforward, very knowledgeable on tax code and incredibly responsive. Highly recommended!',
      published_at: '2018-03-26T17:19:10.211Z'
    },
    {
      Name: 'Dr Brad Shaw',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjU2K0f8Rl65Hrg0RisYNYBasLwLGYoYWq8ZMVzNc85v1zb5dgA=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Merrill Taylor is an awesome accountant! He prepared my taxes quickly and efficiently and helped me know how to improve my business bookkeeping to be better prepared in the future!',
      published_at: '2016-01-29T23:58:14.362Z'
    }
  ]
}

const brandStyles = {
  '--brand': '#0f766e',
  '--brand-dark': '#115e59',
  '--brand-soft': '#f0fdfa',
  '--brand-ink': '#134e4a'
} as const

const mobileMenuOpen = ref(false)
const currentDay = ref<string | null>(null)

onMounted(() => {
  try {
    currentDay.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
  } catch {
    currentDay.value = null
  }
})

const cleanAddress = computed(() => {
  const ca = business.complete_address
  if (ca && ca.street && ca.city) {
    return `${ca.street}, ${ca.city}, ${ca.state} ${ca.postal_code}`
  }
  return business.address.replace(/[|]/g, '').trim()
})

const directionsUrl = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
})

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const todayHours = computed(() => {
  if (!currentDay.value) return null
  return business.open_hours[currentDay.value as keyof typeof business.open_hours] || null
})

const ratingPercentages = computed(() => {
  const total = business.review_count || 1
  const per = business.reviews_per_rating
  return {
    5: Math.round(((per['5'] || 0) / total) * 100),
    4: Math.round(((per['4'] || 0) / total) * 100),
    3: Math.round(((per['3'] || 0) / total) * 100),
    2: Math.round(((per['2'] || 0) / total) * 100),
    1: Math.round(((per['1'] || 0) / total) * 100)
  }
})

const accessibilityOptions = computed(() => {
  const accGroup = business.about.find(g => g.id === 'accessibility')
  if (!accGroup) return []
  return accGroup.options.filter(o => o.enabled).map(o => o.name)
})

function formatDate(isoString: string) {
  try {
    const d = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

function getInitials(name: string) {
  return name
    .split(' ')
    .map(n => n[0])
    .join('')
    .substring(0, 2)
    .toUpperCase()
}

function handleImageError(e: Event) {
  const target = e.target as HTMLElement
  const container = target.closest('div')
  if (container) {
    container.style.display = 'none'
  } else {
    target.style.display = 'none'
  }
}
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-white text-gray-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-gray-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-lg sm:text-xl font-semibold tracking-tight text-gray-900 hover:text-(--brand) transition-colors">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-gray-900 transition-colors">About</a>
          <a href="#services" class="hover:text-gray-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-gray-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-gray-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-gray-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="telLink" class="inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-xs text-(--brand-ink) bg-(--brand-soft) hover:bg-teal-100 transition-colors motion-reduce:transition-none">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            {{ business.phone }}
          </a>
          <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none shadow-xs">
            Get Directions
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 text-gray-700 hover:text-gray-900 focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-gray-100 px-4 pt-2 pb-6 space-y-3">
        <a href="#about" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">About</a>
        <a href="#services" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Services</a>
        <a href="#reviews" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Reviews</a>
        <a href="#hours" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Hours</a>
        <a href="#contact" @click="mobileMenuOpen = false" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a :href="telLink" class="w-full inline-flex items-center justify-center px-4 py-3 text-sm font-medium rounded-xs text-(--brand-ink) bg-(--brand-soft)">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            {{ business.phone }}
          </a>
          <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full inline-flex items-center justify-center px-4 py-3 text-sm font-medium rounded-xs text-white bg-(--brand)">
            Get Directions
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative py-20 sm:py-32 bg-gray-50 border-b border-gray-100 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-xs bg-(--brand-soft) text-(--brand-ink) text-sm font-medium">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" aria-hidden="true" />
                <span>{{ business.review_rating }}.0 Rating on Google · {{ business.review_count }} Verified Reviews</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold tracking-tight text-gray-900 text-balance">
                {{ business.title }}
              </h1>
              <p class="text-lg sm:text-xl text-gray-600 font-normal leading-relaxed text-pretty">
                Professional certified public accountants, bookkeeping specialists, and tax preparation experts serving West Jordan, Utah and surrounding areas.
              </p>
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium rounded-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none shadow-sm">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2" aria-hidden="true" />
                  Visit Office & Directions
                </a>
                <a :href="telLink" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium rounded-xs text-gray-800 bg-white border border-gray-300 hover:bg-gray-50 transition-colors motion-reduce:transition-none">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2 text-gray-500" aria-hidden="true" />
                  Call {{ business.phone }}
                </a>
              </div>
            </div>
            <div class="lg:col-span-5">
              <div class="relative rounded-xs overflow-hidden shadow-xl border border-gray-200 bg-white p-2">
                <img 
                  :src="business.thumbnail" 
                  :alt="`${business.title} – ${business.category}`"
                  width="568"
                  height="240"
                  class="w-full h-auto object-cover rounded-xs"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                />
                <div class="p-4 bg-white">
                  <p class="text-sm font-medium text-gray-900">{{ business.complete_address.city }}, {{ business.complete_address.state }}</p>
                  <p class="text-xs text-gray-500 mt-1">{{ business.category }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-gray-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="space-y-1">
              <span class="text-xs font-medium uppercase tracking-wider text-gray-400">Rating</span>
              <div class="flex items-center justify-center md:justify-start gap-1 text-gray-900 font-semibold text-lg">
                <UIcon name="i-lucide-star" class="w-5 h-5 text-amber-500 fill-amber-500" aria-hidden="true" />
                <span>5.0 / 5.0</span>
              </div>
            </div>
            <div class="space-y-1">
              <span class="text-xs font-medium uppercase tracking-wider text-gray-400">Reviews</span>
              <p class="text-lg font-semibold text-gray-900">{{ business.review_count }} Google Reviews</p>
            </div>
            <div class="space-y-1">
              <span class="text-xs font-medium uppercase tracking-wider text-gray-400">Specialty</span>
              <p class="text-lg font-semibold text-gray-900 truncate">{{ business.category }}</p>
            </div>
            <div class="space-y-1">
              <span class="text-xs font-medium uppercase tracking-wider text-gray-400">Location</span>
              <p class="text-lg font-semibold text-gray-900 truncate">{{ business.complete_address.city }}, {{ business.complete_address.state }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              Trusted Financial & Tax Professionals
            </h2>
            <p class="text-lg text-gray-600 leading-relaxed">
              Clark Rasmussen Taylor, CPAs provides rigorous, reliable accounting, bookkeeping, and tax preparation services. Clients consistently highlight meticulous organization, deep tax code knowledge, and a strong commitment to maximizing financial outcomes.
            </p>
          </div>

          <div v-if="accessibilityOptions.length > 0" class="max-w-3xl mx-auto bg-gray-50 border border-gray-100 rounded-xs p-6 sm:p-8">
            <h3 class="text-sm font-semibold text-gray-900 uppercase tracking-wider mb-4 flex items-center gap-2">
              <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-(--brand)" aria-hidden="true" />
              Office Accessibility
            </h3>
            <ul class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm text-gray-700">
              <li v-for="(opt, idx) in accessibilityOptions" :key="idx" class="flex items-center gap-2">
                <div class="w-1.5 h-1.5 rounded-full bg-(--brand)" aria-hidden="true" />
                <span>{{ opt }}</span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 sm:py-28 bg-gray-50 border-t border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              Services & Expertise
            </h2>
            <p class="text-lg text-gray-600">
              Comprehensive financial solutions tailored for individuals and growing businesses.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(cat, idx) in business.categories" :key="idx" class="bg-white p-6 sm:p-8 rounded-xs border border-gray-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="w-10 h-10 rounded-xs bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-star" class="w-5 h-5" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-semibold text-gray-900 mb-2">{{ cat }}</h3>
                <p class="text-sm text-gray-600 leading-relaxed">
                  Professional guidance and structured execution for your {{ cat.toLowerCase() }} needs, backed by experienced CPAs.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-gray-100">
                <a :href="telLink" class="text-sm font-medium text-(--brand-ink) hover:text-(--brand) inline-flex items-center gap-1">
                  Inquire via phone <UIcon name="i-lucide-phone" class="w-3.5 h-3.5" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Review Themes -->
      <section class="py-20 sm:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              Why Clients Choose Our Team
            </h2>
            <p class="text-lg text-gray-600">
              Feedback from verified clients who rely on us year after year.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-gray-50 border border-gray-100 p-8 rounded-xs space-y-4 flex flex-col justify-between">
              <blockquote class="text-gray-700 text-sm italic leading-relaxed">
                "Merrill does our taxes every year and makes the process so smooth, easy, and financially beneficial. He is very educated and experienced..."
              </blockquote>
              <div class="text-xs font-semibold text-gray-900">— Jon Hunt, Google Review</div>
            </div>
            <div class="bg-gray-50 border border-gray-100 p-8 rounded-xs space-y-4 flex flex-col justify-between">
              <blockquote class="text-gray-700 text-sm italic leading-relaxed">
                "Being an owner of a small business I have been so grateful to have such an honest accountant who also helps guide on the smartest financial choices..."
              </blockquote>
              <div class="text-xs font-semibold text-gray-900">— Skylar Blue Denison, Google Review</div>
            </div>
            <div class="bg-gray-50 border border-gray-100 p-8 rounded-xs space-y-4 flex flex-col justify-between">
              <blockquote class="text-gray-700 text-sm italic leading-relaxed">
                "Working with Shawna Rasmussen, CPA, for the last several years has been awesome. She is smart, straightforward, very knowledgeable on tax code..."
              </blockquote>
              <div class="text-xs font-semibold text-gray-900">— clark brinton, Google Review</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 sm:py-28 bg-gray-50 border-t border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-4">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
                Client Feedback
              </h2>
              <p class="text-gray-600">
                All 8 reviews left by clients on Google are rated 5 out of 5 stars.
              </p>
              <div class="flex items-center gap-4 pt-4">
                <div class="text-5xl font-bold font-serif text-gray-900">5.0</div>
                <div>
                  <div class="flex items-center gap-1 text-amber-500 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-amber-500" aria-hidden="true" />
                  </div>
                  <p class="text-xs text-gray-500">Based on {{ business.review_count }} Google reviews</p>
                </div>
              </div>

              <!-- Distribution bars -->
              <div class="space-y-2 pt-4">
                <div v-for="(pct, stars) in ratingPercentages" :key="stars" class="flex items-center gap-3 text-sm">
                  <span class="w-8 text-right font-medium text-gray-600">{{ stars }}s</span>
                  <div class="flex-1 h-2 bg-gray-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-500 rounded-full" :style="{ width: `${pct}%` }"></div>
                  </div>
                  <span class="w-10 text-xs text-gray-500">{{ pct }}%</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div v-for="(review, index) in business.user_reviews" :key="index" class="bg-white p-6 sm:p-8 rounded-xs border border-gray-200 shadow-xs space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      :src="review.ProfilePicture" 
                      :alt="review.Name"
                      width="40"
                      height="40"
                      class="w-10 h-10 rounded-full object-cover bg-gray-100"
                      referrerpolicy="no-referrer"
                      @error="handleImageError"
                    />
                    <div>
                      <h3 class="text-sm font-semibold text-gray-900">{{ review.Name }}</h3>
                      <p class="text-xs text-gray-500">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500" aria-label="5 out of 5 stars">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" aria-hidden="true" />
                  </div>
                </div>
                <p class="text-sm text-gray-700 leading-relaxed whitespace-pre-line">{{ review.Description }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 sm:py-28 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
              Business Hours
            </h2>
            <p class="text-gray-600">
              Visit our office or call during our standard operating hours.
            </p>
          </div>

          <div class="bg-gray-50 border border-gray-200 rounded-xs overflow-hidden shadow-xs">
            <div v-for="(hoursList, day) in business.open_hours" :key="day" :class="['flex items-center justify-between px-6 py-4 border-b border-gray-100 last:border-0 text-sm', currentDay === day ? 'bg-(--brand-soft) font-medium text-(--brand-ink)' : 'text-gray-700']">
              <div class="flex items-center gap-2">
                <span>{{ day }}</span>
                <span v-if="currentDay === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white">Today</span>
              </div>
              <span class="font-medium">
                {{ hoursList.join(', ') }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Map -->
      <section class="py-20 sm:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
                Visit Our Office
              </h2>
              <p class="text-gray-600 leading-relaxed">
                Located conveniently in West Jordan, Utah. Stop by or reach out via phone to schedule a consultation with our experienced CPAs.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3 text-gray-700">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" aria-hidden="true" />
                  <span>{{ cleanAddress }}</span>
                </div>
                <div class="flex items-center gap-3 text-gray-700">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0" aria-hidden="true" />
                  <a :href="telLink" class="hover:underline">{{ business.phone }}</a>
                </div>
              </div>
              <div class="pt-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3.5 text-base font-medium rounded-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none shadow-sm">
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-xs overflow-hidden border border-gray-200 shadow-md bg-white h-96">
                <iframe
                  :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 sm:py-28 bg-white border-t border-gray-100">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold text-gray-900">
            Get in Touch
          </h2>
          <p class="text-lg text-gray-600">
            Have questions about tax preparation or bookkeeping? Give us a call or visit our office.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
            <a :href="telLink" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 text-base font-medium rounded-xs text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors motion-reduce:transition-none shadow-sm">
              <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" aria-hidden="true" />
              Call {{ business.phone }}
            </a>
            <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 text-base font-medium rounded-xs text-gray-800 bg-gray-100 hover:bg-gray-200 transition-colors motion-reduce:transition-none">
              <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-gray-500" aria-hidden="true" />
              View on Google Maps
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-16 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="md:col-span-2 space-y-4">
            <h3 class="text-white font-serif text-lg font-semibold">{{ business.title }}</h3>
            <p class="text-sm text-gray-400 max-w-sm leading-relaxed">
              Certified public accountants and business tax preparation specialists in West Jordan, Utah.
            </p>
          </div>
          <div class="space-y-4">
            <h4 class="text-white text-sm font-semibold uppercase tracking-wider">Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>
          <div class="space-y-4">
            <h4 class="text-white text-sm font-semibold uppercase tracking-wider">Office</h4>
            <p class="text-sm leading-relaxed">{{ cleanAddress }}</p>
            <p class="text-sm"><a :href="telLink" class="hover:text-white transition-colors">{{ business.phone }}</a></p>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-800 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-gray-400 transition-colors">
            View Listing on Google Maps
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>
