<script setup>
    import { ref, reactive, onMounted, watch, computed } from 'vue';

    const estado = ref('');
    const animo = ref([]);
    const infoAnimo = ref('');

    const formulario = reactive(
        { estado : '', animo : [], infoAnimo : '' }
    )

    const registroAnimo = ref([]);

    const guardarDato = () => {
        console.log(formulario.value)
        registroAnimo.value.unshift(formulario);
        localStorage.setItem('registroAnimo', JSON.stringify(registroAnimo.value))
    }

    onMounted(() => {
        const datosAnimoJSON = localStorage.getItem('registroAnimo');
        if (datosAnimoJSON) {
            registroAnimo.value = JSON.parse(datosAnimoJSON);
        }
    });
</script>

<template>
    <section>
        <div class="formulario">
            <div class="dato">
                <label>Hoy me siento...</label>
                <input v-model="formulario.estado" placeholder="Escribe tu estado" />
            </div>
            
            <div class="dato">
                <label>Elegir emoticón</label>
                <select v-model="formulario.animo">
                    <option>😠</option>
                    <option>😭</option>
                    <option>😔</option>
                    <option>😐</option>
                    <option>😊</option>
                    <option>😄</option>
                    <option>🤪</option>
                </select>
            </div>
            
            <div class="dato">
                <label for="">Más información</label>
                <textarea v-model="formulario.infoAnimo" rows="2" placeholder="Escribe qué sientes"></textarea>
            </div>
        </div>
        
        <button @click="guardarDato">¡Guardar!</button>
        
        <article class="registro">
            <div v-if="registroAnimo.length">
                <h1>Tu registro de ánimo</h1>
                <div class="animo" v-for="miAnimo in registroAnimo" :key="miAnimo.id">
                    <h2>{{ miAnimo.animo }} {{ miAnimo.estado }}</h2>
                    <p>{{ miAnimo.infoAnimo }}</p>
                </div>
            </div>
            <div v-else>
                <h2>Aquí estarán disponibles tu registros</h2>
            </div>
        </article>
    </section>
</template>

<style scoped>
    section {
        border: 2px dashed aqua;
        padding: 2%;
        margin: auto;
        width: 80%;
        background-color: purple;
    }

    .formulario {
        display: flex;
        width: 100%;
        flex-wrap: wrap;
    }

    .dato {
        width: 100%;
        display: flex;
        margin: 1% 0;
    }

    .dato label {
        margin: 1%;
        width: 42%;
        font-size: 20px;
        text-align: left;
        color: aqua;
        font-weight: bold;
    } 
    
    .dato input, .dato select, .dato textarea {
        padding: 1%;
        width: 98%;
    }
    
    h1, h2 {
        font-family: "Oswald", sans-serif;
        margin: 1%;
    }

    button {
        width: 100%;
        padding: 1%;
        border-radius: 50px;
        margin: 1% auto 2%;
        background-color: pink;
        color: purple;
        font-weight: normal;
        font-size: 18px;
        text-transform: uppercase;
        font-family: "Permanent Marker", cursive;
    }

    .registro {
        background-color: aqua;
        padding: 2%;
        width: 95%;
        margin: 2% auto;
    }

    .registro h1 {
        font-family: "Permanent Marker", cursive;
        color: purple;
    }

    .registro h2 {
        font-family: "Oswald", sans-serif;
        color: purple;
    }

    .animo {
        border-radius: 25px;
        border: 2px solid purple;
        padding: 1%;
        width: 95%;
        margin: 1% auto;
        display: flex;
        background-color: deepskyblue;
    }

    .animo h2 {
        background-color: pink;
        color: purple;
        width: 30%;
        margin: 1%;
        border-radius: 50px;
        font-family: "Oswald", sans-serif;
        display: flex;
        flex-wrap: wrap;
    }

    .animo p {
        font-size: 18px;
        font-family: Verdana, Geneva, Tahoma, sans-serif;
        width: 66%;
        margin: 1%;
        text-align: left;
    }

    select, option {
        font-size: 24px;
    }
</style>