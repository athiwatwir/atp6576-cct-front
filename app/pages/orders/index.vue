<template>
  <section class="mx-auto max-w-3xl px-4 py-8 md:px-6">
    <div class="flex flex-wrap items-end justify-between gap-3">
      <div>
        <h1 class="text-3xl font-extrabold text-slate-900">ประวัติการสั่งซื้อ</h1>
        <p class="mt-1 text-sm text-slate-500">ดูสถานะและรายละเอียดคำสั่งซื้อคอร์ส ข้อสอบ และหนังสือทั้งหมด</p>
      </div>
      <p v-if="!pending && !errorMessage" class="text-sm font-semibold text-slate-400">
        {{ filtered.length.toLocaleString('th-TH') }} รายการ
      </p>
    </div>

    <div class="mt-5 flex flex-wrap gap-2">
      <button
        v-for="tab in tabs"
        :key="tab.key"
        type="button"
        class="rounded-full px-4 py-2 text-sm font-bold transition"
        :class="kind === tab.key ? 'bg-blue-600 text-white shadow-sm shadow-blue-200' : 'bg-white text-slate-600 ring-1 ring-slate-200 hover:bg-slate-50'"
        @click="kind = tab.key"
      >
        {{ tab.label }}
      </button>
    </div>

    <PageLoading v-if="pending" message="กำลังโหลดประวัติการสั่งซื้อ..." />
    <p v-else-if="errorMessage" class="mt-4 rounded-3xl bg-white p-6 text-sm text-rose-600 ring-1 ring-slate-100">{{ errorMessage }}</p>
    <p v-else-if="filtered.length === 0" class="mt-4 rounded-3xl bg-white p-6 text-center text-sm text-slate-500 ring-1 ring-slate-100">
      {{ emptyLabel }}
    </p>

    <ul v-else class="mt-4 space-y-3">
      <li v-for="order in filtered" :key="order.id">
        <NuxtLink
          :to="`/orders/${order.id}`"
          class="block rounded-3xl bg-white p-4 shadow-sm ring-1 ring-slate-100 transition hover:-translate-y-0.5 hover:shadow-md hover:ring-blue-200 sm:p-5"
        >
          <div class="flex flex-wrap items-start justify-between gap-3">
            <div class="min-w-0">
              <div class="flex flex-wrap items-center gap-2">
                <span class="font-extrabold text-slate-900">{{ order.order_no }}</span>
                <span class="rounded-full px-2.5 py-0.5 text-xs font-bold" :class="kindChip(order)">{{ kindLabel(order) }}</span>
                <span class="rounded-full px-2.5 py-0.5 text-xs font-bold" :class="statusChip(order)">
                  {{ order.is_gift ? 'ของแถม' : order.payment_status_label }}
                </span>
              </div>
              <p v-if="order.created_at" class="mt-1 text-xs text-slate-400">สั่งเมื่อ {{ dateTime(order.created_at) }}</p>
            </div>
            <div class="text-end">
              <p v-if="order.is_gift" class="text-sm font-extrabold text-amber-600">ฟรี</p>
              <p v-else class="text-base font-extrabold text-blue-700">{{ formatBaht(order.total) }}</p>
              <p v-if="order.payment?.method_label && !order.is_gift" class="mt-0.5 text-xs text-slate-400">{{ order.payment.method_label }}</p>
            </div>
          </div>

          <ul class="mt-3 space-y-2 border-t border-slate-100 pt-3">
            <li v-for="item in order.items.slice(0, 3)" :key="`${item.type}-${item.id}`" class="flex items-center gap-3">
              <span class="flex h-12 w-16 shrink-0 items-center justify-center overflow-hidden rounded-xl bg-sky-50 ring-1 ring-slate-100">
                <img v-if="item.thumbnail_url" :src="item.thumbnail_url" :alt="item.name" class="h-full w-full object-cover">
                <span v-else class="text-lg" aria-hidden="true">{{ itemEmoji(item.type) }}</span>
              </span>
              <span class="min-w-0 flex-1">
                <span class="block truncate text-sm font-bold text-slate-800">{{ item.name }}</span>
                <span class="block text-xs text-slate-400">
                  {{ itemTypeLabel(item.type) }} · จำนวน {{ item.quantity }}
                  <template v-if="item.plan"> · {{ planDurationLabel(item.plan) }}</template>
                </span>
              </span>
              <span class="shrink-0 text-sm font-semibold text-slate-700">{{ formatBaht(item.total_price) }}</span>
            </li>
          </ul>
          <p v-if="order.items.length > 3" class="mt-2 text-xs font-semibold text-slate-400">
            และอีก {{ order.items.length - 3 }} รายการ
          </p>

          <div class="mt-3 flex flex-wrap items-center justify-between gap-2">
            <p v-if="order.shipping?.status_label" class="text-xs font-semibold text-slate-500">
              จัดส่ง: {{ order.shipping.status_label }}
              <template v-if="order.shipping.tracking_number"> · {{ order.shipping.tracking_number }}</template>
            </p>
            <span class="ms-auto inline-flex items-center gap-1 text-sm font-bold text-blue-700">
              ดูรายละเอียด
              <LearnIcon name="arrow" class="h-3.5 w-3.5" />
            </span>
          </div>
        </NuxtLink>
      </li>
    </ul>
  </section>
