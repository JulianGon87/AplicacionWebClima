<template>
  <header class="header">
    <span>🌤</span>
    <h1>App del Clima — Módulo 6 Lección 2</h1>
  </header>

  <main class="main">
    <CitySearch @ciudad-seleccionada="cargarClima" />

    <section class="cards-section" v-if="climaHoy || cargando">
      <h2 v-if="ciudadNombre">{{ ciudadNombre }}</h2>

      <div class="estado-cargando" v-if="cargando">
        Buscando datos del clima...
      </div>

      <div class="msg-error" v-if="error">{{ error }}</div>

      <div class="cards-grid" v-if="!cargando && climaHoy">
        <WeatherCard
          titulo="Hoy"
          :ciudad="ciudadNombre"
          :temperatura="climaHoy.temperatura"
          :descripcion="climaHoy.descripcion"
          :icono="climaHoy.icono"
          :humedad="climaHoy.humedad"
          :viento="climaHoy.viento"
          :precipitacion="climaHoy.precipitacion"
        />
        <WeatherCard
          titulo="Mañana"
          :ciudad="ciudadNombre"
          :temperatura="climaMañana.temperatura"
          :descripcion="climaMañana.descripcion"
          :icono="climaMañana.icono"
          :humedad="climaMañana.humedad"
          :viento="climaMañana.viento"
          :precipitacion="climaMañana.precipitacion"
        />
      </div>
    </section>

    <div class="estado-vacio" v-else>
      Buscá una ciudad para ver su pronóstico del clima.
    </div>
  </main>

  <footer class="footer">
    Ejercicio Práctico · Módulo 6 Lección 2 · Vue.js · Datos: Open-Meteo
  </footer>
</template>

<script setup>
import { ref } from 'vue'
import CitySearch from './components/CitySearch.vue'
import WeatherCard from './components/WeatherCard.vue'

const cargando = ref(false)
const error = ref('')
const ciudadNombre = ref('')
const climaHoy = ref(null)
const climaMañana = ref(null)

function interpretarCodigo(codigo) {
  if (codigo === 0) return { descripcion: 'Cielo despejado', icono: '☀️' }
  if (codigo <= 2) return { descripcion: 'Parcialmente nublado', icono: '⛅' }
  if (codigo === 3) return { descripcion: 'Nublado', icono: '☁️' }
  if (codigo <= 49) return { descripcion: 'Niebla', icono: '🌫️' }
  if (codigo <= 59) return { descripcion: 'Llovizna', icono: '🌦️' }
  if (codigo <= 69) return { descripcion: 'Lluvia', icono: '🌧️' }
  if (codigo <= 79) return { descripcion: 'Nieve', icono: '❄️' }
  if (codigo <= 84) return { descripcion: 'Lluvias fuertes', icono: '⛈️' }
  if (codigo <= 99) return { descripcion: 'Tormenta eléctrica', icono: '🌩️' }
  return { descripcion: 'Sin datos', icono: '❓' }
}

async function cargarClima(ciudad) {
  cargando.value = true
  error.value = ''
  climaHoy.value = null
  climaMañana.value = null
  ciudadNombre.value = `${ciudad.nombre}, ${ciudad.pais}`

  try {
    const url =
      `https://api.open-meteo.com/v1/forecast` +
      `?latitude=${ciudad.lat}&longitude=${ciudad.lon}` +
      `&daily=temperature_2m_max,temperature_2m_min,weathercode,` +
      `precipitation_probability_max,windspeed_10m_max` +
      `&timezone=auto&forecast_days=2`

    const respuesta = await fetch(url)
    if (!respuesta.ok) throw new Error('Error al conectar con la API del clima.')

    const datos = await respuesta.json()
    const d = datos.daily

    for (let i = 0; i <= 1; i++) {
      const { descripcion, icono } = interpretarCodigo(d.weathercode[i])
      const tarjeta = {
        temperatura: `${d.temperature_2m_max[i]}°C / ${d.temperature_2m_min[i]}°C`,
        descripcion,
        icono,
        humedad: '—',
        viento: `${d.windspeed_10m_max[i]} km/h`,
        precipitacion: `${d.precipitation_probability_max[i]}%`,
      }
      if (i === 0) climaHoy.value = tarjeta
      else climaMañana.value = tarjeta
    }
  } catch (e) {
    error.value = e.message || 'No se pudo obtener el clima. Intentá de nuevo.'
  } finally {
    cargando.value = false
  }
}
</script>
