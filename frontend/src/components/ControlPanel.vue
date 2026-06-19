<script setup lang="ts">
import { ref, computed } from 'vue'
import { useFluidStore } from '../store/fluid'
import { PRESETS } from '../utils/sph-engine'
import type { Preset } from '../types'

const store = useFluidStore()

const showSaveDialog = ref(false)
const newPresetName = ref('')
const newPresetDesc = ref('')
const saveError = ref('')

const builtinPresets = computed(() => PRESETS)
const customPresets = computed(() => store.customPresets)

function selectPreset(preset: Preset) {
  store.initSimulation(preset)
}

function toggleRun() {
  if (store.isRunning) {
    store.stop()
  } else {
    store.start()
  }
}

function reset() {
  store.reset()
}

function stepOnce() {
  store.stepOnce()
}

function openSaveDialog() {
  newPresetName.value = ''
  newPresetDesc.value = ''
  saveError.value = ''
  showSaveDialog.value = true
}

function closeSaveDialog() {
  showSaveDialog.value = false
}

function confirmSavePreset() {
  const name = newPresetName.value.trim()
  if (!name) {
    saveError.value = '请输入预设名称'
    return
  }
  if (store.presetNameExists(name)) {
    saveError.value = '该预设名称已存在，请使用其他名称'
    return
  }
  const success = store.saveCustomPreset(newPresetName.value, newPresetDesc.value)
  if (success) {
    closeSaveDialog()
  } else {
    saveError.value = '保存失败，请重试'
  }
}

function deletePreset(preset: Preset, e: Event) {
  e.stopPropagation()
  if (confirm(`确定要删除预设「${preset.label}」吗？`)) {
    store.deleteCustomPreset(preset.name)
  }
}

function onGravity(e: Event) {
  store.updateParam('gravity', parseFloat((e.target as HTMLInputElement).value))
}
function onViscosity(e: Event) {
  store.updateParam('viscosity', parseFloat((e.target as HTMLInputElement).value))
}
function onSmoothingRadius(e: Event) {
  store.updateParam('smoothingRadius', parseFloat((e.target as HTMLInputElement).value))
}
function onParticleCount(e: Event) {
  store.particleCount = parseInt((e.target as HTMLInputElement).value)
}
function onDt(e: Event) {
  store.updateParam('dt', parseFloat((e.target as HTMLInputElement).value))
}
</script>

