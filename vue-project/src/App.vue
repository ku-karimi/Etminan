<template>
  <v-app style="color: #94b4c1">
    <v-main class="w-100">
      <!-- Header -->
      <v-container
        fluid
        style="background: #332d56;z-index: 3;"
        class="w-100 d-flex justify-space-between align-center position-fixed elevation-22"
      >
        <div>
          <v-img
            src="./src/Screenshot_2025-08-30_222055-removebg-preview.png"
            style="height: 200px; width: 200px"
          ></v-img>
        </div>
        <div>
          <v-chip
            class="text-h4 h-25 mb-4 pl-15 elevation-10"
            style="display: block"
          >
            : تاریخ امروز
          </v-chip>
          <v-chip
            class="text-h4 h-25 border-solid border-lg pa-6 elevation-17"
            variant="text"
          >
            <v-icon size="">mdi-calendar</v-icon>
            {{ todayFa }}</v-chip
          >
        </div>
        <div>
          <v-chip
            class="text-h4 h-25 mb-4 pl-15 elevation-10"
            style="display: block"
          >
            : زمان جاری</v-chip
          >
          <v-chip
            class="text-h4 h-25 border-solid border-lg pa-6 elevation-17"
            variant="text"
          >
            <v-icon size="">mdi-clock-outline</v-icon>

            {{ currentTime }}</v-chip
          >
        </div>
      </v-container>
      <!-- Tabel -->
<v-container fluid class="position-relative w-100 ma-0 pa-0" style="top: 240px;">
  <v-table v-for="(item, index) in desserts" :key="index">
    <template v-for="(row, num) in item.rows" :key="num">
      <thead>
        <tr>
          <th class="text-left text-h6" style="background: #1A237E; color: #E8EAF6;">
            {{ row.title }}
          </th>
          <th class="text-left text-h6" style="background: #1A237E; color: #E8EAF6;">
            قیمت روز
          </th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(product, count) in row.products" :key="count">
          <td class="text-subtitle-1" style="background: #90CAF9; color: #000;">
            {{ product.name }}
          </td>
          <td class="text-subtitle-1" style="background: #90CAF9; color: #000;">
            {{ product.unit }} {{ product.price }}
          </td>
        </tr>
      </tbody>
    </template>
  </v-table>
</v-container>

    </v-main>
  </v-app>
</template>

<script setup>
import axios from "axios";
import { useTheme } from "vuetify";
import { ref, onMounted, onUnmounted, computed } from "vue";
const theme = useTheme();
const change = ref(false);
const messages = computed(() => {
  return change.value ? ["Message"] : undefined;
});
const todayFa = new Intl.DateTimeFormat("fa-IR-u-ca-persian", {
  dateStyle: "short",
}).format(new Date());

const currentTime = ref("");

function updateTime() {
  currentTime.value = new Intl.DateTimeFormat("fa-IR-u-ca-persian", {
    hour: "2-digit",
    minute: "2-digit",
    second: "2-digit",
  }).format(new Date());
}

let timer = onMounted(() => {
  updateTime();
  timer = setInterval(updateTime, 1000);
});

onUnmounted(() => clearInterval(timer));

const desserts = ref([]);
let loading = ref(false);

function fetchData() {
  loading.value = true;
  axios
    .get("https://etboard.etbeef.ir/api/screens/1")
    .then((response) => {
      desserts.value = response.data;
    })
    .catch((error) => {
      console.error(error);
    })
    .finally(() => {
      loading.value = false;
    });
}

onMounted(() => {
  fetchData();
});
</script>