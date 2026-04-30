<script setup>
import { ref, computed, nextTick } from 'vue'

// --- État ---
const newTodo = ref('')
const newPriority = ref('medium')
const filter = ref('all')       // 'all' | 'active' | 'done'
const search = ref('')

// Édition inline
const editingId = ref(null)     // id de la tâche en cours d'édition
const editingText = ref('')
const editInput = ref(null)     // référence vers l'<input> d'édition dans le DOM

// Charge les todos depuis localStorage au démarrage
const todos = ref(JSON.parse(localStorage.getItem('todos') || '[]'))

function save() {
  localStorage.setItem('todos', JSON.stringify(todos.value))
}

// --- Actions : ajout ---
function addTodo() {
  const text = newTodo.value.trim()
  if (!text) return
  todos.value.push({ id: Date.now(), text, done: false, priority: newPriority.value })
  newTodo.value = ''
  save()
}

// --- Actions : toggle / suppression ---
function toggleTodo(todo) {
  todo.done = !todo.done
  save()
}

function deleteTodo(id) {
  todos.value = todos.value.filter(t => t.id !== id)
  save()
}

function clearDone() {
  todos.value = todos.value.filter(t => !t.done)
  save()
}

// --- Actions : édition inline ---
// nextTick attend que Vue mette à jour le DOM avant de donner le focus
async function startEdit(todo) {
  editingId.value = todo.id
  editingText.value = todo.text
  await nextTick()
  editInput.value?.focus()
}

function confirmEdit(todo) {
  const text = editingText.value.trim()
  if (text) {
    todo.text = text
    save()
  }
  editingId.value = null
}

function cancelEdit() {
  editingId.value = null
}

// --- Computed ---
const filteredTodos = computed(() => {
  let result = todos.value

  // Filtre statut
  if (filter.value === 'active') result = result.filter(t => !t.done)
  if (filter.value === 'done')   result = result.filter(t => t.done)

  // Filtre recherche (insensible à la casse)
  const q = search.value.trim().toLowerCase()
  if (q) result = result.filter(t => t.text.toLowerCase().includes(q))

  return result
})

const remaining = computed(() => todos.value.filter(t => !t.done).length)

// Couleurs des priorités
const priorityLabel = { high: 'Haute', medium: 'Moyenne', low: 'Basse' }
</script>

<template>
  <div class="todo-app">
    <h1>Mes tâches</h1>

    <!-- Formulaire d'ajout -->
    <form class="add-form" @submit.prevent="addTodo">
      <input
        v-model="newTodo"
        type="text"
        placeholder="Nouvelle tâche..."
        class="todo-input"
      />
      <!-- Sélecteur de priorité -->
      <select v-model="newPriority" class="priority-select">
        <option value="high">🔴 Haute</option>
        <option value="medium">🟡 Moyenne</option>
        <option value="low">🟢 Basse</option>
      </select>
      <button type="submit" class="btn btn-primary">Ajouter</button>
    </form>

    <!-- Barre de recherche -->
    <input
      v-model="search"
      type="search"
      placeholder="🔍 Rechercher une tâche..."
      class="todo-input search-input"
    />

    <!-- Filtres statut -->
    <div class="filters">
      <button
        v-for="f in ['all', 'active', 'done']"
        :key="f"
        class="btn"
        :class="{ active: filter === f }"
        @click="filter = f"
      >
        {{ f === 'all' ? 'Toutes' : f === 'active' ? 'À faire' : 'Terminées' }}
      </button>
    </div>

    <!-- Liste des todos -->
    <ul class="todo-list">
      <li
        v-for="todo in filteredTodos"
        :key="todo.id"
        class="todo-item"
        :class="[{ done: todo.done }, `priority-${todo.priority || 'medium'}`]"
      >
        <input
          type="checkbox"
          :checked="todo.done"
          @change="toggleTodo(todo)"
        />

        <!-- Mode lecture : double-clic pour éditer -->
        <span
          v-if="editingId !== todo.id"
          class="todo-text"
          @dblclick="startEdit(todo)"
          title="Double-clic pour modifier"
        >
          {{ todo.text }}
        </span>

        <!-- Mode édition : affiché à la place du texte -->
        <input
          v-else
          ref="editInput"
          v-model="editingText"
          class="edit-input"
          @keyup.enter="confirmEdit(todo)"
          @keyup.escape="cancelEdit"
          @blur="confirmEdit(todo)"
        />

        <span class="priority-badge" :class="`badge-${todo.priority || 'medium'}`">
          {{ priorityLabel[todo.priority || 'medium'] }}
        </span>

        <button class="btn btn-delete" @click="deleteTodo(todo.id)">✕</button>
      </li>
    </ul>

    <!-- Pied de page -->
    <div v-if="todos.length > 0" class="footer">
      <span>{{ remaining }} tâche{{ remaining !== 1 ? 's' : '' }} restante{{ remaining !== 1 ? 's' : '' }}</span>
      <button v-if="todos.some(t => t.done)" class="btn btn-ghost" @click="clearDone">
        Supprimer terminées
      </button>
    </div>

    <p v-if="filteredTodos.length === 0" class="empty">
      {{ search ? 'Aucun résultat pour "' + search + '".' : 'Aucune tâche à afficher.' }}
    </p>
  </div>
