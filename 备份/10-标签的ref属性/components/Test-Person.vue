<template>
  <div class="person">
    <h1>中国</h1>
    <h2 ref="title2">北京</h2>
    <button @click="showLog">点我输出元素</button>
  </div>
</template>
<script setup lang="ts" name="Test-Person234">
import {ref} from 'vue'
const title2 = ref()
function showLog(){
  console.log(title2.value)
}
// ref可用在html标签上（拿到DOM元素），也可用在组件标签上（组件实例对象）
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
