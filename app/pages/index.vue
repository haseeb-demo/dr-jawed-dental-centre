<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  "longitude": 67.1401123,
  "input_id": "e99388cd-91f0-408b-a220-9119f5ae2d65",
  "link": "https://www.google.com/maps/place/Dr.Jawed+dental+centre/data=!4m7!3m6!1s0x3eb33ba08a3fd18f:0x9edb943b79ca2ca3!8m2!3d24.8232553!4d67.1401123!16s%2Fg%2F11vc1pxkn7!19sChIJj9E_iqA7sz4RoyzKeTuU254?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "11446905861059521699",
  "title": "Dr.Jawed dental centre",
  "categories": [
    "Dental clinic"
  ],
  "category": "Dental clinic",
  "address": "Dr jawed dental centre, 2 T-601, Sector 33/A Sector 41 A Korangi, Karachi, Pakistan",
  "open_hours": {
    "Friday": [
      "11 AM–11 PM"
    ],
    "Monday": [
      "11 AM–11 PM"
    ],
    "Saturday": [
      "11 AM–11 PM"
    ],
    "Sunday": [
      "11 AM–11 PM"
    ],
    "Thursday": [
      "11 AM–11 PM"
    ],
    "Tuesday": [
      "11 AM–11 PM"
    ],
    "Wednesday": [
      "11 AM–11 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 312 0111987",
  "plus_code": "R4FR+82 Korangi, Karachi, Pakistan",
  "review_count": 4,
  "review_rating": 5,
  "reviews_per_rating": {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 4
  },
  "latitude": 24.8232553,
  "longtitude": 67.1401123,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33ba08a3fd18f:0x9edb943b79ca2ca3",
  "street_view_url": "",
  "place_id": "ChIJj9E_iqA7sz4RoyzKeTuU254",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "",
    "name": "Dr.Jawed dental centre (Owner)",
    "link": ""
  },
  "complete_address": {
    "borough": "Sector 33/A Sector 41 A Korangi",
    "street": "Dr jawed dental centre, 2 T-601",
    "city": "Karachi",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Ehtisham Riaz",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVkG0kZDBnJuhHk62XXBQV5QbQET7lYhKN2S9TaOafRHByQe_0=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Good experience dentist over there and neat and clean environment keep it up",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChZDSUhNMG9nS0VPbnM2N25Ha3FhTFdBEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/109545968630372742357/reviews?hl=en-US",
      "posted_at_unix_micros": 1746906002046984,
      "updated_at_unix_micros": 1746906002046984,
      "language": "en",
      "translated_lang": "",
      "text_original": "Good experience dentist over there and neat and clean environment keep it up",
      "text_translated": "",
      "published_at": "2025-05-10T19:40:02.046984Z"
    },
    {
      "Name": "Sohaib Hashmi",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIxLUAiv_RlRLcKkfCjMB2QsFwdzQjmHoZAdKuSl_8ubRemgQ=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "All are senior surgeons\nBest doctors Best clinic 👍🏼",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnTUNBeEpmeHd3RRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/114231720242640555424/reviews?hl=en-US",
      "posted_at_unix_micros": 1738168491388619,
      "updated_at_unix_micros": 1738168550511409,
      "language": "en",
      "translated_lang": "",
      "text_original": "All are senior surgeons\nBest doctors Best clinic 👍🏼",
      "text_translated": "",
      "published_at": "2025-01-29T16:34:51.388619Z"
    },
    {
      "Name": "Muhammad Shahmeer",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocI48SZ0MSeqRi5NMf_eaxWZkNm0vKQEPQWaCAp0JcybWCmUIZA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Totally satisfied. Best experienced doctors❤️",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnTURRbXUyekhnEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/100270721153325770865/reviews?hl=en-US",
      "posted_at_unix_micros": 1741616510498556,
      "updated_at_unix_micros": 1741616510498556,
      "language": "en",
      "translated_lang": "",
      "text_original": "Totally satisfied. Best experienced doctors❤️",
      "text_translated": "",
      "published_at": "2025-03-10T14:21:50.498556Z"
    },
    {
      "Name": "Fatima Jawed",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocIrKgHs85Q1D-IIMJNC8UgG489f-TWsac7BoZkvI_Whr9jvbA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnTUNBNl9qVF9nRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102558286244665738263/reviews?hl=en-US",
      "posted_at_unix_micros": 1738671449112801,
      "updated_at_unix_micros": 1738671449112801,
      "language": "",
      "translated_lang": "",
      "text_original": "",
      "text_translated": "",
      "published_at": "2025-02-04T12:17:29.112801Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => live.value || fallbackData)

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

const businessTitle = computed(() => b.value?.title || 'Dr. Jawed Dental Centre')
const businessCategory = computed(() => b.value?.category || 'Dental Clinic')
const businessCity = computed(() => b.value?.complete_address?.city || 'Karachi')
const businessPhone = computed(() => b.value?.phone || '')
const businessAddress = computed(() => b.value?.address || '')
const businessRating = computed(() => b.value?.review_rating || 5)
const businessReviewCount = computed(() => b.value?.review_count || 0)
const businessHours = computed(() => b.value?.open_hours || {})
const businessReviews = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews.filter(r => r && (r.text_original || r.Description))
})

