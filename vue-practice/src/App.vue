<script setup lang="ts">
import Chapter from './components/Chapter.vue';
import ScoreProvider from './store/ScoreProvider.vue';

// 하이픈을 쓰는 경우는 뷰가 컴포넌트로 인식할 수 있게 자동으로 이름을 바꾼다
// template에 가져다 쓸때는 기존 파일명으로 써도 된다
import VIf from './components/v-if.vue';
import VIfFor from './components/v-if-for.vue';
import Model from './components/Model.vue';
import RefVsReactive from './components/RefVsReactive.vue';
// import TodoApp from './components/Todo/TodoApp.vue'


</script>

<template>
  <!-- <TodoApp/> -->
  <ScoreProvider>
    <Chapter />
  </ScoreProvider>

  <!-- <hr> -->
  <!-- <RefVsReactive /> -->
  <!-- <Model /> -->
  <!-- <v-if /> -->
  <!-- <v-if-for /> -->
</template>



<style scoped>

</style>
