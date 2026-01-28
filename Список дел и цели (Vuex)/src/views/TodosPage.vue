<template>
  <v-container>
    <v-card class="mt-4">
      <v-card-title>Мой список дел (Vuex)</v-card-title>
      
      <v-card-text>
        <v-text-field
          v-model="newTask"
          label="Новая задача"
          placeholder="Введите задачу..."
          @keyup.enter="addTask"
          variant="outlined"
        ></v-text-field>
        
        <v-btn @click="addTask" color="blue" block class="mb-4">
          Добавить задачу
        </v-btn>
        
        <v-list>
          <v-list-item v-for="task in todos" :key="task.id">
            <template v-slot:prepend>
              <v-checkbox
                :model-value="task.completed"
                @change="toggleTodo(task.id)"
              ></v-checkbox>
            </template>
            
            <v-list-item-title :class="{ 'text-decoration-line-through': task.completed }">
              {{ task.text }}
            </v-list-item-title>
            
            <template v-slot:append>
              <v-btn
                @click="deleteTodo(task.id)"
                icon="mdi-delete"
                variant="text"
                size="small"
              ></v-btn>
            </template>
          </v-list-item>
        </v-list>
        
        <v-alert v-if="todos.length === 0" type="info">
          Нет задач.
        </v-alert>
      </v-card-text>
      
      <v-card-actions>
        <v-chip color="blue">
          Всего: {{ todos.length }}
        </v-chip>
        <v-spacer></v-spacer>
        <v-chip color="green">
          Выполнено: {{ completedTodosCount }}
        </v-chip>
      </v-card-actions>
    </v-card>
  </v-container>
</template>

<script>
export default {
  name: 'TodosPage',
  data() {
    return {
      newTask: ''
    }
  },
  computed: {
    todos() {
      return this.$store.getters.allTodos
    },
    completedTodosCount() {
      return this.$store.getters.completedTodos.length
    }
  },
  methods: {
    addTask() {
      if (this.newTask.trim()) {
        this.$store.dispatch('addTodo', this.newTask)
        this.newTask = ''
      }
    },
    toggleTodo(id) {
      this.$store.dispatch('toggleTodo', id)
    },
    deleteTodo(id) {
      this.$store.dispatch('deleteTodo', id)
    }
  }
}
</script>