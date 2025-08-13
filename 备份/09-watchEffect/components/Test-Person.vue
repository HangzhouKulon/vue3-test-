<template>
  <div class="person">
    <h2>{{ temp }}</h2>
    <h2>{{ height }}</h2>
    <button @click="changeTemp">更改温度</button>
    <button @click="changeHeight">更改高度</button>
  </div>
</template>
<script setup lang="ts" name="Test-Person234">
import {ref, watchEffect} from 'vue'
const temp = ref(0)
const height = ref(0)
function changeTemp(){
  temp.value+=10
}
function changeHeight(){
  height.value+=10
}
watchEffect(()=>{
  if(temp.value>=60 || height.value>=70){
    console.log('发起请求')
  }
})
</script>
<style scoped>
.person {
  background-color: skyblue;
  box-shadow: 0 0 10px;
  border-radius: 10px;
  padding: 20px;
}
button {
  margin: 0 5px;
}
</style>