<template>
  <div class="w-72 bg-gray-800 rounded-lg border border-gray-700 p-4 flex flex-col gap-4 overflow-auto h-full">
    <!-- Presets -->
    <div>
      <div class="flex items-center justify-between mb-2">
        <h3 class="text-xs font-semibold text-gray-400 uppercase tracking-wider">预设场景</h3>
        <button
          @click="openSaveDialog"
          class="text-xs px-2 py-1 rounded bg-purple-600 hover:bg-purple-700 text-white transition"
          title="保存当前参数为自定义预设"
        >
          + 保存预设
        </button>
      </div>

      <div v-if="builtinPresets.length > 0" class="mb-2">
        <p class="text-[10px] text-gray-500 mb-1">内置预设</p>
        <div class="grid grid-cols-2 gap-2">
          <button
            v-for="preset in builtinPresets"
            :key="preset.name"
            @click="selectPreset(preset)"
            class="text-xs px-2 py-2 rounded transition text-left"
            :class="store.currentPreset.name === preset.name
              ? 'bg-blue-600 text-white'
              : 'bg-gray-700 text-gray-300 hover:bg-gray-600'"
          >
            {{ preset.label }}
          </button>
        </div>
      </div>

      <div v-if="customPresets.length > 0">
        <p class="text-[10px] text-gray-500 mb-1">我的预设</p>
        <div class="space-y-1">
          <div
            v-for="preset in customPresets"
            :key="preset.name"
            class="flex items-center gap-1"
          >
            <button
              @click="selectPreset(preset)"
              class="flex-1 text-xs px-2 py-2 rounded transition text-left"
              :class="store.currentPreset.name === preset.name
                ? 'bg-purple-600 text-white'
                : 'bg-gray-700 text-gray-300 hover:bg-gray-600'"
            >
              {{ preset.label }}
            </button>
            <button
              @click="deletePreset(preset, $event)"
              class="text-xs px-2 py-2 rounded bg-red-900 hover:bg-red-800 text-red-300 transition"
              title="删除该预设"
            >
              ✕
            </button>
          </div>
        </div>
      </div>

      <p class="text-xs text-gray-500 mt-2">{{ store.currentPreset.description || (store.currentPreset.isCustom ? '自定义预设' : '') }}</p>
    </div>

    <!-- Controls -->
    <div class="flex gap-2">
      <button
        @click="toggleRun"
        class="flex-1 py-2 rounded text-sm font-medium transition"
        :class="store.isRunning
          ? 'bg-red-600 hover:bg-red-700 text-white'
          : 'bg-green-600 hover:bg-green-700 text-white'"
      >
        {{ store.isRunning ? '暂停' : '开始' }}
      </button>
      <button
        @click="reset"
        class="flex-1 bg-gray-700 hover:bg-gray-600 text-gray-200 py-2 rounded text-sm transition"
      >
        重置
      </button>
      <button
        @click="stepOnce"
        :disabled="store.isRunning"
        class="flex-1 bg-gray-700 hover:bg-gray-600 disabled:opacity-40 text-gray-200 py-2 rounded text-sm transition"
      >
        单步
      </button>
    </div>

    <!-- Parameters -->
    <div class="space-y-3">
      <h3 class="text-xs font-semibold text-gray-400 uppercase tracking-wider">模拟参数</h3>

      <div>
        <label class="flex justify-between text-xs text-gray-400 mb-1">
          <span>重力</span>
          <span class="text-gray-300">{{ store.params.gravity.toFixed(1) }}</span>
        </label>
        <input
          type="range" min="0" max="20" step="0.1"
          :value="store.params.gravity"
          @input="onGravity"
          class="w-full accent-blue-500 h-1.5"
        />
      </div>

      <div>
        <label class="flex justify-between text-xs text-gray-400 mb-1">
          <span>粘性</span>
          <span class="text-gray-300">{{ store.params.viscosity.toFixed(1) }}</span>
        </label>
        <input
          type="range" min="0" max="5" step="0.1"
          :value="store.params.viscosity"
          @input="onViscosity"
          class="w-full accent-blue-500 h-1.5"
        />
      </div>

      <div>
        <label class="flex justify-between text-xs text-gray-400 mb-1">
          <span>光滑半径</span>
          <span class="text-gray-300">{{ store.params.smoothingRadius.toFixed(0) }}</span>
        </label>
        <input
          type="range" min="10" max="50" step="1"
          :value="store.params.smoothingRadius"
          @input="onSmoothingRadius"
          class="w-full accent-blue-500 h-1.5"
        />
      </div>

      <div>
        <label class="flex justify-between text-xs text-gray-400 mb-1">
          <span>粒子数量</span>
          <span class="text-gray-300">{{ store.particleCount }}</span>
        </label>
        <input
          type="range" min="200" max="2000" step="50"
          :value="store.particleCount"
          @input="onParticleCount"
          class="w-full accent-blue-500 h-1.5"
        />
        <p class="text-xs text-gray-600 mt-0.5">重置后生效</p>
      </div>

      <div>
        <label class="flex justify-between text-xs text-gray-400 mb-1">
          <span>时间步长</span>
          <span class="text-gray-300">{{ store.params.dt.toFixed(4) }}</span>
        </label>
        <input
          type="range" min="0.001" max="0.02" step="0.001"
          :value="store.params.dt"
          @input="onDt"
          class="w-full accent-blue-500 h-1.5"
        />
      </div>
    </div>

    <!-- Stats -->
    <div class="mt-auto pt-3 border-t border-gray-700">
      <h3 class="text-xs font-semibold text-gray-400 uppercase tracking-wider mb-2">运行状态</h3>
      <div class="grid grid-cols-2 gap-2 text-xs">
        <div class="bg-gray-900 rounded px-2 py-1.5">
          <span class="text-gray-500">FPS</span>
          <p class="text-green-400 font-mono text-sm">{{ store.fps }}</p>
        </div>
        <div class="bg-gray-900 rounded px-2 py-1.5">
          <span class="text-gray-500">粒子数</span>
          <p class="text-blue-400 font-mono text-sm">{{ store.particleArray.length }}</p>
        </div>
        <div class="bg-gray-900 rounded px-2 py-1.5">
          <span class="text-gray-500">平均密度</span>
          <p class="text-yellow-400 font-mono text-sm">{{ store.avgDensity.toFixed(0) }}</p>
        </div>
        <div class="bg-gray-900 rounded px-2 py-1.5">
          <span class="text-gray-500">最大速度</span>
          <p class="text-red-400 font-mono text-sm">{{ store.maxVelocity.toFixed(1) }}</p>
        </div>
      </div>
    </div>

    <!-- Save Preset Modal -->
    <div
      v-if="showSaveDialog"
      class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50"
      @click.self="closeSaveDialog"
    >
      <div class="bg-gray-800 rounded-lg border border-gray-700 p-5 w-80 shadow-xl">
        <h3 class="text-lg font-semibold text-white mb-4">保存自定义预设</h3>

        <div class="space-y-3">
          <div>
            <label class="block text-xs text-gray-400 mb-1">预设名称 <span class="text-red-400">*</span></label>
            <input
              v-model="newPresetName"
              type="text"
              placeholder="例如：低粘度高速流"
              maxlength="20"
              class="w-full px-3 py-2 bg-gray-900 border border-gray-700 rounded text-sm text-white placeholder-gray-600 focus:border-purple-500 focus:outline-none"
              @keyup.enter="confirmSavePreset"
            />
          </div>

          <div>
            <label class="block text-xs text-gray-400 mb-1">描述（可选）</label>
            <textarea
              v-model="newPresetDesc"
              placeholder="描述这个预设的特点..."
              rows="3"
              maxlength="100"
              class="w-full px-3 py-2 bg-gray-900 border border-gray-700 rounded text-sm text-white placeholder-gray-600 focus:border-purple-500 focus:outline-none resize-none"
            />
          </div>

          <div class="bg-gray-900 rounded p-3 text-xs text-gray-400 space-y-1">
            <p class="font-semibold text-gray-300 mb-1">将保存以下参数：</p>
            <p>重力: {{ store.params.gravity.toFixed(1) }} | 粘性: {{ store.params.viscosity.toFixed(1) }}</p>
            <p>光滑半径: {{ store.params.smoothingRadius.toFixed(0) }} | 粒子数: {{ store.particleCount }}</p>
            <p>时间步长: {{ store.params.dt.toFixed(4) }}</p>
            <p>初始配置: {{ store.currentPreset.initialConfig }}</p>
          </div>

          <p v-if="saveError" class="text-xs text-red-400">{{ saveError }}</p>
        </div>

        <div class="flex gap-2 mt-5">
          <button
            @click="closeSaveDialog"
            class="flex-1 py-2 rounded text-sm bg-gray-700 hover:bg-gray-600 text-gray-300 transition"
          >
            取消
          </button>
          <button
            @click="confirmSavePreset"
            class="flex-1 py-2 rounded text-sm bg-purple-600 hover:bg-purple-700 text-white transition"
          >
            保存
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
