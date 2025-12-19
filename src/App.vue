<template>
  <v-app>
    <main-layout>
      <router-view></router-view>
    </main-layout>
  </v-app>
</template>

<script setup>
import { computed, watchEffect } from 'vue';
import MainLayout from './Layouts/MainLayout.vue';

const title = computed(() => `Dazzle Ywain`);

watchEffect(() => {
  document.title = title.value;
});
</script>
