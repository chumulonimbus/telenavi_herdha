<script setup>
import Home from '@/views/Home.vue'
import Kanban from '@/views/Kanban.vue'
import { ref } from 'vue'
const activeTab = ref('mainTable')
</script>

<template>
  <div class="p-4">
    <ul class="nav nav-tabs">
      <li class="nav-item">
        <a
          class="nav-link"
          :class="{ active: activeTab === 'mainTable' }"
          @click="activeTab = 'mainTable'"
        >
          Main Table
        </a>
      </li>
      <li class="nav-item">
        <a
          class="nav-link"
          :class="{ active: activeTab === 'kanban' }"
          @click="activeTab = 'kanban'"
        >
          Kanban
        </a>
      </li>
    </ul>
    <div class="tab-content p-3">
      <div v-if="activeTab === 'mainTable'">
        <Home />
      </div>

      <div v-if="activeTab === 'kanban'">
        <Kanban />
      </div>
    </div>
  </div>
</template>

<style scoped></style>
