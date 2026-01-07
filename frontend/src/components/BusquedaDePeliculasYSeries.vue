<template>
    <div>
        <h1 class="display-4 text-center">TrackNEnjoy</h1>
        <div class="barraDeNavegacion">    
            <h4><router-link to="/BusquedaDeLibros">Búsqueda de Libros</router-link></h4>             
            <h4><router-link to="/ListaDeDeseos">Lista de Deseos</router-link></h4> 
            <h3><router-link to="/verPerfil">Mi Perfil</router-link></h3>  
        </div>
        <h2>Buscar Películas y Series</h2>
        <input v-model="query" placeholder="Ingresa el título de la película o serie"/>
        <button @click="searchContent">Buscar</button>
        <h3>Resultados</h3>
        <ul v-if="results.length">
            <li v-for="result in results" :key="result.imdbID" @click="selectItem(result)" style="cursor: pointer;">
                <img :src="result.Poster" alt="Poster" v-if="result.Poster !== 'N/A'"/>
                <span v-if="result.Poster === 'N/A'">No hay imagen disponible</span>
                {{ result.Title }} ({{ result.Year }}) - {{ result.Type }} - {{ result.Genre }} <!--NUEVO!!!-->
            </li>
        </ul>
        <p v-else>No se encontraron resultados</p>
    </div>
</template>

<script>
import omdbService from '../services/omdbService';

export default {
    name: 'BusquedaDePeliculasYSeries',
    data() {
        return {
            query: '',
            results: [],
            listaUsuario: [],
            item: {}
        };
    },
    methods: {
        async searchContent() {
            const movies = await omdbService.searchMovies(this.query);
            const series = await omdbService.searchSeries(this.query);
            this.results = [...(movies || []), ...(series || [])];
        },
        selectItem(result) {
            try {
                this.$router.push({ name: 'DetalleDePeliculasYSeries', params: { id: result.imdbID } });             
            } catch (error) {
                console.error('Error al obtener detalles:', error);
            }
        }
    }
};
</script>

<style scoped>
    h2, h3 {
        color: #2c3e50;
    }
    input {
        margin-right: 10px;
    }
    button {
        margin: 5px;
    }
    ul {
        list-style-type: none; /*quita los puntos de la lista*/
        padding: 0;
    }
    li {
        margin: 10px 0;
        background: #f9f9f9;
        padding: 10px;
        border: 1px solid #ddd;
    }
    img {
        margin-right: 10px;
        width: 100px;
        height: auto;
    }
    span {
        margin-right: 10px;
        font-style: italic;
        color: #aaa;
    }
</style>