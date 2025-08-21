<template>
  <div>
    <section
      class="min-h-screen py-32 bg-[url('~/assets/images/white_pattern_bg.jpg')] bg-cover bg-center bg-no-repeat">
      <Navbar />
      <div class="flex-col justify-center items-center text-center mx-auto max-w-4xl px-4">
        <h1 class="p-5 text-4xl font-bold text-gray-800 dark:text-gray-50">
          Welcome to Noble Wipe
        </h1>
        <p class="p-5 text-xl font-semibold text-center text-gray-500 dark:text-gray-300">
          UK's Fastest Growing Cleaning Agency<br /> providing exceptional cleaning services for your home and business.
        </p>
        <button color="info" class="rounded-md text-orange-50 bg-orange-500 hover:bg-orange-600 px-5 py-3">Get
          Started</button>
        <div class="my-8 w-full flex justify-center overflow-hidden">
          <img src="~/assets/images/noblewipe_hero.jpg" class="w-full rounded-md" alt="cleaning">
        </div>
      </div>
    </section>

    <section class="py-24 bg-white dark:bg-gray-800 px-4 sm:px-6 lg:px-8" id="services">
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold text-gray-900 dark:text-gray-50 mb-4">Our Services</h2>
        <p class="text-xl text-gray-600 dark:text-gray-300 max-w-3xl mx-auto">
          We provide comprehensive digital solutions to help your business grow and succeed in the modern marketplace.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          class="p-5 h-[200px] border border-gray-300 dark:border-gray-600 rounded-2xl hover:shadow-lg transform hover:-translate-y-2 transition-all duration-300 overflow-hidden">
          <House :size="32" class="mb-5 text-orange-500" />
          <h3 class="text-xl font-semibold text-gray-800 dark:text-gray-50">Residential Cleaning</h3>
          <p class="text-gray-600 dark:text-gray-300">Lorem ipsum dolor sit, amet consectetur adipisicing elit. Tempore,
            impedit.</p>
        </div>
        <div
          class="p-5 h-[200px] border border-gray-300 dark:border-gray-600 rounded-2xl hover:shadow-lg transform hover:-translate-y-2 transition-all duration-300 overflow-hidden">
          <Building :size="32" class="mb-5 text-orange-500" />
          <h3 class="text-xl font-semibold text-gray-800 dark:text-gray-50">Commercial Cleaning</h3>
          <p class="text-gray-600 dark:text-gray-300">Lorem ipsum dolor sit amet consectetur, adipisicing elit. Maiores,
            dolorem!</p>
        </div>
        <div
          class="p-5 h-[200px] border border-gray-300 dark:border-gray-600 rounded-2xl hover:shadow-lg transform hover:-translate-y-2 transition-all duration-300 overflow-hidden">
          <CarFront :size="32" class="mb-5 text-orange-500" />
          <h3 class="text-xl font-semibold text-gray-800 dark:text-gray-50">Car Washing</h3>
          <p class="text-gray-600 dark:text-gray-300">Lorem ipsum dolor, sit amet consectetur adipisicing elit. Facere,
            molestiae!</p>
        </div>
      </div>
    </section>

    <section class="py-24 bg-gray-50 dark:bg-gray-800 px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold text-gray-900 dark:text-gray-50 mb-4">What Our Clients Say</h2>
        <p class="text-xl text-gray-600 dark:text-gray-300 max-w-3xl mx-auto">
          Our clients love us! Here's what they have to say about our services.
        </p>
      </div>
      <!-- <UCarousel v-slot="{ item }" loop arrows dots :autoplay="{ delay: 5000 }" :items="items" class="max-w-5xl mx-auto"> -->
      <!-- <img :src="item" width="234" height="234" class="rounded-lg"> -->
      <!-- <div class="w-96 min-h-48 mb-5 p-5 bg-white rounded-lg shadow-lg">
          <p class="my-2 text-sm text-gray-500 dark:text-gray-400">{{ item.author }}</p>
          <p class="text-yellow-500">&#9733; &#9733; &#9733; &#9733; &#9733;</p>
          <p>{{ item.comment }}</p>
        </div> -->
      <!-- </UCarousel> -->
      <UCarousel v-slot="{ item }" :autoplay="{ delay: 5000 }" loop :items="items" class="w-full max-w-md mx-auto">
        <div class="w-full lg:w-96 min-h-48 mb-5 p-5 bg-white rounded-lg shadow-lg">
          <p class="my-2 text-sm text-gray-500 dark:text-gray-400">{{ item.author }}</p>
          <p class="text-yellow-500">&#9733; &#9733; &#9733; &#9733; &#9733;</p>
          <p>{{ item.comment }}</p>
        </div>
      </UCarousel>
    </section>

    <!-- Why Choose Us -->
    <section class="py-24 bg-white dark:bg-gray-800 px-4 sm:px-6 lg:px-8" id="about">
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold text-gray-900 dark:text-gray-50 mb-4">Why Choose Us?</h2>
        <p class="text-xl text-gray-600 dark:text-gray-300 max-w-3xl mx-auto">
          <span class="font-bold text-orange-500">NobleWipe</span> guarantees exceptional cleanliness, satisfaction, and
          a safe, spotless environment for your home.
        </p>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 p-5 max-w-4xl mx-auto">
        <div>
          <img src="~/assets/images/staff_handshake.jpg" alt="Cleaning Team"
            class="rounded-lg shadow-lg mb-5 w-full h-auto">
        </div>
        <div>
          <ul>
            <li class="mb-5 flex items-center">
              <p class="mr-3">
                <CircleCheckBig class="mb-5 text-green-500 text-5xl" />
              </p>
              <p>
                <span class="font-bold">Experienced Staff</span><br />
                Our dedicated team is committed to delivering exceptional cleaning services tailored to your needs.
                Whether you require a deep clean for your home or a thorough maintenance service for your office, we
                have you covered.
              </p>
            </li>
            <li class="mb-5 flex items-center">
              <p class="mr-3">
                <CircleCheckBig class="mb-5 text-green-500 text-5xl" />
              </p>
              <p>
                <span class="font-bold">Fast and Efficient</span><br />
                Our mobile car washing service ensures your vehicle shines as bright as your freshly cleaned home. With
                our
                recurring service options, you can enjoy peace of mind knowing that cleanliness is just a call away.
              </p>
            </li>
            <li class="mb-5 flex items-center">
              <p class="mr-3">
                <CircleCheckBig class="mb-5 text-green-500 text-5xl" />
              </p>
              <p>
                <span class="font-bold">Licensed and Insured</span><br />
                Trust our experienced staff to handle every corner with care and precision. We take pride in being
                licensed and insured, providing you with the confidence that your space is in good hands.
              </p>
            </li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Pricing -->
    <section class="bg-gray-50 py-20" id="pricing">
      <div class="max-w-7xl mx-auto px-6 lg:px-8">
        <div class="text-center mb-12">
          <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">
            Flexible Cleaning Plans
          </h2>
          <p class="mt-4 text-lg text-gray-600">
            Choose the perfect plan that fits your lifestyle. Cancel or change anytime.
          </p>
        </div>

        <div class="grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-3">
          <!-- Weekly Plan -->
          <div class="rounded-2xl border border-gray-200 bg-white p-8 shadow-sm flex flex-col">
            <h3 class="text-xl font-semibold text-gray-900">Weekly</h3>
            <p class="mt-4 text-4xl font-bold text-gray-900">£50<span class="text-lg font-normal"> /week</span></p>
            <ul class="mt-6 space-y-3 text-gray-600 flex-1">
              <li>✓ 1 deep cleaning session per week</li>
              <li>✓ Kitchen, bathroom, living room cleaning</li>
              <li>✓ Vacuuming & mopping</li>
              <li>✓ Trash removal</li>
              <li>✓ Priority scheduling</li>
              <li>✓ Free rescheduling (24h notice)</li>
            </ul>
            <button
              class="mt-6 w-full rounded-xl bg-orange-500 px-4 py-3 text-white font-medium hover:bg-orange-700 transition">
              Get Weekly Plan
            </button>
          </div>

          <!-- Monthly Plan -->
          <div class="rounded-2xl border-2 border-orange-500 bg-white p-8 shadow-lg flex flex-col">
            <h3 class="text-xl font-semibold text-gray-900">Monthly</h3>
            <p class="mt-4 text-4xl font-bold text-gray-900">£180<span class="text-lg font-normal"> /month</span></p>
            <ul class="mt-6 space-y-3 text-gray-600 flex-1">
              <li>✓ 4 sessions (1 per week)</li>
              <li>✓ Kitchen, bathroom, bedrooms, living room</li>
              <li>✓ Dusting, vacuuming, mopping</li>
              <li>✓ Trash removal & sanitization</li>
              <li>✓ Priority scheduling</li>
              <li>✓ Discounted add-ons</li>
            </ul>
            <button
              class="mt-6 w-full rounded-xl bg-orange-500 px-4 py-3 text-white font-medium hover:bg-orange-700 transition">
              Get Monthly Plan
            </button>
          </div>

          <!-- Yearly Plan -->
          <div class="rounded-2xl border border-gray-200 bg-white p-8 shadow-sm flex flex-col">
            <h3 class="text-xl font-semibold text-gray-900">Yearly</h3>
            <p class="mt-4 text-4xl font-bold text-gray-900">£2000<span class="text-lg font-normal"> /year</span></p>
            <ul class="mt-6 space-y-3 text-gray-600 flex-1">
              <li>✓ 52 weekly cleaning sessions</li>
              <li>✓ Full home cleaning (all rooms)</li>
              <li>✓ Carpet & upholstery deep clean (2x/year)</li>
              <li>✓ Free window cleaning (2x/year)</li>
              <li>✓ Dedicated cleaning team</li>
              <li>✓ VIP customer support</li>
              <li>✓ Exclusive discounts</li>
            </ul>
            <button
              class="mt-6 w-full rounded-xl bg-orange-500 px-4 py-3 text-white font-medium hover:bg-orange-700 transition">
              Get Yearly Plan
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Us -->
    <section class="relative bg-gradient-to-b from-white to-orange-50 bg-gray-50 py-16 px-6 lg:px-20" id="contact">
      <div class="max-w-7xl mx-auto grid grid-cols-1 lg:grid-cols-2 gap-12">

        <!-- Contact Info -->
        <div class="flex flex-col justify-center">
          <h2 class="text-3xl font-extrabold text-gray-900 sm:text-4xl">Contact Us</h2>
          <p class="mt-4 text-lg text-gray-600">
            Have a question or want to work together? Reach out to us and we'll get back to you as soon as possible.
          </p>

          <div class="mt-8 space-y-6">
            <div class="flex items-center space-x-4">
              <div class="p-3 bg-orange-100 rounded-lg">
                <AtSign class="h-6 w-6 text-orange-500" />
              </div>
              <p class="text-gray-700">admin@noblewipe.co.uk</p>
            </div>

            <div class="flex items-center space-x-4">
              <div class="p-3 bg-orange-100 rounded-lg">
                <Phone class="h-6 w-6 text-orange-500" />
              </div>
              <p class="text-gray-700">+44 07881156930</p>
            </div>

            <div class="flex items-center space-x-4">
              <div class="p-3 bg-orange-100 rounded-lg">
                <MapPin class="h-6 w-6 text-orange-500" />
              </div>
              <p class="text-gray-700">Manchester, United Kingdom</p>
            </div>
          </div>
        </div>

        <!-- Contact Form -->
        <div class="bg-white shadow-lg rounded-2xl p-8">
          <form class="space-y-6">
            <div>
              <label class="block text-sm font-medium text-gray-700">Name</label>
              <input type="text" placeholder="Your Name"
                class="px-3 py-2 mt-1 block outline-none w-full rounded-lg border-gray-300 shadow-sm ring-2 ring-gray-400 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 sm:text-sm" />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700">Email</label>
              <input type="email" placeholder="you@example.com"
                class="px-3 py-2 mt-1 block outline-none w-full rounded-lg border-gray-300 shadow-sm ring-2 ring-gray-400 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 sm:text-sm" />
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700">Message</label>
              <textarea rows="4" placeholder="Your message..."
                class="px-3 py-2 mt-1 block outline-none w-full rounded-lg border-gray-300 shadow-sm ring-2 ring-gray-400 focus:ring-2 focus:ring-orange-500 focus:border-orange-500 sm:text-sm"></textarea>
            </div>

            <button type="submit"
              class="w-full inline-flex justify-center py-3 px-6 border border-transparent shadow-md text-sm font-medium rounded-lg text-white bg-orange-500 hover:bg-orange-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-orange-500 transition-all">
              Send Message
            </button>
          </form>
        </div>
      </div>
    </section>


    <footer>
      <div class="bg-gray-800 text-white py-8">
        <div class="max-w-7xl mx-auto px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-center">
            <div class="mb-4 md:mb-0">
              <p class="text-sm">&copy; {{ new Date().getFullYear() }} NobleWipe. All rights reserved.</p>
            </div>
            <div class="flex space-x-4">
              <a href="#" class="text-gray-400 hover:text-white">Privacy Policy</a>
              <a href="#" class="text-gray-400 hover:text-white">Terms of Service</a>
              <a href="#" class="text-gray-400 hover:text-white">Contact Us</a>
            </div>
          </div>
        </div>
      </div>
    </footer>

  </div>
</template>

<script setup lang="ts">
  import { House, Building, CarFront, Star, CircleCheckBig, AtSign, Phone, MapPin } from 'lucide-vue-next';

  const items = [
    {
      comment: "We booked your weekly clean service in January and couldn't be happier. You're always on time, thorough, and work around our hectic nights from shift work.",
      author: "Mr. & Mrs. Patel, Manchester",
    },
    {
      comment: "When we moved out, our landlord gave our home a thorough inspection—and returned the full deposit without a single note.",
      author: "Jo & Adam B., Oldham, Greater Manchester",
    },
  ];
</script>