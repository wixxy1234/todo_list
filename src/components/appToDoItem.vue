<template>
    <li class="todo-item" :class="{ 'todo-item--done': todo.completed }" @click="toggleToDo">
        <div class="todo-item__status">
            <i class="bi bi-check2"></i>
        </div>
        <span class="todo-item__text">{{ todo.text }}</span>
        <button class="todo-item__remove-button" @click.stop="deleteToDo">
            <i class="bi bi-trash3"></i>
        </button>
    </li>
</template>

<script lang="ts">
import type { toDo } from '@/types/toDo';
import { defineComponent, type PropType } from 'vue';


export default defineComponent({
    props: {
        todo: {
            type: Object as PropType<toDo>,
            required: true,
        }
    },
    methods: {
        toggleToDo(){
            this.$emit('toggleToDo', this.todo.id)
        },
        deleteToDo(){
            this.$emit('deleteToDo', this.todo.id)
        }
    },
    emits: {
        toggleToDo: (id: number) => true,
        deleteToDo: (id: number) => true,
    }
})

</script>