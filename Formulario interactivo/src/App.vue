<script setup>
import { ref } from "vue";

import Title from "./components/Title.vue";


const students = ref([

{ fname: "LeBron", lname: "James", age: 41 },

{ fname: "Stephen", lname: "Curry", age: 38 },

{ fname: "Luka", lname: "Dončić", age: 27 },

]);

const fname = ref("");

const lname = ref("");

const age = ref("");

const show = ref(false);

const buttonTitle = ref("Mostrar");

function mostrarDatos() {

show.value = !show.value;

if (show.value) {

buttonTitle.value = "Ocultar";

} else {

buttonTitle.value = "Mostrar";

}

}

function IngresarDato() {

students.value.push({

fname: fname.value,

lname: lname.value,

age: age.value,

});

fname.value = "";

lname.value = "";

age.value = "";

}

</script>

<template>


<Title />

<form @submit.prevent="IngresarDato">

<input type="text" placeholder="Nombre del jugador" v-model="fname" />

<input type="text" placeholder="Apellido del jugador" v-model="lname" />

<input type="number" placeholder="Edad" v-model="age" />

<button type="submit">Ingresar jugador</button>

</form>

<hr />

<button @click="mostrarDatos">{{ buttonTitle }}</button>

<table v-if="show">

<thead>

<tr>

<th>Jugador</th>

<th>Apellido</th>

<th>Edad</th>

</tr>

</thead>

<tbody>

<tr v-for="student in students">

<td>{{ student.fname }}</td>

<td>{{ student.lname }}</td>
<td>{{ student.age }}</td>

</tr>

</tbody>

</table>

</template>

<style scoped>

</style>