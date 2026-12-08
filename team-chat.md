# 📄 TEAM CHAT — AI DEV SQUAD

> **Aturan Baca (Hemat Token):** Setiap agent cukup baca `Project Brief`, `Role Roster`, `Task Board`, dan **5 entri terakhir** di `Group Chat Log`.

---

## 1. Project Brief
- **Nama Project :** `[Isi nama project]`
- **Objektif Sprint:** `[Jelaskan target fitur dalam 1-3 kalimat singkat]`
- **Tech Stack    :** `[Contoh: Next.js 15, TypeScript, Tailwind, PostgreSQL]`
- **Branch / Base :** `main`

---

## 2. Role Roster & File Ownership
> Dilarang mengedit file di luar folder ownership tanpa koordinasi & mention di Group Chat Log.

| Agent | Peran | Folder Ownership |
| :--- | :--- | :--- |
| `@Gemini` | Architect & UI/Frontend | `src/app/`, `src/components/`, `src/styles/` |
| `@Claude` | Core Logic, DB & Backend API | `src/api/`, `src/lib/`, `src/services/`, `prisma/` |
| `@Deepseek` | QA, Unit/E2E Test & Optimization | `tests/`, `__tests__/`, audit performa & bug report |
| `@Lead` | Human Tech Lead | Keputusan arsitektur & **Review Keseluruhan** |

---

## 3. Task Board
- [ ] `[ARCH/UI]` Setup layout, routing, dan komponen UI utama (`@Gemini`)
- [ ] `[API/DB]` Definisi schema DB + endpoint auth & CRUD utama (`@Claude`)
- [ ] `[QA/OPT]` Tulis unit test, cek edge-case, dan audit bundle/query (`@Deepseek`)
- [ ] `[REVIEW]` Review keseluruhan & merge final (`@Lead`)

---

## 4. Shared Contracts (API / Types Ringkas)
> Tulis kontrak data singkat di sini agar Frontend, Backend, dan QA selalu sinkron tanpa baca ulang seluruh codebase.

```ts
// Contoh kontrak singkat:
// POST /api/tasks -> body: { title: string; assignee: string } -> 201 { id: string; status: "todo" }
```

---

## 5. Group Chat Log
> **Format Wajib (Maks 5 baris per update, tulis terbaru di paling bawah):**
> `### [HH:MM] @Pengirim -> @Tujuan | STATUS`

### [00:00] @Lead -> @All | START
- Sprint dimulai! Kerjakan task sesuai Role Roster & File Ownership secara paralel.
- Tulis kontrak endpoint/type di bagian `Shared Contracts` sebelum integrasi.
- Begitu milestone selesai, langsung report ringkas di sini dan mention `@Lead` untuk Review Keseluruhan.
