<template>
  <v-app>
    <v-app-bar color="blue">
      <v-toolbar-title>Список дел и целей</v-toolbar-title>
      <v-spacer></v-spacer>
      <v-btn :to="{ name: 'Home' }" text>Главная</v-btn>
      <v-btn :to="{ name: 'Todos' }" text>Задачи</v-btn>
      <v-btn :to="{ name: 'Goals' }" text>Цели</v-btn>
    </v-app-bar>
    
    <v-main>
      <router-view></router-view>
    </v-main>
  </v-app>
</template>

<script>
export default {
  name: 'App'
}
</script>