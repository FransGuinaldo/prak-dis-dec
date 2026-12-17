# LAPORAN PRAKTIKUM MODUL 11
## SISTEM TERDESENTRALISASI, BLOCKCHAIN DAN WEB 3.0

### Identitas Mahasiswa

| Keterangan | Identitas |
|---|---|
| Nama | Francisco Guinaldo Inacio Da Costa C. |
| NIM | 255410003 |
| Mata Kuliah | Sistem Terdistribusi dan Terdesentralisasi |
| Topik | Sistem Terdesentralisasi, Blockchain dan Web 3.0 |
| Modul | 11 |

---

## 1. Tujuan Praktikum

1. Memahami konsep sistem terdesentralisasi, blockchain, dan Web 3.0.
2. Memahami proses pembuatan hash menggunakan algoritma SHA-256.
3. Mempelajari cara kerja blockchain sederhana menggunakan Python.
4. Mengenal jenis-jenis blockchain dan teknologi Ethereum.
5. Memahami penggunaan MetaMask sebagai wallet Ethereum.
6. Mengenal istilah DApps, NFT, DEX, Tokenization, dan Stablecoins.

## 2. Dasar Teori

### 2.1 Sistem Terdesentralisasi

Sistem terdesentralisasi merupakan arsitektur yang membagikan kontrol dan pengambilan keputusan kepada beberapa node yang saling terhubung, bukan hanya bergantung pada satu otoritas pusat.

### 2.2 Blockchain

Blockchain merupakan salah satu teknologi yang digunakan untuk menerapkan sistem terdesentralisasi. Blockchain terdiri dari kumpulan blok data yang saling terhubung menggunakan hash sehingga setiap blok memiliki hubungan dengan blok sebelumnya.

### 2.3 Web 3.0

Web 3.0 merupakan visi perkembangan internet generasi ketiga yang berfokus pada sistem terdesentralisasi, transparansi, serta memberikan kontrol lebih besar kepada pengguna terhadap data pribadi.

## 3. Langkah Praktikum dan Pembahasan

### 3.1 Praktikum Hash SHA-256

Pada praktikum pertama dilakukan pembuatan hash menggunakan bahasa Python dengan library `hashlib`.

Contoh program:

```python
import hashlib

text = "UTDI"
hash_object = hashlib.sha256(text.encode('utf-8'))
hex_dig = hash_object.hexdigest()

print(f"SHA-256 Hash: {hex_dig}")

text = "Fakultas Teknologi Informasi"
hash_object = hashlib.sha256(text.encode('utf-8'))
hex_dig = hash_object.hexdigest()

print(f"SHA-256 Hash: {hex_dig}")
```

**Pembahasan:**

Program tersebut menggunakan algoritma SHA-256 untuk menghasilkan nilai hash dari sebuah teks. Fungsi `encode()` mengubah teks menjadi bentuk byte, sedangkan `hexdigest()` menghasilkan hash dalam bentuk karakter hexadecimal.

Hasil hash dari teks yang berbeda akan menghasilkan nilai yang berbeda. Bahkan perubahan kecil pada teks dapat menghasilkan hash yang sangat berbeda.

**Simpulan Tugas 1:**

Algoritma SHA-256 dapat digunakan untuk menghasilkan identitas unik dari suatu data. Proses hashing bersifat satu arah sehingga nilai hash tidak dapat langsung dikembalikan menjadi teks aslinya.

### 3.2 Membuat Blockchain Sederhana

Pada bagian ini dibuat blockchain sederhana menggunakan Python dengan nama UtdiBlockchain.

Program dibagi menjadi tiga bagian utama:

**A. CoreBlockchain.py**

File ini digunakan untuk membuat struktur blok dan menghitung hash.

```python
import hashlib
import time

class CoreBlockchain:
    def __init__(self, idx, data, previous_hash):
        self.idx = idx
        self.timestamp = time.time()
        self.data = data
        self.previous_hash = previous_hash
        self.nonce = 0
        self.hash = self.count_hash()

    def count_hash(self):
        block_contents = (
            str(self.idx) +
            str(self.timestamp) +
            str(self.data) +
            str(self.previous_hash) +
            str(self.nonce)
        )

        return hashlib.sha256(
            block_contents.encode()
        ).hexdigest()
```

**Penjelasan:**

- `hashlib`: digunakan untuk menghasilkan hash SHA-256.
- `time`: digunakan untuk mencatat waktu pembuatan blok.
- `idx`: menyimpan nomor atau indeks blok.
- `timestamp`: menyimpan waktu pembuatan blok.
- `data`: menyimpan informasi dalam blok.
- `previous_hash`: menyimpan hash dari blok sebelumnya.
- `nonce`: angka yang digunakan dalam proses kriptografi.
- `count_hash()`: menghitung hash berdasarkan seluruh isi blok.

