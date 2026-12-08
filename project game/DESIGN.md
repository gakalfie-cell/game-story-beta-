# Desain Visual — Wibu Nolep yang Mendapatkan Cintanya

Dokumen ini menjelaskan **desain karakter, latar belakang, dan menu** yang dipakai di dalam game,
beserta cara mengubahnya.

Semua aset dibuat **secara prosedural** oleh `tools/gen_design_assets.py` (Python + Pillow), jadi
tidak ada gambar pihak ketiga dan seluruh desain bisa diubah hanya dengan mengedit skrip tersebut.

| Kelompok | Jumlah | Lokasi file | Ukuran |
|----------|--------|-------------|--------|
| Latar tempat | 13 | `game/images/bg/` | 1280 × 720 |
| Portrait karakter | 9 | `game/images/characters/` | 520 × 760 (transparan) |
| Potret kotak dialog | 9 | `game/images/characters/bust_*.png` | 400 × 400 |
| Latar menu | 1 | `game/images/ui/menu_bg.png` | 1280 × 720 |
| Komponen UI (9-patch) | 8 | `game/images/ui/*.png` | kecil, di-scale Ren'Py |

Gaya: **flat vector / ilustrasi datar** dengan garis tegas, bayangan lembut, dan palet senja
(ungu-navy) untuk UI serta palet cerah untuk latar sekolah.

---

## 1. Palet Warna

| Peran | Warna | Dipakai di |
|-------|-------|-----------|
| Aksen utama | `#e94e77` (merah muda) | garis judul, tombol hover, pita Aiko |
| Latar UI | `#0b0e17` / `#0d0f18` | layar menu, game menu |
| Panel | `#131929` (92–98% opasitas) | kotak dialog, kartu, tombol |
| Teks utama | `#f5f5f5` | dialog |
| Teks sekunder | `#a9b5cb`, `#7e8aa2` | keterangan, peran karakter |
| Teks sorotan | `#ffd36e` | nama pembicara, prompt pilihan |
| Gradien menu | `#1a1e36` → `#4a2e52` | latar menu malam |

Warna per karakter (`who_color` dan aksen kartu):

| Karakter | Warna | Arti |
|----------|-------|------|
| Aiko | `#e94e77` | merah muda — lembut |
| Yuna | `#5b8def` | biru — ceria |
| Hana | `#7bc96f` | hijau — tenang |
| Sora | `#b06fd8` | ungu — misterius |
| Haru | `#6fbf9f` | teal — ramah |
| Kenta | `#d9a441` | emas — berisik |
| Daichi | `#9aa0a6` | abu — kalem |
| Rina | `#e0a06a` | oranye — spontan |
| Mei | `#8fd0c0` | mint — perhatian |

---

## 2. Desain Karakter

Setiap portrait memakai susunan lapisan yang sama supaya konsisten:

1. rambut belakang (massa rambut + gaya),
2. leher, bahu, seragam (blazer navy + kemeja putih),
3. wajah (elips + dagu), telinga,
4. mata (sklera, iris, pupil, dua highlight), bulu mata, alis,
5. hidung, mulut, pipi merona (blur lembut),
6. rambut depan (cap + poni),
7. aksesori (pita, jepit, headband, kacamata),
8. kilau rambut (arc putih transparan).

### 2.1 Empat wanita utama (love interest)

| Nama | Rambut | Mata | Gaya rambut | Aksesori | Peran | Sifat |
|------|--------|------|-------------|----------|-------|-------|
| **Aiko** | pink pucat `#f0d6dc` | merah `#c2566f` | panjang lurus | pita merah | siswa pindahan dari Jepang | lembut · pemalu · suka Jepang |
| **Yuna** | cokelat `#6b4a3a` | biru `#4b7bd4` | twin tail | jepit biru | teman sekelas | jahil · energik · suka bercanda |
| **Hana** | cokelat tua `#7a5340` | hijau `#5aa860` | bob | jepit + kacamata | ketua kelas | peka · pendiam · jago mengamati |
| **Sora** | ungu gelap `#4a3f63` | ungu `#9a6fd0` | panjang bergelombang | headband | sahabat sejak kecil | kalem · misterius · setia |

### 2.2 Teman pendamping

