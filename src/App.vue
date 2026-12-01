<script setup>
import ScoreTable from './components/ScoreTable.vue';
import ThrownDices from './components/ThrownDices.vue';
import {ref} from 'vue';

const dice = ref([])

</script>

<template>
    <ThrownDices v-model="dice"/>
    <ScoreTable v-model="dice"/>
    
</template>     

<style>
</style>
