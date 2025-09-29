
<!-- 

디렉티브는 v- 접두사로 시작하는 특별한 속성입니다
디렉티브의 값은 컴포넌트의 상태에 접근할 수 있는 JS 표현식입니다


-->



<script setup lang="ts">
import { ref } from 'vue';


  const titleClass = ref('title');

  const toggle = () => {
    titleClass.value = titleClass.value === 'title' ? 'done' : 'title'
  }

</script>

<template>
  <div>
    <!-- 디렉티브 -->
     <!-- 표현식이라고 생각하면 된다. 기존에 리액트에서는 문자만 받았는데 여기서는
    함수, 변수명 다 입력 가능하다 -->
    <h1 v-bind:class="titleClass">나는 빨강!</h1>
    <h1 :class="titleClass">나는 빨강!</h1>
    <button type="button" @click="toggle">change</button>
  </div>
</template>

<style scoped>

.title{
  color: red;
}

.done{
  color: yellowgreen;
}

</style>