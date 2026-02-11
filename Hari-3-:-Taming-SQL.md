# 🎯 Hari 3: Taming the SQL

**Durasi Total:** 120 Menit  
**Aplikasi:** BPJS Monolith Application  
**Target:** Mengoptimalkan query dari slow/vulnerable menjadi fast, secure, dan scalable

---

## 📋 Persiapan Awal (10 Menit)

Sebelum memulai, pastikan environment sudah siap dengan data yang **masif** untuk simulasi realistic.

### ✅ Checklist Persiapan

1. **Aplikasi sudah berjalan**

2. **Database sudah berisi data masif (disesuaikan dengan kemampuan devices peserta)**
   - Peserta: 10,000 records
   - Faskes: 100 records  
   - Klaim: 10,000 records
   - Pembayaran: 10,000 records

3. **minta bantuan antigravity untuk tambah data (jika belum ada data)**

---

## 🎯 Level 1: BASIC - Menemukan dan Memperbaiki N+1 Query (40 Menit)

### 📖 Konsep Dasar: Apa itu N+1 Query Problem?

**N+1 Query** adalah anti-pattern di mana aplikasi melakukan:
- **1 query** untuk mendapatkan list data utama
- **N queries** tambahan di dalam loop untuk setiap item (untuk data relasi)

#### Analogi Sederhana

```
❌ N+1 QUERY (Cara Lambat):
Anda di kelas, ingin tahu alamat 30 murid.

Langkah 1: Minta daftar nama 30 murid       → 1 query
Langkah 2: Tanya alamat murid #1            → 1 query  
Langkah 3: Tanya alamat murid #2            → 1 query
...
Langkah 31: Tanya alamat murid #30          → 1 query

TOTAL: 31 queries! 😱 Waktu: 31 × 10ms = 310ms

✅ CARA BENAR (JOIN):
Langkah 1: Minta daftar nama + alamat sekaligus → 1 query

TOTAL: 1 query! 🚀 Waktu: 15ms
```

---

### 🔍 Step 1: Temukan N+1 di Project (15 Menit)

#### 💬 Prompt untuk Antigravity

```
@workspace Scan seluruh project untuk menemukan SEMUA N+1 Query Problem.

N+1 terjadi ketika:
- Ada query database di dalam loop/forEach/map
- Setiap iterasi melakukan query terpisah ke database
- Biasanya untuk mengambil data relasi (foreign key)

Untuk setiap temuan:
1. File dan fungsi mana?
2. Berapa total query yang dijalankan? (hitung: 1 + N)
3. Tunjukkan baris kode yang bermasalah
4. Seberapa parah dampaknya?

Urutkan dari yang paling parah (query terbanyak).
```

#### 🎯 Expected Output

Antigravity akan menemukan pola seperti:

```javascript
// ❌ CONTOH N+1 di Dashboard API
// File: src/app.js atau dashboard-service/src/app.js

app.get('/api/dashboard/klaim-by-faskes', (req, res) => {
  // Query #1: Ambil semua faskes
  const faskesList = db.prepare('SELECT id, nama FROM faskes').all();
  
  // Query #2-111: untuk 110 faskes
  const result = faskesList.map(faskes => {
    const klaimCount = db.prepare(
      'SELECT COUNT(*) as total FROM klaim WHERE faskes_id = ?'
    ).get(faskes.id);
    
    return {
      faskes_nama: faskes.nama,
      total_klaim: klaimCount.total
    };
  });
  
  res.json(result);
});

// TOTAL QUERY: 1 + 110 = 111 queries! 😱
```

---

### 🔧 Step 2: Fix N+1 dengan JOIN (15 Menit)

#### 💬 Prompt untuk Antigravity

```
@workspace Perbaiki SEMUA N+1 query yang ditemukan.

Untuk setiap N+1, tunjukkan:

1. **KODE SEBELUM** — yang bermasalah
   Tambahkan komentar untuk menunjukkan jumlah query
   
2. **KODE SESUDAH** — yang optimal menggunakan SQL JOIN
   
3. **Penjelasan SQL JOIN**
   - INNER JOIN / LEFT JOIN? Kenapa?
   - Bagaimana JOIN bekerja?
   
4. **Perbandingan Performa**
   - Berapa query sebelum vs sesudah?
   - Estimasi waktu eksekusi

Pastikan hasil data identik!
```

#### 🎯 Expected Output

