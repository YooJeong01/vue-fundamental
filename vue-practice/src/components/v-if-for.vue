<script setup lang="ts">
  import { ref } from 'vue';

  interface WeatherOptions {
    value:string;
    emoji:string;
    label:string;
    icon:string;
    message:string;
  }

  const weather = ref('');
  const weatherOptions:WeatherOptions[] = [
    {
      value:'sunny',
      emoji:'☀',
      label:'맑음',
      icon:'https://cdn-icons-png.flaticon.com/512/869/869869.png',
      message: '맑은 날입니다. 산책 어떠세요?'
    },
    {
      value:'cloudy',
      emoji:'☁',
      label:'흐림',
      icon:'https://cdn-icons-png.flaticon.com/512/1163/1163624.png',
      message: '구름이 맑네요,, 비가 올까요?'
    },
    {
      value:'rainy',
      emoji:'☔',
      label:'비',
      icon:'https://cdn-icons-png.flaticon.com/512/1163/1163620.png',
      message: '맑은 날입니다. 산책 어떠세요?'
    },
  ]

</script>

<template>
  <div>
    <h2>오늘 날씨는 어떤가요?</h2>

    <select v-model="weather">
      <option value="">선택하세요</option>
      <option 
          v-for="weather in weatherOptions" 
        :key="weather.value"
        :value="weather.value"
      >
        {{ weather.emoji + weather.label }}
      </option>
    </select>

    <div style="margin-top: 20px;">
      <!-- React의 fragment 처럼 Vue는 teamplate을 넣으면 된다 -->
      <template v-for="{icon, label, value, message} in weatherOptions" :key="value">
        <div v-if="weather===value">
          <img :src="icon" :alt="label" />
          <p>{{ message }}</p>
        </div>
      </template>
      <p v-if="weather===''">날씨를 선택해주세요</p>
    </div>
    
  </div>
</template>

<style scoped>
  img{
    width: 100px;
  }
  li::marker{
    content: '';
  }
</style>