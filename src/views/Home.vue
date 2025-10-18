<script setup>
import { ref, onMounted, computed, nextTick } from 'vue'
import apiClient from '@/plugins/axios.js'

const rawTasks = ref([])
const isLoading = ref(false)
const error = ref(null)

const searchText = ref('')
const selectedDevelopers = ref([])
const sortStates = ref([])
const selectedIds = ref(new Set())
const allSelected = computed(
  () => viewRows.value.length > 0 && viewRows.value.every((t) => selectedIds.value.has(t.id)),
)
const tempDeveloper = ref('')
function toggleSelectAll(e) {
  const checked = e.target.checked
  const set = new Set(selectedIds.value)
  if (checked) viewRows.value.forEach((t) => set.add(t.id))
  else viewRows.value.forEach((t) => set.delete(t.id))
  selectedIds.value = set
}
function toggleRow(id, e) {
  const set = new Set(selectedIds.value)
  if (e?.target?.checked ?? !set.has(id)) set.add(id)
  else set.delete(id)
  selectedIds.value = set
}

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
  Medium: '#0dcaf0',
  Low: '#06d6a0',
  'Best Effort': '#118ab2',
}
const colorByStatus = {
  'Ready to start': '#6c757d',
  'In Progress': '#0d6efd',
  'Waiting for review': '#845ef7',
  'Pending Deploy': '#ffa94d',
  Done: '#51cf66',
  Stuck: '#e03131',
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

function compareBy(a, b, key) {
  const av = a[key]
  const bv = b[key]
  if (key === 'priority') {
    return PRIORITY_ORDER.indexOf(av) - PRIORITY_ORDER.indexOf(bv)
  }
  if (key === 'status') {
    return STATUS_ORDER.indexOf(av) - STATUS_ORDER.indexOf(bv)
  }
  if (key === 'type') {
    return TYPE_ORDER.indexOf(av) - TYPE_ORDER.indexOf(bv)
  }
  if (key === 'date') {
    const an = av ? new Date(av).getTime() : 0
    const bn = bv ? new Date(bv).getTime() : 0
    return an - bn
  }
  if (typeof av === 'number' && typeof bv === 'number') return av - bv
  return String(av || '').localeCompare(String(bv || ''))
}

function sortRows(rows) {
  if (!sortStates.value.length) return rows
  const copy = [...rows]
  copy.sort((a, b) => {
    for (const s of sortStates.value) {
      const d = compareBy(a, b, s.key)
      if (d !== 0) return s.dir === 'asc' ? d : -d
    }
    return 0
  })
  return copy
}

const viewRows = computed(() => {
  const txt = searchText.value.trim().toLowerCase()
  const devs = selectedDevelopers.value
  const filtered = tasks.value.filter((t) => {
    const matchText = !txt || t.title.toLowerCase().includes(txt)
    const matchDev = !devs.length || t.developers.some((d) => devs.includes(d))
    return matchText && matchDev
  })
  return sortRows(filtered)
})

const storyPointTotals = computed(() => {
  return viewRows.value.reduce(
    (acc, t) => {
      acc.estimated += t.estimated_sp || 0
      acc.actual += t.actual_sp || 0
      return acc
    },
    { estimated: 0, actual: 0 },
  )
})

const distribution = computed(() => {
  const rows = viewRows.value
  const total = rows.length || 1
  const countBy = (keys) => {
    const map = {}
    keys.forEach((k) => (map[k] = 0))
    rows.forEach((r) => {
      const key = r
      keys.forEach(() => {})
    })
    return map
  }
  const statusMap = Object.fromEntries(STATUS_ORDER.map((k) => [k, 0]))
  const priorityMap = Object.fromEntries(PRIORITY_ORDER.map((k) => [k, 0]))
  const typeMap = Object.fromEntries(TYPE_ORDER.map((k) => [k, 0]))
  rows.forEach((r) => {
    statusMap[r.status] = (statusMap[r.status] || 0) + 1
    priorityMap[r.priority] = (priorityMap[r.priority] || 0) + 1
    typeMap[r.type] = (typeMap[r.type] || 0) + 1
  })
  const toPercents = (map) =>
    Object.entries(map).map(([k, v]) => ({ key: k, pct: Math.round((v / total) * 100) }))
  return {
    status: toPercents(statusMap),
    priority: toPercents(priorityMap),
    type: toPercents(typeMap),
  }
})

function toggleSort(key, evt) {
  const isMulti = evt?.shiftKey
  const existing = sortStates.value.find((s) => s.key === key)
  if (!existing) {
    sortStates.value = isMulti ? [...sortStates.value, { key, dir: 'asc' }] : [{ key, dir: 'asc' }]
    return
  }
  if (existing.dir === 'asc') existing.dir = 'desc'
  else {
    sortStates.value = sortStates.value.filter((s) => s.key !== key)
  }
}

function sortIcon(key) {
  const s = sortStates.value.find((x) => x.key === key)
  if (!s) return 'bi-arrow-down-up'
  return s.dir === 'asc' ? 'bi-sort-up' : 'bi-sort-down'
}

const editing = ref({})
function keyFor(taskId, field) {
  return `${taskId}-${field}`
}
function startEdit(taskId, field) {
  editing.value[keyFor(taskId, field)] = true
}
function endEdit(taskId, field) {
  delete editing.value[keyFor(taskId, field)]
}
function isEditing(taskId, field) {
  return !!editing.value[keyFor(taskId, field)]
}

const STATUS_OPTIONS = STATUS_ORDER
const PRIORITY_OPTIONS = PRIORITY_ORDER
const TYPE_OPTIONS = TYPE_ORDER

function addNewTask() {
  rawTasks.value = [
    {
      title: 'New Task',
      developer: '',
      priority: 'Medium',
      status: 'Ready to start',
      type: 'Feature Enhancements',
      'Estimated SP': 0,
      'Actual SP': 0,
      date: null,
    },
    ...rawTasks.value,
  ]
}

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

function addDeveloper(task, devName) {
  if (devName && !task.developers.includes(devName)) {
    task.developers.push(devName)
  }
  tempDeveloper.value = ''
}

function removeDeveloper(task, devName) {
  const index = task.developers.indexOf(devName)
  if (index > -1) {
    task.developers.splice(index, 1)
    nextTick(() => {})
  }
}
</script>

<template>
  <div class="task-board">
    <main class="container-fluid mt-4">
      <div class="d-flex align-items-center mb-3 toolbar">
        <button type="button" class="btn btn-primary me-3" @click="addNewTask">New task</button>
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

      <table class="table table-dark table-hover align-middle task-table">
        <thead>
          <tr>
            <th style="width: 3%">
              <input
                class="form-check-input"
                type="checkbox"
                :checked="allSelected"
                @change="toggleSelectAll"
              />
            </th>
            <th
              class="th-sort"
              style="width: 20%"
              @click="toggleSort('title', $event)"
              role="button"
            >
              <span class="th-title">Task</span>
              <i class="bi" :class="sortIcon('title')"></i>
            </th>
            <th style="width: 14%">Developer</th>
            <th
              class="th-sort"
              style="width: 14%"
              @click="toggleSort('status', $event)"
              role="button"
            >
              <span class="th-title">Status</span>
              <i class="bi" :class="sortIcon('status')"></i>
            </th>
            <th
              class="th-sort"
              style="width: 12%"
              @click="toggleSort('priority', $event)"
              role="button"
            >
              <span class="th-title">Priority</span>
              <i class="bi" :class="sortIcon('priority')"></i>
            </th>
            <th
              class="th-sort"
              style="width: 14%"
              @click="toggleSort('type', $event)"
              role="button"
            >
              <span class="th-title">Type</span>
              <i class="bi" :class="sortIcon('type')"></i>
            </th>
            <th
              class="th-sort"
              style="width: 10%"
              @click="toggleSort('date', $event)"
              role="button"
            >
              <span class="th-title">Date</span>
              <i class="bi" :class="sortIcon('date')"></i>
            </th>
            <th class="th-sort" @click="toggleSort('estimated_sp', $event)" role="button">
              <span class="th-title">Estimated SP</span>
              <i class="bi" :class="sortIcon('estimated_sp')"></i>
            </th>
            <th class="th-sort" @click="toggleSort('actual_sp', $event)" role="button">
              <span class="th-title">Actual SP</span>
              <i class="bi" :class="sortIcon('actual_sp')"></i>
            </th>
          </tr>
        </thead>
        <tbody>
          <tr v-if="isLoading">
            <td colspan="9" class="text-center">
              <div class="spinner-border spinner-border-sm" role="status">
                <span class="visually-hidden">Loading...</span>
              </div>
              Loading tasks...
            </td>
          </tr>
          <tr v-else-if="error">
            <td colspan="9" class="text-center text-danger">{{ error }}</td>
          </tr>
          <template v-else>
            <tr v-for="task in viewRows" :key="task.id">
              <td>
                <input
                  class="form-check-input"
                  type="checkbox"
                  :checked="selectedIds.has(task.id)"
                  @change="toggleRow(task.id, $event)"
                />
              </td>
              <td>
                <div v-if="!isEditing(task.id, 'title')" @click="startEdit(task.id, 'title')">
                  {{ task.title }}
                </div>
                <input
                  v-else
                  v-model="task.title"
                  class="form-control form-control-sm bg-dark text-light border-0"
                  @blur="endEdit(task.id, 'title')"
                  @keydown.enter.prevent="endEdit(task.id, 'title')"
                />
              </td>
              <td>
                <div
                  v-if="!isEditing(task.id, 'developers')"
                  @click="startEdit(task.id, 'developers')"
                >
                  <div
                    class="d-flex align-items-center gap-2 flex-wrap"
                    :class="{ 'empty-cell': task.developers.length === 0 }"
                  >
                    <span
                      v-for="dev in task.developers"
                      :key="dev"
                      class="avatar-initial"
                      :title="dev"
                      >{{ initials(dev) }}</span
                    >
                    <span v-if="task.developers.length === 0" class="text-muted"
                      >Click to add developers</span
                    >
                  </div>
                </div>
                <div v-else class="developer-edit">
                  <div class="d-flex align-items-center gap-2 flex-wrap mb-2">
                    <span
                      v-for="dev in task.developers"
                      :key="dev"
                      class="avatar-initial selected-dev"
                      :title="dev"
                    >
                      {{ initials(dev) }}
                      <button
                        type="button"
                        class="btn-close btn-close-white"
                        @click="removeDeveloper(task, dev)"
                      ></button>
                    </span>
                  </div>
                  <select
                    v-model="tempDeveloper"
                    class="form-select form-select-sm bg-dark text-light border-0"
                    @change="addDeveloper(task, $event.target.value)"
                  >
                    <option value="">Select developer...</option>
                    <option
                      v-for="dev in allDevelopers"
                      :key="dev"
                      :value="dev"
                      :disabled="task.developers.includes(dev)"
                    >
                      {{ dev }}
                    </option>
                  </select>
                  <div class="mt-2">
                    <button
                      type="button"
                      class="btn btn-sm btn-outline-secondary"
                      @click="endEdit(task.id, 'developers')"
                    >
                      Done
                    </button>
                  </div>
                </div>
              </td>
              <td>
                <div v-if="!isEditing(task.id, 'status')" @click="startEdit(task.id, 'status')">
                  <span
                    class="status-badge"
                    :style="{ backgroundColor: colorByStatus[task.status] }"
                    >{{ task.status }}</span
                  >
                </div>
                <select
                  v-else
                  v-model="task.status"
                  class="form-select form-select-sm bg-dark text-light border-0"
                  @blur="endEdit(task.id, 'status')"
                >
                  <option v-for="opt in STATUS_OPTIONS" :key="opt" :value="opt">{{ opt }}</option>
                </select>
              </td>
              <td>
                <div v-if="!isEditing(task.id, 'priority')" @click="startEdit(task.id, 'priority')">
                  <span
                    class="status-badge"
                    :style="{ backgroundColor: colorByPriority[task.priority] }"
                    >{{ task.priority }}</span
                  >
                </div>
                <select
                  v-else
                  v-model="task.priority"
                  class="form-select form-select-sm bg-dark text-light border-0"
                  @blur="endEdit(task.id, 'priority')"
                >
                  <option v-for="opt in PRIORITY_OPTIONS" :key="opt" :value="opt">{{ opt }}</option>
                </select>
              </td>
              <td>
                <div v-if="!isEditing(task.id, 'type')" @click="startEdit(task.id, 'type')">
                  <span class="status-badge" :style="{ backgroundColor: colorByType[task.type] }">{{
                    task.type
                  }}</span>
                </div>
                <select
                  v-else
                  v-model="task.type"
                  class="form-select form-select-sm bg-dark text-light border-0"
                  @blur="endEdit(task.id, 'type')"
                >
                  <option v-for="opt in TYPE_OPTIONS" :key="opt" :value="opt">{{ opt }}</option>
                </select>
              </td>
              <td>
                <div v-if="!isEditing(task.id, 'date')" @click="startEdit(task.id, 'date')">
                  {{ formatDate(task.date) }}
                </div>
                <input
                  v-else
                  type="date"
                  class="form-control form-control-sm bg-dark text-light border-0"
                  :value="task.date ? new Date(task.date).toISOString().slice(0, 10) : ''"
                  @input="task.date = $event.target.value"
                  @blur="endEdit(task.id, 'date')"
                />
              </td>
              <td>
                <div
                  v-if="!isEditing(task.id, 'estimated_sp')"
                  @click="startEdit(task.id, 'estimated_sp')"
                >
                  {{ task.estimated_sp }} SP
                </div>
                <input
                  v-else
                  type="number"
                  min="0"
                  class="form-control form-control-sm bg-dark text-light border-0"
                  v-model.number="task.estimated_sp"
                  @blur="endEdit(task.id, 'estimated_sp')"
                />
              </td>
              <td>
                <div
                  v-if="!isEditing(task.id, 'actual_sp')"
                  @click="startEdit(task.id, 'actual_sp')"
                >
                  {{ task.actual_sp }} SP
                </div>
                <input
                  v-else
                  type="number"
                  min="0"
                  class="form-control form-control-sm bg-dark text-light border-0"
                  v-model.number="task.actual_sp"
                  @blur="endEdit(task.id, 'actual_sp')"
                />
              </td>
            </tr>
          </template>

          <tr class="add-task-row">
            <td><i class="bi bi-plus"></i></td>
            <td colspan="8">
              <input
                type="text"
                class="add-task-input"
                placeholder="Add task"
                @keydown.enter.prevent="addNewTask"
              />
            </td>
          </tr>
        </tbody>
        <tfoot>
          <tr>
            <td colspan="7"></td>
            <td class="total-sum">{{ storyPointTotals.estimated }} SP sum</td>
            <td class="total-sum">{{ storyPointTotals.actual }} SP sum</td>
          </tr>
          <tr>
            <td></td>
            <td colspan="2">
              <div class="legend">Status</div>
              <div class="bar">
                <span
                  v-for="s in distribution.status"
                  :key="s.key"
                  class="seg"
                  :style="{ width: s.pct + '%', background: colorByStatus[s.key] }"
                  :title="s.key + ' ' + s.pct + '%'"
                />
              </div>
            </td>
            <td colspan="2">
              <div class="legend">Priority</div>
              <div class="bar">
                <span
                  v-for="p in distribution.priority"
                  :key="p.key"
                  class="seg"
                  :style="{ width: p.pct + '%', background: colorByPriority[p.key] }"
                  :title="p.key + ' ' + p.pct + '%'"
                />
              </div>
            </td>
            <td colspan="3">
              <div class="legend">Type</div>
              <div class="bar">
                <span
                  v-for="t in distribution.type"
                  :key="t.key"
                  class="seg"
                  :style="{ width: t.pct + '%', background: colorByType[t.key] }"
                  :title="t.key + ' ' + t.pct + '%'"
                />
              </div>
            </td>
          </tr>
        </tfoot>
      </table>
    </main>
  </div>
</template>

<style scoped>
.task-board {
  background-color: #1a1d21;
  color: #e0e0e0;
  padding: 1rem;
  min-height: 100vh;
}
.task-table {
  border-collapse: separate;
  border-spacing: 0;
  border-radius: 8px;
  overflow: hidden;
}

.task-table th,
.task-table td {
  border: 0;
  border-bottom: 1px solid #343a40;
  vertical-align: middle;
}

.task-table thead th {
  background-color: #212529;
  border-bottom: 2px solid #454d55;
  color: #adb5bd;
  font-weight: 500;
  text-transform: uppercase;
  font-size: 0.8rem;
}
.th-sort {
  position: relative;
  padding-right: 24px;
}
.th-sort .th-title {
  float: left;
}
.th-sort .bi {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  opacity: 0.8;
}
.task-table tbody tr:last-child td {
  border-bottom: 0;
}

.table-hover > tbody > tr:hover > * {
  --bs-table-accent-bg: #2c3136;
}

.form-check-input {
  background-color: #343a40;
  border-color: #6c757d;
}
.form-check-input:checked {
  background-color: #0d6efd;
  border-color: #0d6efd;
}

.avatar {
  width: 28px;
  height: 28px;
  border-radius: 50%;
}

.avatar-initial {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: #2c3136;
  color: #e0e0e0;
  font-size: 0.75rem;
  border: 1px solid #3b4046;
}

.status-badge {
  display: inline-block;
  padding: 5px 12px;
  border-radius: 12px;
  color: white;
  font-size: 0.85em;
  font-weight: 500;
  text-align: center;
  min-width: 120px;
}

.add-task-row td {
  color: #6c757d;
}
.add-task-input {
  background: transparent;
  border: none;
  color: #e0e0e0;
  width: 100%;
  padding: 6px 0;
}
.add-task-input:focus {
  outline: none;
}

.total-sum {
  color: #adb5bd;
  font-size: 0.9em;
  font-weight: 500;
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

.legend {
  color: #889096;
  font-size: 0.8rem;
  margin-bottom: 6px;
}
.bar {
  display: flex;
  width: 100%;
  height: 10px;
  border-radius: 6px;
  overflow: hidden;
  background: #2c3136;
  border: 1px solid #3b4046;
}
.bar .seg {
  display: inline-block;
}

.developer-edit {
  min-width: 200px;
}

.selected-dev {
  position: relative;
  padding-right: 20px;
}

.selected-dev .btn-close {
  position: absolute;
  top: -2px;
  right: -2px;
  width: 12px;
  height: 12px;
  font-size: 8px;
  padding: 0;
  background: #dc3545;
  border-radius: 50%;
  opacity: 1;
}

.selected-dev .btn-close:hover {
  background: #c82333;
}

.empty-cell {
  min-height: 32px;
  padding: 8px;
  border: 1px dashed #6c757d;
  border-radius: 4px;
  cursor: pointer;
  transition: border-color 0.2s;
}

.empty-cell:hover {
  border-color: #adb5bd;
  background-color: rgba(108, 117, 125, 0.1);
}
</style>
