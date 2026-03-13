<script setup>
import { ref, onMounted } from 'vue'

const count = ref(5)
const minLength = ref(8)
const maxLength = ref(16)
const pattern = ref('0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ-_')
const results = ref([])
const isGenerating = ref(false)

// Toast State
const toast = ref({
  show: false,
  message: '',
  timeout: null
})

const showToast = (msg) => {
  if (toast.value.timeout) clearTimeout(toast.value.timeout)
  toast.value.message = msg
  toast.value.show = true
  toast.value.timeout = setTimeout(() => {
    toast.value.show = false
  }, 3000)
}

const handleMinInput = () => {
  if (minLength.value > maxLength.value) {
    maxLength.value = minLength.value
  }
}

const handleMaxInput = () => {
  if (maxLength.value < minLength.value) {
    minLength.value = maxLength.value
  }
}

const generateRandom = () => {
  isGenerating.value = true
  
  // Artificial delay for "feel"
  setTimeout(() => {
    const newResults = []
    const charPattern = pattern.value || '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ-_'
    
    for (let i = 0; i < count.value; i++) {
      const length = Math.floor(Math.random() * (maxLength.value - minLength.value + 1)) + minLength.value
      let result = ''
      for (let j = 0; j < length; j++) {
        result += charPattern.charAt(Math.floor(Math.random() * charPattern.length))
      }
      newResults.push(result)
    }
    
    results.value = newResults
    isGenerating.value = false
  }, 150)
}

const copyToClipboard = (text) => {
  navigator.clipboard.writeText(text)
  showToast(`${text} is now in your clipboard`)
}

const copyAll = () => {
  navigator.clipboard.writeText(results.value.join('\n'))
  showToast(`All ${results.value.length} strings copied to clipboard`)
}

onMounted(() => {
  generateRandom()
})
</script>

<template>
  <main class="fade-in">
    <h1>Random Generator</h1>
    
    <div class="card glass">
      <div class="form-group">
        <label for="count">Quantity: <span>{{ count }}</span></label>
        <div class="slider-wrapper">
          <input 
            id="count" 
            type="range" 
            v-model.number="count" 
            min="1" 
            max="100"
            step="1"
          />
        </div>
      </div>

      <div class="grid-2">
        <div class="form-group">
          <label for="min">Min Length: <span>{{ minLength }}</span></label>
          <div class="slider-wrapper">
            <input 
              id="min" 
              type="range" 
              v-model.number="minLength" 
              min="1" 
              max="64"
              step="1"
              @input="handleMinInput"
            />
          </div>
        </div>
        <div class="form-group">
          <label for="max">Max Length: <span>{{ maxLength }}</span></label>
          <div class="slider-wrapper">
            <input 
              id="max" 
              type="range" 
              v-model.number="maxLength" 
              min="1" 
              max="64"
              step="1"
              @input="handleMaxInput"
            />
          </div>
        </div>
      </div>

      <div class="form-group">
        <label for="pattern">Character Pattern</label>
        <div class="input-wrapper">
          <input 
            id="pattern" 
            type="text" 
            v-model="pattern" 
            placeholder="0123456789abcdef..."
          />
        </div>
      </div>

      <button @click="generateRandom" :disabled="isGenerating" class="btn-primary">
        <span v-if="!isGenerating">Generate Strings</span>
        <span v-else class="loader"></span>
      </button>
    </div>

    <div v-if="results.length > 0" class="results-container fade-in">
      <div class="results-header">
        <h2>Generated Results</h2>
        <button @click="copyAll" class="btn-secondary">Copy All</button>
      </div>
      <div class="results-list">
        <div v-for="(res, index) in results" :key="index" class="result-item" @click="copyToClipboard(res)">
          <code>{{ res }}</code>
          <span class="copy-hint">Click to copy</span>
        </div>
      </div>
    </div>

    <!-- Toast Notification -->
    <Transition name="toast">
      <div v-if="toast.show" class="toast glass">
        <p>{{ toast.message }}</p>
      </div>
    </Transition>
  </main>
</template>

