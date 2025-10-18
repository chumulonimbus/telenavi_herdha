<script setup>
import { ref, onMounted, computed } from 'vue'
import apiClient from '@/plugins/axios.js'

const rawTasks = ref([])
const isLoading = ref(false)
const error = ref(null)

const searchText = ref('')
const selectedDevelopers = ref([])
const sortStates = ref([])

const PRIORITY_ORDER = ['Critical', 'High', 'Medium', 'Low', 'Best Effort']
const STATUS_ORDER = [
  'Ready to start',
  'In Progress',
  'Waiting for review',
  'Pending Deploy',
  'Done',
  'Stuck',
]
const TYPE_ORDER = ['Feature Enhancements', 'Other', 'Bug']

const colorByPriority = {
  Critical: '#ef476f',
  High: '#f78c6b',
  Medium: '#ffd166',
  Low: '#06d6a0',
  'Best Effort': '#118ab2',
}
const colorByStatus = {
  'Ready to start': '#4dabf7',
  'In Progress': '#f59f00',
  'Waiting for review': '#845ef7',
  'Pending Deploy': '#ffa94d',
  Done: '#51cf66',
  Stuck: '#ff6b6b',
}
const colorByType = {
  'Feature Enhancements': '#20c997',
  Other: '#6c757d',
  Bug: '#e03131',
}

function parseDevelopers(dev) {
  return String(dev || '')
    .split(',')
    .map((d) => d.trim())
    .filter(Boolean)
}

const tasks = computed(() =>
  rawTasks.value.map((t, idx) => ({
    id: idx + 1,
    title: t.title,
    developers: parseDevelopers(t.developer),
    status: t.status,
    priority: t.priority,
    type: t.type,
    date: t.date ? new Date(t.date) : null,
    estimated_sp: Number(t['Estimated SP'] ?? t.estimated_sp ?? 0),
    actual_sp: Number(t['Actual SP'] ?? t.actual_sp ?? 0),
  })),
)

const allDevelopers = computed(() => {
  const set = new Set()
  tasks.value.forEach((t) => t.developers.forEach((d) => set.add(d)))
  return Array.from(set).sort()
})

const kanbanColumns = computed(() => {
  const columns = {}
  STATUS_ORDER.forEach((status) => {
    columns[status] = []
  })

  tasks.value.forEach((task) => {
    if (columns[task.status]) {
      columns[task.status].push(task)
    }
  })

  return columns
})

const filteredTasks = computed(() => {
  const txt = searchText.value.trim().toLowerCase()
  const devs = selectedDevelopers.value
  return tasks.value.filter((t) => {
    const matchText = !txt || t.title.toLowerCase().includes(txt)
    const matchDev = !devs.length || t.developers.some((d) => devs.includes(d))
    return matchText && matchDev
  })
})

const filteredKanbanColumns = computed(() => {
  const columns = {}
  STATUS_ORDER.forEach((status) => {
    columns[status] = []
  })

  filteredTasks.value.forEach((task) => {
    if (columns[task.status]) {
      columns[task.status].push(task)
    }
  })

  return columns
})

const fetchPost = async () => {
  isLoading.value = true
  try {
    const response = await apiClient.get('f7861fc0-9071-4034-afed-777f3b590c3c')
    rawTasks.value = Array.isArray(response.data?.data) ? response.data.data : []
  } catch (err) {
    console.error('Gagal mengambil data:', err)
    error.value = 'Tidak dapat memuat data dari server.'
  } finally {
    isLoading.value = false
  }
}

onMounted(() => {
  fetchPost()
})

function initials(name) {
  const parts = String(name).split(' ').filter(Boolean)
  return parts
    .slice(0, 2)
    .map((p) => p[0]?.toUpperCase())
    .join('')
}

function formatDate(d) {
  if (!d) return '-'
  const date = d instanceof Date ? d : new Date(d)
  return date.toLocaleDateString(undefined, { day: '2-digit', month: 'short', year: 'numeric' })
}
</script>

