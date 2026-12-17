<p align="center">
  <img src="./docs/cover.jpg" alt="WARDONE Tools Banner" width="100%" />
</p>

<h1 align="center">WARDONE Tools</h1>

<p align="center">
  <strong>Low Latency Tuning &amp; System Optimization</strong><br />
  Koleksi utilitas otomatisasi Windows untuk penyetelan parameter jaringan TCP IP, stabilisasi koneksi WiFi dan USB tethering, serta pemasangan otomatis pustaka runtime resmi Microsoft Visual C++.
</p>

<p align="center">
  <a href="#ikhtisar-modul">Ikhtisar Modul</a>
  &nbsp;&middot;&nbsp;
  <a href="#alur-kerja-utilitas">Alur Kerja</a>
  &nbsp;&middot;&nbsp;
  <a href="#panduan-penggunaan">Panduan Penggunaan</a>
  &nbsp;&middot;&nbsp;
  <a href="./LICENSE">Lisensi MIT</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0A1018?style=flat-square&logo=windows&logoColor=38BDF8" alt="Windows" />
  <img src="https://img.shields.io/badge/Scripting-Windows%20Batch-112438?style=flat-square&logo=windowsterminal&logoColor=38BDF8" alt="Batch" />
  <img src="https://img.shields.io/badge/Target-Low%20Latency%20Gaming-0A1018?style=flat-square&logoColor=38BDF8" alt="Low Latency" />
  <img src="https://img.shields.io/badge/License-MIT-38BDF8?style=flat-square" alt="Lisensi MIT" />
</p>

---

## Ikhtisar Modul

**WARDONE Tools** dibuat bagi anggota komunitas WARDONE maupun pengguna PC Windows yang menginginkan stabilitas ping lebih konsisten serta kesiapan lingkungan runtime game tanpa konfigurasi manual yang rumit.

| Berkas Utilitas | Cakupan Optimasi | Manfaat Utama |
| :--- | :--- | :--- |
| `KillerLAN.bat` | Penyetelan parameter TCP IP Windows, penonaktifan *network throttling* multimedia, dan optimasi *receive window* | Kestabilan ping lebih baik pada koneksi kabel LAN maupun USB tethering |
| `wifibooster.bat` | Pengurangan fluktuasi *roaming* adaptor nirkabel, prioritas paket data game, dan pembersihan cache DNS lokal | Mengurangi lonjakan latensi (*spike*) saat bermain melalui jaringan WiFi |
| `fixgame.bat` | Pemeriksaan dan pemasangan otomatis paket resmi Microsoft Visual C++ Redistributable (2005 hingga terbaru) | Mengatasi galat berkas DLL hilang saat membuka game atau aplikasi |

---

## Alur Kerja Utilitas

```mermaid
flowchart TD
    A["Pengguna Menjalankan Skrip"] --> B{"Cek Hak Akses Administrator"}
    B -->|Belum Ada| C["Elevasi Izin Administrator Otomatis"]
    B -->|Sudah Ada| D["Menu Pilihan Optimasi"]
    C --> D
    D --> E["Penyetelan TCP IP & USB Tethering"]
    D --> F["Optimasi Sinyal WiFi & Flush DNS"]
    D --> G["Pemasangan Resmi Visual C++ Runtime"]
    E --> H["Penerapan Konfigurasi Sistem Windows"]
    F --> H
    G --> H
    H --> I["Selesai & Siap Digunakan"]
```

---

## Struktur Direktori

```text
wardone-tools/
├── docs/
│   └── cover.jpg                    # Cover banner repositori
├── KillerLAN.bat                    # Pengoptimal koneksi LAN & USB tethering
├── wifibooster.bat                  # Pengoptimal stabilitas jaringan WiFi
├── fixgame.bat                      # Pemasang otomatis Microsoft Visual C++ Runtime
├── LICENSE                          # Lisensi MIT
└── README.md                        # Dokumentasi utilitas
```

---

## Panduan Penggunaan

1. Unduh berkas skrip yang dibutuhkan atau kloning repositori ke komputer Windows:

```bash
git clone https://github.com/YerikhoArfensiasEffendi/wardone-tools.git
```

2. Klik kanan pada skrip pilihan (`KillerLAN.bat`, `wifibooster.bat`, atau `fixgame.bat`), lalu pilih **Run as administrator**.
3. Ikuti petunjuk menu interaktif yang muncul pada jendela konsol.
4. Mulai ulang (*restart*) komputer Windows setelah optimasi jaringan selesai agar seluruh perubahan diterapkan secara penuh oleh kernel jaringan.

---

## Pengembang dan Lisensi

Dikembangkan oleh **[Yerikho Arfensias Effendi](https://github.com/YerikhoArfensiasEffendi)** untuk komunitas **WARDONE**.

Proyek ini dirilis di bawah ketentuan **MIT License**. Informasi lengkap tersedia pada berkas [LICENSE](./LICENSE).

Hak cipta &copy; 2026 **Yerikho Arfensias Effendi**.
