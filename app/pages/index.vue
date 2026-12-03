<script setup>
import { ref } from 'vue'

const services = [
  {
    title: 'Electrical Repairs & Installation',
    desc: 'Expert troubleshooting, wiring, breaker panel upgrades, lighting installation, and urgent electrical fault resolution.',
    icon: 'i-lucide-zap',
    badge: '24/7 Available'
  },
  {
    title: 'Plumbing & Pipe Fitting',
    desc: 'Professional leak detection, pipe repairs, faucet & fixture installations, geyser installation, and drain maintenance.',
    icon: 'i-lucide-wrench',
    badge: 'Certified Experts'
  },
  {
    title: 'Emergency Maintenance',
    desc: 'Round-the-clock emergency response for short circuits, major water leaks, and sudden utility failures in D-12 & Islamabad.',
    icon: 'i-lucide-shield-alert',
    badge: 'Rapid Dispatch'
  },
  {
    title: 'Commercial & Residential',
    desc: 'Comprehensive maintenance contracts and prompt on-call services for homes, apartments, offices, and commercial shops.',
    icon: 'i-lucide-home',
    badge: 'Trusted Quality'
  }
]

const reviews = [
  {
    name: 'Malik Sb',
    rating: 5,
    text: 'Very cooperative service 👍',
    time: '2 months ago'
  },
  {
    name: 'M Jani',
    rating: 5,
    text: 'Masha Allah very nice service',
    time: '8 months ago'
  },
  {
    name: 'Shahid Chaudhry',
    rating: 5,
    text: 'An experienced electrician, perfect in resolving electricity problems',
    time: '8 months ago'
  }
]

const form = ref({
  name: '',
  phone: '',
  service: 'Electrical Service',
  message: ''
})

const submitted = ref(false)

const handleSubmit = () => {
  if (!form.value.name || !form.value.phone) return
  submitted.value.load = true
  setTimeout(() => {
    submitted.value = true
  }, 600)
}
</script>

