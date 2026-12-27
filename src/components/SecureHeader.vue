<script setup lang=ts>
import { useRouter } from 'vue-router';

defineProps<{ title: string }>();
const router = useRouter();

function goMenu() {
  void router.push('/menu');
}
</script>

<template>
  <header class=secure-header>
    <button class='icon-button menu-button' type='button' aria-label='Main menu' @click='goMenu'></button>
    <h1>{{ title }}</h1>
    <div class='header-actions'>
      <slot name='actions'></slot>
    </div>
  </header>
</template>
