# 🤖 AI Dev Squad — Multi-Agent Dev Team via `team-chat.md`

> **1 Dev = 1 Tim Fullstack AI** — Jalankan **Gemini Neon**, **Claude Opus**, dan **Deepseek V4.1** secara paralel & saling koordinasi mandiri lewat **1 file lokal** (`team-chat.md`), tanpa aplikasi berat dan tanpa terkunci di 1 ekosistem/kuota!

---

## ⚡ Kenapa Pakai Pola File Lokal (`team-chat.md`)?

| Pendekatan | RAM Overhead | Ekosistem & Kuota | Fleksibilitas |
| :--- | :--- | :--- | :--- |
| **Orca** *(Electron App)* | 🔴 Lumayan makan RAM | Multi-CLI | Perlu install app desktop terpisah |
| **`/Swarm` & `/Teamwork`** | 🟢 Ringan | 🟡 Terkunci 1 ekosistem & menyedot 1 kuota sama | Hanya 1 vendor model |
| **AI Dev Squad (`team-chat.md`)** | ✅ **Super Enteng (~0 MB)** | ✅ **Bebas Lintas Model & Kuota** | ✅ **Jalan di CLI / IDE mana saja** |

### Keuntungan Utama
- **Tidak perlu jadi kurir copy-paste** bolak-balik antar terminal.
- **Kerja paralel 3 jalur** — progress jauh lebih cepat tanpa saling tunggu.
- **Hemat token drastis per model** — setiap agent fokus pada perannya & hanya membaca ringkasan di `team-chat.md`, bukan riwayat chat panjang.
- **Tech Lead Mode** — semua agent otomatis report di 1 file, kamu cukup lakukan **Review Keseluruhan**. Sangat cocok untuk project skala **menengah hingga besar**.

---

## 🚀 Quick Start (3 Menit)

### 1. Copy `team-chat.md` ke root project kamu
Ambil template siap pakai di [`team-chat.md`](./team-chat.md), lalu isi bagian **Project Brief**, **Role Roster**, dan **Task Board**.

### 2. Buka 3 terminal agent secara paralel & kirim Role Prompt-nya
Gunakan initial prompt siap copy-paste di folder [`prompts/`](./prompts/):
- 🟦 **Gemini Neon** (Architect & UI/Frontend) → [`prompts/gemini-neon.md`](./prompts/gemini-neon.md)
- 🟧 **Claude Opus** (Core Logic, DB & API) → [`prompts/claude-opus.md`](./prompts/claude-opus.md)
- 🟩 **Deepseek V4.1** (QA, Testing & Optimization) → [`prompts/deepseek-v4.md`](./prompts/deepseek-v4.md)

*(Bebas ganti kombinasi model/CLI sesuai kuota yang kamu punya!)*

### 3. Monitor & Review Keseluruhan
Pantau update di `team-chat.md`. Begitu semua task berstatus `DONE` dan QA `PASS`, lakukan **Review Keseluruhan** sekali jalan!

---

## 💎 3 Golden Rules Biar Hemat Token & Nol Konflik

1. **Context Ramping:** Agent wajib hanya membaca bagian `Project Brief`, `Task Board`, dan **5 log terakhir** di `team-chat.md`.
2. **File Ownership Tegas:** Setiap agent punya batas folder masing-masing agar kerja paralel tidak saling timpa.
3. **Report Padat (Maks 5 Baris):** Format wajib di Group Chat Log:
   - `Status` (`IN_PROGRESS` / `DONE` / `BLOCKED`)
   - `File diubah`
   - `Kontrak / Interface` (jika ada perubahan schema/API)
   - `Handoff` (mention `@Agent` berikutnya atau `@Lead`)

---

## 🏢 Coming Soon
Sedang membangun **Virtual Office AI Live (Isometric Pixel Art)** — pantau aktivitas AI Dev Squad secara visual real-time!

⭐ Kasih **Star** repo ini kalau bermanfaat, dan selamat membangun tim AI Dev Squad kamu sendiri!
