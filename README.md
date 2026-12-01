# LIPintar

**AI pembantu permohonan Latihan Industri (LI) untuk pelajar IPT.**
*Permohonan LI yang disesuaikan, bukan disalin.*

Pelajar memasukkan resume dan maklumat syarikat. AI (DeepSeek, melalui n8n) menjana cover letter yang disesuaikan dan 3–5 cadangan penambahbaikan resume. Jika tiada jawapan selepas 7 hari, sistem menghantar peringatan bersama draf e-mel follow-up kepada pelajar.

## Struktur fail

```
index.html               Frontend (HTML/CSS/JS dalam satu fail)
n8n-workflows/           Eksport workflow n8n (untuk sandaran / import semula)
  1-lipintar-jana-permohonan.json
  2-lipintar-peringatan-follow-up.json
  3-lipintar-status-dan-senarai.json
.vscode/settings.json    Tetapan Live Server (port 5500)
```

## Jalankan di PC (VS Code Live Server)

1. Buka folder ini dalam VS Code.
2. Pasang sambungan **Live Server** (Ritwick Dey).
3. Klik kanan `index.html` → **Open with Live Server** → `http://127.0.0.1:5500`.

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

## Backend n8n (aktif)

| Kaedah | URL | Fungsi |
|---|---|---|
| POST | `https://n8n.demoappchat.com/webhook/lipintar/jana` | Jana cover letter + cadangan resume, simpan rekod |
| GET | `https://n8n.demoappchat.com/webhook/lipintar/senarai?email=...` | Senarai permohonan pelajar |
| POST | `https://n8n.demoappchat.com/webhook/lipintar/status` | Kemas kini status permohonan |

Alamat backend ditetapkan dalam `index.html` (pemalar `N8N_BASE`).

### Data Table `lipintar_permohonan`
`nama, email, kursus, syarikat, jawatan, bahasa, status, tarikh_hantar (date), follow_up_dihantar (boolean)`.
Status: Dihantar · Dibalas · Temuduga · Diterima · Ditolak. Resume **tidak** disimpan.

### Import workflow ke instance lain
Import fail dalam `n8n-workflows/`, kemudian: pilih semula Data Table dalam setiap node Data Table, sambung kredensial DeepSeek (dan Gmail untuk workflow 2), dan aktifkan workflow.

## Tetapan yang tinggal
- **Workflow 2 (peringatan follow-up)** belum aktif: sambung akaun Gmail pada node *E-mel Peringatan*, kemudian Publish.

## Batasan MVP
- Tiada login: sesiapa yang tahu e-mel seseorang boleh melihat senarai permohonannya.
- Webhook menerima permintaan dari mana-mana origin (`allowedOrigins: *`). Untuk produksi, hadkan kepada domain Vercel anda.
- Draf AI mesti disemak oleh pelajar sebelum dihantar; e-mel follow-up dihantar kepada pelajar, bukan kepada syarikat.
