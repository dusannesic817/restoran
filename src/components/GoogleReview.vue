<script setup>
import { IconStarFilled, IconBrandGoogle } from "@tabler/icons-vue";

const reviews = [
  {
    name: "Milica J.",
    date: "pre 2 nedelje",
    text: "Predivan ambijent i još bolja hrana. Sve je bilo pažljivo pripremljeno, a osoblje izuzetno ljubazno. Sigurno ćemo se vratiti.",
  },
  {
    name: "Marko P.",
    date: "pre mesec dana",
    text: "Jedan od najboljih restorana koje smo posetili. Odličan izbor vina, atmosfera je prijatna, a jela zaista posebna.",
  },
  {
    name: "Ana M.",
    date: "pre 2 meseca",
    text: "Savršeno mesto za večeru. Hrana je ukusna, servis odličan i sve deluje veoma pažljivo osmišljeno. Topla preporuka.",
  },
];
</script>

<template>
  <section class="py-20 sm:py-24">
    <div class="mx-auto max-w-7xl px-6">

      <!-- Header -->
      <div class="mx-auto mb-16 max-w-2xl text-center">
        <div class="mb-5 flex items-center justify-center gap-3">
          <span class="h-px w-10 bg-gold"></span>
          <span class="text-xs font-semibold uppercase tracking-[0.25em] text-gold">
            Google recenzije
          </span>
          <span class="h-px w-10 bg-gold"></span>
        </div>

        <h2 class="text-4xl font-medium tracking-tight text-gray-900">
          Reči naših gostiju
        </h2>

        <div class="mt-6 flex items-center justify-center gap-3">
          <div class="flex gap-1 text-gold">
            <IconStarFilled v-for="i in 5" :key="i" class="h-4 w-4" />
          </div>
          <span class="text-sm font-semibold text-gray-900">4.9</span>
          <span class="text-sm text-gray-400">· Google Reviews</span>
        </div>
      </div>

      <!-- Reviews -->
      <div class="grid grid-cols-1 gap-x-6 gap-y-10 md:grid-cols-3">
        <article
          v-for="review in reviews"
          :key="review.name"
          class="relative flex flex-col rounded-2xl border border-gray-200 bg-white/40 px-8 pb-7 pt-10 transition-colors duration-300 hover:border-gold/60"
        >
          <!-- Znak navoda koji izlazi iz ivice kartice -->
          <span
            aria-hidden="true"
            class="absolute -top-6 left-7 flex h-12 w-12 items-center justify-center rounded-full bg-gold pt-4 font-display text-5xl leading-none text-white"
          >
            “
          </span>

          <div class="flex gap-1 text-gold" role="img" aria-label="Ocena 5 od 5">
            <IconStarFilled v-for="i in 5" :key="i" class="h-4 w-4" />
          </div>

          <blockquote class="mt-5 flex-1 font-display text-lg italic leading-8 text-gray-800">
            {{ review.text }}
          </blockquote>

          <footer class="mt-8 flex items-center gap-4">
            <span
              aria-hidden="true"
              class="flex h-11 w-11 shrink-0 items-center justify-center rounded-full border border-gold/50 font-display text-lg text-gold"
            >
              {{ review.name.charAt(0) }}
            </span>

            <div class="min-w-0 flex-1">
              <p class="text-sm font-medium font-display text-gray-900">{{ review.name }}</p>
              <p class="mt-0.5 text-xs text-gray-500">{{ review.date }}</p>
            </div>

            <IconBrandGoogle class="h-5 w-5 shrink-0 text-gray-400" aria-label="Google" />
          </footer>
        </article>
      </div>

    </div>
  </section>
</template>