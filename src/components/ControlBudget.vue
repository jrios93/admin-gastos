<script lang="ts" setup>
import CircleProgress from "vue3-circle-progress"
import "vue3-circle-progress/dist/circle-progress.css"
import {formatQuantity} from '../helpers'
import { computed } from "vue"

const props = defineProps({
    budget:{
        type:Number,
        required:true
    },
    availableBudget:{
        type:Number,
        required:true
    },
    spent:{
        type:Number,
        required:true
    }
})
const emit=defineEmits(['reset-app'])

const percentage = computed(()=>{
    return parseInt(((props.budget-props.availableBudget)/props.budget) * 100)
})
</script>

<template>
    <div class="two-columns">
        <div class="container-graphics">
            <p class="percentage">{{ percentage }}%</p>
            <CircleProgress :percent="percentage" :size="250" :border-width="20" :border-bg-width="20" fill-color="#3b82f6" empty-color="#e1e1e1"/>
        </div>
        <div class="container-budget">
            <button class="reset-app" @click="$emit('reset-app')">Resetear App</button>
            <p><span>Presupuesto:</span>{{formatQuantity(budget)}}</p>
            <p><span>Disponible:</span>{{formatQuantity(availableBudget)}}</p>
            <p><span>Gastado:</span>{{formatQuantity(spent)}}</p>
        </div>
    </div>
</template>

<style scoped>
.container-graphics{
    position: relative;
}
.percentage{
    position: absolute;
    margin: auto;
    top: calc(50% - 1.5rem);
    left: 0;
    right: 0;
    text-align: center;
    z-index: 100;
    font-size: 3rem;
    font-weight: 900;
    color:var(--dark-gray);
}
.two-columns{
    display: flex;
    flex-direction: column;
}
.two-columns > :first-child{
    margin-bottom: 3rem;
}
@media (min-width:768px) {
    .two-columns{
        flex-direction: row;
        gap: 4rem;
        align-items: center;
        
    }
    .two-columns > :first-child{
    margin-bottom: 0;
}
    
}

.reset-app{
    background-color: #DB2777;
    font-size: 1.6em;
    border: none;
    padding: 1rem;
    width: 100%;
    color: var(--white);
    font-weight: 900;
    text-transform: uppercase;
    border-radius: 1rem;
    transition-property: background-color;
    transition-duration: 300ms;
}

.reset-app:hover{
    cursor: pointer;
    background-color: #ce206e;
}

.container-budget{
    width: 100%;
}
.container-budget p {
    font-size: 2.4rem;
    text-align: center;
    color: var(--dark-gray);
}
@media (min-width:768px){
    .container-budget p {
        text-align: left;
    }

}
.container-budget span {
    font-weight: 900;
    color: var(--blue);
}

</style>