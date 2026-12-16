# Rangkaian Kontrol Motor

Simulasi, perancangan, dan dokumentasi rangkaian daya dan kontrol motor tiga fasa dalam satu file web.

**Live:** https://rixa.github.io/rangkaian-motor-trainer/

Aplikasi ini menampilkan rangkaian daya dan rangkaian kontrol secara bersamaan, mensimulasikan urutan operasi kontaktor dan timer, serta menyediakan editor skema untuk menyusun rangkaian antar-terminal dan mengujinya melalui simulasi netlist. Nomor terminal dipertahankan pada diagram agar skema dapat dicocokkan dengan perangkat fisik.

## Contoh rangkaian

1. **DOL (Direct On Line)** — START/STOP dengan seal-in K1.
2. **Star-Delta** — starting bintang-segitiga dengan timer dan interlock NC silang.
3. **Forward-Reverse** — dua kontaktor arah dengan interlock arah putaran.
4. **Jogging** — operasi inching tanpa seal-in.
5. **Sequential 2 Motor** — Motor 2 hanya dapat beroperasi setelah syarat interlock Motor 1 terpenuhi.
6. **Timer Start Otomatis** — starting tertunda melalui kontak timer.
7. **Forward-Reverse Star-Delta** — kombinasi interlock arah putaran dan starting Star-Delta.

Setiap contoh dilengkapi urutan operasi, prinsip kerja, poin teknis, dan referensi pengawatan. Diagram mencantumkan terminal kontak utama 1–2, 3–4, dan 5–6; kontak bantu NO 13–14 dan NC 21–22; coil A1–A2; STOP 1–2; START 3–4; serta TOR 95–96 pada rangkaian yang menggunakannya. Timer ditampilkan sebagai KT generik dengan coil 2–7 dan kontak C–NC/C–NO, karena nomor pin kontak mengikuti diagram timer masing-masing.

## Editor skema Mode Bebas

- Palette komponen: START S1/S2, STOP S0, kontak NO/NC dan kontak utama K1–K4, coil K1–K4, timer KT beserta kontak NO/NC, MCB, TOR, kontak TOR 95–96 NC, lampu, motor tiga fasa, motor enam terminal U1/V1/W1–U2/V2/W2, titik bintang, dan rel sambung 2–12 titik.
- Komponen dapat dipindahkan, diputar, diubah ukurannya, dan dihubungkan langsung antar-terminal.
- Simulasi berbasis netlist menentukan coil yang berenergi, arah putaran, serta keadaan Star/Delta dari sambungan aktual. Motor hanya beroperasi bila setiap fasa mencapai terminal motor melalui kontak utama kontaktor yang ON; sambungan langsung atau bypass tidak dianggap suplai yang sah.
- START dan STOP pada kanvas mengoperasikan simulasi secara langsung.
- Checklist Star-Delta memverifikasi daftar kabel per nomor terminal selama pengawatan.
- Sorotan sambungan, Undo, zoom, pan, dan dukungan sentuh.

## Dokumentasi dan ekspor

Rangkaian Mode Bebas dapat diekspor melalui **Download / Cetak**:

- **PDF A3 landscape** (420 × 297 mm) dan **PDF A4 landscape** (297 × 210 mm), masing-masing satu halaman pada 300 dpi.
- **PNG resolusi tinggi** setara A3 300 dpi.
- **File rangkaian JSON** yang disimpan manual untuk dibuka dan direvisi kembali.

Hasil cetak digambar ulang dalam keadaan normal tanpa tegangan: coil, timer, lampu, dan motor tidak berenergi, kontak NO terbuka, dan kontak NC tertutup. Kop dapat memuat nama mesin/rangkaian, tanggal, revisi, serta data teknis opsional. Data yang tidak diisi tidak ditampilkan. Aplikasi tidak menggunakan autosave; file JSON adalah cara manual untuk menyimpan rangkaian.

## Teknologi

HTML, CSS, JavaScript, SVG, dan WebAudio dalam satu `index.html`, tanpa library atau dependensi eksternal. PDF dibuat langsung di browser sebagai raster 300 dpi, bukan PDF vektor.

## Menjalankan secara lokal

Buka `index.html` langsung di browser, atau jalankan server statis sederhana dari direktori proyek:

```bash
python3 -m http.server 8000
```

Kemudian buka `http://localhost:8000`.

## Batasan

- Proyek ini adalah simulator dan editor skema interaktif, bukan CAD industri, perangkat lunak desain tersertifikasi, atau pengganti perhitungan dan verifikasi instalasi.
- Trip overload TOR belum disimulasikan; kontak TOR 95–96 ditampilkan dalam keadaan normal tertutup.
- Rating MCB, kontaktor, dan TOR, ukuran kabel, proteksi, tegangan kontrol, serta kesesuaian perangkat harus ditentukan dari data motor dan perangkat aktual.
- Instalasi nyata tetap harus diverifikasi terhadap diagram perangkat, kondisi lapangan, dan ketentuan yang berlaku. Isolasi suplai dan verifikasi tidak ada tegangan sebelum pengawatan.
- Skema hasil ekspor adalah diagram daya dan kontrol, bukan gambar panel lengkap seperti tata letak komponen, terminal block, penomoran kabel, dan daftar material.
