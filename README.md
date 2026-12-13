# Praktikum pengolahan citra dan teks

Repositori ini berisi dua praktikum dengan jenis data berbeda. [Minggu 9](Minggu9/) menggunakan foto untuk membandingkan kondisi pengambilan gambar. [Minggu 10](Minggu10/) berisi notebook Jupyter dan tiga berkas CSV berbahasa Indonesia.

## Minggu 9 · Membandingkan kualitas citra

Mulai dari [foto acuan](Minggu9/Satu%20foto%20baseline%20%28ideal%29.jpeg). Bandingkan dengan empat kondisi berikut sambil memperhatikan bagian objek yang masih mudah dikenali.

| Kondisi | Hal yang dapat diamati |
| --- | --- |
| [Latar ramai](Minggu9/Cluttered%20background.jpeg) | Pemisahan objek dari latar belakang |
| [Jarak jauh](Minggu9/Long%20distance%20%28scale%29.jpeg) | Perubahan ukuran objek dan detail yang terlihat |
| [Cahaya redup](Minggu9/Low%20light%20%28Noise%29.jpeg) | Bintik pada gambar dan kontras di area gelap |
| [Gerakan](Minggu9/Motion%20blur.jpeg) | Ketajaman tepi objek saat terjadi gerakan |

## Minggu 10 · Data kalimat bahasa Indonesia

**[Buka notebook LabSession10](Minggu10/LabSession10_24782047.ipynb)**

| Data | Berkas |
| --- | --- |
| Kalimat informal | [CSV informal](Minggu10/Kalimat_informal_24782047.csv) |
| Kalimat rumpang | [CSV rumpang](Minggu10/Kalimat_rumpang_24782047.csv) |
| Sentimen kalimat | [CSV sentimen](Minggu10/Kalimat_sentiment_24782047.csv) |

### Membuka secara lokal

Dengan Git dan JupyterLab terpasang, jalankan perintah berikut di terminal.

```bash
git clone https://github.com/kristiandwiputra/lab9.git
cd lab9/Minggu10
jupyter lab LabSession10_24782047.ipynb
```

Periksa impor pustaka dan jalur berkas pada sel pembacaan data sebelum menjalankan notebook. Ketiga CSV berada di folder yang sama dengan notebook. Jika suatu sel menggunakan jalur absolut, sesuaikan jalur tersebut dengan lokasi salinan lokal.
