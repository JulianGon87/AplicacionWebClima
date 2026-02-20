<template>
  <article class="weather-card">
    <p class="weather-card__titulo">{{ titulo }}</p>
    <p class="weather-card__ciudad">{{ ciudad }}</p>
    <div class="weather-card__icono">{{ icono }}</div>
    <p class="weather-card__temp">{{ temperatura }}</p>
    <p class="weather-card__desc">{{ descripcion }}</p>

    <div class="weather-card__detalles">
      <div class="detalle">
        <span class="detalle__label">Viento</span>
        <span class="detalle__valor">{{ viento }}</span>
      </div>
      <div class="detalle">
        <span class="detalle__label">Prob. lluvia</span>
        <span class="detalle__valor">{{ precipitacion }}</span>
      </div>
    </div>
  </article>
</template>

<script setup>
defineProps({
  titulo:        { type: String, required: true },
  ciudad:        { type: String, required: true },
  temperatura:   { type: String, required: true },
  descripcion:   { type: String, required: true },
  icono:         { type: String, required: true },
  viento:        { type: String, default: '—' },
  precipitacion: { type: String, default: '—' },
})
</script>
