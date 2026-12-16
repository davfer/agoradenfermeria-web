<template>
  <v-main>
    <magazine-menu v-if="showingMagazine" :magazine="showingMagazine" :page="page" />
    <router-view/>
  </v-main>
</template>

<script lang="ts" setup>

import MagazineMenu from "@/layouts/default/MagazineMenu.vue";
import {computed, ref} from "vue";
import {useRoute} from "vue-router";

const route = useRoute()
const page = computed(() => {
  const raw = route.query['page']
  if (Array.isArray(raw)) {
    return raw[0] ?? undefined
  }
  return raw ?? undefined
})
const showingMagazine = ref<Magazine>()

// TODO

</script>
