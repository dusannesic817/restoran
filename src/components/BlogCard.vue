<script setup>
import { IconArrowUpRight, IconCalendar } from "@tabler/icons-vue";
</script>

<template>
  <article
    class="group relative isolate block min-w-0 overflow-hidden rounded-3xl bg-gray-200 shadow-xl"
  >
    <!-- Slika -->
    <div class="aspect-[4/5] w-full sm:aspect-[16/11]">
      <img
        src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=1200&q=80"
        alt="Blog slika"
        class="h-full w-full object-cover transition-transform duration-700 ease-out group-hover:scale-105"
      />
    </div>

    <!-- Donji dio -->
    <div class="absolute inset-x-0 bottom-0">
      <!-- Tamni gradijent + jedan ravnomjeran blur -->
      <div
        class="absolute inset-0 bg-gradient-to-t from-black/60 via-black-600/30 to-black/10 backdrop-blur-xs"
      ></div>

      <!-- Sadržaj -->
      <div class="relative p-5  text-white/90 sm:p-6 sm:pt-4">
        <h3 class="text-lg">
          Kako da se nosite sa stresom u svakodnevnom životu
        </h3>

        <p class="mt-2 line-clamp-2 text-xs text-white/75 sm:text-sm">
          Lorem ipsum dolor sit amet, consectetur adipiscing elit. Praesent
          commodo cursus magna, vel scelerisque nisl consectetur et....
        </p>

        <div class="mt-5 flex flex-wrap items-center gap-x-5 gap-y-3">
          <!-- Autor -->
          <div class="flex items-center gap-2">
            
            <span class="text-xs font-medium">Marija Petrović</span>
          </div>

          <!-- Datum -->
          <div class="flex items-center gap-2 text-xs font-medium">
           
            22. Decembar 2026
          </div>
        </div>
      </div>
    </div>
  </article>
</template>
