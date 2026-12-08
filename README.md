# LIPintar

**AI pembantu permohonan Latihan Industri (LI) untuk pelajar IPT.**
*Permohonan LI yang disesuaikan, bukan disalin.*

## Ciri utama
- **Akaun & log masuk:** daftar dengan nama, e-mel dan kata laluan. Sesi kekal 30 hari; hanya pemilik akaun boleh melihat dan mengubah permohonannya.
- **Profil sekali isi:** nama, kursus, IPT, tarikh akhir LI dan resume disimpan dalam pelayar peranti pelajar sahaja.
- **Muat naik resume:** PDF, Word (.docx) atau .txt (maks 5 MB). Teks diekstrak dalam pelayar (pdf.js, mammoth.js dari CDN jsDelivr); fail tidak dihantar ke pelayan. PDF imbasan (gambar) tidak boleh dibaca: tampal teks secara manual.
- **Permohonan baharu (3 langkah):** tampal iklan LI, pilih bahasa (BM/English) dan nada (Formal/Mesra profesional).
- **Carian AI syarikat & jawatan:** isi nama syarikat (dan jawatan/lokasi jika ada), tekan **Cari dengan AI**. AI mencari di internet (DeepSeek Search), meringkaskan syarikat, skop tugas dan keperluan jawatan. Setiap item disertakan petikan dan pautan sumber, dan petikan disemak semula dengan teks sumber oleh kod (bukan AI). Jika tiada iklan dari laman syarikat sendiri, hasil dilabel **anggaran**. Pelajar mesti tanda "sudah semak" sebelum hasil mengisi ruangan iklan. Ruangan itu masih boleh diedit, dan tampal iklan manual masih boleh dibuat.
- **Hasil AI:** cover letter yang boleh diedit, Salin, Muat turun PDF, Jana semula dan senarai semak cadangan resume.
- **Semakan ATS:** skor 0–100 (70 mata padanan kata kunci iklan + 30 mata format), kata kunci ada/tiada, isu format dan tips. Kata kunci "ada" disemak semula dengan teks resume sebenar supaya AI tidak tersilap tanda.
- **Resume versi ATS:** resume ditulis semula dalam format satu lajur dengan tajuk standard, boleh diedit, disalin atau dimuat turun sebagai Word (.docx), PDF atau .txt. Disimpan dalam peranti sahaja.
- **"Ya, saya sudah hantar":** memulakan kiraan 7 hari untuk follow-up.
- **Papan pemuka:** ringkasan status, amaran "perlu follow-up", papan jejak gaya kanban (seret kad atau tukar status), dan kiraan hari ke tarikh akhir LI.
- **Draf follow-up atas permintaan:** AI menulis draf e-mel follow-up untuk disemak dan dihantar sendiri oleh pelajar.
- **Mudah alih:** navigasi bawah untuk telefon.

## Struktur fail
```
index.html               Frontend (HTML/CSS/JS dalam satu fail)
n8n-workflows/           Eksport workflow n8n (sandaran)
.vscode/settings.json    Tetapan Live Server (port 5500)
```

## Jalankan di PC
VS Code → pasang **Live Server** → klik kanan `index.html` → **Open with Live Server**.

## Deploy ke Vercel

**Produksi:** <https://lipintar.vercel.app> (projek Vercel: `geng-04/lipintar`)

Deploy manual dari PC:

```bash
vercel deploy --prod --yes
```

> Nota: projek ini dicipta melalui CLI, jadi **push ke GitHub belum auto-deploy**.
> Untuk auto-deploy, sambungkan repo: `vercel git connect` (perlu login connection GitHub
> pada akaun Vercel) atau Project → Settings → Git di dashboard.

### Deploy kali pertama (rujukan)

