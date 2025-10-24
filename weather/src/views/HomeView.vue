<script setup>
import CurrentWeather from '@/components/currentWeather.vue'
import ForecastResult from '@/components/forecastResult.vue'

import { getForecast, getCurrentWeather } from '@/services/forecastService'
import { getPosition } from '@/services/positioningService'

import { onMounted, ref, watch, watchEffect } from 'vue'

const location = ref({})

const info = ref({})

const currentWeather = ref({})

const currentLocation = ref({ lat: 0.0, long: 0.0, name: 'Nuvarande position' })

const props = defineProps(['name', 'lat', 'long'])

onMounted(() => {
  getPosition()
    .then((pos) => {
      currentLocation.value = { name: 'Current location', ...pos.position }
    })
    .catch(() => {})
})

function fetchForeCast(loc) {
  getForecast(loc)
    .then((response) => {
      info.value = response
    })

    .catch((err) => {
      console.log(err)
    })
  getCurrentWeather(loc)
    .then((response) => {
      currentWeather.value = response
    })
    .catch((err) => {
      console.log(err)
    })
}

watchEffect(() => {
  let locationsList = localStorage.getItem('ocations') == []
  let tmpLocation = {}
  if (typeof props.name !== 'undefined') {
    //Sök location
    tmpLocation = locationsList.find((loc) => {
      return loc.name === props.name
    })
    if (tmpLocation) {
      location.value.name = tmpLocation.position.name
      location.value.lat = tmpLocation.position.lat
      location.value.long = tmpLocation.position.long
    }
  } else {
    location.value = currentLocation.value
  }
  if (!tmpLocation && typeof props.lat !== 'undefined' && typeof props.long !== 'undefined') {
    location.value.name = props.name
    location.value.lat = parseFloat(props.lat)
    location.value.long = parseFloat(props.long)
  }
  if (typeof location.value.name !== 'undefined') {
    fetchForeCast(location.value)
  }
})

watch(currentLocation, () => {
  if (location.value.name == currentLocation.value.name) {
    fetchForeCast(currentLocation.value)
  }
})
</script>

<template>
  Current location: {{ currentLocation }}
  <main v-if="!location.name">
    <h2>Angiven plats kan inte hittas</h2>
    <p>
      <i>{{ props.name }}</i> finns inte i listan över platser
    </p>
  </main>

  <main v-else>
    <h2>{{ currentLocation.name }}</h2>
    <p class="location">
      Lat: <span>{{ location.lat.toFixed(3) }}</span>
    </p>
    <p class="location">
      Long: <span>{{ location.long.toFixed(3) }}</span>
    </p>
    <CurrentWeather v-if="currentWeather?.code" :weather="currentWeather" />
    <ForecastResult :forecast="info" />
  </main>
</template>
<style scoped>
.location {
  display: inline-block;
  margin: 0 1em;
}
</style>