**B. UtdiBlockchain.py**

File ini digunakan untuk mengelola kumpulan blok dalam blockchain.

```python
import CoreBlockchain

class UtdiBlockchain:
    def __init__(self):
        self.chain = []
        self.init_genesis_block()

    def init_genesis_block(self):
        first_block = CoreBlockchain.CoreBlockchain(
            0,
            "Blok Genesis / Awal",
            "0"
        )
        self.chain.append(first_block)

    def add_block(self, new_data):
        last_block = self.chain[-1]

        new_block = CoreBlockchain.CoreBlockchain(
            idx=len(self.chain),
            data=new_data,
            previous_hash=last_block.hash
        )

        self.chain.append(new_block)
```

**Penjelasan:**

- `__init__()` digunakan untuk membuat blockchain kosong.
- `init_genesis_block()` digunakan untuk membuat blok pertama atau Genesis Block.
- `add_block()` digunakan untuk menambahkan blok baru.
- `self.chain[-1]` digunakan untuk mengambil blok terakhir.
- `previous_hash` menghubungkan blok baru dengan hash blok sebelumnya.

**C. blockchain_demo_01.py**

File ini digunakan untuk menjalankan dan menampilkan hasil blockchain.

```python
import UtdiBlockchain

informatika_blockchain = UtdiBlockchain.UtdiBlockchain()

# Membuat 2 data transaksi
informatika_blockchain.add_block(
    "Bambang transfer ke Zaky sebesar 5 koin"
)

informatika_blockchain.add_block(
    "Zaky transfer ke Didik sebesar 10 koin"
)

# Mencetak isi blockchain
for block in informatika_blockchain.chain:
    print(f"Blok #{block.idx}")
    print(f"Data: {block.data}")
    print(f"Hash Sebelumnya: {block.previous_hash}")
    print(f"Hash Sekarang : {block.hash}\n" + "-" * 40)
```

**Pembahasan:**

Program membuat sebuah blockchain yang terdiri dari Genesis Block dan dua blok transaksi. Setiap blok memiliki data, hash sebelumnya, dan hash yang dihasilkan dari isi blok tersebut.

Hash dari blok sebelumnya digunakan sebagai penghubung dengan blok berikutnya sehingga terbentuk rangkaian blockchain.

**Simpulan Tugas 2:**

Ketiga file tersebut memiliki fungsi yang saling berhubungan. `CoreBlockchain.py` digunakan untuk membuat blok, `UtdiBlockchain.py` digunakan untuk mengelola rangkaian blok, sedangkan `blockchain_demo_01.py` digunakan untuk menjalankan dan menampilkan hasil blockchain.

## 4. Pengenalan Blockchain dan Ethereum

### 4.1 Jenis-Jenis Blockchain

1. **Public Blockchain**

   Blockchain yang dapat diakses dan diikuti oleh siapa saja tanpa batasan keanggotaan tertentu.

2. **Private Blockchain**

   Blockchain yang digunakan dalam lingkungan organisasi atau jaringan tertentu. Hanya anggota yang mendapatkan izin yang dapat bergabung.

3. **Consortium Blockchain**

   Blockchain yang digunakan oleh beberapa organisasi dengan akses terbatas kepada anggota yang telah mendapatkan izin.

### 4.2 Ethereum

Ethereum merupakan platform blockchain yang dapat digunakan untuk menjalankan aplikasi terdesentralisasi dan smart contracts.

Untuk menggunakan Ethereum, pengguna membutuhkan account yang dapat dibuat melalui wallet seperti MetaMask.

### 4.3 Instalasi MetaMask

Langkah-langkah penggunaan MetaMask berdasarkan modul:

1. Membuka website resmi MetaMask di https://metamask.io.
2. Memilih instalasi sesuai browser yang digunakan.
3. Menambahkan ekstensi MetaMask ke browser.
4. Membuka MetaMask melalui menu Extensions.
5. Memilih Continue.
6. Memilih Create a new wallet.
7. Membuat password untuk wallet.
8. Menyimpan Secret Recovery Phrase di tempat yang aman.
9. Melakukan validasi Recovery Phrase.
10. Setelah selesai, wallet MetaMask siap digunakan.

**Catatan keamanan:** Secret Recovery Phrase dan password tidak boleh dibagikan kepada orang lain.

### 4.4 Menggunakan Ethereum Sepolia Testnet

