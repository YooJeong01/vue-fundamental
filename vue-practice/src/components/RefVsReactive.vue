<script setup>
  import { reactive, ref, watchEffect, watch } from 'vue';


  const objRef = ref({name:'seon'});

  const objReactive = reactive({
    inner: {name:'seon'}
  })


  // ref의 변화 감지해서 effect를 호출시킴
  // 리액트에서 useEffect랑 비슷한거
  watchEffect(()=>{
    // console.log(objRef.value);

  })

  // ref의 변화 감지
  watchEffect(()=>{
    // console.log(objReactive.inner);

  })

  // useEffect의 종속성 배열 같은거
  // 특정 대상이 바꼈을때만 실행
  watch(objRef, (newVal) => {
    console.log(newVal)
    console.log(objRef.value);
    console.log(objReactive.inner);
  })


  const updateObject = () => {
    const newObj = {name : 'tiger'};
    objRef.value = {...newObj};
    // objReactive.inner = {...newObj};
  }

</script>

<template>
  <div>
    <h2>반응성 테스트</h2>
    <div>
      <p>ref: {{ objRef }}</p>
      <p>reactive: {{ objReactive.inner }}</p>
    </div>


    <button type="button" @click="updateObject">새 객체로 재할당!</button>
  </div>
</template>

<style lang="scss" scoped>

</style>