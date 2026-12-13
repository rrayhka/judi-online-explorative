# Deteksi Judi Online dengan Klasifikasi Citra

Repositori ini berisi bahan riset untuk mendeteksi situs judi online, dengan
fokus utama pada klasifikasi citra tangkapan layar. Terdapat juga eksperimen
terpisah untuk analisis URL dan konten HTML; eksperimen tersebut bersifat
eksploratif dan bukan bagian dari pipeline klasifikasi citra.

## Isi repositori

```text
.
├── gambling-detection.ipynb   # Split data, augmentasi, dan eksperimen ResNet-34
├── dataset/
│   ├── judiOnline/            # Citra kelas judi online
│   └── whitelist/             # Citra kelas whitelist
├── split_dataset/
│   ├── train/                 # Hasil split untuk pelatihan
│   └── val/                   # Hasil split untuk validasi
├── augmented_judiOnline/      # Citra hasil augmentasi
├── data/                      # Sampel citra tambahan
├── dataBuangPenyisihan/       # Kumpulan citra tambahan
├── dataset-3/                 # Kumpulan lain: judol dan whitelist
├── datasetAsli/               # Berkas HTML dan citra pasangan
├── allJudolHtml/              # HTML dan eksperimen analisis domain/HTML
├── literature-review/        # Bahan tinjauan pustaka
├── explore.ipynb              # Eksplorasi sampel data
├── train_domains.ipynb        # Eksperimen klasifikasi domain
├── clandestina-judol-sample.csv
└── data_domains.xlsx
```

Folder dataset dipertahankan apa adanya agar data riset tidak hilang. Beberapa
folder berisi kumpulan atau tahap pemrosesan yang berbeda; jangan menganggap
semuanya sebagai satu dataset siap latih tanpa memeriksa label dan isinya.

## Eksperimen klasifikasi citra

Notebook utama adalah `gambling-detection.ipynb`. Notebook mengharapkan
struktur kelas `dataset/judiOnline` dan `dataset/whitelist`, lalu membuat
split train/validasi pada `split_dataset/` (80/20, seed 42). Model yang
digunakan adalah ResNet-34 dengan bobot pralatih ImageNet dan dua kelas.
Bobot pralatih mungkin perlu diunduh saat pertama kali dijalankan.

Buka notebook dari direktori utama repositori dan jalankan sel secara berurutan.
Pipeline memakai Python dengan PyTorch, torchvision, scikit-learn, Pillow,
matplotlib, dan torchsummary. Dependensi belum dipatok dalam berkas
`requirements.txt`; hasil pelatihan juga bergantung pada versi pustaka,
perangkat keras, dan data yang digunakan.

## Eksperimen tambahan

- `train_domains.ipynb` dan `data_domains.xlsx` berisi eksperimen fitur/domain.
- `allJudolHtml/` berisi notebook dan kumpulan HTML untuk eksperimen analisis
  konten serta DNS.
- `explore.ipynb` mengeksplorasi `clandestina-judol-sample.csv`.
- `literature-review/` menyimpan bahan bacaan riset.

Notebook tambahan dapat memiliki dependensi dan prasyarat data tersendiri.

## Catatan sebelum publikasi

Periksa izin distribusi, lisensi, privasi, dan kemungkinan informasi sensitif
pada dataset, berkas HTML, spreadsheet, CSV, serta dokumen di repositori ini
sebelum menjadikannya publik. GitHub membatasi satu berkas biasa hingga 100 MB;
untuk berkas besar atau repositori dataset yang berat, pertimbangkan Git LFS
atau tautan ke penyimpanan dataset yang sesuai. Aturan `.gitignore`
mengabaikan checkpoint Jupyter dan berkas sementara yang belum dilacak;
checkpoint yang sudah pernah masuk Git tetap terlacak sampai dikeluarkan dari
Git secara eksplisit. Folder data tidak dikecualikan dari Git.
