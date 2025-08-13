<template>
  <div class="person">
    <h2>{{ person.name }}今年{{ person.age }}</h2>
    <button @click="changeName">修改姓名</button>
  </div>
</template>
<script setup lang="ts" name="Test-Person234">
import {reactive, toRefs} from 'vue'
const person = reactive({
  name: '张三',
  age: 18
})

const {name, age} = toRefs(person)

function changeName(){
  name.value += '~'
  age.value += 1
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
