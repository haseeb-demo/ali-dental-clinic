<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

// Mandatory Open Graph Images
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

const titleText = computed(() => {
  const name = cleanString(b.value?.title) || 'Ali Dental Clinic'
  const category = cleanString(b.value?.category) || 'Dentist'
  const city = cleanString(b.value?.complete_address?.city) || cleanString(b.value?.complete_address?.borough)
  return city ? `${name} | ${category} in ${city}` : `${name} | ${category}`
})

const descriptionText = computed(() => {
  const desc = cleanString(b.value?.description)
  if (desc) return desc
  const name = cleanString(b.value?.title) || 'Ali Dental Clinic'
  const cat = cleanString(b.value?.category) || 'dental clinic'
  const loc = cleanString(b.value?.complete_address?.borough) || cleanString(b.value?.complete_address?.city) || 'Karachi'
  return `Professional ${cat.toLowerCase()} services at ${name} in ${loc}. Providing quality dental care for patients.`
})

useSeoMeta({
  title: titleText,
  description: descriptionText,
  ogTitle: titleText,
  ogDescription: descriptionText,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: titleText,
  twitterDescription: descriptionText
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineWebPage({
    name: titleText
  }),
  defineWebSite({
    name: computed(() => cleanString(b.value?.title) || 'Ali Dental Clinic')
  }),
  defineLocalBusiness({
    name: computed(() => cleanString(b.value?.title) || 'Ali Dental Clinic'),
    image: computed(() => cleanString(b.value?.thumbnail)),
    telephone: computed(() => cleanString(b.value?.phone)),
    address: {
      '@type': 'PostalAddress',
      streetAddress: computed(() => cleanString(b.value?.complete_address?.street)),
      addressLocality: computed(() => cleanString(b.value?.complete_address?.city)),
      addressRegion: computed(() => cleanString(b.value?.complete_address?.state)),
      postalCode: computed(() => cleanString(b.value?.complete_address?.postal_code)),
      addressCountry: computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: computed(() => safeNumber(b.value?.latitude)),
      longitude: computed(() => safeNumber(b.value?.longitude || b.value?.longtitude))
    }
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

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

// State
const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const tz = cleanString(b.value?.timezone)
  try {
    const options: Intl.DateTimeFormatOptions = { weekday: 'long' }
    if (tz) options.timeZone = tz
    todayDayName.value = new Intl.DateTimeFormat('en-US', options).format(new Date())
  } catch {
    todayDayName.value = days[new Date().getDay()]
  }
})

// Gallery Images from main images and review images
const galleryImages = computed(() => {
  const imgs: string[] = []
  const mainImgs = safeArray<string>(b.value?.images)
  for (const img of mainImgs) {
    const clean = cleanString(img)
    if (clean && !imgs.includes(clean)) imgs.push(clean)
  }
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !imgs.includes(thumb)) imgs.unshift(thumb)

  const reviews = safeArray<any>(b.value?.user_reviews)
  for (const rev of reviews) {
    const revImgs = safeArray<string>(rev?.Images)
    for (const ri of revImgs) {
      const clean = cleanString(ri)
      if (clean && !imgs.includes(clean)) imgs.push(clean)
    }
  }
  return imgs.slice(0, 9)
})

// Reviews
const allReviews = computed(() => {
  const r1 = safeArray<any>(b.value?.user_reviews)
  const r2 = safeArray<any>(b.value?.user_reviews_extended)
  const map = new Map<string, any>()
  for (const r of [...r1, ...r2]) {
    const id = cleanString(r?.review_id || r?.Name + r?.published_at)
    if (id && !map.has(id)) {
      const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
      if (text) map.set(id, { ...r, cleanedText: text })
    }
  }
  return Array.from(map.values()).slice(0, 6)
})

// FAQ items
const faqItems = computed(() => {
  const items = []
  const phone = cleanString(b.value?.phone)
  const address = cleanString(b.value?.address)
  const hours = b.value?.open_hours

  if (phone) {
    items.push({
      q: 'How can I schedule an appointment or contact the clinic?',
      a: `You can reach Ali Dental Clinic directly by calling ${phone} or by filling out our online contact form.`
    })
  }

  if (hours) {
    items.push({
      q: 'What are the clinic opening hours?',
      a: 'We are open Monday through Saturday evenings from 7:00 PM to 11:00 PM. We are closed on Fridays.'
    })
  }

  if (address) {
    items.push({
      q: 'Where is Ali Dental Clinic located?',
      a: `Our clinic is located at ${address}.`
    })
  }

  items.push({
    q: 'What types of dental treatments are available?',
    a: 'We offer professional dental care services including root canal procedures, crowns, and general checkups tailored to your dental health needs.'
  })

  items.push({
    q: 'Do I need to book in advance?',
    a: 'Booking ahead by phone or via our contact form is recommended to secure your preferred time slot.'
  })

  return items
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  formStatus.value = 'idle'
  formMessage.value = ''

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const phone = cleanString(form.value.phone)
  const message = cleanString(form.value.message)
  const honeypot = cleanString(form.value.website)

  if (honeypot) {
    // Silently handle spam bot
    formStatus.value = 'success'
    formMessage.value = 'Your message has been received.'
    return
  }

  if (!name || name.length > 100) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid name (maximum 100 characters).'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formStatus.value = 'error'
    formMessage.value = 'Please provide a valid email address.'
    return
  }

  if (phone && phone.length > 30) {
    formStatus.value = 'error'
    formMessage.value = 'Phone number is too long (maximum 30 characters).'
    return
  }

  if (!message || message.length > 2000) {
    formStatus.value = 'error'
    formMessage.value = 'Please enter a message (maximum 2000 characters).'
    return
  }

  formStatus.value = 'sending'

  const businessEmail = cleanString(b.value?.emails?.[0]) || 'info@alidentalclinic.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${businessEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened with your message ready to send. If it did not, contact us directly at ${businessEmail}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = `Could not open email app. Please contact us directly at ${businessEmail}.`
  }
}

