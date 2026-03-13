<script setup>
import { ref, onMounted, watch } from 'vue'
import Swal from 'sweetalert2'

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

const closeToast = () => {
  if (toast.value.timeout) clearTimeout(toast.value.timeout)
  toast.value.show = false
}

const showToast = (msg) => {
  if (toast.value.timeout) clearTimeout(toast.value.timeout)
  toast.value.message = msg
  toast.value.show = true
  toast.value.timeout = setTimeout(() => {
    toast.value.show = false
  }, 5000) // Slightly longer as there's more UI now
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

const saveToLocal = ref(false)
const history = ref([])
const isDrawerOpen = ref(false)

const toggleDrawer = () => {
  isDrawerOpen.value = !isDrawerOpen.value
}

watch(isDrawerOpen, (isOpen) => {
  if (isOpen) {
    document.body.classList.add('no-scroll')
  } else {
    document.body.classList.remove('no-scroll')
  }
})

const loadHistory = () => {
  const savedHistory = localStorage.getItem('password_history')
  if (savedHistory) {
    history.value = JSON.parse(savedHistory)
  }
  
  const savedSetting = localStorage.getItem('storage_enabled')
  if (savedSetting !== null) {
    saveToLocal.value = JSON.parse(savedSetting)
  }
}

const savePassword = (text) => {
  if (!saveToLocal.value) return
  
  const strings = text.split('\n').filter(s => s.trim().length > 0)
  const currentHistory = JSON.parse(localStorage.getItem('password_history') || '[]')
  
  const now = new Date().toLocaleString([], { 
    month: 'short', 
    day: 'numeric', 
    hour: '2-digit', 
    minute: '2-digit' 
  })
  
  strings.forEach(s => {
    // Find if it already exists (handling both legacy strings and new objects)
    const existingIndex = currentHistory.findIndex(item => 
      (typeof item === 'string' ? item : item.text) === s
    )
    
    if (existingIndex !== -1) {
      currentHistory.splice(existingIndex, 1) // Remove old to move to top
    }
    
    currentHistory.unshift({
      text: s,
      timestamp: now
    })
  })
  
  // Keep last 100
  const updatedHistory = currentHistory.slice(0, 100)
  localStorage.setItem('password_history', JSON.stringify(updatedHistory))
  history.value = updatedHistory
}

const clearHistory = async () => {
  const result = await Swal.fire({
    title: 'Are you sure?',
    text: "All your saved passwords will be permanently deleted!",
    icon: 'warning',
    showCancelButton: true,
    confirmButtonColor: '#c084fc',
    cancelButtonColor: '#2e2e33',
    confirmButtonText: 'Yes, clear it!',
    background: '#16161a',
    color: '#e2e8f0',
    backdrop: 'rgba(0,0,0,0.6)'
  })

  if (result.isConfirmed) {
    localStorage.removeItem('password_history')
    history.value = []
    showToast('History cleared')
    
    Swal.fire({
      title: 'Cleared!',
      text: 'Your history has been deleted.',
      icon: 'success',
      confirmButtonColor: '#c084fc',
      background: '#16161a',
      color: '#e2e8f0'
    })
  }
}

const removeFromHistory = (index) => {
  const updated = [...history.value]
  updated.splice(index, 1)
  history.value = updated
  localStorage.setItem('password_history', JSON.stringify(updated))
}

const copyToClipboard = (text, skipSave = false) => {
  navigator.clipboard.writeText(text)
  if (!skipSave) savePassword(text)
  showToast(`${text.length > 20 ? text.substring(0, 20) + '...' : text} copied to clipboard`)
}

const handleToggle = async (e) => {
  const isChecked = e.target.checked
  
  if (isChecked) {
    const result = await Swal.fire({
      title: 'Enable Local Storage?',
      text: "By enabling this, passwords will be stored in your browser's local storage ONLY when you click to copy them. You acknowledge that this data is stored on this device and that the system developer is not responsible if others gain access to your computer/browser and see these passwords.",
      icon: 'info',
      showCancelButton: true,
      confirmButtonColor: '#c084fc',
      cancelButtonColor: '#2e2e33',
      confirmButtonText: 'I understand, enable it',
      background: '#16161a',
      color: '#e2e8f0'
    })

    if (result.isConfirmed) {
      saveToLocal.value = true
      localStorage.setItem('storage_enabled', 'true')
      showToast('Storage enabled - passwords will be saved locally')
    } else {
      // Revert the checkbox state
      e.target.checked = false
      saveToLocal.value = false
      localStorage.setItem('storage_enabled', 'false')
    }
  } else {
    if (history.value.length > 0) {
      const result = await Swal.fire({
        title: 'Disable Storage?',
        text: "Turning off local storage will permanently clear your saved history. Do you want to continue?",
        icon: 'warning',
        showCancelButton: true,
        confirmButtonColor: '#ef4444',
        cancelButtonColor: '#2e2e33',
        confirmButtonText: 'Disable and Clear',
        background: '#16161a',
        color: '#e2e8f0'
      })

      if (result.isConfirmed) {
        // Clear history immediately when storage is disabled
        localStorage.removeItem('password_history')
        history.value = []
        saveToLocal.value = false
        localStorage.setItem('storage_enabled', 'false')
        showToast('Storage disabled and history cleared')
      } else {
        // Revert the checkbox state
        e.target.checked = true
        saveToLocal.value = true
        localStorage.setItem('storage_enabled', 'true')
      }
    } else {
      saveToLocal.value = false
      localStorage.setItem('storage_enabled', 'false')
      showToast('Storage disabled')
    }
  }
}


const copyAll = () => {
  const text = results.value.join('\n')
  navigator.clipboard.writeText(text)
  savePassword(text)
  showToast(`All ${results.value.length} strings copied to clipboard`)
}

onMounted(() => {
  generateRandom()
  loadHistory()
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

      <div class="storage-toggle">
        <div class="toggle-control">
          <label class="switch">
            <input type="checkbox" :checked="saveToLocal" @change="handleToggle">
            <span class="slider round"></span>
          </label>
          <span class="toggle-text">Save to Local Storage</span>
          <div class="info-wrapper">
            <span class="info-icon">?</span>
            <div class="tooltip">
              <strong>Storage Policy:</strong><br>
              Passwords will be saved to your browser's local storage <strong>ONLY when you copy them</strong> (click to copy). 
              Generated strings that are not copied are <strong>never stored</strong>. 
              Disabling this toggle will stop new items from being saved and will clear existing ones.
            </div>
          </div>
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
        <div v-for="(res, index) in results" :key="index" class="result-item">
          <code>{{ res }}</code>
          <span class="copy-hint" @click="copyToClipboard(res)">
            {{ saveToLocal ? 'Copy & Save' : 'Copy' }}
          </span>
        </div>
      </div>
    </div>

    <!-- Floating History Button -->
    <Teleport to="body">
      <button 
        v-if="history.length > 0 || saveToLocal" 
        @click="toggleDrawer" 
        class="floating-history-btn"
        :class="{ 'active': isDrawerOpen }"
      >
        <span class="history-icon-wrapper">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
        </span>
        <span v-if="history.length > 0" class="history-count">{{ history.length }}</span>
      </button>
    </Teleport>

    <!-- History Drawer -->
    <Teleport to="body">
      <div class="drawer-overlay" :class="{ 'open': isDrawerOpen }" @click="toggleDrawer">
        <div class="history-drawer glass" @click.stop>
          <div class="drawer-header">
            <div class="drawer-title">
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
              <h2>Saved History</h2>
            </div>
            <button @click="toggleDrawer" class="close-drawer">×</button>
          </div>
          
          <div class="drawer-content">
            <div v-if="history.length === 0" class="empty-history">
              <div class="status-badge" :class="{ 'status-active': saveToLocal }">
                Status: {{ saveToLocal ? 'Active' : 'Inactive' }}
              </div>
              <p>No saved passwords yet.</p>
              <span v-if="!saveToLocal">Enable "Save to Local Storage" in the configuration card to start saving copied passwords.</span>
              <span v-else>Click on any generated string to copy and save it here.</span>
            </div>
            <div v-else class="results-list">
              <div v-for="(item, index) in history" :key="index" class="result-item history-item">
                <div class="history-content">
                  <code>{{ item.text || item }}</code>
                  <span class="history-time">{{ item.timestamp || 'Legacy' }}</span>
                </div>
                <div class="history-actions">
                  <span class="copy-hint-inline" @click="copyToClipboard(item.text || item, true)">Copy</span>
                </div>
              </div>
            </div>
          </div>

          <div v-if="history.length > 0" class="drawer-footer">
            <button @click="clearHistory" class="btn-secondary danger w-full">Clear All History</button>
          </div>
        </div>
      </div>
    </Teleport>

    <!-- Toast Notification -->
    <Teleport to="body">
      <Transition name="toast">
        <div v-if="toast.show" class="toast glass" @click="closeToast">
          <p>{{ toast.message }}</p>
          <button class="toast-close" @click.stop="closeToast">×</button>
        </div>
      </Transition>
    </Teleport>
    <footer class="footer fade-in">
      <a href="https://github.com/darkcolonist/random-generator" target="_blank" rel="noopener noreferrer" class="github-link" title="View on GitHub">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="github-icon"><path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"></path></svg>
      </a>
    </footer>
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
  color: var(--primary);
  opacity: 0;
  transition: opacity 0.2s ease;
  position: absolute;
  right: 1.5rem;
  background: var(--bg-card);
  padding: 4px 10px;
  border-radius: 6px;
  border: 1px solid var(--primary);
  cursor: pointer;
  font-weight: 600;
}

.result-item:hover .copy-hint {
  opacity: 1;
}

/* Toast Styling */
.toast {
  position: fixed;
  bottom: 4rem;
  left: 50%;
  transform: translateX(-50%);
  padding: 0.75rem 1.5rem;
  border-radius: 99px;
  z-index: 9999;
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
  border: 1px solid var(--primary);
}

.toast p {
  color: #fff;
  font-weight: 500;
  font-size: 0.9rem;
  margin: 0;
}

.toast-close {
  background: rgba(255, 255, 255, 0.1);
  border: none;
  color: #fff;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.25rem;
  cursor: pointer;
  transition: all 0.2s ease;
  line-height: 1;
}

.toast-close:hover {
  background: var(--primary);
  color: #000;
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

/* Storage Toggle Styles */
.storage-toggle {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid var(--border-color);
}

.toggle-control {
  display: flex;
  align-items: center;
  gap: 12px;
}

.toggle-text {
  font-size: 0.9rem;
  color: var(--text-dim);
  user-select: none;
}

/* Switch Styling */
.switch {
  position: relative;
  display: block; /* Changed from inline-block */
  width: 44px;
  height: 24px;
  margin: 0; /* Reset global label margin */
  padding: 0; /* Clear any padding */
  flex-shrink: 0;
}

.switch input {
  opacity: 0;
  width: 0;
  height: 0;
}

.slider {
  position: absolute;
  cursor: pointer;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(255, 255, 255, 0.1);
  transition: .4s;
  border: 1px solid var(--border-color);
}

.slider:before {
  position: absolute;
  content: "";
  height: 16px;
  width: 16px;
  left: 3px;
  bottom: 3px;
  background-color: var(--text-dim);
  transition: .4s;
}

input:checked + .slider {
  background-color: rgba(192, 132, 252, 0.2);
  border-color: var(--primary);
}

input:checked + .slider:before {
  transform: translateX(20px);
  background-color: var(--primary);
  box-shadow: 0 0 10px rgba(192, 132, 252, 0.5);
}

.slider.round {
  border-radius: 34px;
}

.slider.round:before {
  border-radius: 50%;
}

/* Tooltip Styles */
.info-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.info-icon {
  width: 18px;
  height: 18px;
  background: var(--border-color);
  color: var(--text-dim);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.75rem;
  font-weight: bold;
  cursor: help;
  transition: all 0.2s ease;
}

.info-icon:hover {
  background: var(--primary);
  color: #000;
}

.tooltip {
  visibility: hidden;
  width: 250px;
  background: var(--bg-card);
  color: var(--text-main);
  text-align: left;
  border-radius: 12px;
  padding: 12px;
  position: absolute;
  z-index: 10;
  bottom: 125%;
  left: 50%;
  transform: translateX(-50%);
  opacity: 0;
  transition: opacity 0.3s;
  border: 1px solid var(--primary);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
  font-size: 0.8rem;
  line-height: 1.4;
  pointer-events: none;
}

.tooltip::after {
  content: "";
  position: absolute;
  top: 100%;
  left: 50%;
  margin-left: -5px;
  border-width: 5px;
  border-style: solid;
  border-color: var(--primary) transparent transparent transparent;
}

.info-wrapper:hover .tooltip {
  visibility: visible;
  opacity: 1;
}

/* History Styles */
.history-section {
  margin-top: 3rem;
}

.history-item {
  border-style: dashed;
}

.history-actions {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}

.history-content {
  display: flex;
  flex-direction: column;
  gap: 4px;
  flex-grow: 1;
}

.history-time {
  font-size: 0.65rem;
  color: var(--text-dim);
  font-family: 'Inter', sans-serif;
  opacity: 0.8;
}

.remove-btn {
  background: transparent;
  border: none;
  color: #ef4444;
  font-size: 1.25rem;
  cursor: pointer;
  padding: 0 5px;
  opacity: 0.5;
  transition: opacity 0.2s;
}

.remove-btn:hover {
  opacity: 1;
}

.copy-hint-inline {
  font-size: 0.7rem;
  color: var(--text-dim);
  cursor: pointer;
  opacity: 0;
  transition: opacity 0.2s ease;
}

.history-item:hover .copy-hint-inline {
  opacity: 1;
}

.copy-hint-inline:hover {
  color: var(--primary);
}

.btn-secondary.danger:hover {
  border-color: #ef4444;
  color: #ef4444;
}

.w-full {
  width: 100%;
}

/* Floating Button */
.floating-history-btn {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: var(--bg-card);
  border: 1px solid var(--glass-border);
  color: var(--primary);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 900;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
  transition: all 0.3s cubic-bezier(0.18, 0.89, 0.32, 1.28);
}

.floating-history-btn:hover {
  transform: scale(1.1) rotate(5deg);
  border-color: var(--primary);
  box-shadow: 0 0 20px rgba(192, 132, 252, 0.3);
}

.floating-history-btn.active {
  transform: scale(0.9);
  opacity: 0;
  pointer-events: none;
}

.history-count {
  position: absolute;
  top: -4px;
  right: -4px;
  background: var(--primary);
  color: #000;
  font-size: 0.75rem;
  font-weight: 800;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid var(--bg-card);
}

/* History Drawer */
.drawer-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.4);
  backdrop-filter: blur(4px);
  z-index: 1000;
  opacity: 0;
  visibility: hidden;
  transition: all 0.4s ease;
}

.drawer-overlay.open {
  opacity: 1;
  visibility: visible;
}

.history-drawer {
  position: absolute;
  top: 0;
  right: 0;
  width: 100%;
  max-width: 400px;
  height: 100%;
  background: var(--bg-card);
  border-left: 1px solid var(--glass-border);
  display: flex;
  flex-direction: column;
  transform: translateX(100%);
  transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: -10px 0 50px rgba(0, 0, 0, 0.5);
}

.drawer-overlay.open .history-drawer {
  transform: translateX(0);
}

.drawer-header {
  padding: 1.5rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid var(--border-color);
}

.drawer-title {
  display: flex;
  align-items: center;
  gap: 12px;
  color: var(--text-main);
}

.drawer-title h2 {
  font-size: 1.25rem;
  margin: 0;
  color: #fff;
}

.close-drawer {
  background: transparent;
  border: none;
  color: var(--text-dim);
  font-size: 1.5rem;
  cursor: pointer;
}

.drawer-content {
  flex: 1;
  overflow-y: auto;
  padding: 1.5rem;
}

.drawer-footer {
  padding: 1.5rem;
  border-top: 1px solid var(--border-color);
  background: rgba(0, 0, 0, 0.2);
}

.empty-history {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  text-align: center;
  color: var(--text-dim);
  gap: 12px;
}

.empty-history p {
  font-weight: 600;
  color: var(--text-main);
}

.status-badge {
  padding: 4px 12px;
  border-radius: 99px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  background: rgba(255, 255, 255, 0.05);
  color: var(--text-dim);
  border: 1px solid var(--border-color);
  margin-bottom: 0.5rem;
}

.status-badge.status-active {
  background: rgba(34, 197, 94, 0.1);
  color: #4ade80;
  border-color: rgba(34, 197, 94, 0.3);
}

.empty-history span {
  font-size: 0.85rem;
  opacity: 0.7;
}

@media (max-width: 450px) {
  .history-drawer {
    max-width: 100%;
  }
}

/* Footer Styles */
.footer {
  margin-top: 4rem;
  padding: 2rem 0;
  display: flex;
  justify-content: center;
  border-top: 1px solid var(--border-color);
  width: 100%;
}

.github-link {
  color: var(--text-dim);
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
}

.github-link:hover {
  color: var(--primary);
  transform: translateY(-2px);
}

.github-icon {
  width: 28px;
  height: 28px;
}
</style>
