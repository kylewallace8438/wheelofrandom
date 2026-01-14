<template>
  <div class="app-container">
    <h1 class="title">🎯 Wheel of Random</h1>
    
    <div class="main-content">
      <!-- Wheel Section -->
      <div class="wheel-section">
        <div class="wheel-container">
          <div class="wheel-pointer">▼</div>
          <canvas 
            ref="wheelCanvas" 
            :width="wheelSize" 
            :height="wheelSize"
            :style="{ transform: `rotate(${currentRotation}deg)` }"
            class="wheel-canvas"
          ></canvas>
        </div>
        
        <button 
          @click="spinWheel" 
          :disabled="isSpinning || entries.length < 2"
          class="spin-button"
        >
          {{ isSpinning ? 'Spinning...' : 'SPIN!' }}
        </button>
        
        <div v-if="winner" class="winner-display">
          <h2>🎉 Winner 🎉</h2>
          <p class="winner-name">{{ winner }}</p>
        </div>
      </div>
      
      <!-- Control Panel -->
      <div class="control-panel">
        <h2>Entries</h2>
        
        <div class="add-entry">
          <input 
            v-model="newEntry" 
            @keyup.enter="addEntry"
            placeholder="Enter a name..."
            class="entry-input"
          />
          <button @click="addEntry" class="add-button">Add</button>
        </div>
        
        <div class="entries-list">
          <div 
            v-for="(entry, index) in entries" 
            :key="index"
            class="entry-item"
            :style="{ borderLeftColor: colors[index % colors.length] }"
          >
            <span class="entry-text">{{ entry }}</span>
            <button @click="removeEntry(index)" class="remove-button">×</button>
          </div>
        </div>
        
        <div class="quick-actions">
          <button @click="clearAll" class="action-button">Clear All</button>
          <button @click="addSamples" class="action-button">Add Samples</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, nextTick } from 'vue'

const wheelCanvas = ref(null)
const wheelSize = 500
const entries = ref(['Alice', 'Bob', 'Charlie', 'Diana', 'Eve', 'Frank'])
const newEntry = ref('')
const isSpinning = ref(false)
const currentRotation = ref(0)
const winner = ref('')

const colors = [
  '#FF6B6B', '#4ECDC4', '#45B7D1', '#FFA07A', 
  '#98D8C8', '#F7DC6F', '#BB8FCE', '#85C1E2',
  '#F8B739', '#52B788', '#E76F51', '#2A9D8F',
  '#E63946', '#457B9D', '#F4A261', '#E9C46A'
]

const drawWheel = () => {
  if (!wheelCanvas.value) return
  
  const canvas = wheelCanvas.value
  const ctx = canvas.getContext('2d')
  const centerX = wheelSize / 2
  const centerY = wheelSize / 2
  const radius = wheelSize / 2 - 10
  
  ctx.clearRect(0, 0, wheelSize, wheelSize)
  
  if (entries.value.length === 0) {
    ctx.fillStyle = '#ddd'
    ctx.beginPath()
    ctx.arc(centerX, centerY, radius, 0, 2 * Math.PI)
    ctx.fill()
    ctx.fillStyle = '#999'
    ctx.font = '20px Arial'
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    ctx.fillText('Add entries to spin!', centerX, centerY)
    return
  }
  
  const anglePerEntry = (2 * Math.PI) / entries.value.length
  
  entries.value.forEach((entry, index) => {
    const startAngle = index * anglePerEntry - Math.PI / 2
    const endAngle = startAngle + anglePerEntry
    
    // Draw segment
    ctx.beginPath()
    ctx.moveTo(centerX, centerY)
    ctx.arc(centerX, centerY, radius, startAngle, endAngle)
    ctx.closePath()
    ctx.fillStyle = colors[index % colors.length]
    ctx.fill()
    ctx.strokeStyle = '#fff'
    ctx.lineWidth = 3
    ctx.stroke()
    
    // Draw text
    ctx.save()
    ctx.translate(centerX, centerY)
    ctx.rotate(startAngle + anglePerEntry / 2)
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'
    ctx.fillStyle = '#fff'
    ctx.font = 'bold 16px Arial'
    ctx.shadowColor = 'rgba(0, 0, 0, 0.5)'
    ctx.shadowBlur = 3
    ctx.fillText(entry, radius * 0.65, 0)
    ctx.restore()
  })
  
  // Draw center circle
  ctx.beginPath()
  ctx.arc(centerX, centerY, 30, 0, 2 * Math.PI)
  ctx.fillStyle = '#fff'
  ctx.fill()
  ctx.strokeStyle = '#333'
  ctx.lineWidth = 3
  ctx.stroke()
}

const addEntry = () => {
  if (newEntry.value.trim()) {
    entries.value.push(newEntry.value.trim())
    newEntry.value = ''
  }
}

const removeEntry = (index) => {
  entries.value.splice(index, 1)
  winner.value = ''
}

const clearAll = () => {
  entries.value = []
  winner.value = ''
}

