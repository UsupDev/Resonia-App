# Resonia — Audio, Music Video & Poster Studio

## Fungsi Utama Aplikasi (Capacitor → Flutter Native)

Sejak dimigrasikan dari Capacitor ke Flutter, seluruh pemrosesan audio, kanvas visual, dan rendering video berjalan native tanpa WebView:

### 1. Studio Video Musik (`Video`)
- **8 Template & Orientasi 9:16 / 16:9**: `Biasa`, `Lebar`, `Kontrol`, `Showcase`, `Vinyl Drip`, `Kaset Retro`, `Neon Pulse`, dan `Polaroid` untuk mode Potrait maupun Landscape.
- **Visualisasi & Efek**: spektrum frekuensi & efek beat otomatis, partikel, zoom & atur posisi kartu/frekuensi, fade/zoom video, serta video latar.
- **Cover Dinamis**: mendukung foto statis, foto live bergerak, dan video lengkap dengan cropper 1:1, transisi, silau gerak, dan garis cahaya keliling cover.
- **Lirik Otomatis & Manual**: penyelarasan lirik AI (`Groq Whisper` / `Google Gemini` / `LRCLIB`) maupun input manual, edit waktu/teks, geser posisi bebas, serta animasi termasuk **Karaoke**.
- **Impor Preset Antar Proyek**: salin gaya/template/efek dari proyek lain tanpa menimpa cover, musik, dan teks proyek aktif.

### 2. Pemrosesan Audio & DSP (`audio_dsp.dart` + `libmp3lame`)
- **Impor & Ekstrak Audio**: baca audio dari penyimpanan atau ekstrak trek suara dari video lewat `MediaExtractor` + `MediaCodec` dengan pratinjau pemilih durasi.
- **Editor Suara Real-Time**: potong audio, atur tempo + kunci nada asli, EQ (Bass/Mid/Treble), Reverb/Echo, volume, fade, dan normalisasi di background `Isolate` (didukung ekspor MP3 via `libmp3lame`).
- **Alat Tambahan**: editor audio mandiri, transposer chord, dan tuner instrumen di Pengaturan Lanjutan.

### 3. Studio Poster Lagu (`Poster`)
- **Desain Kartu Kaca Multi-Rasio**: `9:16`, `4:5`, `1:1`, dan `16:9` dengan berbagai susunan kartu, animasi, filter film, dan arah cahaya.
- **Foto Depan Hapus Latar**: foto objek otomatis dipisahkan dari latarnya di native Android.
- **Kustomisasi & Pencarian Lagu**: teks bebas bermagnet, stiker platform media sosial, multi-pilih metadata lagu YouTube, audio latar dari file/ekstrak video, serta ekspor ke **PNG**, **Foto Live**, atau **Video MP4**.

### 4. Antrean Ekspor Latar Belakang & Berbagi TikTok (`Ekspor`)
- **Hardware MP4 Encoder (`HardwareVideoExporter.kt`)**: merender frame langsung ke `MediaCodec` H.264 + AAC melalui OpenGL ES 2.0 Surface (`ExportService` foreground + notifikasi progres `%`).
- **Antrean Multi-Video Persisten**: antrean ekspor berjalan berurutan di latar belakang, tetap tersimpan di disk jika aplikasi ditutup sistem, dan otomatis dilanjutkan saat aplikasi dibuka ulang.
- **Integrasi Bagikan Dua Arah**: bagikan video hasil langsung ke **TikTok** beserta penanda status upload, atau bagikan media/tautan dari TikTok dan aplikasi lain ke Resonia untuk langsung membuka proyek baru.

### 5. Pengaturan Adaptif & Tampilan (`Pengaturan`)
- **Optimasi Otomatis RAM/GPU**: mendeteksi spesifikasi HP untuk mengatur mode performa, batas `ImageCache`, FPS pratinjau (`20 / 30 / 60`), dan efek blur ringan, dilengkapi monitor RAM & CPU real-time.
- **9 Ikon Resonia (Grid 3×3)**: ganti ikon aplikasi Android Launcher dan tampilan dalam aplikasi secara langsung.

---

## Pembaruan Rilis v1.3 (24–25 Desember 2026)

- **Tab Bar Melayang Ikon-Saja**: navigasi 5 tab tanpa teks di bawah ikon, dioptimalkan dengan `IndexedStack`, `RepaintBoundary`, dan `ValueNotifier` agar geser/pindah tab mulus tanpa lag.
- **Tab Ekspor Persisten & Status TikTok**: antrean dan hasil video tersimpan aman di disk (`export_queue.json` & `resonia_exports/`), tidak hilang saat app ditutup, tidak terhapus saat menutup `Lihat & Simpan`, dan menampilkan status **`Sudah / Belum upload ke TikTok`** dengan tombol bagikan langsung yang diperbaiki.
- **Terima Bagikan dari TikTok (`singleTask`)**: memilih Resonia dari menu Bagikan TikTok/app lain otomatis membuat proyek baru tanpa menghentikan atau mereset ekspor latar belakang, serta bebas bug impor ulang saat membuka aplikasi.
- **Impor Preset Antar Proyek & Menu Titik 3 Video**: duplikasi proyek, masukkan antrean ekspor dari luar proyek, dan salin preset lengkap antar proyek tanpa mengubah cover, musik, maupun teks.
- **Pengaturan Per Halaman Kategori + Slider**: 6 halaman kategori terpisah berbasis `ResoniaOptionSlider`, kartu `UsupYete DEV` beranimasi dengan sheet kontak, serta kartu geser beranda (**Update Terkini v1.3** + **Countdown Event Tahun Baru 2027**).

---

## Teknologi & Build

- **Stack**: Flutter (Dart), Android Kotlin (`MediaCodec`, `MediaExtractor`, OpenGL ES 2.0, `MediaStore`, SAF), C/NDK (`libmp3lame`).
- **Target Android**: `minSdk 24` (Android 7.0+) — `targetSdk 35` — `compileSdk 36`.
- **Struktur Inti**:
  - `lib/core/` — state global, antrean ekspor, DSP audio, layanan lirik, penyimpanan JSON, exporter MP4/poster, dan bridge native.
  - `lib/ui/` — halaman beranda, editor video/poster, antrean ekspor, pengaturan per kategori, custom painters & ikon.
  - `android/app/src/main/` — `MainActivity.kt`, `MediaNativeHelper.kt`, `HardwareVideoExporter.kt`, `ExportService.kt`, dan `cpp/` (`libmp3lame`).

```powershell
flutter pub get
flutter analyze --no-fatal-infos
flutter test
flutter build apk --release
```

Output APK release: `build/app/outputs/flutter-apk/app-release.apk`
