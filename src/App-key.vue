<template>
  <div>
    <Transition name="fade" mode="out-in" appear>
      <p :key="message">{{ message }}</p>
    </Transition>

    <button @click="toggle">Toggle</button>
  </div>
</template>

<script setup>
import { ref } from "vue";

const message = ref("Hello");

function toggle() {
  message.value = message.value === "Hello" ? "Bye" : "Hello";
}
</script>
<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
