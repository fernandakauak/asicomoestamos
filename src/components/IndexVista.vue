<script setup>
    import { ref, reactive, onMounted, watch, computed } from 'vue';

    const estado = ref('');
    const animo = ref([]);
    const infoAnimo = ref('');

    const formulario = reactive(
        { estado : '', animo : [], infoAnimo : '' }
    )

    //envío formulario
    const enviado = ref(false)
    function enviar() {
        if (!datoValido) return;
        enviado.value = true;
    }

    const datoValido = computed(() =>
        estado.value && animo.value && infoAnimo.value
    );

    const registroAnimo = ref([]);

    const guardarDato = () => {
        console.log(formulario.value)
        registroAnimo.value.push(formulario);
        localStorage.setItem('registroAnimo', JSON.stringify(registroAnimo.value))
    }

    onMounted(() => {
        const datosAnimoJSON = localStorage.getItem('registroAnimo');
        if (datosAnimoJSON) {
            registroAnimo.value = JSON.parse(datosAnimoJSON);
            //Object.assign(formulario, JSON.parse(datosAnimoJSON))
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
            <h1>Tu registro de ánimo</h1>
            <div class="animo" v-for="miAnimo in registroAnimo" :key="miAnimo.id">
                <h2>{{ miAnimo.animo }} {{ miAnimo.estado }}</h2>
                <p>{{ miAnimo.infoAnimo }}</p>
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

    .animo {
        border-radius: 25px;
        border: 2px solid purple;
        padding: 1%;
        width: 95%;
        margin: 1% auto;
    }

    .animo h2 {
        background-color: pink;
        color: purple;
        width: 40%;
        margin: auto;
        border-radius: 50px;
        font-family: "Oswald", sans-serif;
    }

    .animo p {
        font-size: 18px;
        font-family: Verdana, Geneva, Tahoma, sans-serif;
    }

</style>