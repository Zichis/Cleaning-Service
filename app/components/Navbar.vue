<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";

const isScrolled = ref(false);
const isMobileOpen = ref(false);

const handleScroll = () => {
  isScrolled.value = window.scrollY > 20;
};

onMounted(() => {
  window.addEventListener("scroll", handleScroll);
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});

// Example nav items
interface NavItem {
  name: string;
  path: string;
}

const navItems: NavItem[] = [
  { name: "Home", path: "/" },
  { name: "About", path: "#about" },
  { name: "Services", path: "#services" },
  { name: "Contact", path: "#contact" },
  { name: "Pricing", path: "#pricing" },
];
</script>

<template>
  <!-- Navbar -->
  <nav
    class="fixed top-0 left-0 w-full z-50 transition-colors duration-300"
    :class="isScrolled ? 'backdrop-blur-md bg-white/30 shadow-md' : 'bg-transparent'"
  >
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between items-center h-16">
        <!-- Logo -->
        <div class="flex-shrink-0 text-2xl font-bold text-orange-600">
          NobleWipe
        </div>

        <!-- Desktop Links -->
        <div class="hidden md:flex space-x-6">
          <router-link
            v-for="item in navItems"
            :key="item.name"
            :to="item.path"
            class="text-gray-700 dark:text-gray-200 px-3 py-2 rounded-md text-sm font-medium transition-colors duration-200"
            active-class="text-blue-600"
          >
            {{ item.name }}
          </router-link>
        </div>

        <!-- Mobile Menu Button -->
        <div class="md:hidden">
          <button
            @click="isMobileOpen = !isMobileOpen"
            class="text-gray-700 dark:text-gray-200 focus:outline-none text-2xl"
          >
            ☰
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Menu Overlay -->
    <transition name="fade">
      <div
        v-if="isMobileOpen"
        class="fixed inset-0 bg-black/40 z-40"
        @click="isMobileOpen = false"
      />
    </transition>

    <!-- Mobile Slide-in Menu -->
    <transition name="slide">
      <div
        v-if="isMobileOpen"
        class="fixed top-0 right-0 w-64 h-full bg-white dark:bg-gray-800 shadow-lg z-50 p-6"
      >
        <button
          class="absolute top-4 right-4 text-gray-600 dark:text-gray-200 text-2xl"
          @click="isMobileOpen = false"
        >
          ✕
        </button>

        <nav class="mt-8 flex flex-col space-y-4">
          <router-link
            v-for="item in navItems"
            :key="item.name"
            :to="item.path"
            class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 dark:text-gray-200 hover:bg-gray-100 dark:hover:bg-gray-700"
            active-class="text-blue-600"
            @click="isMobileOpen = false"
          >
            {{ item.name }}
          </router-link>
        </nav>
      </div>
    </transition>
  </nav>
</template>

<style scoped>
/* Slide animation */
.slide-enter-from {
  transform: translateX(100%);
}
.slide-enter-active,
.slide-leave-active {
  transition: transform 0.3s ease-in-out;
}
.slide-enter-to,
.slide-leave-from {
  transform: translateX(0);
}
.slide-leave-to {
  transform: translateX(100%);
}

/* Fade animation for overlay */
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease-in-out;
}
.fade-enter-to,
.fade-leave-from {
  opacity: 1;
}
</style>
