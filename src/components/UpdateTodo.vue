<script setup lang="ts">
import { ref } from 'vue';
import { useTodolist } from '@/UseTodolist';
import { useRouter } from "vue-router";

  const {id} = defineProps(["id"])
  const todoList = useTodolist();
  const todo = todoList.get(Number(id));
  const router = useRouter();

  const name = ref(todo.name);

  function updateTodo() {
    todoList.update(Number(id), name.value)
    router.push("/todolist")
  }
</script>

<template>
  <div>
    <h1>Update Todo</h1>
    <input v-model="name" placeholder="Enter todo name">
    <button @click="updateTodo">Update</button>
  </div>
</template>

<style scoped>

</style>