| Nama | Rambut | Gaya | Ciri | Peran | Sifat |
|------|--------|------|------|-------|-------|
| **Haru** | hitam kebiruan | pendek | dasi teal | teman pindahan MC | adaptif · ramah |
| **Kenta** | hitam | spiky | dasi emas | teman jahil MC | berisik · humoris |
| **Daichi** | abu gelap | rapi | kacamata, dasi abu | teman peka MC | tenang · teliti |
| **Rina** | oranye | ponytail | jepit oranye | teman Yuna | jahil · spontan |
| **Mei** | mint | bob | jepit mint | teman Hana | peka · sabar |

### 2.3 Pemakaian di dalam game

- **Kotak dialog** menampilkan potret kecil (128 × 128) di kiri, hanya jika pembicara punya
  potret. Pemetaan nama → potret ada di `BUSTS` (`game/characters.rpy`), sehingga menambah
  karakter baru cukup menambah satu baris.
- **Layar Profil Karakter** (menu utama → *Profil Karakter*) menampilkan kartu berisi portrait,
  nama, peran, dan sifat. Data kartu ada di `LOVE_PROFILES` dan `FRIEND_PROFILES`.

---

## 3. Desain Latar Belakang

Semua latar berukuran 1280 × 720 dengan komposisi berlapis (langit → bangunan → lantai → properti)
dan *vignette* halus supaya teks dialog tetap terbaca. Setiap latar diberi label lokasi kecil di
kiri bawah.

### 3.1 Season 1 — SMP 30 Surabaya

| File | Adegan | Elemen utama |
|------|--------|--------------|
| `s1_school.png` | halaman sekolah | gedung 3 lantai krem, atap merah, 27 jendela, papan nama, 2 pohon, jalan setapak |
| `s1_class.png` | kelas | papan tulis hijau, 3 jendela besar, jam dinding, 9 meja-kursi perspektif |
| `s1_cafeteria.png` | kantin | etalase makanan, papan menu, 3 lampu gantung, meja bundar |
| `s1_library.png` | perpustakaan | 3 rak buku penuh, jendela tinggi, meja baca + lampu hangat |
| `s1_artroom.png` | klub seni | papan karya, easel + kanvas, kaleng cat, cipratan cat di lantai |
| `s1_hallway.png` | koridor | jendela baris kiri, pintu kelas kanan, lampu langit-langit |
| `s1_gate.png` | gerbang sekolah | pilar gerbang, pagar, papan nama besar, aspal + marka, langit sore |

### 3.2 Season 2 — SMA 20 Surabaya

| File | Adegan | Elemen utama |
|------|--------|--------------|
| `s2_school.png` | halaman sekolah | gedung 4 lantai biru-abu, atap biru, papan nama |
| `s2_class.png` | kelas | palet lebih dingin, 4 baris meja, papan tulis biru tua |
| `s2_library.png` | perpustakaan | rak lebih tinggi, meja baca, lampu hangat |
| `s2_garden.png` | taman | pagar tanaman, 2 pohon besar, bangku, 120 bunga |
| `s2_rooftop.png` | atap sekolah | pagar besi, skyline kota, tangki air, bangku, awan |
| `s2_gate.png` | gerbang sekolah | gerbang + papan nama, langit senja |

Latar polos `bg black` dan `bg white` tetap tersedia untuk transisi/ending.

---

## 4. Desain Menu & UI

Resolusi virtual **1280 × 720**. Komponen tombol/kartu memakai 9-patch (`Frame`) supaya sudut
membulat tetap tajam di segala ukuran.

| Komponen | File | Fungsi |
|----------|------|--------|
| `btn_idle.png` | 360 × 64 | tombol normal (isi navy, border biru) |
| `btn_hover.png` | 360 × 64 | tombol hover/aktif (isi lebih terang, border aksen) |
| `card.png` | 300 × 380 | kartu profil, slot simpan |
| `card_hover.png` | 300 × 380 | kartu hover |
| `chip.png` | 220 × 52 | tombol bahasa, prompt pilihan |
| `panel.png` | 560 × 320 | kotak dialog, dialog konfirmasi, input nama |
| `scrim.png` | 1280 × 720 | gradien gelap kiri→kanan agar teks menu terbaca |
| `menu_bg.png` | 1280 × 720 | siluet sekolah malam + bintang + kelopak sakura |

