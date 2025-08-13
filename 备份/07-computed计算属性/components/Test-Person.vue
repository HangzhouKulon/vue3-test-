<template>
  <div class="person">
    <h2>名：<input type="text" v-model="firstName"></h2>
    <h2>姓：<input type="text" v-model="lastName"></h2>
    <h2>全名：{{ fullName }}</h2>
    <button @click="changeFullName">更改全名</button>
  </div>
</template>
<script setup lang="ts" name="Test-Person234">
import { computed, ref } from 'vue';

const firstName = ref('san')
const lastName = ref('zhang')
// let fullName = computed(()=>{
//     return lastName.value.slice(0, 1).toUpperCase() + lastName.value.slice(1)+"-"+firstName.value
// })     这样定义的fullName是只读的，不可写

const fullName = computed({
  get(){
    return lastName.value.slice(0, 1).toUpperCase() + lastName.value.slice(1)+"-"+firstName.value
  },
  set(val){
    const [str1, str2]=val.split('-')
    firstName.value=str2
    lastName.value=str1
  }
})

function changeFullName(){
  fullName.value='li-si'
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
