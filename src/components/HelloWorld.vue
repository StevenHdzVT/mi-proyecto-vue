<template>
  <div class="form-container">
    <h2>Formulario de Contacto</h2>
    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="nombre">Nombre:</label>
        <input 
          type="text" 
          id="nombre" 
          v-model="formData.nombre" 
          required
        >
      </div>
      
      <div class="form-group">
        <label for="email">Email:</label>
        <input 
          type="email" 
          id="email" 
          v-model="formData.email" 
          required
        >
      </div>
      
      <div class="form-group">
        <label for="mensaje">Mensaje:</label>
        <textarea 
          id="mensaje" 
          v-model="formData.mensaje" 
          rows="4" 
          required
        ></textarea>
      </div>
      
      <button type="submit">Enviar</button>
    </form>
    
    <div v-if="submitted" class="success-message">
      ¡Formulario enviado correctamente!
    </div>
  </div>
</template>

<script>
export default {
  name: 'FormularioContacto',
  data() {
    return {
      formData: {
        nombre: '',
        email: '',
        mensaje: ''
      },
      submitted: false
    }
  },
  methods: {
    submitForm() {
      console.log('Datos del formulario:', this.formData);
      this.submitted = true;
      // Limpiar formulario
      this.formData = {
        nombre: '',
        email: '',
        mensaje: ''
      };
    }
  }
}
</script>

<style scoped>
.form-container {
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

input, textarea {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

button {
  background-color: #4CAF50;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #45a049;
}

.success-message {
  margin-top: 20px;
  padding: 10px;
  background-color: #dff0d8;
  border: 1px solid #d6e9c6;
  border-radius: 4px;
  color: #3c763d;
}
</style>