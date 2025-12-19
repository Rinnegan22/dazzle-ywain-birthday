<template>
  <nav-side-bar
    :errors="errors"
    :flash="flash"
    :can="can" />

  <v-main>
    <v-container fluid>
      <slot></slot>
    </v-container>
  </v-main>
</template>

<script setup>
import NavSideBar from './Navigation/NavSideBar.vue';

defineProps({
  errors: Object,
  flash: Object,
  can: Array,
});
</script>