</template>

<script setup lang="ts">
import { planDurationLabel, type AppliedCoupon } from '@/composables/useCart'

definePageMeta({ layout: 'learn' })
useHead({ title: 'ประวัติการสั่งซื้อ | ClickClass Tutor' })

type OrderKind = 'all' | 'enrollment' | 'book'

interface OrderItem {
  type: string
  id: number
  name: string
  thumbnail_url?: string | null
  quantity: number
  total_price: number
  plan?: { id: number | null, name: string, duration_days: number | null } | null
}

interface OrderSummary {
  id: number
  order_no: string
  kind: 'book' | 'enrollment'
  total: number
  payment_status: string
  payment_status_label: string
  created_at?: string | null
  paid_at?: string | null
  is_gift?: boolean
  coupon?: AppliedCoupon | null
  items: OrderItem[]
  payment?: {
    method_label?: string | null
  } | null
  shipping?: {
    status_label?: string | null
    tracking_number?: string | null
  } | null
}

const tabs: { key: OrderKind, label: string }[] = [
  { key: 'all', label: 'ทั้งหมด' },
  { key: 'enrollment', label: 'คอร์ส / ข้อสอบ' },
  { key: 'book', label: 'หนังสือ' },
]

const { fetchAll } = useStorefront()
const route = useRoute()
const router = useRouter()

const kind = ref<OrderKind>(
  route.query.kind === 'book' || route.query.kind === 'enrollment' ? route.query.kind : 'all',
)

const orders = ref<OrderSummary[]>([])
const pending = ref(true)
const errorMessage = ref('')

const filtered = computed(() => {
  if (kind.value === 'all') return orders.value
  return orders.value.filter(order => order.kind === kind.value)
})

const emptyLabel = computed(() => {
  if (kind.value === 'book') return 'ยังไม่มีคำสั่งซื้อหนังสือ'
  if (kind.value === 'enrollment') return 'ยังไม่มีคำสั่งซื้อคอร์สหรือข้อสอบ'
  return 'ยังไม่มีคำสั่งซื้อ'
})

watch(kind, async (value) => {
  const query = value === 'all' ? {} : { kind: value }
  await router.replace({ query })
})

function kindLabel(order: OrderSummary) {
  if (order.is_gift) return 'หนังสือแถม'
  return order.kind === 'book' ? 'หนังสือ' : 'คอร์ส / ข้อสอบ'
}

function kindChip(order: OrderSummary) {
  if (order.is_gift) return 'bg-amber-100 text-amber-700'
  return order.kind === 'book' ? 'bg-orange-100 text-orange-700' : 'bg-sky-100 text-sky-700'
}

function statusChip(order: OrderSummary) {
  if (order.is_gift) return 'bg-amber-50 text-amber-700'
  const status = order.payment_status
  if (status === 'paid') return 'bg-emerald-100 text-emerald-700'
  if (status === 'awaiting_verification') return 'bg-amber-100 text-amber-700'
  if (status === 'failed' || status === 'refunded') return 'bg-rose-100 text-rose-700'
  return 'bg-blue-100 text-blue-700'
}

function itemTypeLabel(type: string) {
  if (type === 'book') return 'หนังสือ'
  if (type === 'exam') return 'ข้อสอบ'
  if (type === 'curriculum') return 'หลักสูตร'
  return 'คอร์สเรียน'
}

function itemEmoji(type: string) {
  if (type === 'book') return '📚'
  if (type === 'exam') return '📝'
  return '📘'
}

function dateTime(value: string) {
  return new Intl.DateTimeFormat('th-TH', { dateStyle: 'medium', timeStyle: 'short' }).format(new Date(value))
}

try {
  const response = await fetchAll<OrderSummary>('/orders')
  orders.value = response.data ?? []
}
catch (error: unknown) {
  errorMessage.value = apiErrorMessage(error, 'โหลดประวัติไม่สำเร็จ')
}
finally {
  pending.value = false
}
</script>
