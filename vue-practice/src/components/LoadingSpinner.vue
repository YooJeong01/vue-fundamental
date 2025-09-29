<script setup lang="ts">

</script>

<template>
  <div class="loading-component">
    <div class="spinner"></div>
  </div>
</template>

<style scoped>
.loading-component{
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  margin: 10px 0;
}

.spinner{
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 4px solid rgb(245, 245, 245);
  border-top: 4px solid dodgerblue;
  
  /* 앞에 초 : duration, 뒤에 초 : delay */
  /* animation-name duration timing-function count */
  animation: spin 1s linear infinite;
}


/* 애니메이션 선언 */
@keyframes spin{
  /* from{} */
  0%{
    transform: rotate(0deg);
  }
  /* to{} */
  100%{
    transform: rotate(360deg);
    /* transform: rotate(1turn); */
  }
}

button:disabled{
  opacity: 0.5;
  cursor:not-allowed;
}


</style>