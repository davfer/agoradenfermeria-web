<template>
  <v-container>
    <div class="d-flex justify-space-between pa-4 align-center">
      <div>{{ $t('search.results', result?.total ?? 0) }}</div>
      <div>
        {{ $t('search.search_by') }}
        <v-btn-toggle
          v-model="filter"
          group
          density="compact"
          color="secondary"
        >
          <v-btn size="small" value="">
            {{ $t('search.all') }}
          </v-btn>

          <v-btn size="small" value="keywords">
            {{ $t('search.keywords') }}
          </v-btn>

          <v-btn size="small" value="articles">
            {{ $t('search.article') }}
          </v-btn>

          <v-btn size="small" value="authors">
            {{ $t('search.author') }}
          </v-btn>


        </v-btn-toggle>
      </div>
      <div>
        {{ $t('search.order_by') }}
        <v-btn-toggle
          v-model="order"
          color="secondary"
          group
          density="compact"
        >
          <v-btn size="small" value="">
            {{ $t('search.relevance') }}
          </v-btn>

          <v-btn size="small" value="recent">
            {{ $t('search.recent') }}
          </v-btn>

          <v-btn size="small" value="title">
            {{ $t('search.title') }}
          </v-btn>
        </v-btn-toggle>
      </div>
    </div>

    <v-divider/>

    <div>
      <search-item @keyword="(k) => query = k" v-for="r in result?.result" :key="r.id" :result="r"
                   :query="query || ''"/>
    </div>

    <div class="text-center my-10">
      <v-pagination v-model="page" :length="Math.ceil((result?.total ?? 0) / 10)"></v-pagination>
    </div>
  </v-container>

</template>
<script lang="ts" setup>

import {onMounted, ref, watch} from "vue";
import {useRoute, useRouter} from "vue-router";
import {useFetcher} from "@/lib/fetcher";
import {SearchResults} from "@/models/Search";
import SearchItem from "@/components/SearchItem.vue";

const result = ref<SearchResults>()
const loading = ref(false)

const fetcher = useFetcher()
const route = useRoute()
const router = useRouter()
const page = ref<number>()
const query = ref<string>()
const order = ref<string>('')
const filter = ref<string>('')
onMounted(() => {
  console.log("Search page: ", route.query)
  const rawQuery = route.query.q
  query.value = Array.isArray(rawQuery) ? (rawQuery[0] ?? '') : (rawQuery ?? '')
  const rawPage = Array.isArray(route.query.p) ? route.query.p[0] : route.query.p
  const initialPage = rawPage ? Number(rawPage) || undefined : undefined
  page.value = initialPage
  fetchSearch(query.value, initialPage, filter.value, order.value)
})

watch(page, p => {
  fetchSearch(query.value ?? '', p, filter.value, order.value)
})

watch(filter, () => {
  fetchSearch(query.value ?? '', page.value, filter.value, order.value)
})

watch(order, () => {
  fetchSearch(query.value ?? '', page.value, filter.value, order.value)
})

watch(query, q => {
  router.push({path: '/search', query: {q}})
  page.value = 1
  filter.value = ''
  order.value = ''
  fetchSearch(q ?? '', page.value, filter.value, order.value)
})

const fetchSearch = async (query: string, page: number | undefined, filter: string, order: string) => {
  loading.value = true
  const params = new URLSearchParams()
  params.append('q', query)
  if (page) {
    params.append('p', page.toString())
  }
  if (filter) {
    params.append('filter', filter)
  }
  if (order) {
    params.append('order', order)
  }

  const res = await fetcher.get(`search?${params.toString()}`)
  result.value = res.data as SearchResults
  loading.value = false
  console.log("Search results: ", result.value)
}
</script>
