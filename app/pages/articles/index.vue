<template>
  <div class="mx-auto max-w-6xl px-4 py-8 md:px-6">
    <NuxtLink to="/#articles" class="text-sm font-bold text-blue-700">กลับหน้าแรก</NuxtLink>

    <div class="mt-4 flex flex-wrap items-end justify-between gap-4">
      <div>
        <h1 class="text-3xl font-extrabold text-slate-900">บทความทั้งหมด</h1>
        <p class="mt-1 text-sm text-slate-500">อ่านเทคนิค เกร็ดความรู้ และเรื่องที่อัปเดตล่าสุด</p>
      </div>
      <p v-if="!pending && !failed" class="text-sm font-semibold text-slate-400">
        {{ totalLabel }}
      </p>
    </div>

    <label class="mt-6 block">
      <span class="sr-only">ค้นหาบทความ</span>
      <span class="relative block">
        <span class="pointer-events-none absolute inset-y-0 start-4 flex items-center text-slate-400" aria-hidden="true">
          <svg viewBox="0 0 24 24" class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
            <circle cx="11" cy="11" r="7" />
            <path d="m20 20-3.5-3.5" />
          </svg>
        </span>
        <input
          v-model="searchInput"
          type="search"
          name="search"
          placeholder="ค้นหาชื่อหรือคำเกริ่นบทความ..."
          autocomplete="off"
          class="w-full rounded-full border-0 bg-white py-3 pe-4 ps-11 text-sm text-slate-800 shadow-sm ring-1 ring-slate-200 placeholder:text-slate-400 focus:outline-none focus:ring-2 focus:ring-blue-400"
        >
      </span>
    </label>

    <p v-if="failed" class="mt-6 rounded-3xl bg-white p-6 text-sm text-slate-500 ring-1 ring-slate-100">
      โหลดบทความไม่สำเร็จ ลองรีเฟรชหน้าอีกครั้ง
    </p>

    <div v-else-if="pending" class="mt-6 grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
      <div v-for="index in 6" :key="index" class="h-52 animate-pulse rounded-3xl bg-white ring-1 ring-slate-100" />
    </div>

    <div
      v-else-if="!articles.length"
      class="mt-6 flex flex-col items-center gap-3 rounded-3xl bg-white p-10 text-center shadow-sm ring-1 ring-slate-100"
    >
      <span class="flex h-14 w-14 items-center justify-center rounded-2xl bg-blue-50 text-3xl" aria-hidden="true">🔍</span>
      <p class="font-extrabold text-slate-800">{{ searchQuery ? 'ไม่พบบทความที่ตรงกับการค้นหา' : 'ยังไม่มีบทความ' }}</p>
      <p v-if="searchQuery" class="text-sm text-slate-500">ลองเปลี่ยนคำค้น หรือล้างช่องค้นหาเพื่อดูทั้งหมด</p>
      <button
        v-if="searchQuery"
        type="button"
        class="mt-1 rounded-full bg-blue-600 px-5 py-2.5 text-sm font-bold text-white shadow-md shadow-blue-200 transition hover:bg-blue-700"
        @click="clearSearch"
      >
        ล้างการค้นหา
      </button>
    </div>

    <template v-else>
      <div class="mt-6 grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
        <NuxtLink
          v-for="article in featured"
          :key="article.id"
          :to="`/articles/${article.slug}`"
          class="overflow-hidden rounded-3xl bg-white shadow-sm ring-1 ring-slate-100 transition hover:-translate-y-0.5 hover:shadow-md"
        >
          <img
            v-if="article.image_url"
            :src="article.image_url"
            :alt="article.title"
            class="aspect-[16/9] w-full object-cover"
          >
          <div v-else class="flex aspect-[16/9] items-center justify-center bg-gradient-to-br from-sky-50 to-blue-50 text-4xl text-blue-200" aria-hidden="true">
            ✦
          </div>
          <div class="p-4">
            <p v-if="article.published_at" class="text-xs text-slate-400">{{ publishedLabel(article.published_at) }}</p>
            <h2 class="mt-1 font-bold text-slate-800">{{ article.title }}</h2>
            <p v-if="article.excerpt" class="mt-1 line-clamp-2 text-sm text-slate-500">{{ article.excerpt }}</p>
          </div>
        </NuxtLink>
      </div>

      <ul v-if="rest.length" class="mt-4 divide-y divide-slate-100 overflow-hidden rounded-3xl bg-white ring-1 ring-slate-100">
        <li v-for="article in rest" :key="article.id">
          <NuxtLink
            :to="`/articles/${article.slug}`"
            class="flex items-start justify-between gap-3 px-4 py-3.5 transition hover:bg-slate-50 sm:px-5"
          >
            <span class="min-w-0">
              <span class="block font-bold text-slate-800">{{ article.title }}</span>
              <span v-if="article.excerpt" class="mt-0.5 line-clamp-1 block text-sm text-slate-500">{{ article.excerpt }}</span>
            </span>
            <span class="flex shrink-0 items-center gap-2 pt-0.5">
              <span v-if="article.published_at" class="hidden text-xs text-slate-400 sm:inline">{{ publishedLabel(article.published_at) }}</span>
              <LearnIcon name="arrow" class="h-3.5 w-3.5 text-blue-600" />
            </span>
          </NuxtLink>
        </li>
      </ul>
    </template>
  </div>
</template>

<script setup lang="ts">
import type { ArticleSummary } from '@/components/landing/HomeArticleSection.vue'

definePageMeta({ layout: 'landing' })
useHead({ title: 'บทความ | ClickClass Tutor' })

const FEATURED_COUNT = 6
const route = useRoute()
const router = useRouter()
const { fetchAll } = useStorefront()

const searchInput = ref(typeof route.query.search === 'string' ? route.query.search : '')
const searchQuery = ref(searchInput.value.trim())
let searchTimer: ReturnType<typeof setTimeout> | undefined

watch(searchInput, (value) => {
  clearTimeout(searchTimer)
  searchTimer = setTimeout(() => {
    searchQuery.value = value.trim()
  }, 300)
})

watch(searchQuery, async (value) => {
  const nextQuery = { ...route.query }
  if (value) nextQuery.search = value
  else delete nextQuery.search
  await router.replace({ query: nextQuery })
})

watch(() => route.query.search, (value) => {
  const next = typeof value === 'string' ? value : ''
  if (next !== searchInput.value) searchInput.value = next
  searchQuery.value = next.trim()
})

const { data, pending, error } = useLazyAsyncData(
  () => `articles-index-${searchQuery.value}`,
  () => fetchAll<ArticleSummary>('/articles', searchQuery.value ? { search: searchQuery.value } : {}),
  { watch: [searchQuery] },
)

const articles = computed(() => data.value?.data ?? [])
const failed = computed(() => Boolean(error.value))
const total = computed(() => data.value?.meta?.total ?? articles.value.length)
const featured = computed(() => articles.value.slice(0, FEATURED_COUNT))
const rest = computed(() => articles.value.slice(FEATURED_COUNT))

const totalLabel = computed(() => {
  if (searchQuery.value) return `พบ ${total.value.toLocaleString('th-TH')} รายการ`
  return `ทั้งหมด ${total.value.toLocaleString('th-TH')} บทความ`
})

function clearSearch() {
  searchInput.value = ''
  searchQuery.value = ''
}

function publishedLabel(value: string) {
  const date = new Date(value)
  if (Number.isNaN(date.getTime())) return value
  return new Intl.DateTimeFormat('th-TH', { dateStyle: 'medium' }).format(date)
}

onBeforeUnmount(() => clearTimeout(searchTimer))
</script>