</template>

<style scoped>
/* ── Carte principale ── */
.todo-app {
  max-width: 560px;
  margin: 48px auto;
  padding: 36px 32px;
  background: rgba(255, 255, 255, 0.07);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 24px;
  box-shadow: 0 32px 64px rgba(0, 0, 0, 0.35);
  font-family: 'Inter', system-ui, sans-serif;
  color: #f0f0f5;
}

h1 {
  font-size: 1.75rem;
  font-weight: 700;
  letter-spacing: -0.5px;
  margin: 0 0 28px;
  background: linear-gradient(135deg, #fff 30%, #a78bfa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* ── Formulaire d'ajout ── */
.add-form {
  display: flex;
  gap: 8px;
  margin-bottom: 10px;
}

.todo-input {
  flex: 1;
  padding: 11px 16px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 12px;
  font-size: 15px;
  color: #f0f0f5;
  outline: none;
  transition: border-color 0.2s, background 0.2s;
}
.todo-input::placeholder { color: rgba(255,255,255,0.35); }
.todo-input:focus {
  border-color: #a78bfa;
  background: rgba(167, 139, 250, 0.1);
}

.search-input {
  width: 100%;
  box-sizing: border-box;
  margin-bottom: 14px;
}

.priority-select {
  padding: 11px 10px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 12px;
  font-size: 14px;
  color: #f0f0f5;
  outline: none;
  cursor: pointer;
}
.priority-select option { background: #1e1b2e; color: #f0f0f5; }

/* ── Filtres ── */
.filters {
  display: flex;
  gap: 6px;
  margin-bottom: 20px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 12px;
  padding: 4px;
}

/* ── Liste ── */
.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-left: 4px solid rgba(255,255,255,0.15);
  border-radius: 14px;
  transition: background 0.2s, opacity 0.2s, transform 0.15s;
}
.todo-item:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateX(2px);
}
.todo-item.done {
  opacity: 0.4;
}
.todo-item.done .todo-text {
  text-decoration: line-through;
  color: rgba(240,240,245,0.5);
}

.priority-high   { border-left-color: #f87171; }
.priority-medium { border-left-color: #fbbf24; }
.priority-low    { border-left-color: #34d399; }

/* Checkbox custom */
.todo-item input[type="checkbox"] {
  width: 18px;
  height: 18px;
  accent-color: #a78bfa;
  cursor: pointer;
  flex-shrink: 0;
}

.todo-text {
  flex: 1;
  font-size: 15px;
  cursor: text;
  line-height: 1.4;
}

.edit-input {
  flex: 1;
  font-size: 15px;
  padding: 4px 10px;
  background: rgba(167, 139, 250, 0.15);
  border: 1.5px solid #a78bfa;
  border-radius: 8px;
  color: #f0f0f5;
  outline: none;
}

/* Badge priorité */
.priority-badge {
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.4px;
  padding: 3px 9px;
  border-radius: 99px;
  white-space: nowrap;
  text-transform: uppercase;
}
.badge-high   { background: rgba(248,113,113,0.18); color: #fca5a5; }
.badge-medium { background: rgba(251,191,36,0.18);  color: #fcd34d; }
.badge-low    { background: rgba(52,211,153,0.18);  color: #6ee7b7; }

/* ── Pied de page ── */
.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 20px;
  padding-top: 16px;
  border-top: 1px solid rgba(255,255,255,0.08);
  font-size: 13px;
  color: rgba(240,240,245,0.45);
}

.empty {
  text-align: center;
  color: rgba(240,240,245,0.3);
  margin-top: 36px;
  font-size: 14px;
}

/* ── Boutons ── */
.btn {
  flex: 1;
  padding: 8px 14px;
  border: none;
  border-radius: 9px;
  background: transparent;
  cursor: pointer;
  font-size: 13px;
  font-weight: 500;
  color: rgba(240,240,245,0.5);
  transition: all 0.2s;
}
.btn:hover {
  background: rgba(255,255,255,0.08);
  color: #f0f0f5;
}
.btn.active {
  background: #a78bfa;
  color: #fff;
  font-weight: 600;
}
.btn-primary {
  flex: none;
  padding: 11px 20px;
  background: linear-gradient(135deg, #7c3aed, #a78bfa);
  color: #fff;
  font-weight: 600;
  font-size: 14px;
  border-radius: 12px;
  white-space: nowrap;
  box-shadow: 0 4px 14px rgba(124, 58, 237, 0.4);
}
.btn-primary:hover {
  background: linear-gradient(135deg, #6d28d9, #8b5cf6);
  box-shadow: 0 6px 20px rgba(124, 58, 237, 0.5);
}
.btn-delete {
  flex: none;
  padding: 4px 8px;
  color: rgba(240,240,245,0.2);
  font-size: 13px;
}
.btn-delete:hover {
  background: rgba(248,113,113,0.15);
  color: #f87171;
}
.btn-ghost {
  flex: none;
  font-size: 12px;
  color: rgba(240,240,245,0.35);
}
.btn-ghost:hover {
  background: rgba(248,113,113,0.12);
  color: #f87171;
}
</style>
