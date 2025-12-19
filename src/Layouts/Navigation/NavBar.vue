<template>
  <v-app-bar
    flat
    scroll-behavior="collapse"
    class="transparent-bar">
    <v-app-bar-nav-icon
      v-if="hasDrawer"
      @click="toggleDrawer" />
    <template
      v-if="false"
      v-slot:append>
      <switch-theme />
    </template>
  </v-app-bar>
</template>

<script setup>
import SwitchTheme from './Components/SwitchTheme.vue';

const props = defineProps({
  hasDrawer: {
    type: Boolean,
    default: false,
  },
  errors: Object,
  flash: Object,
  can: Array,
});

const emits = defineEmits(['toggleDrawer']);
const toggleDrawer = () => {
  emits('toggleDrawer');
};
</script>

<style scoped>
.transparent-bar {
  /* Targets the internal background element of the app bar */
  background-color: transparent !important;
  border-bottom: none !important;
}
/* You might also need to target the elevation shadow directly */
.transparent-bar .v-toolbar__content {
  box-shadow: none !important;
}
</style>