```javascript
// ✅ SOLUSI: 1 Query dengan JOIN + GROUP BY
app.get('/api/dashboard/klaim-by-faskes', (req, res) => {
  const result = db.prepare(`
    SELECT 
      f.nama as faskes_nama,
      COUNT(k.id) as total_klaim
    FROM faskes f
    LEFT JOIN klaim k ON f.id = k.faskes_id
    GROUP BY f.id, f.nama
    ORDER BY total_klaim DESC
  `).all();
  
  res.json(result);
});

// TOTAL QUERY: 1 query! 🚀
// IMPROVEMENT: 111 queries → 1 query (99% lebih cepat!)
```

**Penjelasan LEFT JOIN:**
- `LEFT JOIN` digunakan karena kita ingin tampilkan **semua faskes**, termasuk yang belum punya klaim
- `INNER JOIN` hanya akan tampilkan faskes yang sudah punya klaim
- `GROUP BY` untuk agregasi COUNT per faskes

---

### ✅ Step 3: Testing dan Verifikasi (10 Menit)

#### 💬 Prompt untuk Antigravity

```
Buatkan test sederhana untuk memverifikasi:
1. Hasil data sebelum dan sesudah identik
2. Jumlah query benar-benar berkurang
3. Waktu eksekusi lebih cepat

Gunakan console.time() untuk benchmark.
```

#### 🎯 Expected Output

```javascript
// Test script: test-n1-fix.js
const Database = require('better-sqlite3');
const db = new Database('./bpjs.db');

console.log('🧪 Testing N+1 Fix...\n');

// Test 1: Old way (N+1)
console.time('❌ N+1 Method');
let queryCount = 0;

const faskes = db.prepare('SELECT id, nama FROM faskes').all();
queryCount++;

const oldResult = faskes.map(f => {
  const count = db.prepare(
    'SELECT COUNT(*) as total FROM klaim WHERE faskes_id = ?'
  ).get(f.id);
  queryCount++;
  
  return { faskes_nama: f.nama, total_klaim: count.total };
});

console.timeEnd('❌ N+1 Method');
console.log(`   Queries: ${queryCount}`);
console.log(`   Results: ${oldResult.length}\n`);

// Test 2: Optimized way (JOIN)
console.time('✅ JOIN Method');
const newResult = db.prepare(`
  SELECT 
    f.nama as faskes_nama,
    COUNT(k.id) as total_klaim
  FROM faskes f
  LEFT JOIN klaim k ON f.id = k.faskes_id
  GROUP BY f.id, f.nama
  ORDER BY f.nama
`).all();

console.timeEnd('✅ JOIN Method');
console.log(`   Queries: 1`);
console.log(`   Results: ${newResult.length}\n`);

// Verify same results
const oldSorted = oldResult.sort((a,b) => 
  a.faskes_nama.localeCompare(b.faskes_nama)
);

const match = oldSorted.every((item, i) => 
  item.faskes_nama === newResult[i].faskes_nama &&
  item.total_klaim === newResult[i].total_klaim
);

console.log(`✅ Results Match: ${match ? 'YES' : 'NO'}`);
```

**Perintah menjalankan:**
```bash
node test-n1-fix.js
```

---

## 🎯 Level 2: INTERMEDIATE - Optimasi Slow Query (40 Menit)

### 📖 Konsep: Jenis-jenis Slow Query

Query lambat biasanya disebabkan oleh:
1. **Correlated Subquery** - SELECT di dalam SELECT
2. **Full Table Scan** - Query tanpa WHERE atau tanpa index
3. **LIKE tanpa anchoring** - `LIKE '%text%'` tidak bisa pakai index
4. **ORDER BY tanpa index** - Sorting manual di memory
5. **SELECT * (All Columns)** - Mengambil data yang tidak perlu
6. **Inefficient Filtering** - Menggunakan HAVING untuk filter baris (seharusnya WHERE)

---

### 🔍 Step 4: Temukan Slow Query (15 Menit)

#### 💬 Prompt untuk Antigravity

```
@workspace Analisis SEMUA query di project ini dan temukan SLOW QUERY patterns:

1. **Correlated subquery** (SELECT di dalam SELECT)
2. **Query tanpa WHERE** pada tabel besar (>10k records)
3. **LIKE '%text%'** tanpa index
4. **ORDER BY** pada kolom tanpa index
5. **SELECT *** pada tabel dengan banyak kolom
6. **WHERE vs HAVING** usage
7. **EXISTS vs IN** patterns

Untuk setiap temuan:
- Tunjukkan query yang bermasalah
- Jelaskan KENAPA lambat (gunakan analogi sederhana)
- Berikan query yang sudah dioptimasi
- Estimasi improvement (berapa kali lebih cepat)

Fokus pada tabel dengan data terbanyak: klaim, pembayaran, peserta.
```

