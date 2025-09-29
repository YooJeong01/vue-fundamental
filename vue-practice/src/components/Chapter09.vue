<script setup lang="ts">
import { ref, watch } from 'vue';
import LoadingSpinner from './LoadingSpinner.vue';


const todoId = ref(1);
const todoData = ref(null);
const isLoading = ref(false);

// 무조건 한 번만 실행된다
// 리액트처럼 값이 바뀔때마다 함수가 실행되도록 하고싶다면? watch를 사용한다
async function fetchData(){

  isLoading.value = true;
  try{
    const res = await fetch(`https://jsonplaceholder.typicode.com/todos/${todoId.value}`)
    todoData.value = await res.json();
  }
  catch{

  }
  finally{
    isLoading.value = false;
  }
}
fetchData();

// watchEffect는 의존성이 없는거다
// watch(의존성, 실행시킬것)
watch(todoId, fetchData);

// 이렇게 함수 하나로 여러개 조작 가능
// const {pause, stop, resume} = watch(todoId,fetchData,{
//   // once:true
// })


</script>

<template>
  <div class="container">
    <p>할 일 ID : {{ todoId }}</p>
    <button type="button" @click="todoId++">다음 할 일 가져오기</button>
    <hr />
    <LoadingSpinner v-if="isLoading"/>  
    <pre v-else>
      <code>{{ todoData }}</code>
    </pre>
  </div>
</template>

<style scoped>

.container{
  width: 500px;
  height: 500px;
}

pre{
  background-color: #f9f9f9;
  border-radius: 0.3rem;
}

</style>