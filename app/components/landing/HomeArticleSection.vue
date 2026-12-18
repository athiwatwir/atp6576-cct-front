<template>
  <section v-if="pending || articles.length || failed" id="articles" class="mx-auto max-w-6xl px-4 pb-12 md:px-6">
    <div class="flex flex-wrap items-end justify-between gap-3">
      <div>
        <h2 class="text-3xl font-extrabold text-slate-900">บทความ</h2>
        <p class="mt-1 text-sm text-slate-500">เรื่องที่เผยแพร่ล่าสุด</p>
      </div>
      <NuxtLink
        to="/articles"
        class="inline-flex shrink-0 items-center gap-1.5 rounded-full bg-blue-50 px-4 py-2 text-sm font-bold text-blue-700 transition hover:bg-blue-100 hover:text-blue-800"
      >
        บทความทั้งหมด
        <LearnIcon name="arrow" class="h-3.5 w-3.5" />
      </NuxtLink>
    </div>

    <p v-if="failed" class="mt-4 rounded-3xl bg-white p-6 text-sm text-slate-500 ring-1 ring-slate-100">
      โหลดบทความไม่สำเร็จ
    </p>

    <div v-else-if="pending" class="mt-4 grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
      <div v-for="index in 6" :key="index" class="h-40 animate-pulse rounded-3xl bg-white ring-1 ring-slate-100" />
    </div>

    <template v-else>
      <div class="mt-4 grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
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
            <h3 class="mt-1 font-bold text-slate-800">{{ article.title }}</h3>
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
  </section>
</template>

<script setup lang="ts">
export interface ArticleSummary {
  id: number
  slug: string
  title: string
  excerpt: string | null
  image_url: string | null
  published_at?: string | null
}

const FEATURED_COUNT = 6
const LIST_COUNT = 5

const props = defineProps<{
  articles: ArticleSummary[]
  pending?: boolean
  failed?: boolean
}>()

const featured = computed(() => props.articles.slice(0, FEATURED_COUNT))
const rest = computed(() => props.articles.slice(FEATURED_COUNT, FEATURED_COUNT + LIST_COUNT))

function publishedLabel(value: string) {
  const date = new Date(value)
  if (Number.isNaN(date.getTime())) return value
  return new Intl.DateTimeFormat('th-TH', { dateStyle: 'medium' }).format(date)
}
</script>
