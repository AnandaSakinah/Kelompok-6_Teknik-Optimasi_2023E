# Replikasi Strategi Operasi Sistem Pemanas Industri (CHP + Pompa Kalor) dengan MILP

UAS Teknik Optimasi, S1 Sains Data, Universitas Negeri Surabaya (Unesa), Kelas 2023-E, **Kelompok 06**.

Proyek ini mereplikasi dan menganalisis artikel:

> Theisinger, L.; Frank, M.; Weigold, M. *Systematic Development of Application-Oriented Operating Strategies for the Example of an Industrial Heating Supply System.* Energies **2024**, 17(9), 2086. https://doi.org/10.3390/en17092086

Kode dan data asli penulis: https://github.com/MichaelGeFr/MDPI_Energies_2024_Operating_Strategies

## Anggota Kelompok

| Nama | NIM |
| :--- | :--- |
| Ananda Sakinah | `23031554060` |
| Brillianda Annisatulrohmah | `23031554216` |
| Angelica Rosa Yunita | `23031554209` |

## Dokumen Proyek

| Dokumen | 
| :--- | 
| Laporan | 
| Salindia |
| Notebook | 

## Ringkasan

Sistem pemanas industri dalam artikel terdiri dari satu CHP (combined heat and power) dan tiga pompa kalor (HP1, HP2, HP3) yang dilengkapi tangki panas, tangki dingin, dan cooling tower. Tujuannya adalah meminimalkan biaya energi bersih (listrik dan gas) selama satu minggu pada tiga skenario: winter, spring, dan summer.

Tiga strategi dibandingkan:

| Strategi | Urutan prioritas | Cakupan optimasi |
| :--- | :--- | :--- |
| **Baseline** | Tetap, 2 rentang suhu (batas 15 °C) | Seluruh periode sekaligus |
| **Sequencing** | Tetap, 3 rentang suhu (batas 275 K dan 290 K) | Seluruh periode sekaligus |
| **Flex** | Bebas (beban boleh dibagi antar unit) | Seluruh periode sekaligus |

Selain itu, notebook ini menambahkan **MPC rolling horizon** (`run_mpc`, horizon 24 atau 48 jam, dengan opsi noise pada prakiraan permintaan) sebagai perluasan di luar artikel.

## Model Optimasi

- Formulasi **MILP** dengan variabel biner untuk status nyala (`bOn`) dan start-up (`bSw`) setiap unit, diselesaikan dengan HiGHS melalui `scipy.optimize.milp`.
- **Fungsi tujuan:** meminimalkan jumlah biaya `c_el × (P_HP1 + P_HP2 + P_HP3 + P_CT − P_el,CHP) + c_gas × P_gas,CHP` pada seluruh jam. Listrik CHP mengurangi pembelian listrik, dan listrik cooling tower ikut dihitung.
- **Kendala utama:** batas beban 50–100% untuk CHP dan HP, rugi start-up, kurva COP pompa kalor sebagai fungsi suhu aliran, EER cooling tower sebagai fungsi suhu luar, dan neraca energi tangki.
- **Strategi sequencing** diwujudkan dengan variabel prioritas biner: unit berprioritas lebih rendah hanya boleh beroperasi jika unit di atasnya sudah berbeban penuh.

Parameter dasar:

| Parameter | Nilai |
| :--- | :--- |
| Daya listrik HP1 / HP2 / HP3 | 375 / 250 / 125 kW |
| Daya gas CHP | 6000 kW |
| Beban minimum relatif | 50% |
| η termal / η listrik CHP | 0,5 / 0,4 |
| Faktor koreksi COP | 0,5 |
| Rugi start-up | 20% kapasitas |
| Harga gas | 0,08 EUR/kWh |
| Kapasitas tangki | 800 kWh |

## Hasil Utama

### Validasi terhadap `results.txt` penulis

Replikasi cocok dengan hasil penulis pada seluruh 9 kombinasi skenario dan strategi, dengan selisih maksimal sekitar 0,3%.

| Skenario | Strategi | Penulis (EUR) | Replikasi (EUR) | Selisih |
| :--- | :--- | ---: | ---: | ---: |
| winter | baseline | 1220,203 | 1219,102 | −0,09% |
| winter | sequencing | 1074,062 | 1072,863 | −0,11% |
| winter | flex | 1068,993 | 1066,540 | −0,23% |
| spring | baseline | 2910,399 | 2910,399 | 0,00% |
| spring | sequencing | 1831,991 | 1831,960 | 0,00% |
| spring | flex | 1179,181 | 1180,201 | +0,09% |
| summer | baseline | 6576,323 | 6555,145 | −0,32% |
| summer | sequencing | 6397,444 | 6397,918 | +0,01% |
| summer | flex | 6397,444 | 6395,043 | −0,04% |

Ke-9 solusi lulus pemeriksaan kelayakan independen (neraca energi, batas beban, logika start-up, aturan urutan prioritas).

