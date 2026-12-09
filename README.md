# Siap Skala Aplikasi — Agent Skill

> **English:** App scaling checklist for AI agents: 10 steps from laptop to production (deploy, env, DNS, HTTPS, load balancer, DB, cache, replication, CDN, auto scaling) using free tiers. Instructions are in Bahasa Indonesia. Works with any AI agent that loads `SKILL.md` skill folders (Claude Code, OpenCode, and others). MIT licensed.

Skill untuk agen AI (format `SKILL.md`). Bagian dari koleksi skill **[JekDev](https://github.com/jekdev-id/JekDev)**.

## Gunanya

Skill agen AI: checklist 10 tahap web/app/APK siap skala (deploy, DNS, HTTPS, DB, cache, CDN, auto scaling) pakai layanan gratis.

## Fitur

- 10 tahap: deploy, environment, domain/DNS, HTTPS, load balancer, database terpusat, cache, replikasi/cadangan, CDN, auto scaling
- Tiap tahap punya versi gratis + cek "sudah?"
- 3 tingkat proyek: A statis, B serverless + database, C server berbayar (wajib izin)
- Aturan wajib: rate limit, pemantauan, rollback, privasi
- Contoh untuk web app, APK, game multiplayer, toko slot, konten edukasi

## Contoh pakai

Minta ke agen kamu, misalnya:

> Cek proyek web saya pakai skill siap skala aplikasi: tentukan tingkatnya, isi checklist 10 tahap, dan buat daftar yang belum.

Agen membaca [`SKILL.md`](SKILL.md) lalu mengikuti alurnya.

## Cara pasang

Nama folder sebaiknya sama dengan nama skill (`skala_aplikasi`).

**Claude Code**

```sh
git clone https://github.com/jekdev-id/app-scaling-checklist-skill.git ~/.claude/skills/skala_aplikasi
```

Untuk satu proyek saja: clone ke `.claude/skills/skala_aplikasi` di folder proyek.

**OpenCode / agen lain**

Clone atau salin folder ini ke folder skill yang dibaca agen kamu (mis. `~/.config/opencode/skills/skala_aplikasi/`, atau folder skill di pengaturan agen), lalu mulai ulang agen.

## Dependensi

- Tidak ada (skill teks / checklist)

## Struktur

```
skala_aplikasi/
├── LICENSE
├── README.md
├── SKILL.md
```

## Catatan

- Ini alat bantu: selalu periksa hasilnya sebelum dipakai atau dikirim.
- Tidak memakai layanan online/API berbayar.

## Lisensi

MIT — lihat [LICENSE](LICENSE). © 2026 JekDev.

Skill lain dari JekDev: https://github.com/jekdev-id/JekDev
