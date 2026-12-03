<script setup>
defineProps({
  day: Object,
});
</script>

<template>
  <div class="mb-2 flex items-center justify-between">
    <table class="w-full">
      <tr>
        <td class="w-1/4">
          {{ new Date(day.date).toLocaleDateString("en-us", { weekday: "long" }) }}
        </td>
        <td class="w-1/6">
          <img :src="day.day.condition.icon" alt="icon" width="30" class="mx-auto" />
        </td>
        <td class="w-1/3 text-center text-sm">
          {{ day.day.condition.text }}
        </td>
        <td class="w-1/4 text-right">
          {{ Math.round(day.day.maxtemp_c) }} / {{ Math.round(day.day.mintemp_c) }}
        </td>
      </tr>
    </table>
  </div>
</template>
