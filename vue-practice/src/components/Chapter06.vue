
<!-- 
 vue의 리스트 렌더링은 v-for 디렉티브를 사용하여 만들 수 있습니다
 vue는 내부적으로 proxy를 사용하기 때문에 immutable 데이터를 강제하지 않습니다

-->

<!-- 속성에 lang='ts' 안 넣었더니 ts 인식 못한다는 에러남 -->
<script setup lang="ts">
import { ref } from 'vue';

let id = 0;

interface Todo {
  // 이거 타입 대문자(Number String)로 시작하게 쓰니까 key에서 타입에러남
  // key 타입은 string number symbol 이렇게 받기 떄문에..
  id:number;
  text:string;
}


const todos = ref<Todo[]>([
  {id:id++, text:'HTML 배우기'},
  {id:id++, text:'CSS 배우기'},
  {id:id++, text:'JavaScript 배우기'},
  {id:id++, text:'Vue 배우기'},
])


const newTodo = ref('');

const removeTodo = (id:Number) => {
  todos.value = todos.value.filter(todo=>todo.id !== id)
}

const addTodo = () => {
  todos.value.push({
    id: id++,
    text: newTodo.value.trim()
  })
  newTodo.value=''
}




</script>

<template>
  <!-- 이벤트함수 뒤에 옵션을 설정해줄수있음 -->
  <!-- 아래는 preventDeault -->
  <form @submit.prevent="addTodo">
    <input type="text" v-model="newTodo"/>
    <button type="submit">할 일 추가</button>
  </form>


  <div v-if="todos.length > 0"> 총 할 일 : {{ todos.length }}</div>
  <div v-else>할 일 끝!</div>
  <ul>
    <!-- for of문을 template에서 바로 사용할 수 있다 -->
    <li v-for="todo in todos" :key="todo.id">
      {{ todo.text }}
      <button type="button" @click="()=>removeTodo(todo.id)">✖</button>
    </li>
  </ul>

</template>





<style scoped>

  ul{
    li{
      margin-bottom: 1rem;
    }
  }

  button{
    margin-left: 2rem;
  }



</style>