<!-- 
 
v-bind와 v-on을 함께 사용하면 폼 입력 요소에 양방향 데이터 바인딩이 가능합니다
vue는 브라우저의 Event를 그대로 사용합니다

v-model은 input값을 바인딩 상태와 자동으로 동기화됩니다. 이벤트 핸들러 X

v-model은 텍트스뿐만 아니라 체크박스, 라이도, 드롭다운 등 다양한 인터렉션 태그들에게 사용 가능

-->



<script setup lang="ts">
import { ref } from 'vue';



  const text = ref('')
  // const onChange = (e:Event) => {
  //   const target = e.target as HTMLInputElement;
  //   text.value = target.value;
  // }



</script>

<template>
  <!-- 얘는 실시간으로 렌더링 된다 -->
  <!-- <input type="text" @input="onChange"/> -->

  <!-- 얘는 한글 기준으로 한 박자 느리게 바인딩 된다 -->
  <input type="text" v-model="text"/>
  <p>입력 값 : {{ text }}</p>
</template>

<style scoped>

</style>