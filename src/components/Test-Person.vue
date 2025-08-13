<template>
  <div class="person">
  </div>
</template>
<script setup lang="ts" name="Test-Person234">
import {ref, reactive} from 'vue'
import {type PersonInter, type Persons} from '@/types'
const person:PersonInter = {id: 'shdshdh01', name: '张三', age: 60}
// 定义一个变量personList，是一个数组，数组里面每一项都符合这个规范
// const personList:Array<PersonInter> = [
//   {id: 'shdshdh01', name: '张三', age: 60},
//   {id: 'shdshdh01', name: '张三', age: 60},
//   {id: 'shdshdh01', name: '张三', age: 60}
// ]
const personList = reactive<Persons>([
  {id: 'shdshdh01', name: '张三', age: 60},
  {id: 'shdshdh01', name: '张三', age: 60},
  {id: 'shdshdh01', name: '张三', age: 60}
])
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
