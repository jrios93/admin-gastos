<script setup>
import {ref,computed} from 'vue'
import closeModal from '../assets/img/cerrar.svg'
import Alert from './Alert.vue'

const err = ref('')

const emit = defineEmits(['hide-modal','delete-expense','is-edit-mode','save-expense','update:name','update:quantity','update:category'])
const props = defineProps({
    modal:{
        type:Object,
        required:true
    },
    name:{
        type:String,
        required:true
    },
    quantity:{
        type:[String,Number],
        required:true
    },
    category:{
        type:String,
        required:true

    },
    availableBudget:{
        type:Number,
        required:true
    },
    id:{
        type:[String,null],
        required:true
    },
})



const showAlert = (message)=>{
    err.value = message
    setTimeout(()=>{
        err.value = ''

    },3000)

}

const old = props.quantity
const addExpense = ()=>{
    // Validar que no haya campos vacios
    const {quantity,category,name,availableBudget,id} = props
    if([quantity,category,name].includes('')){
        showAlert('Todos los campos son obligatorio')
        return
    }



    //Validar la cantidad
    if(quantity<=0){
        showAlert('Cantidad no válida')
        return
    }



        // Validar que el usuario no gaste mas de lo diponible
    if(id){
        if(quantity >= old + availableBudget){
            showAlert('Has excedido el Presupuesto')
            return

        }
    }else{
        // Validar que el usuario no gaste mas de lo disponible
        if(quantity>= availableBudget){
            showAlert('Has excedido el Presupuesto')
            return
        }
    }
    
    emit('save-expense')

}

const isEditing = computed(()=>{
    return props.id
})

</script>

<template>
    <div class="modal">
        <div class="close-modal">
            <img :src="closeModal"
            @click="$emit('hide-modal')"
            />
        </div>
        <div class="container container-form" :class="[modal.animate ?'animate':'close']">
            <form class="new-expense" @submit.prevent="addExpense">
                <legend>{{isEditing?'Editar Gasto':'Añadir Gasto'}}</legend>
                <Alert v-if="err">{{err}}</Alert>
                <div class="field">
                    <label for="name">Nombre Gasto:</label>
                    <input type="text" id="name" placeholder="Añade el nombre del gasto" :value="name" @input="$emit('update:name',$event.target.value)">
                </div>
                <div class="field">
                    <label for="quantity">Cantidad:</label>
                    <input type="number" id="quantity" placeholder="Añade la cantidad del gasto, ej.300" :value="quantity" @input="$emit('update:quantity',$event.target.value)">
                </div>
                <div class="field">
                    <label for="category">Categoria:</label>
                    <select id="category" :value="category" @input="$emit('update:category',$event.target.value)">
                        <option value="">-- Seleccione --</option>
                        <option value="ahorro">Ahorro</option>
                        <option value="comida">Comida</option>
                        <option value="casa">Casa</option>
                        <option value="gastos">Gastos varios</option>
                        <option value="salud">Salud</option>
                        <option value="suscripciones">Subscripciones</option>
                    </select>
                </div>
                <input type="submit" :value="[isEditing?'Guardar Cambios':'Añadir Gasto']" />
            </form>
            <button v-if="isEditing" type="button" class="btn-delete" @click="$emit('delete-expense',props.id)">
                Eliminar Gasto

            </button>
            
        </div>
    </div>
</template>

<style scoped>
.modal{
    position: absolute;
    background-color: rgb(0 0 0 / 0.9);
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
}
.close-modal{
    position: absolute;
    right: 3rem;
    top: 3rem;
}

.container-form{
    transition-property: all;
    transition-duration: 300ms;
    transition-timing-function: ease-in;
    opacity: 0;
}
.container-form.animate{
    opacity: 1;
}
.container-form.close{
    opacity: 0;
}

.close-modal img{
    width: 3rem;
    cursor: pointer;


}
.new-expense{
    margin: 10rem auto 0 auto;
    display: grid;
    gap: 2rem;

}

.new-expense legend{
    text-align: center;
    color: var(--white);
    font-size: 3rem;
    font-weight: 700;
}
.field{
    display: grid;
    gap: 2rem;
}
.new-expense input, .new-expense select{
    background-color: var(--light-gray);
    border-radius: 1rem;
    padding: 1rem;
    border: none;
    font-size: 2.2rem;
}
.new-expense label{
    color: var(--white);
    font-size: 3rem;
}
.new-expense input[type='submit']{
    background-color: var(--blue);
    color: var(--white);
    font-weight: 700;
    cursor: pointer;
}
.btn-delete{
    border: none;
    padding: 1rem;
    width: 100%;
    background-color: #ef4444;
    font-size: 1.2rem;
    color: var(--white);
    margin-top: 10rem;
    cursor: pointer;
}
</style>