<template>
  <UApp>
    <div class="min-h-screen bg-default text-highlighted font-sans selection:bg-primary selection:text-white">
      
      <!-- Header / Navigation -->
      <header class="sticky top-0 z-50 backdrop-blur-xl bg-default/80 border-b border-muted">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center text-primary">
              <UIcon name="i-lucide-zap" class="w-6 h-6" />
            </div>
            <div>
              <span class="font-bold text-lg tracking-tight block leading-tight">Unique Electric & Plumbing</span>
              <span class="text-xs text-muted font-medium">Swiss Center, D-12 Markaz, Islamabad</span>
            </div>
          </div>

          <div class="hidden md:flex items-center gap-8 text-sm font-medium text-muted">
            <a href="#services" class="hover:text-default transition-colors">Services</a>
            <a href="#about" class="hover:text-default transition-colors">About</a>
            <a href="#reviews" class="hover:text-default transition-colors">Reviews</a>
            <a href="#contact" class="hover:text-default transition-colors">Contact</a>
          </div>

          <div class="flex items-center gap-4">
            <UButton
              to="tel:+923129200796"
              color="neutral"
              variant="subtle"
              icon="i-lucide-phone-call"
              class="hidden sm:inline-flex font-semibold"
            >
              +92 312 9200796
            </UButton>
            <UButton
              to="#contact"
              color="primary"
              icon="i-lucide-calendar"
            >
              Book Service
            </UButton>
          </div>
        </div>
      </header>

      <!-- Hero Section -->
      <section class="relative overflow-hidden py-24 lg:py-32 border-b border-muted">
        <div class="absolute inset-0 bg-gradient-to-b from-primary/5 via-transparent to-transparent pointer-events-none"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-primary/10 text-primary text-xs font-semibold tracking-wide">
                <span class="w-2 h-2 rounded-full bg-primary animate-pulse"></span>
                Open 24 Hours • Available 7 Days a Week
              </div>
              
              <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight leading-[1.1]">
                Professional <span class="text-primary">Electric & Plumbing</span> Services in Islamabad
              </h1>
              
              <p class="text-lg text-muted max-w-2xl leading-relaxed">
                Expert solutions for all residential and commercial electrical faults, plumbing repairs, and emergency installations. Fast response times right from D-12 Markaz.
              </p>

              <div class="flex flex-wrap gap-4 pt-2">
                <UButton
                  to="tel:+923129200796"
                  size="xl"
                  color="primary"
                  icon="i-lucide-phone-call"
                >
                  Call Now: +92 312 9200796
                </UButton>
                <UButton
                  to="#contact"
                  size="xl"
                  color="neutral"
                  variant="subtle"
                  icon="i-lucide-wrench"
                >
                  Request Technician
                </UButton>
              </div>

              <div class="grid grid-cols-3 gap-6 pt-6 border-t border-muted/60">
                <div>
                  <div class="text-2xl font-bold text-highlighted">5.0 ★</div>
                  <div class="text-xs text-muted mt-1">Google Rating (3 Reviews)</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-highlighted">24/7</div>
                  <div class="text-xs text-muted mt-1">Emergency Support</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-highlighted">D-12</div>
                  <div class="text-xs text-muted mt-1">Central Location</div>
                </div>
              </div>
            </div>

            <!-- Hero Visual Card -->
            <div class="lg:col-span-5">
              <div class="relative bg-elevated rounded-3xl p-8 border border-muted shadow-2xl overflow-hidden group">
                <div class="absolute -right-16 -bottom-16 w-64 h-64 bg-primary/10 rounded-full blur-3xl pointer-events-none"></div>
                
                <div class="relative z-10 space-y-6">
                  <div class="flex items-center justify-between">
                    <span class="text-xs font-bold uppercase tracking-wider text-muted">Shop 38, Swiss Center</span>
                    <UBadge color="success" variant="subtle">Open Now</UBadge>
                  </div>

                  <div class="space-y-3">
                    <h3 class="text-2xl font-bold">Unique Electric & Plumbing</h3>
                    <p class="text-sm text-muted leading-relaxed">
                      Located in Swiss Center, D-12 Markaz D 12/2 D-12, Islamabad, 44000, Pakistan. Providing reliable workmanship for your home or business.
                    </p>
                  </div>

                  <div class="space-y-3 pt-2">
                    <div class="flex items-center gap-3 text-sm">
                      <div class="w-8 h-8 rounded-lg bg-primary/10 flex items-center justify-center text-primary shrink-0">
                        <UIcon name="i-lucide-map-pin" class="w-4 h-4" />
                      </div>
                      <span class="text-muted truncate">Shop 38, Swiss Center, D-12 Markaz, Islamabad</span>
                    </div>

                    <div class="flex items-center gap-3 text-sm">
                      <div class="w-8 h-8 rounded-lg bg-primary/10 flex items-center justify-center text-primary shrink-0">
                        <UIcon name="i-lucide-clock" class="w-4 h-4" />
                      </div>
                      <span class="text-muted">Monday – Sunday: Open 24 Hours</span>
                    </div>

                    <div class="flex items-center gap-3 text-sm">
                      <div class="w-8 h-8 rounded-lg bg-primary/10 flex items-center justify-center text-primary shrink-0">
                        <UIcon name="i-lucide-phone" class="w-4 h-4" />
                      </div>
                      <span class="text-muted font-medium">+92 312 9200796</span>
                    </div>
                  </div>

                  <div class="pt-4">
                    <UButton
                      to="https://www.google.com/maps/place/unique+electric+and+plumberig+services/data=!4m7!3m6!1s0x38dfbd72fdeef5dd:0xaf7daeda0cb13cad!8m2!3d33.7059961!4d72.9460366!16s%2Fg%2F11n4vpzggg!19sChIJ3fXu_XK93zgRrTyxDNqufa8?authuser=0&hl=en&g_ep=EgoyMDI2MTEzMC4wIJJjKgBIAVAD&rclk=1"
                      target="_blank"
                      color="neutral"
                      variant="outline"
                      block
                      icon="i-lucide-external-link"
                    >
                      View on Google Maps
                    </UButton>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-muted/20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">Our Professional Services</h2>
            <p class="text-muted text-lg">
              Experienced professionals equipped to handle all your electrical and plumbing needs promptly and efficiently.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="(service, idx) in services"
              :key="idx"
              class="bg-default rounded-2xl p-6 border border-muted hover:border-primary/50 transition-all duration-300 shadow-sm flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="w-12 h-12 rounded-xl bg-primary/10 flex items-center justify-center text-primary">
                    <UIcon :name="service.icon" class="w-6 h-6" />
                  </div>
                  <UBadge variant="subtle" color="primary">{{ service.badge }}</UBadge>
                </div>
                <h3 class="text-xl font-bold">{{ service.title }}</h3>
                <p class="text-sm text-muted leading-relaxed">{{ service.desc }}</p>
              </div>
              <div class="pt-6 mt-6 border-t border-muted/60">
                <UButton
                  to="#contact"
                  color="neutral"
                  variant="ghost"
                  block
                  icon="i-lucide-arrow-right"
                  trailing
                >
                  Inquire Now
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Why Us Section -->
      <section id="about" class="py-24 border-b border-muted">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-primary/10 text-primary text-xs font-semibold tracking-wide">
                Why Choose Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
                Experienced & Trusted Local Experts in Islamabad
              </h2>
              <p class="text-muted leading-relaxed">
                When unexpected electrical faults or plumbing emergencies occur, you need reliable help fast. Based in Swiss Center, D-12 Markaz, Unique Electric & Plumbing Services delivers prompt, cooperative, and expert solutions for homes and businesses across Islamabad.
              </p>

              <div class="grid sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-success/10 text-success flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-sm">Experienced Technicians</h4>
                    <p class="text-xs text-muted mt-0.5">Skilled in complex electrical & plumbing issues.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-success/10 text-success flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-sm">Available 24/7</h4>
                    <p class="text-xs text-muted mt-0.5">Round-the-clock emergency assistance.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-success/10 text-success flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-sm">Cooperative Service</h4>
                    <p class="text-xs text-muted mt-0.5">Friendly, customer-first professional attitude.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-success/10 text-success flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h4 class="font-semibold text-sm">Convenient Location</h4>
                    <p class="text-xs text-muted mt-0.5">Easily accessible in D-12 Markaz, Islamabad.</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton
                  to="tel:+923129200796"
                  color="primary"
                  icon="i-lucide-phone-call"
                >
                  Speak with Us Directly
                </UButton>
              </div>
            </div>

            <div class="bg-elevated rounded-3xl p-8 border border-muted space-y-6">
              <h3 class="text-2xl font-bold">Quick Contact Details</h3>
              
              <div class="space-y-4 text-sm">
                <div class="flex items-center gap-4 p-4 rounded-xl bg-default border border-muted">
                  <div class="w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center text-primary shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-muted font-medium">Phone / WhatsApp</div>
                    <a href="tel:+923129200796" class="font-bold text-base hover:text-primary transition-colors">+92 312 9200796</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-xl bg-default border border-muted">
                  <div class="w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center text-primary shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-muted font-medium">Address</div>
                    <div class="font-semibold text-highlighted">Shop 38, Swiss Center, D-12 Markaz, Islamabad</div>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-xl bg-default border border-muted">
                  <div class="w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center text-primary shrink-0">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs text-muted font-medium">Working Hours</div>
                    <div class="font-semibold text-success">Open 24 Hours (Mon – Sun)</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-24 bg-muted/20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-1 bg-amber-500/10 text-amber-500 px-3 py-1 rounded-full text-xs font-bold">
              ★ 5.0 Star Rated on Google
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">What Our Customers Say</h2>
            <p class="text-muted text-lg">
              Read authentic feedback from satisfied clients who trusted us with their electrical and plumbing repairs.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div
              v-for="(review, idx) in reviews"
              :key="idx"
              class="bg-default rounded-2xl p-6 border border-muted shadow-sm flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <p class="text-sm text-highlighted italic">"{{ review.text }}"</p>
              </div>

              <div class="pt-4 border-t border-muted/60 flex items-center justify-between">
                <span class="font-bold text-sm">{{ review.name }}</span>
                <span class="text-xs text-muted">{{ review.time }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact / Booking Form Section -->
      <section id="contact" class="py-24 border-t border-muted">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-primary/10 text-primary text-xs font-semibold tracking-wide">
                Get In Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
                Need Immediate Assistance? Book a Technician Now
              </h2>
              <p class="text-muted leading-relaxed">
                Fill out the quick form or call us directly at <a href="tel:+923129200796" class="text-primary font-bold">+92 312 9200796</a>. We are available 24 hours a day to resolve your electrical and plumbing emergencies in Islamabad.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-3">
                  <div class="w-8 h-8 rounded-lg bg-primary/10 flex items-center justify-center text-primary">
                    <UIcon name="i-lucide-check-circle" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium">Quick dispatch for emergencies</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="w-8 h-8 rounded-lg bg-primary/10 flex items-center justify-center text-primary">
                    <UIcon name="i-lucide-check-circle" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium">Affordable and transparent pricing</span>
                </div>
                <div class="flex items-center gap-3">
                  <div class="w-8 h-8 rounded-lg bg-primary/10 flex items-center justify-center text-primary">
                    <UIcon name="i-lucide-check-circle" class="w-4 h-4" />
                  </div>
                  <span class="text-sm font-medium">Serving D-12 Markaz & surrounding areas</span>
                </div>
              </div>
            </div>

            <div class="bg-elevated rounded-3xl p-8 border border-muted shadow-xl">
              <form v-if="!submitted" @submit.prevent="handleSubmit" class="space-y-6">
                <h3 class="text-xl font-bold">Request Service</h3>
                
                <div class="space-y-2">
                  <label class="text-xs font-semibold text-muted uppercase">Your Name</label>
                  <UInput v-model="form.name" placeholder="Enter your full name" required size="lg" icon="i-lucide-user" />
                </div>

                <div class="space-y-2">
                  <label class="text-xs font-semibold text-muted uppercase">Phone Number</label>
                  <UInput v-model="form.phone" placeholder="+92 3XX XXXXXXX" required size="lg" icon="i-lucide-phone" />
                </div>

                <div class="space-y-2">
                  <label class="text-xs font-semibold text-muted uppercase">Service Required</label>
                  <USelect
                    v-model="form.service"
                    :items="['Electrical Repair & Maintenance', 'Plumbing & Pipe Fixing', 'Emergency Fault Resolution', 'General Inspection']"
                    size="lg"
                  />
                </div>

                <div class="space-y-2">
                  <label class="text-xs font-semibold text-muted uppercase">Message / Details</label>
                  <UTextarea v-model="form.message" placeholder="Describe the issue you are facing..." size="lg" />
                </div>

                <UButton type="submit" color="primary" block size="xl" icon="i-lucide-send">
                  Submit Request
                </UButton>
              </form>

              <div v-else class="text-center py-12 space-y-4">
                <div class="w-16 h-16 rounded-full bg-success/10 text-success flex items-center justify-center mx-auto">
                  <UIcon name="i-lucide-check" class="w-8 h-8" />
                </div>
                <h3 class="text-2xl font-bold">Request Received!</h3>
                <p class="text-sm text-muted">
                  Thank you for reaching out. We will contact you shortly or you can call us directly at <a href="tel:+923129200796" class="text-primary font-bold">+92 312 9200796</a>.
                </p>
                <UButton @click="submitted = false" color="neutral" variant="subtle">
                  Send Another Request
                </UButton>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="bg-elevated border-t border-muted py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-6">
          <div class="flex items-center gap-3">
            <div class="w-8 h-8 rounded-lg bg-primary/10 flex items-center justify-center text-primary">
              <UIcon name="i-lucide-zap" class="w-5 h-5" />
            </div>
            <div>
              <span class="font-bold text-sm block">Unique Electric & Plumbing Services</span>
              <span class="text-xs text-muted">Shop 38, Swiss Center, D-12 Markaz, Islamabad</span>
            </div>
          </div>

          <div class="text-xs text-muted text-center sm:text-right">
            <div>Open 24 Hours • Available 7 Days a Week</div>
            <div class="mt-1">Phone: <a href="tel:+923129200796" class="hover:text-primary font-medium">+92 312 9200796</a></div>
          </div>
        </div>
      </footer>

    </div>
  </UApp>
</template>