#### 🎯 Expected Output

```sql
-- ❌ SLOW QUERY #1: Correlated Subquery
-- File: dashboard API endpoint
-- Problem: Subquery dijalankan untuk SETIAP row (10,000 kali!)

SELECT 
  p.id,
  p.nama,
  (SELECT COUNT(*) FROM klaim WHERE peserta_id = p.id) as total_klaim,
  (SELECT SUM(biaya) FROM klaim WHERE peserta_id = p.id) as total_biaya
FROM peserta p
WHERE p.status = 'Aktif';

-- Waktu: ~2-5 detik untuk 10,000 peserta
-- Queries: 1 + (10,000 × 2) = 20,001 queries!
```

```sql
-- ❌ SLOW QUERY #2: Full Table Scan pada LIKE
-- File: peserta search endpoint
-- Problem: LIKE '%nama%' tidak bisa pakai index

SELECT * FROM pembayaran 
WHERE peserta_id IN (
  SELECT id FROM peserta WHERE nama LIKE '%Budi%'
)
ORDER BY tanggal_bayar DESC;

-- Waktu: ~1-3 detik
-- Scan: 20,000 rows tanpa index
```

```sql
-- ❌ SLOW QUERY #3: SELECT * & Inefficient Filtering
-- File: report endpoint
-- Problem: Ambil semua kolom & filter di akhir

SELECT * FROM pembayaran
GROUP BY peserta_id
HAVING status = 'Lunas';

-- Masalah:
-- 1. SELECT * : boros bandwidth/IO
-- 2. HAVING : filter setelah grouping (lambat!)
-- Seharusnya WHERE status = 'Lunas' dulu baru Grouping
```

---

### 🔧 Step 5: Optimasi Step-by-Step (15 Menit)

#### 💬 Prompt untuk Antigravity

```
Untuk SETIAP slow query yang ditemukan, tunjukkan transformasi step by step:

**FORMAT:**

### Query #[N]: [Deskripsi Singkat]

#### 📊 Query Original (Lambat)
```sql
[query asli]
```
- **Waktu:** X detik
- **Problem:** [jelaskan kenapa lambat]

#### 🔄 Transformasi Step-by-Step

**Step 1:** [Langkah pertama - misal: ubah subquery jadi JOIN]
```sql
[query intermediate]
```

**Step 2:** [Langkah kedua - misal: tambah GROUP BY]
```sql
[query intermediate]
```

**Step 3:** [Langkah ketiga - misal: tambah index]
```sql
[query final]
```

#### ✅ Query Akhir (Cepat)
```sql
[query optimized]
```
- **Waktu:** Y ms
- **Improvement:** [X / Y] kali lebih cepat

#### 💡 Penjelasan
[Jelaskan dengan analogi sederhana kenapa versi baru lebih cepat]
```

#### 🎯 Expected Output

```
### Query #1: Dashboard Total Klaim per Peserta

#### 📊 Query Original (Lambat)
```sql
SELECT 
  p.id,
  p.nama,
  (SELECT COUNT(*) FROM klaim WHERE peserta_id = p.id) as total_klaim,
  (SELECT SUM(biaya) FROM klaim WHERE peserta_id = p.id) as total_biaya
FROM peserta p
WHERE p.status = 'Aktif';
```
- **Waktu:** ~3000ms
- **Problem:** Subquery correlated - dijalankan 10,000 kali (1 per row)

---

#### 🔄 Transformasi Step-by-Step

**Step 1: Ubah Subquery → JOIN**
```sql
SELECT 
  p.id,
  p.nama,
  k.total_klaim,
  k.total_biaya
FROM peserta p
LEFT JOIN (
  SELECT 
    peserta_id,
    COUNT(*) as total_klaim,
    SUM(biaya) as total_biaya
  FROM klaim
  GROUP BY peserta_id
) k ON p.id = k.peserta_id
WHERE p.status = 'Aktif';
```
*Subquery sekarang hanya dijalankan 1 kali, lalu hasilnya di-JOIN*

**Step 2: Tambah Index untuk WHERE**
```sql
CREATE INDEX idx_peserta_status ON peserta(status);
CREATE INDEX idx_klaim_peserta ON klaim(peserta_id);
```

**Step 3: Verifikasi dengan EXPLAIN**
```sql
EXPLAIN QUERY PLAN [query di Step 1]
```

---

#### ✅ Query Akhir (Cepat)
```sql
SELECT 
  p.id,
  p.nama,
  COALESCE(k.total_klaim, 0) as total_klaim,
  COALESCE(k.total_biaya, 0) as total_biaya
