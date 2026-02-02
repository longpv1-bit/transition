<template>
  <div>
    <button @click="view = true">Home</button>
    <button @click="view = false">About</button>

    <Transition name="fade" mode="out-in">
      <component :is="currentTab"></component>
    </Transition>
  </div>
</template>
<script setup>
import { ref, computed } from "vue";
import Home from "./components/Home.vue";
import About from "./components/About.vue";

const view = ref(true);
const currentTab = computed(() => {
  return view.value ? Home : About;
});
</script>
<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.4s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
