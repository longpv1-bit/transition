<template>
  <div>
    <button @click="show = !show">Toggle</button>
    <MyTransition>
      <div v-if="show" class="box">Hello</div>
    </MyTransition>
    <Transition name="fade" appear>
      <p>Hello world!</p>
    </Transition>
  </div>
</template>

<script setup>
import { ref } from "vue";
import MyTransition from "./MyTransition.vue";
const show = ref(false);
</script>
<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
