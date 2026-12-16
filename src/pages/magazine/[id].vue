<template>
  <v-container v-if="magazine" class="pa-0" fluid style="    height: 100%;position:relative;">
    <Pdf v-if="magazine.magazine_format === 'pdf'" :magazine="magazine" :page="pdfPage"/>
    <Html v-else :magazine="magazine" :page="pageParam"/>
  </v-container>
</template>
<script lang="ts" setup>

import {computed, onMounted, ref} from "vue";
import {useRoute, useRouter} from "vue-router";
import {useMagazineStore} from "@/store/magazine";
import Pdf from "@/components/Pdf.vue";
import Html from "@/components/Html.vue";

const route = useRoute()
const router = useRouter()
const magazineStore = useMagazineStore()

const pageParam = computed(() => {
  const raw = route.query['page']
  if (Array.isArray(raw)) {
    return raw[0] ?? undefined
  }
  return raw ?? undefined
})

const pdfPage = computed(() => {
  const parsed = Number(pageParam.value)
  return Number.isFinite(parsed) && parsed > 0 ? parsed : 1
})

const magazine = ref<Magazine>()

onMounted(async () => {
  const mid = parseInt(router.currentRoute.value.params['id'] as string)
  magazine.value = await magazineStore.getMagazine(mid)
})

</script>
