# Dataset KBLI

Repositori ini berisi kumpulan data lengkap **KBLI (Klasifikasi Baku Lapangan Usaha Indonesia)**. KBLI merupakan sistem klasifikasi resmi yang digunakan di Indonesia untuk mengelompokkan kegiatan atau lapangan usaha.

## Versi yang Tersedia

Repositori ini menyediakan beberapa versi KBLI, antara lain:

| Versi     | Deskripsi                                        | Direktori |
| :-------- | :----------------------------------------------- | :-------- |
| KBLI 2020 | Dataset berdasarkan klasifikasi KBLI Tahun 2020. | `2020/`   |
| KBLI 2025 | Dataset berdasarkan klasifikasi KBLI Tahun 2025. | `2025/`   |

Setiap versi disimpan secara terpisah karena kode, klasifikasi, maupun uraian dapat berubah mengikuti pembaruan KBLI.

## Struktur Repositori

```text
.
├── 2020/
│   ├── kbli_lengkap.json
│   ├── kbli_golpok.json
│   ├── kbli_gol.json
│   ├── kbli_subgol.json
│   └── kbli_kelompok.json
│
├── 2025/
│   ├── kbli_lengkap.json
│   ├── kbli_golpok.json
│   ├── kbli_gol.json
│   ├── kbli_subgol.json
│   └── kbli_kelompok.json
│
└── README.md
```

## Format Data

Seluruh dataset saat ini tersedia dalam format **JSON**.

## Struktur Klasifikasi KBLI

KBLI disusun secara hierarkis dengan tingkatan sebagai berikut:

| Tingkat Klasifikasi | Format Kode | Deskripsi                                                                   | Disertakan |
| :------------------ | :---------- | :-------------------------------------------------------------------------- | :--------- |
| Seksi               | A           | Tingkat tertinggi yang menggambarkan sektor ekonomi secara umum             | Tidak      |
| Golongan Pokok      | XX          | Kode dua digit yang mewakili kategori usaha secara umum                     | Ya         |
| Golongan            | XXX         | Kode tiga digit yang menggambarkan kelompok usaha yang lebih spesifik       | Ya         |
| Subgolongan         | XXXX        | Kode empat digit yang menggambarkan jenis kegiatan usaha secara lebih rinci | Ya         |
| Kelompok            | XXXXX       | Kode lima digit yang merupakan klasifikasi paling spesifik                  | Ya         |

Setiap penambahan digit menunjukkan klasifikasi yang semakin rinci.

Contoh:

* Seksi: `A`
* Golongan Pokok: `01`
* Golongan: `011`
* Subgolongan: `0111`
* Kelompok: `01111`

## File Dataset

Setiap versi KBLI menyediakan berkas sebagai berikut.

| Klasifikasi    | Nama Berkas          | Data 2020 | Data 2025 |
| :------------- | :------------------- | --------: | --------: |
| Lengkap        | `kbli_lengkap.json`  |      2686 |      2421 |
| Golongan Pokok | `kbli_golpok.json`   |        87 |        87 |
| Golongan       | `kbli_gol.json`      |       244 |       256 |
| Subgolongan    | `kbli_subgol.json`   |       565 |       519 |
| Kelompok       | `kbli_kelompok.json` |      1790 |      1559 |

> Jumlah data pada setiap versi dapat berbeda karena adanya perubahan klasifikasi maupun pembaruan KBLI.

## Penggunaan

Dataset ini dapat digunakan untuk:

* Memahami struktur klasifikasi lapangan usaha di Indonesia.
* Mengelompokkan usaha berdasarkan kode KBLI resmi.
* Melakukan analisis statistik maupun ekonomi.
* Mengembangkan aplikasi yang memerlukan referensi kode KBLI.
* Membandingkan perubahan antara KBLI 2020 dan KBLI 2025.

## Memilih Versi Dataset

Gunakan dataset yang sesuai dengan regulasi atau kebutuhan bisnis Anda.

* Gunakan dataset `2020/` untuk kebutuhan yang mengacu pada KBLI 2020.
* Gunakan dataset `2025/` untuk kebutuhan yang mengacu pada KBLI 2025.

Kedua versi sebaiknya diperlakukan sebagai dataset yang berbeda karena kode, nama, maupun struktur klasifikasi dapat mengalami perubahan.

## Informasi Hukum & Penafian

> **PENTING:** Dataset ini disediakan sebagaimana adanya (*as is*) tanpa jaminan dalam bentuk apa pun, baik tersurat maupun tersirat. Meskipun kami berupaya menjaga keakuratan data, kami tidak dapat menjamin bahwa seluruh informasi di dalam dataset ini selalu lengkap, benar, atau mutakhir.

**Data dalam repositori ini berasal dari informasi yang tersedia untuk publik melalui [oss.go.id](https://oss.go.id).**

**Dengan menggunakan dataset ini, Anda memahami dan menyetujui bahwa seluruh tanggung jawab atas interpretasi maupun penggunaan data berada pada pengguna. Kami tidak bertanggung jawab atas kerugian langsung maupun tidak langsung, insidental, khusus, ataupun konsekuensial yang timbul akibat penggunaan atau ketidakmampuan menggunakan dataset ini, maupun keputusan yang diambil berdasarkan informasi yang tersedia.**

> Dataset ini disediakan hanya untuk tujuan informasi umum dan bukan merupakan nasihat hukum. Untuk kebutuhan yang berkaitan dengan regulasi atau penafsiran hukum mengenai KBLI, disarankan untuk berkonsultasi dengan pihak atau tenaga profesional yang berwenang.

> Penggunaan data publik ini untuk tujuan yang sah, etis, dan sesuai dengan sifat keterbukaannya diharapkan tidak menimbulkan konsekuensi hukum.
