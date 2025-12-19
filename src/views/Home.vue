<template>
  <img
    :src="computeSrc"
    alt="Background"
    style="
      position: fixed; /* Changed from absolute to fixed */
      top: 0;
      left: 0;
      height: 100%;
      width: 100%;
      object-fit: cover;
      z-index: 0;
    " />

  <v-container style="position: relative; z-index: 1">
    <v-row
      no-gutters
      class="text-center">
      <v-col cols="12">
        <v-card
          elevation="0"
          variant="text"
          color="transparent"
          class="py-10">
          <p class="text-h6 font-weight-regular text-blue-darken-3">A little</p>

          <p class="invitation-text-large">
            {{ typedTextSailor }}
            <span
              class="typing-cursor"
              v-if="typedTextSailor.length < textToTypeSailor.length"
              >|</span
            >
          </p>

          <p class="invitation-text-large-blue">is ready to be blessed!</p>
          <p class="text-h6 font-weight-regular mt-4 text-blue-darken-3">
            Please join us as we celebrate the
          </p>
        </v-card>
      </v-col>

      <v-col cols="12">
        <v-card
          elevation="0"
          variant="text"
          color="transparent">
          <p class="text-h5 font-weight-bold text-blue-darken-4">Christening</p>
          <p class="text-h5 font-weight-bold text-blue-darken-4">and</p>
          <p class="text-h4 font-weight-bold text-blue-darken-4">
            1st Birthday
          </p>
          <p class="text-h6 font-weight-regular text-blue-darken-4">
            of our dear son,
          </p>
        </v-card>
      </v-col>

      <v-col
        cols="12"
        class="mt-4">
        <v-card
          elevation="0"
          variant="text"
          color="transparent">
          <p
            class="text-h3 font-weight-black invitation-text-name"
            v-html="typedTextName + nameCursor"></p>
        </v-card>
      </v-col>

      <v-col
        cols="12"
        class="mt-4">
        <div class="d-flex justify-center">
          <v-img
            src="/images/dazzle1.png"
            alt="Baby Dazzle Ywain"
            style="width: 60%; max-width: 300px; border-radius: 10px" />
        </div>
      </v-col>
    </v-row>

    <party-details />
  </v-container>
</template>

<script setup>
import { computed, ref, watch, onMounted, nextTick } from 'vue';
import { useDisplay } from 'vuetify';
import PartyDetails from './Home/PartyDetails.vue';

const { mobile } = useDisplay();

const showAddBtn = ref(true);

watch(
  () => mobile.value,
  (newVal) => {
    showAddBtn.value = !newVal;
  },
  { immediate: true },
);

const computeSrc = computed(() => {
  if (!showAddBtn.value) {
    return `/images/bg222.jpg`;
  }

  return `/images/final_background.png`;
});

const typingSpeed = 100;

const textToTypeSailor = 'Sailor';
const typedTextSailor = ref('');

const startTypingSailor = () => {
  let i = 0;
  const typingInterval = setInterval(() => {
    if (i < textToTypeSailor.length) {
      typedTextSailor.value += textToTypeSailor.charAt(i);
      i++;
    } else {
      clearInterval(typingInterval);
      nextTick(startTypingName);
    }
  }, typingSpeed);
};

const textToTypeName = 'Dazzle\nYwain';
const typedTextName = ref('');
const nameCursor = ref('');

const startTypingName = () => {
  let i = 0;
  // Show the cursor while typing
  nameCursor.value = '<span class="typing-cursor typing-cursor-name">|</span>';

  const typingInterval = setInterval(() => {
    if (i < textToTypeName.length) {
      const char = textToTypeName.charAt(i);
      if (char === '\n') {
        typedTextName.value += '<br>';
      } else {
        typedTextName.value += char;
      }
      i++;
    } else {
      clearInterval(typingInterval);
    }
  }, typingSpeed);
};

onMounted(() => {
  startTypingSailor();
});
</script>

<style scoped>
.invitation-text-large {
  font-family: 'Georgia', serif;
  font-size: 3.5rem;
  font-weight: 900;
  color: #a0522d;
  line-height: 0.8;
}

.invitation-text-large-blue {
  font-family: 'Georgia', serif;
  font-size: 3.5rem;
  font-weight: 900;
  color: #4682b4;
  line-height: 1;
}

.invitation-text-name {
  font-family: 'Times New Roman', serif;
  font-size: 4rem;
  font-weight: 900;
  color: #a0522d;
  line-height: 0.9;
}

/* --- Typing Cursor Styles --- */
@keyframes blink {
  0% {
    opacity: 1;
  }
  50% {
    opacity: 0;
  }
  100% {
    opacity: 1;
  }
}

.typing-cursor {
  animation: blink 1s step-end infinite;
  font-weight: 900;
  font-size: 4rem;
  line-height: 0.9;
  vertical-align: top;
  color: #a0522d; /* Match the name color */
}

/* Hide the cursor initially in the name block to only show the main cursor */
.typing-cursor-name {
  display: none;
}

/* --- Invitation Text Styles --- */
.invitation-text-large {
  font-family: 'Georgia', serif;
  font-size: 3.5rem;
  font-weight: 900;
  color: #a0522d;
  line-height: 0.8;
  display: inline-block;
}

.invitation-text-large-blue {
  font-family: 'Georgia', serif;
  font-size: 3.5rem;
  font-weight: 900;
  color: #4682b4;
  line-height: 1;
}

.invitation-text-name {
  font-family: 'Times New Roman', serif;
  font-size: 4rem;
  font-weight: 900;
  color: #a0522d;
  line-height: 0.9;
}
</style>
