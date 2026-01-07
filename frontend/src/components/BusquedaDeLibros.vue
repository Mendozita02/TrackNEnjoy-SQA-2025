<template>
  <div>
    <h1 class="display-4 text-center">TrackNEnjoy</h1>
    <div class="barraDeNavegacion">
            <h4><router-link to="/BusquedaDePeliculasYSeries">Búsqueda de Películas y Series</router-link></h4>                
            <h4><router-link to="/ListaDeDeseos">Lista de Deseos</router-link></h4> 
            <h3><router-link to="/verPerfil">Mi Perfil</router-link></h3>  
    </div>
    <h2>Buscar Libros</h2>
    <input v-model="searchQuery" placeholder="Buscar libros" />
    <button @click="searchBooks">Buscar</button>
    <ul v-if="books.length > 0">
      <li v-for="book in books" :key="book.id" @click="selectItem(book)" style="cursor: pointer;">
        <img :src="book.volumeInfo.imageLinks?.thumbnail" alt="Portada del libro" />
        <h3>{{ book.volumeInfo.title }}</h3>
        <p v-if="book.volumeInfo.authors">Autor(es): {{ book.volumeInfo.authors.join(', ') }}</p>
        <p v-if="book.volumeInfo.publishedDate">Año: {{ book.volumeInfo.publishedDate.split('-')[0] }}</p>
        <p>Género: {{ book.Genre }}</p> <!--NUEVO!!!-->
      </li>
    </ul>
    <p v-else>No se encontraron libros.</p>
  </div>
</template>

<script>
import omdbService from '../services/omdbService';

export default {
  name: 'BusquedaDeLibros',
  data() {
    return {
      searchQuery: '',
      books: [],
      item: {}
    };
  },
  methods: {
    async searchBooks() {
      try {
        const books = await omdbService.searchBooks(this.searchQuery);
        this.books = books || [];
        if (!this.books.length) {
          console.log('No se encontraron libros.');
        }
      } catch (error) {
        console.error('Error al buscar libros:', error);
      }
    },
    selectItem(book) {
      try {
        this.$router.push({ name: 'DetalleDeLibro', params: { id: book.id } });             
      } catch (error) {
        console.error('Error al obtener detalles:', error);
      }
    }
  }
};
</script>

<style scoped>
  ul {
    list-style-type: none; /*quita los puntos de la lista*/
    padding: 0;
  }
  li {
    margin-bottom: 10px;
    display: flex;
    align-items: center;
  }
  img {
    margin-right: 10px;
    max-height: 100px;
  }
  h2 {
    margin: 0;
  }
  p {
    margin: 10px;
  }
</style>