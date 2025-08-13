<template>
  <div class="person">
    <h2>一辆{{ car.brand }}车，价值{{ car.price }}</h2>
    <button @click="changePrice">修改汽车的价格</button>
    <br/>
    <ul>
      <li v-for="game in games" :key="game.id">
        {{ game.name }}
      </li>
    </ul>
    <button @click="changeGame">更改游戏</button>
    <br>
    <h2>{{ objs.a.b.c }}</h2>
    <button @click="changeDeep">更改c</button>
  </div>
</template>
<script setup lang="ts" name="Test-Person234">
import {reactive} from 'vue'
const car = reactive({brand: '奔驰', price: 100})
const games = reactive([
  {id: "shdshj1", name: '王者荣耀'},
  {id: "shdshj2", name: '原神'},
  {id: "shdshj3", name: '你好'}
])
const objs = reactive({
  a:{
    b:{
      c: 4
    }
  }
})
function changePrice(){
  car.price += 10
}

function changeGame(){
  games[0].name = '周一坏'
}
function changeDeep(){
  objs.a.b.c = 25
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
