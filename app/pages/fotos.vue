<template>
  <div class="min-h-screen message-bg flex flex-col items-center justify-center fade-in px-6 py-10 relative overflow-hidden">

    <!-- Floating hearts -->
    <div class="floating-hearts">
      <span v-for="i in 20" :key="i"
        :style="{
          left: Math.random()*100 + '%',
          animationDuration: 5 + Math.random()*5 + 's',
          fontSize: 12 + Math.random()*14 + 'px'
        }">💖</span>
    </div>

    <!-- Decor sparkle -->
    <div class="decor">
      <span v-for="i in 10" :key="'d'+i"
        :style="{
          left: Math.random()*100 + '%',
          animationDuration: 8 + Math.random()*6 + 's',
          fontSize: 10 + Math.random()*12 + 'px'
        }">✨</span>
    </div>

    <h1 class="text-3xl font-bold text-pink-600 mb-8 z-10">
      📸 Our Precious Moments 📸
    </h1>

    <!-- SATU BINGKAI BESAR UNTUK SEMUA FOTO -->
    <div class="single-frame z-10">
      
      <!-- Baris 1: Foto kiri, tulisan kanan -->
      <div class="photo-row">
        <div class="photo-box">
          <img src="/foto1.jpg" alt="First Date" class="photo-img" @error="handleImageError1">
          <div class="photo-overlay">
            <span>First Date</span>
          </div>
        </div>
        <div class="text-box text-right">
          <h3>First Date</h3>
          <p>Remember our first date? The way you smiled, the nervous laughs, and how time flew by so fast. That's when I knew you were special. 💕</p>
          <div class="date-badge">❤️ 14 February 2024 ❤️</div>
        </div>
      </div>

      <!-- Baris 2: Tulisan kiri, foto kanan -->
      <div class="photo-row reverse">
        <div class="text-box text-left">
          <h3>Sweet Moments</h3>
          <p>Every moment with you feels like a dream. The way you care, the little things you do, they all make my heart melt. 🥰</p>
          <div class="date-badge">❤️ Forever in my heart ❤️</div>
        </div>
        <div class="photo-box">
          <img src="/foto2.jpg" alt="Sweet Moments" class="photo-img" @error="handleImageError2">
          <div class="photo-overlay">
            <span>Sweet Memories</span>
          </div>
        </div>
      </div>

      <!-- Baris 3: Foto kiri, tulisan kanan -->
      <div class="photo-row">
        <div class="photo-box">
          <img src="/foto3.jpg" alt="Future Dreams" class="photo-img" @error="handleImageError3">
          <div class="photo-overlay">
            <span>Future Dreams</span>
          </div>
        </div>
        <div class="text-box text-right">
          <h3>Future Dreams</h3>
          <p>I can't wait to create more beautiful memories with you. Here's to many more years of love, laughter, and happiness together. 🤍</p>
          <div class="date-badge">❤️ Always & Forever ❤️</div>
        </div>
      </div>

      <!-- Hiasan di dalam bingkai -->
      <div class="frame-decoration top-left">🌸</div>
      <div class="frame-decoration top-right">🌸</div>
      <div class="frame-decoration bottom-left">💕</div>
      <div class="frame-decoration bottom-right">💕</div>
      
    </div>

    <!-- Navigation Buttons -->
    <div class="flex gap-4 mt-10 z-10">
      <NuxtLink to="/message" class="nav-btn">⬅ Back to Message</NuxtLink>
      <NuxtLink to="/" class="nav-btn">Back to Home 🏠</NuxtLink>
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

// State untuk menangani error gambar
const imgError1 = ref(false)
const imgError2 = ref(false)
const imgError3 = ref(false)

const handleImageError1 = () => {
  imgError1.value = true
}

const handleImageError2 = () => {
  imgError2.value = true
}

const handleImageError3 = () => {
  imgError3.value = true
}
</script>

<style scoped>
/* FOTOS PAGE SPECIFIC STYLES */

/* SATU BINGKAI BESAR */
.single-frame {
  position: relative;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(10px);
  border: 4px double #f472b6;
  border-radius: 50px 50px 30px 30px;
  padding: 40px 30px;
  max-width: 900px;
  width: 100%;
  box-shadow: 
    0 20px 40px rgba(244, 114, 182, 0.25),
    inset 0 0 30px rgba(244, 114, 182, 0.1);
  animation: frameGlow 3s ease-in-out infinite;
}

@keyframes frameGlow {
  0%, 100% {
    box-shadow: 
      0 20px 40px rgba(244, 114, 182, 0.25),
      inset 0 0 30px rgba(244, 114, 182, 0.1);
  }
  50% {
    box-shadow: 
      0 25px 50px rgba(244, 114, 182, 0.4),
      inset 0 0 40px rgba(244, 114, 182, 0.2);
  }
}

/* Setiap baris foto dan tulisan */
.photo-row {
  display: flex;
  align-items: center;
  gap: 30px;
  margin-bottom: 40px;
  position: relative;
  z-index: 2;
}

.photo-row:last-child {
  margin-bottom: 0;
}

.photo-row.reverse {
  flex-direction: row-reverse;
}

