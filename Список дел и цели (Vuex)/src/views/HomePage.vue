<template>
  <v-container>
    <v-card class="mt-4">
      <v-card-title>Vue Router, Vuex</v-card-title>
      <v-card-text>
        
        <v-row class="my-4">
          <v-col cols="6">
            <v-card variant="outlined" class="pa-3 text-center">
              <div class="text-h5">{{ stats.totalTodos }}</div>
              <div class="text-caption">Всего задач</div>
            </v-card>
          </v-col>
          <v-col cols="6">
            <v-card variant="outlined" class="pa-3 text-center">
              <div class="text-h5">{{ stats.totalGoals }}</div>
              <div class="text-caption">Всего целей</div>
            </v-card>
          </v-col>
        </v-row>
        
        <v-list>
          <v-list-item>
            <v-list-item-title><router-link :to="{ name: 'Todos' }">Задачи</router-link></v-list-item-title>
          </v-list-item>
          <v-list-item>
            <v-list-item-title><router-link :to="{ name: 'Goals' }">Цели</router-link></v-list-item-title>
          </v-list-item>
        </v-list>
      </v-card-text>
    </v-card>
  </v-container>
</template>

<script>
export default {
  name: 'HomePage',
  computed: {
    stats() {
      return this.$store.getters.stats
    }
  }
}
</script>