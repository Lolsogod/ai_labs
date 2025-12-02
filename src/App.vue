<script setup>
import { ref } from 'vue'

import Lab1 from './Labs/Lab1.vue'
import Lab2 from "./Labs/Lab2.vue"
import Lab3 from "./Labs/Lab3.vue"

const activeTab = ref('lab1')
</script>

<template>
  <div class="container">
    <div class="tabs">
      <div
          class="tab"
          :class="{ active: activeTab === 'lab1' }"
          @click="activeTab = 'lab1'"
      >
        Лаб 1 (Угадай животное)
      </div>

      <div
          class="tab"
          :class="{ active: activeTab === 'lab2' }"
          @click="activeTab = 'lab2'"
      >
        Лаб 2 (Вычисление логических выражений (Дийкстра))
      </div>

      <div
          class="tab"
          :class="{ active: activeTab === 'lab3' }"
          @click="activeTab = 'lab3'"
      >
        Лаб 3 (Упрощение)
      </div>
    </div>

    <!-- Контент активной вкладки -->
    <div class="tab-content">
      <Lab1 v-if="activeTab === 'lab1'" />
      <Lab2 v-if="activeTab === 'lab2'" />
      <Lab3 v-if="activeTab === 'lab3'" />
    </div>

  </div>
</template>

<style scoped>
.container {
  padding: 20px;
  font-family: sans-serif;
}

.tabs {
  display: flex;
  margin-bottom: 15px;
}

.tab {
  padding: 10px 20px;
  cursor: pointer;
  border-bottom: none;
  margin-right: 5px;
  border-top-left-radius: 6px;
  border-top-right-radius: 6px;
  transition: background 0.2s, font-weight 0.2s;
}

.tab.active {
  border-bottom: 2px solid #646cff;
}

</style>