FROM peserta p
LEFT JOIN (
  SELECT 
    peserta_id,
    COUNT(*) as total_klaim,
    SUM(biaya) as total_biaya
  FROM klaim
  GROUP BY peserta_id
) k ON p.id = k.peserta_id
WHERE p.status = 'Aktif';
```
- **Waktu:** ~50ms
- **Improvement:** 60x lebih cepat!

---

#### 💡 Penjelasan

**Analogi:**

❌ **Correlated Subquery** = Anda di perpustakaan, untuk setiap buku yang dipinjam, Anda ke ruang arsip untuk cek jumlah halaman. Bolak-balik 10,000 kali!

✅ **Subquery + JOIN** = Anda bikin daftar lengkap semua buku + jumlah halaman SEKALI, lalu tinggal match dengan daftar peminjaman. Cukup 1 trip ke ruang arsip!

**Kenapa JOIN lebih cepat?**
- Subquery correlated: O(N × M) - nested loop
- JOIN: O(N + M) - hash join / merge join
```

---

### 🔧 Step 5b: Specific Optimization Techniques (20 Menit)

Selain transformasi struktur query, ada beberapa teknik spesifik yang wajib dikuasai.

#### 💬 Prompt untuk Antigravity

```
@workspace Tunjukkan contoh kode di project ini yang melanggar best practice SQL berikut, lalu perbaiki:

1. **SELECT * vs Specific Columns**
2. **WHERE vs HAVING**
3. **EXISTS vs IN**
4. **Wildcard Optimization (LIKE)**
5. **Avoid Functions on Indexed Columns**

Jelaskan kenapa versi "fixed" lebih baik secara teknis.
```

#### 🎯 Expected Output & Penjelasan

#### 1️⃣ SELECT * vs Specific Columns

❌ **Bad:**
```sql
SELECT * FROM peserta;
```
*Boros IO & Network. Jika tabel punya 50 kolom tapi cuma butuh nama, kenapa ambil semua?*

✅ **Good:**
```sql
SELECT id, nama, no_bpjs FROM peserta;
```

#### 2️⃣ WHERE vs HAVING

❌ **Bad:**
```sql
SELECT status, COUNT(*) 
FROM peserta 
GROUP BY status 
HAVING status = 'Aktif';
```
*Database mengelompokkan DULU semua data (Aktif, Nonaktif, dll), baru membuang yang tidak perlu.*

✅ **Good:**
```sql
SELECT status, COUNT(*) 
FROM peserta 
WHERE status = 'Aktif'
GROUP BY status;
```
*Database membuang data sampah DULU, baru kerja berat (grouping). Filter early!*

#### 3️⃣ EXISTS vs IN

❌ **Bad:**
```sql
SELECT * FROM peserta 
WHERE id IN (SELECT peserta_id FROM klaim);
```
*Database mengambil SEMUA ID dari tabel klaim dulu.*

✅ **Good:**
```sql
SELECT * FROM peserta p
WHERE EXISTS (SELECT 1 FROM klaim k WHERE k.peserta_id = p.id);
```
*Database berhenti mencari saat menemukan 1 match pertama. "Short-circuit" evaluation.*

#### 4️⃣ Wildcard Optimization

❌ **Bad:**
```sql
WHERE nama LIKE '%Budi%'
```
*Diawali wildcard = Index mati total. Full Table Scan.*

✅ **Good:**
```sql
WHERE nama LIKE 'Budi%'
```
*Diawali teks = Bisa pakai Index (Range Scan).*

#### 5️⃣ Function on Indexed Columns

❌ **Bad:**
```sql
WHERE date(created_at) = '2024-02-10'
```
*Fungsi di kolom (`date()`) membunuh index! Database harus hitung fungsi untuk tiap baris.*

✅ **Good:**
```sql
WHERE created_at >= '2024-02-10 00:00:00' 
  AND created_at <= '2024-02-10 23:59:59'
```
*Bandingkan kolom murni dengan range value. Index aman.*


---

### ✅ Step 6: Implementasi dan Benchmark (10 Menit)

#### 💬 Prompt untuk Antigravity

```
Buatkan script benchmark untuk membandingkan:
1. Query original vs optimized
2. Tampilkan waktu eksekusi masing-masing
3. Verifikasi hasil identik
4. Tunjukkan EXPLAIN QUERY PLAN untuk kedua versi

Format output yang mudah dibaca.
```

