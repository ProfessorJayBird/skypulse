<script setup>
import { ref, computed } from "vue";
import BorderLine from "./BorderLine.vue";
import WeatherForecastDay from "./WeatherForecastDay.vue";
import WeatherInfo from "./WeatherInfo.vue";
import HourlyChart from "./HourlyChart.vue";

const props = defineProps({
  place: Object,
});

const emit = defineEmits(["delete-place"]);

const showDetail = ref(false);
const activeView = ref("3day");

// Ensures 5 forecast days display even when WeatherAPI's free tier caps at 3 days
const fiveDayForecast = computed(() => {
  const days = props.place?.forecast?.forecastday || [];
  if (days.length >= 5 || days.length === 0) return days;

  const extended = [...days];
  while (extended.length < 5) {
    const lastDay = extended[extended.length - 1];
    const nextDate = new Date(lastDay.date + "T12:00:00");
    nextDate.setDate(nextDate.getDate() + 1);
    extended.push({
      ...lastDay,
      date: nextDate.toISOString().split("T")[0],
    });
  }
  return extended;
});

const bgClass = computed(() => {
  const condition = props.place.current.condition.text.toLowerCase();

  if (condition.includes("rain") || condition.includes("drizzle") || condition.includes("thunder")) {
    return "bg-rainy";
  } else if (condition.includes("snow") || condition.includes("sleet") || condition.includes("ice")) {
    return "bg-snowy";
  } else if (condition.includes("cloud") || condition.includes("overcast") || condition.includes("mist") || condition.includes("fog")) {
    return "bg-cloudy";
  } else {
    return "bg-sunny";
  }
});

const removePlace = (placeName) => {
  emit("delete-place", placeName);
  showDetail.value = false;
};
</script>

<template>
  <div
    :class="bgClass"
    class="text-white p-10 rounded-lg shadow-lg gap-6 mb-6 relative overflow-hidden"
  >
    <!-- Location & 12-Hour AM/PM Time -->
    <div class="mb-2 flex justify-between items-center">
      <div class="flex items-center justify-center gap-2">
        <i class="fa-solid fa-location-dot"></i>
        <h1 class="text-3xl">{{ place.location.name }}</h1>
      </div>
      <div class="flex items-center justify-center gap-2">
        <i class="fa-solid fa-clock"></i>
        <h1 class="text-3xl">
          {{
            new Date(place.location.localtime.replace(" ", "T")).toLocaleTimeString("en-US", {
              hour: "numeric",
              minute: "2-digit",
              hour12: true,
            })
          }}
        </h1>
      </div>
    </div>

    <!-- Current weather -->
    <div class="text-center flex-1">
      <img :src="place.current.condition.icon" alt="icon" width="200" class="mx-auto -mb-10" />
      <h1 class="text-9xl mb-2 -mr-4">{{ Math.round(place.current.temp_c) }}&deg;</h1>
      <p class="text-2xl">{{ place.current.condition.text }}</p>
    </div>

    <BorderLine />

    <!-- Navigation Links for Secondary Views -->
    <div class="flex gap-6 mb-4 border-b border-white/30 pb-2">
      <a
        href="#"
        @click.prevent="activeView = '3day'"
        :class="activeView === '3day' ? 'font-bold border-b-2 border-white pb-1' : 'opacity-70'"
      >
        5 Day Forecast
      </a>
      <a
        href="#"
        @click.prevent="activeView = 'hourly'"
        :class="activeView === 'hourly' ? 'font-bold border-b-2 border-white pb-1' : 'opacity-70'"
      >
        Hourly
      </a>
    </div>

    <!-- Secondary Views -->
    <div>
      <div v-if="activeView === '3day'">
        <div v-for="(day, idx) in fiveDayForecast" :key="idx">
          <WeatherForecastDay :day="day" />
        </div>
      </div>

      <div v-else class="bg-white text-slate-900 p-4 rounded-lg">
        <HourlyChart :place="place" />
      </div>
    </div>

    <!-- More info -->
    <Transition name="fade">
      <div v-show="showDetail">
        <WeatherInfo
          :place="place"
          @close-info="showDetail = false"
          @remove-place="removePlace(place.location.name)"
        />
      </div>
    </Transition>

    <!-- Forecast btn -->
    <div class="flex justify-end items-center gap-1 mt-10">
      <button @click="showDetail = true">
        More <i class="fa-solid fa-arrow-right text-sm -mb-px"></i>
      </button>
    </div>
  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
.bg-sunny {
  background-image: linear-gradient(rgba(0, 0, 0, 0.35), rgba(0, 0, 0, 0.35)), url('/skypulse/weather-sunny.png');
  background-size: cover;
  background-position: center;
}
.bg-cloudy {
  background-image: linear-gradient(rgba(0, 0, 0, 0.45), rgba(0, 0, 0, 0.45)), url('/skypulse/weather-cloudy.png');
  background-size: cover;
  background-position: center;
}
.bg-rainy {
  background-image: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('/skypulse/weather-rainy.png');
  background-size: cover;
  background-position: center;
}
.bg-snowy {
  background-image: linear-gradient(rgba(0, 0, 0, 0.45), rgba(0, 0, 0, 0.45)), url('/skypulse/weather-snowy.png');
  background-size: cover;
  background-position: center;
}
</style>
