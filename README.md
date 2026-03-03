# RSA From Scratch - Python Implementation

Author: Tia Fitria

## 📌 Deskripsi
Program ini merupakan implementasi algoritma RSA (Rivest, Shamir, Adleman) dari awal (from scratch) tanpa menggunakan library kriptografi eksternal.

Program mencakup:
- Pembangkitan kunci (Key Generation)
- Proses enkripsi string
- Proses dekripsi string
- Output step-by-step per karakter

## ⚙️ Cara Menjalankan Program

1. Pastikan Python 3 sudah terinstall
2. Download file `rsa.py`
3. Jalankan perintah berikut di terminal:

```
python rsa.py
```

4. Masukkan pesan ketika diminta
5. Program akan menampilkan:
   - Public Key
   - Private Key
   - Proses Enkripsi
   - Ciphertext
   - Proses Dekripsi
   - Plaintext kembali

## 🧠 Konsep RSA

Enkripsi:
c = m^e mod n

Dekripsi:
m = c^d mod n

Keamanan RSA bergantung pada kesulitan faktorisasi bilangan besar.
