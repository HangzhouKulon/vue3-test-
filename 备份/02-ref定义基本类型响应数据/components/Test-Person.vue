<template>
  <div class="person">
    <h2>年龄：{{ age }}</h2>
    <h2>姓名：{{ name }}</h2>
    <h2>{{a}}</h2>
    <button @click="changeName">修改姓名</button>
    <button @click="changeAge">修改年龄</button>
    <button @click="showTel">查看联系方式</button>
  </div>
</template>
<script setup lang="ts" name="Test-Person234">
import {ref} from 'vue'
  const a = ref(666)
  const name = ref('张三')
  const age = ref(18)
  const tel = '13888888888'
      // 方法
  function showTel(){
    alert(tel)
  }
  function changeName(){
    name.value="小强"
  }
  function  changeAge(){
    age.value+=1
  }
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
