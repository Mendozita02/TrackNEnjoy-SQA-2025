<!--ESTE NO ES, ES EL OTRO-->
<template>
    <div>
        <h2>Detalle del Libro</h2>
        <div v-if="item && item.title">
            <h2>{{ item.title }}</h2>
            <button @click="guardarEnMiLista">Guardar en mi lista</button>
            <p>{{ item.publishedDate ? item.publishedDate.split('-')[0] : item.Year }}</p>
            <p v-if="item.authors">Autor(es): {{ item.authors.join(', ') }}</p>
            <img :src="item.imageLinks ? item.imageLinks.thumbnail : (item.Poster !== 'N/A' ? item.Poster : '')" alt="Portada" v-if="item.imageLinks || item.Poster !== 'N/A'"/>
            <span v-if="!item.imageLinks && item.Poster === 'N/A'">No hay imagen disponible</span>
            <p>{{ item.description }}</p>
        </div>
        <div v-else>
            <p>Cargando...</p>
        </div>
    </div>
</template>

<script>
import axios from 'axios'; 

export default {
    name: 'DetalleDeLibro',
    data() {
        return {
            item: {},
            listaDeDeseos: []
        };
    },
    created() {
        const urlLibro = `https://www.googleapis.com/books/v1/volumes/${this.$route.params.id}`;
        axios.get(urlLibro)
            .then(response => {
                this.item = response.data.volumeInfo;
            });

        this.obtenerListaDeDeseos();
    },
    methods: {
        obtenerListaDeDeseos() {
            const usuario = localStorage.getItem('usuario');
            if (!usuario) {
                alert('Usuario no identificado');
                return;
            }

            axios.get(`http://localhost:5271/api/controlUsuario/${usuario}`)
                .then(response => {
                    this.listaDeDeseos = response.data;
                })
                .catch(error => {
                    console.error('Error al obtener la lista de deseos:', error);
                });
        },
        guardarEnMiLista() {
            const usuario = localStorage.getItem('usuario');
            if (!usuario) {
                alert('Usuario no identificado');
                return;
            }

            const contenido = {
                Titulo: this.item.title,
                Descripcion: this.item.description,
                FotoPortada: this.item.imageLinks ? this.item.imageLinks.thumbnail : '',
                Tipo: 'Libro',
                Autor: this.item.authors ? this.item.authors.join(', ') : 'Autor desconocido'
            };

            // Verificar si el contenido ya existe en la lista de deseos
            const contenidoYaExiste = this.listaDeDeseos.some(c => c.Titulo === contenido.Titulo && c.Tipo === contenido.Tipo);
            if (contenidoYaExiste) {
                alert('El contenido ya está en la lista de deseos');
                return;
            }

            axios.post(`http://localhost:5271/api/contenido/guardar/${usuario}`, contenido)
                .then(response => {
                    alert(response.data.message);
                })
                .catch(error => {
                    if (error.response && error.response.data.message) {
                        alert(error.response.data.message);
                    } else {
                        console.error('Error al guardar en la lista de deseos:', error);
                    }
                });
        }
    }
};
</script>