<template>
  <v-navigation-drawer
    v-model="drawer"
    app
    color="primary"
    temporary>
    <v-sheet
      class="pa-4 d-flex flex-column align-center"
      color="#000020">
      <v-avatar
        class="mb-4"
        color="blue-grey-lighten-2"
        size="53">
        <v-icon
          icon="mdi-account"
          size="x-large"
          color="white"></v-icon>
      </v-avatar>
      <div class="user-name">Dazzle Ywain M. Galanida</div>
      <div class="user-email">DazzleYwain@gmail.com</div>
    </v-sheet>

    <v-divider></v-divider>

    <v-list nav>
      <router-link
        class="no-underline-v-list-item"
        to="/">
        <v-list-item
          link
          class="sidebar-hover"
          :class="{ selected: route.path === '/' }">
          <template #prepend>
            <v-icon
              icon="mdi-home"
              color="white"
              size="default"></v-icon>
          </template>
          <v-list-item-title class="text-body-2"> Home </v-list-item-title>
        </v-list-item>
      </router-link>
    </v-list>

    <template v-slot:append>
      <v-footer
        class="d-flex flex-column text-center"
        color="primary">
        <div>
          <strong style="font-size: 0.99rem">{{ appName }}</strong>
          <br />
          <strong>Rinnegan ©</strong> —
          {{ new Date().getFullYear() }}
        </div>
      </v-footer>
    </template>
  </v-navigation-drawer>

  <nav-bar
    :hasDrawer="true"
    :errors="errors"
    :flash="flash"
    :can="can"
    @toggleDrawer="toggleDrawer" />
</template>

<script setup>
import { computed, ref } from 'vue';
import NavBar from './NavBar.vue';
import { useRoute } from 'vue-router'; // Use Vue Router instead of Inertia

const props = defineProps({
  errors: Object,
  flash: Object,
  can: Array,
});

const route = useRoute(); // Hook to get current path
const drawer = ref(false);

const toggleDrawer = () => {
  drawer.value = !drawer.value;
};

// Replaced page.props with a static value or a global config
const appName = computed(() => {
  return 'Birthday Invitation';
});
</script>

<style scoped>
.user-name,
.user-email {
  word-wrap: break-word;
  word-break: break-word;
  overflow-wrap: break-word;
  text-align: center;
  max-width: 100%;
  display: inline-block;
  white-space: normal;
  color: white; /* ✅ Default name/email is white */
}

/* Style for the user's name */
.user-name {
  font-weight: bold;
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
}

/* Style for the user's email */
.user-email {
  font-size: 0.9rem;
}

/* Smaller screens */
@media (max-width: 600px) {
  .user-name {
    font-size: 0.8rem;
  }
  .user-email {
    font-size: 0.8rem;
  }
}

/* Larger screens */
@media (min-width: 1200px) {
  .user-name {
    font-size: 1rem;
  }
  .user-email {
    font-size: 0.9rem;
  }
}

/* Selected state (stays active) */
.sidebar-hover.selected {
  background-color: #000020 !important;
  border-radius: 6px;
}
.sidebar-hover.selected .v-list-item-title,
.sidebar-hover.selected .v-icon {
  color: white !important;
}

/* ✅ Click/press only (temporary, not staying) */
.sidebar-hover:active {
  background-color: #000020 !important;
  border-radius: 6px;
}
.sidebar-hover:active .v-list-item-title,
.sidebar-hover:active .v-icon {
  color: black !important;
}

/* Hover effect */
.sidebar-hover:hover {
  background-color: #808080;
  transition: background-color 0.3s ease, color 0.3s ease;
  border-radius: 6px;
  cursor: pointer;
}
.sidebar-hover:hover .v-list-item-title,
.sidebar-hover:hover .v-icon {
  color: white !important;
}

/* NEW CSS for custom ripple color */
.sidebar-hover :deep(.v-ripple__container) {
  color: white !important;
}

/* Remove underline from Inertia's Link */
.no-underline-v-list-item {
  text-decoration: none !important;
}

/* ✅ Make ALL sidebar text and icons white by default */
.no-underline-v-list-item .v-list-item-title,
.no-underline-v-list-item .v-icon {
  color: white !important;
}
</style>
