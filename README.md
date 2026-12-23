# pawonee-design

> **Core bisnis Pawonee:** Pawonee adalah asisten memasak di tangan orang yang memasak setiap hari, baik ibu di rumah maupun pelaku usaha kuliner kecil seperti penjual makanan pinggir jalan. [Selengkapnya](https://github.com/Coding-Skuy/Pawonee-TownHall/blob/main/platform/versions/v1.0.1/BRD/00-ikhtisar.md).

Sistem desain Pawonee — **Divisi Pawonee (AI Cooking Assistant)**, org `Coding-Skuy`. Komponen utama: **kartu resep** yang dipakai aplikasi KMP rekomendasi-mobile dan web pendamping. Bagian dari arsitektur **Opsi A ChefGenie**.

- TownHall: [Coding-Skuy/Pawonee-TownHall](https://github.com/Coding-Skuy/Pawonee-TownHall).
- Data kartu resep mengikuti modul `:shared:pantry-resep` **milik Pawonee** (sumber: `pawonee-app-kmp/shared/pantry-resep`): `nama`, `menit`, `levelPedas`, `estimasiBiaya`.
- Konsumen hilir: **Pedaree** menampilkan ringkasan resep Pawonee dengan gaya kartu yang sama agar pengalaman konsisten.

## Isi

```
tokens/tokens.json            # warna, radius, tipografi (satu sumber)
components/RecipeCard.md      # spesifikasi kartu resep (anatomi, varian, aksesibilitas)
components/RecipeCard.tsx     # implementasi referensi React untuk web
```

## Token (ringkas)

Warna primer `#E8590C` (oranye Pawonee), latar `#FFF9F2`, teks `#212529`. Radius kartu 16, tombol 12. Lihat `tokens/tokens.json` untuk nilai lengkap.

## Aturan kartu resep

1. Selalu tampilkan nama, durasi (menit), level pedas (0–5), dan estimasi biaya.
2. Status grade-2 ditandai lencana "KURASI" — hanya untuk resep dari `pawonee-ai-models`.
3. Rasio gambar 4:3; teks nama maksimal 2 baris dengan elipsis.

## Repo terkait

- [pawonee-app-kmp](https://github.com/Coding-Skuy/pawonee-app-kmp)
- [pawonee-web](https://github.com/Coding-Skuy/pawonee-web)
- [pawonee-ai-models](https://github.com/Coding-Skuy/pawonee-ai-models)