Untuk mencoba transaksi blockchain tanpa menggunakan ETH asli, praktikum menggunakan jaringan Ethereum Sepolia.

Langkah-langkahnya:

1. Membuka MetaMask.
2. Masuk ke menu Networks.
3. Mengaktifkan Show test networks.
4. Memilih jaringan Sepolia.
5. Membuka https://faucets.chain.link/.
6. Memilih Ethereum Sepolia.
7. Memasukkan alamat wallet Ethereum.
8. Menghubungkan MetaMask dengan website faucet.
9. Melakukan konfirmasi Signature Request.
10. Memilih Get Tokens.
11. Menunggu sampai proses pengiriman token berhasil.

Token ETH dari testnet tidak memiliki nilai uang nyata dan hanya digunakan untuk keperluan pengujian.

## 5. Tugas 3

### 5.1 Penjelasan Istilah Blockchain

**A. DApps (Decentralized Applications)**

DApps merupakan aplikasi terdesentralisasi yang berjalan menggunakan jaringan blockchain. Aplikasi ini tidak bergantung sepenuhnya pada server pusat karena menggunakan jaringan terdistribusi dan smart contracts.

**B. NFT (Non-Fungible Token)**

NFT merupakan token digital yang memiliki identitas unik dan tidak dapat ditukar secara langsung dengan token lain yang memiliki nilai identik. NFT dapat digunakan untuk mewakili kepemilikan aset digital seperti karya seni, koleksi digital, dan berbagai aset lainnya.

**C. DEX (Decentralized Exchange)**

DEX merupakan platform pertukaran aset kripto secara terdesentralisasi yang memungkinkan pengguna melakukan transaksi langsung melalui smart contracts tanpa bergantung pada perantara terpusat.

**D. Tokenization**

Tokenization merupakan proses mengubah representasi suatu aset menjadi token digital yang dapat dikelola menggunakan teknologi blockchain. Aset tersebut dapat berupa aset digital maupun representasi aset di dunia nyata.

**E. Stablecoins**

Stablecoins merupakan jenis mata uang kripto yang dirancang untuk menjaga kestabilan nilai dengan mengacu pada aset tertentu, misalnya mata uang fiat seperti dolar Amerika Serikat.

### 5.2 Peranti Pengembangan untuk Membangun DApps di Ethereum

Jika akan membangun aplikasi terdesentralisasi (DApps) di Ethereum, salah satu peranti pengembangan yang dapat digunakan adalah **Remix IDE**.

Remix IDE merupakan lingkungan pengembangan berbasis web yang digunakan untuk menulis, menguji, melakukan kompilasi, dan melakukan deployment smart contracts menggunakan bahasa Solidity.

Alasan memilih Remix IDE:

1. **Mudah digunakan**

   Remix IDE dapat digunakan langsung melalui browser sehingga tidak membutuhkan instalasi lingkungan pengembangan yang rumit.

2. **Mendukung Solidity**

   Remix IDE mendukung bahasa Solidity yang digunakan untuk membuat smart contracts pada Ethereum.

3. **Memiliki fitur Compiler**

   Tersedia fitur untuk melakukan kompilasi kode Solidity sehingga dapat diketahui apakah program memiliki kesalahan.

4. **Memiliki fitur Deployment**

   Smart contracts dapat diuji dan di-deploy melalui lingkungan pengembangan yang tersedia.

5. **Terintegrasi dengan MetaMask**

   Remix IDE dapat dihubungkan dengan MetaMask untuk melakukan pengujian dan deployment pada jaringan Ethereum yang dipilih.

6. **Mendukung pengujian Smart Contracts**

   Program dapat diuji terlebih dahulu sebelum digunakan pada jaringan blockchain yang sebenarnya.

Dengan menggunakan Remix IDE, proses pengembangan DApps menjadi lebih mudah karena berbagai kebutuhan pengembangan smart contracts sudah tersedia dalam satu lingkungan kerja.

## 6. Kesimpulan

Berdasarkan praktikum Modul 11, dapat dipahami bahwa sistem terdesentralisasi merupakan konsep yang memungkinkan kontrol dan pengambilan keputusan dilakukan oleh beberapa node dalam jaringan.

Blockchain merupakan salah satu teknologi untuk menerapkan sistem tersebut dengan menggunakan hash sebagai penghubung antarblok. Melalui implementasi Python, dapat dipelajari proses pembuatan Genesis Block, penambahan blok baru, serta hubungan hash antara satu blok dengan blok lainnya.