const addSamples = () => {
  const samples = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eve', 'Frank', 'Grace', 'Henry']
  entries.value = [...samples]
  winner.value = ''
}

const spinWheel = () => {
  if (isSpinning.value || entries.value.length < 2) return
  
  isSpinning.value = true
  winner.value = ''
  
  const spinDuration = 4000
  const minRotations = 5
  const randomRotations = minRotations + Math.random() * 3
  const randomAngle = Math.random() * 360
  const totalRotation = randomRotations * 360 + randomAngle
  
  const startTime = Date.now()
  const startRotation = currentRotation.value
  
  const animate = () => {
    const elapsed = Date.now() - startTime
    const progress = Math.min(elapsed / spinDuration, 1)
    
    // Easing function for smooth deceleration
    const easeOut = 1 - Math.pow(1 - progress, 3)
    
    currentRotation.value = startRotation + totalRotation * easeOut
    
    if (progress < 1) {
      requestAnimationFrame(animate)
    } else {
      currentRotation.value = currentRotation.value % 360
      isSpinning.value = false
      
      // Calculate winner
      const anglePerEntry = 360 / entries.value.length
      const normalizedRotation = (360 - (currentRotation.value % 360)) % 360
      const winnerIndex = Math.floor(normalizedRotation / anglePerEntry) % entries.value.length
      winner.value = entries.value[winnerIndex]
    }
  }
  
  requestAnimationFrame(animate)
}

onMounted(() => {
  drawWheel()
})

watch(entries, () => {
  nextTick(() => {
    drawWheel()
  })
}, { deep: true })
</script>

<style scoped>
.app-container {
  min-height: 100vh;
  padding: 20px;
}

.title {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 30px;
  font-size: 3em;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
}

.main-content {
  display: flex;
  gap: 40px;
  max-width: 1400px;
  margin: 0 auto;
  flex-wrap: wrap;
  justify-content: center;
}

.wheel-section {
  flex: 1;
  min-width: 500px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
}

.wheel-container {
  position: relative;
  width: 500px;
  height: 500px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.wheel-pointer {
  position: absolute;
  top: -20px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 40px;
  z-index: 10;
  color: #e74c3c;
  filter: drop-shadow(2px 2px 3px rgba(0,0,0,0.3));
}

.wheel-canvas {
  border-radius: 50%;
  box-shadow: 0 10px 40px rgba(0,0,0,0.2);
  transition: transform 0.1s ease-out;
  cursor: pointer;
}

.spin-button {
  padding: 20px 60px;
  font-size: 24px;
  font-weight: bold;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  box-shadow: 0 5px 20px rgba(0,0,0,0.2);
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.spin-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 7px 25px rgba(0,0,0,0.3);
}

.spin-button:active:not(:disabled) {
  transform: translateY(0);
}

.spin-button:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.winner-display {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  padding: 30px;
  border-radius: 20px;
  text-align: center;
  color: white;
  box-shadow: 0 5px 20px rgba(0,0,0,0.2);
  animation: slideIn 0.5s ease-out;
}

.winner-display h2 {
  margin: 0 0 10px 0;
  font-size: 24px;
}

.winner-name {
  font-size: 36px;
  font-weight: bold;
  margin: 0;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
}

.control-panel {
  flex: 0 0 350px;
  background: white;
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
}

.control-panel h2 {
  margin-top: 0;
  color: #2c3e50;
  font-size: 24px;
}

.add-entry {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.entry-input {
  flex: 1;
  padding: 12px;
  border: 2px solid #ddd;
  border-radius: 10px;
  font-size: 16px;
  transition: border-color 0.3s;
}

.entry-input:focus {
  outline: none;
  border-color: #667eea;
}

.add-button {
  padding: 12px 24px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.3s;
}

.add-button:hover {
  background: #5568d3;
}

.entries-list {
  max-height: 400px;
  overflow-y: auto;
  margin-bottom: 20px;
}

.entry-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 15px;
  margin-bottom: 8px;
  background: #f8f9fa;
  border-radius: 10px;
  border-left: 4px solid;
  transition: all 0.3s;
}

.entry-item:hover {
  background: #e9ecef;
  transform: translateX(5px);
}

.entry-text {
  font-size: 16px;
  color: #2c3e50;
}

.remove-button {
  background: #e74c3c;
  color: white;
  border: none;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  font-size: 20px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  line-height: 1;
}

.remove-button:hover {
  background: #c0392b;
  transform: scale(1.1);
}

.quick-actions {
  display: flex;
  gap: 10px;
}

.action-button {
  flex: 1;
  padding: 10px;
  background: #95a5a6;
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 14px;
  cursor: pointer;
  transition: background 0.3s;
}

.action-button:hover {
  background: #7f8c8d;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 1024px) {
  .main-content {
    flex-direction: column;
    align-items: center;
  }
  
  .wheel-section {
    min-width: auto;
  }
  
  .control-panel {
    width: 100%;
    max-width: 500px;
  }
}
</style>