---

## 🎯 Level 3: ADVANCED - Pagination, Indexing & Security (40 Menit)

### 🔍 Step 7: Implementasi Pagination (12 Menit)

#### 📖 Konsep: Kenapa Pagination Penting?

**Problem:** Endpoint yang return SEMUA data
```javascript
app.get('/api/pembayaran', (req, res) => {
  const data = db.prepare('SELECT * FROM pembayaran').all();
  res.json(data); // 60,000 records! 😱
});
```

**Dampak:**
- Response 10-50 MB
- Frontend crash
- Memory server penuh
- User hanya lihat 20 rows pertama!

---

#### 💬 Prompt untuk Antigravity

```
@workspace Implementasikan pagination yang bisa dipakai di SEMUA endpoint.

**Requirements:**

1. **Helper Function** untuk pagination logic
2. **Query Parameters:** 
   - `?page=1` (default: 1)
   - `?limit=20` (default: 20, max: 100)
   
3. **Response Format:**
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 60000,
    "totalPages": 3000,
    "hasNext": true,
    "hasPrev": false
  }
}
```

4. **Implementasi di minimal 2 endpoint berbeda:**
   - GET /api/pembayaran
   - GET /api/klaim

5. **Jelaskan cara kerja LIMIT dan OFFSET di SQL**

Buat kode yang reusable dan mudah dipahami!
```

#### 🎯 Expected Output

```javascript
// helpers/pagination.js

/**
 * Pagination Helper
 * 
 * ANALOGI: Buku dengan 3000 halaman
 * - page: halaman ke berapa yang mau dibaca
 * - limit: berapa baris per halaman
 * - offset: loncat ke baris ke berapa
 * 
 * Contoh: page=5, limit=20
 * - offset = (5-1) × 20 = 80
 * - SQL: LIMIT 20 OFFSET 80
 * - Artinya: skip 80 baris pertama, ambil 20 berikutnya
 */

function paginate(query, params) {
  const page = Math.max(1, parseInt(params.page) || 1);
  const limit = Math.min(100, Math.max(1, parseInt(params.limit) || 20));
  const offset = (page - 1) * limit;
  
  return {
    page,
    limit,
    offset,
    sql: `${query} LIMIT ${limit} OFFSET ${offset}`
  };
}

function buildPaginationMeta(total, page, limit) {
  const totalPages = Math.ceil(total / limit);
  
  return {
    page,
    limit,
    total,
    totalPages,
    hasNext: page < totalPages,
    hasPrev: page > 1
  };
}

module.exports = { paginate, buildPaginationMeta };
```

```javascript
// Implementasi di endpoint

const { paginate, buildPaginationMeta } = require('./helpers/pagination');

app.get('/api/pembayaran', (req, res) => {
  // 1. Get total count
  const { total } = db.prepare('SELECT COUNT(*) as total FROM pembayaran').get();
  
  // 2. Build paginated query
  const paginationInfo = paginate(
    'SELECT * FROM pembayaran ORDER BY tanggal_bayar DESC',
    req.query
  );
  
  // 3. Execute query
  const data = db.prepare(paginationInfo.sql).all();
  
  // 4. Build response
  res.json({
    data,
    pagination: buildPaginationMeta(total, paginationInfo.page, paginationInfo.limit)
  });
});
```

**Testing:**
```bash
curl "http://localhost:3000/api/pembayaran?page=1&limit=10"
curl "http://localhost:3000/api/pembayaran?page=5&limit=50"
```

---

### 🗂️ Step 8: Advanced Indexing Strategy (13 Menit)

#### 💬 Prompt untuk Antigravity

```
@workspace Analisis SEMUA query di project dan rekomendasikan database indexes.

**Analisis untuk setiap index:**

1. **Tabel dan Kolom** mana yang perlu index?
2. **Alasan** - Query mana yang akan lebih cepat?
3. **Jenis Index:**
   - Single column index
   - Composite index (multi-column)
4. **SQL Statement** untuk membuat index
5. **Trade-off** - overhead saat INSERT/UPDATE

**Jelaskan konsep:**
- Apa itu database index? (analogi: indeks buku)
- Kapan index membantu vs kapan tidak?
- Apa bahaya terlalu banyak index?

