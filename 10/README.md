# Laporan Praktikum Sistem Terdistribusi dan Terdesentralisasi
## Modul 10: Data Terdistribusi (YugabyteDB)

---

### Disusun Oleh
* **Mata Kuliah** : Praktikum Sistem Terdistribusi dan Terdesentralisasi
* **Modul** : Modul 10
* **Topik** : Data Terdistribusi (Implementasi Kluster & Sharding pada YugabyteDB)
* **Nama**  :  Francisco G I dc Corbafo
* **NIM**   : 255410003
* **Kelas** :Informatika-1

---

## 0. Pengantar & Pengunduhan YugabyteDB

### Pembahasan
Data terdistribusi adalah salah satu strategi utama dalam arsitektur sistem modern untuk mencapai **skalabilitas horizontal** dan **ketersediaan tinggi (*high availability*)**. Pada praktikum ini digunakan **YugabyteDB**, sebuah *distributed SQL database* bersifat *open-source* (lisensi Apache 2.0) yang kompatibel dengan PostgreSQL (YSQL) dan Cassandra (YCQL).

YugabyteDB menyediakan dua jalur rilis:
1. **STS (*Standard / Short-Term Support*)**: Dirancang untuk pembaruan cepat dengan fitur-fitur terbaru (*bleeding-edge*).
2. **LTS (*Long-Term Support*)**: Berfokus pada stabilitas jangka panjang, keamanan (*security*), dan dukungan *enterprise*.

Pada praktikum ini dipilih versi **LTS (`V2025.2.3.0`)** untuk lingkungan Linux x86_64 agar kluster berjalan stabil.

### Langkah & Output Terminal
Mengunduh arsip instalasi YugabyteDB LTS:
```bash
mkdir -p ~/master/dbms/yugabytedb ~/software/dbms ~/env/bash/dbms ~/var
cd ~/master/dbms/yugabytedb
wget https://software.yugabyte.com/releases/2025.2.3.0/yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
```

> <img width="1890" height="904" alt="image" src="https://github.com/user-attachments/assets/20be6bfd-0b54-4a67-b40d-eb61e4f948a1" />


---

## 1. Instalasi & Konfigurasi Lingkungan

### Pembahasan
Setelah arsip `.tar.gz` selesai diunduh, dilakukan ekstraksi paket biner dan pemindahan direktori ke lokasi instalasi perangkat lunak (`~/software/dbms/`). Pembuatan *symbolic link* (`yugabytedb -> yugabyte-2025.2.3.0`) bertujuan mempermudah manajemen *path* apabila di kemudian hari dilakukan pembaruan versi tanpa harus mengubah konfigurasi *environment variable*.

Selanjutnya, skrip `post_install.sh` dijalankan untuk memverifikasi integritas pustaka kriptografi (OpenSSL/FIPS) dan menyesuaikan pustaka dinamis. Selain itu, konfigurasi batas sumber daya sistem operasi (`ulimit` pada `/etc/security/limits.conf`) seperti `nofile` ($1048576$) dan `nproc` ($12000$) sangat krusial karena node basis data terdistribusi membuka banyak *file descriptor*, *socket* jaringan antar-node, serta *thread* secara bersamaan.

### Langkah & Output Terminal
1. **Ekstraksi, Pemindahan Direktori, dan Pembuatan Symlink**
   ```bash
   tar -xvf yugabyte-2025.2.3.0-b149-linux-x86_64.tar.gz
   mv yugabyte-2025.2.3.0 ~/software/dbms/
   cd ~/software/dbms
   ln -s yugabyte-2025.2.3.0 yugabytedb
   ls -la yugabyte*
   ```

   > <img width="1641" height="892" alt="image" src="https://github.com/user-attachments/assets/8ce0d3d1-a501-4b73-b675-b593406c6e38" />


2. **Menjalankan `post_install.sh` & Pengecekan `ulimit`**
   ```bash
   cd ~/software/dbms/yugabytedb/bin
   ./post_install.sh
   ```
   Memastikan konfigurasi `/etc/security/limits.conf` memenuhi kebutuhan (misalnya `nofile 1048576`, `nproc 12000`, `core`/`data`/`fsize` `unlimited`) dan melakukan *restart* OS jika ada perubahan.

   > <img width="897" height="840" alt="image" src="https://github.com/user-attachments/assets/99341d1b-634a-41c1-a19e-b8930c370baf" />


