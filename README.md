# Pattern Recognition Final Project

## Program Food Estate & Swasembada Pangan: Deteksi Penyakit Daun Padi

Final project mata kuliah **Pengenalan Pola** untuk klasifikasi penyakit daun padi berbasis citra.

Anggota:

- Pison Golda Mountera (24/543770/PA/23107)
- Indratanaya Budiman (24/534784/PA/22683)

Kelas: KOMA

## Ringkasan

Project ini menggunakan **Rice Leaf Diseases Dataset** dari Kaggle/UCI untuk mengklasifikasikan tiga penyakit daun padi:

- `Bacterial leaf blight`
- `Brown spot`
- `Leaf smut`

Tema aplikatif diarahkan pada konteks ketahanan pangan Indonesia, khususnya kebutuhan monitoring tanaman pada agenda food estate dan swasembada pangan. Fokus teknis tetap pada implementasi pengenalan pola, bukan klaim kebijakan.

Pipeline utama memakai fitur **handcrafted**, sesuai instruksi tugas yang tidak memperbolehkan penggunaan fitur konvolusi saja. Fitur yang digunakan meliputi histogram warna HSV, momen warna, Local Binary Pattern, HOG, rasio warna/lesi sederhana, serta statistik edge dan contour.

## File Utama

- `rice_leaf_disease_pattern_recognition.ipynb`  
  Notebook utama berisi EDA, ekstraksi fitur, pencarian model sistematis, evaluasi, confusion matrix, interpretasi fitur, dan ringkasan hasil.

- `requirements.txt`  
  Daftar dependency Python.

- `archive-kaggle/rice_leaf_diseases/`  
  Folder dataset lokal hasil ekstraksi Kaggle. Folder ini diabaikan Git.

- `archive-kaggle/laporan_penelitian.tex`  
  Laporan penelitian akademik dalam format LaTeX. Folder ini diabaikan Git.

## Hasil Eksperimen

Seleksi model dilakukan berdasarkan stratified cross-validation pada data training. Holdout test hanya digunakan untuk evaluasi akhir.

Konfigurasi terbaik:

- Feature set: warna, tekstur, dan lesi
- Model: Extra Trees Classifier
- Jumlah fitur: 96
- CV balanced accuracy training: `0.929`
- Holdout balanced accuracy: `0.792`
- Holdout macro F1: `0.788`
- Repeated CV balanced accuracy: `0.870 +/- 0.061`

Interpretasi: pipeline berhasil membedakan pola penyakit pada dataset ini, tetapi dataset kecil sehingga hasil belum boleh dianggap siap produksi lapangan.

## Cara Menjalankan

1. Pastikan dataset sudah diekstrak ke:

   ```text
   archive-kaggle/rice_leaf_diseases
   ```

2. Install dependency:

   ```bash
   pip install -r requirements.txt
   ```

3. Jalankan notebook:

   ```bash
   jupyter notebook rice_leaf_disease_pattern_recognition.ipynb
   ```

Atau eksekusi ulang dari terminal:

```bash
jupyter nbconvert --to notebook --execute --inplace rice_leaf_disease_pattern_recognition.ipynb
```

## Catatan Git

Folder `archive-kaggle/` diabaikan dari Git karena berisi dataset, arsip Kaggle, generator lokal, dan laporan kerja tambahan. README tetap berada di root agar informasi project tetap tersedia di repository.
