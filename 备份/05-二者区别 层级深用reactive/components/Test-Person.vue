<template>
  <div class="person">
    <h2>一辆{{ car.brand }}车，价值{{ car.price }}</h2>
    <h2>一辆{{ car1.brand }}车，价值{{ car1.price }}</h2>
    <button @click="changeCar">修改汽车</button>
    <button @click="changeCar1">修改汽车1</button>
  </div>
</template>
<script setup lang="ts" name="Test-Person234">
import {reactive, ref} from 'vue'
const car = reactive({brand: '奔驰', price: 100})
const car1 = ref({brand: '奔驰', price: 100})
function changeCar(){
  // car = {brand: '奥托', price:1999}   这样写页面不变
  // car = reactive({brand: '奥托', price:1999})   这样写页面不变
  Object.assign(car, {brand: '奥拓', price:1999})
}
function changeCar1(){
  // car1 = ref({brand: '奥拓', price:1999})     这样写页面不变
  car1.value = {brand: '奥拓', price:1999}
  // car.value是响应式的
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
