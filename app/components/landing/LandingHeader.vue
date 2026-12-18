<template>
  <header class="sticky top-0 z-30 border-b border-blue-100 bg-white/90 backdrop-blur">
    <div class="mx-auto max-w-6xl px-4 md:px-6">
      <div class="flex h-16 items-center gap-2 md:gap-3">
        <HeaderLogo image-class="h-9 w-auto sm:h-11" />

        <nav class="ms-1 hidden items-center gap-1 font-google-sans xl:flex">
          <NuxtLink v-for="item in links" :key="item.to" :to="item.to"
            class="inline-flex items-center gap-1.5 whitespace-nowrap rounded-full py-1 pe-3 ps-1 text-sm font-semibold transition"
            :class="[
              item.to === '/demo'
                ? (isActive(item.to) ? 'demo-nav demo-nav--active' : 'demo-nav')
                : (isActive(item.to) ? 'bg-blue-50 text-blue-700' : 'text-slate-600 hover:bg-slate-50'),
            ]">
            <span class="relative flex h-7 w-7 items-center justify-center rounded-full" :class="item.chip">
              <span v-if="item.to === '/demo'" class="demo-nav__ping absolute inset-0 rounded-full bg-violet-400/40"
                aria-hidden="true" />
              <LearnIcon :name="item.icon" class="relative h-4 w-4"
                :class="item.to === '/demo' ? 'demo-nav__icon' : ''" />
            </span>
            <span :class="item.to === '/demo' ? 'demo-nav__label' : ''">{{ item.label }}</span>
          </NuxtLink>
        </nav>

        <div class="ms-auto flex shrink-0 items-center gap-1 sm:gap-2">
          <NuxtLink to="/cart"
            class="inline-flex items-center gap-1.5 whitespace-nowrap rounded-full px-2.5 py-2 text-sm font-semibold text-blue-700 transition hover:bg-blue-50 sm:px-3"
            aria-label="รายการที่เลือก">
            <LearnIcon name="cart" class="h-4 w-4" />
            <span class="hidden sm:inline">รายการที่เลือก</span>
            <span v-if="count"
              class="inline-flex h-5 min-w-5 items-center justify-center rounded-full bg-orange-500 px-1 text-xs text-white">{{
                count }}</span>
          </NuxtLink>
          <template v-if="loggedIn">
            <div class="relative" v-click-outside="closeClassroom">
              <button type="button"
                class="inline-flex items-center gap-1.5 whitespace-nowrap rounded-full bg-blue-600 px-3 py-2 text-sm font-semibold text-white shadow-sm shadow-blue-200 transition hover:-translate-y-0.5 hover:bg-blue-700 sm:px-4"
                :aria-expanded="classroomOpen" aria-haspopup="menu" @click="toggleClassroom">
                <LearnIcon name="classroom" class="h-4 w-4" />
                <span class="hidden sm:inline">เข้าห้องเรียน</span>
                <span v-if="classroom.items.length"
                  class="inline-flex h-5 min-w-5 items-center justify-center rounded-full bg-white px-1 text-xs text-blue-700">{{
                    classroom.items.length }}</span>
              </button>
              <div v-if="classroomOpen"
                class="absolute end-0 top-full z-40 mt-2 w-72 max-w-[calc(100vw-2rem)] rounded-2xl bg-white p-2 shadow-lg ring-1 ring-slate-100"
                role="menu">
                <p class="px-3 py-2 text-xs font-semibold text-slate-400">สิทธิ์เรียนทั้งหมด</p>
                <p v-if="!classroom.items.length" class="px-3 py-2 text-sm text-slate-500">ยังไม่มีสิทธิ์เรียน</p>
                <div v-else class="max-h-80 overflow-y-auto">
                  <button v-for="item in classroom.items" :key="`${item.kind}-${item.id}`" type="button" role="menuitem"
                    class="flex w-full items-center gap-2 rounded-xl px-3 py-2 text-start text-sm font-semibold text-slate-700 hover:bg-blue-50 hover:text-blue-700"
                    @click="openClassroom(item.to)">
                    <span
                      class="flex h-10 w-14 shrink-0 items-center justify-center overflow-hidden rounded-lg bg-slate-100 text-slate-500">
                      <img v-if="item.thumbnail_url" :src="item.thumbnail_url" alt=""
                        class="h-full w-full object-cover">
                      <LearnIcon v-else :name="item.kind === 'exam' ? 'exam' : 'course'" class="h-4 w-4" />
                    </span>
                    <span class="min-w-0 flex-1">
                      <span class="block truncate">{{ item.name }}</span>
                      <span class="block text-xs font-medium text-slate-400">
                        {{ item.kindLabel }}{{ item.expires_at ? ` · ถึง ${formatThaiDate(item.expires_at)}` : '' }}
                      </span>
                    </span>
                  </button>
                </div>
                <button type="button" role="menuitem"
                  class="mt-1 flex w-full items-center gap-2 rounded-xl px-3 py-2 text-sm font-bold text-blue-700 hover:bg-blue-50"
                  @click="openClassroom('/home')">
                  <LearnIcon name="classroom" class="h-4 w-4" />
                  ดูห้องเรียนทั้งหมด
                </button>
              </div>
            </div>
            <div class="relative" v-click-outside="closeAccount">
              <button type="button"
                class="inline-flex items-center gap-1.5 whitespace-nowrap rounded-full py-1 pe-2 ps-1 text-sm font-semibold transition"
                :class="accountOpen || isActive('/profile') ? 'bg-blue-50 text-violet-700' : 'text-slate-600 hover:bg-slate-50'"
                :aria-expanded="accountOpen" aria-haspopup="menu" aria-label="โปรไฟล์"
                @click="accountOpen = !accountOpen; if (accountOpen) classroomOpen = false">
                <span
                  class="flex h-7 w-7 items-center justify-center overflow-hidden rounded-full bg-violet-100 text-violet-600">
                  <img v-if="user?.avatar_url" :src="user.avatar_url" alt="" class="h-full w-full object-cover">
                  <LearnIcon v-else name="profile" class="h-4 w-4" />
                </span>
                <span class="hidden sm:inline">โปรไฟล์</span>
                <svg viewBox="0 0 20 20" class="h-4 w-4 transition" :class="accountOpen ? 'rotate-180' : ''" fill="none"
                  stroke="currentColor" stroke-width="1.8" aria-hidden="true">
                  <path d="m5 8 5 5 5-5" stroke-linecap="round" stroke-linejoin="round" />
                </svg>
              </button>
              <div v-if="accountOpen"
                class="absolute end-0 top-full z-40 mt-2 w-52 rounded-2xl bg-white p-2 shadow-lg ring-1 ring-slate-100"
                role="menu">
                <p v-if="user?.name" class="truncate px-3 py-2 text-xs font-semibold text-slate-400">{{ user.name }}</p>
                <button type="button" role="menuitem"
                  class="flex w-full items-center gap-2 rounded-xl px-3 py-2 text-sm font-semibold text-slate-700 hover:bg-violet-50 hover:text-violet-700"
                  @click="openClassroom('/home')">
                  <LearnIcon name="profile" class="h-4 w-4" />
                  โปรไฟล์
                </button>
                <button type="button" role="menuitem"
                  class="flex w-full items-center gap-2 rounded-xl px-3 py-2 text-sm font-semibold text-rose-600 hover:bg-rose-50 disabled:opacity-60"
                  :disabled="signingOut" @click="signOut">
                  <LearnIcon name="logout" class="h-4 w-4" />
                  {{ signingOut ? 'กำลังออกจากระบบ...' : 'ออกจากระบบ' }}
                </button>
              </div>
            </div>
          </template>
          <template v-else>
            <NuxtLink to="/signin"
              class="inline-flex items-center gap-1.5 whitespace-nowrap rounded-full px-2.5 py-2 text-sm font-semibold text-blue-700 transition hover:bg-blue-50 sm:px-3">
              <LearnIcon name="login" class="h-4 w-4" />
              เข้าสู่ระบบ
            </NuxtLink>
            <NuxtLink to="/signup"
              class="hidden items-center gap-1.5 whitespace-nowrap rounded-full bg-orange-500 px-3 py-2 text-sm font-semibold text-white shadow-sm shadow-orange-200 transition hover:-translate-y-0.5 hover:bg-orange-600 sm:inline-flex sm:px-4">
              <LearnIcon name="signup" class="h-4 w-4" />
              สมัครสมาชิก
            </NuxtLink>
          </template>
        </div>
      </div>

      <nav
        class="flex gap-2 overflow-x-auto pb-3 font-google-sans [scrollbar-width:none] xl:hidden [&::-webkit-scrollbar]:hidden">
        <NuxtLink v-for="item in links" :key="item.to" :to="item.to"
          class="inline-flex shrink-0 items-center gap-1.5 rounded-full py-1 pe-3 ps-1 text-sm font-semibold transition"
          :class="[
            item.to === '/demo'
              ? (isActive(item.to) ? 'demo-nav demo-nav--active' : 'demo-nav')
              : (isActive(item.to) ? 'bg-blue-50 text-blue-700' : 'text-slate-600 hover:bg-slate-50'),
          ]">
          <span class="relative flex h-7 w-7 items-center justify-center rounded-full" :class="item.chip">
            <span v-if="item.to === '/demo'" class="demo-nav__ping absolute inset-0 rounded-full bg-violet-400/40"
              aria-hidden="true" />
            <LearnIcon :name="item.icon" class="relative h-4 w-4"
              :class="item.to === '/demo' ? 'demo-nav__icon' : ''" />
          </span>
          <span :class="item.to === '/demo' ? 'demo-nav__label' : ''">{{ item.label }}</span>
        </NuxtLink>
      </nav>
    </div>
  </header>
