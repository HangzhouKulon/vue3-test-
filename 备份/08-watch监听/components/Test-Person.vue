<template>
  <div class="person">
    <!-- 总和：{{ sum }}
    <button @click="changeSum">sum增加</button> -->
    <h2>{{ person.name }}</h2>
    <h2>{{ person.age }}</h2>
    <!-- <button @click="changeName">修改名字</button>
    <button @click="changeAge">修改年龄</button>
    <button @click="changePerson">修改整个人</button> -->
  </div>
</template>
<script setup lang="ts" name="Test-Person234">
import {
  reactive,
  watch
} from 'vue'
const person = reactive({
  name:'张三',
  age: 18,
  a:{
    b:{
      c:1
    }
  }
})
// const sum = ref(0)
// function changeName(){
//   person.value.name+='~'
// }
// function changeAge(){
//   person.value.age+=1
// }
// function changePerson(){
//   person.value = {
//     name: '李四',
//     age: 90
//   }
// }
// 监视【ref】定义的【基本类型】的数据
// const stopWatch = watch(sum, (newVal, oldVal)=>{
//   if(newVal>=10){
//     stopWatch()
//   }
// })

// 监视【ref】定义的【对象类型】的数据，监视的是对象的地址值，若想监视对象内部属性的变化，需要手动开启深度监视
// watch的第一个参数是：被监视的数据
// watch的第二个参数是：监视的回调
// watch的第三个参数是：配置对象（deep、immediate等等）
// watch(person, (newVal, oldVal)=>{
//   console.log(newVal, oldVal, 111121111)
// }, {deep: true, immediate: true})

// 情况三 监视【reactive】定义的【对象类型】数据，且默认是开启深度监视的   reactive deep：false 可以关闭深度监听
// 情况四 监视响应式对象中的某个属性，且该属性是基本类型，要写成函数式
// watch(()=>person.name, (newVal, oldVal)=>{
//   console.log(newVal, oldVal, 111121111)
// }, {deep: true, immediate: true})
// 情况四 若该属性值是对象类型，可直接编，也可写成函数，建议写成函数
// 情况四 监视的要是对象里的属性，那么最好写函数式，注意点：若是对象监视的是地址值，需要关注对象内部，需要手动开启深度监视
// watch(()=>person.a, (newVal, oldVal)=>{
//   console.log(newVal, oldVal, 'Person数据')
// })

// 情况五 监视上述多个数据   数据都是基本类型，写成函数式；哪个数据是对象类型，可以不写成函数式
watch([()=>person.name, ()=>person.a.b], (newVal, oldVal)=>{
  console.log('Person1111', newVal, oldVal)
}, {deep: true})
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
