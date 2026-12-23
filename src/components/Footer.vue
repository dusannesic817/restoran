<script setup>
import {
  IconBrandInstagram,
  IconBrandFacebook,
  IconBrandTiktok,
} from "@tabler/icons-vue";

const links = [
  { label: "Početna", to: "/" },
  { label: "Meni", to: "/meni" },
  { label: "O nama", to: "/o-nama" },
  { label: "Galerija", to: "/galerija" },
  { label: "Kontakt", to: "/kontakt" },
];

const socials = [
  { label: "Instagram", href: "#", icon: IconBrandInstagram },
  { label: "Facebook", href: "#", icon: IconBrandFacebook },
  { label: "TikTok", href: "#", icon: IconBrandTiktok },
];

const year = new Date().getFullYear();
</script>

<template>
  <footer class="bg-black">
    <div class="mx-auto max-w-7xl px-6 pb-8 pt-20 lg:px-8">

      <!-- Naziv -->
      <div class="flex flex-col items-center text-center">
        <RouterLink to="/" class="font-display text-4xl italic text-gold sm:text-6xl">
          Restoran
        </RouterLink>
        <p class="mt-4 text-sm text-gray-400">
          Vrhunska kuhinja · [Lokacija restorana]
        </p>

        <div aria-hidden="true" class="mt-8 flex w-full max-w-md items-center gap-4">
          <span class="h-px flex-1 bg-gradient-to-r from-transparent to-gold/60"></span>
          <span class="h-2 w-2 rotate-45 bg-gold"></span>
          <span class="h-px flex-1 bg-gradient-to-l from-transparent to-gold/60"></span>
        </div>
      </div>

      <!-- Navigacija -->
      <nav aria-label="Footer" class="mt-8">
        <ul class="flex flex-wrap justify-center gap-x-10 gap-y-4">
          <li v-for="link in links" :key="link.to">
            <RouterLink
              :to="link.to"
              class="border-b border-transparent pb-1 text-sm text-gray-300 transition-colors hover:border-gold hover:text-white"
            >
              {{ link.label }}
            </RouterLink>
          </li>
        </ul>
      </nav>

      <!-- Mreze -->
      <div class="mt-10 flex justify-center gap-4">
        <a
          v-for="social in socials"
          :key="social.label"
          :href="social.href"
          :aria-label="social.label"
          class="flex h-11 w-11 items-center justify-center rounded-full border border-white/15 text-gray-300 transition-colors duration-300 hover:border-gold hover:bg-gold hover:text-gray-950"
        >
          <component :is="social.icon" class="h-5 w-5" stroke="1.6" />
        </a>
      </div>

      <!-- Dno -->
      <div class="mt-14 flex flex-col items-center gap-3 border-t border-white/10 pt-6 text-xs text-gray-400 sm:flex-row sm:justify-between">
        <p>© {{ year }} [Naziv restorana]. Sva prava zadržana.</p>
        <p>
          Dizajnirao:
          <a
            href="https://www.instagram.com/nextlevelstudio.rs/"
            target="_blank"
            rel="noopener noreferrer"
            class="text-gold  transition-colors hover:text-white hover:underline"
          >NextLevel</a>
        </p>
      </div>

    </div>
  </footer>
</template>