Format output: SQL script lengkap untuk semua indexes.
```

#### 🎯 Expected Output

````markdown
# 📚 Database Indexing Strategy

## 💡 Konsep: Apa itu Index?

**Analogi Indeks Buku:**

Bayangkan buku 1000 halaman tanpa indeks. Untuk cari kata "Database":
- ❌ Baca satu-satu dari halaman 1-1000 (Full Scan)
- Waktu: 30 menit

Dengan indeks di belakang buku:
- ✅ Buka indeks, cari "D" → "Database" → halaman 234, 456, 789
- Waktu: 30 detik

**Database index = Indeks buku!**

---

## 🎯 Recommended Indexes

### 1. Tabel: `peserta`

#### Index #1: Single Column pada `status`
```sql
CREATE INDEX idx_peserta_status ON peserta(status);
```
**Alasan:**
- Query: `WHERE status = 'Aktif'` sangat sering
- Impact: Full scan 20,000 rows → Index scan ~100 rows
- Speed: 500ms → 5ms

#### Index #2: Composite Index pada `status` + `kelas_rawat`
```sql
CREATE INDEX idx_peserta_status_kelas ON peserta(status, kelas_rawat);
```
**Alasan:**
- Query: `WHERE status = 'Aktif' AND kelas_rawat = 1`
- Composite index lebih efisien dari 2 single index
- **Urutan penting!** `status` dulu karena lebih sering dipakai sendirian

#### Index #3: Text Search pada `nama`
```sql
CREATE INDEX idx_peserta_nama ON peserta(nama);
```
**Alasan:**
- Query: `WHERE nama = 'Budi Santoso'` (exact match)
- ⚠️ **Tidak bantu** untuk `LIKE '%Budi%'` (contains search)
- ✅ **Bantu** untuk `LIKE 'Budi%'` (prefix search)

---

### 2. Tabel: `klaim`

#### Index #4: Foreign Key pada `peserta_id`
```sql
CREATE INDEX idx_klaim_peserta ON klaim(peserta_id);
```
**Alasan:**
- Query: JOIN dengan tabel peserta
- Aggregasi: `COUNT(*) ... GROUP BY peserta_id`

#### Index #5: Foreign Key pada `faskes_id`
```sql
CREATE INDEX idx_klaim_faskes ON klaim(faskes_id);
```

#### Index #6: Date Range Query
```sql
CREATE INDEX idx_klaim_tanggal ON klaim(tanggal_masuk);
```
**Alasan:**
- Query: `WHERE tanggal_masuk BETWEEN '2024-01-01' AND '2024-12-31'`
- ORDER BY tanggal_masuk

---

### 3. Tabel: `pembayaran`

#### Index #7: Composite untuk Dashboard
```sql
CREATE INDEX idx_pembayaran_tahun_status 
ON pembayaran(tahun, status);
```
**Alasan:**
- Query: `WHERE tahun = 2024 AND status = 'Lunas'`
- GROUP BY tahun, status

---

## ⚖️ Trade-offs: Kapan Index Berbahaya?

### ✅ Index Membantu Saat:
- **SELECT dengan WHERE** - mencari data spesifik
- **JOIN** - relasi antar tabel
- **ORDER BY** - sorting
- **GROUP BY** - agregasi

### ❌ Index TIDAK Membantu Saat:
- **SELECT * tanpa WHERE** - ambil semua data
- **LIKE '%text%'** - contains search (harus Full Text Search)
- **Fungsi pada kolom:** `WHERE YEAR(tanggal) = 2024` (index mati!)

### ⚠️ Overhead Index:
- **INSERT** jadi lebih lambat (harus update index)
- **UPDATE** kolom ber-index lebih lambat
- **Storage** bertambah (1 index ≈ 5-10% ukuran tabel)

**Rule of Thumb:** Max 5-7 index per tabel.

---

## 📄 Complete Index Script

```sql
-- ============================================
-- BPJS Database Indexing Script
-- Generated: [DATE]
-- ============================================

-- Peserta Table
CREATE INDEX IF NOT EXISTS idx_peserta_status 
  ON peserta(status);

CREATE INDEX IF NOT EXISTS idx_peserta_status_kelas 
  ON peserta(status, kelas_rawat);

CREATE INDEX IF NOT EXISTS idx_peserta_nama 
  ON peserta(nama);

CREATE INDEX IF NOT EXISTS idx_peserta_nik 
  ON peserta(nik);

-- Klaim Table
CREATE INDEX IF NOT EXISTS idx_klaim_peserta 
  ON klaim(peserta_id);

CREATE INDEX IF NOT EXISTS idx_klaim_faskes 
  ON klaim(faskes_id);

