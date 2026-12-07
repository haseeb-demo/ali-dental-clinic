<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.0835774,
  latitude: 24.8783198,
  title: "Ali Dental Clinic",
  category: "Dentist",
  categories: ["Dentist"],
  address: "Rabia Terrace, Suit #5, Johar Rd, Kathiawar Society Block B Shabbirabad, Karachi, Pakistan",
  phone: "+92 21 34315633",
  review_count: 6,
  review_rating: 2.8,
  reviews_per_rating: { "1": 3, "2": 0, "3": 0, "4": 1, "5": 2 },
  open_hours: {
    Friday: ["4:30–9 PM"],
    Monday: ["4:30–9 PM"],
    Saturday: ["4:30–9 PM"],
    Sunday: ["Closed"],
    Thursday: ["4:30–9 PM"],
    Tuesday: ["4:30–9 PM"],
    Wednesday: ["4:30–9 PM"]
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfI3E4Du8qP6SjwIXuElG6T1wBSYyiyoqwzAJ6fnwoNhWt4bhlsHOfjYRkEDHjKGlLOig2j33CD72tCWhXp792uJUWKK1pQiyYxz_5voDc4sp1DjAq3vr47O4JIbY8jL7bqdHaD-KXtF1wC=w408-h544-k-no",
  complete_address: {
    borough: "Kathiawar Society Block B Shabbirabad",
    street: "Rabia Terrace, Suit #5, Johar Rd",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Husnain Qurban Hussain",
      Rating: 5,
      Description: "Excellent dental services - has been our family dental care expert since a long time.",
      published_at: "2023-01-09T05:16:35.606389Z"
    },
    {
      Name: "Ahmad Khan",
      Rating: 1,
      Description: "Worse with no knowledge. Obslete equipments.",
      published_at: "2022-12-16T14:41:03.438266Z"
    },
    {
      Name: "Abbasii",
      Rating: 4,
      Description: "Excellent service",
      Images: ["https://lh3.googleusercontent.com/grass-cs/AABkmLcZ39bo6fE2nvIzGgyqtOCH0Tbtohe3XKEFu9AnEnTBybCjhis2irNehBzQjJJzb9rzSroojyGf8n_oBeKZk8KZFRKtsLB_0QG2Pe_KF_fjFI4T_RrFoXAIuHpcGULi3Q9S6aE=k-no"],
      published_at: "2021-08-14T19:09:39.698014Z"
    }
  ]
})

useSeoMeta({
  title: 'Ali Dental Clinic | Dentist in Karachi',
  description: 'Professional dental care and treatments in Karachi. Find opening hours, contact details, patient reviews, and clinic location.',
  ogTitle: 'Ali Dental Clinic | Dentist in Karachi',
  ogDescription: 'Professional dental care and treatments in Karachi. Find opening hours, contact details, patient reviews, and clinic location.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Ali Dental Clinic | Dentist in Karachi',
  twitterDescription: 'Professional dental care and treatments in Karachi. Find opening hours, contact details, patient reviews, and clinic location.'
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Ali Dental Clinic',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || '',
      addressLocality: b.value?.complete_address?.city || 'Karachi',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: b.value?.latitude && b.value?.longitude ? {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude,
      longitude: b.value?.longitude
    } : undefined,
    openingHoursSpecification: b.value?.open_hours ? Object.entries(b.value.open_hours).map(([day, hours]) => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: day,
      opens: Array.isArray(hours) && hours[0] && hours[0] !== 'Closed' ? hours[0].split('–')[0] : undefined,
      closes: Array.isArray(hours) && hours[0] && hours[0] !== 'Closed' ? hours[0].split('–')[1] : undefined
    })).filter(h => h.opens) : undefined
  })
])

