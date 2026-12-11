<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper utilities
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

function getInitials(name: unknown): string {
  const str = cleanString(name)
  if (!str) return 'P'
  const parts = str.split(' ').filter(Boolean)
  if (parts.length === 1) return parts[0].charAt(0).toUpperCase()
  return (parts[0].charAt(0) + parts[parts.length - 1].charAt(0)).toUpperCase()
}

// Static Fallback Business Data
const fallbackData = {
  longitude: 67.0815477,
  latitude: 24.7873525,
  longtitude: 67.0815477,
  title: "Kaizen Dental Studio",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "Office 301 Building, Kaizen Dental Studio, 204- C Al-Murtaza Commercial Ln 3, D.H.A. Phase 8 Zulfiqar & Al Murtaza Commercial Area Phase 8 Defence Housing Authority, Karachi, 75500, Pakistan",
  phone: "+92 311 4444936",
  link: "https://www.google.com/maps/place/Kaizen+Dental+Studio/data=!4m7!3m6!1s0x3eb33dd97ebb3ee1:0xd28836f34b36ea69!8m2!3d24.7873525!4d67.0815477!16s%2Fg%2F11vzvnxxqg!19sChIJ4T67ftk9sz4Raeo2S_M2iNI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  review_count: 27,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 1,
    "5": 26
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcr_9PMBAxsMs09A_2Nt5gW9qG3rAGF37knIR2IUV9SBbXNJGuwyf-x1VCbZ7y4e9euRyg00VUlMOKzlMIoM9tPOkPlFd4PnhFGJ7m03Btf5zAo45DAJXhv9dgjXSqup18imhBC=w408-h544-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJ4T67ftk9sz4Raeo2S_M2iNI",
  complete_address: {
    borough: "D.H.A. Phase 8 Zulfiqar & Al Murtaza Commercial Area Phase 8 Defence Housing Authority",
    street: "Office 301 Building, 204- C Al-Murtaza Commercial Ln 3",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  open_hours: {
    Friday: ["10 AM–7 PM"],
    Monday: ["10 AM–7 PM"],
    Saturday: ["10 AM–6 PM"],
    Sunday: ["Closed"],
    Thursday: ["10:30 AM–7 PM"],
    Tuesday: ["10 AM–7 PM"],
    Wednesday: ["10 AM–7 PM"]
  },
  user_reviews: [
    {
      Name: "Muhammad Ali Irfan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIGrIvYa2ldZeVrSzmcL9_VKzRW_FNPTtnfh257x3GdyiW3KQ=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Had a really nice experience at Kaizen! Dr Arsalan was super professional but also really sweet, which made the whole visit feel comfortable and stress-free. The clinic itself is clean, well-kept, and has a really nice vibe. Definitely a place I’d recommend if you’re looking for a good dentist!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfsMJttP9GY4XTqd9qwzyCTb-zVxOfUqzP_d3hoHKi_IX0ANjY8LzqEnbuq9OklEcCjZETmyJNDQWcURG-NNk_zS29w_euWrAUtbN-7az7amQtxFRER7ajW4jrtX7KODNM7LSeBmlE1icSx=k-no"
      ],
      When: "8 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xkSVh6SlJTbmxsYW1Kc05YbHpVbkUwUjFSRUxXYxAB",
      published_at: "2026-03-18T11:43:38.1833Z",
      text_original: "Had a really nice experience at Kaizen! Dr Arsalan was super professional but also really sweet, which made the whole visit feel comfortable and stress-free. The clinic itself is clean, well-kept, and has a really nice vibe. Definitely a place I’d recommend if you’re looking for a good dentist!"
    },
    {
      Name: "Khusro Shamim",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWW38OJzXHTxfHaxMOG6_E_vRXdSj14On-DgMufjAQ5geh8cGqj=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Had a great experience at Kaizen Dental Studio in DHA. The clinic is modern, exceptionally clean, and has a very calming environment.\n\nDr. Arsalan is an excellent clinician—highly professional, thorough, and takes the time to explain everything clearly without making you feel rushed. The clinic's equipment is top-notch, and their hygiene standards are excellent. The administrative staff is also polite and efficient with scheduling.\nIf you're looking for professional, high-quality dental care in Karachi, I highly recommend Dr. Arsalan and his team.",
      Images: null,
      When: "6 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tsUlNIZzFVRU5XWVU5ZldXZFFjelZVWWxCbFNWRRAB",
      published_at: "2026-06-02T13:19:05.397103Z",
      text_original: "Had a great experience at Kaizen Dental Studio in DHA. The clinic is modern, exceptionally clean, and has a very calming environment.\n\nDr. Arsalan is an excellent clinician—highly professional, thorough, and takes the time to explain everything clearly without making you feel rushed. The clinic's equipment is top-notch, and their hygiene standards are excellent. The administrative staff is also polite and efficient with scheduling.\nIf you're looking for professional, high-quality dental care in Karachi, I highly recommend Dr. Arsalan and his team."
    },
    {
      Name: "Aamir Butt",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVwhleLFpgnAF_vNsrLmUQCfrtF_MnUYPXB4os-7mTRnFTJVdJx=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I am thrilled to recommend Kaizen Dental Studio after their exceptional care for my daughters, Ariana and Ella Butt… The team's professionalism, compassion, and brilliance shine through in every aspect, from fillings to orthodontic treatments… If you are seeking a reliable and outstanding dentist, look no further!",
      Images: null,
      When: "a year ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUNfdWJLN2dRRRAB",
      published_at: "2025-01-17T13:19:53.925198Z",
      text_original: "I am thrilled to recommend Kaizen Dental Studio after their exceptional care for my daughters, Ariana and Ella Butt… The team's professionalism, compassion, and brilliance shine through in every aspect, from fillings to orthodontic treatments… If you are seeking a reliable and outstanding dentist, look no further!"
    },
    {
      Name: "Siddiqua Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJjpIU_LPIMTn3Imy9qcaWCgUm6ezoJtUvGB-uHRYyMm5WXmg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very professional surgery,very modern and clean.\nDr Sameen Rehman is a blessing to dentistry, her mode of work is excellent, makes a patient comfortable explaining what is being done!",
      Images: null,
      When: "a year ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNfNHJpSUpnEAE",
      published_at: "2025-01-14T11:26:14.021401Z",
      text_original: "Very professional surgery,very modern and clean.\nDr Sameen Rehman is a blessing to dentistry, her mode of work is excellent, makes a patient comfortable explaining what is being done!"
    },
    {
      Name: "Sanaa Shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocItt_Ys_EObVfFsEGHJfNhkQc1HX1czzhy0bq1OvySK2YLSJg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Great service. Bright and clean dental office. Dr Sameen is extremely gentle and thorough especially with kids!",
      Images: null,
      When: "a year ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnTUNBdnYteHlnRRAB",
      published_at: "2025-02-01T08:25:59.88809Z",
      text_original: "Great service. Bright and clean dental office. Dr Sameen is extremely gentle and thorough especially with kids!"
    }
  ]
}

