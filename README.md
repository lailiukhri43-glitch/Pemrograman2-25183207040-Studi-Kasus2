# Pemrograman2-25183207040-Studi-Kasus2
Nama: Laili Ukhri Jatul Fitri
NPM: 251832070
Kelas: PTI 3A

GAMBAR OUTPUT
<img width="1366" height="768" alt="studi kasus 2" src="https://github.com/user-attachments/assets/416521d6-7821-49a1-8662-f9255ee94f16" />

JAWABAN PERTANYAAN ANALISIS
1. Interface Pembayaran berfungsi sebagai aturan atau kontrak yang harus diterapkan oleh class Tunai dan EWallet. Dengan adanya interface, kedua class memiliki method bayar() meskipun proses pembayarannya berbeda.
2. Program akan mengalami error saat proses kompilasi karena class Tunai belum memenuhi aturan dari interface Pembayaran. Class Tunai wajib mengimplementasikan method bayar() atau harus dinyatakan sebagai abstract class.