<template>
  <div class="kanban-board">
    <main class="container-fluid mt-4">
      <!-- Toolbar -->
      <div class="d-flex align-items-center mb-3 toolbar">
        <button type="button" class="btn btn-primary me-3">New task</button>
        <div class="input-group me-3" style="max-width: 280px">
          <span class="input-group-text"><i class="bi bi-search"></i></span>
          <input
            v-model="searchText"
            type="text"
            class="form-control"
            placeholder="Search by task"
          />
        </div>
        <div class="dropdown me-2">
          <button
            class="btn btn-outline-secondary dropdown-toggle"
            type="button"
            data-bs-toggle="dropdown"
          >
            <i class="bi bi-person-circle me-1"></i> Person
          </button>
          <ul
            class="dropdown-menu dropdown-menu-dark p-2"
            style="max-height: 260px; overflow: auto; min-width: 220px"
          >
            <li v-for="dev in allDevelopers" :key="dev" class="dropdown-item">
              <label class="d-flex align-items-center gap-2">
                <input
                  class="form-check-input"
                  type="checkbox"
                  :value="dev"
                  v-model="selectedDevelopers"
                />
                <span>{{ dev }}</span>
              </label>
            </li>
            <li><hr class="dropdown-divider" /></li>
            <li><button class="dropdown-item" @click="selectedDevelopers = []">Clear</button></li>
          </ul>
        </div>
      </div>

      <div v-if="isLoading" class="text-center py-5">
        <div class="spinner-border spinner-border-lg" role="status">
          <span class="visually-hidden">Loading...</span>
        </div>
        <p class="mt-3">Loading tasks...</p>
      </div>

      <div v-else-if="error" class="text-center py-5 text-danger">
        <i class="bi bi-exclamation-triangle fs-1"></i>
        <p class="mt-3">{{ error }}</p>
      </div>

      <div v-else class="kanban-container">
        <div class="row g-3">
          <div v-for="status in STATUS_ORDER" :key="status" class="col-lg-2 col-md-4 col-sm-6">
            <div class="kanban-column" :style="{ borderTopColor: colorByStatus[status] }">
              <div class="kanban-header">
                <h6 class="kanban-title">{{ status }}</h6>
                <span class="kanban-count">{{ filteredKanbanColumns[status]?.length || 0 }}</span>
              </div>
              <div class="kanban-cards">
                <div
                  v-for="task in filteredKanbanColumns[status]"
                  :key="task.id"
                  class="kanban-card"
                >
                  <div class="card-header">
                    <h6 class="card-title">{{ task.title }}</h6>
                  </div>
                  <div class="card-body">
                    <div class="task-meta">
                      <div
                        class="priority-badge"
                        :style="{ backgroundColor: colorByPriority[task.priority] }"
                      >
                        {{ task.priority }}
                      </div>
                      <div class="type-badge" :style="{ backgroundColor: colorByType[task.type] }">
                        {{ task.type }}
                      </div>
                    </div>
                    <div class="task-sp">
                      <span class="sp-text">{{ task.estimated_sp }} SP</span>
                    </div>
                    <div class="task-developers">
                      <span
                        v-for="dev in task.developers"
                        :key="dev"
                        class="dev-avatar"
                        :title="dev"
                      >
                        {{ initials(dev) }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
.kanban-board {
  background-color: #1a1d21;
  color: #e0e0e0;
  padding: 1rem;
  min-height: 100vh;
}

.toolbar .form-control,
.toolbar .input-group-text {
  background-color: #2c3136;
  border-color: #454d55;
  color: #e0e0e0;
}
.toolbar .form-control::placeholder {
  color: #6c757d;
}

.kanban-container {
  overflow-x: auto;
  padding-bottom: 1rem;
}

.kanban-column {
  background-color: #2c3136;
  border-radius: 8px;
  border-top: 4px solid;
  min-height: 500px;
  padding: 0;
  margin-bottom: 1rem;
}

.kanban-header {
  padding: 1rem;
  border-bottom: 1px solid #3b4046;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.kanban-title {
  margin: 0;
  font-size: 0.9rem;
  font-weight: 600;
  color: #e0e0e0;
}

.kanban-count {
  background-color: #495057;
  color: #e0e0e0;
  padding: 0.25rem 0.5rem;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 500;
}

.kanban-cards {
  padding: 0.5rem;
  min-height: 400px;
}

.kanban-card {
  background-color: #343a40;
  border-radius: 6px;
  margin-bottom: 0.75rem;
  border: 1px solid #495057;
  transition: all 0.2s ease;
  cursor: pointer;
}

.kanban-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  border-color: #6c757d;
}

.card-header {
  padding: 0.75rem 0.75rem 0.5rem;
  border-bottom: 1px solid #495057;
}

.card-title {
  margin: 0;
  font-size: 0.85rem;
  font-weight: 500;
  color: #e0e0e0;
  line-height: 1.3;
}

.card-body {
  padding: 0.5rem 0.75rem 0.75rem;
}

.task-meta {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
  flex-wrap: wrap;
}

.priority-badge,
.type-badge {
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-size: 0.7rem;
  font-weight: 500;
  color: white;
  text-align: center;
}

.task-sp {
  margin-bottom: 0.5rem;
}

.sp-text {
  font-size: 0.75rem;
  color: #adb5bd;
  font-weight: 500;
}

.task-developers {
  display: flex;
  gap: 0.25rem;
  flex-wrap: wrap;
}

.dev-avatar {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: #495057;
  color: #e0e0e0;
  font-size: 0.65rem;
  font-weight: 500;
  border: 1px solid #6c757d;
}

@media (max-width: 768px) {
  .kanban-container .row {
    flex-direction: column;
  }

  .kanban-column {
    min-height: 300px;
  }

  .kanban-cards {
    min-height: 200px;
  }
}

.kanban-cards:empty::after {
  content: 'No tasks';
  display: block;
  text-align: center;
  color: #6c757d;
  font-style: italic;
  padding: 2rem;
}
</style>
