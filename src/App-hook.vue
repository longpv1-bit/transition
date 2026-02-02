<template>
  <div>
    <button @click="toggle">Toggle</button>

    <Transition
      @before-enter="onBeforeEnter"
      @enter="onEnter"
      @after-enter="onAfterEnter"
      @before-leave="onBeforeLeave"
      @leave="onLeave"
      @after-leave="onAfterLeave"
    >
      <div v-if="show" class="box">Hello</div>
    </Transition>
  </div>
</template>

<script setup>
import { ref } from "vue";

const show = ref(false);

function toggle() {
  show.value = !show.value;
}

/* ================= ENTER ================= */

/**
 * DOM vừa được insert
 * Chưa có animation
 * Tương đương: .v-enter-from
 */
function onBeforeEnter(el) {
  el.style.opacity = 0;
  el.style.transform = "translateX(30px)";
}

/**
 * Bắt đầu animation
 * PHẢI gọi done() khi xong
 */
function onEnter(el, done) {
  el.style.transition = "all 0.5s ease";

  // sang frame tiếp theo mới đổi style → mới animate
  requestAnimationFrame(() => {
    el.style.opacity = 1;
    el.style.transform = "translateX(0)";
  });

  // báo cho Vue khi animation kết thúc
  el.addEventListener("transitionend", done, { once: true });
}

/**
 * Gọi sau khi done()
 */
function onAfterEnter(el) {
  // animation vào đã xong
}

/* ================= LEAVE ================= */

/**
 * Trước khi rời DOM
 */
function onBeforeLeave(el) {
  // có thể set trạng thái ban đầu nếu muốn
}

/**
 * Animation khi rời
 */
function onLeave(el, done) {
  el.style.transition = "all 0.5s ease";

  requestAnimationFrame(() => {
    el.style.opacity = 0;
    el.style.transform = "translateX(30px)";
  });

  el.addEventListener("transitionend", done, { once: true });
}

/**
 * Sau khi element bị remove khỏi DOM
 */
function onAfterLeave(el) {
  // animation rời đã xong
}
</script>

<style>
.box {
  width: 120px;
  padding: 20px;
  background: #42b883;
  color: white;
  margin-top: 10px;
}
</style>
