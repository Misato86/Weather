<script setup>
const props = defineProps(['weather'])
</script>

<template>
  <div class="current-weather">
    <h2>Current location</h2>

    <div class="coords">
      <span> Lat: {{ props.weather.location.lat }}</span>
      <span>Long: {{ props.weather.location.lon }}</span>
    </div>

    <div class="weather-sections">
      <div class="weather-card">
        <h3>🌡️ Temperature</h3>
        <p>
          <strong>Temp:</strong> {{ props.weather.temp.temp }} {{ props.weather.temp.temp_unit }}
        </p>
        <p>
          <strong>Humidity:</strong> {{ props.weather.temp.humidity }}
          {{ props.weather.temp.humidity_unit }}
        </p>
        <p>
          <strong>Apparent:</strong> {{ props.weather.temp.apparent }}
          {{ props.weather.temp.temp_unit }}
        </p>
      </div>

      <div class="weather-card">
        <h3>☁️ Atmosphere</h3>
        <p>
          <strong>Precipitation:</strong> {{ props.weather.precipication.precipication
          }}{{ props.weather.precipication.unit }}
        </p>
        <p>
          <strong>Cloud coverage:</strong> {{ props.weather.cloud.coverage }}
          {{ props.weather.cloud.unit }}
        </p>
        <p>
          <strong>Pressure:</strong> {{ props.weather.pressure.pressure }}
          {{ props.weather.pressure.unit }}
        </p>
      </div>

      <div class="weather-card">
        <h3>🌬️ Wind</h3>
        <p>
          <strong>Speed:</strong> {{ props.weather.wind.windspeed }} {{ props.weather.wind.unit }}
        </p>
        <p>
          <strong>Gusts:</strong> {{ props.weather.wind.windgusts }} {{ props.weather.wind.unit }}
        </p>
        <p>
          <strong>Direction:</strong> {{ props.weather.wind.direction }}
          {{ props.weather.wind.direction_unit }}
        </p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.current-weather {
  background: #1f1f1f;
  color: #f5f5f5;
  border-radius: 16px;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.25);
}

.current-weather h2 {
  font-size: 1.4rem;
  color: #00e6a8;
  margin-bottom: 0.8rem;
  text-align: center;
}

.coords {
  display: flex;
  justify-content: center;
  gap: 1rem;
  font-size: 0.95rem;
  margin-bottom: 1rem;
  color: #9be8d4;
}

.weather-sections {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  justify-content: center;
}

.weather-card {
  flex: 1 1 250px;
  background: #2b2b2b;
  border-radius: 12px;
  padding: 1rem;
  box-shadow: inset 0 0 8px rgba(0, 0, 0, 0.25);
  transition: background 0.2s ease;
}

.weather-card:hover {
  background: #323232;
}

.weather-card h3 {
  color: #ffd166;
  margin-bottom: 0.6rem;
  font-size: 1rem;
  text-align: center;
}

.weather-card p {
  margin: 0.3rem 0;
  font-size: 1.2rem;
  line-height: 1.4;
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.weather-card strong {
  color: #8be9fd;
}

/* Responsivt */
@media (max-width: 700px) {
  .coords {
    flex-direction: column;
    align-items: center;
  }

  .weather-sections {
    flex-direction: column;
  }
}
</style>
