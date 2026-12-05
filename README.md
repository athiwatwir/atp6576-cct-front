# Click Class Tutor — Front

เว็บหน้าร้านและห้องเรียนของนักเรียน [Click Class Tutor](https://clickclasstutor.com)  
Repo: `atp6576-cct-front`

คู่กับ Laravel backend ที่ `atp6576-cct-back` เอกสารสัญญา API อยู่ที่ [`docs/student-api.md`](docs/student-api.md) — ถ้าพฤติกรรม API เปลี่ยน ให้อัปเดตไฟล์นี้ให้ตรง response จริง

## Stack

| Layer | Choice |
| --- | --- |
| Framework | Nuxt 4 (SPA, `ssr: false`) |
| UI | Vue 3 + Tailwind CSS v4 |
| Auth | Cookie `student_token` + Student API (Sanctum) |
| API docs | `docs/student-api.md` |

## Layouts

| Layout | ใช้กับ |
| --- | --- |
| `landing` | หน้าสาธารณะ เช่น หน้าแรก คอร์ส ข้อสอบ หนังสือ ตะกร้า เข้าสู่ระบบ |
| `default` | หน้าทั่วไปหลังเข้าสู่ระบบ (เช่น โปรไฟล์ ตามที่กำหนดในเพจ) |
| `learn` | ห้องเรียน / เรียนคอร์ส / ทำข้อสอบ |

## Setup

ต้องมี Node.js 18+ และ backend ที่รันอยู่ (ค่าเริ่มต้น `http://127.0.0.1:8000`)

```bash
npm install
cp .env.example .env
# Windows: copy .env.example .env
```

เติมค่าใน `.env` ให้ตรง backend:

| ตัวแปร | ความหมาย |
| --- | --- |
| `NUXT_PUBLIC_API_BASE` | ฐาน URL ของ Student API เช่น `http://127.0.0.1:8000/api/v1` |
| `NUXT_PUBLIC_API_KEY` | ต้องตรงกับ `STOREFRONT_API_KEY` ใน Laravel |
| `NUXT_PUBLIC_BANK_NAME` | ชื่อธนาคารโอนเงิน (ถ้าใช้) |
| `NUXT_PUBLIC_BANK_ACCOUNT_NAME` | ชื่อบัญชี |
| `NUXT_PUBLIC_BANK_ACCOUNT_NUMBER` | เลขบัญชี |

```bash
npm run dev
```

เปิดที่ `http://localhost:3000`

## Scripts

| คำสั่ง | ใช้ทำอะไร |
| --- | --- |
| `npm run dev` | พัฒนาท้องถิ่น |
| `npm run build` | build สำหรับ production |
| `npm run preview` | ดูผลหลัง build |
| `npm run generate` | generate static (ถ้าต้องการ) |

## โครงสร้างหลัก

```text
app/
  pages/          # เส้นทางหน้าเว็บ
  layouts/        # landing / default / learn
  components/
    landing/      # คอมโพเนนต์หน้าร้านและฟีเจอร์หลัก
    layout/       # ส่วนร่วมของเลย์เอาต์
  composables/    # useApi, useAuth, useCart, …
docs/
  student-api.md  # สัญญา API ฝั่งนักเรียน
```

## หมายเหตุ

- อย่าใส่ secret จริงใน README หรือ commit ไฟล์ `.env`
- เมื่อแก้ API ที่ backend แล้ว ให้อัปเดต `docs/student-api.md` ในงานเดียวกัน