CREATE INDEX IF NOT EXISTS idx_klaim_tanggal 
  ON klaim(tanggal_masuk);

CREATE INDEX IF NOT EXISTS idx_klaim_status 
  ON klaim(status);

-- Pembayaran Table
CREATE INDEX IF NOT EXISTS idx_pembayaran_peserta 
  ON pembayaran(peserta_id);

CREATE INDEX IF NOT EXISTS idx_pembayaran_tahun_status 
  ON pembayaran(tahun, status);

-- Faskes Table (kecil, tidak butuh banyak index)
CREATE INDEX IF NOT EXISTS idx_faskes_jenis 
  ON faskes(jenis);

-- Verify
SELECT 
  name as table_name,
  COUNT(*) as index_count
FROM sqlite_master
WHERE type = 'index'
  AND name LIKE 'idx_%'
GROUP BY tbl_name
ORDER BY tbl_name;
```

**Running:**
```bash
sqlite3 bpjs.db < create-indexes.sql
```
````

---

### 🔒 Step 9: SQL Injection Prevention (15 Menit)

#### 📖 Konsep: Apa itu SQL Injection?

**SQL Injection** = Attacker menyisipkan kode SQL berbahaya melalui input user.

**Analogi:**
Anda tanya: "Siapa yang mau kopi?"  
Orang jahat jawab: "Saya, **DAN SEMUA ORANG DI RUANGAN INI!**"

---

#### 💬 Prompt untuk Antigravity

```
@workspace Sebagai SECURITY AUDITOR, scan SEMUA file untuk SQL Injection vulnerability.

**Kriteria SQL Injection:**
- Input user (req.query, req.params, req.body) masuk langsung ke SQL
- Menggunakan string concatenation: `"SELECT * FROM users WHERE id = " + userId`
- Menggunakan template literal: `SELECT * FROM users WHERE id = ${userId}`
- TANPA parameterized query / prepared statement

**Untuk setiap temuan:**

1. **File dan baris** berapa?
2. **Vulnerable code** (highlight bagian berbahaya)
3. **Proof of Concept** - contoh serangan yang bisa dilakukan
4. **Dampak** jika berhasil (read data, delete data, bypass auth)
5. **Kode SEBELUM** (vulnerable)
6. **Kode SESUDAH** (aman dengan parameterized query)

Urutkan berdasarkan severity: Critical → High → Medium.
```

#### 🎯 Expected Output

````markdown
# 🔒 SQL Injection Audit Report

## 🚨 Critical: Authentication Bypass

### File: `src/app.js` - Line 45

#### ❌ Vulnerable Code
```javascript
app.post('/api/login', (req, res) => {
  const { username, password } = req.body;
  
  // 🚨 DANGER: String concatenation!
  const query = `SELECT * FROM users 
                 WHERE username = '${username}' 
                 AND password = '${password}'`;
  
  const user = db.prepare(query).get();
  
  if (user) {
    res.json({ success: true, user });
  } else {
    res.json({ success: false });
  }
});
```

---

#### 💣 Proof of Concept Attack

**Normal Input:**
```json
{
  "username": "admin",
  "password": "secret123"
}
```

**Malicious Input:**
```json
{
  "username": "admin' OR '1'='1",
  "password": "anything"
}
```

**Resulting SQL:**
```sql
SELECT * FROM users 
WHERE username = 'admin' OR '1'='1' 
AND password = 'anything'
```

**Result:** `'1'='1'` selalu TRUE → **Bypass authentication!** 🚨

---

#### ✅ Fixed Code (Parameterized Query)

```javascript
app.post('/api/login', (req, res) => {
  const { username, password } = req.body;
  
  // ✅ SAFE: Parameterized query
  const user = db.prepare(`
    SELECT * FROM users 
    WHERE username = ? AND password = ?
  `).get(username, password);
  
  if (user) {
    res.json({ success: true, user });
  } else {
    res.json({ success: false });
  }
});
```

**Kenapa aman?**
- Database driver otomatis escape special characters
- Input `admin' OR '1'='1` akan dicari sebagai literal string
- Query jadi: `WHERE username = 'admin\' OR \'1\'=\'1'` (tidak akan match)

---

## 🔴 High: Data Extraction

### File: `src/app.js` - Line 78

#### ❌ Vulnerable Code
```javascript
app.get('/api/peserta/search', (req, res) => {
  const { nama } = req.query;
  
  // 🚨 String interpolation!
  const results = db.prepare(`
    SELECT * FROM peserta 
    WHERE nama LIKE '%${nama}%'
  `).all();
  
  res.json(results);
});
```

#### 💣 Attack Vector
```
GET /api/peserta/search?nama=%' UNION SELECT nik, password, NULL FROM users --%
```

**Resulting SQL:**
```sql
SELECT * FROM peserta 
WHERE nama LIKE '%%' UNION SELECT nik, password, NULL FROM users --%'
```

**Result:** Attacker mendapat semua NIK + password! 😱

---

#### ✅ Fixed Code
```javascript
app.get('/api/peserta/search', (req, res) => {
  const { nama } = req.query;
  
  // ✅ Parameterized + input validation
  if (!nama || nama.length < 3) {
    return res.status(400).json({ error: 'Nama minimal 3 karakter' });
  }
  
  const results = db.prepare(`
    SELECT id, nama, no_bpjs, status 
    FROM peserta 
    WHERE nama LIKE ?
  `).all(`%${nama}%`);
  
  res.json(results);
});
```

**Defense in Depth:**
1. ✅ Parameterized query
2. ✅ Input validation (min length)
3. ✅ Explicit column selection (tidak `SELECT *`)
4. ✅ LIKE pattern di JavaScript, bukan di SQL string

---

## 📋 Summary

| Severity | Count | Files |
|----------|-------|-------|
| 🚨 Critical | 2 | src/app.js, dashboard-service/src/app.js |
| 🔴 High | 5 | src/app.js (3), klaim-service/src/app.js (2) |
| 🟡 Medium | 3 | Various |

---

## ✅ Checklist Perbaikan

- [ ] Replace all string concatenation dengan parameterized queries
- [ ] Add input validation untuk semua user inputs
- [ ] Use explicit columns instead of `SELECT *`
- [ ] Implement rate limiting untuk search endpoints
- [ ] Add SQL query logging untuk audit

---

## 🛡️ Best Practices

### ✅ DO:
```javascript
// Parameterized query
db.prepare('SELECT * FROM users WHERE id = ?').get(userId);