### 4.1 Menu utama

- Latar `menu_bg.png` + overlay gelap + `scrim.png`.
- Judul **WIBU NOLEP** (74 px) di kiri atas, garis aksen 240 × 5, subjudul 23 px.
- Tombol vertikal: **Mulai Baru · Profil Karakter · Muat · Pengaturan · Keluar** (340 × 64).
- Pemilih bahasa berbentuk pil di kanan atas; versi game di kanan bawah.

### 4.2 Profil karakter

- Judul + garis aksen + subjudul di kiri atas, tombol **Kembali** di kanan atas.
- Baris **Empat Wanita Utama**: 4 kartu (222 px) berisi portrait 180 px, nama berwarna, peran, sifat.
- Baris **Teman Pendamping**: 5 kartu horizontal (portrait kecil di kiri, teks di kanan).
- Semua kartu memakai tinggi tetap supaya sejajar antar bahasa.

### 4.3 Kotak dialog

- Panel `panel.png` lebar 1180 px di bagian bawah, padding 26 × 20.
- Potret 128 × 128 (jika ada) + nama pembicara 28 px warna emas + teks 24 px.
- Lebar teks menyesuaikan: 940 px saat ada potret, 1090 px saat narasi.

### 4.4 Layar pilihan

- Prompt di dalam chip gelap (teks emas 25 px, maksimal 820 px).
- Tombol pilihan 780 px, teks 24 px rata tengah; hover memakai border aksen.

### 4.5 Layar lain

- **Simpan/Muat**: 6 slot (3 × 2) memakai `card.png`, menampilkan waktu simpan.
- **Pengaturan**: bahasa, kecepatan teks (Lambat/Normal/Cepat), mode tampilan.
- **Pemilihan bahasa awal**: judul + 3 tombol bahasa, memakai latar menu yang sama.
- **Konfirmasi & input nama**: panel `panel.png` dengan tombol Ya/Tidak.

---

## 5. Cara Mengubah Desain

### 5.1 Regenerasi semua aset

```bat
cd "C:\xampp\htdocs\project game"
python tools/gen_design_assets.py
```

Butuh Python 3 + Pillow (`pip install pillow`). Skrip menimpa file PNG dengan nama yang sama.

### 5.2 Mengubah warna / bentuk karakter

Buka `tools/gen_design_assets.py`, bagian `CHARACTERS`:

```python
dict(
    id="aiko", name="Aiko",
    skin="#f7d9c9", skin_shadow="#e6bda9",
    hair="#f0d6dc", hair_dark="#d9adba",
    eye="#c2566f", accent="#e94e77",
    style="long",              # long / wavy / twin / ponytail / bob / short / spiky / neat
    cloth="#2c3757", shirt="#f3f4f8",
    accessory="ribbon",        # ribbon / clip / hairpin / headband / none
    glasses=False,
),
```

Lalu jalankan ulang skrip. Tidak perlu mengubah file `.rpy`.

### 5.3 Mengganti latar dengan ilustrasi asli

Cukup timpa file di `game/images/bg/` (nama sama, 1280 × 720). Contoh:

```renpy
image bg s1_class = "images/bg/s1_class.png"
```

### 5.4 Menambah karakter baru

1. Tambahkan entri di `CHARACTERS` (generator) → portrait & bust dibuat otomatis.
2. Daftarkan potret di `BUSTS` (`game/characters.rpy`) agar muncul di kotak dialog.
3. Tambahkan kartu di `LOVE_PROFILES` / `FRIEND_PROFILES` beserta key teks peran & sifat
   di `texts_id.rpy`, `texts_en.rpy`, `texts_ja.rpy`.

---

## 6. Lisensi Aset

- Seluruh gambar di `game/images/` **dibuat untuk proyek ini** oleh `tools/gen_design_assets.py`
  dan bebas dipakai/dimodifikasi bersama proyek.
- Font: Noto Sans CJK JP (SIL OFL 1.1) untuk teks Jepang, DejaVu Sans (lisensi bebas) untuk Latin.
- Label lokasi pada latar memakai font sistem saat pembuatan gambar; hasilnya sudah berupa
  piksel di dalam PNG sehingga tidak ada font tambahan yang perlu didistribusikan.