1. Push repo ini ke GitHub.
2. Pergi ke [vercel.com/new](https://vercel.com/new) → **Import** repo `lipintar`.
3. Framework Preset: **Other**. Build Command: *kosongkan*. Output Directory: *kosongkan* (root).
4. Tekan **Deploy**. Laman akan tersedia di `https://<nama-projek>.vercel.app`.

Tiada pemboleh ubah persekitaran (environment variable) diperlukan.

## Backend n8n (aktif di `https://n8n.demoappchat.com/webhook`)

| Kaedah | Laluan | Fungsi |
|---|---|---|
| POST | `/lipintar/daftar` | `{nama, email, kata_laluan}` → akaun baharu + token |
| POST | `/lipintar/login` | `{email, kata_laluan}` → token sesi (30 hari) |
| POST | `/lipintar/logout` | Batalkan token |
| POST | `/lipintar/jana` | Jana cover letter, cadangan resume, semakan ATS dan resume versi ATS; simpan sebagai **Draf** |
| GET | `/lipintar/senarai` | Senarai permohonan pengguna (termasuk surat, cadangan, padanan) |
| POST | `/lipintar/hantar` | `{id}` → status **Dihantar** + tarikh hantar |
| POST | `/lipintar/status` | `{id, status}` → tukar status |
| POST | `/lipintar/followup` | `{id}` → draf e-mel follow-up oleh AI |
| POST | `/lipintar/cari` | `{syarikat, jawatan?, lokasi?}` → `{jumpa, syarikat, jawatan, sumber, teks_iklan}` |

Status: Draf · Dihantar · Dibalas · Temuduga · Diterima · Ditolak.
Semua laluan selain daftar/login/logout memerlukan header `Authorization: Bearer <token>`. Tanpa token sah, pelayan membalas **401** dan frontend kembali ke skrin log masuk. E-mel pemilik diambil daripada token, bukan daripada permintaan.

### Workflow n8n
| Workflow | Fungsi | Status |
|---|---|---|
| LIPintar 1 - Jana Permohonan | `/jana` | Aktif |
| LIPintar 2 - Peringatan Follow-up | Harian 9 pagi, e-mel peringatan (Gmail) | **Belum aktif:** sambung Gmail, kemudian Publish |
| LIPintar 3 - Status & Senarai | `/senarai`, `/status`, `/hantar` | Aktif |
| LIPintar 4 - Draf Follow-up | `/followup` | Aktif |
| LIPintar 5 - Akaun & Log Masuk | `/daftar`, `/login`, `/logout` | Aktif |
| LIPintar 6 - Carian AI Syarikat & Jawatan | `/cari` (DeepSeek Search + DeepSeek Chat) | Aktif |

Untuk sandaran terkini, eksport setiap workflow dari n8n (menu ⋯ → **Download**) ke folder `n8n-workflows/`.

### Data Table `lipintar_permohonan`
`nama, email, kursus, syarikat, jawatan, bahasa, nada, status, tarikh_hantar, follow_up_dihantar, cover_letter, cadangan (JSON), padanan (JSON), ats (JSON: skor, kata kunci, isu, tips)`.
Resume **tidak** disimpan di pelayan.

### Data Table `lipintar_pengguna`
`email, nama, pass_hash, salt, token, token_tamat, gagal, kunci_hingga`.
- Kata laluan di-hash dengan **PBKDF2-HMAC-SHA256** (50,000 lelaran, salt rawak 16 bait). Kata laluan asal tidak pernah disimpan.
- Token sesi rawak 32 bait, tamat selepas 30 hari, dipadam semasa log keluar.
- 5 cubaan log masuk gagal berturut-turut mengunci akaun selama 15 minit.

## Batasan MVP
- Belum ada "lupa kata laluan" (perlu Gmail/SMTP untuk hantar pautan set semula). Buat masa ini, admin boleh padam baris pengguna dalam `lipintar_pengguna` supaya pelajar daftar semula.
- Token disimpan dalam `localStorage` pelayar. Jangan guna komputer awam tanpa log keluar.
- Webhook menerima permintaan dari mana-mana origin (`allowedOrigins: *`). Untuk produksi, hadkan kepada domain Vercel anda.
- Carian AI: 2 panggilan DeepSeek Search setiap carian (~USD 0.75 / 1,000 panggilan, guna kunci API DeepSeek yang sama) + 1 panggilan chat. Sumber selalunya laman agregat (cth. Seedtable, InternshipsHQ), bukan iklan rasmi; hasil tidak menjamin kekosongan masih dibuka.
- Draf AI mesti disemak oleh pelajar sebelum dihantar.