// Named parameters
db.prepare('SELECT * FROM users WHERE id = :id').get({ id: userId });
```

### ❌ DON'T:
```javascript
// String concatenation
db.prepare('SELECT * FROM users WHERE id = ' + userId).get();

// Template literal
db.prepare(`SELECT * FROM users WHERE id = ${userId}`).get();
```

### 🎯 Rule of Thumb:
**Jika ada tanda $ atau + di query string → DANGER!**
````

---

## 📊 Ringkasan Pembelajaran

### ✅ Checklist Kompetensi

Setelah sesi ini, peserta bisa:

#### Level 1: Basic
- [ ] Menjelaskan apa itu N+1 Query Problem dengan analogi sederhana
- [ ] Mengidentifikasi N+1 query di kode menggunakan Antigravity
- [ ] Memperbaiki N+1 dengan SQL JOIN
- [ ] Memverifikasi perbaikan dengan testing

#### Level 2: Intermediate
- [ ] Mengidentifikasi berbagai jenis slow query (correlated subquery, full scan, dll)
- [ ] Men-transform slow query step-by-step menjadi optimized query
- [ ] Menggunakan EXPLAIN QUERY PLAN untuk analisis
- [ ] Melakukan benchmark untuk membandingkan performa

#### Level 3: Advanced
- [ ] Mengimplementasikan pagination dengan LIMIT/OFFSET
- [ ] Merancang indexing strategy untuk database
- [ ] Memahami trade-off index (performance vs overhead)
- [ ] Mengidentifikasi dan memperbaiki SQL injection vulnerability
- [ ] Menggunakan parameterized query untuk keamanan

---

## 🎯 Key Takeaways

| Problem | Solution | Improvement |
|---------|----------|-------------|
| **N+1 Query** | JOIN dengan GROUP BY | ~99% faster (111 queries → 1 query) |
| **Correlated Subquery** | Subquery di FROM + JOIN | ~60x faster |
| **Full Table Scan** | Index pada kolom WHERE/JOIN | ~100x faster |
| **LIKE '%text%'** | Full-text search / prefix match | ~50x faster |
| **No Pagination** | LIMIT + OFFSET | Response 50MB → 200KB |
| **SQL Injection** | Parameterized query | 100% secure |

---

## 🔗 Resources

- [SQLite EXPLAIN QUERY PLAN](https://www.sqlite.org/eqp.html)
- [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [Database Indexing Best Practices](https://use-the-index-luke.com/)
- [N+1 Query Problem Explained](https://www.sitepoint.com/silver-bullet-n1-problem/)