3. **Konfigurasi Environment Variables & Verifikasi CLI**
   ```bash
   cat << 'EOF' > ~/env/bash/dbms/yugabytedb
   export PATH="$HOME/software/dbms/yugabytedb/bin:$HOME/software/dbms/yugabytedb/postgres/bin:$HOME/software/dbms/yugabytedb/tools:$PATH"
   EOF

   source ~/env/bash/dbms/yugabytedb
   yugabyted --help
   ```

   > <img width="1335" height="869" alt="image" src="https://github.com/user-attachments/assets/9e5acfb5-1888-471c-980b-5e51c0ff8d83" />
   > <img width="1652" height="535" alt="image" src="https://github.com/user-attachments/assets/371748d4-a4cb-4b47-85ee-b97af2cf1ca9" />



---

## 2. Pembentukan Kluster 3-Node & Konfigurasi Data Placement

### Pembahasan
Pada tahap ini disimulasikan sebuah kluster terdistribusi yang terdiri atas **3 node** pada satu mesin lokal dengan alamat IP *loopback* berbeda (`127.0.0.1`, `127.0.0.2`, dan `127.0.0.3`) serta direktori penyimpanan terpisah (`~/var/node1`, `~/var/node2`, `~/var/node3`).

Setiap node diberi label topologi lokasi (`--cloud_location`) pada wilayah `aws.us-east-2` dengan *Availability Zone* (AZ) yang berbeda (`us-east-2a`, `us-east-2b`, dan `us-east-2c`). Ketika ketiga node telah tergabung menggunakan parameter `--join 127.0.0.1`, kluster otomatis memiliki **Replication Factor (RF) = 3**. Dengan menjalankan `configure data_placement --fault_tolerance=zone`, YugabyteDB mendistribusikan replika *tablet* lintas zona sehingga kluster tetap dapat beroperasi normal (*fault tolerant*) meskipun terjadi kegagalan pada maksimal **1 Availability Zone**.

### Langkah & Output Terminal
1. **Menjalankan Node 1 (`us-east-2a`)**
   ```bash
   yugabyted start --advertise_address=127.0.0.1 \
     --cloud_location=aws.us-east-2.us-east-2a \
     --base_dir=${HOME}/var/node1

   yugabyted status --base_dir=${HOME}/var/node1
   ```

2. **Menjalankan Node 2 (`us-east-2b`) dan Bergabung ke Kluster**
   ```bash
   yugabyted start --advertise_address=127.0.0.2 \
     --base_dir=${HOME}/var/node2 \
     --cloud_location=aws.us-east-2.us-east-2b \
     --join 127.0.0.1

   yugabyted status --base_dir=${HOME}/var/node2
   ```

3. **Menjalankan Node 3 (`us-east-2c`) dan Bergabung ke Kluster**
   ```bash
   yugabyted start --advertise_address=127.0.0.3 \
     --base_dir=${HOME}/var/node3 \
     --cloud_location=aws.us-east-2.us-east-2c \
     --join 127.0.0.1

   yugabyted status --base_dir=${HOME}/var/node3
   ```
   
   <img width="1886" height="920" alt="image" src="https://github.com/user-attachments/assets/4eedbfb8-e310-403f-8d86-8bd9299f8540" />
   <img width="1886" height="878" alt="image" src="https://github.com/user-attachments/assets/82836c46-cb83-46ed-be66-8185340bc08a" />
   <img width="1904" height="883" alt="image" src="https://github.com/user-attachments/assets/7c09443a-4d7b-4df4-af10-a88360e9ec26" />


4. **Mengatur `data_placement` (`fault_tolerance=zone`) & Memantau Web UI**
   ```bash
   yugabyted configure data_placement \
     --base_dir=${HOME}/var/node1 \
     --fault_tolerance=zone
   ```
   
   <img width="1867" height="911" alt="Screenshot 2026-12-03 185055" src="https://github.com/user-attachments/assets/b324ddb5-9813-43cb-b3b2-9e2ed8a6ca97" />
    <img width="1715" height="187" alt="image" src="https://github.com/user-attachments/assets/7f27ca0c-040a-478f-9172-804ac1d08d3e" />
   

