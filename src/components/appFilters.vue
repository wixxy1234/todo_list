<template>
    <aside class="app-filters">
        <section class="toggle-group">
            <button class="button" :class="{'button--primary': activeFilter === filter}" v-for="filter in filters" :key="filter" @click="changeFilter(filter)">{{ filter }}</button>
        </section>
    </aside>
</template>

<script lang="ts">
import type { Filter } from '@/types/filter';
import { defineComponent, type PropType } from 'vue';

interface State {
    filters: Filter[] 
}

export default defineComponent({
    props: {
        activeFilter: {
            type: String as PropType<Filter>,
            required: true,
        }
    },
    data(): State{
        return {
            filters: ['All', 'Active', 'Done']
        }
    },
    methods: {
        changeFilter(filter: Filter){
            this.$emit('changeFilter', filter)
        },
    },
    emits: {
        changeFilter: (filter: Filter) => filter
    }
})
</script>