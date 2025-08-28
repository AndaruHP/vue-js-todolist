<script setup lang="ts">
  import { useTodolist } from "@/UseTodolist";
  import {ref} from "vue";
  import {useRouter} from "vue-router";

  const name = ref("");
  const todoList = useTodolist();
  const router = useRouter();

  function addTodo() {
    todoList.add(name.value)
    router.push("/todolist")
  }
</script>

<template>
  <div>
    <h1>Add Todo</h1>
    <input v-model="name" placeholder="Enter todo name">
    <button @click="addTodo">Add</button>
  </div>
</template>

<style scoped>

</style>