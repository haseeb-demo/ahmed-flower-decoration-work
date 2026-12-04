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
  title: 'Ahmed Flower Decoration Work',
  category: 'Wedding service',
  categories: ['Wedding service'],
  address: '5th Shop, Ahmed Flower Decoration Work, Transformer Chowk Kurri Rd, near Super Cake Shop, Sadiqabad Rawalpindi, 46000, Pakistan',
  complete_address: {
    street: '5th Shop, Transformer Chowk Kurri Rd, near Super Cake Shop',
    borough: 'Sadiqabad',
    city: 'Rawalpindi',
    postal_code: '46000',
    state: '',
    country: 'PK'
  },
  latitude: 33.6330665,
  longitude: 73.0872495,
  phone: '+92 306 8510072',
  web_site: '',
  link: 'https://www.google.com/maps/place/Ahmed+Flower+Decoration+Work/data=!4m7!3m6!1s0x38df9536ac3d2657:0x9984cd3ece6cfe30!8m2!3d33.6330665!4d73.0872495!16s%2Fg%2F11q8k26b5m!19sChIJVyY9rDaV3zgRMP5szj7NhJk?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1',
  timezone: 'Asia/Karachi',
  review_count: 52,
  review_rating: 4.7,
  reviews_per_rating: { '1': 2, '2': 0, '3': 1, '4': 8, '5': 41 },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLd09dPUWilepSIFOJP_mmYisW6gqbLuXpY8KG07ovFIY5dRAnteF9KY4ddHTbchOetNLPhRJF-ma4ISQp4-a46XLAboUeg5sCs5UmOETa84Qx2NU-YCijtLUjLmJomil5SD2KoF=w408-h306-k-no',
  images: [],
  open_hours: {
    Monday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Friday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours']
  },
  user_reviews: [
    {
      Name: 'Tahir Bilal',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIXCLV9kri6zzwU_i4ktpbQuQuwKexKwBTzCOazEXxJSMKsug=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'They are providing very good services for fresh flowers decor and lighting serivces',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdvjB9FR24Iwzvp_fApYhtj5adu-rSeN9LKUpfozGlupp3ChQkA8j9hF6AJCOlfcJowFIl9AZSLgb3M5FdaxUg8oPu8m7lkRB0Ib66S2r47uq11WpSn2etglVb_GY94mxaknFtqOg=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcC5Aqij5Dac9g8Y8q3p79pwjg96jkJ6H11T_wircIOQHYG2ca04t_E09-8KDGyHenM6yx_mRBP6GUQg-TEnwqKpn4RBEPKAIqb2bI8nE51_RzEGeC9lI0wrimHGZzVenLy8UNq=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdWrXB0U0IIFjXU9LV8xV1RytE1Q84Z3RIyE62_Y36bcAEYeCl9F7_xi4YSDWblv5RX7VX14YdMdQP96POtXppbH2_nspdxucqyrd4XLB1ZIQCOr4MXKeiTFE_mUOPQcfoInOj6vQ=k-no'
      ],
      published_at: '2023-08-11T21:15:09.703356Z',
      language: 'en',
      text_original: 'They are providing very good services for fresh flowers decor and lighting serivces'
    },
    {
      Name: 'Huma Aslam',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUOg-AKLjXi8AUAfNC97TqL3oHS60vED0n-63mfARFCgRWhlzFY=s120-c-rp-mo-ba12-br100',
      Rating: 4,
      Description: 'He is honest and did great job. 👍🏻',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLcc9bUpeMTfVRbHMnZNHhrYjvzSXf37Nw8WJv3wfFLmN0ftcenhnQ9nXdfCf34T42XdwesZ4O8RcE_oGYIM7pd5MKuyLkZT1O2duOpdRfbT7-xqzipPgwVdt1AQ0R900uJWSFim=k-no'
      ],
      published_at: '2024-06-29T13:56:03.298641Z',
      language: 'en',
      text_original: 'He is honest and did great job. 👍🏻'
    },
    {
      Name: 'Abdullah Mughal',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIq5qy6DsJt9Do6ZjBj9fa-OqoaJ9PAtBs7hduY6O_UD4rTDQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Hi good worke',
      Images: null,
      published_at: '2024-06-30T17:30:19.957255Z',
      language: 'en',
      text_original: 'Hi good worke'
    },
    {
      Name: 'Salman Jutt',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIELgE35LQAEPmuQaFqYIi6T41RRbwV3AdKCsDSWlRRCta77w=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Super excillent....\nReally satisfied',
      Images: null,
      published_at: '2024-04-25T07:24:48.781139Z',
      language: 'en',
      text_original: 'Super excillent....\nReally satisfied'
    },
    {
      Name: 'Mansoor Ali',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocL-h_rJFAvEkqKqpBxErVy-3_HXTnuPAAF2-ATInlh1_L7Pyg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Excellent services 👌👍❤️',
      Images: null,
      published_at: '2023-03-18T08:18:02.525678Z',
      language: 'en',
      text_original: 'Excellent services 👌👍❤️'
    }
  ]
}

