# Rumaji — Ruang Imaji

Website company profile satu halaman untuk **Rumaji (Ruang Imaji)**, creative agency di South Quarter, Jakarta Selatan.

> **Ideas. Execution. Impact.** — Kamu kirim brief, kami bikin cerita.

- **Live:** https://satigadget.github.io/rumaji-website/
- **Repo:** https://github.com/satigadget/rumaji-website
- **Instagram:** [@rumaji.project](https://www.instagram.com/rumaji.project/)
- **TikTok:** [@rumajiproject](https://www.tiktok.com/@rumajiproject)

---

## Spesifikasi teknis

| Bagian | Isi |
|---|---|
| Bahasa | HTML5, CSS3, JavaScript biasa (vanilla) |
| Framework | Tidak ada. Tanpa build step dan tanpa `npm install` |
| Database / backend | Tidak ada. Semua konten ada langsung di `index.html` |
| Font | Google Fonts: *Bricolage Grotesque* (judul) dan *Inter* (teks) |
| Hosting | GitHub Pages, branch `main`, folder root |
| Deploy | Otomatis kira-kira 1 menit setelah `git push` |
| Ukuran | `index.html` ±47 KB, gambar ±650 KB (format AVIF dan JPG) |
| Dukungan layar | Desktop, tablet, dan HP (breakpoint 960px, 760px, 480px) |

## Struktur file

```
rumaji-website/
├── index.html      # Seluruh halaman: HTML + CSS (di <style>) + JS (di <script>)
├── README.md       # Dokumen ini
├── sitemap.xml     # Daftar URL untuk Google
├── robots.txt      # Aturan crawler + lokasi sitemap
└── img/
    ├── logo-icon.jpg        # Ikon logo (menu, footer, apple-touch-icon)
    ├── logo-full.jpg        # Logo lengkap, dipakai sebagai bahan og-image
    ├── favicon.png          # Ikon tab browser (64×64)
    ├── og-image.jpg         # Gambar preview link WA/medsos (1200×630)
    ├── hazayn.jpg, hazayn-2.jpg   # Case utama Hazayn × Foxbud × Kejima
    ├── friendzone.jpg       # Case Hazayn — Friendzone MV
    ├── mining.avif          # Case Mining Expo 2025
    ├── mangkir.avif, starterpack.avif, sakit-client.avif  # Seri "Office Life"
    ├── wondermis-booth.jpg  # Booth Wondermis
    └── daily-problem.jpg    # Strip Behind the Scenes
```

## Isi halaman (urutan section)

| # | Section | ID anchor | Isi |
|---|---|---|---|
| 1 | Navigasi | – | Logo, menu, tombol ID/EN, tombol terang/gelap, tombol **Kirim Brief** (WhatsApp) |
| 2 | Hero | `#top` | "Kamu kirim ~~brief~~, kami bikin *cerita.*" + Ideas / Execution / Impact |
| 3 | Marquee | – | Teks berjalan |
| 4 | Tentang Kami | `#tentang` | Kartu nama RU·MAJI dan profil singkat |
| 5 | Layanan | `#layanan` | Creative Concept · Video & Social Content · Event & Booth Production · Brand × Talent Collab |
| 6 | Proses | `#proses` | Ideas → Execution → Impact |
| 7 | Karya | `#karya` | Case Hazayn × Foxbud × Kejima, Hazayn — Friendzone MV, Mining Expo 2025, Seri "Office Life" (4 konten) |
| 8 | Budaya / Behind the Scenes | `#budaya` | 3 kutipan + strip foto |
| 9 | Kontak | `#kontak` | WhatsApp, email, Instagram, TikTok, lokasi |
| 10 | Footer | – | Logo dan hak cipta |

## Fitur

### 1. Dua bahasa (Indonesia / English)
- Teks Indonesia ditulis langsung di HTML. Elemen yang bisa diterjemahkan diberi atribut `data-i18n="kunci"`.
- Terjemahan English ada di objek `EN` di bagian `<script>`. Gaya bahasanya santai ala Gen Z, bukan terjemahan kaku.
- Pilihan bahasa disimpan di `localStorage` (`rumaji-lang`). Bisa juga dipaksa lewat URL: `?lang=en`.

### 2. Mode gelap / terang
- Default gelap (navy + lime). Warna diatur lewat variabel CSS di `:root`, dan versi terang di `[data-theme="light"]`.
- Pilihan disimpan di `localStorage` (`rumaji-theme`). Bisa dipaksa lewat URL: `?theme=light`.
- Ada skrip kecil di `<head>` supaya halaman tidak berkedip saat memuat tema.

### 3. Tombol WhatsApp & email otomatis
- Semua elemen dengan atribut `data-wa` otomatis mengarah ke `wa.me/6281295279904` dengan template pesan:

  ```
  Halo Rumaji! Saya ingin mengirimkan brief untuk kebutuhan proyek.

  Nama Brand:
  Kebutuhan:
  Deadline:
  Referensi (jika ada):
  ```
- Elemen dengan `data-mail` membuka email ke `rumaji.project@gmail.com` dengan subjek "Brief Proyek untuk Rumaji".
- Template ikut berganti ke English saat bahasa diganti.

### 4. Animasi
- Efek muncul saat discroll (IntersectionObserver, class `.reveal`).
- Animasi dimatikan otomatis untuk pengguna yang mengaktifkan *reduce motion*.

## SEO

Sudah terpasang di `<head>`:

- `title` dan `meta description` dengan kata kunci *creative agency Jakarta Selatan*, konten, video, event & booth
- `link rel="canonical"`, supaya URL dengan `?lang=` / `?theme=` tidak dianggap duplikat
- `meta robots` index, follow
- **Open Graph** dan **Twitter Card** dengan `og-image.jpg` 1200×630, untuk preview link di WA, LinkedIn, dan Facebook
- **Schema JSON-LD** `ProfessionalService` + `WebSite`: nama, alamat, telepon, email, Maps, layanan, IG, dan TikTok
- `sitemap.xml` dan `robots.txt`

Catatan:
- Versi English dibuat lewat JavaScript di URL yang sama, jadi Google hanya mengindeks versi Indonesia. Kalau ingin ranking di pencarian berbahasa Inggris, buat halaman terpisah `/en/`.
- `robots.txt` baru dibaca Google kalau web memakai domain sendiri. Sitemap tetap bisa didaftarkan lewat Search Console.

## Cara mengedit

1. **Ganti teks:** edit langsung di `index.html`. Kalau teksnya punya `data-i18n`, ubah juga terjemahannya di objek `EN`.
2. **Ganti gambar:** taruh file di `img/` (lebar 600–900px, format JPG/AVIF), lalu ubah `src` di HTML. Isi `alt` dengan deskripsi singkat.
3. **Ganti nomor WA:** ubah `WA_NUMBER` di `<script>` dan nomor yang tertulis di section Kontak.
4. **Ganti warna:** ubah variabel di `:root` (gelap) dan `[data-theme="light"]` (terang).

### Coba di komputer sendiri

```bash
python -m http.server 8123
```

Lalu buka http://localhost:8123. Membuka `index.html` langsung (tanpa server) juga bisa, tapi sebagian browser membatasi file lokal.

### Publikasi

```bash
git add .
git commit -m "Deskripsi perubahan"
git push origin main
```

GitHub Pages akan memperbarui web live dalam kira-kira 1 menit.

## To-do / menunggu owner

- [ ] Keputusan logo di bagian Tentang Kami (logo besar sudah dihapus; tunggu arahan owner)
- [ ] File logo resmi versi PNG transparan atau SVG, supaya ikon lebih tajam
- [ ] Konfirmasi alamat lengkap South Quarter (tower/lantai) untuk schema SEO
- [ ] Kode verifikasi Google Search Console, lalu daftarkan `sitemap.xml`
- [ ] Google Business Profile untuk lokasi South Quarter
- [ ] (Opsional) Domain sendiri, misalnya `rumaji.id`
- [ ] (Opsional) GA4 + tracking konversi klik WhatsApp untuk Google Ads
- [ ] Tinjau penempatan kartu Booth Wondermis di seri "Office Life"

## Kontak Rumaji

- **WhatsApp:** +62 812-9527-9904
- **Email:** rumaji.project@gmail.com
- **Lokasi:** South Quarter, Jakarta Selatan ([Google Maps](https://maps.app.goo.gl/reh6WMRDSqi8Ao9x8))
