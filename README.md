# UAS Machine Learning

## Identitas Mahasiswa

- **Nama:** Cherryl Nazwa Al Aufa
- **NIM:** 241011400041
- **Kelas:** Reg B
- **Mata Kuliah:** Machine Learning
- **Random State:** 41

## Deskripsi Project

Project ini merupakan tugas Ujian Akhir Semester mata kuliah Machine Learning. Pengerjaan dilakukan menggunakan Python dengan menerapkan algoritma K-Means Clustering, Principal Component Analysis (PCA), dan Reinforcement Learning menggunakan Q-Learning.

Implementasi algoritma utama dibuat secara mandiri menggunakan NumPy, Pandas, dan Matplotlib. Pada bagian bonus, hasil implementasi dibandingkan dengan library Scikit-learn.

## A. K-Means Clustering – Data Kopi

Dataset Kopi digunakan untuk mengelompokkan 120 pelanggan berdasarkan dua fitur, yaitu jumlah kunjungan dan belanja.

**Hasil:**
- Jumlah data: 120 pelanggan.
- Jumlah fitur: 2.
- Jumlah cluster terbaik: K = 4.
- Inertia: 23.6910.
- Silhouette Score: 0.6325.

Empat cluster yang dihasilkan memiliki karakteristik pelanggan berbeda, sehingga dapat digunakan untuk menentukan strategi promosi yang sesuai.

## B. PCA dan K-Means – Data Smartphone

Dataset Smartphone berisi 120 data dengan tujuh fitur, yaitu Harga, RAM, Storage, Kamera, Baterai, Berat, dan Layar.

**Hasil PCA:**
- Jumlah komponen utama: 2.
- Explained Variance Ratio PC1: 44.52%.
- Explained Variance Ratio PC2: 34.43%.
- Total Explained Variance: 78.95%.
- Jumlah komponen untuk mempertahankan minimal 80% informasi: 3 komponen.

**Hasil K-Means pada data PCA:**
- Jumlah cluster terbaik: K = 4.
- Inertia: 57.9624.
- Silhouette Score: 0.7101.

Hasil clustering membagi smartphone menjadi empat segmen berdasarkan karakteristik spesifikasinya.

## C. Reinforcement Learning – Q-Learning

Q-Learning diterapkan pada environment GridWorld berbentuk labirin untuk mempelajari jalur dari titik Start (S) menuju Goal (G).

**Hasil utama:**
- Jumlah episode training: 500.
- Alpha: 0.1.
- Gamma: 0.9.
- Epsilon awal: 1.0.
- Epsilon decay: 0.99.
- Epsilon minimum: 0.05.
- Random State: 41.

**Hasil jalur yang dipelajari:**

(0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)

- Jumlah langkah: 10.
- Total reward: 11.
- Melewati lumpur: Tidak.

Agent berhasil menemukan jalur menuju Goal tanpa melewati lumpur dan memperoleh reward yang sama dengan jalur terbaik berdasarkan perhitungan manual.

## D. Pemahaman Konsep

Pembahasan konsep meliputi:
- Supervised Learning, Unsupervised Learning, dan Reinforcement Learning.
- Inertia dan Silhouette Score.
- PCA dan reduksi dimensi.
- Exploration dan Exploitation pada Q-Learning.
- Pengaruh desain reward terhadap perilaku agent.

## Eksperimen Tambahan

Eksperimen dilakukan untuk mengetahui pengaruh perubahan reward lumpur dan hyperparameter terhadap performa Q-Learning.

Variasi reward lumpur yang diuji adalah -1, -2, -5, dan -10. Selain itu, dilakukan pengujian variasi alpha sebesar 0.01, 0.1, dan 0.5 serta epsilon decay sebesar 0.9, 0.99, dan 0.999.

Hasil eksperimen menunjukkan bahwa perubahan reward dan hyperparameter dapat memengaruhi jalur yang dipilih serta performa agent selama proses training.

## Bonus – Perbandingan dengan Scikit-learn

Implementasi mandiri dibandingkan dengan Scikit-learn menggunakan StandardScaler, KMeans, PCA, dan Silhouette Score.

**Hasil perbandingan data Kopi:**
- Inertia implementasi sendiri: 23.691.
- Inertia Scikit-learn: 23.691.
- Silhouette Score kedua implementasi: 0.6325.

**Hasil perbandingan data Smartphone:**
- Explained Variance Ratio PC1: 0.4452.
- Explained Variance Ratio PC2: 0.3443.
- Total Explained Variance: 0.7895.
- Inertia implementasi sendiri: 57.9624.
- Inertia Scikit-learn: 57.9853.
- Silhouette Score implementasi sendiri: 0.7101.
- Silhouette Score Scikit-learn: 0.7091.

Hasil menunjukkan bahwa implementasi mandiri menghasilkan nilai yang sama atau mendekati hasil Scikit-learn.

## Dataset

Dataset yang digunakan dalam project ini:
1. `Kopi_Data.csv`
2. `Smartphone_Data.csv`
3. `Maze_Map.csv`

## Teknologi dan Library

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn (khusus bagian bonus)

## Cara Menjalankan Project

1. Download notebook `tugas_UAS.ipynb` dari repository.
2. Buka Google Colab.
3. Upload notebook dan ketiga dataset CSV.
4. Pastikan file dataset berada pada lokasi yang sesuai dengan path di dalam notebook.
5. Jalankan seluruh cell secara berurutan dari awal hingga akhir.

## Kesimpulan

Melalui project ini, K-Means berhasil digunakan untuk mengelompokkan pelanggan kopi dan data smartphone. PCA berhasil mereduksi tujuh fitur smartphone menjadi dua komponen utama dengan informasi sebesar 78.95%. Sementara itu, Q-Learning berhasil mempelajari jalur terbaik pada labirin dengan 10 langkah dan total reward 11.

Perbandingan dengan Scikit-learn juga menunjukkan bahwa implementasi algoritma yang dibuat secara mandiri telah menghasilkan hasil yang sama atau mendekati hasil library tersebut.

---

**Disusun oleh: Cherryl Nazwa Al Aufa**  
**NIM: 241011400041**  
**Kelas: Reg B**