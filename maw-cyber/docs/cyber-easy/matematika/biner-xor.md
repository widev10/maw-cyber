# 1.1 Evolusi Biner & Operasi Bitwise (XOR, Shift, AND/OR) 🧬

Di halaman sebelumnya, kita sudah melihat bagaimana logika **XOR (`^`)** mampu mengacak dan mengembalikan pesan secara instan. 

Dalam ilmu matematika, seluruh operasi pada angka `0` dan `1` ini berada di bawah payung **Aljabar Boolean** dan **Galois Field $GF(2^n)$**. Menariknya, dari operasi sakelar sederhana inilah lahir sistem pertahanan digital sejak era telegraf hingga standar perbankan modern.

---

### Peta Evolusi Implementasi di Cybersecurity

| Tingkat Kompleksitas | Implementasi Cybersecurity | Cara Kerja Singkat |
| :--- | :--- | :--- |
| **Sederhana (Klasik)** | **Vernam Cipher / One-Time Pad (1917)** & **Obfuskasi Malware Dasar** | Meng-XOR teks biner dengan kunci acak sepanjang pesan. Hingga kini, pembuat *malware* masih memakai XOR sederhana untuk menyembunyikan teks mencurigakan (seperti URL *Command & Control*) agar tidak terbaca antivirus statis. |
| **Menengah** | **Hashing (MD5, SHA-256) & CRC32** | Menggunakan kombinasi operasi bitwise (`XOR`, `AND`, `ROTATE/SHIFT`) secara berulang untuk menghancurkan pola input menjadi sidik jari digital tetap (*avalanche effect*). |
| **Paling Rumit (Modern)** | **AES (Advanced Encryption Standard) & ChaCha20** | Menggunakan operasi polinomial di atas **Galois Field $GF(2^8)$** (*SubBytes, ShiftRows, MixColumns*). Ini adalah standar enkripsi militer, perbankan, dan HTTPS/TLS yang mengamankan lalu lintas internet dunia saat ini. |

---

### Bedah Singkat Tiap Tingkatan

#### 1. Tingkat Klasik: One-Time Pad & Trik Malware
Pada tahun 1917, Gilbert Vernam menciptakan metode enkripsi telegraf menggunakan operasi XOR. Jika kuncinya benar-benar acak dan sepanjang pesan, metode ini secara matematis **mustahil dipecahkan**.
* **Relevansi Saat Ini:** Saat nanti Anda belajar *Reverse Engineering* di Bab 4, Anda akan sering menemukan *malware* menyembunyikan string berbahaya dengan melakukan operasi `XOR` menggunakan 1 byte kunci sederhana (misalnya `0x55`).

#### 2. Tingkat Menengah: Operasi Bitwise pada Hashing
Fungsi hash seperti **SHA-256** tidak hanya memakai `XOR`, tetapi mencampurnya dengan:
* **`AND` (`&`) & `OR` (`|`)**: Menyaring dan menggabungkan bit tertentu.
* **`SHIFT` / `ROTATE` (`<<`, `>>`)**: Menggeser posisi bit ke kiri atau ke kanan.
Kombinasi ini menciptakan **Avalanche Effect**—mengubah 1 huruf saja pada input akan mengubah lebih dari 50% hasil output hash-nya.

#### 3. Tingkat Modern: Galois Field $GF(2^8)$ pada AES
Pada algoritma **AES**, setiap blok data 128-bit disusun menjadi matriks $4 \times 4$ byte. Di dalamnya, byte tidak dijumlahkan atau dikalikan seperti angka biasa, melainkan dihitung sebagai **polinomial di atas medan hingga $GF(2^8)$** melalui empat tahap berulang:
1. **SubBytes:** Mengganti byte menggunakan tabel substitusi non-linear (*S-Box*).
2. **ShiftRows:** Menggeser baris matriks secara siklik.
3. **MixColumns:** Mengalikan kolom matriks menggunakan aritmetika polinomial $GF(2^8)$.
4. **AddRoundKey:** Meng-XOR matriks dengan kunci putaran (*round key*).

---

### Navigasi Bab
* ⬅️ [Kembali ke Bab 1: Matematika & Kriptografi](../01-matematika.md)
* ➡️ [Lanjut ke Bab 2: IT Infrastructure & Development](../02-infrastruktur.md)
