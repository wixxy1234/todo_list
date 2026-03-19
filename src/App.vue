<template>
  <appHeader></appHeader>

  <appFilters :active-filter="activeFilter" @change-filter="changeFilter"></appFilters>

  <main class="app-main">

    <appToDoList :todos="filteredTodos" @toggle-to-do="toggleToDo" @delete-to-do="deleteToDo"></appToDoList>

    <appAddToDo @add-to-do="addTodo"></appAddToDo>

  </main>

  <appFooter :stats="stats"></appFooter>

</template>

<style scoped></style>

<script lang="ts">
import { defineComponent } from 'vue';
import appHeader from './components/appHeader.vue';
import appFilters from './components/appFilters.vue';
import appToDoList from './components/appToDoList.vue';
import appAddToDo from './components/appAddToDo.vue';
import appFooter, { type Stats } from './components/appFooter.vue';
import type { toDo } from './types/toDo';
import type { Filter } from './types/filter';

interface State {
  todos: toDo[],
  activeFilter: Filter
}

export default defineComponent({
  components: { appHeader, appFilters, appToDoList, appAddToDo, appFooter },
  data(): State {
    return {
      todos: [
        { id: 0, text: 'Learn the basics of Vue', completed: true },
        { id: 1, text: 'Learn the basics of Typescript', completed: false },
        { id: 2, text: 'Subscribe to the channel', completed: false },
      ],
      activeFilter: 'All',
    }
  },
  methods: {
    addTodo(todo: toDo) {
      this.todos.push(todo)
    },
    toggleToDo(id: number) {
      const targetToDo = this.todos.find(todo => todo.id === id);
      if (targetToDo) {
        targetToDo.completed = !targetToDo.completed
      }
    },
    deleteToDo(id: number) {
      this.todos = this.todos.filter(todo => todo.id !== id)
    },
    changeFilter(filter: Filter) {
      this.activeFilter = filter
    },
  },
  computed: {
    filteredTodos(): toDo[] {
      switch (this.activeFilter) {
        case 'Active':
          return this.activeTodos
        case 'Done':
          return this.doneTodos

        case 'All':
        default:
          return this.todos
      }
    },
    stats(): Stats {
      return {
        active: this.activeTodos.length,
        done: this.doneTodos.length
      }
    },
    activeTodos(): toDo[] {
      return this.todos.filter(todo => !todo.completed)
    },
    doneTodos(): toDo[] {
      return this.todos.filter(todo => todo.completed)
    },
  }
})
</script>
