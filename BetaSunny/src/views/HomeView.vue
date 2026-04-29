<script setup lang="ts">
import {onMounted} from "vue";
import {useSpotStore} from "@/stores/useSpotStore.ts";
import {storeToRefs} from "pinia";
import SpotMap from "@/components/organisms/SpotMap.vue";

const spotStore = useSpotStore();

const { spots, loading, error } = storeToRefs(spotStore);

const { fetchSpots } = spotStore;

onMounted(async () => {
  try {
    await fetchSpots();
    console.log("Spots chargés avec succès",spots.value);
  } catch (err) {
    console.error("Échec du chargement initial");
  }
});

</script>

<template>
  <div class="flex flex-col md:flex-row h-[calc(100vh-64px)] w-full overflow-hidden">

    <aside class="w-full md:w-96 bg-slate-50 border-r border-slate-200 flex flex-col shadow-inner">
      <div class="p-4 bg-white border-b border-slate-200 space-y-3">
        <div class="h-10 bg-slate-100 rounded-lg animate-pulse"></div> <div class="flex gap-2">
        <div class="h-8 w-20 bg-slate-100 rounded-full animate-pulse"></div> <div class="h-8 w-20 bg-slate-100 rounded-full animate-pulse"></div>
      </div>
      </div>

      <div class="flex-1 overflow-y-auto p-4 space-y-4">
        <h2 class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Spots à proximité</h2>

        <div v-for="i in 5" :key="i" class="p-4 bg-white rounded-xl border border-slate-200 shadow-sm hover:border-blue-300 transition-colors cursor-pointer">
          <div class="h-4 w-3/4 bg-slate-200 rounded mb-2"></div>
          <div class="h-3 w-1/2 bg-slate-100 rounded"></div>
        </div>
      </div>
    </aside>

   <SpotMap />

  </div>
</template>

<style scoped>

</style>
