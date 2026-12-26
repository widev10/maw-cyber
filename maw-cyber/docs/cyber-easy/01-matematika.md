# Bab 1: Matematika & Kriptografi 🔢🔐

Banyak orang langsung mundur begitu mendengar kata *matematika* dan *kriptografi*. Padahal, rahasia besar di balik keamanan internet modern hanya bertumpu pada **tiga operasi matematika sederhana** yang sebenarnya sudah kita kenal sejak sekolah dasar.

Di bab ini, kita tidak akan menghafal rumus rumit. Kita akan melihat bagaimana logika sederhana berubah menjadi "gembok digital" yang mustahil dibobol sembarangan.

---

### 1. Bahasa Mesin: Biner & Logika XOR (`^`)
Komputer tidak mengenal huruf A, B, atau C. Komputer hanya mengenal sakelar listrik: **Nyala (`1`)** dan **Mati (`0`)**.

Salah satu operasi paling ajaib dalam kriptografi adalah **XOR (Exclusive OR)**. Aturannya hanya satu:
* Jika dua angka **sama** (`0` dan `0`, atau `1` dan `1`), hasilnya **`0`**.
* Jika dua angka **berbeda** (`0` dan `1`, atau `1` dan `0`), hasilnya **`1`**.

**Mengapa XOR begitu dicintai oleh kriptografer?**
Karena sifatnya yang **bolak-balik (reversibel)**. Jika Anda meng-XOR sebuah pesan rahasia dengan sebuah *Kunci*, pesan itu menjadi acak. Jika hasil acak itu di-XOR lagi dengan *Kunci yang sama*, pesan aslinya langsung kembali!

```text
Pesan Asli (Plaintext)  : 1 0 1 0
Kunci Rahasia (Key)     : 1 1 0 0
--------------------------------- (XOR)
Pesan Acak (Ciphertext) : 0 1 1 0

--- Sekarang kita buka kuncinya ---

Pesan Acak (Ciphertext) : 0 1 1 0
Kunci Rahasia (Key)     : 1 1 0 0
--------------------------------- (XOR)
Pesan Asli Kembali!     : 1 0 1 0
```

> **Pelajaran Penting:** Hampir semua algoritma enkripsi modern (seperti AES) menggunakan prinsip XOR ini di dalam mesinnya untuk mengacak data dengan kecepatan kilat.
> 📖 **Ingin melihat penerapan Biner & XOR dari era telegraf hingga enkripsi AES modern?**  
> Baca selengkapnya di **[Sub-Bab 1.1: Evolusi Biner & Operasi Bitwise](matematika/biner-xor.md)**.

---

### 2. Aritmetika Jam: Modulo (`%`)
Pernahkah Anda menghitung jam? Jika sekarang pukul **10:00**, lalu ditambah **5 jam**, hasilnya bukan 15:00 (pada jam dinding 12-an), melainkan **pukul 3:00**.

Dalam matematika, konsep "berputar kembali setelah mencapai batas tertentu" ini disebut **Modulo**.
* `15 mod 12 = 3` (15 dibagi 12, sisanya adalah **3**).

**Mengapa Modulo penting di keamanan siber?**
1. **Membatasi Ruang Angka:** Komputer memiliki kapasitas memori terbatas. Modulo memastikan angka raksasa tetap berada dalam rentang ukuran bit tertentu (misalnya 256-bit).
2. **Fungsi Satu Arah (*Trapdoor*):** Jika saya memberi tahu Anda `15 mod 12 = 3`, bisakah Anda menebak angka aslinya hanya dari angka `3`? Tidak mudah, karena jawabannya bisa `3`, `15`, `27`, `39`, dan seterusnya! Inilah prinsip dasar pertukaran kunci publik seperti **Diffie-Hellman** dan **RSA**.

---

### 3. Bilangan Prima & Kunci Asimetris (*Public vs Private Key*)
Bagaimana cara Anda mengirim pesan rahasia ke seseorang di belahan dunia lain tanpa pernah bertemu untuk menyerahkan kunci gemboknya?

Jawabannya ada pada **sifat perkalian vs pemfaktoran bilangan prima**:
* **Mudah dilakukan satu arah:** Mengalikan dua bilangan prima besar sangat mudah bagi komputer. Contoh: `17 × 23 = 391`.
* **Sangat sulit dibalik:** Jika saya hanya memberi Anda angka `391` dan meminta Anda mencari dua bilangan prima pembentuknya tanpa kalkulator, Anda harus mencoba membaginya satu per satu.

Bayangkan jika bilangan prima yang dipakai memiliki panjang **600 digit**. Mengalikannya butuh waktu kurang dari 1 milidetik, tetapi memfaktorkannya kembali membutuhkan waktu ribuan tahun bahkan dengan superkomputer.

Dari sinilah lahir konsep:
* **Public Key (Gembok Terbuka):** Boleh dibagikan ke siapa saja untuk mengunci pesan.
* **Private Key (Anak Kunci):** Disimpan rapat oleh Anda sendiri untuk membuka pesan.

---

### 🧪 Coba Sendiri dengan Python (30 Detik!)
Karena website **MAW** ini juga dibangun di atas ekosistem Python, mari lihat bagaimana XOR bekerja secara nyata hanya dalam 4 baris kode:

```python
pesan = "MAW"
kunci = 7  # Kunci rahasia sederhana

# Enkripsi (Mengacak huruf)
terenkripsi = "".join(chr(ord(huruf) ^ kunci) for huruf in pesan)
print("Hasil Enkripsi :", terenkripsi)

# Dekripsi (Mengembalikan dengan kunci yang sama)
terdekripsi = "".join(chr(ord(huruf) ^ kunci) for huruf in terenkripsi)
print("Hasil Dekripsi :", terdekripsi)
```