// Map URL
const mapEmbedUrl = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude || b.value?.longtitude)
  if (lat !== null && lng !== null) {
    return `https://maps.google.com/maps?q=${lat},${lng}&hl=en&z=15&output=embed`
  }
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(addr)}&hl=en&z=15&output=embed`
  }
  return ''
})

const mapExternalUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link) return link
  const addr = cleanString(b.value?.address)
  if (addr) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
  }
  return 'https://maps.google.com'
})
</script>

<template>
  <div class="min-h-dvh flex flex-col bg-white text-gray-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-700 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-xl shadow-xs">
            {{ cleanString(b?.title)?.[0] || 'A' }}
          </div>
          <div>
            <span class="font-bold text-lg text-gray-900 block leading-tight group-hover:text-(--brand) transition-colors">
              {{ cleanString(b?.title) || 'Ali Dental Clinic' }}
            </span>
            <span class="text-xs text-gray-500 font-medium tracking-wide uppercase">
              {{ cleanString(b?.category) || 'Dentist' }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#gallery" class="hover:text-(--brand) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden md:flex items-center gap-4">
          <template v-if="cleanString(b?.phone)">
            <a :href="`tel:${cleanString(b.phone)}`" class="inline-flex items-center gap-2 text-sm font-semibold text-gray-800 hover:text-(--brand) transition-colors">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>{{ cleanString(b.phone) }}</span>
            </a>
          </template>
          <a href="#contact" class="inline-flex items-center justify-center px-5 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:ring-offset-2">
            Contact Us
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-xl text-gray-700 hover:bg-gray-100 focus:outline-hidden focus:ring-2 focus:ring-teal-700"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle mobile menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a 
          href="#highlights" 
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Highlights
        </a>
        <a 
          href="#gallery" 
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Gallery
        </a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a 
          href="#hours" 
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Hours
        </a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a 
          href="#faq" 
          class="block py-2 text-base font-medium text-gray-800 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          FAQ
        </a>
        <div class="pt-4 border-t border-gray-100 flex flex-col gap-3">
          <template v-if="cleanString(b?.phone)">
            <a :href="`tel:${cleanString(b.phone)}`" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-gray-50 font-semibold text-gray-800">
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>{{ cleanString(b.phone) }}</span>
            </a>
          </template>
          <a 
            href="#contact" 
            class="flex items-center justify-center py-3 rounded-xl bg-(--brand) text-white font-semibold shadow-sm"
            @click="mobileMenuOpen = false"
          >
            Contact Us
          </a>
        </div>
      </div>
    </header>

    <main id="main-content" class="grow">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32 bg-(--brand-soft)/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase border border-teal-100">
                <UIcon name="i-lucide-shield-check" class="size-4 text-(--brand)" />
                <span>{{ cleanString(b?.category) || 'Professional Dental Care' }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight text-balance">
                {{ cleanString(b?.title) || 'Ali Dental Clinic' }}
              </h1>

              <p class="text-lg sm:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Providing skilled dental care and quality treatments in {{ cleanString(b?.complete_address?.borough) || cleanString(b?.complete_address?.city) || 'Karachi' }}. Dedicated to your oral health and comfortable patient experience.
              </p>

              <!-- Ratings Badge -->
              <div v-if="safeNumber(b?.review_rating)" class="flex flex-wrap items-center justify-center lg:justify-start gap-3 pt-2">
                <div class="flex items-center text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  </template>
                </div>
                <span class="text-sm font-bold text-gray-900">
                  {{ b.review_rating }} / 5.0
                </span>
                <span v-if="safeNumber(b?.review_count)" class="text-sm text-gray-500">
                  ({{ b.review_count }} verified patient reviews)
                </span>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <template v-if="cleanString(b?.phone)">
                  <a 
                    :href="`tel:${cleanString(b.phone)}`" 
                    class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:ring-offset-2"
                  >
                    <UIcon name="i-lucide-phone-call" class="size-5" />
                    <span>Call Now</span>
                  </a>
                </template>
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-white hover:bg-gray-50 text-gray-800 font-semibold border border-gray-200 shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-mail" class="size-5 text-gray-500" />
                  <span>Send Enquiry</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-tr from-teal-200 to-teal-50 rounded-3xl blur-xl opacity-70"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-xl border border-gray-100 bg-white aspect-[4/3] sm:aspect-[1/1]">
                  <img 
                    v-if="cleanString(b?.thumbnail)"
                    :src="cleanString(b.thumbnail)" 
                    :alt="cleanString(b?.title) || 'Ali Dental Clinic'"
                    class="w-full h-full object-cover object-center"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-(--brand-soft) text-(--brand-ink) p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-4 text-(--brand)" />
                    <span class="font-bold text-xl">{{ cleanString(b?.title) || 'Ali Dental Clinic' }}</span>
                    <span class="text-sm opacity-80 mt-1">Professional Dental Care</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section id="highlights" class="py-12 bg-white border-y border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-2xl bg-gray-50 border border-gray-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <span class="text-2xl font-bold text-gray-900">
                {{ safeNumber(b?.review_rating) ? `${b.review_rating}/5` : '5.0' }}
              </span>
              <span class="text-xs text-gray-500 font-medium mt-1">Patient Rating</span>
            </div>

            <div class="p-4 rounded-2xl bg-gray-50 border border-gray-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <span class="text-base font-bold text-gray-900 truncate max-w-full px-2">
                {{ cleanString(b?.complete_address?.borough) || cleanString(b?.complete_address?.city) || 'Karachi' }}
              </span>
              <span class="text-xs text-gray-500 font-medium mt-1">Location</span>
            </div>

            <div class="p-4 rounded-2xl bg-gray-50 border border-gray-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <span class="text-sm font-bold text-gray-900">
                Evening Hours
              </span>
              <span class="text-xs text-gray-500 font-medium mt-1">7:00 PM – 11:00 PM</span>
            </div>

            <div class="p-4 rounded-2xl bg-gray-50 border border-gray-100 flex flex-col items-center justify-center">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-3">
                <UIcon name="i-lucide-stethoscope" class="size-5" />
              </div>
              <span class="text-sm font-bold text-gray-900">
                {{ cleanString(b?.category) || 'Dentist' }}
              </span>
              <span class="text-xs text-gray-500 font-medium mt-1">Specialty</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About The Practice
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
                Dedicated dental care focused on your comfort and oral health
              </h2>

              <p class="text-base text-gray-600 leading-relaxed">
                {{ cleanString(b?.description) || `Ali Dental Clinic is a professional dental practice located in ${cleanString(b?.complete_address?.borough) || cleanString(b?.complete_address?.city) || 'Karachi'}. We provide quality dental care, including skilled treatments such as root canal procedures and restorative dental crowns.` }}
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Skilled Professional Care</h3>
                    <p class="text-sm text-gray-500">Experienced dental attention for restorative and preventive procedures.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Patient-Centric Approach</h3>
                    <p class="text-sm text-gray-500">Focused on a reassuring experience and positive clinical outcomes.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900 text-sm">Convenient Evening Hours</h3>
                    <p class="text-sm text-gray-500">Open six days a week from 7:00 PM to 11:00 PM to fit your schedule.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gray-50 rounded-3xl p-8 border border-gray-100 shadow-sm space-y-6">
                <div class="flex items-center gap-4">
                  <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-heart-pulse" class="size-7" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold text-gray-900">Practice Information</h3>
                    <p class="text-sm text-gray-500">{{ cleanString(b?.category) || 'Dental Clinic' }} in {{ cleanString(b?.complete_address?.city) || 'Karachi' }}</p>
                  </div>
                </div>

                <div class="space-y-3 pt-2 text-sm">
                  <div class="flex justify-between py-2 border-b border-gray-200/60">
                    <span class="text-gray-500 font-medium">Status</span>
                    <span class="font-semibold text-emerald-600">Active & Welcoming Patients</span>
                  </div>
                  <div class="flex justify-between py-2 border-b border-gray-200/60">
                    <span class="text-gray-500 font-medium">Rating</span>
                    <span class="font-semibold text-gray-900">{{ safeNumber(b?.review_rating) || '5.0' }} / 5.0 ({{ safeNumber(b?.review_count) || 2 }} reviews)</span>
                  </div>
                  <div class="flex justify-between py-2 border-b border-gray-200/60">
                    <span class="text-gray-500 font-medium">Phone</span>
                    <span class="font-semibold text-gray-900">{{ cleanString(b?.phone) || 'Available upon request' }}</span>
                  </div>
                  <div class="flex justify-between py-2">
                    <span class="text-gray-500 font-medium">Address</span>
                    <span class="font-semibold text-gray-900 text-right max-w-xs truncate">{{ cleanString(b?.address) || 'Karachi, Pakistan' }}</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="inline-flex items-center px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Dental Services
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Comprehensive dental care for your family
            </h2>
            <p class="text-base text-gray-600">
              Professional treatments delivered with precision and attention to patient comfort.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-gray-900">Root Canal Procedures</h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                Skilled endodontic care designed to relieve pain, protect damaged teeth, and preserve your natural smile.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-gray-900">Dental Crowns</h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                Durable, custom-fitted crown placements to restore tooth strength, function, and aesthetic appearance.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-gray-900">General Dental Care</h3>
              <p class="text-sm text-gray-600 leading-relaxed">
                Routine oral checkups, consultations, and maintenance guidance to ensure long-term dental health.
              </p>
            </div>

          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 2" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="inline-flex items-center px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Gallery
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Clinic & Patient Photos
            </h2>
            <p class="text-base text-gray-600">
              A visual look at Ali Dental Clinic and patient-shared moments.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="relative rounded-2xl overflow-hidden shadow-sm border border-gray-100 aspect-[4/3] bg-gray-50 group"
            >
              <img 
                :src="img" 
                :alt="`Ali Dental Clinic photo ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="inline-flex items-center px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Why Choose Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              What our patients appreciate
            </h2>
            <p class="text-base text-gray-600">
              Based on verified patient reviews and clinical experience.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-gray-900">5-Star Patient Rating</h3>
              <p class="text-sm text-gray-600">
                Patients consistently report excellent experiences and satisfying outcomes with our dental care.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-gray-900">Skilled Dentist</h3>
              <p class="text-sm text-gray-600">
                Reviewers highlight top-notch care and professional skill during complex procedures like root canals.
              </p>
            </div>

            <div class="bg-white rounded-2xl p-8 border border-gray-100 shadow-sm space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-gray-900">Accessible Schedule</h3>
              <p class="text-sm text-gray-600">
                Evening hours from 7:00 PM to 11:00 PM make it convenient to schedule your dental visits.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready to care for your dental health?
          </h2>
          <p class="text-lg text-teal-100 max-w-2xl mx-auto">
            Contact Ali Dental Clinic today to speak with our team or schedule your appointment.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <template v-if="cleanString(b?.phone)">
              <a 
                :href="`tel:${cleanString(b.phone)}`" 
                class="inline-flex items-center gap-2 px-8 py-3.5 rounded-xl bg-white hover:bg-gray-100 text-(--brand-dark) font-bold shadow-md transition-all"
              >
                <UIcon name="i-lucide-phone" class="size-5" />
                <span>Call {{ cleanString(b.phone) }}</span>
              </a>
            </template>
            <a 
              href="#contact" 
              class="inline-flex items-center gap-2 px-8 py-3.5 rounded-xl bg-teal-900/40 hover:bg-teal-900/60 text-white font-bold border border-teal-400/30 shadow-md transition-all"
            >
              <UIcon name="i-lucide-mail" class="size-5" />
              <span>Send Enquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="inline-flex items-center px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Selected Reviews
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              What our patients say
            </h2>
            <p v-if="safeNumber(b?.review_count)" class="text-base text-gray-600">
              Rated {{ b.review_rating }} out of 5 stars based on {{ b.review_count }} verified patient reviews.
            </p>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(rev, idx) in allReviews" 
              :key="rev.review_id || idx"
              class="bg-gray-50 rounded-2xl p-8 border border-gray-100 shadow-sm flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="cleanString(rev?.ProfilePicture)"
                      :src="rev.ProfilePicture" 
                      :alt="rev?.Name || 'Patient'"
                      class="size-11 rounded-full object-cover border border-gray-200"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-11 rounded-full bg-(--brand-soft) text-(--brand) font-bold flex items-center justify-center text-sm">
                      {{ (cleanString(rev?.Name) || 'P')[0] }}
                    </div>
                    <div>
                      <h3 class="font-bold text-gray-900 text-sm sm:text-base">
                        {{ cleanString(rev?.Name) || 'Verified Patient' }}
                      </h3>
                      <p class="text-xs text-gray-500">
                        {{ cleanString(rev?.published_at ? rev.published_at.substring(0, 10) : rev?.When) || 'Google Review' }}
                      </p>
                    </div>
                  </div>

                  <div class="flex items-center text-amber-500">
                    <template v-for="i in (safeNumber(rev?.Rating) || 5)" :key="i">
                      <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    </template>
                  </div>
                </div>

                <p class="text-gray-700 text-sm sm:text-base leading-relaxed italic">
                  "{{ rev.cleanedText }}"
                </p>
              </div>

              <div v-if="safeArray(rev?.Images).length > 0" class="flex gap-2 pt-2 overflow-x-auto">
                <img 
                  v-for="(ri, rIdx) in safeArray<string>(rev.Images)" 
                  :key="rIdx"
                  :src="ri"
                  alt="Review photo"
                  class="size-16 rounded-lg object-cover border border-gray-200 shrink-0"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
              </div>
            </div>
          </div>

          <div v-else class="text-center text-gray-500 py-12">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <span class="inline-flex items-center px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Opening Hours
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              When we are open
            </h2>
            <p class="text-base text-gray-600">
              Visit or contact us during our operating hours.
            </p>
          </div>

          <div class="bg-white rounded-3xl p-6 sm:p-8 border border-gray-100 shadow-sm">
            <div class="divide-y divide-gray-100">
              <template v-for="(times, day) in (b?.open_hours || {
                Monday: ['7–11 PM'],
                Tuesday: ['7–11 PM'],
                Wednesday: ['7–11 PM'],
                Thursday: ['7–11 PM'],
                Friday: ['Closed'],
                Saturday: ['7–11 PM'],
                Sunday: ['7–11 PM']
              })" :key="day">
                <div 
                  class="py-4 flex items-center justify-between text-sm sm:text-base"
                  :class="{ 'font-bold text-(--brand)': todayDayName === day }"
                >
                  <span class="flex items-center gap-2">
                    <span>{{ day }}</span>
                    <span v-if="todayDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand)">Today</span>
                  </span>
                  <span :class="Array.isArray(times) && times.includes('Closed') ? 'text-gray-400' : 'text-gray-800 font-medium'">
                    {{ Array.isArray(times) ? times.join(', ') : times }}
                  </span>
                </div>
              </template>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="inline-flex items-center px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Location & Contact
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Find our clinic
            </h2>
            <p class="text-base text-gray-600">
              {{ cleanString(b?.address) || 'Karachi, Pakistan' }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-gray-50 rounded-2xl p-8 border border-gray-100 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-gray-900">Clinic Details</h3>

                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="font-semibold text-gray-900 block">Address</span>
                      <span class="text-gray-600">{{ cleanString(b?.address) || 'Karachi, Pakistan' }}</span>
                    </div>
                  </div>

                  <template v-if="cleanString(b?.phone)">
                    <div class="flex items-start gap-3">
                      <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-phone" class="size-5" />
                      </div>
                      <div>
                        <span class="font-semibold text-gray-900 block">Phone</span>
                        <a :href="`tel:${cleanString(b.phone)}`" class="text-(--brand) hover:underline font-medium">
                          {{ cleanString(b.phone) }}
                        </a>
                      </div>
                    </div>
                  </template>

                  <div class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="font-semibold text-gray-900 block">Hours</span>
                      <span class="text-gray-600">Mon–Sat: 7:00 PM – 11:00 PM (Fri Closed)</span>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a 
                    :href="mapExternalUrl" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-sm transition-all"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-gray-200 shadow-sm h-[400px] bg-gray-100">
                <iframe 
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Ali Dental Clinic location map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-gray-500">
                  Map location unavailable
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-gray-50 border-t border-gray-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <span class="inline-flex items-center px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Frequently asked questions
            </h2>
            <p class="text-base text-gray-600">
              Find answers to common questions about our clinic and dental services.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqItems" 
              :key="idx"
              class="group bg-white rounded-2xl p-6 border border-gray-100 shadow-sm open:shadow-md transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-gray-900 text-base sm:text-lg focus:outline-hidden focus:ring-2 focus:ring-teal-700 rounded-lg">
                <span>{{ item.q }}</span>
                <span class="ml-4 size-8 rounded-full bg-gray-50 flex items-center justify-center group-open:rotate-180 transition-transform text-gray-500">
                  <UIcon name="i-lucide-chevron-down" class="size-4" />
                </span>
              </summary>
              <p class="mt-4 text-gray-600 text-sm sm:text-base leading-relaxed border-t border-gray-100 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="inline-flex items-center px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Get in Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-gray-900 tracking-tight">
              Contact Ali Dental Clinic
            </h2>
            <p class="text-base text-gray-600">
              Send us a message or reach out directly by phone.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Info -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-gray-50 rounded-3xl p-8 border border-gray-100 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-gray-900">Direct Contact</h3>

                <div class="space-y-4 text-sm">
                  <template v-if="cleanString(b?.phone)">
                    <div class="flex items-start gap-3">
                      <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-phone" class="size-5" />
                      </div>
                      <div>
                        <span class="font-semibold text-gray-900 block">Phone</span>
                        <a :href="`tel:${cleanString(b.phone)}`" class="text-(--brand) hover:underline font-medium">
                          {{ cleanString(b.phone) }}
                        </a>
                      </div>
                    </div>
                  </template>

                  <div class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="font-semibold text-gray-900 block">Location</span>
                      <span class="text-gray-600">{{ cleanString(b?.address) || 'Karachi, Pakistan' }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="font-semibold text-gray-900 block">Hours</span>
                      <span class="text-gray-600">Mon–Sat: 7:00 PM – 11:00 PM</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 border border-gray-200/80 shadow-sm">
                <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                  
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-gray-800">
                        Your Name <span class="text-red-500">*</span>
                      </label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="form.name" 
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Ali Khan"
                        class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:border-transparent text-sm bg-gray-50/50"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-gray-800">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="form.email" 
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="ali@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:border-transparent text-sm bg-gray-50/50"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone-input" class="block text-sm font-semibold text-gray-800">
                      Phone Number (Optional)
                    </label>
                    <input 
                      type="tel" 
                      id="phone-input" 
                      v-model="form.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 1234567"
                      class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:border-transparent text-sm bg-gray-50/50"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-gray-800">
                      Message <span class="text-red-500">*</span>
                    </label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Please let us know how we can help you..."
                      class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:border-transparent text-sm bg-gray-50/50 resize-y"
                    ></textarea>
                  </div>

                  <div v-if="formMessage" aria-live="polite" :class="formStatus === 'error' ? 'text-red-600 bg-red-50 p-4 rounded-xl text-sm border border-red-100' : 'text-emerald-800 bg-emerald-50 p-4 rounded-xl text-sm border border-emerald-100'">
                    {{ formMessage }}
                  </div>

                  <div class="space-y-3">
                    <button 
                      type="submit" 
                      class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-700 focus:ring-offset-2 flex items-center justify-center gap-2 cursor-pointer"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Send Message via Email App</span>
                    </button>
                    <p class="text-xs text-gray-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                </form>
              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-300 pt-16 pb-12 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
          
          <div class="space-y-4">
            <h3 class="font-bold text-white text-lg">
              {{ cleanString(b?.title) || 'Ali Dental Clinic' }}
            </h3>
            <p class="text-sm text-gray-400 leading-relaxed">
              Providing professional dental care, root canal procedures, and crowns in {{ cleanString(b?.complete_address?.borough) || cleanString(b?.complete_address?.city) || 'Karachi' }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm tracking-wider uppercase">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm tracking-wider uppercase">Hours & Location</h4>
            <ul class="space-y-2 text-sm text-gray-400">
              <li>Mon–Sat: 7:00 PM – 11:00 PM</li>
              <li>Friday: Closed</li>
              <li class="pt-2 text-gray-300 font-medium">{{ cleanString(b?.address) || 'Karachi, Pakistan' }}</li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-semibold text-white text-sm tracking-wider uppercase">Contact</h4>
            <div class="space-y-2 text-sm">
              <template v-if="cleanString(b?.phone)">
                <p>
                  <a :href="`tel:${cleanString(b.phone)}`" class="hover:text-white transition-colors">
                    {{ cleanString(b.phone) }}
                  </a>
                </p>
              </template>
              <p class="text-gray-400">Professional dental care services</p>
            </div>
          </div>

        </div>

        <div class="pt-8 border-t border-gray-800 text-center text-xs text-gray-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ cleanString(b?.title) || 'Ali Dental Clinic' }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-gray-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center justify-around gap-4 shadow-lg">
      <template v-if="cleanString(b?.phone)">
        <a 
          :href="`tel:${cleanString(b.phone)}`" 
          class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-sm"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>
      </template>
      <a 
        :href="mapExternalUrl" 
        target="_blank" 
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-gray-100 hover:bg-gray-200 text-gray-800 font-semibold text-sm border border-gray-200"
      >
        <UIcon name="i-lucide-navigation" class="size-4 text-(--brand)" />
        <span>Directions</span>
      </a>
    </div>

  </div>
</template>
