<template>
    <ul class="todo-list">
        <AppToDoItem v-for="todo in todos" :key="todo.id" :todo="todo" @toggle-to-do="toggleToDo"
            @delete-to-do="deleteToDo"></AppToDoItem>
    </ul>
</template>

<script lang="ts">
import { defineComponent, type PropType } from 'vue';
import AppToDoItem from './appToDoItem.vue';
import type { toDo } from '@/types/toDo';

export default defineComponent({
    components: { AppToDoItem },
    props: {
        todos: {
            type: Array as PropType<toDo[]>
        }
    },
    methods: {
        toggleToDo(id: number) {
            this.$emit('toggleToDo', id)
        },
        deleteToDo(id: number) {
            this.$emit('deleteToDo', id)
        },
    },
    emits: {
        toggleToDo: (id: number) => true,
        deleteToDo: (id: number) => true,
    }
})
</script>