
<!-- 
 
v-on 디렉티브를 사용하여 DOM 이벤트를 감지할 수 있습니다
v-on의 축약 문법은 @ 기호를 사용합니다

vue는 setup 함수를 전체 다시 실행하지 않습니다
- 컴포넌트가 최초로 마운트될 때 단 한 번만 실행합니다
- 이후 ref나 reactive가 변경되더라도 
    컴포넌트는 다시 렌더링되지만
    setup은 다시 실행되지 않습니다


-->

<script setup lang="ts">
import { onBeforeMount, onMounted, ref, onBeforeUpdate, onUpdated } from 'vue';

const count = ref(0);


// useLayout 실행 단계랑 비슷
onBeforeMount(()=>{
  console.log('beforeMount!');
})

// useEffect 실행 단계랑 비슷
onMounted(()=>{
  console.log('mounted')
})


// 업데이트 전에 호출
onBeforeUpdate(()=>{
  console.log('beforeUpdate')
})


// 돔이 언제 업데이트 됐냐 알려주는 단계
onUpdated(()=>{
  console.log('updated!')
})



const counter = () => {
  count.value++
}
</script>

<template>
  <div>
    <button type="button" @click="counter">숫자세기 : {{ count }}</button>
  </div>
</template>

<style scoped>

</style>