<script setup lang="ts">

import {useSpotStore} from "@/stores/useSpotStore.ts";
import {LMap, LMarker, LTileLayer} from "@vue-leaflet/vue-leaflet";
import { Sun, Navigation, Map as MapIcon } from 'lucide-vue-next';
import * as L from 'leaflet';
import {storeToRefs} from "pinia";
import {watch} from "vue";

const spotStore = useSpotStore();
const { spots,loading } = storeToRefs(spotStore);

const center = [48.2020, -2.9326];
const zoom = 8;

watch(spots, (val) => {
  console.log('spots:', JSON.stringify(val))
}, { immediate: true })

const createSunnyIcon = (isSunny: boolean) => {
  return L.divIcon({
    className: 'custom-icon',
    html: `
      <div class="relative flex items-center justify-center">
        <span class="absolute inline-flex h-full w-full animate-ping rounded-full bg-yellow-400 opacity-75"></span>
        <div class="relative rounded-full bg-gradient-to-br from-yellow-300 to-orange-500 p-2 shadow-lg border-2 border-white">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20"
               viewBox="0 0 24 24" fill="none" stroke="currentColor"
               stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"
               class="text-white">
            <circle cx="12" cy="12" r="4"/><path d="M12 2v2"/><path d="M12 20v2"/>
            <path d="m4.93 4.93 1.41 1.41"/><path d="m17.66 17.66 1.41 1.41"/>
            <path d="M2 12h2"/><path d="M20 12h2"/><path d="m6.34 17.66-1.41 1.41"/>
            <path d="m19.07 4.93-1.41 1.41"/>
          </svg>
        </div>
      </div>
    `,
    iconSize: [38, 38],
    iconAnchor: [19, 19]
  });
};

</script>

<template>
  <div class="h-full w-full p-6 bg-slate-50">
    <div class="h-full w-full rounded-[2.5rem] overflow-hidden shadow-[0_20px_50px_rgba(8,_112,_184,_0.2)] border-8 border-white relative">

      <!-- Overlay : Header de la carte -->
      <div class="absolute top-6 left-12 z-[1000] bg-white/80 backdrop-blur-md p-3 rounded-2xl shadow-sm border border-white/50">
        <h2 class="text-slate-800 font-bold flex items-center gap-2">
          <span class="text-yellow-500">☀️</span> Exploration des spots
        </h2>
      </div>


      <l-map
        ref="map"
        :zoom="zoom"
        :center="center"
        :use-global-leaflet="false"
        style="height: 100%; width: 100%; min-height: 400px;"
      >
        <l-tile-layer
          url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
          layer-type="base"
          name="OpenStreetMap"
        />
        <l-marker
          v-for="spot in spots"
          :key="spot.id"
          :lat-lng="[spot.latitude, spot.longitude]"
          :icon="createSunnyIcon(true)"

        />
      </l-map>
    </div>
  </div>
</template>

<style scoped>

</style>
