<template>
  <div class="mi-lista">
    <h1>Lista de Tareas</h1>

    <div class="stats">
      {{ totalTareas }} tareas &middot; {{ tareasCompletadas }} completadas &middot; {{ tareasPendientes }} pendientes
    </div>

    <div class="input-group">
      <input
        type="text"
        v-model="nuevaTarea"
        placeholder="Agregar nueva tarea..."
        @keyup.enter="agregarTarea"
      />
      <button @click="agregarTarea" :disabled="!nuevaTarea.trim()">Agregar</button>
    </div>

    <div class="task-list">
      <p v-if="tareas.length === 0" class="empty-message">
        No hay tareas. ¡Agrega una!
      </p>

      <template v-else>
        <div
          v-for="tarea in tareas"
          :key="tarea.id"
          class="task-item-wrapper"
          @mouseenter="mostrarModal(tarea)"
          @mouseleave="ocultarModal"
        >
          <div class="task-item" :class="{ completada: tarea.completada }">
            <input type="checkbox" v-model="tarea.completada" />
            <span class="task-text">{{ tarea.texto }}</span>

            <span
              v-for="(nombre, i) in tarea.asignados"
              :key="i"
              class="task-asignado"
            >
              {{ nombre }}
              <button class="btn-x-asignado" @click="quitarAsignado(tarea, i)">&#10005;</button>
            </span>

            <button class="delete-btn" @click="confirmarEliminar(tarea)">Eliminar</button>
          </div>

          <div
            v-show="tareaActiva && tareaActiva.id === tarea.id"
            class="modal-comentarios"
          >
            <div class="modal-header">
              <h3>{{ tarea.texto }}</h3>
              <span v-if="tarea.completada" class="badge-completada">Completada</span>
            </div>

            <div class="comentarios-list">
              <p v-if="tarea.comentarios.length === 0" class="sin-comentarios">
                Sin comentarios aún.
              </p>
              <div
                v-for="(comentario, index) in tarea.comentarios"
                :key="index"
                class="comentario"
              >
                <p>{{ comentario }}</p>
                <button class="delete-comment" @click="eliminarComentario(tarea, index)">&#10005;</button>
              </div>
            </div>

            <div v-if="!tarea.completada" class="agregar-comentario">
              <input
                type="text"
                v-model="nuevoComentario"
                placeholder="Agregar comentario..."
                @keyup.enter="agregarComentario(tarea)"
              />
              <button @click="agregarComentario(tarea)">+</button>
            </div>

            <div class="asignacion-section">
              <label>Responsables:</label>
              <div class="asignados-list">
                <p v-if="tarea.asignados.length === 0" class="sin-asignados">Sin asignar</p>
                <div
                  v-for="(nombre, i) in tarea.asignados"
                  :key="i"
                  class="asignado-item"
                >
                  <span>{{ nombre }}</span>
                  <button class="delete-asignado" @click="quitarAsignado(tarea, i)">&#10005;</button>
                </div>
              </div>
              <div v-if="!tarea.completada" class="input-asignado-group">
                <input
                  type="text"
                  class="input-asignado"
                  v-model="nuevoAsignado"
                  placeholder="Nombre del responsable..."
                  @keyup.enter="asignarTarea(tarea)"
                />
                <button class="btn-asignar" @click="asignarTarea(tarea)">Asignar</button>
              </div>
            </div>

            <p v-if="tarea.completada" class="tarea-completada-aviso">
              Tarea completada, no se pueden agregar comentarios ni responsables.
            </p>
          </div>
        </div>
      </template>
    </div>

    <div v-if="tareaAEliminar" class="overlay-confirmacion" @click.self="cancelarEliminar">
      <div class="modal-confirmacion">
        <h2>¿Eliminar "{{ tareaAEliminar.texto }}"?</h2>
        <div class="botones-confirmacion">
          <button class="btn-cancelar" @click="cancelarEliminar">Cancelar</button>
          <button class="btn-confirmar" @click="eliminarTarea">Confirmar</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'MiLista',

  data() {
    return {
      tareas: [],
      nuevaTarea: '',
      nuevoComentario: '',
      nuevoAsignado: '',
      tareaActiva: null,
      tareaAEliminar: null,
      nextId: 1
    }
  },

  computed: {
    totalTareas() {
      return this.tareas.length
    },
    tareasCompletadas() {
      return this.tareas.filter(t => t.completada).length
    },
    tareasPendientes() {
      return this.tareas.filter(t => !t.completada).length
    }
  },

  created() {
    this.tareas = [
      { id: this.nextId++, texto: 'Aprender Vue 2 Essentials', completada: false, comentarios: [], asignados: [] },
      { id: this.nextId++, texto: 'Crear un componente reactivo', completada: false, comentarios: [], asignados: [] },
      { id: this.nextId++, texto: 'Explorar v-model y eventos', completada: true, comentarios: ['Funciona bien con inputs'], asignados: ['Ana', 'Carlos'] }
    ]
  },

  methods: {
    agregarTarea() {
      const texto = this.nuevaTarea.trim()
      if (!texto) return
      this.tareas.push({
        id: this.nextId++,
        texto,
        completada: false,
        comentarios: [],
        asignados: []
      })
      this.nuevaTarea = ''
    },

    confirmarEliminar(tarea) {
      this.tareaAEliminar = tarea
    },

    cancelarEliminar() {
      this.tareaAEliminar = null
    },

    eliminarTarea() {
      this.tareas = this.tareas.filter(t => t.id !== this.tareaAEliminar.id)
      if (this.tareaActiva && this.tareaActiva.id === this.tareaAEliminar.id) {
        this.tareaActiva = null
      }
      this.tareaAEliminar = null
    },

    mostrarModal(tarea) {
      this.tareaActiva = tarea
      this.nuevoComentario = ''
      this.nuevoAsignado = ''
    },

    ocultarModal() {
      this.tareaActiva = null
    },

    agregarComentario(tarea) {
      const texto = this.nuevoComentario.trim()
      if (!texto) return
      tarea.comentarios.push(texto)
      this.nuevoComentario = ''
    },

    eliminarComentario(tarea, index) {
      tarea.comentarios.splice(index, 1)
    },

    asignarTarea(tarea) {
      const nombre = this.nuevoAsignado.trim()
      if (!nombre) return
      tarea.asignados.push(nombre)
      this.nuevoAsignado = ''
    },

    quitarAsignado(tarea, index) {
      tarea.asignados.splice(index, 1)
    }
  }
}
</script>

<style src="~/assets/MiLista.css"></style>
