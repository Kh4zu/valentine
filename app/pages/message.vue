<template>
  <div class="min-h-screen message-bg flex flex-col items-center justify-center fade-in px-6 relative overflow-hidden">

    <!-- Floating hearts untuk message page -->
    <div class="floating-hearts message-hearts">
      <span v-for="i in 20" :key="i"
        :style="{
          left: Math.random()*100 + '%',
          animationDuration: 5 + Math.random()*5 + 's',
          fontSize: 12 + Math.random()*14 + 'px'
        }">💖</span>
    </div>

    <!-- Decor sparkle -->
    <div class="decor message-decor">
      <span v-for="i in 10" :key="'d'+i"
        :style="{
          left: Math.random()*100 + '%',
          animationDuration: 8 + Math.random()*6 + 's',
          fontSize: 10 + Math.random()*12 + 'px'
        }">✨</span>
    </div>

    <h2 class="text-2xl font-bold text-pink-600 mb-6 z-10">
      💌 Open Your Love Letter 💌
    </h2>

    <!-- LOVE BORDER DIPERBESAR -->
    <div v-if="step >= 1" class="mb-[-60px] z-20 relative flex justify-center">
      <div class="love-svg-container">
        <!-- SVG Love Shape lebih besar -->
        <svg class="love-svg" viewBox="0 0 200 180" width="450" height="400">
          <path
            d="M100,25 
               C70,-5 10,15 10,65 
               C10,115 70,160 100,185 
               C130,160 190,115 190,65 
               C190,15 130,-5 100,25"
            fill="#fef2f2"
            stroke="#f472b6"
            stroke-width="4"
            class="love-path"
          />
        </svg>
        
        <!-- Content di dalam love - TANPA BORDER KOTAK -->
        <div class="love-content">
          <p v-if="step === 2" class="message-text">
            Happy Valentine's Day My Love ❤️
            <span class="message-body">
              thank you for staying with me and I hope I have more more months and years with you. You'll always be my favorite person and I'll always love you foreverrrr 🥰
            </span>
          </p>
          <p v-else class="message-hint">
            ✨ click again to read the message ✨
          </p>
        </div>
      </div>
    </div>

    <!-- ENVELOPE -->
    <div
      class="envelope message-envelope"
      :class="{ 'envelope-open': step >= 1 }"
      @click="openEnvelope"
    >
      <div class="envelope-cover"></div>
      <div class="envelope-content">
        💌
      </div>
    </div>

    <!-- Petunjuk klik -->
    <p v-if="step === 0" class="message-hint-pure mt-6">
      Click the envelope to open 💕
    </p>
    <p v-else-if="step === 1" class="message-hint-pure mt-6">
      Click again to read the message ✨
    </p>

    <!-- Navigation Buttons -->
    <div class="flex gap-4 mt-6">
      <NuxtLink
        to="/"
        class="message-back-btn"
      >
        ⬅ Kembali
      </NuxtLink>
      
      <NuxtLink
        to="/fotos"
        class="fotos-btn"
      >
        📸 Lihat Foto 📸
      </NuxtLink>
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const step = ref(0)

const openEnvelope = () => {
  if (step.value < 2) {
    step.value++
  }
}
</script>

<style scoped>
/* MESSAGE PAGE SPECIFIC STYLES */

/* Envelope styling */
.message-envelope {
  width: 360px;
  height: 240px;
  background: #ffffff;
  border-radius: 16px;
  position: relative;
  cursor: pointer;
  box-shadow: 0 10px 30px rgba(244, 114, 182, 0.2);
  transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  overflow: hidden;
  border: 2px solid rgba(244, 114, 182, 0.2);
  margin-top: 3rem;
  z-index: 5;
}

.message-envelope:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 40px rgba(244, 114, 182, 0.3);
  border-color: rgba(244, 114, 182, 0.4);
}

.envelope-cover {
  position: absolute;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, #f9a8d4, #f472b6);
  clip-path: polygon(0 0, 100% 0, 50% 60%);
  transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
  z-index: 3;
  transform-origin: top;
}

.envelope-open .envelope-cover {
  transform: translateY(-130%);
}

.envelope-content {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 4rem;
  color: rgba(244, 114, 182, 0.3);
  pointer-events: none;
  z-index: 1;
}

/* LOVE SVG CONTAINER - DIPERBESAR */
.love-svg-container {
  position: relative;
  width: 450px;
  height: 400px;
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 30px;
}

.love-svg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  filter: drop-shadow(0 15px 25px rgba(244, 114, 182, 0.3));
  animation: loveFloat 2.5s ease-in-out infinite;
}

.love-path {
  animation: loveStroke 1s ease-out forwards;
}

