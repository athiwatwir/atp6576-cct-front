# atp6576-cct-front

Nuxt 4 SPA (`ssr: false`) + Tailwind CSS v4 — เว็บนักเรียน ClickClass Tutor  
Backend คู่: `atp6576-cct-back` · API: [`docs/student-api.md`](docs/student-api.md)

Layouts: `landing` (สาธารณะ) · `default` · `learn` (ห้องเรียน)

## Setup

```bash
npm install
cp .env.example .env   # Windows: copy .env.example .env
npm run dev            # http://localhost:3000
```

| ตัวแปร | หมายเหตุ |
| --- | --- |
| `NUXT_PUBLIC_API_BASE` | เช่น `http://127.0.0.1:8000/api/v1` |
| `NUXT_PUBLIC_API_KEY` | ตรงกับ `STOREFRONT_API_KEY` ฝั่ง Laravel |
| `NUXT_PUBLIC_BANK_*` | ข้อมูลบัญชีโอน (ถ้าใช้) |

Scripts: `dev` · `build` · `preview` · `generate`