/* Kotak foto */
.photo-box {
  flex: 1;
  max-width: 250px;
  position: relative;
  border-radius: 30px 10px 30px 10px;
  overflow: hidden;
  box-shadow: 0 15px 30px rgba(244, 114, 182, 0.3);
  border: 4px solid white;
  transition: all 0.5s ease;
  aspect-ratio: 1/1;
  background: linear-gradient(135deg, #fbcfe8, #fdf2f8);
  display: flex;
  align-items: center;
  justify-content: center;
}

.photo-box:hover {
  transform: scale(1.05) rotate(1deg);
  border-radius: 10px 30px 10px 30px;
  box-shadow: 0 20px 40px rgba(244, 114, 182, 0.5);
}

.photo-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.5s ease;
}

/* Fallback jika gambar tidak muncul */
.photo-box:has(img[src=""])::before {
  content: "📸";
  font-size: 3rem;
  color: #f472b6;
}

/* Overlay foto */
.photo-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(244, 114, 182, 0.9), rgba(251, 113, 133, 0.9));
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.4s ease;
  backdrop-filter: blur(2px);
}

.photo-box:hover .photo-overlay {
  opacity: 1;
}

.photo-overlay span {
  color: white;
  font-weight: 600;
  font-size: 1.2rem;
  text-align: center;
  padding: 10px;
  transform: translateY(10px);
  transition: transform 0.4s ease;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

.photo-box:hover .photo-overlay span {
  transform: translateY(0);
}

/* Kotak teks */
.text-box {
  flex: 2;
  padding: 20px;
  background: rgba(255, 255, 255, 0.5);
  border-radius: 20px;
  backdrop-filter: blur(5px);
  border: 2px dashed rgba(244, 114, 182, 0.3);
  transition: all 0.3s ease;
}

.text-box:hover {
  background: rgba(255, 255, 255, 0.8);
  border-color: #f472b6;
}

.text-box h3 {
  font-size: 1.5rem;
  font-weight: 700;
  color: #db2777;
  margin-bottom: 10px;
  position: relative;
  display: inline-block;
}

.text-box.text-right h3::after {
  content: '❤️';
  position: absolute;
  right: -30px;
  top: 50%;
  transform: translateY(-50%);
  animation: heartBeat 1.5s ease-in-out infinite;
}

.text-box.text-left h3::before {
  content: '❤️';
  position: absolute;
  left: -30px;
  top: 50%;
  transform: translateY(-50%);
  animation: heartBeat 1.5s ease-in-out infinite;
}

@keyframes heartBeat {
  0%, 100% { transform: translateY(-50%) scale(1); }
  50% { transform: translateY(-50%) scale(1.2); }
}

.text-box p {
  color: #831843;
  font-size: 0.95rem;
  line-height: 1.7;
  margin-bottom: 15px;
}

/* Date badge */
.date-badge {
  display: inline-block;
  padding: 5px 15px;
  background: rgba(244, 114, 182, 0.15);
  border-radius: 50px;
  border: 1px solid #f472b6;
  color: #be185d;
  font-size: 0.8rem;
  font-weight: 500;
}

/* Hiasan di bingkai */
.frame-decoration {
  position: absolute;
  font-size: 2rem;
  opacity: 0.5;
  animation: decorationFloat 3s ease-in-out infinite;
  z-index: 1;
}

.top-left {
  top: 10px;
  left: 10px;
  animation-delay: 0s;
}

.top-right {
  top: 10px;
  right: 10px;
  animation-delay: 0.5s;
}

.bottom-left {
  bottom: 10px;
  left: 10px;
  animation-delay: 1s;
}

.bottom-right {
  bottom: 10px;
  right: 10px;
  animation-delay: 1.5s;
}

@keyframes decorationFloat {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-10px) rotate(5deg); }
}

/* Navigation Buttons */
.nav-btn {
  padding: 0.75rem 1.5rem;
  background: linear-gradient(135deg, #f472b6, #fb7185);
  color: white;
  border-radius: 9999px;
  font-size: 0.95rem;
  font-weight: 500;
  box-shadow: 0 4px 15px rgba(244, 114, 182, 0.3);
  transition: all 0.3s ease;
  text-decoration: none;
  border: 2px solid rgba(255, 255, 255, 0.5);
}

.nav-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(244, 114, 182, 0.5);
  background: linear-gradient(135deg, #fb7185, #f472b6);
}

/* Fade in animation */
.fade-in {
  animation: fadeIn 1s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Responsive */
@media (max-width: 768px) {
  .single-frame {
    padding: 30px 20px;
  }
  
  .photo-row, .photo-row.reverse {
    flex-direction: column;
    gap: 20px;
    margin-bottom: 30px;
  }
  
  .photo-box {
    max-width: 200px;
  }
  
  .text-box {
    text-align: center;
    width: 100%;
  }
  
  .text-box.text-right h3::after,
  .text-box.text-left h3::before {
    display: none;
  }
  
  .nav-btn {
    padding: 0.6rem 1.2rem;
    font-size: 0.85rem;
  }
  
  .flex.gap-4 {
    flex-direction: column;
    align-items: center;
  }
}

@media (max-width: 480px) {
  .single-frame {
    padding: 20px 15px;
  }
  
  .photo-box {
    max-width: 180px;
  }
  
  .text-box h3 {
    font-size: 1.3rem;
  }
  
  .text-box p {
    font-size: 0.85rem;
  }
}
</style>