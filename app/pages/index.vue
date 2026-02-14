<template>
  <div class="min-h-screen bg-gradient-to-b from-white via-pink-100 to-pink-300 flex items-center justify-center relative overflow-hidden">

    <!-- Floating hearts -->
    <div class="floating-hearts">
      <span v-for="i in 28" :key="i"
        :style="{
          left: Math.random()*100 + '%',
          animationDuration: 6 + Math.random()*6 + 's',
          fontSize: 16 + Math.random()*18 + 'px'
        }">💖</span>
    </div>

    <!-- Decor sparkle -->
    <div class="decor">
      <span v-for="i in 14" :key="'d'+i"
        :style="{
          left: Math.random()*100 + '%',
          animationDuration: 10 + Math.random()*8 + 's',
          fontSize: 12 + Math.random()*16 + 'px'
        }">✨</span>
    </div>

    <div class="text-center z-10 px-6 fade-in">
      <h1 class="title-main">Happy Valentine 💕</h1>
      <p class="subtitle-main">For My Favorite Person 🤍</p>

      <NuxtLink to="/message" class="btn-love">
        Baca Pesan 💌
      </NuxtLink>
    </div>

  </div>
</template>