const mapQuery = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `${lat},${lng}`
  }
  return encodeURIComponent(businessAddress.value || businessTitle.value)
})

const mapEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${mapQuery.value}&t=&z=15&ie=UTF8&iwloc=&output=embed`
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value)}`
})

const currentDay = ref('')
onMounted(() => {
  try {
    const tz = b.value?.timezone || 'UTC'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    currentDay.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()]
  }
})

const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // honeypot
const formStatus = ref<'idle' | 'success'>('idle')
const formError = ref('')

const handleContactSubmit = () => {
  formError.value = ''
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const message = formMessage.value.trim()

  if (!name) {
    formError.value = 'Please provide your name.'
    return
  }
  if (!email || !email.includes('@')) {
    formError.value = 'Please provide a valid email address.'
    return
  }
  if (!message) {
    formError.value = 'Please enter your message.'
    return
  }

  const recipientEmail = (Array.isArray(b.value?.emails) && b.value.emails[0]) || ''
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${formPhone.value.trim()}\n\nMessage:\n${message}`)

  if (recipientEmail) {
    window.location.href = `mailto:${recipientEmail}?subject=${subject}&body=${body}`
  } else {
    // fallback if no email
    window.location.href = `mailto:contact@example.com?subject=${subject}&body=${body}`
  }

  formStatus.value = 'success'
}

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Welcome to ${businessTitle.value}, a trusted ${businessCategory.value.toLowerCase()} located in ${businessCity.value}. Rated ${businessRating.value} stars by our patients.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Professional ${businessCategory.value.toLowerCase()} services in ${businessCity.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value}`,
  twitterDescription: `Professional ${businessCategory.value.toLowerCase()} services in ${businessCity.value}.`
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdf4; --brand-ink: #115e59;">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-semibold tracking-tight text-stone-900">
          <span class="size-10 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-lg shadow-xs">
            {{ businessTitle.charAt(0) }}
          </span>
          <span class="truncate max-w-[220px] sm:max-w-xs">{{ businessTitle }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-teal-600 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-600 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-600 transition-colors">Hours</a>
          <a href="#location" class="hover:text-teal-600 transition-colors">Location</a>
          <a href="#contact" class="hover:text-teal-600 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-teal-50 text-teal-800 hover:bg-teal-100 font-medium text-sm transition-colors">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ businessPhone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-teal-600 text-white hover:bg-teal-700 font-medium text-sm shadow-xs transition-colors">
            <span>Book Appointment</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="toggleMobileMenu" 
          class="md:hidden p-2.5 rounded-xl text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="closeMobileMenu" href="#about" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-600">About</a>
        <a @click="closeMobileMenu" href="#services" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-600">Services</a>
        <a @click="closeMobileMenu" href="#reviews" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-600">Reviews</a>
        <a @click="closeMobileMenu" href="#hours" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-600">Hours</a>
        <a @click="closeMobileMenu" href="#location" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-600">Location</a>
        <a @click="closeMobileMenu" href="#contact" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-600">Contact</a>
        <div class="pt-2 flex flex-col gap-2">
          <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-stone-100 text-stone-800 font-medium">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ businessPhone }}</span>
          </a>
          <a @click="closeMobileMenu" href="#contact" class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-teal-600 text-white font-medium shadow-xs">
            <span>Book Appointment</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-50 py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-teal-50 border border-teal-100 text-teal-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-600" />
                <span>Verified {{ businessCategory }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 text-balance max-w-2xl leading-relaxed">
                Providing exceptional dental care and senior surgical treatments in {{ businessCity }}. Led by experienced specialists dedicated to your comfort and oral health.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl bg-teal-600 text-white font-medium hover:bg-teal-700 shadow-sm transition-colors inline-flex items-center gap-2">
                  <span>Schedule Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="px-6 py-3.5 rounded-xl bg-white border border-stone-300 text-stone-800 font-medium hover:bg-stone-50 transition-colors inline-flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
                  <span>Call Us Now</span>
                </a>
              </div>

              <!-- Ratings Badge -->
              <div v-if="businessReviewCount > 0" class="pt-6 flex items-center gap-4 border-t border-stone-200/80">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <div class="text-sm font-medium text-stone-700">
                  <span class="font-bold text-stone-900">{{ businessRating }}.0 rating</span> across {{ businessReviewCount }} verified patient reviews
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative bg-white p-6 sm:p-8 rounded-3xl border border-stone-200 shadow-xl shadow-stone-100 space-y-6">
                <div class="absolute -top-3 -right-3 bg-teal-600 text-white px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider shadow-xs">
                  Open Today
                </div>

                <div class="space-y-2">
                  <h2 class="text-xl font-bold text-stone-900">Quick Patient Info</h2>
                  <p class="text-sm text-stone-500">Visit our professional clinic or get in touch for immediate assistance.</p>
                </div>

                <div class="space-y-4 pt-2 border-t border-stone-100 text-sm">
                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-medium text-stone-900">Location</span>
                      <span class="text-stone-600">{{ businessAddress }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-medium text-stone-900">Working Hours</span>
                      <span class="text-stone-600">Monday – Sunday: 11:00 AM – 11:00 PM</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="p-2 rounded-lg bg-teal-50 text-teal-700 shrink-0">
                      <UIcon name="i-lucide-user-check" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-medium text-stone-900">Specialists</span>
                      <span class="text-stone-600">Senior dental surgeons on-site</span>
                    </div>
                  </div>
                </div>

                <div class="pt-2">
                  <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full flex items-center justify-center gap-2 py-3 rounded-xl bg-stone-900 text-white font-medium hover:bg-stone-800 transition-colors text-sm">
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Get Directions</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-stone-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1 p-4 rounded-2xl bg-stone-50 border border-stone-100">
              <div class="text-teal-600 font-semibold text-xs uppercase tracking-wider">Rating</div>
              <div class="text-2xl font-bold text-stone-900 flex items-center justify-center gap-1">
                <span>{{ businessRating }}.0</span>
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
              </div>
              <div class="text-xs text-stone-500">100% 5-Star Reviews</div>
            </div>

            <div class="space-y-1 p-4 rounded-2xl bg-stone-50 border border-stone-100">
              <div class="text-teal-600 font-semibold text-xs uppercase tracking-wider">Expertise</div>
              <div class="text-2xl font-bold text-stone-900">Senior Surgeons</div>
              <div class="text-xs text-stone-500">Experienced professionals</div>
            </div>

            <div class="space-y-1 p-4 rounded-2xl bg-stone-50 border border-stone-100">
              <div class="text-teal-600 font-semibold text-xs uppercase tracking-wider">Environment</div>
              <div class="text-2xl font-bold text-stone-900">Neat & Clean</div>
              <div class="text-xs text-stone-500">Hygiene assured</div>
            </div>

            <div class="space-y-1 p-4 rounded-2xl bg-stone-50 border border-stone-100">
              <div class="text-teal-600 font-semibold text-xs uppercase tracking-wider">Availability</div>
              <div class="text-2xl font-bold text-stone-900">Daily Service</div>
              <div class="text-xs text-stone-500">Open 11 AM – 11 PM</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold tracking-wide uppercase">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900 text-balance">
                Committed to your dental health and radiant smile
              </h2>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed">
                At {{ businessTitle }}, we pride ourselves on delivering top-tier dental care in a pristine, welcoming environment. Reviewers consistently highlight our team of senior surgeons who provide expert diagnosis and treatment with meticulous attention to detail and patient satisfaction.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Senior Surgeons On-Site</h3>
                    <p class="text-sm text-stone-600">Experienced professionals delivering advanced surgical and dental procedures.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Immaculate Cleanliness</h3>
                    <p class="text-sm text-stone-600">A strictly sanitized, modern environment ensuring safety and peace of mind.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Patient Satisfaction First</h3>
                    <p class="text-sm text-stone-600">Fully satisfied patients who trust us for routine care and complex dental treatments.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-stone-50 border border-stone-200 rounded-3xl p-8 sm:p-12 space-y-6">
                <h3 class="text-2xl font-bold text-stone-900">Why Patients Choose Us</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Our patients frequently praise the quality of our care, noting that our senior surgeons make every visit comfortable, transparent, and effective.
                </p>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                  <div class="bg-white p-5 rounded-2xl border border-stone-200 shadow-xs space-y-2">
                    <div class="text-teal-600 font-bold text-xl">5.0 / 5</div>
                    <div class="font-semibold text-stone-900 text-sm">Average Rating</div>
                    <p class="text-xs text-stone-500">Based on verified reviews from satisfied patients.</p>
                  </div>
                  <div class="bg-white p-5 rounded-2xl border border-stone-200 shadow-xs space-y-2">
                    <div class="text-teal-600 font-bold text-xl">Daily</div>
                    <div class="font-semibold text-stone-900 text-sm">Extended Hours</div>
                    <p class="text-xs text-stone-500">Open 7 days a week from 11 AM to 11 PM.</p>
                  </div>
                </div>
                <div class="pt-4">
                  <a href="#contact" class="w-full block text-center py-3.5 rounded-xl bg-teal-600 text-white font-medium hover:bg-teal-700 transition-colors shadow-xs">
                    Book Your Visit Today
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-50 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-2xl mx-auto space-y-4">
            <span class="px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold tracking-wide uppercase">
              Our Expertise
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Professional Dental Services
            </h2>
            <p class="text-stone-600 text-base sm:text-lg">
              Comprehensive dental care provided by senior surgeons in a neat and clean environment.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-stone-200 shadow-xs space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-2xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900">General & Preventive Care</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Routine checkups, professional cleanings, and preventive treatments to keep your teeth and gums healthy.
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100 flex items-center text-teal-700 font-medium text-sm">
                <span>Expert Consultation</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200 shadow-xs space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-2xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900">Senior Surgical Procedures</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Advanced dental surgeries performed by experienced senior surgeons utilizing modern techniques.
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100 flex items-center text-teal-700 font-medium text-sm">
                <span>Specialist Care</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200 shadow-xs space-y-4 flex flex-col justify-between">
              <div class="space-y-3">
                <div class="size-12 rounded-2xl bg-teal-50 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-stone-900">Smile Restoration</h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  Restorative dental treatments designed to restore functionality and enhance the natural beauty of your smile.
                </p>
              </div>
              <div class="pt-4 border-t border-stone-100 flex items-center text-teal-700 font-medium text-sm">
                <span>Tailored Solutions</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6">
            <div class="space-y-4 max-w-xl">
              <span class="px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold tracking-wide uppercase">
                Patient Feedback
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Selected Reviews
              </h2>
              <p class="text-stone-600 text-base">
                Read what our patients have to say about their experience at {{ businessTitle }}.
              </p>
            </div>
            <div v-if="businessReviewCount > 0" class="flex items-center gap-3 bg-stone-50 border border-stone-200 px-5 py-3 rounded-2xl">
              <div class="text-3xl font-bold text-stone-900">{{ businessRating }}.0</div>
              <div class="space-y-0.5">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs text-stone-500">Based on {{ businessReviewCount }} reviews</div>
              </div>
            </div>
          </div>

          <div v-if="businessReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, index) in businessReviews" :key="review.review_id || index" class="bg-stone-50 border border-stone-200 p-8 rounded-3xl flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-stone-500">{{ review.When || 'Verified patient' }}</span>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-200/60">
                <img 
                  v-if="review.ProfilePicture" 
                  :src="review.ProfilePicture" 
                  :alt="review.Name || 'Patient'" 
                  class="size-10 rounded-full object-cover border border-stone-300"
                  referrerpolicy="no-referrer"
                  loading="lazy"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm">
                  {{ (review.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <div class="font-semibold text-stone-900 text-sm">{{ review.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-stone-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center py-12 text-stone-500">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-stone-50 border-y border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-4">
            <span class="px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold tracking-wide uppercase">
              Schedule
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600 text-base">
              We are open daily to accommodate your dental needs.
            </p>
          </div>

          <div class="bg-white border border-stone-200 rounded-3xl p-6 sm:p-8 shadow-xs">
            <div class="divide-y divide-stone-100">
              <div 
                v-for="(times, day) in businessHours" 
                :key="day" 
                class="py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'font-bold text-teal-900 bg-teal-50/50 px-4 -mx-4 rounded-xl': currentDay === day }"
              >
                <div class="flex items-center gap-2">
                  <span class="text-stone-900">{{ day }}</span>
                  <span v-if="currentDay === day" class="text-xs bg-teal-600 text-white px-2 py-0.5 rounded-full font-medium">Today</span>
                </div>
                <div class="text-stone-600">
                  <span v-if="Array.isArray(times) && times.length > 0">{{ times.join(', ') }}</span>
                  <span v-else class="text-stone-400">Closed</span>
                </div>
              </div>
            </div>

            <div class="mt-8 pt-6 border-t border-stone-200 flex flex-col sm:flex-row items-center justify-between gap-4">
              <div class="text-sm text-stone-600 flex items-center gap-2">
                <UIcon name="i-lucide-info" class="size-4 text-teal-600 shrink-0" />
                <span>Appointments are recommended for senior surgeon availability.</span>
              </div>
              <a href="#contact" class="px-5 py-2.5 rounded-xl bg-teal-600 text-white font-medium hover:bg-teal-700 transition-colors text-sm shrink-0">
                Book Appointment
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-2xl mx-auto space-y-4">
            <span class="px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold tracking-wide uppercase">
              Find Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Our Location & Contact
            </h2>
            <p class="text-stone-600 text-base">
              Visit our clinic in {{ businessCity }} or reach out by phone.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <div class="lg:col-span-5 bg-stone-50 border border-stone-200 rounded-3xl p-8 flex flex-col justify-between space-y-8">
              <div class="space-y-6">
                <h3 class="text-2xl font-bold text-stone-900">Clinic Details</h3>
                
                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-teal-50 text-teal-700 shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-stone-900">Address</span>
                      <span class="text-stone-600">{{ businessAddress }}</span>
                    </div>
                  </div>

                  <div v-if="businessPhone" class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-teal-50 text-teal-700 shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-stone-900">Phone</span>
                      <a :href="`tel:${businessPhone}`" class="text-teal-700 hover:underline font-medium">{{ businessPhone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-teal-50 text-teal-700 shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-stone-900">Hours</span>
                      <span class="text-stone-600">Monday – Sunday: 11:00 AM – 11:00 PM</span>
                    </div>
                  </div>
                </div>
              </div>

              <div class="space-y-3">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full flex items-center justify-center gap-2 py-3.5 rounded-xl bg-teal-600 text-white font-medium hover:bg-teal-700 transition-colors shadow-xs">
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions</span>
                </a>
                <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="w-full flex items-center justify-center gap-2 py-3.5 rounded-xl bg-white border border-stone-300 text-stone-800 font-medium hover:bg-stone-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
                  <span>Call Clinic</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[450px] lg:h-auto rounded-3xl overflow-hidden border border-stone-200 shadow-xs bg-stone-100">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
                class="w-full h-full min-h-[400px]"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-stone-50 border-y border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-4">
            <span class="px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold tracking-wide uppercase">
              FAQ
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-base">
              Find answers to common questions about our dental clinic.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white border border-stone-200 rounded-2xl p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>What are your operating hours?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are open every day of the week, Monday through Sunday, from 11:00 AM to 11:00 PM.
              </p>
            </details>

            <details class="group bg-white border border-stone-200 rounded-2xl p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>Are senior surgeons available at the clinic?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                Yes, our clinic features experienced senior surgeons offering professional dental treatments and surgical procedures.
              </p>
            </details>

            <details class="group bg-white border border-stone-200 rounded-2xl p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>How can I book an appointment?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can easily book an appointment by calling us directly at {{ businessPhone }} or by filling out the contact form on our website.
              </p>
            </details>

            <details class="group bg-white border border-stone-200 rounded-2xl p-6 shadow-xs [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-stone-900 text-lg">
                <span>Where is the clinic located?</span>
                <span class="transition group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are located at {{ businessAddress }}.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-2xl mx-auto space-y-4">
            <span class="px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold tracking-wide uppercase">
              Get in Touch
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Book Your Visit or Send an Enquiry
            </h2>
            <p class="text-stone-600 text-base">
              Contact us today for professional dental care in {{ businessCity }}.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-stone-50 border border-stone-200 rounded-3xl p-8 space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Contact Information</h3>
                
                <div class="space-y-4 text-sm">
                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-teal-50 text-teal-700 shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-stone-900">Phone</span>
                      <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="text-teal-700 hover:underline font-medium">{{ businessPhone }}</a>
                      <span v-else class="text-stone-500">Not provided</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-teal-50 text-teal-700 shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-stone-900">Address</span>
                      <span class="text-stone-600">{{ businessAddress }}</span>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-xl bg-teal-50 text-teal-700 shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block font-semibold text-stone-900">Hours</span>
                      <span class="text-stone-600">Monday – Sunday: 11:00 AM – 11:00 PM</span>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-stone-200/60">
                  <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="w-full flex items-center justify-center gap-2 py-3 rounded-xl bg-stone-900 text-white font-medium hover:bg-stone-800 transition-colors text-sm">
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Get Directions</span>
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-stone-50 border border-stone-200 rounded-3xl p-8 sm:p-10">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formError" class="p-4 rounded-xl bg-rose-50 border border-rose-200 text-rose-800 text-sm">
                  {{ formError }}
                </div>

                <div v-if="formStatus === 'success'" class="p-6 rounded-2xl bg-teal-50 border border-teal-200 text-teal-900 space-y-2">
                  <div class="font-bold text-base flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-teal-600" />
                    <span>Email Application Opened</span>
                  </div>
                  <p class="text-sm text-stone-700">
                    Your email app should have opened with your message ready to send. If it did not, you can call us directly at <a :href="`tel:${businessPhone}`" class="font-semibold underline">{{ businessPhone }}</a>.
                  </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-stone-900">Your Name <span class="text-rose-600">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="formName" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe" 
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-600 focus:border-teal-600 outline-hidden bg-white text-stone-900 text-sm"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-stone-900">Email Address <span class="text-rose-600">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="formEmail" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-600 focus:border-teal-600 outline-hidden bg-white text-stone-900 text-sm"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-stone-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 ..." 
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-600 focus:border-teal-600 outline-hidden bg-white text-stone-900 text-sm"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-stone-900">Message <span class="text-rose-600">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Please let us know how we can help you..."
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:ring-2 focus:ring-teal-600 focus:border-teal-600 outline-hidden bg-white text-stone-900 text-sm"
                  ></textarea>
                </div>

                <div class="space-y-3">
                  <button 
                    type="submit" 
                    class="w-full py-3.5 px-6 rounded-xl bg-teal-600 text-white font-medium hover:bg-teal-700 transition-colors shadow-xs text-base flex items-center justify-center gap-2"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>Send Message</span>
                  </button>
                  <p class="text-xs text-stone-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-start">
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-2 text-white font-bold text-xl">
              <span class="size-8 rounded-lg bg-teal-600 flex items-center justify-center text-white text-sm">
                {{ businessTitle.charAt(0) }}
              </span>
              <span>{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-stone-400 max-w-sm leading-relaxed">
              Providing professional dental care and senior surgical treatments in a clean, welcoming environment in {{ businessCity }}.
            </p>
          </div>

          <div class="md:col-span-3 space-y-3">
            <h4 class="text-white font-semibold text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-3">
            <h4 class="text-white font-semibold text-sm">Contact Info</h4>
            <div class="space-y-2 text-sm">
              <p>{{ businessAddress }}</p>
              <p v-if="businessPhone">Phone: <a :href="`tel:${businessPhone}`" class="text-white hover:underline">{{ businessPhone }}</a></p>
              <p>Open Daily: 11:00 AM – 11:00 PM</p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-stone-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>Professional {{ businessCategory }} in {{ businessCity }}.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a v-if="businessPhone" :href="`tel:${businessPhone}`" class="flex-1 py-3 px-4 rounded-xl bg-stone-100 text-stone-900 font-medium text-sm flex items-center justify-center gap-2 border border-stone-300">
        <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 py-3 px-4 rounded-xl bg-teal-600 text-white font-medium text-sm flex items-center justify-center gap-2 shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
