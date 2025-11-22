<script setup>
  // 1.导入 use 打头的方法
  import { useCounterStore } from '@/stores/counter'
  import { onMounted } from 'vue'
  import { storeToRefs } from 'pinia'

  // 2.执行方法得到store实例对象
  const counterStore = useCounterStore()
  // console.log(counterStore)

  //直接解构赋值（响应式丢失）
  // const { count, doubleCount } = counterStore

  // console.log(count, doubleCount)

  //使用storeToRefs解构赋值（响应式不丢失） 这个方法只负责数据 方法还是要去原来的解构赋值
  const { count, doubleCount } = storeToRefs(counterStore)

  console.log(count, doubleCount)

  //方法直接从原来的counterStore中解构赋值
  const { increment } = counterStore

  //触发action
  onMounted(() => {
    counterStore.getList()
  })

</script>

<template>
  <button @click="counterStore.increment">{{ count }}</button>
  {{ doubleCount }}

  <ul>
    <li v-for="item in counterStore.list" :key="item">
      {{ item.name }}
    </li>
  </ul>
</template>

<style scoped>

</style>