</template>

<script setup lang="ts">
import vClickOutside from '@/directives/v-click-outside'

const { loggedIn, user, classroom, fetchUser, logout } = useAuth()
const { count } = useCart()
const route = useRoute()
const accountOpen = ref(false)
const classroomOpen = ref(false)
const signingOut = ref(false)

function closeAccount() {
  accountOpen.value = false
}

function closeClassroom() {
  classroomOpen.value = false
}

function toggleClassroom() {
  classroomOpen.value = !classroomOpen.value
  if (classroomOpen.value) {
    accountOpen.value = false
    fetchUser()
  }
}

async function openClassroom(path: string) {
  classroomOpen.value = false
  await navigateTo(path)
}

async function openProfile() {
  accountOpen.value = false
  await navigateTo('/profile')
}

watch(() => route.fullPath, () => {
  closeAccount()
  closeClassroom()
})

async function signOut() {
  if (signingOut.value) return
  signingOut.value = true
  try {
    await logout()
  }
  finally {
    signingOut.value = false
  }
}

const links = [
  { label: 'หน้าแรก', to: '/', icon: 'home' as const, chip: 'bg-sky-100 text-sky-600' },
  { label: 'คอร์สเรียน', to: '/courses', icon: 'course' as const, chip: 'bg-blue-100 text-blue-600' },
  { label: 'ข้อสอบ', to: '/exams', icon: 'exam' as const, chip: 'bg-amber-100 text-amber-600' },
  { label: 'หนังสือ', to: '/books', icon: 'book' as const, chip: 'bg-orange-100 text-orange-600' },
  { label: 'ติดต่อเรา', to: '/contact', icon: 'contact' as const, chip: 'bg-emerald-100 text-emerald-600' },
  { label: 'ทดลองเรียน', to: '/demo', icon: 'play' as const, chip: 'bg-purple-100 text-purple-600' },
]

