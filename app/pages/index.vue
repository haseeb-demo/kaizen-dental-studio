<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "Kaizen Dental Studio",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Office 301 Building, Kaizen Dental Studio, 204- C Al-Murtaza Commercial Ln 3, D.H.A. Phase 8 Zulfiqar & Al Murtaza Commercial Area Phase 8 Defence Housing Authority, Karachi, 75500, Pakistan",
  complete_address: {
    borough: "D.H.A. Phase 8 Zulfiqar & Al Murtaza Commercial Area Phase 8 Defence Housing Authority",
    street: "Office 301 Building, 204- C Al-Murtaza Commercial Ln 3",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  phone: "+92 311 4444936",
  open_hours: {
    Friday: ["10 AM–7 PM"],
    Monday: ["10 AM–7 PM"],
    Saturday: ["10 AM–6 PM"],
    Sunday: ["Closed"],
    Thursday: ["10:30 AM–7 PM"],
    Tuesday: ["10 AM–7 PM"],
    Wednesday: ["10 AM–7 PM"]
  },
  review_count: 27,
  review_rating: 5,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcr_9PMBAxsMs09A_2Nt5gW9qG3rAGF37knIR2IUV9SBbXNJGuwyf-x1VCbZ7y4e9euRyg00VUlMOKzlMIoM9tPOkPlFd4PnhFGJ7m03Btf5zAo45DAJXhv9dgjXSqup18imhBC=w408-h544-k-no",
  latitude: 24.787352499999997,
  longitude: 67.0815477,
  user_reviews: []
})

