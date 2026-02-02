<template>
  <div>
    <button @click="show = !show" class="translate">Toggle</button>

    <!-- <Transition>
      <p v-if="show">Hello world!</p>
    </Transition> -->

    <!-- Đặt tên transition -->
    <!-- <Transition name="fade">
      <p v-if="show">Hello world!</p>
    </Transition> -->

    <!-- CSS Transitions -->
    <!-- <Transition name="slide-fade">
      <p v-if="show">Hello world!</p>
    </Transition> -->

    <!-- CSS Animation thêm  -->
    <!-- <Transition name="bounce">
      <p v-if="show" style="text-align: center">
        Hello here is some bouncy text!
      </p>
    </Transition> -->

    <!-- Custom Transition Classes -->
    <!-- <Transition
      name="custom-classes"
      enter-active-class="my-enter"
      leave-active-class="my-leave"
    >
      <p v-if="show" style="text-align: center">
        Hello here is some bouncy text!
      </p>
    </Transition> -->

    <!-- Nested Transition -->
    <Transition name="nested" :duration="500">
      <div v-if="show" class="outer">
        <div class="inner">Hello</div>
      </div>
    </Transition>
  </div>
</template>
<script setup>
import { ref } from "vue";
const show = ref(false);
</script>
<style scoped>
.v-enter-active,
.v-leave-active {
  transition: 0.5s ease;
}

.v-enter-from,
.v-leave-to {
  opacity: 0;
}

/* Đặt tên transition */
.fade-enter-active,
.fade-leave-active {
  transition: 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateX(20px);
}
/* CSS Transitions */
/*
  Enter and leave animations can use different
  durations and timing functions.
*/
.slide-fade-enter-active {
  transition: all 0.3s ease-out;
}

.slide-fade-leave-active {
  transition: all 0.8s cubic-bezier(1, 0.5, 0.8, 1);
}

.slide-fade-enter-from,
.slide-fade-leave-to {
  transform: translateX(20px);
  opacity: 0;
}
/* CSS Animation thêm */
.bounce-enter-active {
  animation: bounce-in 0.5s;
}
.bounce-leave-active {
  animation: bounce-in 0.5s reverse;
}
@keyframes bounce-in {
  0% {
    transform: scale(0);
  }
  50% {
    transform: scale(1.25);
  }
  100% {
    transform: scale(1);
  }
}
/* Vue thêm *-leave-active và *-leave-to gần như cùng lúc */
.bounce-leave-to {
  /* opacity: 0; */
}

/* Custom Transition Classes */
.my-enter {
  animation: bounce-in 0.5s;
}
.my-leave {
  animation: bounce-in 0.5s reverse;
}
@keyframes bounce-in {
  0% {
    transform: scale(0);
  }
  50% {
    transform: scale(1.25);
  }
  100% {
    transform: scale(1);
  }
}

/*  Nested */
/* ROOT element */
/* này vẫn chạy đúng tuy nhiên ko tháy đc do Root mờ dần NGAY TỪ ĐẦU đổi transition-delay: 0.1s là thấy*/
/* .nested-enter-active,
.nested-leave-active {
  transition: opacity 0.3s ease;
}

.nested-enter-from,
.nested-leave-to {
  opacity: 0;
} */
/* ROOT */
/* .nested-enter-active {
  transition: opacity 0.3s ease;
}
.nested-enter-from {
  opacity: 0;
} */

/* KHÔNG fade khi leave */

/* ELEMENT CON */
.nested-enter-active .inner,
.nested-leave-active .inner {
  transition: all 0.3s ease;
  transition-delay: 0.2s;
}

.nested-enter-from .inner,
.nested-leave-to .inner {
  transform: translateX(30px);
  opacity: 0;
}

/* Styling cho Button */
button {
  padding: 12px 24px;
  font-size: 16px;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.6);
}

button:active {
  transform: translateY(0);
  box-shadow: 0 2px 8px rgba(102, 126, 234, 0.4);
}

/* Styling cho Paragraph */
p {
  font-size: 18px;
  color: #333;
  font-weight: 500;
  line-height: 1.6;
  margin: 20px 0;
  padding: 20px;
  background: linear-gradient(
    135deg,
    rgba(102, 126, 234, 0.1) 0%,
    rgba(118, 75, 162, 0.1) 100%
  );
  border-left: 4px solid #667eea;
  border-radius: 6px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}
</style>
