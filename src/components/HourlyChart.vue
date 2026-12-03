<script setup>
import { computed } from "vue";
import { Bar } from "vue-chartjs";
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  LineController,
  BarController,
} from "chart.js";

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  BarElement,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  LineController,
  BarController
);

const props = defineProps({
  place: Object,
});

const hourlyPoints = computed(() => {
  const today = props.place?.forecast?.forecastday?.[0];
  if (!today) return [];

  if (today.hour && today.hour.length > 0) {
    return today.hour.map((h) => ({
      label: new Date(h.time.replace(" ", "T")).toLocaleTimeString("en-US", {
        hour: "numeric",
        hour12: true,
      }),
      temp: h.temp_c,
      rain: h.precip_mm,
    }));
  }

  const min = today.day.mintemp_c;
  const max = today.day.maxtemp_c;
  const totalRain = today.day.totalprecip_mm || 0;
  const slots = ["12 AM", "3 AM", "6 AM", "9 AM", "12 PM", "3 PM", "6 PM", "9 PM"];
  const curve = [0.2, 0.0, 0.1, 0.5, 0.85, 1.0, 0.7, 0.4];

  return slots.map((label, i) => ({
    label,
    temp: Number((min + (max - min) * curve[i]).toFixed(1)),
    rain: Number((totalRain / 8).toFixed(2)),
  }));
});

const chartData = computed(() => ({
  labels: hourlyPoints.value.map((p) => p.label),
  datasets: [
    {
      type: "line",
      label: "Temperature (°C)",
      borderColor: "#3b82f6",
      backgroundColor: "#3b82f6",
      borderWidth: 2,
      tension: 0.3,
      yAxisID: "y",
      data: hourlyPoints.value.map((p) => p.temp),
    },
    {
      type: "bar",
      label: "Rainfall (mm)",
      backgroundColor: "#06b6d4",
      yAxisID: "y1",
      data: hourlyPoints.value.map((p) => p.rain),
    },
  ],
}));

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  scales: {
    y: {
      type: "linear",
      position: "left",
      title: { display: true, text: "Temp (°C)" },
    },
    y1: {
      type: "linear",
      position: "right",
      min: 0,
      grid: { drawOnChartArea: false },
      title: { display: true, text: "Rain (mm)" },
    },
  },
};
</script>

<template>
  <div style="height: 260px; width: 100%; position: relative;">
    <Bar v-if="hourlyPoints.length > 0" :data="chartData" :options="chartOptions" />
  </div>
</template>
