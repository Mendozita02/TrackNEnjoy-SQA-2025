<template>
  <div>
    <h1 class="display-4 text-center">TrackNEnjoy</h1>
    <hr>
    <div class="row">
      <div class="col-12 text-left"> 
        <h2 class="display-4">Perfil</h2> 
      </div>
      <div class="col-lg-8 offset-lg-2">
        <div class="card mt-4">
          <div class="card-body text-center">
            <div class="border-container p-3">
              <h2 class="display-5 mb-4">Información del Perfil</h2>
              <div class="form-group text-left">
                <label class="font-weight-bold d-inline-block">Usuario: </label>
                <input v-if="editMode" v-model="perfil.usuario" type="text" class="form-control d-inline-block w-75" />
                <p v-else class="d-inline-block">{{ perfil.usuario }}</p>
              </div>
              <div class="form-group text-left">
                <label class="font-weight-bold d-inline-block">Nombre: </label>
                <input v-if="editMode" v-model="perfil.nombre" type="text" class="form-control d-inline-block w-75" />
                <p v-else class="d-inline-block">{{ perfil.nombre }}</p>
              </div>
              <div class="form-group text-left">
                <label class="font-weight-bold d-inline-block">Edad: </label>
                <input v-if="editMode" v-model="perfil.edad" type="number" class="form-control d-inline-block w-75" />
                <p v-else class="d-inline-block">{{ perfil.edad }}</p>
              </div>
              <div class="form-group text-left">
                <label class="font-weight-bold d-inline-block">Email: </label>
                <input v-if="editMode" v-model="perfil.email" type="email" class="form-control d-inline-block w-75" />
                <p v-else class="d-inline-block">{{ perfil.email }}</p>
              </div>
              <div class="form-group text-center">
                <button v-if="!editMode" @click="habilitarEdicion" class="btn btn-primary">Editar</button>
                <button v-if="editMode" @click="guardarCambios" class="btn btn-success">Guardar Cambios</button>
                <button v-if="editMode" @click="cancelarEdicion" class="btn btn-danger">Cancelar</button>
              </div>
            </div>
            <div v-if="mensajeError" class="alert alert-danger mt-4">{{ mensajeError }}</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'PerfilUsuario',
  data() {
    return {
      perfil: {
        usuario: '',
        nombre: '',
        edad: '',
        email: ''
      },
      editMode: false,
      mensajeError: ''
    };
  },
  created() {
    const nombreDeUsuario = localStorage.getItem('usuario'); // Obtener el nombre de usuario de localStorage
    if (nombreDeUsuario) {
      this.obtenerPerfil(nombreDeUsuario);
    } else {
      this.mensajeError = 'Usuario no identificado.';
    }
  },
  methods: {
  obtenerPerfil(usuario) {
    axios.get(`http://localhost:5271/api/controlUsuario/${usuario}`)
      .then(response => {
        this.perfil = response.data;
      })
      .catch(error => {
        this.mensajeError = 'Error al obtener la información del perfil: ' + error.message;
      });
  },
  obtenerContrasena(usuario) {
    return axios.get(`http://localhost:5271/api/controlUsuario/obtenerContrasena/${usuario}`)
      .then(response => {
        return response.data.contrasena;
      })
      .catch(error => {
        this.mensajeError = 'Error al obtener la contraseña: ' + error.message;
        throw error;
      });
  },
  habilitarEdicion() {
    this.editMode = true;
  },
  cancelarEdicion() {
    this.editMode = false;
    this.obtenerPerfil(localStorage.getItem('usuario')); // Volver a cargar los datos del perfil
  },
  async guardarCambios() {
    try {
      const usuario = localStorage.getItem('usuario');
      const contrasena = await this.obtenerContrasena(usuario);

      const perfilModificado = {
        Usuario: this.perfil.usuario,
        Nombre: this.perfil.nombre,
        Edad: this.perfil.edad,
        Email: this.perfil.email,
        Contraseña: contrasena // Usar la contraseña obtenida
      };

      console.log('Datos enviados al servidor:', perfilModificado); // Log de depuración

      axios.put('http://localhost:5271/api/controlUsuario/modificarPerfil', perfilModificado, {
        headers: {
          'Content-Type': 'application/json'
        }
      })
      .then(response => {
        console.log('Respuesta del servidor:', response.data); // Log de depuración
        alert(response.data.message);
        this.editMode = false;
      })
      .catch(error => {
        if (error.response && error.response.data.message) {
          alert(error.response.data.message); // Mostrar mensaje de error del servidor
        } else {
          console.error('Error al guardar cambios:', error);
          this.mensajeError = 'Error al guardar cambios: ' + error.message;
        }
      });
    } catch (error) {
      console.error('Error al obtener la contraseña:', error);
    }
  }
}



  
};
</script>

<style scoped>
.border-container {
  border: 2px solid #ccc; /* Cambia el color y el grosor del borde según prefieras */
  border-radius: 5px; /* Añade esquinas redondeadas */
  padding: 20px; /* Espaciado interno */
  max-width: 600px; /* Ancho máximo del contenedor */
  margin: 0 auto; /* Centramos el contenedor horizontalmente */
}

.form-group {
  margin-bottom: 15px; /* Espacio entre los elementos */
}

.font-weight-bold {
  font-weight: bold;
}

.d-inline-block {
  display: inline-block;
}

.form-control {
  width: auto;
  display: inline-block;
}
</style>