<style scoped>
.card {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  padding: 2rem;
  border-radius: 24px;
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.5);
  margin-bottom: 2rem;
}

.glass {
  background: var(--glass-bg);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid var(--glass-border);
}

.grid-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: flex;
  justify-content: space-between;
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--text-dim);
  margin-bottom: 0.75rem;
  margin-left: 0.25rem;
}

label span {
  color: var(--primary);
  font-family: 'Fira Code', monospace;
  font-weight: 700;
}

.input-wrapper, .slider-wrapper {
  position: relative;
}

input[type="text"] {
  width: 100%;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--border-color);
  color: #fff;
  padding: 0.75rem 1rem;
  border-radius: 12px;
  font-size: 1rem;
  transition: all 0.2s ease;
}

input[type="text"]:focus {
  outline: none;
  border-color: var(--primary);
  background: rgba(255, 255, 255, 0.05);
  box-shadow: 0 0 0 4px rgba(192, 132, 252, 0.1);
}

/* Range Slider Styling */
input[type="range"] {
  -webkit-appearance: none;
  width: 100%;
  height: 6px;
  background: var(--border-color);
  border-radius: 5px;
  outline: none;
  margin: 10px 0;
}

input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 18px;
  height: 18px;
  background: var(--primary);
  cursor: pointer;
  border-radius: 50%;
  box-shadow: 0 0 10px rgba(192, 132, 252, 0.5);
  transition: all 0.2s ease;
}

input[type="range"]::-webkit-slider-thumb:hover {
  transform: scale(1.2);
  box-shadow: 0 0 15px rgba(192, 132, 252, 0.8);
}

.btn-primary {
  width: 100%;
  background: var(--primary);
  color: #000;
  border: none;
  padding: 1rem;
  border-radius: 12px;
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 1.5rem;
}

.btn-primary:hover {
  background: var(--primary-hover);
  transform: translateY(-2px);
  box-shadow: var(--shadow-glow);
}

.btn-primary:active {
  transform: translateY(0);
}

.btn-primary:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.btn-secondary {
  background: transparent;
  border: 1px solid var(--border-color);
  color: var(--text-main);
  padding: 0.5rem 1rem;
  border-radius: 8px;
  font-size: 0.875rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-secondary:hover {
  border-color: var(--primary);
  color: var(--primary);
}

.results-container {
  width: 100%;
}

.results-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding: 0 0.5rem;
}

h2 {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--text-dim);
}

.results-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.result-item {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  padding: 1rem 1.5rem;
  border-radius: 16px;
  font-family: 'Fira Code', monospace;
  position: relative;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  justify-content: space-between;
  align-items: center;
  overflow: hidden;
}

.result-item:hover {
  border-color: var(--primary);
  background: rgba(192, 132, 252, 0.03);
}

code {
  color: var(--primary);
  font-size: 1.1rem;
  word-break: break-all;
}

.copy-hint {
  font-size: 0.75rem;
  color: var(--text-dim);
  opacity: 0;
  transition: opacity 0.2s ease;
  position: absolute;
  right: 1.5rem;
  background: var(--bg-card);
  padding: 2px 8px;
  border-radius: 4px;
}

.result-item:hover .copy-hint {
  opacity: 1;
}

/* Toast Styling */
.toast {
  position: fixed;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  padding: 1rem 2rem;
  border-radius: 99px;
  z-index: 100;
  white-space: nowrap;
}

.toast p {
  color: #fff;
  font-weight: 600;
  font-size: 0.9rem;
}

/* Toast Transitions */
.toast-enter-active,
.toast-leave-active {
  transition: all 0.3s cubic-bezier(0.18, 0.89, 0.32, 1.28);
}

.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translateX(-50%) translateY(20px);
}

.loader {
  width: 20px;
  height: 20px;
  border: 3px solid rgba(0, 0, 0, 0.3);
  border-radius: 50%;
  border-top-color: #000;
  animation: spin 1s ease-in-out infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

@media (max-width: 600px) {
  .grid-2 {
    grid-template-columns: 1fr;
  }
  .toast {
    width: 90%;
    text-align: center;
    white-space: normal;
  }
}
</style>
