# Rangkaian Kontrol Motor — Simulasi Interaktif

Trainer web satu file untuk belajar rangkaian kontrol motor (daya & kontrol),
gaya diagram seperti aplikasi belajar rangkaian motor: rel L oranye di atas,
N biru di bawah, kontaktor K1/K2/K3, timer, tombol START/STOP yang bisa diklik
langsung di diagram.

## Cara pakai

Buka `index.html` langsung di browser (klik dua kali) — tanpa server,
tanpa CDN / library eksternal. Semua HTML + CSS + JS ada di satu file.

## 7 rangkaian

1. **DOL** — Motor Start-Stop (seal-in K1)
2. **Star-Delta** — start pelan, pindah ke Delta otomatis pakai timer 4 detik
3. **Forward-Reverse** — maju-mundur, interlock silang NC
4. **Jogging (Inching)** — tekan jalan, lepas mati, tanpa seal-in
5. **Sequential 2 Motor** — M1 jalan dulu, baru M2 bisa jalan
6. **Timer Start Otomatis** — tekan START, timer 3 detik, baru motor nyala
7. **Forward-Reverse Star-Delta** — gabungan maju/mundur + Star-Delta (advanced)

## Fitur

- Diagram SVG digenerate dari konfigurasi JS per rangkaian (satu sumber, bukan 7 file).
- Animasi arus mengalir (kabel berenergi beranimasi dash), kontak NO/NC
  buka-tutup dengan transisi, coil menyala saat ON, motor berputar
  (pelan saat Star, cepat saat Delta/Jalan).
- Timer: bar progres halus + hitung mundur detik.
- Panel "Apa yang terjadi?" — langkah berurutan menyala sesuai fase aktif,
  plus penjelasan dinamis yang berubah mengikuti keadaan rangkaian.
- Panel "Cara kerja" dan "Ingat ini aja" per rangkaian.
- Logika simulasi benar: seal-in, interlock NC silang (Star vs Delta dan
  Maju vs Mundur tidak pernah ON bersamaan), timer hanya jalan saat
  kontaktor utama ON, STOP memutus semua. Ganti tab me-reset simulasi.

## Catatan

Rangkaian disederhanakan ke 1 fasa L–N untuk belajar logika. Di instalasi
nyata selalu pakai MCB, overload relay (TOR), dan ikuti PUIL — trainer ini
untuk belajar, bukan panduan instalasi.