useSeoMeta({
  title: `${b.value?.title || 'Kaizen Dental Studio'} | ${b.value?.category || 'Dental clinic'} in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: `Experience professional, gentle, and modern dental care at ${b.value?.title || 'Kaizen Dental Studio'}. Highly rated dental clinic located in ${b.value?.complete_address?.city || 'Karachi'}.`,
  ogTitle: `${b.value?.title || 'Kaizen Dental Studio'} | Professional Dental Care`,
  ogDescription: `Professional and comprehensive dental care with modern equipment and expert clinicians in ${b.value?.complete_address?.city || 'Karachi'}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Kaizen Dental Studio'}`,
  twitterDescription: `Expert dental treatments in a clean, modern environment.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

const mobileMenuOpen = ref(false)
const activeDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const todayIndex = new Date().getDay()
  activeDay.value = days[todayIndex]
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website.trim() !== '') {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const phone = contactForm.value.phone.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please fill out all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Input exceeds maximum allowed length.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMessage.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMessage.value = ''

  const recipient = 'info@kaizendental.example' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

const servicesList = [
  {
    title: 'Preventive & General Dentistry',
    description: 'Thorough routine check-ups, professional cleanings, and preventative care maintaining lifelong oral health.'
  },
  {
    title: 'Restorative Care & Fillings',
    description: 'Expert restorative treatments using premium materials to preserve natural tooth structure and function.'
  },
  {
    title: 'Orthodontic Treatments',
    description: 'Advanced orthodontic care tailored for patients of all ages to ensure proper alignment and a confident smile.'
  },
  {
    title: 'Family & Pediatric Dentistry',
    description: 'Gentle, compassionate dental care specifically tailored to make visits comfortable and stress-free for children.'
  }
]

const reviewsData = computed(() => {
  const revs = b.value?.user_reviews || []
  return revs.filter(r => r && (r.Description || r.text_original || r.text_translated))
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-900 focus:text-white focus:rounded-md">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <span class="font-bold text-xl tracking-tight text-slate-900 group-hover:text-(--brand) transition-colors">
            {{ b?.title || 'Kaizen Dental Studio' }}
          </span>
          <span class="text-xs uppercase tracking-widest px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium">
            {{ b?.category || 'Dental Clinic' }}
          </span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-900 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            {{ b.phone }}
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-medium transition-all shadow-xs">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 text-slate-700 hover:text-slate-900 rounded-lg"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Services</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Hours</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-base font-medium text-slate-700 hover:text-(--brand)">FAQ</a>
        <div class="pt-4 flex flex-col gap-3 border-t border-slate-100">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-2 text-base font-semibold text-slate-900">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            {{ b.phone }}
          </a>
          <a @click="mobileMenuOpen = false" href="#contact" class="flex items-center justify-center w-full py-3 rounded-xl bg-(--brand) text-white font-medium">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-24 lg:pb-32 bg-slate-50 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 border border-teal-100 text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                Expert Dental Care in {{ b?.complete_address?.city || 'Karachi' }}
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance">
                Your Smile, Our Passionate Priority.
              </h1>
              
              <p class="text-lg text-slate-600 text-pretty max-w-2xl">
                Welcome to <span class="font-semibold text-slate-900">{{ b?.title || 'Kaizen Dental Studio' }}</span>. Experience gentle, comprehensive, and professional dental treatments in a modern, calming environment designed for your comfort.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium shadow-sm transition-all">
                  Book an Appointment
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-white hover:bg-slate-100 text-slate-800 font-medium border border-slate-200 transition-all">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2 text-(--brand)" />
                  Call {{ b.phone }}
                </a>
              </div>

              <div class="pt-6 flex items-center gap-6 border-t border-slate-200/60">
                <div class="flex items-center gap-1">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="ml-2 font-bold text-slate-900">{{ b?.review_rating || '5.0' }}</span>
                </div>
                <span class="text-slate-300">|</span>
                <span class="text-sm text-slate-600">
                  Trusted by <span class="font-semibold text-slate-900">{{ b?.review_count || 27 }}</span> satisfied patients on Google
                </span>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-gradient-to-tr from-teal-200 to-teal-50 rounded-3xl transform rotate-1 opacity-70"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-xl bg-white border border-slate-200">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    alt="Kaizen Dental Studio interior and equipment" 
                    class="w-full h-[400px] object-cover"
                    loading="eager"
                    fetchpriority="high"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-[400px] bg-slate-100 flex items-center justify-center text-slate-400">
                    <UIcon name="i-lucide-image" class="size-12" />
                  </div>
                  <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-xs p-4 rounded-xl border border-slate-100 shadow-sm flex items-center justify-between">
                    <div>
                      <p class="text-xs font-semibold text-slate-500 uppercase">Location</p>
                      <p class="text-sm font-bold text-slate-900 truncate max-w-[240px]">{{ b?.complete_address?.borough || 'D.H.A. Phase 8, Karachi' }}</p>
                    </div>
                    <a href="#location" class="text-xs font-medium text-(--brand) hover:underline flex items-center gap-1">
                      View Map <UIcon name="i-lucide-arrow-right" class="size-3" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-white border-b border-slate-100 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="flex items-center justify-center gap-1 text-amber-500 mb-1">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-500" />
                <span class="font-bold text-lg text-slate-900">{{ b?.review_rating || '5.0' }} Rating</span>
              </div>
              <p class="text-xs text-slate-500">Based on {{ b?.review_count || 27 }} verified reviews</p>
            </div>
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="flex items-center justify-center gap-2 text-(--brand) mb-1">
                <UIcon name="i-lucide-shield-check" class="size-5" />
                <span class="font-bold text-lg text-slate-900">Modern & Clean</span>
              </div>
              <p class="text-xs text-slate-500">Exceptional hygiene standards</p>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="flex items-center justify-center gap-2 text-(--brand) mb-1">
                <UIcon name="i-lucide-user-check" class="size-5" />
                <span class="font-bold text-lg text-slate-900">Expert Care</span>
              </div>
              <p class="text-xs text-slate-500">Professional clinicians</p>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="flex items-center justify-center gap-2 text-(--brand) mb-1">
                <UIcon name="i-lucide-map-pin" class="size-5" />
                <span class="font-bold text-lg text-slate-900">Prime Location</span>
              </div>
              <p class="text-xs text-slate-500">DHA Phase 8, Karachi</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand)">
                About Our Studio
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Precision Dentistry with a Gentle Touch
              </h2>
              <p class="text-slate-600 leading-relaxed">
                At <span class="font-semibold text-slate-900">{{ b?.title || 'Kaizen Dental Studio' }}</span>, we combine state-of-the-art dental equipment with a warm, patient-first approach. Whether you are visiting for routine preventive check-ups, restorative procedures, or specialized treatments, our experienced clinicians ensure your visit is completely comfortable and stress-free.
              </p>
              
              <ul class="space-y-3 text-slate-700 font-medium">
                <li class="flex items-center gap-3">
                  <div class="size-5 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  Calming and modern clinical environment
                </li>
                <li class="flex items-center gap-3">
                  <div class="size-5 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  Thorough explanations without feeling rushed
                </li>
                <li class="flex items-center gap-3">
                  <div class="size-5 rounded-full bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3.5" />
                  </div>
                  Welcoming experience for patients of all ages
                </li>
              </ul>

              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand) hover:text-(--brand-dark)">
                  Schedule your consultation <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="rounded-2xl bg-teal-50 p-6 border border-teal-100">
                    <UIcon name="i-lucide-heart-pulse" class="size-8 text-(--brand) mb-3" />
                    <h3 class="font-bold text-slate-900 mb-1">Patient Comfort</h3>
                    <p class="text-xs text-slate-600">Designed to eliminate dental anxiety and ensure relaxation.</p>
                  </div>
                  <div class="rounded-2xl bg-slate-50 p-6 border border-slate-100">
                    <UIcon name="i-lucide-sparkle" class="size-8 text-(--brand) mb-3" />
                    <h3 class="font-bold text-slate-900 mb-1">Top-Notch Gear</h3>
                    <p class="text-xs text-slate-600">Equipped with modern dental technology for precise results.</p>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="rounded-2xl bg-slate-50 p-6 border border-slate-100">
                    <UIcon name="i-lucide-shield-alert" class="size-8 text-(--brand) mb-3" />
                    <h3 class="font-bold text-slate-900 mb-1">Strict Hygiene</h3>
                    <p class="text-xs text-slate-600">Rigorous sterilization protocols for absolute safety.</p>
                  </div>
                  <div class="rounded-2xl bg-teal-900 text-white p-6 rounded-2xl">
                    <UIcon name="i-lucide-calendar-days" class="size-8 text-teal-300 mb-3" />
                    <h3 class="font-bold text-white mb-1">Easy Scheduling</h3>
                    <p class="text-xs text-teal-100">Efficient administrative staff to coordinate your visits smoothly.</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Comprehensive Dental Services
            </h2>
            <p class="text-slate-600">
              Professional dental care tailored to maintain your optimal oral health and radiant smile.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="(service, index) in servicesList" :key="index" class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-10 rounded-xl bg-teal-50 text-(--brand) flex items-center justify-center mb-4">
                  <UIcon :name="index === 0 ? 'i-lucide-stethoscope' : index === 1 ? 'i-lucide-activity' : index === 2 ? 'i-lucide-smile' : 'i-lucide-users'" class="size-5" />
                </div>
                <h3 class="font-bold text-slate-900 text-lg mb-2">{{ service.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed">{{ service.description }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100">
                <a href="#contact" class="text-xs font-semibold text-(--brand) hover:text-(--brand-dark) inline-flex items-center gap-1">
                  Inquire Now <UIcon name="i-lucide-arrow-right" class="size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-teal-900 text-white rounded-3xl p-8 lg:p-16 relative overflow-hidden">
            <div class="absolute -right-20 -bottom-20 w-96 h-96 rounded-full bg-teal-800/50 blur-3xl pointer-events-none"></div>
            
            <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
              <div class="lg:col-span-6 space-y-6">
                <span class="text-xs font-semibold uppercase tracking-wider text-teal-300">Why Patients Choose Us</span>
                <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
                  Committed to Excellence in Every Smile
                </h2>
                <p class="text-teal-100 leading-relaxed">
                  Patients frequently highlight our professional yet welcoming approach, state-of-the-art clinic equipment, and rigorous hygiene standards. We ensure you feel completely at ease throughout your entire visit.
                </p>
                <div class="flex flex-wrap gap-4 pt-2">
                  <a href="#contact" class="px-6 py-3 rounded-xl bg-white text-teal-900 font-semibold hover:bg-teal-50 transition-colors shadow-sm">
                    Book Your Visit
                  </a>
                  <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-6 py-3 rounded-xl bg-teal-800 text-white font-semibold hover:bg-teal-700 transition-colors border border-teal-700">
                    Call Us Today
                  </a>
                </div>
              </div>

              <div class="lg:col-span-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="bg-teal-800/60 backdrop-blur-xs p-6 rounded-2xl border border-teal-700">
                  <UIcon name="i-lucide-user-check" class="size-6 text-teal-300 mb-3" />
                  <h3 class="font-bold text-white mb-1">Exceptional Clinicians</h3>
                  <p class="text-xs text-teal-200">Thorough explanations and patient-focused treatment plans.</p>
                </div>
                <div class="bg-teal-800/60 backdrop-blur-xs p-6 rounded-2xl border border-teal-700">
                  <UIcon name="i-lucide-shield-check" class="size-6 text-teal-300 mb-3" />
                  <h3 class="font-bold text-white mb-1">Immaculate Hygiene</h3>
                  <p class="text-xs text-teal-200">Modern, bright, and exceptionally clean facilities.</p>
                </div>
                <div class="bg-teal-800/60 backdrop-blur-xs p-6 rounded-2xl border border-teal-700">
                  <UIcon name="i-lucide-clock" class="size-6 text-teal-300 mb-3" />
                  <h3 class="font-bold text-white mb-1">Efficient Scheduling</h3>
                  <p class="text-xs text-teal-200">Polite administrative staff ensuring minimal waiting times.</p>
                </div>
                <div class="bg-teal-800/60 backdrop-blur-xs p-6 rounded-2xl border border-teal-700">
                  <UIcon name="i-lucide-smile" class="size-6 text-teal-300 mb-3" />
                  <h3 class="font-bold text-white mb-1">Stress-Free Care</h3>
                  <p class="text-xs text-teal-200">Gentle approach especially tailored for children and anxious patients.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Patient Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 pt-1">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
              </div>
              <span class="font-bold text-slate-900">{{ b?.review_rating || '5.0' }}</span>
              <span class="text-slate-500 font-normal">({{ b?.review_count || 27 }} Google reviews)</span>
            </div>
          </div>

          <div v-if="reviewsData.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(review, index) in reviewsData.slice(0, 6)" :key="review.review_id || index" class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'" 
                      class="size-10 rounded-full object-cover"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="size-10 rounded-full bg-teal-100 text-(--brand) font-bold flex items-center justify-center text-sm">
                      {{ (review.Name || 'P').charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm">{{ review.Name || 'Verified Patient' }}</h3>
                      <p class="text-xs text-slate-500">{{ review.When || 'Recently' }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-3.5 fill-amber-400" />
                  </div>
                </div>

                <p class="text-sm text-slate-600 leading-relaxed italic">
                  "{{ review.text_original || review.Description || review.text_translated }}"
                </p>

                <div v-if="review.reply_text_original" class="mt-4 p-3 bg-slate-50 rounded-xl border border-slate-100 text-xs text-slate-600">
                  <span class="font-semibold text-slate-900 block mb-1">Response from the owner:</span>
                  {{ review.reply_text_original }}
                </div>
              </div>

              <div class="pt-4 mt-6 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span>Verified Google Review</span>
                <a v-if="review.author_url" :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-(--brand) hover:underline">
                  View Source
                </a>
              </div>
            </div>
          </div>

          <div v-else class="text-center text-slate-500 py-8">
            <p>Read all our 5-star reviews directly on Google Maps.</p>
          </div>

          <div class="mt-12 text-center" v-if="b?.link">
            <a :href="b.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-white text-slate-800 font-medium border border-slate-200 hover:bg-slate-50 transition-colors shadow-xs">
              <UIcon name="i-lucide-external-link" class="size-4 text-(--brand)" />
              View all reviews on Google Maps
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section id="hours" class="py-20 bg-white border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Opening Hours -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand)">
                Schedule
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">
                Opening Hours
              </h2>
              <p class="text-slate-600 text-sm">
                Visit our clinic during our operational hours. Appointments are recommended for prompt service.
              </p>

              <div class="bg-slate-50 rounded-2xl p-6 border border-slate-200/80 divide-y divide-slate-100">
                <div v-for="(hoursArray, day) in (b?.open_hours || {})" :key="day" class="py-3 flex items-center justify-between text-sm" :class="{'font-bold text-(--brand)': day === activeDay}">
                  <span class="text-slate-700 flex items-center gap-2">
                    {{ day }}
                    <span v-if="day === activeDay" class="text-[10px] px-2 py-0.5 rounded-full bg-teal-100 text-(--brand-ink) font-semibold uppercase">Today</span>
                  </span>
                  <span class="text-slate-900">
                    {{ Array.isArray(hoursArray) ? hoursArray.join(', ') : hoursArray }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Location & Map -->
            <div id="location" class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand)">
                Find Us
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">
                Clinic Location
              </h2>
              <p class="text-slate-600 text-sm">
                {{ b?.address || 'Office 301 Building, 204- C Al-Murtaza Commercial Ln 3, D.H.A. Phase 8, Karachi, Pakistan' }}
              </p>

              <div class="rounded-2xl overflow-hidden border border-slate-200 h-[320px] bg-slate-100 relative">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  allowfullscreen
                  title="Kaizen Dental Studio Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-slate-400">
                  <p class="text-sm">Map coordinates unavailable</p>
                </div>
              </div>

              <div class="flex flex-wrap gap-4">
                <a 
                  v-if="b?.latitude && b?.longitude" 
                  :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-medium transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  Get Directions
                </a>
                <a 
                  v-if="b?.phone" 
                  :href="`tel:${b.phone}`" 
                  class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white hover:bg-slate-50 text-slate-800 text-sm font-medium border border-slate-200 transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  Call Clinic
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-slate-50 border-t border-slate-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Got Questions?</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600">
              Find quick answers about our clinic, appointments, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs open:ring-2 open:ring-teal-600/20 transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base list-none">
                <span>How can I book an appointment at Kaizen Dental Studio?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                You can easily book an appointment by calling us directly at {{ b?.phone || '+92 311 4444936' }} or by filling out the contact form below to send us a direct message.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs open:ring-2 open:ring-teal-600/20 transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                We are located at {{ b?.address || 'Office 301 Building, 204- C Al-Murtaza Commercial Ln 3, D.H.A. Phase 8, Karachi, 75500, Pakistan' }}. Easy to locate with convenient parking and accessibility in DHA Phase 8.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs open:ring-2 open:ring-teal-600/20 transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base list-none">
                <span>What are your operating hours?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                We are open Monday through Saturday with varying hours (typically 10 AM to 7 PM), and closed on Sundays. Check our full opening hours section above for precise daily timings.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-200/80 p-6 shadow-xs open:ring-2 open:ring-teal-600/20 transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base list-none">
                <span>Do you provide dental care for children?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                Yes! As noted by our patients, our clinicians are exceptionally gentle and thorough with children, ensuring a comfortable and friendly experience for our youngest patients.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact & Booking Section -->
      <section id="contact" class="py-20 bg-white border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand)">
                Get in Touch
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">
                Book Your Appointment or Send an Enquiry
              </h2>
              <p class="text-slate-600 text-sm leading-relaxed">
                We are ready to assist you with your dental needs. Reach out via phone or send us a message using the form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="size-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-slate-500 uppercase">Phone Number</p>
                    <a :href="`tel:${b.phone}`" class="text-base font-bold text-slate-900 hover:text-(--brand)">
                      {{ b.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="size-10 rounded-xl bg-teal-100 text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-slate-500 uppercase">Address</p>
                    <p class="text-sm font-medium text-slate-900 leading-snug">
                      {{ b?.address || 'Office 301 Building, 204- C Al-Murtaza Commercial Ln 3, D.H.A. Phase 8, Karachi, 75500, Pakistan' }}
                    </p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7 bg-slate-50 p-8 rounded-3xl border border-slate-200/80 shadow-xs">
              <h3 class="text-xl font-bold text-slate-900 mb-2">Send Us a Message</h3>
              <p class="text-sm text-slate-600 mb-6">
                Fill out the form below to prepare your message. This form opens your email app with your inquiry ready to send.
              </p>

              <form @submit.prevent="handleContactSubmit" class="space-y-4">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div class="space-y-1.5">
                    <label for="name" class="block text-xs font-semibold text-slate-700 uppercase">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600/20 focus:border-teal-600"
                      placeholder="Enter your name"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="email" class="block text-xs font-semibold text-slate-700 uppercase">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600/20 focus:border-teal-600"
                      placeholder="name@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-1.5">
                  <label for="phone" class="block text-xs font-semibold text-slate-700 uppercase">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600/20 focus:border-teal-600"
                    placeholder="+92 ..."
                  />
                </div>

                <div class="space-y-1.5">
                  <label for="message" class="block text-xs font-semibold text-slate-700 uppercase">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600/20 focus:border-teal-600"
                    placeholder="Tell us how we can help you..."
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-3 rounded-xl bg-red-50 border border-red-200 text-red-700 text-xs" aria-live="polite">
                  {{ formErrorMessage }}
                </div>

                <div v-if="formStatus === 'success'" class="p-3 rounded-xl bg-teal-50 border border-teal-200 text-teal-800 text-xs" aria-live="polite">
                  Your email app should have opened with your message. If it did not, please contact us directly at <span class="font-semibold">info@kaizendental.example</span> or call <span class="font-semibold">{{ b?.phone }}</span>.
                </div>

                <button 
                  type="submit" 
                  class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm transition-colors shadow-sm min-h-[44px]"
                >
                  Send Enquiry via Email App
                </button>
              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <span class="text-white font-bold text-lg tracking-tight">
              {{ b?.title || 'Kaizen Dental Studio' }}
            </span>
            <p class="text-sm text-slate-400 leading-relaxed">
              Professional dental clinic offering expert care, modern equipment, and rigorous hygiene standards in {{ b?.complete_address?.city || 'Karachi' }}.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Contact</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">
                  {{ b.phone }}
                </a>
              </li>
              <li class="text-slate-400 leading-snug">
                {{ b?.address || 'Office 301 Building, 204- C Al-Murtaza Commercial Ln 3, D.H.A. Phase 8, Karachi, 75500, Pakistan' }}
              </li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-white font-semibold text-sm">Google Rating</h4>
            <div class="flex items-center gap-1 text-amber-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
              <span class="text-white font-bold ml-1 text-sm">{{ b?.review_rating || '5.0' }} / 5.0</span>
            </div>
            <p class="text-xs text-slate-400">Based on {{ b?.review_count || 27 }} reviews on Google Maps.</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 text-xs text-slate-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Kaizen Dental Studio' }}. All rights reserved.</p>
          <div class="flex items-center gap-4">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-slate-400">Google Maps Profile</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-900 font-semibold text-sm transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        Call Now
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm transition-colors shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        Book Visit
      </a>
    </div>

  </div>
</template>
