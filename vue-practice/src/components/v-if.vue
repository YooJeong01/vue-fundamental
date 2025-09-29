<script setup lang="ts">
  import { ref } from 'vue';

  const sunnyIcon = 'https://cdn-icons-png.flaticon.com/512/869/869869.png'
  const cloudyIcon = 'https://cdn-icons-png.flaticon.com/512/1163/1163624.png'
  const rainyIcon = 'https://cdn-icons-png.flaticon.com/512/1163/1163620.png'

  const weather = ref('');
</script>

<template>
  <div>
    <h2>오늘 날씨는 어떤가요?</h2>
    <select v-model="weather">
      <option value="">선택하세요</option>
      <option value="sunny">☀맑음</option>
      <option value="cloudy">☁흐림</option>
      <option value="rainy">☔비</option>
    </select>

    <div style="margin-top: 20px;">
      <!-- 속성값으로 문자가 아니라 변수를 전달하고 싶다면 v-bind:src!!! -->
      <img v-if="weather==='sunny'" :src="sunnyIcon" alt="맑음"/>
      <img v-else-if="weather==='cloudy'" :src="cloudyIcon" alt="흐림"/>
      <img v-else-if="weather==='rainy'" :src="rainyIcon" alt="비"/>

      <p v-if="weather==='sunny'">맑은 날입니다. 산책 어떠세요?</p>
      <p v-else-if="weather==='cloudy'">구름이 맑네요,, 비가 올까요?</p>
      <p v-else-if="weather==='rainy'">비가 오고있어요! 우산 챙기셨나요?</p>
      <p v-else>날씨를 선택해주세요.</p>

    </div>
  </div>
</template>

<style scoped>
  img{
    width: 200px;
  }
</style>