function isActive(path: string) {
  if (path === '/') return route.path === '/'
  return route.path === path || route.path.startsWith(`${path}/`)
}
</script>

<style scoped>
.demo-nav {
  background: linear-gradient(135deg, #f5f3ff 0%, #ede9fe 45%, #fae8ff 100%);
  color: #6d28d9;
  box-shadow: 0 0 0 1px rgb(196 181 253 / 55%), 0 4px 14px -6px rgb(139 92 246 / 45%);
  animation: demo-nav-glow 2.8s ease-in-out infinite;
}

.demo-nav:hover {
  background: linear-gradient(135deg, #ede9fe 0%, #ddd6fe 45%, #f5d0fe 100%);
  color: #5b21b6;
}

.demo-nav--active {
  background: linear-gradient(135deg, #ddd6fe 0%, #c4b5fd 50%, #e9d5ff 100%);
  color: #5b21b6;
  box-shadow: 0 0 0 1px rgb(167 139 250 / 70%), 0 6px 18px -6px rgb(124 58 237 / 50%);
}

.demo-nav__icon {
  animation: demo-nav-bounce 2.4s ease-in-out infinite;
}

.demo-nav__label {
  animation: demo-nav-shimmer 3.2s ease-in-out infinite;
  background: linear-gradient(90deg, #6d28d9 0%, #a855f7 40%, #db2777 55%, #6d28d9 100%);
  background-size: 200% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.demo-nav__ping {
  animation: demo-nav-ping 2s cubic-bezier(0, 0, 0.2, 1) infinite;
}

@keyframes demo-nav-glow {

  0%,
  100% {
    box-shadow: 0 0 0 1px rgb(196 181 253 / 55%), 0 4px 14px -6px rgb(139 92 246 / 45%);
    transform: translateY(0);
  }

  50% {
    box-shadow: 0 0 0 2px rgb(167 139 250 / 75%), 0 8px 22px -4px rgb(124 58 237 / 55%);
    transform: translateY(-1px);
  }
}

@keyframes demo-nav-bounce {

  0%,
  65%,
  100% {
    transform: translateY(0) scale(1);
  }

  70% {
    transform: translateY(-2px) scale(1.12);
  }

  78% {
    transform: translateY(1px) scale(0.96);
  }

  86% {
    transform: translateY(-1px) scale(1.06);
  }

  93% {
    transform: translateY(0) scale(1);
  }
}

@keyframes demo-nav-shimmer {

  0%,
  100% {
    background-position: 0% 50%;
  }

  50% {
    background-position: 100% 50%;
  }
}

@keyframes demo-nav-ping {
  0% {
    transform: scale(1);
    opacity: 0.65;
  }

  75%,
  100% {
    transform: scale(1.85);
    opacity: 0;
  }
}

@media (prefers-reduced-motion: reduce) {

  .demo-nav,
  .demo-nav__icon,
  .demo-nav__label,
  .demo-nav__ping {
    animation: none;
  }

  .demo-nav__label {
    color: #6d28d9;
    background: none;
    -webkit-background-clip: unset;
    background-clip: unset;
  }
}
</style>
