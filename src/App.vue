<script setup>
import {ref,reactive,watch, registerRuntimeCompiler, computed, onMounted} from 'vue'
import Budget from './components/Budget.vue';
import Expenses from './components/Expenses.vue';
import ControlBudget from './components/ControlBudget.vue';
import Modal from './components/Modal.vue'
import { generateId } from './helpers';
import iconNewSpen from './assets/img/nuevo-gasto.svg'
import Filter from './components/filter.vue';

const modal = reactive({
  show:false,
  animate:false
})

const budget = ref(0)
const availableBudget = ref(0)
const spent = ref(0)
const filter = ref('')


const expense = reactive({
  name:'',
  quantity:'',
  category:'',
  id:null,
  date:Date.now()
})

const expenses = ref([])

watch(expense,() =>{
  const totalExpense = expenses.value.reduce((total,expense)=> Number(expense.quantity) + total,0)
  spent.value = totalExpense
  availableBudget.value = budget.value - totalExpense
  localStorage.setItem('expenses',JSON.stringify(expenses.value))
},{
  deep:true
})

watch(modal,()=>{
  if(!modal.show){
    resetStateExpense()
  }
  },{deep:true})

watch(budget,()=>{
  localStorage.setItem('budget',budget.value)
})

onMounted(()=>{
  const budgetStorage = localStorage.getItem('budget')
  if (budgetStorage){
    budget.value = Number(budgetStorage)
    availableBudget.value=Number(budgetStorage)
  }
  const expenseStorage = localStorage.getItem('expenses')
  if(expenseStorage){
    expenses.value=JSON.parse(expenseStorage)
  }
})


const defineBudget = (quantity) =>{
  budget.value = quantity
  availableBudget.value = quantity

}

const showModal = ()=>{
  modal.show = true
  setTimeout(()=>{
    modal.animate = true
  },300)
}

const hideModal = ()=>{
  modal.animate = false
  setTimeout(()=>{

    modal.show = false
  },300)
}

const saveExpense = ()=>{
  if(expense.id){
    const {id} = expense
    const i = expenses.value.findIndex((exp)=> exp.id == id)
    expenses.value[i] = {...expense}
  }else{
    expenses.value.push({
      ...expense,
      id:generateId()
    })

  }
  hideModal()
  resetStateExpense()

}
const resetStateExpense = ()=>{

  Object.assign(expense,{
     name:'',
  quantity:'',
  category:'',
  id:null,
  date:Date.now()
  })
}



const seletectedExpense = (id)=>{
  const expenseUpdate = expenses.value.filter((exp)=> exp.id === id)[0]
  Object.assign(expense,expenseUpdate)
  showModal('edit',expenseUpdate)

}

const deleteExpense = (id)=>{
  expenses.value = expenses.value.filter((exp)=>exp.id !== id)
  hideModal()
  
}

const expenseFilter = computed(()=>{
  if (filter.value){
    return expenses.value.filter((exp)=> exp.category === filter.value)

  }
  return expenses.value
})

const resetApp = ()=>{
  expenses.value=[]
  budget.value=0
  availableBudget.value=0
}
</script>

<template>
    <div
    :class="{set:modal.show}"
    >
      <header>
        <h1>Planificador de Gastos</h1>
        <div class="container-header container shadow">
        <Budget v-if="budget===0" @define-budget="defineBudget"/>
        <ControlBudget v-else :budget="budget" @reset-app="resetApp" :availableBudget="availableBudget" :spent="spent"/>
        </div>
      </header>
      <main v-if="budget > 0">
        <Filter v-model:filter="filter"/>
        <div class="list-expenses container">
          <h2>{{expenseFilter.length >0?'Gastos':'No hay gastos'}}</h2>
          <Expenses v-for="exp in expenseFilter" :key="exp.id" :exp="exp" @selected-expense='seletectedExpense' />
        
        </div>
        <div class="create-spent">
          <img :src="iconNewSpen" alt="icono nuevo gasto" @click="showModal"/>

        </div>
        <Modal v-if="modal.show" @hide-modal="hideModal" :modal="modal"
        @delete-expense = 'deleteExpense'
        @save-expense="saveExpense"
        :availableBudget="availableBudget"
        v-model:name="expense.name"
        :id="expense.id"
          v-model:quantity="expense.quantity"
          v-model:category="expense.category"
        />
      </main>
    </div>
</template>

<style>
:root{
  --blue:#3b82fc;
  --white:#ffff;
  --light-gray: #f5f5f5f5;
  --gray:#94a3b8;
  --dark-gray:#64748b;
}
html{
  font-size: 62.5%;
  box-sizing: border-box;
}
*,*:before,*:after{
  box-sizing: inherit;
}

body{
  font-size: 1,6rem;
  font-family: "Lato",sans-serif;
  background: var(--light-gray);
}
h1{
  font-size: 4rem;
}
h2{
  font-size: 3rem;
}

.set{
  overflow: hidden;
  height: 100vh;

}
header{
  background: var(--blue);
}
header h1{
  padding: 3rem 0;
  margin: 0;
  color:var(--white);
  text-align: center;

}

.container{
  width: 90%;
  max-width: 80rem;
  margin: 0 auto;
}
.container-header{
  margin-top: -5rem;
  transform: translateY(5rem);
  padding: 5rem;
}
.shadow{
  box-shadow: 0px 10px 15px -3px rgba(0,0,0,0.1);
  background-color: var(--white);
  border-radius: 1.2rem;
  padding: 5rem;
}

.create-spent{
  position: fixed;
  bottom: 5rem;
  right: 5rem;
}
.create-spent img{
  width: 5rem;
  cursor: pointer;
}

.list-expenses{
  margin-top: 10rem;
}
.list-expenses h2{
  font-weight: 900;
  color: var(--dark-gray);
}
</style>