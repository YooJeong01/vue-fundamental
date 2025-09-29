<!-- setup 속성을 export default를 의미함 -->

<!-- 
ref : 원시값 {string, number, boolean} 을 반응성으로 만들기위해 사용
내부적으로 proxy를 사용하여 속성 접근을 감시한다
shallow copy
ref를 많이 쓴다

reative : 
객체 타입 (object, array, function)을 깊은 반응성(deep reactive)으로 만들기 위한 방법
내부적으로 proxy를 사용하여 속성 접근을 감시한다
deep copy 


vue v2.0 에서
  object를 넣을 경우 ref는 재할당하면 반응성을 유지함,
  reactive는 반응형 상실 -> 에러는 안나지만 값이 안 바뀐다

vue v3.0에서는 모두 반응성을 유지한다


-->



<script setup lang="ts">
import { reactive, ref } from 'vue';

  // ref도 reactive처럼 객체를 넣어줘도 되는데 나중에 값 쓸때는 .message 해줘야함
  const message = ref('hello world');
  // 리액트 상에서는 wrapping 라고 함
  console.log(message.value);

  // reactive로 만들면 proxy 객체가 된다
  // reactive에는 원시 데이터를 넣으면 안된다 ex. 'hello world'
  const messageObj = reactive({
    message:'hello world'
  })




</script>

<template>
  <!-- 리액트 상에서는 unwrapping 라고 함 -->
  <!-- 머스태시를 사용해 값 전달 -->
  <h1>{{ message }}</h1>

  <!-- reactive로 만든건 변수명 그대로 쓰면 값 말고 객체 그대로 나온다 -->
  <!-- <h2>{{ messageObj }}</h2> -->
  <h2>{{ messageObj.message }}</h2>






</template>

<style scoped>

</style>