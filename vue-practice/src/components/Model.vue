

<!-- 

v-bind와 v-on을 합칠 수 있는 v-model을 사용해서 반응형 데이터 렌더링 

모든 항목을 ref로 관리할 경우, 폼이 커지면 중복이 많아지고 관리가 불편해짐.
이를 해결하기 위해 반응형(성)데이터를 객체로 만들어 관리합니다 (reactive)

vue는 반응성 데이터인 객체를 구조분해할경우 반응성을 상실합니다.
그때 toRefs, toRef가 해당 문제를 해결해줄 수 있습니다.


-->


<script setup lang="ts">
import { reactive, ref, toRefs } from 'vue';


  const style = {
    display: 'flex',
    gap: '2rem'
  }
  
  // const name = ref('');
  // const isChecked = ref(false);
  // const gender = ref('');
  // const lang = ref('');

  // const info = ref({
  const info = reactive({
    name : '',
    isChecked : false,
    gender : '',
    lang : ''
  })

  // ref는 value로 해줘야한다
  // console.log(info.value.name);
  // wrap 돼 있어서 inner 쓰고 객체 꺼내야하는줄 알았는데 오류난다
  // console.log(info.inner);
  // console.log(info.name)

  // 구조분해 하게 되면 반응성이 사라짐
  const {name, isChecked, gender, lang} = toRefs(info);


</script>

<template>
  <div>
    <!-- label 안에 input이 들어가면 for를 생략할 수 있음 -->
    <!-- 인라인으로 스타일 지정하기 -->
    <label style="display: flex;">
      <p>이름 : {{ name }}</p>
      <input type="text" placeholder="이름 입력" v-model="name"/>
    </label>

    <hr />
    <!-- 객체로 스타일링 지정하기 -->
    <label :style="style">
      <p>동의 여부 : {{ isChecked }}</p>
      <input type="checkbox" v-model="isChecked"/>
    </label>

    <hr />

    <label>
      <span>남자</span>
      <input type="radio" name="gender" value="남자" v-model="gender"/>
    </label>
    <label>
      <span>여자</span>
      <input type="radio" name="gender" value="여자" v-model="gender"/>
    </label>
    <p>성별 : {{ gender }}</p>

    <hr />

    <select v-model="info.lang">
      <option disabled value="" >언어 선택</option>
      <option>JavaScript</option>
      <option>TypeScript</option>
      <option>React</option>
      <option>Vue</option>
    </select>
    <p>선택한 언어 : {{ lang }}</p>

  </div>
</template>

<style scoped>

  label{
    display: flex;
    gap: 2rem;
  }

</style>