Selain itu, Ethereum merupakan salah satu platform blockchain yang mendukung pengembangan aplikasi terdesentralisasi. MetaMask digunakan sebagai wallet untuk mengakses jaringan Ethereum, sedangkan Sepolia Testnet dapat digunakan untuk melakukan pengujian menggunakan token yang tidak memiliki nilai uang nyata.

Dari praktikum ini juga diperoleh pemahaman mengenai DApps, NFT, DEX, Tokenization, Stablecoins, serta penggunaan Remix IDE sebagai salah satu peranti pengembangan smart contracts.

## 7. Dokumentasi Praktikum


### 7.1 Hasil Program Hash SHA-256

<img width="1620" height="677" alt="image" src="https://github.com/user-attachments/assets/398feaaa-80b5-4d7e-b378-355c5025c12d" />


### 7.2 Hasil Program Blockchain

<img width="1013" height="778" alt="image" src="https://github.com/user-attachments/assets/1ba1f368-147a-4321-92b4-7568fa39d9cf" />
<img width="1128" height="479" alt="image" src="https://github.com/user-attachments/assets/24217114-9dd6-4a39-b36a-9c5284cf9da0" />
<img width="1107" height="393" alt="image" src="https://github.com/user-attachments/assets/b0992d6d-8325-4413-9c39-cc8d4be5e216" />
<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/77d952cd-00e2-4a5a-be51-f9dd95ebe8f1" />


### 7.3 Instalasi MetaMask
<img width="1193" height="652" alt="image" src="https://github.com/user-attachments/assets/cee5904e-8616-4747-b7fc-cc3163428ede" />


### 7.4 Pembuatan Wallet MetaMask

<img width="1193" height="652" alt="image" src="https://github.com/user-attachments/assets/d85a49d7-66f8-492e-8023-4966ba342a78" />
<img width="458" height="584" alt="Screenshot 2026-12-17 103506" src="https://github.com/user-attachments/assets/1ba77f81-5d93-4b0f-a84b-e3769abf0487" />
<img width="556" height="668" alt="Screenshot 2026-12-17 103522" src="https://github.com/user-attachments/assets/f47ab2ae-0b7f-4c0a-95d6-42b57ffddcea" />
<img width="418" height="628" alt="Screenshot 2026-12-17 103542" src="https://github.com/user-attachments/assets/66c9124c-891c-4dde-a486-df9ba62bc91d" />
<img width="470" height="621" alt="Screenshot 2026-12-17 103553" src="https://github.com/user-attachments/assets/99708f75-4869-4810-8335-b27d7188a55c" />
<img width="605" height="845" alt="Screenshot 2026-12-17 103632" src="https://github.com/user-attachments/assets/d7ec7154-980c-4bf3-8619-e4ce86cc36be" />




### 7.5 Pengaturan Ethereum Sepolia

<img width="1111" height="547" alt="Screenshot 2026-12-17 104342" src="https://github.com/user-attachments/assets/f013063b-8eb6-4b88-86f8-bf56e54636b1" />
<img width="329" height="311" alt="image" src="https://github.com/user-attachments/assets/85898ee1-4d2c-4f0d-9dac-4f92569b4ffc" />
<img width="329" height="311" alt="Screenshot 2026-12-17 110505" src="https://github.com/user-attachments/assets/5c37cd40-ad2b-4971-8628-b8c53f61287d" />
<img width="624" height="267" alt="image" src="https://github.com/user-attachments/assets/efedff9f-04b0-41ee-85ec-f1093a380937" />




### 7.6 Hasil Permintaan Token Testnet

<img width="1142" height="745" alt="Screenshot 2026-12-17 104418" src="https://github.com/user-attachments/assets/9488ecd1-8bb9-4678-98c8-58434e18438a" />
<img width="1069" height="651" alt="Screenshot 2026-12-17 104438" src="https://github.com/user-attachments/assets/35340867-c046-4806-85bf-fd1fc7d38e25" />
<img width="1841" height="768" alt="Screenshot 2026-12-17 104537" src="https://github.com/user-attachments/assets/53b664f1-dc37-4086-9770-266fad7ae88c" />
<img width="1870" height="729" alt="Screenshot 2026-12-17 104626" src="https://github.com/user-attachments/assets/9d5db68c-a9ac-4fc1-ae7d-561c0a30a6a3" />
<img width="1198" height="857" alt="Screenshot 2026-12-17 104755" src="https://github.com/user-attachments/assets/b2b8c4d4-1373-43b8-b99e-087a8c322939" />


---

**Mata Kuliah:** Sistem Terdistribusi dan Terdesentralisasi  
**Modul:** 11  
**Topik:** Sistem Terdesentralisasi, Blockchain dan Web 3.0