### Penghematan relatif terhadap baseline

| Skenario | Sequencing | Flex |
| :--- | ---: | ---: |
| winter | 12,0% | 12,5% |
| spring | 37,1% | 59,4% |
| summer | 2,4% | 2,4% |

Sequencing dengan tiga if/else mendekati hasil optimasi penuh pada winter dan summer, tetapi tertinggal pada spring karena tidak boleh membagi beban antara CHP dan HP.

### Analisis tambahan

- **Konvergensi branch-and-bound** (spring, flex): gap menyempit hingga 0% dan biaya konvergen ke sekitar 1.178,8 EUR pada batas waktu 40 detik.
- **Sensitivitas solver:** pengaruh `mip_gap` terhadap biaya, gap tercapai, jumlah node, dan waktu komputasi.
- **Titik impas harga:** CHP lebih murah daripada HP jika `p_el > p_gas / (η_el + η_th / COP)`.
- **Sensitivitas parametrik (spring):** harga gas, harga listrik, kapasitas tangki, dan faktor koreksi COP, dibandingkan antar strategi.
- **MPC rolling horizon:** `<isi hasil setelah sel MPC dijalankan ulang>`

## Catatan dan Keterbatasan

1. **Urutan sequencing berbeda dari artikel.** Tabel 2 artikel memberi CHP → HP3 → HP2 → HP1 (≤ 2 °C) dan CHP → HP2 → HP3 → HP1 (2–18 °C). Notebook memakai urutan tertukar dengan ambang 275/290 K karena hasilnya cocok dengan `results.txt` penulis.
2. **Penghematan summer 2,4% vs 5,4% di artikel.** Dari `results.txt` penulis sendiri, penghematan summer sekitar 2,7%, jadi angka summer pada Tabel 3 artikel tidak konsisten dengan file hasil di repositori.
3. **Tangki dingin.** Opsi `cool_storage_bug=True` (default untuk validasi) mereplikasi kode penulis, yaitu tangki dingin tanpa neraca antarjam. Artikel menyatakan tangki dingin dimodelkan seperti tangki panas, yang sesuai dengan `cool_storage_bug=False`. MPC dan perbandingannya memakai `False`.
4. **Override tangki.** Baseline summer di `results.txt` hanya bisa direplikasi dengan tangki 1000 kWh, sehingga validasi memakai `E_MAX_OVERRIDE`.
5. **Batas waktu solver** memakai waktu nyata (wall-clock), jadi hasil konvergensi dan titik dengan gap lebih dari 1% dapat berbeda antar mesin.
6. MPC di artikel kemungkinan setara dengan flex (horizon penuh). `run_mpc` di sini adalah tambahan rolling horizon, sehingga tidak langsung sebanding dengan kolom MPC pada Tabel 3 artikel.

## Cara Menjalankan

### Google Colab

1. Unggah notebook ke Colab, atau buka lewat tautan: `<tautan Colab>`.
2. Jalankan semua sel secara berurutan. Data diunduh otomatis dari repositori penulis.

### Lokal

```bash
git clone <url-repositori-ini>
cd <nama-folder>
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install numpy pandas scipy matplotlib openpyxl jupyter
jupyter notebook Teknik_Optimasi_UAS_Kelompok_6_revisi.ipynb
```

Kebutuhan: Python 3.9 atau lebih baru dan SciPy 1.9 atau lebih baru (untuk `scipy.optimize.milp`). Validasi 9 kombinasi memerlukan sekitar 1–3 menit, sedangkan sel MPC jauh lebih lama karena menyelesaikan ratusan MILP. Kurangi `SEEDS` di sel tersebut jika perlu.

## Struktur Repositori

```
.
├── Teknik_Optimasi_UAS_Kelompok_6_revisi.ipynb   # kode utama
├── laporan/                                      # <isi: nama file laporan>
├── salindia/                                     # <isi: nama file salindia>
├── data_mdpi/                                    # dibuat otomatis saat notebook dijalankan
└── README.md
```

## Atribusi dan Lisensi

- Artikel dan metode dari Theisinger, Frank, dan Weigold (Energies, 2024, akses terbuka, CC BY).
- Data masukan (`MDPI_data_Industry_*.xlsx`) dan `results.txt` diunduh dari repositori penulis asli dan bukan milik repositori ini.
- Lisensi kode dalam repositori ini: `<isi, misalnya MIT>`.

## Sitasi

```bibtex
@article{theisinger2024operating,
  title   = {Systematic Development of Application-Oriented Operating Strategies for the Example of an Industrial Heating Supply System},
  author  = {Theisinger, Lukas and Frank, Michael and Weigold, Matthias},
  journal = {Energies},
  volume  = {17},
  number  = {9},
  pages   = {2086},
  year    = {2024},
  doi     = {10.3390/en17092086}
}
```
