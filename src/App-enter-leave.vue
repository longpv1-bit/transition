<template>
  <div>
    <button @click="addItem">Add</button>
    <button @click="removeItem">Remove</button>
    <button @click="shuffleEmployeeProjects">Shuffle</button>

    <TransitionGroup name="list" tag="ul">
      <li v-for="item in items" :key="item" class="item">
        {{ item }}
      </li>
    </TransitionGroup>
  </div>
</template>
<script setup>
import { ref } from "vue";

const items = ref([1, 2, 3]);
console.log(Math.random() - 0.5);
function addItem() {
  const index = Math.floor(Math.random() * (items.value.length + 1));
  items.value.splice(index, 0, items.value.length + 1);
}
const shuffleEmployeeProjects = () => {
  items.value.sort(() => Math.random() - 0.5);
};
function removeItem() {
  items.value.pop();
}
</script>
<style scoped>
.list-move,
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}
.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}
.list-leave-active {
  position: absolute;
}
</style>