@keyframes loveFloat {
  0%, 100% {
    transform: scale(1);
    filter: drop-shadow(0 15px 25px rgba(244, 114, 182, 0.3));
  }
  50% {
    transform: scale(1.02);
    filter: drop-shadow(0 25px 35px rgba(244, 114, 182, 0.5));
  }
}

@keyframes loveStroke {
  from {
    stroke-dasharray: 1000;
    stroke-dashoffset: 1000;
  }
  to {
    stroke-dasharray: 1000;
    stroke-dashoffset: 0;
  }
}

/* LOVE CONTENT - TANPA BACKGROUND */
.love-content {
  position: relative;
  z-index: 10;
  width: 320px;
  height: 280px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 25px;
  margin: 0 auto;
  background: transparent;
}

/* Message text styling - PURE TEXT TANPA BORDER */
.message-text {
  display: flex;
  flex-direction: column;
  gap: 12px;
  animation: messageLetterIn 0.8s cubic-bezier(0.4, 0, 0.2, 1);
  color: #9d174d;
  font-weight: 500;
  line-height: 1.7;
  font-size: 1rem;
  text-align: center;
  margin: 0;
  padding: 0;
  background: transparent;
  width: 100%;
  max-width: 280px;
  text-shadow: 0 2px 4px rgba(255, 255, 255, 0.8);
}

.message-text .message-body {
  font-size: 0.9rem;
  color: #831843;
  padding: 0;
  text-shadow: 0 1px 3px rgba(255, 255, 255, 0.8);
}

@keyframes messageLetterIn {
  from { 
    opacity: 0; 
    transform: translateY(20px) scale(0.95); 
  }
  to { 
    opacity: 1; 
    transform: translateY(0) scale(1); 
  }
}

/* Message hint styling - PURE TEXT TANPA BORDER */
.message-hint {
  color: #f472b6;
  font-size: 1rem;
  font-style: italic;
  animation: messageHintPulse 2s ease-in-out infinite;
  text-align: center;
  background: transparent;
  padding: 0;
  margin: 0;
  font-weight: 500;
  text-shadow: 0 2px 4px rgba(255, 255, 255, 0.8);
}

.message-hint-pure {
  color: #f472b6;
  font-size: 0.95rem;
  font-style: italic;
  animation: messageHintPulse 2s ease-in-out infinite;
  text-align: center;
  background: transparent;
  padding: 0;
  margin: 0;
  text-shadow: 0 2px 4px rgba(255, 255, 255, 0.8);
}

@keyframes messageHintPulse {
  0%, 100% { opacity: 0.7; }
  50% { opacity: 1; }
}

/* Navigation buttons */
.message-back-btn {
  padding: 0.75rem 1.5rem;
  background: linear-gradient(135deg, #f472b6, #fb7185);
  color: white;
  border-radius: 9999px;
  font-size: 1rem;
  font-weight: 500;
  box-shadow: 0 4px 15px rgba(244, 114, 182, 0.3);
  transition: all 0.3s ease;
  z-index: 10;
  text-decoration: none;
  display: inline-block;
}

.message-back-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(244, 114, 182, 0.4);
}

.fotos-btn {
  padding: 0.75rem 1.5rem;
  background: linear-gradient(135deg, #f59e0b, #fbbf24);
  color: white;
  border-radius: 9999px;
  font-size: 1rem;
  font-weight: 500;
  box-shadow: 0 4px 15px rgba(245, 158, 11, 0.3);
  transition: all 0.3s ease;
  z-index: 10;
  text-decoration: none;
  display: inline-block;
}

.fotos-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(245, 158, 11, 0.4);
}

/* Floating hearts */
.message-hearts span {
  opacity: 0.6;
  filter: drop-shadow(0 0 5px rgba(244, 114, 182, 0.3));
}

.message-decor span {
  opacity: 0.5;
}

/* Responsive */
@media (max-width: 768px) {
  .love-svg-container {
    width: 380px;
    height: 340px;
  }
  
  .love-content {
    width: 280px;
    height: 240px;
    padding: 20px;
  }
  
  .message-text {
    font-size: 0.9rem;
    max-width: 240px;
  }
  
  .message-text .message-body {
    font-size: 0.8rem;
  }
  
  .message-envelope {
    width: 300px;
    height: 200px;
    margin-top: 2rem;
  }
  
  .love-svg {
    width: 100%;
    height: 100%;
  }
  
  .message-hint, .message-hint-pure {
    font-size: 0.9rem;
  }
  
  .flex.gap-4 {
    flex-direction: column;
    align-items: center;
  }
}

@media (max-width: 480px) {
  .love-svg-container {
    width: 320px;
    height: 280px;
  }
  
  .love-content {
    width: 240px;
    height: 200px;
  }
  
  .message-text {
    font-size: 0.85rem;
    max-width: 200px;
  }
}
</style>