// Runtime Fetch with fallback
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || fallbackData)

// Computed facts & attributes
const title = computed(() => cleanString(b.value?.title) || 'Kaizen Dental Studio')
const category = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'D.H.A. Phase 8')
const phone = computed(() => cleanString(b.value?.phone) || '+92 311 4444936')
const formattedPhoneHref = computed(() => {
  const p = phone.value.replace(/[^\d+]/g, '')
  return p ? `tel:${p}` : '#'
})
const fullAddress = computed(() => cleanString(b.value?.address) || 'Office 301 Building, 204-C Al-Murtaza Commercial Ln 3, DHA Phase 8, Karachi')
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))
const mapsUrl = computed(() => {
  const l = cleanString(b.value?.link)
  if (l && l.startsWith('http')) return l
  if (lat.value !== null && lng.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${lat.value},${lng.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})
const mapIframeUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  if (fullAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=16&output=embed`
  }
  return ''
})

const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 27)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) ?? 5.0)

// Images safely normalized
const thumbnailImage = computed(() => cleanString(b.value?.thumbnail))
const reviewImages = computed(() => {
  const rawReviews = safeArray(b.value?.user_reviews)
  const imgs: string[] = []
  for (const r of rawReviews) {
    const list = safeArray<string>((r as Record<string, unknown>)?.Images)
    for (const item of list) {
      const cleaned = cleanString(item)
      if (cleaned) imgs.push(cleaned)
    }
  }
  return imgs
})
const allGalleryImages = computed(() => {
  const list: { url: string; source: string; caption: string }[] = []
  if (thumbnailImage.value) {
    list.push({
      url: thumbnailImage.value,
      source: 'Clinic Exterior & Facility',
      caption: 'Kaizen Dental Studio Modern Dental Clinic in DHA Phase 8'
    })
  }
  for (const imgUrl of reviewImages.value) {
    if (!list.some(item => item.url === imgUrl)) {
      list.push({
        url: imgUrl,
        source: 'Patient Photo',
        caption: 'Patient experience inside Kaizen Dental Studio'
      })
    }
  }
  return list.slice(0, 6)
})

// Reviews Processing
const reviewsList = computed(() => {
  const raw = safeArray(b.value?.user_reviews)
  return raw.map(r => {
    const rec = (r || {}) as Record<string, unknown>
    const name = cleanString(rec.Name) || 'Verified Patient'
    const text = cleanString(rec.text_original) || cleanString(rec.text_translated) || cleanString(rec.Description)
    const rating = safeNumber(rec.Rating) ?? 5
    const profilePic = cleanString(rec.ProfilePicture)
    const dateStr = cleanString(rec.published_at) || cleanString(rec.When) || 'Recent'
    const id = cleanString(rec.review_id) || name + rating
    return { id, name, text, rating, profilePic, dateStr }
  }).filter(r => r.text.length > 0).slice(0, 6)
})

// Schedule & Opening Hours
const scheduleDays = [
  { day: 'Monday', hours: '10:00 AM – 7:00 PM' },
  { day: 'Tuesday', hours: '10:00 AM – 7:00 PM' },
  { day: 'Wednesday', hours: '10:00 AM – 7:00 PM' },
  { day: 'Thursday', hours: '10:30 AM – 7:00 PM' },
  { day: 'Friday', hours: '10:00 AM – 7:00 PM' },
  { day: 'Saturday', hours: '10:00 AM – 6:00 PM' },
  { day: 'Sunday', hours: 'Closed' }
]

const todayName = ref<string>('')

onMounted(() => {
  try {
    const now = new Date()
    const dayFormatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: 'Asia/Karachi' })
    todayName.value = dayFormatter.format(now)
  } catch {
    todayName.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

// Mobile Menu Navigation state
const mobileMenuOpen = ref(false)

function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    mobileMenuOpen.value = false
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Contact Form State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  let valid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = formState.value.name.trim()
  if (!trimmedName) {
    formErrors.value.name = 'Please enter your full name.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name cannot exceed 100 characters.'
    valid = false
  }

  const trimmedEmail = formState.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please enter your email address.'
    valid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
    valid = false
  }

  const trimmedMsg = formState.value.message.trim()
  if (!trimmedMsg) {
    formErrors.value.message = 'Please enter your message or dental inquiry.'
    valid = false
  } else if (trimmedMsg.length > 2000) {
    formErrors.value.message = 'Message cannot exceed 2000 characters.'
    valid = false
  }

  return valid
}

function handleFormSubmit() {
  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your message draft is ready. If your email app did not launch, please contact us directly at info@kaizendental.example or call ${phone.value}.`
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted fields before submitting.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@kaizendental.example'
  const subject = `Enquiry from ${formState.value.name.trim()} via Kaizen Dental Studio Website`
  const bodyText = `Name: ${formState.value.name.trim()}\nEmail: ${formState.value.email.trim()}\nPhone: ${formState.value.phone.trim() || 'Not provided'}\n\nMessage:\n${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email client has been launched with your enquiry prefilled. If it didn't open automatically, please reach out directly at +92 311 4444936.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Could not launch your email application automatically. Please call us directly at ${phone.value}.`
  }
}

// Services derived from patient feedback & clinic offerings
const services = [
  {
    title: 'Gentle General & Preventive Care',
    description: 'Comprehensive dental exams, teeth cleanings, and diagnostic evaluations delivered in a clean, calming environment by experienced clinicians.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Restorative Care & Fillings',
    description: 'Comfortable, patient-focused restorative treatments and durable dental fillings designed to preserve natural tooth structure with minimal stress.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Pediatric Dental Care',
    description: 'Patient, reassuring dental visits specifically tailored for children, ensuring young patients feel safe, relaxed, and fully cared for.',
    icon: 'i-lucide-smile'
  },
  {
    title: 'Orthodontic Consultation & Care',
    description: 'Professional orthodontic assessments and customized alignment treatments for children, teens, and adults seeking healthy, confident smiles.',
    icon: 'i-lucide-award'
  },
  {
    title: 'Modern Dental Surgery & Hygiene',
    description: 'Advanced dental surgery performed in an exceptionally clean, modern operating facility with strict hygiene protocols and top-tier equipment.',
    icon: 'i-lucide-stethoscope'
  }
]

// FAQ Items derived strictly from clinic facts & reviews
const faqList = [
  {
    q: 'Where is Kaizen Dental Studio located in Karachi?',
    a: 'We are located at Office 301 Building, 204-C Al-Murtaza Commercial Lane 3, D.H.A. Phase 8 (Zulfiqar & Al Murtaza Commercial Area), Karachi.'
  },
  {
    q: 'What are the operating hours at Kaizen Dental Studio?',
    a: 'We are open Monday through Friday from 10:00 AM to 7:00 PM (Thursday opens at 10:30 AM), Saturday from 10:00 AM to 6:00 PM, and closed on Sundays.'
  },
  {
    q: 'Do you offer dental care for children and families?',
    a: 'Yes, our clinicians provide compassionate, gentle dental care for patients of all ages, including specialized pediatric care for young children.'
  },
  {
    q: 'What procedures and treatments do Dr. Arsalan and the team perform?',
    a: 'Kaizen Dental Studio provides comprehensive dental services including general consultations, hygiene cleanings, composite fillings, pediatric dentistry, and orthodontic treatments.'
  },
  {
    q: 'How can I schedule an appointment or consultation?',
    a: 'You can contact our clinical reception team directly at +92 311 4444936 or submit an inquiry using our online contact form to request your visit.'
  }
]

// Image Error Fallback Handler
function handleImageError(event: Event) {
  const target = event.target as HTMLImageElement
  if (target) {
    target.style.display = 'none'
  }
}

// SEO Metadata setup
useSeoMeta({
  title: `${title.value} | ${category.value} in DHA Phase 8, ${city.value}`,
  description: `${title.value} is a modern 5-star dental clinic in DHA Phase 8, ${city.value}. Professional clinicians offering gentle general, pediatric, and orthodontic dental care in a pristine environment.`,
  ogTitle: `${title.value} | Modern Dental Clinic in Karachi`,
  ogDescription: `Exceptional, gentle dental care in DHA Phase 8 Karachi. 5.0 Star rated patient experience with modern clinical standards.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | Dental Clinic Karachi`,
  twitterDescription: `Modern, hygienic, patient-first dental clinic in DHA Phase 8, Karachi.`
})

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebSite({
    name: title.value
  }),
  defineWebPage({
    name: `${title.value} - Modern Dental Studio`
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    description: 'Modern 5-star dental clinic providing general dentistry, restorative care, pediatric dental services, and orthodontic care in DHA Phase 8, Karachi.',
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: 'Office 301 Building, 204- C Al-Murtaza Commercial Ln 3',
      addressLocality: city.value,
      addressRegion: borough.value,
      postalCode: '75500',
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: lat.value ?? 24.7873525,
      longitude: lng.value ?? 67.0815477
    },
    openingHoursSpecification: [
      { dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Friday'], opens: '10:00', closes: '19:00' },
      { dayOfWeek: ['Thursday'], opens: '10:30', closes: '19:00' },
      { dayOfWeek: ['Saturday'], opens: '10:00', closes: '18:00' }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div class="min-h-screen bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdf4; --brand-ink: #0f766e;">
    <!-- Skip to Content Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden">
      Skip to main content
    </a>

    <!-- Top Info Bar -->
    <div class="bg-slate-900 text-slate-300 text-xs py-2 px-4 sm:px-6">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2">
        <div class="flex items-center gap-4 flex-wrap justify-center sm:justify-start">
          <span class="inline-flex items-center gap-1.5">
            <UIcon name="i-lucide-map-pin" class="size-3.5 text-teal-400" aria-hidden="true" />
            <span>Al-Murtaza Commercial Ln 3, DHA Phase 8, Karachi</span>
          </span>
          <span class="hidden md:inline-block text-slate-700">•</span>
          <span class="inline-flex items-center gap-1.5">
            <UIcon name="i-lucide-clock" class="size-3.5 text-teal-400" aria-hidden="true" />
            <span>Mon–Sat: 10:00 AM – 7:00 PM</span>
          </span>
        </div>
        <div class="flex items-center gap-3">
          <a :href="formattedPhoneHref" class="inline-flex items-center gap-1 text-white hover:text-teal-300 transition-colors font-medium">
            <UIcon name="i-lucide-phone" class="size-3.5 text-teal-400" aria-hidden="true" />
            <span>{{ phone }}</span>
          </a>
        </div>
      </div>
    </div>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Business Name -->
        <a href="#hero" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-teal-700 text-white flex items-center justify-center font-bold text-xl shadow-md group-hover:bg-teal-800 transition-colors">
            K
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-xl text-slate-900 tracking-tight group-hover:text-teal-700 transition-colors leading-tight">
              {{ title }}
            </span>
            <span class="text-xs text-slate-500 font-medium tracking-wide uppercase">
              DHA Phase 8 • Karachi
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">About</a>
          <a href="#services" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Hours</a>
          <a href="#location" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Location</a>
          <a href="#faq" class="text-sm font-medium text-slate-700 hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">FAQ</a>
        </nav>

        <!-- CTA Header Action -->
        <div class="hidden sm:flex items-center gap-3">
          <a :href="formattedPhoneHref" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-lg bg-teal-700 text-white text-sm font-semibold shadow-sm hover:bg-teal-800 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 transition-all">
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call Clinic</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-lg text-slate-700 hover:text-teal-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer Overlay -->
      <div
        id="mobile-menu"
        v-aria-hidden="!mobileMenuOpen"
        class="md:hidden transition-all duration-200 overflow-hidden bg-white border-b border-slate-200"
        :class="mobileMenuOpen ? 'max-h-96 opacity-100 py-4 px-4 shadow-lg' : 'max-h-0 opacity-0 py-0 px-4'"
      >
        <nav class="flex flex-col gap-3" aria-label="Mobile Navigation">
          <a href="#about" class="px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-teal-700 rounded-md" @click="closeMobileMenu">About Clinic</a>
          <a href="#services" class="px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-teal-700 rounded-md" @click="closeMobileMenu">Our Services</a>
          <a href="#reviews" class="px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-teal-700 rounded-md" @click="closeMobileMenu">Patient Reviews</a>
          <a href="#hours" class="px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-teal-700 rounded-md" @click="closeMobileMenu">Opening Hours</a>
          <a href="#location" class="px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-teal-700 rounded-md" @click="closeMobileMenu">Location & Map</a>
          <a href="#contact" class="px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-teal-700 rounded-md" @click="closeMobileMenu">Contact Us</a>
          <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
            <a :href="formattedPhoneHref" class="w-full py-2.5 text-center bg-teal-700 text-white font-semibold rounded-lg shadow-xs" @click="closeMobileMenu">
              Call Clinic: {{ phone }}
            </a>
          </div>
        </nav>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section id="hero" class="scroll-mt-24 relative overflow-hidden bg-linear-to-b from-teal-900 via-slate-900 to-slate-950 text-white py-16 sm:py-24 lg:py-32">
        <!-- Subtle Pattern Backdrop -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px] pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Hero Copy -->
            <div class="lg:col-span-7 flex flex-col gap-6 text-center lg:text-left">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-500/10 border border-teal-400/30 text-teal-300 text-xs sm:text-sm font-medium self-center lg:self-start">
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                </div>
                <span class="font-bold text-white">{{ reviewRating.toFixed(1) }}</span>
                <span class="text-slate-300">({{ reviewCount }} Verified 5-Star Reviews)</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white leading-tight text-balance">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-300 max-w-2xl font-normal leading-relaxed text-pretty">
                Experience exceptional, gentle, and stress-free dental care in DHA Phase 8, Karachi. From routine cleanings to pediatric care and orthodontics, our modern clinic delivers high clinical standards in a calming environment.
              </p>

              <!-- Action CTAs -->
              <div class="flex flex-col sm:flex-row items-center gap-4 justify-center lg:justify-start pt-2">
                <a :href="formattedPhoneHref" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-teal-600 text-white font-semibold text-base shadow-lg shadow-teal-900/40 hover:bg-teal-500 focus:outline-hidden focus:ring-2 focus:ring-teal-400 focus:ring-offset-2 focus:ring-offset-slate-900 transition-all">
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call {{ phone }}</span>
                </a>
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-slate-800/80 text-white border border-slate-700 font-semibold text-base hover:bg-slate-700 focus:outline-hidden focus:ring-2 focus:ring-slate-400 transition-all">
                  <UIcon name="i-lucide-calendar" class="size-5" aria-hidden="true" />
                  <span>Send Enquiry</span>
                </a>
              </div>

              <!-- Quick Highlights Badges -->
              <div class="pt-6 border-t border-slate-800 grid grid-cols-2 sm:grid-cols-3 gap-4 text-slate-300 text-xs sm:text-sm">
                <div class="flex items-center gap-2 justify-center lg:justify-start">
                  <UIcon name="i-lucide-check-circle2" class="size-4 text-teal-400 shrink-0" aria-hidden="true" />
                  <span>DHA Phase 8 Location</span>
                </div>
                <div class="flex items-center gap-2 justify-center lg:justify-start">
                  <UIcon name="i-lucide-check-circle2" class="size-4 text-teal-400 shrink-0" aria-hidden="true" />
                  <span>Pediatric & Family Care</span>
                </div>
                <div class="flex items-center gap-2 justify-center lg:justify-start">
                  <UIcon name="i-lucide-check-circle2" class="size-4 text-teal-400 shrink-0" aria-hidden="true" />
                  <span>Modern Hygiene Standards</span>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual Card -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl p-2 bg-gradient-to-b from-teal-500/20 to-slate-800/40 border border-slate-700/60 shadow-2xl">
                <div class="overflow-hidden rounded-xl bg-slate-900 aspect-4/3 relative">
                  <img
                    v-if="thumbnailImage"
                    :src="thumbnailImage"
                    alt="Kaizen Dental Studio clinic facility in DHA Phase 8 Karachi"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="handleImageError"
                  />
                  <div v-else class="w-full h-full bg-gradient-to-br from-teal-900 to-slate-800 flex flex-col items-center justify-center p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-teal-400 mb-4" aria-hidden="true" />
                    <span class="text-white font-bold text-xl">{{ title }}</span>
                    <span class="text-slate-300 text-sm mt-1">Modern Dental Practice</span>
                  </div>
                  <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-transparent to-transparent"></div>
                  <div class="absolute bottom-4 left-4 right-4 text-white">
                    <p class="font-semibold text-sm">Kaizen Dental Studio</p>
                    <p class="text-xs text-slate-300">Office 301, Al-Murtaza Commercial Ln 3, DHA Phase 8</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK STATS BAR -->
      <section class="bg-white border-b border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-teal-700">5.0 / 5.0</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Google Rating (27 Reviews)</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-teal-700">DHA Phase 8</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Al-Murtaza Commercial</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-teal-700">Gentle</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Kid-Friendly & Stress-Free</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-teal-700">Mon – Sat</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Flexible Daily Schedule</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 flex flex-col gap-6">
              <div class="inline-flex items-center gap-2 text-teal-700 text-sm font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-info" class="size-4" aria-hidden="true" />
                <span>About Kaizen Dental Studio</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Patient-First Dental Excellence in DHA Karachi
              </h2>
              <div class="text-slate-600 text-base leading-relaxed space-y-4">
                <p>
                  At <strong>Kaizen Dental Studio</strong>, we believe dental care should be pleasant, comforting, and thoroughly professional. Situated in the heart of Al-Murtaza Commercial Area in DHA Phase 8, Karachi, our studio is built around patient comfort, modern clinical hygiene, and clear communication.
                </p>
                <p>
                  Our clinicians—including Dr. Arsalan and Dr. Sameen Rehman—take the time to explain every step of your procedure without making you feel rushed. Whether you are coming in for routine preventive care, pediatric checkups for your children, or specialized restorative and orthodontic treatments, we provide individualized care in a pristine, calming atmosphere.
                </p>
              </div>

              <!-- Core Highlights List -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3.5 rounded-lg bg-white border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-sparkles" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Pristine Hygiene</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Top-notch equipment & sterilisation protocols</p>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-3.5 rounded-lg bg-white border border-slate-200 shadow-2xs">
                  <UIcon name="i-lucide-heart" class="size-5 text-teal-600 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Gentle Environment</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Stress-free care tailored for adults & kids</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Side Card with Review Quote -->
            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-md relative">
                <div class="absolute -top-4 -right-4 size-12 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center">
                  <UIcon name="i-lucide-quote" class="size-6" aria-hidden="true" />
                </div>
                <div class="flex items-center gap-1 text-amber-400 mb-4">
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" v-for="n in 5" :key="n" />
                </div>
                <blockquote class="text-slate-700 text-base italic leading-relaxed mb-6">
                  "Had a great experience at Kaizen Dental Studio in DHA. The clinic is modern, exceptionally clean, and has a very calming environment... Dr. Arsalan is an excellent clinician—highly professional, thorough, and takes the time to explain everything clearly."
                </blockquote>
                <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                  <div class="size-10 rounded-full bg-teal-700 text-white font-bold text-sm flex items-center justify-center">
                    KS
                  </div>
                  <div>
                    <div class="font-semibold text-slate-900 text-sm">Khusro Shamim</div>
                    <div class="text-xs text-slate-500">Verified Patient Review</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <div class="inline-flex items-center gap-2 text-teal-700 text-sm font-semibold tracking-wide uppercase mb-2">
              <UIcon name="i-lucide-stethoscope" class="size-4" aria-hidden="true" />
              <span>Clinical Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
              Comprehensive Dental Care Services
            </h2>
            <p class="text-slate-600 text-base mt-3 text-pretty">
              Delivering high-quality general, pediatric, restorative, and orthodontic care using modern techniques in DHA Phase 8, Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(s, idx) in services"
              :key="idx"
              class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-teal-600/40 hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center mb-6">
                  <UIcon :name="s.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">{{ s.title }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed mb-6">{{ s.description }}</p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-semibold text-teal-700 hover:text-teal-800">
                <span>Inquire About Treatment</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" aria-hidden="true" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="allGalleryImages.length > 0" id="gallery" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-12">
            <div class="inline-flex items-center gap-2 text-teal-700 text-sm font-semibold tracking-wide uppercase mb-2">
              <UIcon name="i-lucide-image" class="size-4" aria-hidden="true" />
              <span>Clinic Gallery</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Inside Kaizen Dental Studio
            </h2>
            <p class="text-slate-600 text-base mt-2">
              Explore our modern dental studio facility and authentic patient experiences.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in allGalleryImages"
              :key="idx"
              class="group overflow-hidden rounded-2xl bg-slate-200 border border-slate-200 shadow-2xs relative aspect-4/3"
            >
              <img
                :src="img.url"
                :alt="img.caption"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="handleImageError"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-900/80 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity p-4 flex flex-col justify-end text-white">
                <span class="text-xs text-teal-300 font-semibold">{{ img.source }}</span>
                <span class="text-sm font-medium">{{ img.caption }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 sm:py-24 bg-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
              Why Patients Trust Kaizen Dental Studio
            </h2>
            <p class="text-teal-100 text-base mt-3">
              Built on verified patient experiences and consistent 5-star clinical standards.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-teal-800/50 border border-teal-700/60">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-300 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-shield-check" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-white mb-2">Thorough & Transparent Care</h3>
              <p class="text-teal-100 text-sm leading-relaxed">
                Our clinicians take the time to explain diagnosis and treatment details thoroughly so you feel comfortable and informed.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-teal-800/50 border border-teal-700/60">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-300 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-smile" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-white mb-2">Gentle & Kid-Friendly</h3>
              <p class="text-teal-100 text-sm leading-relaxed">
                Reviewers consistently highlight our warm, gentle approach—especially when treating pediatric patients and nervous visitors.
              </p>
            </div>

            <div class="p-6 rounded-2xl bg-teal-800/50 border border-teal-700/60">
              <div class="size-10 rounded-lg bg-teal-500/20 text-teal-300 flex items-center justify-center mb-4">
                <UIcon name="i-lucide-sparkles" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-white mb-2">Modern Clinical Standards</h3>
              <p class="text-teal-100 text-sm leading-relaxed">
                Located in DHA Phase 8, our facility features top-notch dental equipment, immaculate hygiene standards, and efficient scheduling.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-12 bg-slate-900 border-t border-slate-800 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6 text-center md:text-left">
          <div>
            <h2 class="text-2xl sm:text-3xl font-bold tracking-tight text-white">Ready for your dental checkup or consultation?</h2>
            <p class="text-slate-400 text-sm mt-1">Book your visit at Kaizen Dental Studio in DHA Phase 8, Karachi.</p>
          </div>
          <div class="flex items-center gap-4 shrink-0">
            <a :href="formattedPhoneHref" class="px-6 py-3 rounded-xl bg-teal-600 hover:bg-teal-500 text-white font-semibold text-sm transition-all shadow-md">
              Call {{ phone }}
            </a>
            <a href="#contact" class="px-6 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 text-white border border-slate-700 font-semibold text-sm transition-all">
              Send Message
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <div class="inline-flex items-center gap-2 text-teal-700 text-sm font-semibold tracking-wide uppercase mb-2">
                <UIcon name="i-lucide-star" class="size-4" aria-hidden="true" />
                <span>Selected Patient Reviews</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                What Our Patients Say
              </h2>
            </div>

            <!-- Overall Rating Summary Card -->
            <div class="flex items-center gap-4 p-4 rounded-xl bg-white border border-slate-200 shadow-2xs">
              <div class="text-4xl font-extrabold text-teal-700">{{ reviewRating.toFixed(1) }}</div>
              <div>
                <div class="flex text-amber-400 text-sm">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" v-for="n in 5" :key="n" />
                </div>
                <div class="text-xs text-slate-500 font-medium mt-0.5">Based on {{ reviewCount }} Google Reviews</div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="r in reviewsList"
              :key="r.id"
              class="p-6 rounded-2xl bg-white border border-slate-200/90 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="r.profilePic"
                      :src="r.profilePic"
                      :alt="r.name"
                      class="size-10 rounded-full object-cover border border-slate-200"
                      loading="lazy"
                      @error="handleImageError"
                    />
                    <div v-else class="size-10 rounded-full bg-teal-700 text-white font-bold text-xs flex items-center justify-center">
                      {{ getInitials(r.name) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm leading-tight">{{ r.name }}</h3>
                      <span class="text-xs text-slate-400">{{ r.dateStr }}</span>
                    </div>
                  </div>
                  <div class="flex text-amber-400">
                    <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400" aria-hidden="true" v-for="n in r.rating" :key="n" />
                  </div>
                </div>
                <p class="text-slate-600 text-sm leading-relaxed whitespace-pre-line">
                  "{{ r.text }}"
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span class="flex items-center gap-1">
                  <UIcon name="i-lucide-check-circle2" class="size-3.5 text-teal-600" aria-hidden="true" />
                  Verified Review
                </span>
                <span>Google</span>
              </div>
            </div>
          </div>

          <!-- Direct Google Maps Review Link -->
          <div class="text-center mt-12">
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm font-semibold text-teal-700 hover:text-teal-800">
              <span>Read all reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
            </a>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 sm:py-24 bg-white border-y border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <div class="inline-flex items-center gap-2 text-teal-700 text-sm font-semibold tracking-wide uppercase mb-2">
              <UIcon name="i-lucide-clock" class="size-4" aria-hidden="true" />
              <span>Clinic Schedule</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-base mt-2">
              All visits are scheduled according to local Karachi time (Asia/Karachi).
            </p>
          </div>

          <div class="bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden divide-y divide-slate-200 shadow-2xs">
            <div
              v-for="item in scheduleDays"
              :key="item.day"
              class="px-6 py-4 flex items-center justify-between transition-colors"
              :class="item.day === todayName ? 'bg-teal-50/80 font-bold text-teal-900' : 'text-slate-700'"
            >
              <div class="flex items-center gap-3">
                <span class="text-base font-semibold">{{ item.day }}</span>
                <span v-if="item.day === todayName" class="px-2 py-0.5 rounded-md bg-teal-700 text-white text-xs font-bold uppercase tracking-wider">
                  Today
                </span>
              </div>
              <span class="text-sm font-medium" :class="item.hours === 'Closed' ? 'text-rose-600 font-semibold' : ''">
                {{ item.hours }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Address details -->
            <div class="lg:col-span-5 flex flex-col gap-6">
              <div class="inline-flex items-center gap-2 text-teal-700 text-sm font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
                <span>Our Location</span>
              </div>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Visit Our Studio in DHA Phase 8
              </h2>

              <div class="space-y-4 text-slate-600 text-sm">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-building" class="size-5 text-teal-700 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="font-bold text-slate-900 block">Clinic Address:</span>
                    <p class="mt-0.5 leading-relaxed">{{ fullAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-700 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <span class="font-bold text-slate-900 block">Telephone:</span>
                    <a :href="formattedPhoneHref" class="text-teal-700 hover:underline font-medium">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm transition-all shadow-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Embed -->
            <div class="lg:col-span-7">
              <div class="overflow-hidden rounded-2xl border border-slate-300 shadow-md aspect-16/10 bg-slate-200">
                <iframe
                  v-if="mapIframeUrl"
                  :src="mapIframeUrl"
                  width="100%"
                  height="100%"
                  style="border: 0"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Kaizen Dental Studio Google Maps location"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-slate-500 text-sm">
                  Map visualization location unavailable.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white border-y border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <div class="inline-flex items-center gap-2 text-teal-700 text-sm font-semibold tracking-wide uppercase mb-2">
              <UIcon name="i-lucide-help-circle" class="size-4" aria-hidden="true" />
              <span>Patient Information</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-slate-50 rounded-xl border border-slate-200 overflow-hidden [&[open]]:border-teal-600 transition-all"
            >
              <summary class="flex items-center justify-between p-5 font-semibold text-slate-900 cursor-pointer list-none focus:outline-hidden focus:bg-slate-100">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" aria-hidden="true" />
              </summary>
              <div class="px-5 pb-5 text-slate-600 text-sm leading-relaxed border-t border-slate-200/50 pt-3">
                {{ item.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 flex flex-col justify-between">
              <div>
                <div class="inline-flex items-center gap-2 text-teal-700 text-sm font-semibold tracking-wide uppercase mb-2">
                  <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
                  <span>Get In Touch</span>
                </div>
                <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight mb-4">
                  Schedule Your Appointment
                </h2>
                <p class="text-slate-600 text-base leading-relaxed mb-8">
                  Have questions about a dental treatment or want to schedule a visit? Fill out the form or reach out directly to our clinic staff.
                </p>

                <div class="space-y-6">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <div class="font-bold text-slate-900 text-sm">Call Us</div>
                      <a :href="formattedPhoneHref" class="text-teal-700 hover:underline font-medium text-base">{{ phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <div class="font-bold text-slate-900 text-sm">Location</div>
                      <p class="text-slate-600 text-sm mt-0.5">{{ fullAddress }}</p>
                    </div>
                  </div>
                </div>
              </div>

              <div class="mt-8 p-6 rounded-2xl bg-teal-900 text-white">
                <div class="font-bold text-base mb-1">Direct Clinic Line</div>
                <p class="text-xs text-teal-200 mb-4">Speak directly with our administrative team during working hours.</p>
                <a :href="formattedPhoneHref" class="w-full inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-500 font-semibold text-sm text-white transition-all">
                  <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
                  <span>Call {{ phone }}</span>
                </a>
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-md">
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-slate-500 text-sm mb-6">
                  Fill out your details below. This form prepares your message directly for our clinical reception.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot Input -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-field">Do not fill this out</label>
                    <input
                      id="website-field"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Name Input -->
                  <div>
                    <label for="form-name" class="block text-sm font-semibold text-slate-900 mb-1.5">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="form-name"
                      v-model="formState.name"
                      type="text"
                      name="name"
                      autocomplete="name"
                      required
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-slate-900 placeholder:text-slate-400 text-sm transition-all"
                      :class="formErrors.name ? 'border-rose-500 focus:border-rose-500 focus:ring-rose-500/20' : ''"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                      placeholder="e.g. Muhammad Ali"
                    />
                    <p v-if="formErrors.name" id="err-name" class="mt-1.5 text-xs text-rose-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Input -->
                  <div>
                    <label for="form-email" class="block text-sm font-semibold text-slate-900 mb-1.5">
                      Email Address <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="form-email"
                      v-model="formState.email"
                      type="email"
                      name="email"
                      autocomplete="email"
                      required
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-slate-900 placeholder:text-slate-400 text-sm transition-all"
                      :class="formErrors.email ? 'border-rose-500 focus:border-rose-500 focus:ring-rose-500/20' : ''"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'err-email' : undefined"
                      placeholder="e.g. ali@example.com"
                    />
                    <p v-if="formErrors.email" id="err-email" class="mt-1.5 text-xs text-rose-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone Input -->
                  <div>
                    <label for="form-phone" class="block text-sm font-semibold text-slate-900 mb-1.5">
                      Phone Number <span class="text-slate-400 text-xs font-normal">(Optional)</span>
                    </label>
                    <input
                      id="form-phone"
                      v-model="formState.phone"
                      type="tel"
                      name="tel"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-slate-900 placeholder:text-slate-400 text-sm transition-all"
                      placeholder="e.g. +92 300 1234567"
                    />
                  </div>

                  <!-- Message Textarea -->
                  <div>
                    <label for="form-message" class="block text-sm font-semibold text-slate-900 mb-1.5">
                      Your Message or Inquiry <span class="text-rose-500">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="formState.message"
                      name="message"
                      rows="4"
                      required
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 text-slate-900 placeholder:text-slate-400 text-sm transition-all"
                      :class="formErrors.message ? 'border-rose-500 focus:border-rose-500 focus:ring-rose-500/20' : ''"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-msg' : undefined"
                      placeholder="Describe the service or consultation you are looking for..."
                    ></textarea>
                    <p v-if="formErrors.message" id="err-msg" class="mt-1.5 text-xs text-rose-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <p class="text-xs text-slate-500">
                    Note: Submitting this form opens your device's default email client with your message pre-filled.
                  </p>

                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-teal-700 hover:bg-teal-800 disabled:bg-slate-400 text-white font-semibold text-base transition-all shadow-md focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Open Email App to Send</span>
                  </button>

                  <!-- Feedback Notification -->
                  <div
                    v-if="formFeedbackMessage"
                    aria-live="polite"
                    class="p-4 rounded-xl text-sm"
                    :class="formStatus === 'success' ? 'bg-teal-50 text-teal-900 border border-teal-200' : 'bg-rose-50 text-rose-900 border border-rose-200'"
                  >
                    {{ formFeedbackMessage }}
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 text-sm py-12 border-t border-slate-800 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          <!-- Col 1: Title & Info -->
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-2 text-white font-bold text-xl">
              <div class="size-8 rounded-lg bg-teal-600 text-white flex items-center justify-center font-extrabold text-base">
                K
              </div>
              <span>{{ title }}</span>
            </div>
            <p class="text-slate-400 text-xs sm:text-sm leading-relaxed max-w-md">
              A modern 5-star dental clinic in DHA Phase 8, Karachi. Providing gentle, high-standard general, pediatric, restorative, and orthodontic care.
            </p>
            <div class="text-xs text-slate-500">
              Office 301 Building, 204-C Al-Murtaza Commercial Ln 3, DHA Phase 8, Karachi, 75500, Pakistan
            </div>
          </div>

          <!-- Col 2: Quick Links -->
          <div>
            <div class="font-semibold text-white text-sm mb-3 uppercase tracking-wider">Navigation</div>
            <ul class="space-y-2 text-xs sm:text-sm">
              <li><a href="#about" class="hover:text-teal-400 transition-colors">About Studio</a></li>
              <li><a href="#services" class="hover:text-teal-400 transition-colors">Clinical Services</a></li>
              <li><a href="#reviews" class="hover:text-teal-400 transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-teal-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-teal-400 transition-colors">Location & Map</a></li>
              <li><a href="#contact" class="hover:text-teal-400 transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <!-- Col 3: Hours Summary -->
          <div>
            <div class="font-semibold text-white text-sm mb-3 uppercase tracking-wider">Hours Summary</div>
            <ul class="space-y-1.5 text-xs text-slate-400">
              <li class="flex justify-between"><span>Mon – Wed:</span> <span class="text-slate-200">10:00 AM – 7:00 PM</span></li>
              <li class="flex justify-between"><span>Thursday:</span> <span class="text-slate-200">10:30 AM – 7:00 PM</span></li>
              <li class="flex justify-between"><span>Friday:</span> <span class="text-slate-200">10:00 AM – 7:00 PM</span></li>
              <li class="flex justify-between"><span>Saturday:</span> <span class="text-slate-200">10:00 AM – 6:00 PM</span></li>
              <li class="flex justify-between"><span>Sunday:</span> <span class="text-rose-400">Closed</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <div>
            © {{ new Date().getFullYear() }} {{ title }}. All rights reserved.
          </div>
          <div>
            DHA Phase 8 Dental Care • Karachi, Pakistan
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BOTTOM ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a
          :href="formattedPhoneHref"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-700 text-white font-semibold text-sm shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Clinic</span>
        </a>
        <a
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white font-semibold text-sm shadow-xs"
        >
          <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
