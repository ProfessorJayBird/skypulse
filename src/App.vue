<script setup>
import { ref } from "vue";
import SearchInput from "./components/SearchInput.vue";
import WeatherCard from "./components/WeatherCard.vue";

const places = ref([]);
const selectedPlace = ref(null);

const addPlace = (data) => {
  const exists = places.value.find((p) => p.location.name === data.location.name);
  if (!exists) {
    places.value.push(data);
  }
  selectedPlace.value = data;
};

const deletePlace = (name) => {
  places.value = places.value.filter((p) => p.location.name !== name);
  if (selectedPlace.value?.location.name === name) {
    selectedPlace.value = places.value[0] || null;
  }
};
</script>

<template>
  <main class="max-w-3xl mx-auto p-4">
    <!-- Date -->
    <div class="text-center mb-6">
      {{
        new Date().toLocaleDateString("en-us", {
          weekday: "long",
          year: "numeric",
          month: "long",
          day: "numeric",
        })
      }}
    </div>

    <!-- Search -->
    <div class="mb-4">
      <SearchInput @place-data="addPlace" />
    </div>

    <!-- Saved Locations List (Click to view + Delete) -->
    <div v-if="places.length" class="flex flex-wrap gap-2 mb-6">
      <div
        v-for="(place, idx) in places"
        :key="idx"
        @click="selectedPlace = place"
        class="flex items-center gap-2 px-4 py-2 rounded-lg shadow cursor-pointer"
        :class="
          selectedPlace?.location.name === place.location.name
            ? 'bg-indigo-600 text-white font-bold'
            : 'bg-white text-slate-800'
        "
      >
        <span>{{ place.location.name }}</span>
        <button
          @click.stop="deletePlace(place.location.name)"
          class="text-xs opacity-75 hover:opacity-100"
          title="Delete location"
        >
          ✕
        </button>
      </div>
    </div>

    <!-- Active Weather Card -->
    <div v-if="selectedPlace">
      <WeatherCard :place="selectedPlace" @delete-place="deletePlace" />
    </div>
  </main>
</template>