const mobileMenuOpen = ref(false)
const todayDayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    todayDayName.value = formatter.format(new Date())
  } catch {
    todayDayName.value = days[new Date().getDay()]
  }
})

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function submitContactForm() {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim().slice(0, 100)
  const email = form.value.email.trim().slice(0, 254)
  const phone = form.value.phone.trim().slice(0, 30)
  const message = form.value.message.trim().slice(0, 2000)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill in all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@alidentalclinic.local' 
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  formStatus.value = 'success'
  formErrorMessage.value = ''
}
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 selection:bg-teal-100 selection:text-teal-900 [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#115e59]">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-11 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-xl shadow-xs transition group-hover:scale-105">
            {{ (b?.title || 'D').charAt(0) }}
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight text-slate-900 block leading-tight">
              {{ b?.title || 'Ali Dental Clinic' }}
            </span>
            <span class="text-xs text-slate-500 font-medium">
              {{ b?.category || 'Professional Dentist' }}
            </span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand-dark) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-dark) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand-dark) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand-dark) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-dark) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-dark) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-dark) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand-dark)">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton to="#contact" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-xl shadow-xs">
            Contact Us
          </UButton>
        </div>

        <button 
          type="button" 
          class="md:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-dark)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-dark)" @click="mobileMenuOpen = false">Services</a>
        <a href="#gallery" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-dark)" @click="mobileMenuOpen = false">Gallery</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-dark)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-dark)" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-dark)" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand-dark)" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 text-base font-semibold text-slate-800 py-2 bg-slate-50 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton to="#contact" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl" @click="mobileMenuOpen = false">
            Contact Us
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28 bg-linear-to-b from-(--brand-soft)/40 to-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase shadow-2xs">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>{{ b?.category || 'Professional Dentist' }} in {{ b?.complete_address?.city || 'Karachi' }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance">
                {{ b?.title || 'Ali Dental Clinic' }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Dedicated dental care serving families and individuals in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}. Focused on professional oral hygiene and attentive treatments.
              </p>

              <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-3 pt-1">
                <div class="flex items-center text-amber-400">
                  <template v-for="i in 5" :key="i">
                    <UIcon 
                      :name="i <= Math.round(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star'" 
                      class="size-5"
                      :class="i <= Math.round(b.review_rating) ? 'fill-amber-400 text-amber-400' : 'text-slate-300'" 
                    />
                  </template>
                </div>
                <span class="text-sm font-bold text-slate-800">{{ b.review_rating }} / 5</span>
                <span class="text-slate-400">•</span>
                <span class="text-sm text-slate-600 font-medium">{{ b?.review_count || 0 }} patient reviews</span>
              </div>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton to="#contact" class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-3.5 rounded-xl shadow-md text-base justify-center">
                  Book an Appointment
                </UButton>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl bg-white hover:bg-slate-100 text-slate-800 font-semibold border border-slate-300 shadow-2xs text-base transition">
                  <UIcon name="i-lucide-phone-call" class="size-5 text-(--brand)" />
                  <span>Call Clinic</span>
                </a>
              </div>

              <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 pt-6 border-t border-slate-200/80">
                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div class="text-left">
                    <span class="text-xs text-slate-500 font-medium block">Location</span>
                    <span class="text-sm font-bold text-slate-800 truncate block max-w-[160px]">{{ b?.complete_address?.city || 'Karachi' }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div class="text-left">
                    <span class="text-xs text-slate-500 font-medium block">Open Hours</span>
                    <span class="text-sm font-bold text-slate-800">Mon - Sat: 4:30 PM</span>
                  </div>
                </div>

                <div class="col-span-2 sm:col-span-1 flex items-center gap-3">
                  <div class="size-10 rounded-lg bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-accessibility" class="size-5" />
                  </div>
                  <div class="text-left">
                    <span class="text-xs text-slate-500 font-medium block">Accessibility</span>
                    <span class="text-sm font-bold text-slate-800">Wheelchair Accessible</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md aspect-4/5 rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-slate-200">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Ali Dental Clinic thumbnail" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center bg-(--brand-soft) text-(--brand-ink) p-8 text-center">
                  <UIcon name="i-lucide-stethoscope" class="size-16 mb-4 opacity-80" />
                  <span class="font-bold text-xl">{{ b?.title }}</span>
                </div>
                <div class="absolute inset-0 bg-linear-to-t from-slate-950/60 via-transparent to-transparent flex flex-col justify-end p-6 text-white">
                  <span class="text-xs font-semibold uppercase tracking-wider text-teal-300">Verified Practice</span>
                  <span class="text-lg font-bold">{{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick Facts Bar -->
      <section class="bg-white border-y border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-(--brand) mb-1">{{ b?.review_rating || 'N/A' }}</div>
              <div class="text-sm font-medium text-slate-600">Patient Rating</div>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-(--brand) mb-1">{{ b?.review_count || 0 }}</div>
              <div class="text-sm font-medium text-slate-600">Total Reviews</div>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-(--brand) mb-1">Mon-Sat</div>
              <div class="text-sm font-medium text-slate-600">Operating Days</div>
            </div>
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-(--brand) mb-1">4:30 PM</div>
              <div class="text-sm font-medium text-slate-600">Evening Hours Start</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
                <span>About Our Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Committed to your dental health in Karachi
              </h2>
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                {{ b?.title || 'Ali Dental Clinic' }} is a dedicated dental care practice located at {{ b?.complete_address?.street || b?.address || 'Karachi' }}. We focus on providing essential dental treatments and maintaining a comfortable environment for all our patients.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Accessible Location</h3>
                    <p class="text-sm text-slate-600">Conveniently situated in {{ b?.complete_address?.borough || 'Karachi' }} with wheelchair accessible entrance and seating.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Consistent Scheduling</h3>
                    <p class="text-sm text-slate-600">Open Monday through Saturday starting at 4:30 PM to accommodate your busy schedule.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900">Direct Patient Communication</h3>
                    <p class="text-sm text-slate-600">Reach out directly via phone or visit the clinic for inquiries and consultations.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-shield-check" class="size-6" />
                  </div>
                  <h3 class="font-bold text-slate-900 text-lg mb-1">Family Dental Care</h3>
                  <p class="text-sm text-slate-600">Trusted by local families for dental care over the years.</p>
                </div>
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <h3 class="font-bold text-slate-900 text-lg mb-1">Easy to Find</h3>
                  <p class="text-sm text-slate-600">{{ b?.complete_address?.street || 'Johar Rd' }}, {{ b?.complete_address?.city || 'Karachi' }}.</p>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <h3 class="font-bold text-slate-900 text-lg mb-1">Evening Slots</h3>
                  <p class="text-sm text-slate-600">Operating daily from 4:30 PM to 9:00 PM.</p>
                </div>
                <div class="bg-teal-900 text-white p-6 rounded-2xl shadow-md flex flex-col justify-between">
                  <div>
                    <span class="text-xs uppercase tracking-wider text-teal-300 font-semibold">Need Help?</span>
                    <h3 class="font-bold text-xl mt-1 mb-2">Call Us Today</h3>
                    <p class="text-sm text-teal-100 mb-4">{{ b?.phone || '+92 21 34315633' }}</p>
                  </div>
                  <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center gap-2 bg-white text-teal-900 font-semibold px-4 py-2.5 rounded-xl hover:bg-teal-50 transition text-sm">
                    <UIcon name="i-lucide-phone" class="size-4" />
                    <span>Call Now</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Our Professional Focus
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3 tracking-tight">
              Dental Services & Specialties
            </h2>
            <p class="text-slate-600 mt-3 text-lg">
              Providing professional dental health services tailored to your needs.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-slate-50 p-8 rounded-3xl border border-slate-200/80 hover:border-(--brand) transition group">
              <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition">
                <UIcon name="i-lucide-stethoscope" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">General Dentistry</h3>
              <p class="text-slate-600 leading-relaxed">
                Comprehensive dental examinations, cleanings, and preventative oral health evaluations for individuals and families.
              </p>
            </div>

            <div class="bg-slate-50 p-8 rounded-3xl border border-slate-200/80 hover:border-(--brand) transition group">
              <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition">
                <UIcon name="i-lucide-smile" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Oral Health Consultation</h3>
              <p class="text-slate-600 leading-relaxed">
                Professional advice and diagnoses regarding dental hygiene, pain relief, and routine restorative treatments.
              </p>
            </div>

            <div class="bg-slate-50 p-8 rounded-3xl border border-slate-200/80 hover:border-(--brand) transition group">
              <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition">
                <UIcon name="i-lucide-heart-pulse" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Family Dental Care</h3>
              <p class="text-slate-600 leading-relaxed">
                Long-term family dental care expertise trusted by patients throughout the local community in Karachi.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Visuals
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3 tracking-tight">
              Clinic & Patient Photos
            </h2>
            <p class="text-slate-600 mt-3 text-lg">
              A glimpse of the clinic and review photos shared by our patients.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-if="b?.thumbnail" class="aspect-4/3 rounded-2xl overflow-hidden shadow-md bg-slate-200">
              <img 
                :src="b.thumbnail" 
                alt="Ali Dental Clinic thumbnail view" 
                class="w-full h-full object-cover hover:scale-105 transition duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
            <template v-for="(review, index) in (b?.user_reviews || [])" :key="index">
              <template v-for="(img, imgIdx) in (review.Images || [])" :key="imgIdx">
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-md bg-slate-200 relative group">
                  <img 
                    :src="img" 
                    :alt="`Patient photo by ${review.Name || 'Visitor'}`" 
                    class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-slate-950/70 to-transparent p-4 text-white">
                    <span class="text-xs font-medium text-teal-300 block">Shared by patient</span>
                    <span class="text-sm font-bold truncate block">{{ review.Name || 'Patient' }}</span>
                  </div>
                </div>
              </template>
            </template>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Why Patients Choose Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3 tracking-tight">
              Reliable Care & Accessibility
            </h2>
            <p class="text-slate-600 mt-3 text-lg">
              Here is what makes our dental clinic a convenient choice in Karachi.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-slate-50 border border-slate-200/80">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-check-circle" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Family Care Heritage</h3>
              <p class="text-slate-600 leading-relaxed">
                As noted by long-term patients, we have served as a family dental care expert over a long time.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-slate-50 border border-slate-200/80">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Convenient Location</h3>
              <p class="text-slate-600 leading-relaxed">
                Located centrally at Kathiawar Society Block B Shabbirabad, Karachi, featuring wheelchair-accessible facilities.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-slate-50 border border-slate-200/80">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Evening Availability</h3>
              <p class="text-slate-600 leading-relaxed">
                Open Monday to Saturday from 4:30 PM to 9:00 PM, allowing flexible visits after regular hours.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-balance">
            Ready to consult with our dental team?
          </h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto">
            Contact us today via phone or send an enquiry through our contact form.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <UButton to="#contact" class="bg-white text-teal-900 hover:bg-teal-50 font-bold px-8 py-3.5 rounded-xl text-base shadow-lg">
              Get in Touch
            </UButton>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 bg-teal-800 text-white hover:bg-teal-900 font-bold px-8 py-3.5 rounded-xl text-base border border-teal-700 shadow-sm">
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>{{ b.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Patient Feedback
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-slate-600 mt-3 text-lg">
              Overall Rating: <span class="font-bold text-slate-900">{{ b?.review_rating || 'N/A' }} / 5</span> based on {{ b?.review_count || 0 }} patient reviews.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <template v-for="(review, index) in (b?.user_reviews || [])" :key="index">
              <div v-if="review?.Description?.trim()" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200 flex flex-col justify-between">
                <div class="space-y-4">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center text-amber-400">
                      <template v-for="star in 5" :key="star">
                        <UIcon 
                          name="i-lucide-star" 
                          class="size-4"
                          :class="star <= (review.Rating || 0) ? 'fill-amber-400 text-amber-400' : 'text-slate-300'" 
                        />
                      </template>
                    </div>
                    <span class="text-xs text-slate-400 font-medium">{{ review.When || 'Verified visit' }}</span>
                  </div>

                  <p class="text-slate-700 leading-relaxed italic">
                    "{{ review.Description }}"
                  </p>
                </div>

                <div class="pt-6 mt-6 border-t border-slate-100 flex items-center gap-3">
                  <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm">
                    {{ (review.Name || 'P').charAt(0) }}
                  </div>
                  <div>
                    <span class="font-bold text-slate-900 text-sm block">{{ review.Name || 'Patient' }}</span>
                    <span class="text-xs text-slate-500">Google Reviewer</span>
                  </div>
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-white border-y border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Schedule
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-slate-600 mt-3 text-lg">
              Visit our clinic during our regular operational hours.
            </p>
          </div>

          <div class="bg-slate-50 rounded-3xl border border-slate-200/80 overflow-hidden shadow-xs divide-y divide-slate-200">
            <template v-for="(hoursList, dayName) in (b?.open_hours || {})" :key="dayName">
              <div 
                class="px-6 py-4 flex items-center justify-between text-base"
                :class="{ 'bg-teal-50/60 font-semibold text-teal-900': dayName === todayDayName }"
              >
                <div class="flex items-center gap-3">
                  <span class="font-bold text-slate-800 w-28">{{ dayName }}</span>
                  <span v-if="dayName === todayDayName" class="text-xs px-2 py-0.5 rounded-full bg-teal-200 text-teal-900">Today</span>
                </div>
                <div class="text-slate-600 text-right">
                  <template v-if="Array.isArray(hoursList) && hoursList.length">
                    <span v-for="(h, i) in hoursList" :key="i" class="block" :class="{ 'text-rose-600 font-semibold': h === 'Closed' }">
                      {{ h }}
                    </span>
                  </template>
                  <span v-else class="text-slate-400">Hours not specified</span>
                </div>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Find Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3 tracking-tight">
              Clinic Location & Directions
            </h2>
            <p class="text-slate-600 mt-3 text-lg">
              {{ b?.address || 'Rabia Terrace, Suit #5, Johar Rd, Kathiawar Society Block B Shabbirabad, Karachi, Pakistan' }}
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-lg">Address</h3>
                    <p class="text-slate-600 text-sm mt-1 leading-relaxed">
                      {{ b?.address || 'Rabia Terrace, Suit #5, Johar Rd, Kathiawar Society Block B Shabbirabad, Karachi, Pakistan' }}
                    </p>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-lg">Phone</h3>
                    <a :href="`tel:${b.phone}`" class="text-teal-700 hover:text-teal-900 font-semibold text-sm mt-1 block">
                      {{ b.phone }}
                    </a>
                  </div>
                </div>

                <div v-if="b?.link" class="pt-2">
                  <a 
                    :href="b.link" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center gap-2 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6 py-3.5 rounded-xl shadow-xs transition text-sm"
                  >
                    <UIcon name="i-lucide-external-link" class="size-4" />
                    <span>Open in Google Maps</span>
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-lg border border-slate-200 bg-slate-200">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  title="Ali Dental Clinic location map"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-slate-100 text-slate-500">
                  Map coordinates unavailable
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-white border-y border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Common Questions
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 mt-3 text-lg">
              Find answers to common questions about our dental clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-teal-50/30 transition">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none text-lg">
                <span>What are the opening hours of Ali Dental Clinic?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We are open Monday through Saturday from 4:30 PM to 9:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-teal-50/30 transition">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none text-lg">
                <span>Where is the clinic located?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Our clinic is located at Rabia Terrace, Suit #5, Johar Rd, Kathiawar Society Block B Shabbirabad, Karachi, Pakistan.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-teal-50/30 transition">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none text-lg">
                <span>How can I contact the clinic?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                You can call us directly at {{ b?.phone || '+92 21 34315633' }} or send an enquiry using our online contact form.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-teal-50/30 transition">
              <summary class="flex items-center justify-between font-bold text-slate-900 cursor-pointer list-none text-lg">
                <span>Is the clinic wheelchair accessible?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Yes, our clinic features a wheelchair-accessible entrance and wheelchair-accessible seating.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wide">
              Get in Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-3 tracking-tight">
              Contact Ali Dental Clinic
            </h2>
            <p class="text-slate-600 mt-3 text-lg">
              Reach out to us for appointments, inquiries, or visit our clinic in Karachi.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-white p-8 rounded-3xl border border-slate-200 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Contact Information</h3>
                
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-slate-900">Location</h4>
                    <p class="text-sm text-slate-600 mt-0.5">{{ b?.address || 'Karachi, Pakistan' }}</p>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-slate-900">Phone</h4>
                    <a :href="`tel:${b.phone}`" class="text-sm text-teal-700 hover:text-teal-900 font-semibold mt-0.5 block">
                      {{ b.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-slate-900">Hours</h4>
                    <p class="text-sm text-slate-600 mt-0.5">Mon - Sat: 4:30 PM – 9:00 PM</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-slate-200 shadow-sm">
                <form @submit.prevent="submitContactForm" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input id="website-field" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-slate-800">
                        Your Name <span class="text-rose-500">*</span>
                      </label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        type="text" 
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-slate-900 text-sm"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-slate-800">
                        Email Address <span class="text-rose-500">*</span>
                      </label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-slate-900 text-sm"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-slate-800">
                      Phone Number (Optional)
                    </label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-slate-900 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-slate-800">
                      Message <span class="text-rose-500">*</span>
                    </label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Please enter your enquiry or appointment request..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-slate-900 text-sm"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-rose-50 text-rose-800 text-sm font-medium" aria-live="polite">
                    {{ formErrorMessage }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-900 text-sm font-medium space-y-1" aria-live="polite">
                    <p class="font-bold">Your email app should have opened.</p>
                    <p>If it did not, please contact us directly at <span class="underline">info@alidentalclinic.local</span> or call {{ b?.phone || '+92 21 34315633' }}.</p>
                  </div>

                  <div>
                    <button 
                      type="submit"
                      class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 px-6 rounded-xl shadow-md transition text-base h-12 flex items-center justify-center cursor-pointer"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-slate-500 text-center mt-3">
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
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 pb-12 border-b border-slate-800">
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-teal-900 text-teal-200 flex items-center justify-center font-bold text-lg">
                {{ (b?.title || 'D').charAt(0) }}
              </div>
              <span class="font-bold text-lg text-white">
                {{ b?.title || 'Ali Dental Clinic' }}
              </span>
            </div>
            <p class="text-slate-400 text-sm max-w-sm leading-relaxed">
              Professional dental care and treatments in Karachi, Pakistan. Dedicated to maintaining your oral health.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-bold text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition">About</a></li>
              <li><a href="#services" class="hover:text-white transition">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-white font-bold text-sm uppercase tracking-wider">Contact & Hours</h4>
            <div class="space-y-2 text-sm">
              <p v-if="b?.phone">{{ b.phone }}</p>
              <p>{{ b?.address || 'Karachi, Pakistan' }}</p>
              <p>Mon - Sat: 4:30 PM - 9:00 PM</p>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Ali Dental Clinic' }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 bg-slate-100 text-slate-800 font-bold py-3 px-4 rounded-xl text-sm border border-slate-200"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <UButton 
        to="#contact" 
        class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-3 px-4 rounded-xl text-sm justify-center shadow-sm"
      >
        Book / Contact
      </UButton>
    </div>
  </div>
</template>
