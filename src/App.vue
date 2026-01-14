<script setup>
import { RouterLink, RouterView } from 'vue-router'
import NavigationBar from './components/layout/NavigationBar.vue';
</script>

<template>
  <div>
    <NavigationBar class="w-full"/>
    <div class="grid justify-center">
      <RouterView />
    </div>
  </div>

</template>