---

## 3. Sharding (Range Sharding vs. Hash Sharding) & Analisis `EXPLAIN`

### Pembahasan
YugabyteDB memecah tabel menjadi partisi-partisi logis yang disebut **tablet**. Pemetaan setiap baris ke dalam tablet bersifat deterministik berdasarkan *primary key*. Terdapat dua strategi sharding yang diuji:

1. **Range Sharding (`PRIMARY KEY (id ASC)`)**:
   * Data diurutkan secara terurut berdasarkan nilai *primary key*.
   * Secara *default*, tabel dengan *range sharding* hanya membuat **1 tablet** (`num_tablets = 1`), kecuali ditentukan pembagian awal menggunakan klausa `SPLIT AT VALUES ((3), (6), (9))` yang memecahnya menjadi **4 tablet** ($id \le 3$, $4..6$, $7..9$, dan $\ge 10$).
   * **Analisis `EXPLAIN (ANALYZE, DIST, COSTS OFF)`**:
     * `SELECT * FROM user_range;`: Melakukan *Seq Scan* dan memindai seluruh baris (`Storage Table Rows Scanned: 6`).
     * `SELECT * FROM user_range WHERE id = 1;`: Melakukan *Index Scan* dan hanya membaca tepat **1 baris** (`Storage Table Rows Scanned: 1`).
     * `SELECT * FROM user_range WHERE id > 2 AND id < 6;`: Karena data tersimpan berurutan, *Index Scan* langsung melompat ke rentang yang diminta dan hanya membaca **3 baris** (`Storage Table Rows Scanned: 3`), tanpa memindai baris di luar rentang.
     * Pada tabel `users` yang telah di-*split* menjadi 4 tablet, pencarian baris spesifik (`WHERE user_id = 1`) langsung menuju tablet terkait sehingga waktu eksekusi sangat cepat.

2. **Hash Sharding (`PRIMARY KEY (id HASH)`)**:
   * Nilai *primary key* diproses melalui fungsi *hash* terlebih dahulu sebelum dipetakan ke tablet, sehingga urutan penyimpanan baris tampak acak (`5, 1, 6, 4, 2, 3`) dan beban data tersebar merata mencegah *hotspot*.
   * **Analisis `EXPLAIN (ANALYZE, DIST, COSTS OFF)`**:
     * `SELECT * FROM user_hash;`: Membaca seluruh 6 baris yang ada.
     * `SELECT * FROM user_hash WHERE id = 1;`: Efisien untuk pencarian titik (*point lookup*) karena *hash* dari `id = 1` langsung menunjuk lokasi baris tersebut (`Storage Table Rows Scanned: 1`).
     * `SELECT * FROM user_hash WHERE id > 2 AND id < 6;`: **Tidak efisien untuk *range query***. Karena urutan kunci sudah diacak oleh fungsi *hash*, YugabyteDB terpaksa melakukan *Seq Scan* dan memindai **seluruh 6 baris** (`Storage Table Rows Scanned: 6`) lalu menerapkan *Storage Filter* untuk menyaring 3 baris hasil akhir.

### Langkah & Output SQL (`ysqlsh`)
Masuk ke shell YSQL:
```bash
ysqlsh -h 127.0.0.1 -U yugabyte -d yugabyte
```

