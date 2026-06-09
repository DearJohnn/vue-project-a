<script setup>
import { computed, onMounted, ref , watch, watchEffect} from 'vue';

  let products = ref([
    { id: 1001, name: 'Apple', price: 0.99 },
    { id: 1002, name: 'Banana', price: 0.59 },
    { id: 1003, name: 'Cherry', price: 2.99 },
    { id: 1004, name: 'Date', price: 1.99 },
    { id: 1005, name: 'Elderberry', price: 3.49 }
  ]);

  onMounted(() => {
    products.value.forEach(item =>{
      item.count = 1;
      item.checked = false;
    })
  })

  const calculate = (index,change) => {
    if(products.value[index].count > 1 || change > 0){
      products.value[index].count += change;
    }
  }

  const deleteItem = (index) =>{
    products.value.splice(index,1);
  }

 
  let isAllChecked = ref(false);
  watch(()=>products.value.map(item => item.checked),() =>{
    if(selNum.value === products.value.length){
      isAllChecked.value = true;
    }else{
      isAllChecked.value = false;
    }
  })

  const total = computed(() => {
    return products.value.reduce((sum, item) => {
      return sum + (item.checked ? item.price * item.count : 0);
    }, 0);
  });

  const selNum = computed(()=>products.value.filter(item => item.checked).length);

  const selectAll = ()=>{
    products.value.forEach(item => {
      item.checked = isAllChecked.value;
    });
  }
</script>

<template>
  <ul>
    <li v-for="(item,index) in products" :key="item.id">
      <input type="checkbox" v-model="item.checked"/>
      <span>{{ item.name }}</span>
      <span>{{ item.price }}</span>
      <button @click="calculate(index, 1)">+</button>
      <a>{{ item.count }}</a>
      <button @click="calculate(index, -1)">-</button>
      <button @click="deleteItem(index)">delete</button>
    </li>
  </ul>

  <div>
    <input type="checkbox" v-model="isAllChecked" @change="selectAll"/>
    <span>Selected: {{ selNum }}</span>
    <span>Total: ${{ total.toFixed(2) }}</span>
    <button :disabled="!selNum">Checkout</button>
  </div>
</template>

<style scoped>
  span,button{
    margin: 0 10px;
    width: 100px;
    display: inline-block;
  }
</style>
