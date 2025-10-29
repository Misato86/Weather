<script setup>
import wc from '@/assets/data/weatherCodes.json'

import { ref } from 'vue'

const props = defineProps(['forecast'])

const weatherCodes = ref(wc)

function getText(code) {
  let wcText =
    weatherCodes.value.find((itm) => {
      return itm.code == code
    }).description ?? 'Unknown'

  return wcText
}
</script>

<template>
  <div class="forecast-container">
    <div class="forecast-grid">
      <ul v-for="day in props.forecast.weather" :key="day.date" class="forecast-card">
        <li>
          <strong>Date:</strong> {{ new Date(day.date).getDate() }}.{{
            new Date(day.date).getMonth() + 1
          }}
        </li>
        <li><strong>Code:</strong> {{ getText(day.code) }}</li>
        <li>
          <strong>Temp:</strong>
          {{ day.temp.min }} - {{ day.temp.max }}{{ day.temp.unit }}
        </li>
        <li>
          <strong>Precip:</strong>
          {{ day.precipitation.sum }}{{ day.precipitation.unit }} ({{
            day.precipitation.probability
          }}%)
        </li>
        <li>
          <strong>Wind:</strong>
          {{ day.wind.speed }} ({{ day.wind.gusts }}){{ day.wind.unit }}, {{ day.wind.direction
          }}{{ day.wind.direction_unit }}
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.forecast-container {
  width: 100%;
  margin-top: 1rem;
  background: #1f1f1f;
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.25);
}

/* Grid layout for all cards */
.forecast-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
  margin-top: 1rem;
}

/* Each weather card */
.forecast-card {
  list-style: none;
  background: #2b2b2b;
  color: #f5f5f5;
  border-radius: 12px;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  box-shadow: inset 0 0 8px rgba(0, 0, 0, 0.25);
  transition:
    transform 0.2s ease,
    background 0.2s ease;
}

.forecast-card:nth-child(odd) {
  background: #323232;
}

.forecast-card:hover {
  transform: translateY(-4px);
  background: #383838;
}

.forecast-card li {
  font-size: 1.2rem;
  line-height: 1.5;
  word-wrap: break-word;
  overflow-wrap: break-word;
}

/* Highlight the labels */
.forecast-card strong {
  color: #8be9fd;
  font-weight: 600;
}

/* Responsive layout */
@media (max-width: 600px) {
  .forecast-grid {
    grid-template-columns: 1fr;
  }

  .forecast-card {
    text-align: left;
  }
}
</style>
