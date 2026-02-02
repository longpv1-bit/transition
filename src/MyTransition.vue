<template>
  <Transition name="my-fade">
    <slot></slot>
  </Transition>
</template>

<style>
.my-fade-enter-active,
.my-fade-leave-active {
  transition: opacity 0.4s ease;
}
.my-fade-enter-from,
.my-fade-leave-to {
  opacity: 0;
}
</style>