---

### Kesimpulan Bab 1
Matematika dalam keamanan siber bukanlah tembok penghalang, melainkan **alat bermain logika**:
* **XOR** mengajarkan cara mengacak dan mengembalikan data.
* **Modulo** mengajarkan cara membuat perhitungan yang berputar dan sulit ditebak mundur.
* **Bilangan Prima** mengajarkan cara membuat kunci publik yang aman di internet terbuka.

👉 **Sudah paham cara kerja kuncinya?** Sekarang mari kita bangun "rumah" tempat data dan kunci ini tinggal di **[Bab 2: IT Infrastructure & Development](02-infrastruktur.md)**.

<div id="maw-crypto-lab" style="border: 2px solid #1976D2; border-radius: 10px; padding: 20px; background-color: #0F172A; color: #F8FAFC; margin: 20px 0;">
  <h3 style="margin-top: 0; color: #FFD600;">🧪 Lab Interaktif MAW: Simulasi Enkripsi XOR & Modulo</h3>
  <p style="font-size: 0.9em; color: #CBD5E1;">Ketik pesan dan pilih angka kunci untuk melihat bagaimana komputer mengubah huruf menjadi biner dan mengacaknya secara real-time.</p>

  <div style="display: flex; flex-wrap: wrap; gap: 15px; margin-bottom: 15px;">
    <div style="flex: 2; min-width: 200px;">
      <label for="maw-plaintext" style="display: block; font-weight: bold; margin-bottom: 5px; color: #38BDF8;">1. Pesan Asli (Plaintext):</label>
      <input type="text" id="maw-plaintext" value="MAW" maxlength="20" style="width: 100%; padding: 8px; border-radius: 5px; border: 1px solid #38BDF8; background: #1E293B; color: #FFF; font-family: monospace;">
    </div>

    <div style="flex: 1; min-width: 120px;">
      <label for="maw-key" style="display: block; font-weight: bold; margin-bottom: 5px; color: #FFD600;">2. Kunci Angka (1-255):</label>
      <input type="number" id="maw-key" value="7" min="1" max="255" style="width: 100%; padding: 8px; border-radius: 5px; border: 1px solid #FFD600; background: #1E293B; color: #FFF; font-family: monospace;">
    </div>
  </div>

  <div style="background: #1E293B; padding: 15px; border-radius: 8px; font-family: monospace; font-size: 0.9em; overflow-x: auto;">
    <div style="margin-bottom: 8px;">
      <span style="color: #94A3B8;">Biner Pesan :</span>
      <span id="maw-bin-plain" style="color: #38BDF8;"></span>
    </div>
    <div style="margin-bottom: 8px;">
      <span style="color: #94A3B8;">Biner Kunci :</span>
      <span id="maw-bin-key" style="color: #FFD600;"></span>
    </div>
    <div style="margin-bottom: 12px; border-bottom: 1px dashed #475569; padding-bottom: 8px;">
      <span style="color: #94A3B8;">Hasil XOR   :</span>
      <span id="maw-bin-xor" style="color: #4ADE80;"></span>
    </div>
    <div style="margin-bottom: 6px;">
      <span style="color: #94A3B8;">Ciphertext (Hex) :</span>
      <strong id="maw-cipher-hex" style="color: #FFD600; font-size: 1.1em;"></strong>
    </div>
    <div>
      <span style="color: #94A3B8;">Dekripsi Kembali :</span>
      <strong id="maw-decrypted" style="color: #38BDF8; font-size: 1.1em;"></strong>
    </div>
  </div>
</div>

<script>
  function updateMawCrypto() {
    const textInput = document.getElementById("maw-plaintext").value;
    let keyVal = parseInt(document.getElementById("maw-key").value, 10);

    // Menerapkan konsep Modulo 256 agar kunci tetap dalam batas 1 byte (0-255)
    if (isNaN(keyVal) || keyVal < 0) keyVal = 0;
    const modKey = keyVal % 256;

    const toBin = (num) => num.toString(2).padStart(8, "0");
    const toHex = (num) => num.toString(16).toUpperCase().padStart(2, "0");

    let binPlainArr = [];
    let binKeyArr = [];
    let binXorArr = [];
    let hexCipherArr = [];
    let decryptedText = "";

    for (let i = 0; i < textInput.length; i++) {
      const charCode = textInput.charCodeAt(i);
      const xorVal = charCode ^ modKey;
      const backVal = xorVal ^ modKey;

      binPlainArr.push(toBin(charCode));
      binKeyArr.push(toBin(modKey));
      binXorArr.push(toBin(xorVal));
      hexCipherArr.push(toHex(xorVal));
      decryptedText += String.fromCharCode(backVal);
    }

    document.getElementById("maw-bin-plain").textContent = binPlainArr.join(" ") || "-";
    document.getElementById("maw-bin-key").textContent = binKeyArr.join(" ") || "-";
    document.getElementById("maw-bin-xor").textContent = binXorArr.join(" ") || "-";
    document.getElementById("maw-cipher-hex").textContent = hexCipherArr.join(" ") || "-";
    document.getElementById("maw-decrypted").textContent = decryptedText || "-";
  }

  document.getElementById("maw-plaintext").addEventListener("input", updateMawCrypto);
  document.getElementById("maw-key").addEventListener("input", updateMawCrypto);
  updateMawCrypto();
</script>