1. **Pengujian Range Sharding (`user_range` & `users`)**
   ```sql
   CREATE TABLE user_range (id INT, name VARCHAR(50), PRIMARY KEY(id ASC));
   INSERT INTO user_range VALUES
     (1, 'user range 1'), (2, 'user range 2'), (3, 'user range 3'),
     (4, 'user range 4'), (5, 'user range 5'), (6, 'user range 6');
   SELECT * FROM user_range;

   CREATE TABLE users (
     user_id INT,
     username VARCHAR,
     PRIMARY KEY (user_id ASC)
   ) SPLIT AT VALUES ((3), (6), (9));

   INSERT INTO users VALUES
     (1, 'user 1'), (2, 'user 2'), (3, 'user 3'),
     (4, 'user 4'), (5, 'user 5'), (6, 'user 6');

   SELECT * FROM yb_table_properties('user_range'::regclass);
   SELECT * FROM yb_table_properties('users'::regclass);

   EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range;
   EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id = 1;
   EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_range WHERE id > 2 AND id < 6;
   EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM users WHERE user_id = 1;
   ```

   <img width="850" height="927" alt="image" src="https://github.com/user-attachments/assets/11727ae0-3aa7-489e-ac5d-bf82c3cc5783" />
   <img width="689" height="918" alt="image" src="https://github.com/user-attachments/assets/c7f020f2-ba9f-48af-98d1-efd145441b4e" />
   <img width="689" height="918" alt="image" src="https://github.com/user-attachments/assets/e5e1ef56-dc64-4e65-ba78-69f07190791e" />
   <img width="651" height="887" alt="image" src="https://github.com/user-attachments/assets/297f6b8e-a321-441a-a64a-90004b23a517" />
   <img width="675" height="530" alt="image" src="https://github.com/user-attachments/assets/cc4017ea-fa93-4275-8fcf-b4b0318dd057" />

   

2. **Pengujian Hash Sharding (`user_hash`)**
   ```sql
   CREATE TABLE user_hash (id INT, name VARCHAR, PRIMARY KEY(id HASH));
   INSERT INTO user_hash VALUES
     (1, 'user hash 1'), (2, 'user hash 2'), (3, 'user hash 3'),
     (4, 'user hash 4'), (5, 'user hash 5'), (6, 'user hash 6');
   SELECT * FROM user_hash;

   EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash;
   EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id = 1;
   EXPLAIN (ANALYZE, DIST, COSTS OFF) SELECT * FROM user_hash WHERE id > 2 AND id < 6;
   ```

   <img width="645" height="917" alt="image" src="https://github.com/user-attachments/assets/7a491832-b3aa-4f30-b34a-bb31baa88b2f" />
   <img width="659" height="729" alt="image" src="https://github.com/user-attachments/assets/dd11d595-0844-4199-a140-1e80fd6e2ce4" />

---

## 4. Shutdown Kluster YugabyteDB

### Pembahasan
Setelah seluruh pengujian selesai, setiap proses `yugabyted` pada masing-masing node dihentikan secara bersih (*graceful shutdown*) dengan menyertakan parameter `--base_dir` yang sesuai agar tidak terjadi korup pada data maupun log transaksi.

### Langkah & Output Terminal
```bash
yugabyted stop --base_dir=${HOME}/var/node3
yugabyted stop --base_dir=${HOME}/var/node2
yugabyted stop --base_dir=${HOME}/var/node1
```

<img width="787" height="150" alt="image" src="https://github.com/user-attachments/assets/f6927e96-8740-452c-b599-3386b5c7893b" />


---

## 5. Sertifikasi Yugabyte University (Tugas 2)

### Pembahasan
Sebagai bagian dari pendalaman materi basis data terdistribusi, telah diselesaikan kursus dan ujian sertifikasi pada platform **Yugabyte University** (`https://university.yugabyte.com/`).

* **Nama Sertifikasi** : *[Isi Nama Sertifikasi, misal: YugabyteDB Fundamentals]*
* **Tanggal Perolehan** : *[Isi Tanggal]*
* **Link Verifikasi** : *[Isi URL Sertifikat/Badge jika ada]*

> **📸 Screenshot Bagian Penting 10 — Sertifikat Yugabyte University:**
> ![Sertifikat Yugabyte University](screenshots/11-yugabyte-certificate.png)

---

## Kesimpulan
1. YugabyteDB mampu membentuk kluster terdistribusi multi-node dengan replikasi otomatis (*Replication Factor 3*) dan toleransi kegagalan tingkat *Availability Zone* (`--fault_tolerance=zone`).
2. **Range Sharding** sangat optimal untuk *query* berbasis rentang (`>`, `<`, `BETWEEN`) karena data tersimpan terurut sehingga jumlah baris yang dipindai (*Storage Table Rows Scanned*) sesuai dengan hasil yang dibutuhkan.
3. **Hash Sharding** sangat baik untuk distribusi beban merata dan *point lookup* (`WHERE id = ...`), namun kurang efisien untuk *range query* karena mengharuskan pemindaian penuh (*Seq Scan*) pada tablet.
