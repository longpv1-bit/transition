<template>
  <div>
    <button @click="addItems">Add items</button>
    <button @click="clearItems">Clear</button>

    <TransitionGroup
      tag="ul"
      :css="false"
      @before-enter="onBeforeEnter"
      @enter="onEnter"
      @leave="onLeave"
      class="list"
    >
      <li
        v-for="(item, index) in items"
        :key="item"
        class="item"
        :data-index="index"
      >
        Item {{ item }}
      </li>
    </TransitionGroup>
  </div>
</template>

<script setup>
import { ref } from "vue";

const items = ref([]);

function addItems() {
  items.value = [1, 2, 3, 4, 5];
}

function clearItems() {
  items.value = [];
}

/* Lưu index ban đầu trước khi enter */
function onBeforeEnter(el) {
  el._initialIndex = Number(el.dataset.index);
}

/* ENTER (stagger) */
function onEnter(el, done) {
  const index = el._initialIndex ?? Number(el.dataset.index);
  const delay = index * 100;

  el.style.opacity = 0;
  el.style.transform = "translateY(20px)";
  el.style.transition = "opacity 0.3s ease, transform 0.3s ease";
  el.style.transitionDelay = `${delay}ms`;

  requestAnimationFrame(() => {
    el.style.opacity = 1;
    el.style.transform = "translateY(0)";
  });

  setTimeout(done, delay + 300);
}

/* LEAVE (stagger) - Lưu index ngay khi bắt đầu leave */
function onLeave(el, done) {
  // Lưu index hiện tại ngay lập tức
  if (el._leaveIndex === undefined) {
    el._leaveIndex = Number(el.dataset.index);
  }

  const index = el._leaveIndex;
  const delay = index * 100;

  el.style.transition = "opacity 0.3s ease, transform 0.3s ease";
  el.style.transitionDelay = `${delay}ms`;
  el.style.opacity = 0;
  el.style.transform = "translateY(20px)";

  setTimeout(done, delay + 300);
}
</script>

<style scoped>
.list {
  padding: 0;
}

.item {
  list-style: none;
  margin: 6px 0;
  padding: 10px;
  background: #e3f2fd;
  border-radius: 6px;
}
</style>