const brandColors = {
  '--brand': '#be123c',
  '--brand-dark': '#9f1239',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#881337'
}

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${business.title} | ${business.category} in ${business.complete_address.borough}`,
  description: `Professional wedding service specializing in fresh flower decoration and lighting services in ${business.complete_address.borough}, ${business.complete_address.city}. Rated ${business.review_rating} out of 5 stars by ${business.review_count} customers.`,
  ogTitle: `${business.title} | ${business.category}`,
  ogDescription: `Wedding floral decoration and event lighting in ${business.complete_address.city}. Rated ${business.review_rating}/5.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title}`,
  twitterDescription: `Wedding floral and lighting service in ${business.complete_address.city}.`
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.borough,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

const mobileMenuOpen = ref(false)
const currentDayOfWeek = ref<string | null>(null)
const expandedReviews = ref<Record<number, boolean>>({})

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone })
    currentDayOfWeek.value = formatter.format(new Date())
  } catch {
    currentDayOfWeek.value = null
  }
})

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code
  ].filter(Boolean)
  return parts.join(', ')
})

const cleanPhoneHref = computed(() => {
  return 'tel:' + business.phone.replace(/[^\d+]/g, '')
})

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(cleanAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return ''
})

const allGalleryImages = computed(() => {
  const list: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    list.push({ url: business.thumbnail, alt: `${business.title} – ${business.category}` })
  }
  business.user_reviews.forEach((rev) => {
    if (rev.Images) {
      rev.Images.forEach((imgUrl) => {
        list.push({ url: imgUrl, alt: `Photo shared by ${rev.Name} in a Google review` })
      })
    }
  })
  return list
})

const ratingPercentages = computed(() => {
  const total = business.review_count || 1
  const counts = business.reviews_per_rating
  return {
    5: Math.round(((counts['5'] || 0) / total) * 100),
    4: Math.round(((counts['4'] || 0) / total) * 100),
    3: Math.round(((counts['3'] || 0) / total) * 100),
    2: Math.round(((counts['2'] || 0) / total) * 100),
    1: Math.round(((counts['1'] || 0) / total) * 100)
  }
})

const formatDate = (dateStr: string) => {
  try {
    const d = new Date(dateStr)
    return d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
  } catch {
    return ''
  }
}

const toggleReviewExpand = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

const handleImageError = (e: Event) => {
  const target = e.target as HTMLElement
  const wrapper = target.closest('.image-card-wrapper')
  if (wrapper) {
    wrapper.remove()
  } else {
    target.style.display = 'none'
  }
}

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Gallery', href: '#gallery' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Hours', href: '#hours' },
  { label: 'Visit', href: '#visit' }
]
</script>

<template>
  <div :style="brandColors" class="min-h-dvh bg-white text-zinc-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand)">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="font-serif text-lg sm:text-xl font-medium tracking-tight text-zinc-900 hover:text-(--brand) transition-colors">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-zinc-600 hover:text-zinc-900 transition-colors">
            {{ link.label }}
          </a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a :href="cleanPhoneHref" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-md text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 text-zinc-700 hover:text-zinc-900 focus:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-md"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          v-for="link in navLinks"
          :key="link.href"
          :href="link.href"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          {{ link.label }}
        </a>
        <div class="pt-2">
          <a :href="cleanPhoneHref" class="w-full flex items-center justify-center px-4 py-2 text-sm font-medium rounded-md text-white bg-(--brand) hover:bg-(--brand-dark)">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative pt-16 pb-20 lg:pt-24 lg:pb-32 overflow-hidden bg-zinc-50 border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" />
                {{ business.review_rating }} Rating · {{ business.review_count }} Google Reviews
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-normal tracking-tight text-zinc-900 text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg text-zinc-600 max-w-2xl leading-relaxed">
                Exceptional wedding floral decoration and event lighting services located in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Trusted by couples for stunning fresh arrangements and memorable celebrations.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a :href="cleanPhoneHref" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-md text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" />
                  Contact for Booking
                </a>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-6 py-3 text-base font-medium rounded-md text-zinc-700 bg-white border border-zinc-300 hover:bg-zinc-50 transition-colors shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" />
                  Get Directions
                </a>
              </div>

              <div class="pt-6 border-t border-zinc-200 grid grid-cols-2 sm:grid-cols-3 gap-6 text-sm text-zinc-600">
                <div>
                  <span class="block font-semibold text-zinc-900">Category</span>
                  {{ business.category }}
                </div>
                <div>
                  <span class="block font-semibold text-zinc-900">Location</span>
                  {{ business.complete_address.borough }}, {{ business.complete_address.city }}
                </div>
                <div>
                  <span class="block font-semibold text-zinc-900">Availability</span>
                  Open 24 Hours
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-xl overflow-hidden shadow-2xl bg-zinc-200 aspect-[4/3] border border-zinc-200/80 image-card-wrapper">
                <img
                  v-if="business.thumbnail"
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="800"
                  height="600"
                  decoding="async"
                  fetchpriority="high"
                  class="w-full h-full object-cover"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x divide-zinc-100 [&:not(:first-child)]:border-l md:divide-x-0 md:border-l-0">
            <div class="px-2">
              <div class="text-2xl font-serif font-bold text-zinc-900">{{ business.review_rating }} / 5.0</div>
              <div class="text-xs text-zinc-500 mt-1 uppercase tracking-wider">Overall Google Rating</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-serif font-bold text-zinc-900">{{ business.review_count }}</div>
              <div class="text-xs text-zinc-500 mt-1 uppercase tracking-wider">Verified Reviews</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-serif font-bold text-zinc-900">{{ business.complete_address.borough }}</div>
              <div class="text-xs text-zinc-500 mt-1 uppercase tracking-wider">Neighborhood</div>
            </div>
            <div class="px-2">
              <div class="text-2xl font-serif font-bold text-zinc-900">24/7</div>
              <div class="text-xs text-zinc-500 mt-1 uppercase tracking-wider">Service Hours</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">About Us</h2>
              <h3 class="text-3xl sm:text-4xl font-serif text-zinc-900 tracking-tight">
                Crafting memorable wedding floral designs & event lighting
              </h3>
              <p class="text-zinc-600 leading-relaxed text-base sm:text-lg">
                Located conveniently at Transformer Chowk Kurri Rd in Sadiqabad, Rawalpindi, Ahmed Flower Decoration Work provides specialized professional services for fresh flower decoration and lighting. Reviewers frequently note honest craftsmanship and reliable, high-standard event setups.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="w-5 h-5 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-star" class="w-3.5 h-3.5" />
                  </div>
                  <span>Fresh flower arrangements tailored for weddings and celebrations</span>
                </div>
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="w-5 h-5 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-star" class="w-3.5 h-3.5" />
                  </div>
                  <span>Professional event lighting services</span>
                </div>
                <div class="flex items-center gap-3 text-zinc-700">
                  <div class="w-5 h-5 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-star" class="w-3.5 h-3.5" />
                  </div>
                  <span>Committed customer service praised for honesty and dedication</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-zinc-50 border border-zinc-200 rounded-2xl p-8 shadow-xs space-y-6">
                <h4 class="text-xl font-serif font-medium text-zinc-900">Quick Contact & Location</h4>
                <div class="space-y-4 text-sm text-zinc-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-zinc-400 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-zinc-900">Address</strong>
                      {{ cleanAddress }}
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-zinc-400 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-zinc-900">Phone</strong>
                      <a :href="cleanPhoneHref" class="text-(--brand) hover:underline">{{ business.phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-clock" class="w-5 h-5 text-zinc-400 shrink-0 mt-0.5" />
                    <div>
                      <strong class="block text-zinc-900">Hours</strong>
                      Open 24 hours, Monday through Sunday
                    </div>
                  </div>
                </div>
                <div class="pt-4 border-t border-zinc-200">
                  <a :href="cleanPhoneHref" class="w-full flex items-center justify-center px-4 py-2.5 text-sm font-medium rounded-md text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
                    <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" />
                    Call {{ business.phone }}
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-t border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Our Offerings</h2>
            <h3 class="text-3xl sm:text-4xl font-serif text-zinc-900 tracking-tight">Specialized Wedding Services</h3>
            <p class="text-zinc-600">Focused expertise dedicated to making your celebrations extraordinary.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white p-8 rounded-xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-serif text-zinc-900">Fresh Flower Decoration</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Custom fresh floral designs for wedding venues, stages, cars, and celebration spaces, praised by clients for exceptional visual appeal and quality.
              </p>
            </div>

            <div class="bg-white p-8 rounded-xl border border-zinc-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-star" class="w-6 h-6" />
              </div>
              <h4 class="text-xl font-serif text-zinc-900">Event Lighting Services</h4>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Atmospheric lighting setups designed to elevate your wedding venue and create a warm, inviting environment for your guests.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="allGalleryImages.length > 0" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Visual Gallery</h2>
            <h3 class="text-3xl sm:text-4xl font-serif text-zinc-900 tracking-tight">Photos Shared by Guests on Google</h3>
            <p class="text-zinc-600">Real glimpses of decor and lighting work from recent client events.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in allGalleryImages.slice(0, 9)" :key="idx" class="relative rounded-xl overflow-hidden shadow-sm bg-zinc-100 aspect-[4/3] border border-zinc-200 image-card-wrapper">
              <img
                :src="img.url"
                :alt="img.alt"
                width="600"
                height="450"
                loading="lazy"
                decoding="async"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                @error="handleImageError"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Client Feedback Themes</h2>
            <h3 class="text-3xl sm:text-4xl font-serif text-zinc-900 tracking-tight">Why Couples Recommend Us</h3>
            <p class="text-zinc-600">Direct insights drawn from verified customer reviews.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl border border-zinc-200 shadow-xs space-y-4">
              <div class="text-(--brand-ink) font-serif text-4xl">“</div>
              <p class="text-zinc-700 italic text-sm">
                "They are providing very good services for fresh flowers decor and lighting serivces."
              </p>
              <div class="text-xs font-semibold text-zinc-900">— Tahir Bilal</div>
            </div>

            <div class="bg-white p-8 rounded-xl border border-zinc-200 shadow-xs space-y-4">
              <div class="text-(--brand-ink) font-serif text-4xl">“</div>
              <p class="text-zinc-700 italic text-sm">
                "He is honest and did great job. 👍🏻"
              </p>
              <div class="text-xs font-semibold text-zinc-900">— Huma Aslam</div>
            </div>

            <div class="bg-white p-8 rounded-xl border border-zinc-200 shadow-xs space-y-4">
              <div class="text-(--brand-ink) font-serif text-4xl">“</div>
              <p class="text-zinc-700 italic text-sm">
                "Super excillent.... Really satisfied"
              </p>
              <div class="text-xs font-semibold text-zinc-900">— Salman Jutt</div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Verified Feedback</h2>
              <h3 class="text-3xl sm:text-4xl font-serif text-zinc-900 tracking-tight">Google Customer Reviews</h3>
              <p class="text-zinc-600 text-sm">
                Rated <strong class="text-zinc-900">{{ business.review_rating }} out of 5</strong> across {{ business.review_count }} total reviews on Google Maps.
              </p>
              <div class="bg-zinc-50 p-6 rounded-xl border border-zinc-200 space-y-3">
                <div v-for="(pct, stars) in ratingPercentages" :key="stars" class="flex items-center gap-3 text-sm">
                  <span class="w-12 text-zinc-600 font-medium">{{ stars }} star</span>
                  <div class="flex-1 h-2.5 bg-zinc-200 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${pct}%` }"></div>
                  </div>
                  <span class="w-10 text-right text-zinc-500 text-xs">{{ pct }}%</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div v-for="(review, idx) in business.user_reviews" :key="idx" class="bg-zinc-50 p-6 rounded-xl border border-zinc-200 space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <div class="font-medium text-zinc-900">{{ review.Name }}</div>
                      <div class="text-xs text-zinc-500">{{ formatDate(review.published_at) }}</div>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="s in review.Rating" :key="s" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                </div>

                <p class="text-zinc-700 text-sm leading-relaxed whitespace-pre-line" :class="{ 'line-clamp-3': !expandedReviews[idx] }">
                  {{ review.text_original || review.Description }}
                </p>

                <button
                  v-if="(review.text_original || review.Description || '').length > 150"
                  type="button"
                  class="text-xs font-semibold text-(--brand) hover:underline focus:outline-hidden"
                  @click="toggleReviewExpand(idx)"
                >
                  {{ expandedReviews[idx] ? 'Show less' : 'Read more' }}
                </button>
              </div>

              <div class="pt-4 text-center">
                <a
                  v-if="business.link"
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center text-sm font-medium text-(--brand) hover:underline"
                >
                  Read all reviews on Google Maps
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4 ml-1" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Schedule</h2>
            <h3 class="text-3xl sm:text-4xl font-serif text-zinc-900 tracking-tight">Opening Hours</h3>
            <p class="text-zinc-600">Available throughout the week for your wedding planning and events.</p>
          </div>

          <div class="bg-white rounded-xl border border-zinc-200 overflow-hidden shadow-xs">
            <div
              v-for="(hoursList, day) in business.open_hours"
              :key="day"
              class="flex items-center justify-between px-6 py-4 border-b border-zinc-100 last:border-b-0 text-sm"
              :class="{ 'bg-(--brand-soft)/50 font-medium': currentDayOfWeek === day }"
            >
              <div class="flex items-center gap-2">
                <span class="text-zinc-900 font-medium">{{ day }}</span>
                <UBadge v-if="currentDayOfWeek === day" color="neutral" variant="subtle" size="xs">Today</UBadge>
              </div>
              <div class="text-zinc-600">
                <span v-for="(h, i) in hoursList" :key="i">{{ h }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us -->
      <section id="visit" class="py-20 lg:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Location & Contact</h2>
              <h3 class="text-3xl sm:text-4xl font-serif text-zinc-900 tracking-tight">Visit Our Shop</h3>
              <p class="text-zinc-600 text-sm leading-relaxed">
                Drop by our location or give us a call to discuss your wedding floral decoration and lighting requirements.
              </p>

              <div class="space-y-4 text-sm text-zinc-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-zinc-400 shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-zinc-900">Address</strong>
                    {{ cleanAddress }}
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-zinc-400 shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-zinc-900">Phone</strong>
                    <a :href="cleanPhoneHref" class="text-(--brand) hover:underline">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center px-5 py-2.5 text-sm font-medium rounded-md text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-xl overflow-hidden shadow-md border border-zinc-200 aspect-[16/10] bg-zinc-100">
                <iframe
                  v-if="mapEmbedUrl"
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
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="md:col-span-2 space-y-4">
            <div class="font-serif text-xl font-medium text-white">{{ business.title }}</div>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional wedding flower decoration and lighting services located in {{ business.complete_address.borough }}, {{ business.complete_address.city }}.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Contact</div>
            <ul class="space-y-2 text-sm">
              <li>
                <a :href="cleanPhoneHref" class="hover:text-white transition-colors">{{ business.phone }}</a>
              </li>
              <li>
                <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">View on Google Maps</a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</div>
          <div class="flex items-center gap-4">
            <a v-if="business.link" :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-zinc-400">Google Maps Listing</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
</script>
