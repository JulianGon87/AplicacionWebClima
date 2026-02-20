<template>
  <section class="search-section">
    <h2>Buscar ciudad</h2>

    <div class="autocomplete-wrapper">
      <input
        v-model="textoBusqueda"
        type="text"
        class="autocomplete-input"
        placeholder="Escribe el nombre de una ciudad..."
        autocomplete="off"
        @blur="cerrarDropdown"
      />

      <span class="autocomplete-spinner" v-if="buscando">...</span>

      <ul class="autocomplete-lista" v-if="resultados.length">
        <li
          v-for="ciudad in resultados"
          :key="ciudad.id"
          class="autocomplete-item"
          @mousedown.prevent="seleccionarCiudad(ciudad)"
        >
          <span class="item-nombre">{{ ciudad.nombre }}</span>
          <span class="item-detalle">{{ ciudad.region }}, {{ ciudad.pais }}</span>
        </li>
      </ul>

      <ul class="autocomplete-lista" v-else-if="sinResultados">
        <li class="autocomplete-item autocomplete-item--vacio">
          No se encontraron ciudades.
        </li>
      </ul>
    </div>

    <p class="msg-error" v-if="errorBusqueda">{{ errorBusqueda }}</p>
  </section>
</template>

<script setup>
import { ref, watch } from 'vue'

const emit = defineEmits(['ciudad-seleccionada'])

const textoBusqueda = ref('')
const resultados    = ref([])
const buscando      = ref(false)
const sinResultados = ref(false)
const errorBusqueda = ref('')

let temporizador = null

watch(textoBusqueda, (valor) => {
  clearTimeout(temporizador)
  resultados.value    = []
  sinResultados.value = false
  errorBusqueda.value = ''

  if (valor.trim().length < 2) return

  temporizador = setTimeout(buscarCiudades, 500)
})

async function buscarCiudades() {
  const texto = textoBusqueda.value.trim()
  if (!texto) return

  buscando.value = true

  try {
    const url =
      `https://geocoding-api.open-meteo.com/v1/search` +
      `?name=${encodeURIComponent(texto)}&count=8&language=es&format=json`

    const respuesta = await fetch(url)
    if (!respuesta.ok) throw new Error('Error al conectar con el buscador.')

    const datos = await respuesta.json()

    if (!datos.results?.length) {
      sinResultados.value = true
      return
    }

    resultados.value = datos.results.map(c => ({
      id:     c.id,
      nombre: c.name,
      pais:   c.country   ?? '—',
      region: c.admin1    ?? c.country ?? '—',
      lat:    c.latitude,
      lon:    c.longitude,
    }))
  } catch (e) {
    errorBusqueda.value = e.message || 'No se pudo buscar la ciudad.'
  } finally {
    buscando.value = false
  }
}

function seleccionarCiudad(ciudad) {
  textoBusqueda.value = `${ciudad.nombre}, ${ciudad.pais}`
  resultados.value    = []
  emit('ciudad-seleccionada', ciudad)
}

function cerrarDropdown() {
  setTimeout(() => { resultados.value = [] }, 150)
}
</script>
